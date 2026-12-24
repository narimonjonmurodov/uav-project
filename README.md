# Integrated Fixed-Wing UAV System

<p align="center"><strong>By Murodov Narimonjon Muxtorovich</strong></p>

<p align="center">
  <img src="./docs/images/guide-cover.svg" alt="Fixed-wing UAV system guide: CubeOrange, Jetson, and ZR10 on an aircraft with two ground applications" width="100%">
</p>

This repository documents one aircraft-side system and its two independent ground applications: **Unified GCS** for mission detections, camera control, and Jetson access; and **ESC Telemetry Studio** for dual-ESC telemetry and recording. The system profile and network values below are the documented configuration, not a claim that a particular aircraft is wired, online, or flight-ready.

[System architecture](#system-architecture) · [Hardware connections](#hardware-connections) · [Jetson services](#jetson-service-flow) · [Unified GCS](#unified-gcs) · [ESC Telemetry Studio](#esc-telemetry-studio) · [Setup](#setup)

> [!CAUTION]
> Verify CubeOrange connector pinout, UART signal levels, common ground, power, and harness wiring against the manuals for the exact hardware before connecting or energizing anything. Perform first checks with propellers removed and follow your approved bench and flight procedures. Diagrams here show logical interfaces; they are not connector pinouts or electrical limits.

## License

Project-authored code, documentation, and assets are licensed under the [MIT License](./LICENSE). Third-party materials are not covered by this license; the manufacturer manuals [`MK32UserManualv10-9d28.pdf`](./docs/MK32UserManualv10-9d28.pdf) and [`ZR10_User_Manual_v1_7_08dd0f1b (2).pdf`](./docs/ZR10_User_Manual_v1_7_08dd0f1b%20%282%29.pdf), along with other third-party materials, remain subject to their respective copyright and license terms.

## System profile

| Component | Documented configuration |
|---|---|
| Airframe | Fixed-wing UAV |
| Flight controller | CubeOrange · ArduCopter 4.5.7 |
| ESCs | 2 × Hobbywing Platinum HV 260A SBEC V5 |
| ESC telemetry UARTs | ESC 1 → `SERIAL3`; ESC 2 → `SERIAL4` |
| Companion computer | NVIDIA Jetson AGX Orin 64GB · JetPack 6.2 / L4T 36.4.3 |
| Flight-controller link | CubeOrange `TELEM2` / `SERIAL2` → Jetson UART · MAVLink2 · 115200 baud |
| Camera and gimbal | SIYI ZR10 · `192.168.144.25` |
| Ground PC | `192.168.144.20` |
| Jetson | `192.168.144.10` · SSH user `jetson` |
| Network mask | `255.255.255.0` (`/24`) |

Use the addresses on the interfaces connected to the datalink. Confirm reachability and routing on the installed network rather than assuming a particular Ethernet adapter or radio topology.

## System architecture

The aircraft-side services produce two separate streams: mission detections go to Unified GCS over TCP, while ESC telemetry goes to ESC Telemetry Studio over UDP. The camera RTSP feed and gimbal commands are separate from both telemetry streams.

On the Jetson, `mav_splitter.py` reads and routes the flight controller's MAVLink stream to loopback UDP `14550` for the ESC forwarder and `14551` for the vision mission process. The mission process uses the camera's RTSP stream with GStreamer and a TensorRT person detector, then writes detection image/GPS pairs for the transmitter. These are separate services; a problem in one telemetry stream does not by itself prove the other is working.

<p align="center">
  <img src="./docs/images/system-architecture.svg" alt="System architecture showing dual Hobbywing ESCs and CubeOrange feeding Jetson services, SIYI ZR10, Unified GCS, and ESC Telemetry Studio" width="100%">
</p>

## Hardware connections

This connection map documents logical port assignments only. CubeOrange serial numbering is board-specific; verify the actual connector-to-`SERIALx` mapping before using `SERIAL3`, `SERIAL4`, or `SERIAL2`.

<p align="center">
  <img src="./docs/images/hardware-connections.svg" alt="Logical UART assignments for ESC 1 on SERIAL3, ESC 2 on SERIAL4, TELEM2/SERIAL2 to Jetson, and the documented network addresses" width="100%">
</p>

For the network profile, the camera stream is `rtsp://192.168.144.25:8554/main.264`; gimbal commands use UDP `37260`. The ground PC receives detections on TCP `5055` and ESC telemetry on UDP `5056`. The Jetson-local splitter outputs use loopback UDP `14550` and `14551`.

## Jetson service flow

Start the services interactively for initial bench checks. The repository provides the programs and shell entrypoints, but does **not** include ready-made systemd unit files. Configure any boot services for the paths and user on the deployed Jetson.

<p align="center">
  <img src="./docs/images/jetson-service-flow.svg" alt="Jetson service order and connections: CubeOrange to mav_splitter, local UDP fan-out to ESC forwarder and run.py, shared detection files, and ground receivers" width="100%">
</p>

## Data flow

Mission delivery and ESC telemetry use different transports and failure behavior. The mission transmitter retains its image/GPS pair until Unified GCS verifies and acknowledges it; the UDP ESC stream is independent and has no file-delivery acknowledgement.

The mission service writes a paired 640×640 `N.jpg` detection crop and `N.txt` metadata file. Metadata records `timestamp`, `latitude`, `longitude`, `altitude_msl_m`, `altitude_rel_m`, `heading_deg`, `confidence`, and `gps_status`. The transmitter sends each pair over TCP in a framed payload containing the image and text sizes and their SHA-256 hashes. Unified GCS verifies both hashes and replies `ACK:<id>:OK`; only then does the transmitter delete the local pair. A dropped link or lost acknowledgement leaves the pair on the Jetson for retry, and repeated delivery is recognized and acknowledged again.

The TCP frame is `[4-byte big-endian header length][header JSON][JPG bytes][TXT bytes]`. Its JSON header contains `id`, `jpg_name`, `jpg_size`, `jpg_sha256`, `txt_name`, `txt_size`, and `txt_sha256`. `gps_status` distinguishes no GPS/fix, a valid 2D/3D/DGPS lock, stale data, a lost link, or a missing heartbeat.

<p align="center">
  <img src="./docs/images/system-data-flow.svg" alt="Separate mission TCP 5055 delivery with hash verification and retry, and dual-ESC telemetry through MAVLink TUNNEL to UDP 5056" width="100%">
</p>

## Network and ports

| Port | Transport | Direction and purpose |
|---|---|---|
| `5055` | TCP | Jetson `air_transmitter.py` → Unified GCS · detection image/GPS pairs and verified ACK |
| `5056` | UDP | Jetson `esc_forwarder.py` → ESC Telemetry Studio · ESC JSON telemetry |
| `14550` | UDP, loopback | `mav_splitter.py` → `esc_forwarder.py` |
| `14551` | UDP, loopback | `mav_splitter.py` → mission `run.py` |
| `8554` | RTSP | SIYI ZR10 video stream to Jetson mission and Unified GCS preview |
| `37260` | UDP | Unified GCS → SIYI ZR10 gimbal commands |
| `22` | SSH/TCP | Unified GCS / ground PC → Jetson administration |

Keep ports `14550` and `14551` bound to loopback. Allow inbound TCP `5055` and UDP `5056` through the ground-PC firewall when those receivers are used.

## Unified GCS

Unified GCS is the mission-side ground application. It receives and verifies image/GPS detections, organizes them into sessions, displays the offline map, and provides camera, Jetson service, pre-flight, and terminal pages over the configured links.

The **Detections** page starts and stops the TCP receiver, shows the received image and flight data, and can check or clear captures still queued on the Jetson. The **Connection** page configures and tests Jetson SSH, the camera, and the images folder. The **Offline map** can save map areas for later use without internet; the **Gimbal** page provides live video and camera controls; **Services** streams read-only Jetson service logs; **Pre-flight** reports readiness checks; and **Terminal** opens a Jetson shell. These tools report connection and system state but do not certify an aircraft or authorize flight.

<p align="center">
  <img src="./Unified GCS/assets/logo.png" alt="Unified GCS logo" width="84">
</p>

These existing GCS screenshots are test-setup UI captures, not evidence of live flight or a currently connected aircraft. Addresses and sample values shown in the captures may differ from the documented system profile.

![Unified GCS detections page with example detections and telemetry](./docs/images/app-detections.png)

<p><em>Example test-setup screen capture with sample detections. Displayed addresses and values are examples, not evidence of live flight or of the documented .20 ground-PC profile.</em></p>

<table>
  <tr>
    <td width="50%"><img src="./docs/images/app-gimbal.png" alt="Unified GCS gimbal page with camera preview and controls"><br><em>Gimbal camera and controls</em></td>
    <td width="50%"><img src="./docs/images/app-preflight.png" alt="Unified GCS pre-flight check page"><br><em>Pre-flight checks</em></td>
  </tr>
  <tr>
    <td><img src="./docs/images/app-connection.png" alt="Unified GCS connection settings"><br><em>Jetson and camera connection settings</em></td>
    <td><img src="./docs/images/app-services.png" alt="Unified GCS Jetson services log page"><br><em>Jetson service logs</em></td>
  </tr>
  <tr>
    <td><img src="./docs/images/app-offline-map.png" alt="Unified GCS offline map with example detections"><br><em>Offline map</em></td>
    <td><img src="./docs/images/app-terminal.png" alt="Unified GCS Jetson terminal"><br><em>Jetson terminal</em></td>
  </tr>
  <tr>
    <td colspan="2"><img src="./docs/images/app-services-suggest.png" alt="Unified GCS service-name suggestions"><br><em>Service-name suggestions</em></td>
  </tr>
</table>

## ESC Telemetry Studio

ESC Telemetry Studio is the separate propulsion dashboard. It listens for the Jetson forwarder's UDP telemetry on port `5056`, presents the two ESC channels, records CSV sessions, and provides historical plots and summaries.

<p align="center">
  <img src="./esc-telemetry-studio/assets/logo.png" alt="ESC Telemetry Studio logo" width="84">
</p>

![ESC Telemetry Studio dual-ESC dashboard](./esc-telemetry-studio/assets/screenshot-live-dashboard.png)

<p><em>Application screenshot with simulated dual-ESC test telemetry; these displayed measurements are not flight data.</em></p>

## Install the ground applications

The Windows and Ubuntu/Debian installers are published in the [integrated v1.0.0 release](https://github.com/narimonjonmurodov/uav-project/releases/tag/v1.0.0). Packaged applications do not require a separate ground-side Python environment.

<p align="center">
  <img src="./docs/images/app-install.svg" alt="Separate Ubuntu/Debian and Windows installation steps for Unified GCS and ESC Telemetry Studio" width="100%">
</p>

| Application | Ubuntu / Debian amd64 | Windows 10 / 11 x64 |
|---|---|---|
| Unified GCS | [`unified-gcs_1.0.2_amd64.deb`](https://github.com/narimonjonmurodov/uav-project/releases/download/v1.0.0/unified-gcs_1.0.2_amd64.deb) | [`Unified-GCS-Setup-1.0.2.exe`](https://github.com/narimonjonmurodov/uav-project/releases/download/v1.0.0/Unified-GCS-Setup-1.0.2.exe) |
| ESC Telemetry Studio | [`esc-telemetry-studio_1.0.0_amd64.deb`](https://github.com/narimonjonmurodov/uav-project/releases/download/v1.0.0/esc-telemetry-studio_1.0.0_amd64.deb) | [`ESC_Telemetry_Studio_Setup_1.0.0.exe`](https://github.com/narimonjonmurodov/uav-project/releases/download/v1.0.0/ESC_Telemetry_Studio_Setup_1.0.0.exe) |

Install the downloaded packages on Ubuntu/Debian:

```bash
sudo apt install ./unified-gcs_1.0.2_amd64.deb
sudo apt install ./esc-telemetry-studio_1.0.0_amd64.deb
```

On Windows, run each `.exe` installer and follow its prompts. Allow Unified GCS and UDP port `5056` through the ground-PC firewall when prompted; the Unified GCS installer also configures inbound TCP port `5055`.

After installation, configure Unified GCS for Jetson SSH host `192.168.144.10`, user `jetson`, and camera `192.168.144.25`. Start the Detections receiver from the app before expecting mission files. ESC Telemetry Studio listens on UDP `5056`.

To run Unified GCS directly from source, use Python 3.9 or newer on Ubuntu 22.04+ or Windows 10+:

```bash
cd "Unified GCS"
python3 -m pip install --user -r requirements.txt
./run_gcs.sh
```

On Windows, run `py -m pip install -r requirements.txt` in the `Unified GCS` directory and then run `run_gcs.bat`.

## Setup

### 1. Prepare and configure the CubeOrange

1. Remove propellers for setup and initial link checks. Inspect the CubeOrange, ESCs, Jetson, SIYI ZR10, power distribution, and harnesses against their manufacturers' manuals.
2. Verify the actual CubeOrange connector-to-`SERIALx` mapping. ArduPilot's logical port names are not a substitute for checking the CubeOrange pinout; `SERIAL3` and `SERIAL4` may require repurposing the board's assigned UART connectors.
3. Copy [`Hobbywing_Platinum_HV260A_SBEC_V5_Dual.lua`](./Flight-Controler-Ardupilot/Hobbywing_Platinum_HV260A_SBEC_V5_Dual.lua) to the flight-controller SD card at `/APM/scripts/`.
4. Configure the serial ports below. ArduPilot baud parameter value `115` means `115200` baud.

| Parameter | Value | Purpose |
|---|---:|---|
| `SCR_ENABLE` | `1` | Enable Lua scripting |
| `SERIAL3_PROTOCOL` | `28` | Scripting UART for ESC 1 |
| `SERIAL3_BAUD` | `115` | `115200` baud |
| `SERIAL4_PROTOCOL` | `28` | Scripting UART for ESC 2 |
| `SERIAL4_BAUD` | `115` | `115200` baud |
| `SERIAL2_PROTOCOL` | `2` | MAVLink2 on TELEM2 |
| `SERIAL2_BAUD` | `115` | `115200` baud, matching the Jetson splitter |
| `SR2_EXTRA3` | `0` | Disable the EXTRA3 stream on SERIAL2 |

Reboot the controller so the script loads and creates its `ESC_HW_*` parameters. Then configure the Lua reader:

| Lua parameter | Value | Purpose |
|---|---:|---|
| `ESC_HW_ENABLE` | `1` | Enable the reader |
| `ESC_HW_POLES` | `14` | Motor pole count used for RPM conversion |
| `ESC_HW_OFS` | `0` | Start at ArduPilot ESC index 0 |
| `ESC_HW_LOG` | `1` | Write valid frames to DataFlash `HW26` |
| `ESC_HW_GCS_MS` | `0` | Disable periodic debug text |
| `ESC_HW_CRC` | `1` | Check frame CRC |
| `ESC_HW_TX_MS` | `0` | No Lua-side minimum interval between tunnel packets |
| `ESC_HW_CHAN` | `2` | MAVLink channel for the specified TELEM2 layout; verify against the actual channel mapping |

`ESC_HW_CHAN` is a zero-based MAVLink channel index, not a `SERIALx` number. The script comment describes channel `2` when `SERIAL1` is MAVLink and channel `1` for the alternate layout. Confirm that the selected channel is the one connected to TELEM2. The script reads the first two UARTs configured with protocol `28`; with only SERIAL3 and SERIAL4 assigned, they are expected to be ESC 1 and ESC 2 in that order. Verify both ESC identities and telemetry on the bench. A created parameter table alone does not prove that the UARTs are wired or receiving data.

### 2. Prepare the Jetson and mission services

Use JetPack **6.2 / L4T 36.4.3** on the AGX Orin. The mission process requires NVIDIA TensorRT and OpenCV with GStreamer; do not replace the JetPack OpenCV build with a pip wheel that lacks GStreamer.

```bash
python3 -c "import cv2; print(cv2.getBuildInformation().split('GStreamer:')[1].splitlines()[0].strip())"
python3 -c "import tensorrt; print(tensorrt.__version__)"
sudo apt install python3-pip
python3 -m pip install --user "numpy<2" pymavlink pyserial
```

Identify the flight-controller UART on the actual Jetson image; `/dev/ttyTHS1` is only the splitter's source default.

```bash
ls -l /dev/ttyTHS* 2>/dev/null
dmesg | grep -iE 'ttyTHS|serial'
python3 -m serial.tools.list_ports -v
```

If needed, add `jetson` to `dialout`, check whether `nvgetty` or another process owns the UART, and log in again or reboot after group changes.

Clone this repository on the Jetson and copy the deployment files:

```bash
git clone https://github.com/narimonjonmurodov/uav-project.git ~/uav-project
mkdir -p ~/uav/mission ~/uav/forwarders
cp -a ~/uav-project/jetson/mission/. ~/uav/mission/
cp -a ~/uav-project/jetson/forwarders/. ~/uav/forwarders/
chmod +x ~/uav/mission/*.sh
```

Configure the **deployed copies**, not the committed source:

| Deployed file | Setting | Required value |
|---|---|---|
| `~/uav/mission/start_mission.sh` | `CAMERA_IP`, `SCRIPT_DIR` | `192.168.144.25`, `/home/jetson/uav/mission` |
| `~/uav/mission/start_transmitter.sh` | `SCRIPT_DIR` | `/home/jetson/uav/mission` |
| `~/uav/mission/run.py` | `RTSP_URL`, `SERIAL_PORT` | `rtsp://192.168.144.25:8554/main.264`; `udpin:127.0.0.1:14551` |
| `~/uav/mission/air_transmitter.py` | `GCS_IP`, `GCS_PORT` | `192.168.144.20`, `5055` |
| `~/uav/forwarders/mav_splitter.py` | `SERIAL_PORT`, `BAUD_RATE` | Confirmed Jetson UART path, `115200` |
| `~/uav/forwarders/esc_forwarder.py` | `SERIAL_PORT`, `UDP_TARGET` | `udpin:127.0.0.1:14550`; `("192.168.144.20", 5056)` |

`run.py` expects `best.engine` beside itself. Use a TensorRT engine compatible with the installed JetPack/TensorRT version; the existing release's engine is not guaranteed to match every Jetson image. The engine is a release asset, not a Git source file.

For first bench checks, launch the configured processes in separate terminals:

```bash
python3 ~/uav/forwarders/mav_splitter.py
python3 ~/uav/forwarders/esc_forwarder.py
bash ~/uav/mission/start_mission.sh
bash ~/uav/mission/start_transmitter.sh
```

The mission wrapper waits for camera reachability before starting `run.py`. After interactive validation, configure optional systemd units with the deployed paths and user `jetson`; the unit definitions are not included here.

If you create boot services, set their `User`, `WorkingDirectory`, and executable paths to match the deployed copies. The example service order is `mav-splitter` before the vision service; the vision service can start after `network-online.target` and `mav-splitter.service`, while the transmitter starts after `network-online.target`. Configure restart behavior for the deployment. These are setup examples, not unit files included in the repository.

The `jetson/systemd/unbuffered-logs.conf` drop-in enables unbuffered Python logging for a systemd service:

```ini
[Service]
Environment=PYTHONUNBUFFERED=1
```

### 3. Configure the ground network and receivers

Use the documented address plan on interfaces connected to the datalink:

| Device | Address |
|---|---|
| Ground PC running both apps | `192.168.144.20/24` |
| Jetson | `192.168.144.10/24` |
| SIYI ZR10 | `192.168.144.25/24` |
| Subnet mask | `255.255.255.0` |

Allow TCP `5055` and UDP `5056` inbound on the ground PC. With Ubuntu's UFW:

```bash
sudo ufw allow 5055/tcp
sudo ufw allow 5056/udp
```

In Unified GCS, configure Jetson SSH as `jetson@192.168.144.10`, configure the camera as `192.168.144.25`, then start the Detections receiver. ESC Telemetry Studio receives on UDP `5056`. A reachable camera or connected GCS does not by itself verify either telemetry path.

### Before each flight

1. Power on the aircraft and datalink, then connect the ground PC.
2. In Unified GCS, check the Detections queue and clear old or test captures if appropriate.
3. Start the Detections receiver before expecting new mission files.
4. Run the pre-flight check for the configured vision service and review any reported reasons. Treat it as a supplementary check only; complete the approved aircraft checklist and operating procedures regardless of the app result.
5. If the field has no internet, download the needed offline map area in advance while connected.

## Bench verification

With propellers removed, check each connection independently. Treat a path as verified only when the receiving application displays new data and the sender logs show the expected destination.

| Path | Check |
|---|---|
| ESCs → CubeOrange | Confirm both UART mappings, script status, ESC identities, and valid `HW26` DataFlash records |
| CubeOrange → Jetson | Splitter opens the confirmed UART at `115200`, receives MAVLink/heartbeat, and forwards to local `14550` and `14551` |
| Jetson → Unified GCS | Start the GCS receiver; transmitter connects to `192.168.144.20:5055`; verify a permitted test detection |
| Jetson → ESC Telemetry Studio | Confirm both ESCs report through Lua; forwarder sends to `192.168.144.20:5056`; verify both dashboard channels |
| Jetson ↔ ZR10 | Verify RTSP at `rtsp://192.168.144.25:8554/main.264`; test gimbal commands on UDP `37260` in a safe area |
| GCS → Jetson | Connect over SSH TCP `22` as `jetson`; verify the intended service logs |

For any flight, follow the aircraft's approved checklist and operating limits, verify control surfaces, propulsion, failsafes, and communications, and inspect camera/gimbal operation. The Unified GCS pre-flight result supplements an aircraft inspection; it does not certify or authorize flight.

## Troubleshooting

| Symptom | First checks |
|---|---|
| No detections in Unified GCS | Start the receiver; check `GCS_IP`, TCP `5055`, firewall, transmitter logs, and mission output folder |
| ESC Telemetry Studio offline | Check splitter output `14550`, forwarder listener/target `192.168.144.20:5056`, firewall, and Studio listener |
| No ESC data or only one ESC | Verify UART harness and levels against manuals; check SERIAL3/4 protocol and baud, scripting-port order, Lua errors, and `HW26` records |
| Tunnel frames do not reach Jetson | Check `ESC_HW_CHAN`, SERIAL2 protocol/baud, TELEM2 wiring, and splitter heartbeat |
| Splitter reports missing/busy UART | Discover the actual device path; check `dialout`, serial-console ownership, `nvgetty`, and other programs using the UART |
| Video unavailable | Check camera power/network, `192.168.144.25`, RTSP `8554`, exact stream URL, and GStreamer-enabled OpenCV |
| Gimbal does not respond | Check ZR10 reachability, UDP `37260`, and camera/network configuration |
| SSH or service page unavailable | Check Jetson IP `192.168.144.10`, SSH TCP `22`, account `jetson`, firewall, and service logs |

## Repository and release contents

```text
uav-project/
├── docs/images/                         README guide illustrations and diagrams
├── Flight-Controler-Ardupilot/          CubeOrange Lua dual-ESC reader
├── Unified GCS/                         Ground application source
├── jetson/
│   ├── mission/                         Vision, camera, and detection transmitter
│   ├── forwarders/                      MAVLink splitter and ESC forwarder
│   └── systemd/                         Python unbuffered-log drop-in
└── esc-telemetry-studio/                ESC dashboard source and screenshots
```

The [v1.0.0 GitHub release](https://github.com/narimonjonmurodov/uav-project/releases/tag/v1.0.0) contains the Unified GCS 1.0.2 installers, ESC Telemetry Studio 1.0.0 installers, and the optional `best.engine` asset. Release binaries are distributed through GitHub Releases and are intentionally not committed to this repository.

## References

- [ArduPilot Lua scripting setup and API](https://ardupilot.org/dev/docs/common-lua-scripts.html)
- [ArduPilot serial port options and logical-to-physical mapping](https://ardupilot.org/copter/docs/common-serial-options.html)
- [CubeOrange documentation](https://ardupilot.org/copter/docs/common-cubeorange-overview.html)
- [SIYI ZR10 user manual](./docs/ZR10_User_Manual_v1_7_08dd0f1b%20%282%29.pdf)
- [MAVLink routing and telemetry setup notes](./docs/MK32UserManualv10-9d28.pdf)
