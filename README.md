# Integrated Fixed-Wing UAV System

Mission control, onboard vision, dual-ESC telemetry, and camera control in one documented system. The aircraft-side computer is an **NVIDIA Jetson AGX Orin 64GB**; the flight controller is a **CubeOrange** running **ArduCopter 4.5.7**; propulsion telemetry comes from two **Hobbywing Platinum HV 260A SBEC V5** ESCs; and the gimbal camera is a **SIYI ZR10**.

> **Hardware first:** this guide documents the intended UART and network configuration; it does not enable telemetry inside an ESC or validate a particular harness. Confirm connector pinout, signal voltage/level compatibility, common ground, power, and wiring against the CubeOrange and ESC manuals before connection or power-up. Perform first checks with propellers removed and follow your approved flight and bench procedures.

## System profile

| Part | Required configuration |
|---|---|
| Companion computer | NVIDIA Jetson AGX Orin 64GB |
| Jetson software | JetPack 6.2 / L4T 36.4.3 |
| Flight controller | CubeOrange |
| Flight firmware | ArduCopter 4.5.7 |
| ESCs | 2 × Hobbywing Platinum HV 260A SBEC V5 |
| ESC serial wiring | ESC 1 → SERIAL3; ESC 2 → SERIAL4 |
| Jetson flight-controller link | TELEM2 → SERIAL2 |
| Camera/gimbal | SIYI ZR10 |

## Architecture and data paths

```mermaid
flowchart LR
  subgraph AIR["Aircraft"]
    ESC1["Hobbywing ESC 1"]
    ESC2["Hobbywing ESC 2"]
    FC["CubeOrange<br/>ArduCopter 4.5.7<br/>Lua ESC reader"]
    J["Jetson AGX Orin 64GB<br/>JetPack 6.2 / L4T 36.4.3"]
    CAM["SIYI ZR10<br/>camera + gimbal"]
    ESC1 -->|"UART · SERIAL3 · 115200"| FC
    ESC2 -->|"UART · SERIAL4 · 115200"| FC
    FC -->|"MAVLink2 · TELEM2 / SERIAL2"| J
    CAM -->|"RTSP · TCP/UDP 8554"| J
    J -->|"UDP · 37260 gimbal commands"| CAM
  end
  subgraph GROUND["Ground network · 192.168.144.0/24"]
    GCS["Unified GCS<br/>192.168.144.20"]
    STUDIO["ESC Telemetry Studio<br/>UDP listener :5056"]
  end
  J -->|"local UDP 14551 · mission MAVLink"| VISION["Mission vision receiver"]
  J -->|"local UDP 14550 · ESC MAVLink"| FWD["ESC telemetry forwarder"]
  VISION -->|"TCP 5055 · detections + image/GPS"| GCS
  FWD -->|"UDP 5056 · ESC telemetry JSON"| STUDIO
  GCS -->|"SSH TCP 22"| J
  GCS -->|"UDP 37260"| CAM
```

The two computer-to-ground data paths are independent: detections use reliable TCP `5055`; ESC telemetry uses UDP `5056`. Within the Jetson, `mav_splitter.py` reads the CubeOrange MAVLink serial stream and fans it out to loopback UDP `14550` (ESC forwarder) and `14551` (mission vision process).

### Service and packet flow

The four Jetson processes can first be started manually for bench checks. For unattended operation, configure systemd units to run the same entrypoints; service unit files are not included in this repository. The splitter must be running for the two local MAVLink consumers to receive data.

```mermaid
flowchart LR
  subgraph AIR["Aircraft and Jetson"]
    ESC["Two Hobbywing ESCs"]
    FC["CubeOrange"]
    SPLIT["mav_splitter.py<br/>serial UART"]
    FWD["esc_forwarder.py<br/>UDP input 14550"]
    VISION["run.py<br/>UDP input 14551"]
    CAMERA["SIYI ZR10"]
    FILES["mission/images/<br/>image + GPS pairs"]
    TX["air_transmitter.py<br/>watches images/"]
    ESC -->|"ESC UART data"| FC
    FC -->|"MAVLink over TELEM2"| SPLIT
    SPLIT -->|"loopback UDP 14550"| FWD
    SPLIT -->|"loopback UDP 14551"| VISION
    CAMERA -->|"RTSP video"| VISION
    VISION -->|"new detection files"| FILES
    FILES --> TX
  end
  subgraph GROUND["Ground PC"]
    GCS["Unified GCS<br/>TCP receiver 5055"]
    STUDIO["ESC Telemetry Studio<br/>UDP listener 5056"]
  end
  FWD -->|"ESC telemetry JSON · UDP 5056"| STUDIO
  TX -->|"image + GPS pair · TCP 5055"| GCS
  GCS -.->|"ACK only after verification"| TX
```

The detection transmitter keeps each local file pair until it receives the matching verified GCS acknowledgement; a missing connection or invalid acknowledgement leaves the files available for retry. ESC telemetry is a separate UDP stream and does not depend on the GCS detection receiver.

The existing component overview provides a second, visual view of the mission subsystem:

![Existing mission-system architecture overview](./uav-mission-suite/docs/images/architecture.png)

### Network plan

| Device/interface | Address or setting |
|---|---|
| Ground PC / GCS | `192.168.144.20` |
| Jetson | `192.168.144.10` |
| SIYI ZR10 | `192.168.144.25` |
| Subnet mask | `255.255.255.0` (`/24`) |
| Jetson SSH account | `jetson` |

Set addresses on the actual interfaces used by your air/ground link; confirm routing and reachability rather than assuming a particular Ethernet or radio adapter. If you change an address, update the matching deployed configuration values on the Jetson and ground station.

### Ports

| Port | Transport | Direction / purpose |
|---|---|---|
| `5055` | TCP | Jetson mission detections (image/GPS) → GCS |
| `5056` | UDP | Jetson ESC forwarder → ESC Telemetry Studio |
| `14550` | UDP, loopback | Jetson splitter → ESC forwarder |
| `14551` | UDP, loopback | Jetson splitter → mission receiver |
| `8554` | RTSP over TCP/UDP | SIYI ZR10 video stream |
| `37260` | UDP | Gimbal commands to SIYI ZR10 |
| `22` | SSH/TCP | GCS → Jetson administration |

Allow inbound TCP `5055` and UDP `5056` at the ground-PC firewall. Keep the Jetson-local splitter ports loopback-only unless you have a deliberate, reviewed reason to expose them.

## Application screens

These are existing application UI captures. They do not identify a Linux or Windows runtime, and they are not evidence of a live flight or a current aircraft connection.

| Unified GCS | ESC Telemetry Studio |
|---|---|
| ![Unified GCS detections screen](./uav-mission-suite/docs/images/app-detections.png) | ![ESC Telemetry Studio dashboard screen](./esc-telemetry-studio/assets/screenshot-live-dashboard.png) |
| ![Unified GCS connection screen](./uav-mission-suite/docs/images/app-connection.png) | |
| ![Unified GCS SIYI gimbal screen](./uav-mission-suite/docs/images/app-gimbal.png) | |
| ![Unified GCS preflight screen](./uav-mission-suite/docs/images/app-preflight.png) | |

## Setup

### 1. Prepare the aircraft and bench network

1. Remove propellers for setup and initial link checks. Inspect the CubeOrange, both ESCs, Jetson, ZR10, power distribution, and harnesses against their manufacturers' manuals.
2. Verify the actual CubeOrange connector-to-`SERIALx` mapping for this controller and firmware. ArduPilot serial numbering is logical and board-specific; its generic mapping lists `SERIAL0` as USB, `SERIAL1` as TELEM1, `SERIAL2` as TELEM2, `SERIAL3` as GPS1, and `SERIAL4` as GPS2. Confirm the CubeOrange pinout before repurposing GPS UARTs.
3. Configure the ground PC as `192.168.144.20/24`, Jetson as `192.168.144.10/24`, and ZR10 as `192.168.144.25/24`. Confirm each address is unique and the interfaces share a reachable network.
4. Confirm SSH to `jetson@192.168.144.10` and camera reachability. Do not connect or energize an ESC UART until signal levels, pinout, ground reference, and power are verified for the exact hardware.

### 2. Install and configure the CubeOrange Lua reader

Copy [`Hobbywing_Platinum_HV260A_SBEC_V5_Dual.lua`](./Flight-Controler-Ardupilot/Hobbywing_Platinum_HV260A_SBEC_V5_Dual.lua) to the flight-controller SD card at `/APM/scripts/`. In the CubeOrange parameter tool, configure the two ESC UARTs and TELEM2 as follows; ArduPilot baud parameters use `115` for `115200` baud.

| Parameter | Value | Purpose |
|---|---:|---|
| `SCR_ENABLE` | `1` | Enable Lua scripting |
| `SERIAL3_PROTOCOL` | `28` | Scripting UART for ESC 1 |
| `SERIAL3_BAUD` | `115` | `115200` baud |
| `SERIAL4_PROTOCOL` | `28` | Scripting UART for ESC 2 |
| `SERIAL4_BAUD` | `115` | `115200` baud |
| `SERIAL2_PROTOCOL` | `2` | MAVLink2 on TELEM2 |
| `SERIAL2_BAUD` | `115` | `115200` baud (match Jetson splitter) |
| `SR2_EXTRA3` | `0` | Disable the EXTRA3 stream on SERIAL2 |

Reboot the controller so the script loads and creates its `ESC_HW_*` parameters. Then set the script parameters below and reboot or restart scripting:

| Lua parameter | Value | Meaning |
|---|---:|---|
| `ESC_HW_ENABLE` | `1` | Enable this Lua reader |
| `ESC_HW_POLES` | `14` | Motor pole count used for RPM conversion |
| `ESC_HW_OFS` | `0` | Start at ArduPilot ESC index 0 |
| `ESC_HW_LOG` | `1` | Write valid frames to DataFlash `HW26` |
| `ESC_HW_GCS_MS` | `0` | Disable periodic debug text |
| `ESC_HW_CRC` | `1` | Check frame CRC |
| `ESC_HW_TX_MS` | `0` | No Lua-side minimum interval between tunnel packets |
| `ESC_HW_CHAN` | **`2` for the specified TELEM2 wiring** | MAVLink output channel; see the channel note below |

**Important — `ESC_HW_CHAN` is a zero-based MAVLink channel index, not the `SERIALx` number.** The Lua file calls `mavlink.send_chan(CHAN, ...)`. On the normal CubeOrange arrangement where `SERIAL0` is USB, `SERIAL1` is TELEM1/MAVLink, and `SERIAL2` is TELEM2/MAVLink, channel `1` selects the TELEM1 channel; channel `2` is the TELEM2 channel requested here. The Lua source's own comment says to use `2` when `SERIAL1` is MAVLink. Use `1` only if you have verified that the actual SERIAL1/MAVLink channel arrangement makes it the channel connected to the Jetson. Confirm the live wiring and received tunnel data; do not rely on the numeric name alone.

`serial:find_serial(0)` and `serial:find_serial(1)` in this Lua script refer to the first and second ports configured with protocol `28`; with only SERIAL3 and SERIAL4 assigned to scripting, they are expected to be ESC 1 and ESC 2 in that order. Verify both ESC identities/data on the bench. In the GCS messages, check for Lua script errors; in DataFlash logs, check for `HW26` records after valid ESC frames arrive. A created parameter table by itself does not prove that either UART is wired or receiving data.

### 3. Prepare the Jetson and its mission services

Use JetPack **6.2 / L4T 36.4.3** on the AGX Orin. Confirm CUDA, TensorRT, and OpenCV with GStreamer are available; the vision process depends on the NVIDIA/TensorRT environment. Do not replace the JetPack OpenCV build with a pip OpenCV wheel that lacks GStreamer.

```bash
python3 -c "import cv2; print(cv2.getBuildInformation().split('GStreamer:')[1].splitlines()[0].strip())"
python3 -c "import tensorrt; print(tensorrt.__version__)"
ls -l /dev/ttyTHS* 2>/dev/null
dmesg | grep -iE 'ttyTHS|serial'
python3 -m serial.tools.list_ports -v
```

Install the Python packages used by the Jetson-side forwarders and mission process:

```bash
sudo apt install python3-pip
python3 -m pip install --user "numpy<2" pymavlink pyserial
```

The mission splitter's **source default** is `/dev/ttyTHS1` at `115200`; that is only a default, not a confirmed device path for every Jetson image or wiring. Identify the actual port from runtime device listings, kernel messages, and the UART you connected. Then set `SERIAL_PORT` in the deployed copy of `mav_splitter.py` to that confirmed path and match `BAUD_RATE` to `SERIAL2_BAUD`. Never guess a `/dev/tty*` path. Add the `jetson` account to the `dialout` group if required, check whether `nvgetty` or another process owns the UART, and reboot/log in again after group changes.

Clone this integrated repository on the Jetson, then copy the source files into deployment folders:

```bash
git clone https://github.com/narimonjonmurodov/uav-project.git ~/uav-project
mkdir -p ~/uav/mission ~/uav/forwarders
cp -a ~/uav-project/uav-mission-suite/jetson/mission/. ~/uav/mission/
cp -a ~/uav-project/uav-mission-suite/jetson/forwarders/. ~/uav/forwarders/
chmod +x ~/uav/mission/*.sh
```

Configure **the deployed copies**, leaving the committed source untouched:

| Deployed file | Setting | Required value |
|---|---|---|
| `~/uav/mission/start_mission.sh` | `CAMERA_IP`, `SCRIPT_DIR` | `192.168.144.25`, `/home/jetson/uav/mission` |
| `~/uav/mission/start_transmitter.sh` | `SCRIPT_DIR` | `/home/jetson/uav/mission` |
| `~/uav/mission/air_transmitter.py` | `GCS_IP`, `GCS_PORT` | `192.168.144.20`, `5055` |
| `~/uav/mission/run.py` | `RTSP_URL`, `SERIAL_PORT` | `rtsp://192.168.144.25:8554/main.264`; `udpin:127.0.0.1:14551` |
| `~/uav/forwarders/mav_splitter.py` | `SERIAL_PORT`, `BAUD_RATE` | Confirmed Jetson UART path, `115200` |
| `~/uav/forwarders/esc_forwarder.py` | `SERIAL_PORT`, `UDP_TARGET` | `udpin:127.0.0.1:14550`; `("192.168.144.20", 5056)` |

`run.py` reads the mission stream from `udpin:127.0.0.1:14551`; the ESC forwarder defaults to `udpin:127.0.0.1:14550` and sends to UDP `192.168.144.20:5056`. `run.py` expects `best.engine` beside `run.py` by default. The release model is optional and may not match the TensorRT version on this JetPack image; use a compatible engine.

For first bench checks, launch the configured processes in separate Jetson terminals:

```bash
python3 ~/uav/forwarders/mav_splitter.py
python3 ~/uav/forwarders/esc_forwarder.py
bash ~/uav/mission/start_mission.sh
bash ~/uav/mission/start_transmitter.sh
```

For unattended operation, install systemd units using these deployed paths, user `jetson`, appropriate working directories, a restart policy, and unbuffered logging; enable them only after each process has been verified interactively. The mission scripts include camera-startup helpers; adjust their deployment paths before enabling services.

### 4. Install the two ground-station applications

Download the Windows or Ubuntu/Debian amd64 installer for each application from the [v1.0.0 integrated release](https://github.com/narimonjonmurodov/uav-project/releases/tag/v1.0.0). On Ubuntu/Debian, install the downloaded packages:

```bash
sudo apt install ./unified-gcs_1.0.2_amd64.deb
sudo apt install ./esc-telemetry-studio_1.0.0_amd64.deb
```

On Windows 10/11, run the Unified GCS and ESC Telemetry Studio `.exe` installers. In Unified GCS, configure Jetson SSH host `192.168.144.10`, user `jetson`, and the ZR10 at `192.168.144.25`; start the detections receiver explicitly. ESC Telemetry Studio listens on UDP `5056`; allow that inbound traffic in the ground-PC firewall.

### 5. Start and verify every data path

With propellers removed, start the configured Jetson processes/services and verify each path independently:

| Path | Verify |
|---|---|
| CubeOrange → Jetson MAVLink | Splitter logs show the confirmed serial device opened at `115200`, incoming MAVLink/heartbeat, and outputs on local UDP `14550` and `14551`. |
| Jetson → GCS detections | Start the GCS detections receiver; transmitter connects to `192.168.144.20:5055`; send a permitted test detection and confirm it appears. |
| Jetson → ESC Studio | Confirm both ESCs are reporting in Lua/DataFlash; forwarder sends to `192.168.144.20:5056`; Studio reports the link online and both ESC panels update. |
| Jetson ↔ ZR10 | Confirm RTSP video at `rtsp://192.168.144.25:8554/main.264`; test gimbal control only in a safe area and verify a camera acknowledgement. |
| GCS → Jetson administration | Connect using SSH TCP `22` as `jetson` and verify the configured services/logs. |

Only treat the link as verified when the receiving application displays new data and the corresponding sender logs show the expected destination. A connected GCS, camera image, or one ESC reading does not establish that the other paths work.

### 6. Preflight and troubleshooting

Before any flight, follow the aircraft's approved checklist and operating limits, inspect control surfaces and propulsion, confirm failsafes and communications, verify both ESCs and all telemetry links, check camera/gimbal operation, and run the Unified GCS preflight screen. A software preflight result supplements; it does not replace, waive, or certify an aircraft inspection.

| Symptom | Checks |
|---|---|
| No detections | Start the GCS receiver; check Jetson `GCS_IP`, TCP `5055`, firewall, transmitter logs, and mission output folder. |
| ESC Studio offline | Check the splitter output on `14550`, forwarder listener/target `192.168.144.20:5056`, UDP firewall rule, and Studio listener. |
| No ESC data or only one ESC | Confirm harness/voltage against manuals; verify SERIAL3/4 protocol and baud, script status, scripting-port order, ESC UART logs, and `HW26` records. |
| Tunnel data absent at Jetson | Verify `ESC_HW_CHAN` against the actual MAVLink channel for TELEM2; check SERIAL2 protocol/baud and splitter heartbeat. |
| Splitter reports missing/busy UART | Discover the real TTY at runtime; check `dialout`, serial-console ownership, `nvgetty`, and other programs opening that device. |
| Video unavailable | Check camera power/network, ZR10 IP, RTSP `8554`, exact stream URL, and GStreamer-enabled OpenCV. |
| Gimbal does not respond | Check ZR10 reachability, UDP `37260`, wiring/network configuration, and camera startup time. |
| SSH or service page unavailable | Check Jetson IP `192.168.144.10`, SSH TCP `22`, account `jetson`, firewall, and service logs. |
| Port already in use | Identify the existing listener and stop the duplicate application/service before retrying. |

## 7. Release downloads and source layout

The integrated [v1.0.0 GitHub Release](https://github.com/narimonjonmurodov/uav-project/releases/tag/v1.0.0) provides the latest available installers at publication time: Unified GCS `1.0.2` for Windows and Ubuntu/Debian amd64, ESC Telemetry Studio `1.0.0` for Windows and Ubuntu/Debian amd64, and the optional `best.engine` model asset. The engine is not guaranteed to be compatible with every JetPack/TensorRT build. Release binaries are distributed as GitHub Release assets and are intentionally not stored in Git.

```text
uav-project/
├── Flight-Controler-Ardupilot/      CubeOrange Lua ESC telemetry reader
├── uav-mission-suite/
│   ├── Unified GCS/                 Ground application source
│   ├── jetson/mission/              Vision, camera, and detection transmitter
│   ├── jetson/forwarders/           MAVLink splitter and ESC forwarder
│   └── docs/images/                 Existing architecture/UI images
└── esc-telemetry-studio/            ESC dashboard source and UI image
```

For this project, the source is organized as one integrated aircraft-to-ground system. The screenshots and architecture assets shown above are existing documentation images; no platform-specific Linux/Windows screenshot or live-flight claim is made.

## References

- [ArduPilot Lua scripting setup and API](https://ardupilot.org/dev/docs/common-lua-scripts.html)
- [ArduPilot serial port options and logical-to-physical mapping](https://ardupilot.org/copter/docs/common-serial-options.html)
- [CubeOrange documentation](https://ardupilot.org/copter/docs/common-cubeorange-overview.html)
- [SIYI ZR10 user manual](./uav-mission-suite/docs/ZR10_User_Manual_v1_7_08dd0f1b%20%282%29.pdf)
- [MAVLink routing and telemetry setup notes](./uav-mission-suite/docs/MK32UserManualv10-9d28.pdf)
