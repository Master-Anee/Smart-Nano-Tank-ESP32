# NANO TANK TRON
## ESP32-Based Smart Water-Tank Monitoring and Pump-Control System

> A documentation and project showcase for Nano Tank Tron, an embedded system for monitoring an upper storage tank and a lower/source tank and managing pump operation with local status and safety controls.

**Designed and developed by Anees Ur Rehman**  
Mechatronics Engineering, University of Engineering and Technology, Peshawar

---

## Copy and image instructions

This is a plain-text draft containing GitHub-flavored Markdown. Copy the contents into the README editor on GitHub.

Replace every marker beginning with **[PASTE IMAGE** with the corresponding image uploaded to the repository. Keep each image near its caption and explanatory section. GitHub can insert the uploaded image markup when you upload or paste an image into the editor. You can also use repository-relative image paths after uploading the files.

One setup screenshot marker is flagged because its image appears to show a Wi-Fi password. Redact that information from the image before uploading it publicly. Do not publish device passwords, private network credentials, private identifiers, or confidential support information.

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
11. [Installation and commissioning overview](#installation-and-commissioning-overview)
12. [Verification and demonstration](#verification-and-demonstration)
13. [Limitations and design notes](#limitations-and-design-notes)
14. [Project media and related links](#project-media-and-related-links)
15. [Suggested repository organization](#suggested-repository-organization)
16. [Safety notice](#safety-notice)
17. [License and reuse](#license-and-reuse)
18. [Developer](#developer)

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

[PASTE IMAGE 01 HERE — Both Device in front of Pcb.jpeg: two Nano Tank Tron enclosures beside the laptop showing the PCB design.]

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

[PASTE IMAGE 02 HERE — Single Device for both Tanks.jpeg: single enclosure showing the display used for a two-tank arrangement.]

[PASTE IMAGE 03 HERE — Wireless Upper Tank Device.jpeg: upper-tank wireless node enclosure.]

[PASTE IMAGE 04 HERE — WireLess Lower Tank Device.jpeg: lower-tank wireless node enclosure.]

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

[PASTE IMAGE 05 HERE — Upper Nano Tank Tron.jpeg: upper-tank unit and its sensor cable.]

[PASTE IMAGE 06 HERE — Lower Tank Tron.jpeg: controller enclosure with its OLED and attached cables.]

[PASTE IMAGE 07 HERE — Lower Tank Tron 1.jpeg: second view of the controller enclosure and display.]

[PASTE IMAGE 08 HERE — Nano Tank Tron Dispaly.jpeg: close-up of the OLED tank-status graphic.]

[PASTE IMAGE 09 HERE — upper Tank Device Circuit Comparision on pcb printred on paper.jpeg: upper-tank enclosure and cable layout over a printed design reference.]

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

[PASTE IMAGE 10 HERE — Nano Tank Tron IDE code Snipt.jpeg: firmware open in the development environment beside the prototype.]

[PASTE IMAGE 11 HERE — All Auto,Manual,target,timer Settings.jpeg: dashboard controls for modes, fill target, and timed operation.]

[PASTE IMAGE 12 HERE — Live Animation.jpeg: dashboard animation illustrating the tank and pump state.]

[PASTE IMAGE 13 HERE — Live Data.jpeg: dashboard view of live readings and control state.]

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

[PASTE IMAGE 14 HERE — DashBoard.jpeg: Nano Tank Tron dashboard landing page.]

[PASTE IMAGE 15 HERE — All Tabs.jpeg: dashboard navigation showing its available sections.]

[PASTE IMAGE 16 HERE — Device Settings.jpeg: device settings and configuration screen.]

[PASTE IMAGE 17 HERE — Wifi Connected.jpeg: wireless connectivity screen showing the controller's connection status.]

[PASTE IMAGE 18 HERE — Device Login  search nanotanktron.local in chrome.jpeg: dashboard login page and local browser address.]

[PASTE IMAGE 19 HERE — Nano Tank TRon Live Dashboard.jpeg: laptop displaying the dashboard beside the physical controller.]

[PASTE IMAGE 20 HERE — Accessing Device Through Home Wifi.jpg: browser access to the dashboard over the home network.]

[PASTE IMAGE 21 HERE — Connecting to Home Wifi.jpg: dashboard network selection and scan controls.]

[PASTE IMAGE 22 HERE — Device Connection.jpg: phone Wi-Fi setup screens. IMPORTANT: redact the password visible in this image before public upload.]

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

[PASTE IMAGE 23 HERE — PCB_Design_EasyEDA1.jpg: full PCB layout in EasyEDA.]

[PASTE IMAGE 24 HERE — PCB_Design_EasyEDA2.jpg: close view of the PCB artwork, component outlines, connector pads, and labels.]

[PASTE IMAGE 25 HERE — Checking PCB On Paper.jpeg: paper printout used as a physical size and placement reference.]

[PASTE IMAGE 26 HERE — PCB Received.jpeg: manufactured PCB shown beside the design on a laptop.]

[PASTE IMAGE 27 HERE — PCB Received 1.jpeg: second view of the manufactured board and its design comparison.]

[PASTE IMAGE 28 HERE — Components Solder On PCB 1.jpeg: assembled PCB with ESP32 module, relay, and components installed.]

[PASTE IMAGE 29 HERE — Components Solder On PCB 2.jpeg: angled view of the assembled PCB.]

[PASTE IMAGE 30 HERE — Components Solder On PCB 3.jpeg: additional close view of component placement.]

[PASTE IMAGE 31 HERE — Components Solder On PCB 4.jpeg: side view of the assembled board and terminal blocks.]

[PASTE IMAGE 32 HERE — pcb printred on paper 1.jpeg: enclosure placed on the printed board-layout reference.]

[PASTE IMAGE 33 HERE — pcb printred on paper 2.jpeg: controller enclosure and wiring positioned over a printed reference.]

[PASTE IMAGE 34 HERE — pcb printred on paper3.jpeg: controller and attached cables shown on the printed design sheet.]

---

## Development and manufacturing process

The project progressed from a board concept to an assembled and demonstrated controller:

1. **Define the control problem:** Determine what must be monitored in the upper tank and source tank and which conditions should permit pump operation.
2. **Plan the sensing arrangement:** Select probe heights for discrete upper-tank level thresholds and source-tank cutoff/refill confirmation.
3. **Design the electronics:** Arrange the ESP32 module, probe connections, relay control, display, indicators, and external connections on a custom PCB layout in EasyEDA.
4. **Check the layout physically:** Print the PCB design and compare its scale and component placement with the intended parts.
5. **Fabricate and receive the board:** Order the PCB and inspect the delivered board against the design.
6. **Assemble the electronics:** Solder or mount the electronic modules and verify the physical connections.
7. **Integrate the enclosure:** Install the electronics and route the tank sensor, power, and pump interfaces through the enclosure.
8. **Develop the controller firmware:** Implement sensing, level interpretation, control modes, local communications, display updates, dashboard services, persistence, and safety handling.
9. **Configure and demonstrate the user interface:** Connect to the controller locally, view readings, and demonstrate the device/dashboard.
10. **Prepare public documentation:** Add the final images and link the user manual and demonstration media.

The project photos and videos document parts of this process. They do not replace a full engineering test report, electrical certification, or verification of every fault and operating case.

### Development-process images


---

## Installation and commissioning overview

The controller is intended to be installed using the connection labels and wiring guide for the exact product revision.

[PASTE IMAGE 35 HERE — NanoTankTron Installation.jpg: installation wiring overview showing the controller, upper tank probes, source tank probes, and pump.]

### Before installation

- Identify the controller revision, supply requirements, input/output labels, and matching wiring diagram.
- Isolate electrical power before connecting or changing sensor wiring.
- Mount probes at their intended heights and confirm their order.
- Keep sensor wiring protected from moisture and mechanical damage.
- Keep sensor wiring separated from pump and mains wiring where practicable.
- Confirm that the upper-tank common and source-tank common remain separate.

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

Mains input and pump wiring must be made and verified by a qualified electrician. This README is a project overview, not a field wiring instruction for hazardous-voltage connections. Use the actual product ratings, enclosure details, local code, and full installation manual.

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

When you insert the project images, keep them grouped by topic and retain their captions. The image markers above specify suggested locations and descriptions.

The visible image files cover:

- EasyEDA PCB layout and the paper fit check.
- PCB delivery and soldered assembly.
- Enclosed controller units and OLED display.
- Single and dual-controller examples.
- Installation wiring and Wi-Fi setup.
- Dashboard, live data, animations, and settings.

---

## Suggested repository organization

If you upload the public README and selected project images, a simple layout could be:

- README.md
- assets/images/pcb/
- assets/images/devices/
- assets/images/installation/
- assets/images/dashboard/

Use simple filenames without unnecessary spaces when you upload new copies. Keep the same filenames or update each image reference in the README so all images render correctly. Add the user manual or other documents only if they are intended for public access and have been checked for credentials and private information.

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

