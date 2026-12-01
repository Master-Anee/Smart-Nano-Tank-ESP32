<div align="center">

<h1>🚰 NANO TANK TRON</h1>

<h3>ESP32-Based Smart Water-Tank Monitoring and Pump-Control System</h3>

<p>
<img src="https://img.shields.io/badge/ESP32-Embedded%20Controller-2563EB?style=for-the-badge" alt="ESP32 embedded controller">
<img src="https://img.shields.io/badge/Arduino-C%2B%2B-00979D?style=for-the-badge" alt="Arduino C++">
<img src="https://img.shields.io/badge/Interface-Local%20Web%20Dashboard-16A34A?style=for-the-badge" alt="Local web dashboard">
<img src="https://img.shields.io/badge/Control-Single%20%7C%20Dual%20Node-7C3AED?style=for-the-badge" alt="Single or dual controller">
</p>

<p><strong>A locally operated embedded system for monitoring two water tanks and managing pump operation with configurable control modes and protective interlocks.</strong></p>

<p>Designed and documented by <strong>Anees Ur Rehman</strong><br>
Mechatronics Engineering, University of Engineering and Technology, Peshawar</p>

</div>
---

## How to use this README draft

This file is ready to copy into the README editor for your GitHub repository. It includes a clearly marked image slot for every one of the 35 project photos. Each slot names the matching source image and explains what the image shows.

For each image block, upload the matching public photo to GitHub and replace the standalone paste-image line with the image Markdown inserted by GitHub, or a repository-relative Markdown image link. Keep the image description directly below it. The image files must be uploaded to the repository for GitHub to display them.

Before making the repository public, review every image and file. One setup screenshot appears to contain a Wi-Fi password; its image slot is clearly marked. Redact that credential before uploading or leave that image out. Do not publish private credentials, personal identifiers, or confidential working files.

---

## Contents

1. [Project overview](#project-overview)
2. [Purpose and objectives](#purpose-and-objectives)
3. [System architecture](#system-architecture)
4. [Supported controller configurations](#supported-controller-configurations)
5. [Sensing system](#sensing-system)
6. [Pump control and operating modes](#pump-control-and-operating-modes)
7. [Protection and fault handling](#protection-and-fault-handling)
8. [User interface and connectivity](#user-interface-and-connectivity)
9. [Hardware overview](#hardware-overview)
10. [Development and manufacturing process](#development-and-manufacturing-process)
11. [Installation, setup, and commissioning](#installation-setup-and-commissioning)
12. [Day-to-day operating guide](#day-to-day-operating-guide)
13. [Maintenance and upkeep](#maintenance-and-upkeep)
14. [Verification and demonstration](#verification-and-demonstration)
15. [Troubleshooting](#troubleshooting)
16. [Limitations and design notes](#limitations-and-design-notes)
17. [Project media and related links](#project-media-and-related-links)
18. [Suggested repository organization](#suggested-repository-organization)
19. [Safety notice](#safety-notice)
20. [License and reuse](#license-and-reuse)
21. [Developer](#developer)

---

## Project overview

Nano Tank Tron is an ESP32-based water-tank monitoring and pump-control system. It observes water levels in an upper storage tank and water availability in a lower/source tank. According to its configured operating mode, fill target, sensor readings, and protection state, the controller can request the pump to fill the upper tank.

The project combines:

- Conductive water-level probes.
- Embedded control logic running on an ESP32.
- A custom controller PCB designed in EasyEDA.
- A relay interface for pump control.
- An OLED display and status LEDs.
- A local Wi-Fi web dashboard.
- Single-controller and dual-controller system configurations.

The upper-tank level is represented by discrete thresholds rather than a continuous depth measurement. The source tank has separate probes for low-water cutoff and refill confirmation. The controller uses these inputs to make pump-control decisions and show the current system state.

The dashboard and core control functions are designed for local operation. The user manual describes direct access through the controller's Wi-Fi access point and access through the same home network. The project does not require an off-site cloud service for normal local monitoring.

### Project at a glance

| Item | Description |
|---|---|
| Project name | Nano Tank Tron |
| Application | Water-tank level monitoring and pump control |
| Main controller | ESP32 development module |
| Upper tank sensing | Four discrete level thresholds |
| Source tank sensing | Low-water cutoff and refill confirmation |
| Control outputs | Pump relay command |
| Local indication | OLED display and status LEDs |
| User interface | Local browser-based dashboard |
| Controller arrangements | Single controller; dual controllers with a wired or wireless inter-controller link |
| PCB design tool | EasyEDA |
| Firmware platform | ESP32 Arduino framework and embedded C++ |

### Main project image

<!-- IMAGE 01 START -->
<div align="center">
<h3>🖼️ IMAGE 01 — Two Nano Tank Tron enclosures</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Both Device in front of Pcb.jpeg`  
**Image description:** two Nano Tank Tron enclosures beside the laptop showing the PCB design.

<!-- IMAGE 01 END -->

---

## Purpose and objectives

The project was developed to combine tank-level indication with automatic pump-management functions. Its objectives include:

- Indicate upper-tank level at 25%, 50%, 75%, and 100% probe thresholds.
- Monitor source-tank water availability before and during pump operation.
- Stop or inhibit pump operation when a configured protection condition is present.
- Allow automatic filling toward a selected target.
- Provide manual and timed pump-control requests through the dashboard.
- Display device status on the controller and in a browser.
- Support installation layouts where upper- and lower-tank sensing are handled by one controller or by two linked controllers.
- Build and demonstrate a complete embedded prototype, including PCB design, controller enclosure, display, indicators, and dashboard.

---

## System architecture

The control system can be understood as five stages:

1. **Sensing:** Conductive probes report wet or dry states at selected tank heights.
2. **Interpretation:** The ESP32 converts probe states into a discrete tank level and source-tank safety state.
3. **Decision:** The firmware checks operating mode, target level, sensor consistency, source-water permission, emergency state, and other configured protections.
4. **Actuation:** If a pump run is requested and all required conditions permit it, the controller commands the relay interface.
5. **Feedback:** The OLED, LEDs, and local dashboard report the state and relevant messages.

In a dual-controller installation, the upper-tank controller provides tank information to the pump-control controller through the selected wired or wireless link. The pump-control side must use current peer information for safe control decisions.

### Functional flow

Upper-tank probes → level interpretation → control and protection checks → pump relay command  
Source-tank probes → water-availability checks ────────────────────────┘  
Controller state → OLED, status LEDs, and local web dashboard

---

## Supported controller configurations

The project supports single and dual controller arrangements. Select the arrangement that matches the installed hardware and configure both linked controllers consistently.

### Single-controller configuration

One ESP32 controller reads the upper-tank and source-tank probes, evaluates the control and safety conditions, and commands the pump relay. The standard installation described in the user manual uses one controller, one upper tank, one source tank, and one pump.

### Dual-controller configuration with a wired link

Two controller units divide the sensing and control work. Their status is exchanged over the wired inter-controller connection used by that hardware build. The exact cable, connector, electrical interface, and configuration must follow the matching hardware revision and wiring documentation.

### Dual-controller configuration with a wireless link

Two controller units exchange tank-status information wirelessly. The upper-tank side reports its readings; the pump-control side uses peer status as part of its permission checks. When peer data is unavailable or stale, the firmware applies its communication-loss protection behavior and blocks unsafe new starts.

### Configuration comparison

| Configuration | Controller count | Inter-controller connection | Typical role split |
|---|---:|---|---|
| Single | 1 | Not applicable | One unit handles both tank sensors and pump control |
| Dual, wired | 2 | Wired link, as built | One unit monitors the upper tank; the pump-side unit handles source-tank checks and pump authority |
| Dual, wireless | 2 | Wireless link | One unit reports upper-tank status; the pump-side unit handles source-tank checks and pump authority |

The user interface, node roles, and available options depend on the selected configuration and firmware revision. Do not connect or configure two units by guessing: follow the correct diagram and verify the role assigned to each device.

### Configuration images

<!-- IMAGE 02 START -->
<div align="center">
<h3>🖼️ IMAGE 02 — Single enclosure showing the display</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Single Device for both Tanks.jpeg`  
**Image description:** single enclosure showing the display used for a two-tank arrangement.

<!-- IMAGE 02 END -->

<!-- IMAGE 03 START -->
<div align="center">
<h3>🖼️ IMAGE 03 — Upper-tank wireless node enclosure</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Wireless Upper Tank Device.jpeg`  
**Image description:** upper-tank wireless node enclosure.

<!-- IMAGE 03 END -->

<!-- IMAGE 04 START -->
<div align="center">
<h3>🖼️ IMAGE 04 — Lower-tank wireless node enclosure</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/WireLess Lower Tank Device.jpeg`  
**Image description:** lower-tank wireless node enclosure.

<!-- IMAGE 04 END -->

---

## Sensing system

### Upper storage tank

Four conductive probes represent nominal level thresholds:

| Probe | Nominal threshold | Function |
|---|---:|---|
| 25% probe | 25% | Low-level threshold used by automatic refill logic |
| 50% probe | 50% | Intermediate level indication |
| 75% probe | 75% | Intermediate level indication |
| 100% probe | 100% | Full-level threshold and target indication |

The firmware derives the displayed upper-tank percentage from the highest valid wet probe. This is a discrete estimate based on probe positions; it is not a continuous water-depth measurement.

When a higher probe indicates wet while a required lower probe indicates dry, the pattern can be treated as an inconsistent sensor condition. Check probe heights, connections, moisture, and wiring before returning the system to normal operation.

### Lower/source tank

The source tank uses two sensing points:

| Probe | Purpose |
|---|---|
| Lower cutoff probe | Detects low source-water availability; can block a pump start and stop an active run |
| Upper refill-confirmation probe | Confirms source-water recovery before the controller permits a new run |

The two tank commons are separate sensing references. They must remain connected to their designated sensor circuits; they are not building earth, protective earth, or mains neutral.

After a low-water cutoff, the controller uses a refill-confirmation sequence to avoid restarting solely because the lower probe becomes wet again. The user manual describes observing the refill probe dry and then confirming it wet while the lower cutoff probe is wet. The firmware requires multiple consecutive wet samples for refill confirmation.

### Sensor wiring reference

The manual's standard wire-color reference is:

| Tank circuit | Wire marking in the standard guide | Probe role |
|---|---|---|
| Upper tank | Black | Upper-tank common |
| Upper tank | Red | 25% |
| Upper tank | White | 50% |
| Upper tank | Yellow | 75% |
| Upper tank | Orange | 100% |
| Lower/source tank | Red | Lower-tank common |
| Lower/source tank | White | Low-water cutoff |
| Lower/source tank | Black | High-level refill confirmation |

Some units may use a marked white multi-core cable instead of the solid wire colors. Product labels and the cable markings on the actual unit take precedence. Never identify an unknown wire by color alone.

### Probe and display images

<!-- IMAGE 05 START -->
<div align="center">
<h3>🖼️ IMAGE 05 — Upper-tank unit and its sensor</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Upper Nano Tank Tron.jpeg`  
**Image description:** upper-tank unit and its sensor cable.

<!-- IMAGE 05 END -->

<!-- IMAGE 06 START -->
<div align="center">
<h3>🖼️ IMAGE 06 — Controller enclosure with its OLED</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Lower Tank Tron.jpeg`  
**Image description:** controller enclosure with its OLED and attached cables.

<!-- IMAGE 06 END -->

<!-- IMAGE 07 START -->
<div align="center">
<h3>🖼️ IMAGE 07 — Second view of the controller</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Lower Tank Tron 1.jpeg`  
**Image description:** second view of the controller enclosure and display.

<!-- IMAGE 07 END -->

<!-- IMAGE 08 START -->
<div align="center">
<h3>🖼️ IMAGE 08 — Close-up of the OLED tank-status</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Nano Tank Tron Dispaly.jpeg`  
**Image description:** close-up of the OLED tank-status graphic.

<!-- IMAGE 08 END -->

<!-- IMAGE 09 START -->
<div align="center">
<h3>🖼️ IMAGE 09 — Upper-tank enclosure and cable layout</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/upper Tank Device Circuit Comparision on pcb printred on paper.jpeg`  
**Image description:** upper-tank enclosure and cable layout over a printed design reference.

<!-- IMAGE 09 END -->

---

## Pump control and operating modes

### Automatic mode

In AUTO mode, the controller evaluates the upper-tank level and the source-tank protections. A fresh device can perform an initial fill toward the selected target when the required checks permit it. For later cycles, the documented automatic refill threshold is below 25%, and the pump stops at the selected target or when a safety condition requires a stop.

Available targets documented in the user manual are 0%, 25%, 50%, 75%, and 100%. Target 0 disables normal filling. The 25% option may be disabled in some device configurations.

### Manual mode

In MANUAL mode, an operator can request pump operation through the dashboard. A manual request remains subject to source-tank permission, sensor validity, emergency state, target configuration, and other protection logic. MANUAL mode does not mean that safety checks are bypassed.

### Timed manual run

A timed run stops when its selected duration expires or when a protection condition requires a stop. The user manual documents a duration range of 1 to 180 minutes, with 5 minutes as the default duration. This is a countdown run; it is not a daily or weekly clock schedule.

### Emergency STOP

Emergency STOP commands the pump off, cancels an active timed request, and latches a block against normal automatic starts until the stop state is deliberately reset. Resetting the latch does not bypass the normal safety checks.

### Emergency ON

Emergency ON is a supervised target override, not an unrestricted pump command. It does not override critical states such as Emergency STOP, source-tank lockout, invalid sensor state, a latched fill-progress fault, or required fresh peer information.

### Pump-control sequence

1. Read and validate the tank probes.
2. Determine the upper-tank threshold and source-tank condition.
3. Check whether the selected mode and target call for filling.
4. Confirm that all required local and, in dual mode, peer-data protections permit operation.
5. Command the relay only when the start request is permitted.
6. Continue checking sensors and protection states while the pump is running.
7. Stop at the selected target, timer expiry, emergency command, cutoff, fault, or other stop condition.

### Fill-progress monitoring

The firmware includes a fill-progress monitor for transitions between the discrete level stages. The monitor counts accumulated pump-on time and pauses while the pump is off. The documented default stage timeout is 60 minutes, configurable from 1 to 240 minutes through restricted settings. If a stage times out without the next expected probe transition, the controller stops the pump and latches a fill-progress fault.

A fill-progress fault should be investigated before it is acknowledged. Check the source-water supply, pump, pipework, leaks, probe mounting, and sensor wiring.

### Control and firmware images

<!-- IMAGE 10 START -->
<div align="center">
<h3>🖼️ IMAGE 10 — Firmware open in the development</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/Nano Tank Tron IDE code Snipt.jpeg`  
**Image description:** firmware open in the development environment beside the prototype.

<!-- IMAGE 10 END -->

<!-- IMAGE 11 START -->
<div align="center">
<h3>🖼️ IMAGE 11 — Dashboard controls for modes, fill</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/All Auto,Manual,target,timer Settings.jpeg`  
**Image description:** dashboard controls for modes, fill target, and timed operation.

<!-- IMAGE 11 END -->

<!-- IMAGE 12 START -->
<div align="center">
<h3>🖼️ IMAGE 12 — Dashboard animation illustrating the tank</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Live Animation.jpeg`  
**Image description:** dashboard animation illustrating the tank and pump state.

<!-- IMAGE 12 END -->

<!-- IMAGE 13 START -->
<div align="center">
<h3>🖼️ IMAGE 13 — Dashboard view of live readings</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Live Data.jpeg`  
**Image description:** dashboard view of live readings and control state.

<!-- IMAGE 13 END -->

---

## Protection and fault handling

The project uses the sensor and communication states as part of the pump permission logic. Important protections described by the manual and firmware include:

- **Upper-probe consistency:** Inconsistent wet/dry ordering can be treated as a sensor fault.
- **Source-tank low-water cutoff:** A dry cutoff probe can block a new run and stop the active pump.
- **Refill confirmation:** Water returning to the lower probe alone may not be enough to clear a cutoff latch; the refill confirmation sequence must be satisfied.
- **Emergency STOP latch:** Normal pump requests stay blocked until deliberate reset.
- **Fill-progress watchdog:** Failure to reach the next expected tank threshold within its configured pump-on time stops the pump and latches a fault.
- **Dual-controller freshness:** Stale or missing peer status prevents a new start. The firmware includes a short grace behavior for an already-running run after communication loss, subject to local safety checks; fresh peer status is required for safe recovery.
- **Unexpected-reset behavior:** Firmware includes startup handling intended to keep the pump off after certain unexpected reset or fault conditions until an explicit safe start is requested.

A blocked pump start may be a deliberate protection response. Read the dashboard system message and correct the underlying condition rather than forcing operation.

---

## User interface and connectivity

### OLED and status LEDs

The local display provides operating mode, tank graphics or level information, pump state, and health/connectivity indicators. The physical indicator LEDs provide local pump, upper-level, and source-tank status. Indicator behavior and meanings are described in the user manual.

### Local web dashboard

The browser dashboard is used to view current tank and source status, pump state, operating mode, selected target, system messages, and supported settings. Dashboard controls send requests to the controller; the firmware still validates those requests against the safety logic.

### Direct connection to the device

1. Power the controller and wait for startup.
2. Join the controller's Wi-Fi access point using the device name and serial number shown on the unit.
3. If the phone or computer says the network has no Internet, stay connected to the device network.
4. Open the local dashboard at the address documented in the manual: 192.168.4.1/dashboard.
5. Sign in with the current device credentials.
6. Change factory credentials before normal use, and do not publish credentials in the README or screenshots.

### Home Wi-Fi connection

The manual documents connecting the controller to a 2.4 GHz home Wi-Fi network from the dashboard's wireless settings. After connection, a phone or computer on the same home network can use the device's local .local address or the controller's local IP address. The device access point remains available according to the configured firmware behavior.

The dashboard is local-network only. This project does not document cloud access, a mobile app service, or remote access over the public Internet.

### Dashboard and setup images

<!-- IMAGE 14 START -->
<div align="center">
<h3>🖼️ IMAGE 14 — Nano Tank Tron dashboard landing</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/DashBoard.jpeg`  
**Image description:** Nano Tank Tron dashboard landing page.

<!-- IMAGE 14 END -->

<!-- IMAGE 15 START -->
<div align="center">
<h3>🖼️ IMAGE 15 — Dashboard navigation showing its available</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/All Tabs.jpeg`  
**Image description:** dashboard navigation showing its available sections.

<!-- IMAGE 15 END -->

<!-- IMAGE 16 START -->
<div align="center">
<h3>🖼️ IMAGE 16 — Device settings and configuration screen</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Device Settings.jpeg`  
**Image description:** device settings and configuration screen.

<!-- IMAGE 16 END -->

<!-- IMAGE 17 START -->
<div align="center">
<h3>🖼️ IMAGE 17 — Wireless connectivity screen showing the</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Wifi Connected.jpeg`  
**Image description:** wireless connectivity screen showing the controller's connection status.

<!-- IMAGE 17 END -->

<!-- IMAGE 18 START -->
<div align="center">
<h3>🖼️ IMAGE 18 — Dashboard login page and local</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Device Login  search nanotanktron.local in chrome.jpeg`  
**Image description:** dashboard login page and local browser address.

<!-- IMAGE 18 END -->

<!-- IMAGE 19 START -->
<div align="center">
<h3>🖼️ IMAGE 19 — Laptop displaying the dashboard beside</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Dashboard/Nano Tank TRon Live Dashboard.jpeg`  
**Image description:** laptop displaying the dashboard beside the physical controller.

<!-- IMAGE 19 END -->

<!-- IMAGE 20 START -->
<div align="center">
<h3>🖼️ IMAGE 20 — Browser access to the dashboard</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device Installing & Setting/Accessing Device Through Home Wifi.jpg`  
**Image description:** browser access to the dashboard over the home network.

<!-- IMAGE 20 END -->

<!-- IMAGE 21 START -->
<div align="center">
<h3>🖼️ IMAGE 21 — Dashboard network selection and scan</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device Installing & Setting/Connecting to Home Wifi.jpg`  
**Image description:** dashboard network selection and scan controls.

<!-- IMAGE 21 END -->

<!-- IMAGE 22 START -->
<div align="center">
<h3>🖼️ IMAGE 22 — Phone Wi-Fi setup screens</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device Installing & Setting/Device Connection.jpg`  
**Image description:** phone Wi-Fi setup screens.

> **Privacy check:** this source screenshot appears to show a Wi-Fi password. Redact the password before uploading this image publicly, or omit the image.





<!-- IMAGE 22 END -->

---

## Hardware overview

The prototype shown in the project media includes the following functional parts:

| Subsystem | Role |
|---|---|
| ESP32 module | Reads probe inputs, runs control logic, communicates with the dashboard and optional peer controller |
| Upper-tank probes | Represent four upper-tank level thresholds |
| Source-tank probes | Provide low-water cutoff and refill confirmation |
| Custom PCB | Organizes the controller module, probe interfaces, relay control, display/indicator connections, and external wiring |
| Relay interface | Provides the pump switching command; the actual relay and pump ratings must match the installed equipment |
| OLED display | Shows local mode and system/tank status |
| Indicator LEDs | Provide local pump, level, and source-tank indication |
| Enclosure and cable routing | Protect the controller and organize its field connections |

### Firmware GPIO reference

The following assignments were identified in the project firmware and documentation. Treat this as a revision-specific design reference, not a substitute for the labels and schematic for the physical board. Confirm the exact revision before wiring or servicing a device.

| Signal | ESP32 GPIO | Notes |
|---|---:|---|
| Upper tank 25% probe | 32 | Conductive probe input |
| Upper tank 50% probe | 33 | Conductive probe input |
| Upper tank 75% probe | 25 | Conductive probe input |
| Upper tank 100% probe | 26 | Conductive probe input |
| Source tank lower cutoff | 27 | Conductive probe input |
| Source tank upper refill confirmation | 4 | Conductive probe input |
| Pulsed sensing common | 23 | Probe reference control |
| Pump relay control | 18 | Active-low relay output in the documented firmware |
| OLED SDA | 21 | I²C data |
| OLED SCL | 22 | I²C clock |
| Pump status indicator | 12 | GPIO12 is an ESP32 boot-strapping pin; verify startup behavior in the final hardware |
| Upper level indicators | 13, 14, 16, 17 | 25%, 50%, 75%, and 100% indications |
| Source-tank indicator | 19 | Source-tank status |

Do not copy this table to wire a different PCB revision without checking the matching schematic and product labels. GPIO12 and active-low relay startup behavior require particular attention in hardware validation.

### PCB and assembly images

<!-- IMAGE 23 START -->
<div align="center">
<h3>🖼️ IMAGE 23 — Full PCB layout in EasyEDA</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/PCB_Design_EasyEDA1.jpg`  
**Image description:** full PCB layout in EasyEDA.

<!-- IMAGE 23 END -->

<!-- IMAGE 24 START -->
<div align="center">
<h3>🖼️ IMAGE 24 — Close view of the PCB</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/PCB_Design_EasyEDA2.jpg`  
**Image description:** close view of the PCB artwork, component outlines, connector pads, and labels.

<!-- IMAGE 24 END -->

<!-- IMAGE 25 START -->
<div align="center">
<h3>🖼️ IMAGE 25 — Paper printout used as a</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Checking PCB On Paper.jpeg`  
**Image description:** paper printout used as a physical size and placement reference.

<!-- IMAGE 25 END -->

<!-- IMAGE 26 START -->
<div align="center">
<h3>🖼️ IMAGE 26 — Manufactured PCB shown beside the</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/PCB Received.jpeg`  
**Image description:** manufactured PCB shown beside the design on a laptop.

<!-- IMAGE 26 END -->

<!-- IMAGE 27 START -->
<div align="center">
<h3>🖼️ IMAGE 27 — Second view of the manufactured</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/PCB Received 1.jpeg`  
**Image description:** second view of the manufactured board and its design comparison.

<!-- IMAGE 27 END -->

<!-- IMAGE 28 START -->
<div align="center">
<h3>🖼️ IMAGE 28 — Assembled PCB with ESP32 module</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Components Solder On PCB 1.jpeg`  
**Image description:** assembled PCB with ESP32 module, relay, and components installed.

<!-- IMAGE 28 END -->

<!-- IMAGE 29 START -->
<div align="center">
<h3>🖼️ IMAGE 29 — Angled view of the assembled</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Components Solder On PCB 2.jpeg`  
**Image description:** angled view of the assembled PCB.

<!-- IMAGE 29 END -->

<!-- IMAGE 30 START -->
<div align="center">
<h3>🖼️ IMAGE 30 — Additional close view of component</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Components Solder On PCB 3.jpeg`  
**Image description:** additional close view of component placement.

<!-- IMAGE 30 END -->

<!-- IMAGE 31 START -->
<div align="center">
<h3>🖼️ IMAGE 31 — Side view of the assembled</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/PCB/Components Solder On PCB 4.jpeg`  
**Image description:** side view of the assembled board and terminal blocks.

<!-- IMAGE 31 END -->

<!-- IMAGE 32 START -->
<div align="center">
<h3>🖼️ IMAGE 32 — Enclosure placed on the printed</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/pcb printred on paper 1.jpeg`  
**Image description:** enclosure placed on the printed board-layout reference.

<!-- IMAGE 32 END -->

<!-- IMAGE 33 START -->
<div align="center">
<h3>🖼️ IMAGE 33 — Controller enclosure and wiring positioned</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/pcb printred on paper 2.jpeg`  
**Image description:** controller enclosure and wiring positioned over a printed reference.

<!-- IMAGE 33 END -->

<!-- IMAGE 34 START -->
<div align="center">
<h3>🖼️ IMAGE 34 — Controller and attached cables shown</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device/pcb printred on paper3.jpeg`  
**Image description:** controller and attached cables shown on the printed design sheet.

<!-- IMAGE 34 END -->

---

## Development and manufacturing process

The prototype development moved through requirements, PCB design, fit checking, fabrication, assembly, firmware integration, and demonstration. The sequence below describes a careful repeatable workflow. Use the matching board schematic, firmware revision, product labels, and installation manual at every stage.

### 1. Define requirements and operating states

- Identify the upper storage tank, the lower/source tank, and the pump that transfers water between them.
- Decide whether the installation uses one controller or two linked controllers.
- Define the four upper-tank probe heights and the lower-tank cutoff and refill-confirmation points.
- List normal operating modes, selectable fill targets, timer behavior, fault states, and the conditions that must keep the pump off.
- Draw the tank arrangement and record which controller owns each sensor and the pump relay in a dual-node build.

### 2. Plan the sensors and field wiring

- Mark the physical location and height of each probe before installing it.
- Give each probe and cable a clear label that matches the controller terminal and firmware input.
- Keep the upper-tank and source-tank sensing commons on their designated separate sensor circuits.
- Plan cable routes that protect low-voltage sensor wiring from moisture, abrasion, and pump or mains wiring.
- Confirm all connections against the actual unit's labels and the correct revision of the wiring guide; do not rely on wire color alone.

### 3. Design and review the electronics

- Use the EasyEDA design to organize the ESP32 module, sensor inputs, relay command, OLED connection, status indicators, power interfaces, and external terminals.
- Review each symbol, footprint, connector orientation, pin assignment, and board label against the intended parts and firmware.
- Check board clearances, power paths, connector ratings, and separation requirements against the actual supply and applicable electrical design rules.
- Treat the GPIO table in this README as revision-specific. Confirm the physical board schematic before manufacturing or servicing.
- Save and review the source design and manufacturing outputs for the intended PCB revision before ordering a board.

### 4. Print and check the PCB layout

- Print the layout at its intended scale using the PCB design or fabrication output.
- Place the intended modules, connectors, and enclosure features against the printout.
- Check board outline, mounting points, component footprints, terminal access, cable direction, and clearance around the enclosure.
- Correct any mismatch in the PCB design before submitting the fabrication files. The paper check is a mechanical review, not an electrical test.

### 5. Inspect the fabricated PCB

- Compare the received board with the approved design and board revision.
- Inspect the outline, drilled holes, copper, solder mask, connector labels, and visible manufacturing defects.
- Do not populate a board with damaged pads, incorrect holes, or a revision that does not match its firmware and wiring documentation.

### 6. Assemble and inspect the board

- Assemble the board using the bill of materials and assembly orientation for that revision.
- Check polarity, orientation, connector placement, ESP32 seating, solder bridges, cold joints, and exposed copper.
- Use suitable inspection and continuity checks before connecting power.
- Keep the pump and hazardous-voltage wiring disconnected during initial controller checks.

### 7. Prepare and load the firmware

- Use the firmware source intended for the exact controller and PCB revision.
- Build with the ESP32 Arduino framework and the libraries or board packages specified by that source; their exact versions are not listed in this README and should not be guessed.
- Confirm the board selection, serial port, pin assignments, controller role, and single/dual configuration before uploading.
- Do not add real Wi-Fi passwords or private device credentials to public source files.
- After upload, confirm normal startup, OLED and LED behavior, sensor readings, and a safe pump-off state before connecting a pump.

### 8. Fit the enclosure and assemble the prototype

- Secure the board and modules using the mounting arrangement intended for the enclosure.
- Route and label the probe, power, display, network, and relay-side connections.
- Provide strain relief and protect cable entries and electronics from water, dust, and accidental contact.
- Keep the low-voltage controller area and hazardous-voltage pump circuit arranged according to the product design and applicable electrical requirements.

### 9. Integrate and commission the complete system

- Have a qualified electrician install and verify the mains supply and pump switching circuit.
- Check each tank probe and the dashboard state before allowing a pump run.
- Verify source-tank cutoff, refill confirmation, target stopping, manual protections, timed stop, Emergency STOP, and any selected inter-controller link behavior.
- Record the hardware revision, firmware revision, configuration, test conditions, and observed results.
- Do not describe a test as successful unless it was actually performed and its result was recorded.

### 10. Document the finished build

- Photograph the PCB design, paper fit check, delivered board, assembly, enclosure, installation, display, and dashboard.
- Remove or redact credentials and private information from screenshots before adding them to a public repository.
- Link public documentation and demonstrations only after checking their sharing permissions and contents.

The supplied project photos and videos document parts of this process. They do not replace a complete engineering test report, electrical certification, or verification of every fault and operating case.

---

## Installation, setup, and commissioning

The controller is intended to be installed using the connection labels and wiring guide for the exact product revision.

<!-- IMAGE 35 START -->
<div align="center">
<h3>🖼️ IMAGE 35 — Installation wiring overview showing the</h3>
</div>

**⬇️ PASTE IMAGE HERE ⬇️**

**Source image:** `Images/Device Installing & Setting/NanoTankTron Installation.jpg`  
**Image description:** installation wiring overview showing the controller, upper tank probes, source tank probes, and pump.

<!-- IMAGE 35 END -->

### Before installation

- Identify the controller revision, supply requirements, input/output labels, and matching wiring diagram.
- Isolate electrical power before connecting or changing sensor wiring.
- Mount probes at their intended heights and confirm their order.
- Keep sensor wiring protected from moisture and mechanical damage.
- Keep sensor wiring separated from pump and mains wiring where practicable.
- Confirm that the upper-tank common and source-tank common remain separate.

### Step-by-step physical installation

1. **Confirm the configuration:** identify whether the build is single-controller or dual-controller, and record the role and link type for each unit.
2. **Choose a suitable controller location:** mount the enclosure securely in a dry, protected, accessible place that meets the actual product's environmental and electrical ratings.
3. **Mount the tank probes:** install the upper probes in ascending 25%, 50%, 75%, and 100% order. Mount the source-tank cutoff and refill-confirmation probes at the intended heights in the correct tank.
4. **Label the cables:** mark the tank, probe role, and controller end of each cable before landing it on a terminal.
5. **Route and secure the wiring:** protect cables from water, heat, sharp edges, moving parts, and mechanical strain. Keep sensor wiring separated from pump and mains wiring where practicable.
6. **Connect only to the matching revision:** with electrical power isolated, follow the unit labels and the product-specific diagram. Keep upper and source sensing commons separate.
7. **Complete pump and mains connections:** have a qualified electrician size, connect, protect, and verify these circuits for the actual pump, relay, supply, enclosure, and local requirements.
8. **Inspect before energizing:** check terminal tightness, cable entry, enclosure closure, probe order, separation, and that no tools or loose conductors remain.

Do not use a photograph or the GPIO summary as a substitute for the wiring diagram for your hardware revision.

### Sensor commissioning

1. With power isolated, inspect each connection against the applicable wiring diagram.
2. Restore power only after the electrical installation has been inspected.
3. Review the sensor indications on the OLED or dashboard.
4. Test the upper probes one at a time and confirm the intended level order.
5. Test both source-tank probes independently.
6. Check that inconsistent or disconnected sensor states are visible as a fault or warning.
7. Confirm that the pump is initially off and that a new run is blocked when source-water permission is absent.
8. Confirm normal stopping behavior at the selected target and at the configured cutoff.
9. Verify Emergency STOP and reset behavior before routine operation.
10. In a dual build, confirm the node roles and link freshness before enabling pump operation.
11. Verify that the pump remains off whenever source-water permission is absent or a required sensor/link state is invalid.
12. Test stop and reset behavior under a controlled setup before the system is left for routine operation.

### Device network and dashboard setup

1. **Begin with direct access:** power the controller and connect a phone or computer to the device's Wi-Fi access point using the current credentials provided for that unit.
2. **Open the local dashboard:** browse to <code>http://192.168.4.1/dashboard</code> while connected directly to the controller.
3. **Sign in and protect access:** use the credentials for that device, then change factory/default credentials if the firmware supports it. Never put a live password in this README or a public screenshot.
4. **Select the correct controller arrangement:** for one unit, configure the single-controller setup. For two units, assign the upper-tank and pump-side roles consistently and select the built-in wired or wireless link mode that matches the hardware.
5. **Set up home Wi-Fi if desired:** use the dashboard's network settings to join the intended 2.4 GHz network. After connection, access the controller from a device on the same local network using its configured <code>.local</code> name or local IP address.
6. **Check the live values:** confirm upper level, source availability, pump state, selected mode, target, and system messages agree with the physical installation.
7. **Confirm safe behavior:** verify that the dashboard reports missing, inconsistent, or stale sensor/link states and that the pump remains inhibited when a required safety condition is not met.

Dashboard labels and settings may vary by firmware revision. The device provides a local-network interface; cloud or off-site access is not documented.

Mains input and pump wiring must be made and verified by a qualified electrician. This README is a project overview, not a field wiring instruction for hazardous-voltage connections. Use the actual product ratings, enclosure details, local code, and full installation manual.

---

## Day-to-day operating guide

### Before a normal run

1. Confirm that the controller enclosure is closed, dry, and undamaged.
2. Check the OLED or dashboard for upper-tank level, source-water status, pump state, controller role/link status, and any active warning or latched fault.
3. If readings do not agree with the physical tanks, keep the pump disabled and investigate the sensors or wiring.
4. Confirm the selected mode and target are appropriate for the installation.

### Run in AUTO mode

1. Select AUTO in the dashboard.
2. Choose an enabled fill target: 25%, 50%, 75%, or 100%. The 0% target disables normal filling. A 25% target may be unavailable in some configurations.
3. On a fresh/initial fill, the controller may fill toward the selected target if all safety checks pass.
4. For later refill cycles, the documented automatic start threshold is below 25%.
5. The controller should stop at the selected target or sooner if a safety condition, fault, Emergency STOP, or other configured stop condition occurs.
6. Watch the displayed status during the run. The displayed percentage is based on discrete probe thresholds, not a continuous depth sensor.

### Request a MANUAL run

1. Select MANUAL only when an operator is supervising the system.
2. Request pump operation in the dashboard.
3. Confirm that the dashboard indicates the request was accepted and that sensor and source-water states are valid.
4. MANUAL remains subject to controller protections; it does not force the pump past an interlock.
5. Stop the request when the task is complete and confirm that the pump state returns to off.

### Use a timed manual run

1. Select the timed-run duration supported by the firmware, from 1 to 180 minutes; the documented default is 5 minutes.
2. Start the timed request and confirm the countdown/status in the dashboard.
3. The timer is a run duration, not a calendar or repeating schedule.
4. The run should stop when the countdown expires or earlier if a protective stop condition occurs.

### Use Emergency STOP and recover safely

1. Trigger Emergency STOP to command the pump off and latch out normal requests.
2. Confirm the pump-off state on the controller/dashboard.
3. Find and correct the cause of the stop or fault before attempting recovery.
4. Reset the stop latch only through the intended dashboard control and only after it is safe to resume.
5. Confirm normal interlocks still permit operation before issuing another request.
6. Emergency ON is a supervised target override and is not permission to ignore source-tank, sensor, emergency-stop, fill-progress, or required peer-link protections.

### End a normal operating session

- Confirm the pump is off when no filling is required.
- Leave the controller in the intended operating mode and target for the site.
- Review any warning or fault shown on the display/dashboard; do not dismiss an unexplained condition.
- Record recurring sensor, link, or pump issues for inspection.

---

## Maintenance and upkeep

Maintenance is specific to the installed hardware, water quality, environment, and local electrical rules. Use the product manual and isolate electrical power before inspection or servicing.

- Periodically inspect the enclosure, cable entries, connectors, mounting, and visible wiring for moisture, damage, looseness, or corrosion.
- Check probe mounting and physical heights if level indications become inconsistent.
- Review dashboard warnings and investigate recurring fill-progress or communication faults.
- Keep the controller dry and unobstructed; do not open a sealed unit unless qualified and authorized.
- Have a qualified electrician inspect pump and mains wiring at the interval required for the installation.
- After any repair or firmware/configuration change, repeat the relevant sensor, pump-off, cutoff, target, timer, emergency-stop, and link checks before unattended use.

---

## Verification and demonstration

The project media includes a short paper-layout check, PCB unboxing, and a working-device demonstration. These are useful build-history and prototype-demonstration records.

A complete validation record should separately document the test setup, firmware and hardware revision, expected result, observed result, date, and pass/fail outcome. Do not present an unperformed test as passed.

| Verification area | Example acceptance observation |
|---|---|
| Upper tank probes | Each probe changes the displayed threshold correctly |
| Source-tank cutoff | A dry cutoff state prevents a new pump start and stops a run as configured |
| Refill confirmation | The configured refill sequence is required before a new start |
| AUTO mode | Pump request follows the selected target and automatic refill threshold |
| MANUAL mode | Manual request is accepted only when protections permit it |
| Timed run | Run ends at timer expiry or earlier if a protection condition occurs |
| Emergency STOP | Relay command goes off and normal start remains latched out until reset |
| Sensor fault | Inconsistent probe states produce a warning/fault and safe pump behavior |
| Fill-progress monitor | Missing level transition within configured time stops the pump and latches the fault |
| Dashboard | Displayed readings and system messages match controller states |
| Dual wired link | Roles, wiring, data freshness, and link-loss behavior are verified for the selected build |
| Dual wireless link | Peer pairing, fresh status, link loss, recovery, and safe pump behavior are verified |
| Startup behavior | Relay remains off during initialization and after applicable fault resets |

The working-device video shows a prototype and dashboard demonstration. It is not, by itself, evidence of formal certification, long-term reliability, or completion of every item in this table.

---

## Troubleshooting

| Symptom | Possible cause | Safe next step |
|---|---|---|
| Pump does not start | Source tank not confirmed, selected target disables filling, manual/AUTO mode mismatch, emergency latch, stale dual link, or a sensor/fill fault | Read the dashboard message and check the displayed probe states before retrying |
| Pump stops unexpectedly | Source cutoff, target reached, timed run ended, Emergency STOP, fill-progress timeout, sensor fault, or peer-link protection | Identify the stop reason in the dashboard and inspect the relevant source, probe, pump, pipework, or communications |
| Upper tank level appears incorrect | Probe heights out of order, open/shorted wiring, wet connector, or inconsistent probe state | Isolate power and inspect probe order, connections, cable condition, and water contact |
| Source tank prevents operation | Cutoff probe dry, refill probe not confirmed, or refill latch waiting for the required sequence | Restore source water and complete the documented refill confirmation sequence |
| Dashboard cannot be reached | Phone is not on controller AP or same home network, wrong local address, changed device name, or changed credentials | Join the device network or same router and use the current device address |
| Device does not appear on home Wi-Fi | Home network may not be 2.4 GHz, router may be out of range, or credentials may be incorrect | Use the device AP to retry network setup; the manual specifies 2.4 GHz Wi-Fi |
| Dual system reports link loss | Peer device is off, pairing/role is wrong, device is out of range, wiring is disconnected, or peer data is stale | Check both units, selected roles, and the wired/wireless link configuration |
| Fill-progress fault appears | Expected water-level transition did not occur within the configured pump-on time | Inspect source supply, pump, pipework, leak condition, and probes before clearing the fault |
| OLED or indicators do not match dashboard | Local display update, wiring, configuration, or communication issue | Compare the live sensor state and system message; inspect only with power isolated |
| Pump relay behavior is unexpected at startup | Relay interface polarity, wiring, GPIO startup behavior, or hardware revision mismatch | Keep pump power isolated and have a qualified technician verify the matching schematic and relay interface |

Do not bypass an interlock to force a pump run. If the displayed sensor state does not match the physical installation, keep the pump disabled until the cause is found.

---

## Limitations and design notes

- Tank level is inferred from discrete conductive probes; it is not a calibrated continuous measurement.
- The dashboard's pump animation represents controller/pump-command state. It should not be interpreted as measured water flow unless a flow sensor has been added and validated.
- The local dashboard is intended for the controller access point or the same local network. Cloud and off-site access are not documented.
- Wireless dual-controller behavior depends on pairing, assigned roles, signal quality, and fresh peer status.
- Wired dual-controller details depend on the particular hardware revision and its wiring documentation.
- Electrical ratings and protective-earthing arrangements must be verified from the physical product label and installation design.
- The project is a prototype engineering system, not a certified industrial pump controller.
- Runtime settings, dashboard options, and some maintenance controls may vary by firmware release.
- No complete test report or certification evidence is included in this README draft.

---

## Project media and related links

All links below are the Google Drive links supplied by the project owner. Access depends on each folder's Google Drive sharing settings. If a link asks for permission, the folder owner must grant the intended audience viewer access.

| Resource | Link |
|---|---|
| User manual and documents | https://drive.google.com/drive/folders/1praNxHYyrrGUPNPyIvxIXTlMfx6yrW6l?usp=drive_link |
| Project images | https://drive.google.com/drive/folders/12XSSQZh49fKUnTtyKKh2mon5g22oe2Tw?usp=drive_link |
| Project videos: paper PCB check, PCB unboxing, and working-device demonstration | https://drive.google.com/drive/folders/1nbLcSd78o-stb8ZVPlKBmjEF-ONd9-fE?usp=drive_link |
| Other FYP project | https://drive.google.com/drive/folders/1jNq4hGeBd0mo_9_zX875OO-P09NawR9b?usp=drive_link |

### Project image gallery

The README contains 35 numbered image blocks grouped beside the relevant project explanation. Replace each paste-image line with its matching uploaded image and keep the source filename and description beneath it.

The visible image files cover:

- EasyEDA PCB layout and the paper fit check.
- PCB delivery and soldered assembly.
- Enclosed controller units and OLED display.
- Single and dual-controller examples.
- Installation wiring and Wi-Fi setup.
- Dashboard, live data, animations, and settings.

---

## Suggested repository organization

A clean public repository can use a layout such as:

- README.md
- assets/images/pcb/
- assets/images/devices/
- assets/images/installation/
- assets/images/dashboard/

Use simple filenames without unnecessary spaces when you upload new copies. Keep the same filenames or update each image reference in the README so all images render correctly. Include only documents intended for public access. Review every file and image for credentials, private information, and confidential working data before committing.

---

## Safety notice

This project controls a pump and may interface with mains electricity. Mains and pump wiring can cause fatal electric shock, fire, equipment damage, or flooding if designed or installed incorrectly.

- Isolate the supply before installation, inspection, or wiring changes.
- Have a qualified electrician make and inspect mains and pump connections.
- Verify voltage, current, relay rating, overcurrent protection, enclosure rating, and any required protective earth from the actual product and local code.
- Never connect sensor commons to mains neutral or protective earth.
- Keep the controller, connectors, and cable joints protected from water.
- Do not open or modify a sealed controller unless qualified and authorized.
- Test the pump-off state and protection behavior before routine operation.
- Change device credentials before deployment and do not publish passwords in images, source files, or documentation.

This README is for educational and project-documentation purposes. It is not a substitute for a product-specific wiring diagram, professional electrical assessment, or local regulatory requirements.

---

## License and reuse

No license has been selected in this draft. Unless the project owner adds a license, readers should not assume they have permission to reuse, modify, manufacture, or redistribute the firmware, PCB, images, or documentation. Add a license only after deciding which project materials should be shared and under what terms.

---

## Developer

**Anees Ur Rehman**  
Mechatronics Engineering, University of Engineering and Technology, Peshawar

- GitHub: https://github.com/Master-Anee
- LinkedIn: https://linkedin.com/in/anees-ur-rehman-21pwmct0795

---

**Nano Tank Tron — water-level monitoring and pump control through embedded engineering.**

