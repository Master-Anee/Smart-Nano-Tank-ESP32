# 💧 SMART NANO TANK
### ESP32-Based Intelligent Water Management & Automated Pump Control System

<p align="center">
  <img src="assets/images/smart-nano-tank-banner.png" alt="Smart Nano Tank Project Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" alt="ESP32">
  <img src="https://img.shields.io/badge/Framework-Arduino-00979D?style=for-the-badge&logo=arduino" alt="Arduino">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus" alt="C++">
  <img src="https://img.shields.io/badge/Domain-IoT%20%7C%20Automation-00A98F?style=for-the-badge" alt="IoT and Automation">
</p>

<p align="center">
  <b>Designed and Developed by Anees Ur Rehman</b><br>
  PEC Registered Mechatronics Engineer | UET Peshawar
</p>

<p align="center">
  <a href="https://github.com/Master-Anee">GitHub Profile</a> •
  <a href="https://linkedin.com/in/anees-ur-rehman-21pwmct0795">LinkedIn</a> •
  <a href="mailto:eng.aneesrehman@gmail.com">Contact Developer</a>
</p>

---

## 📌 01. Project Overview

**Smart Nano Tank** is an ESP32-based intelligent water management system developed to automate water-level monitoring, tank filling and pump operation.

The system integrates conductive water-level sensing, embedded firmware, electronic hardware, a dedicated controller PCB, local wireless communication and a browser-based monitoring dashboard.

Unlike conventional water-level indicators, Smart Nano Tank combines monitoring with automated decision-making and pump management. It continuously evaluates the water level of the main storage tank and the availability of water in the lower reservoir (sump) before permitting pump operation.

The system offers multiple operating modes, including automatic filling, manual control, timed operation, scheduled operation and emergency control.

It also incorporates water-level indicators, sump protection, pump-status monitoring, an OLED display, fault-handling logic and persistent device configuration.

The architecture supports both a single-controller configuration and an optional dual-ESP32 arrangement for distributed sensing and communication.

### Project Highlights

| Specification | Details |
|---|---|
| Project Name | Smart Nano Tank |
| Controller | ESP32 DevKit V1 |
| Programming Language | Embedded C++ |
| Development Framework | Arduino Framework |
| Sensing Technology | Conductive Water-Level Probes |
| Main Tank Monitoring | 25%, 50%, 75%, 100% |
| Sump Monitoring | Lower Cutoff and Upper Refill Confirmation |
| Pump Interface | Active-LOW Relay |
| Local Display | SH1106 OLED, 128 × 64 |
| Visual Indicators | Six LED indicators |
| User Interface | Local Wi-Fi Web Dashboard |
| Communication | Wi-Fi, HTTP, optional wireless peer communication |
| PCB Design | EasyEDA |
| Development Year | 2026 |
| Project Status | Completed Engineering Project |

---

## 📸 02. Project Gallery

> **Add your actual project photographs in this section.**

### Complete System

<!-- Replace the image path with your actual project photograph. -->

![Smart Nano Tank Complete System](assets/images/smart-nano-tank-overview.jpg)

*Figure 1 — Complete Smart Nano Tank hardware prototype.*

### Controller Hardware

![ESP32 Controller Hardware](assets/images/controller-hardware.jpg)

*Figure 2 — ESP32 controller and associated electronic interfaces.*

### Hardware Installation

![Smart Nano Tank Installation](assets/images/hardware-installation.jpg)

*Figure 3 — Tank probes, wiring and installation arrangement.*

---

## 🎯 03. Project Objectives

The primary objective was to develop an intelligent, reliable and modular water-management controller.

The engineering objectives include:

- Automating water filling according to configurable tank-level targets.
- Monitoring multiple water-level thresholds using conductive probes.
- Monitoring lower-reservoir water availability.
- Protecting the pump against low-water operation.
- Providing automatic and manual pump-control capabilities.
- Implementing scheduled and timed pump operation.
- Providing emergency shutdown and supervised override controls.
- Developing an interactive local web dashboard.
- Integrating OLED and LED-based status indication.
- Designing a dedicated ESP32 controller PCB.
- Supporting optional wireless communication between two controllers.
- Developing a structured firmware architecture with fault-handling mechanisms.

---

## ⚙️ 04. System Architecture

Smart Nano Tank follows a modular embedded-control architecture.

The system consists of five primary functional layers:

1. **Sensing Layer:** Collects main-tank and sump-level information.
2. **Processing Layer:** Interprets probe states and evaluates control conditions.
3. **Control Layer:** Manages operating modes, safety conditions and pump commands.
4. **Actuation Layer:** Controls the pump through a relay interface.
5. **Monitoring Layer:** Displays system information through the web dashboard, OLED and LEDs.

### 4.1 Functional Block Diagram

```mermaid
flowchart TB
    A[Main Storage Tank] --> B[Four Conductive Level Probes]
    C[Lower Water Reservoir / Sump] --> D[Two Conductive Probes]

    B --> E[ESP32 Controller]
    D --> E

    E --> F[Sensor Processing]
    F --> G[Control and Protection Logic]

    G --> H[Automatic Pump Control]
    G --> I[Manual / Timed Control]
    G --> J[Scheduled Operation]
    G --> K[Emergency Control]

    H --> L[Relay Interface]
    I --> L
    J --> L
    K --> L

    L --> M[Water Pump]

    G --> N[LED Indicators]
    G --> O[SH1106 OLED]
    G --> P[Local Wi-Fi Dashboard]

    E <--> Q[Optional Wireless Peer Controller]
```

### 4.2 Single-Controller Architecture

In the single-controller configuration, one ESP32 handles:

- Main tank sensing.
- Sump sensing.
- Pump-control decisions.
- Relay operation.
- Local LED indicators.
- OLED display.
- Web dashboard.
- Device configuration.

### 4.3 Optional Dual-Controller Architecture

The system also supports a distributed configuration using two ESP32 controllers.

In this arrangement, sensing and control responsibilities can be distributed between the nodes.

The controllers exchange relevant tank-state information through the configured wireless peer communication mechanism.

A fresh tank-status reading is required before the pump-control controller permits a new pump start. Stale peer information blocks new starts.

> **Architecture note:** The dual-controller arrangement is optional. The system architecture also supports single-controller operation.

### System Architecture Image

![Smart Nano Tank System Architecture](assets/images/system-architecture.png)

---

## 🔬 05. Water-Level Sensing System

Smart Nano Tank uses conductive water-level probes rather than ultrasonic distance measurement.

The sensing architecture consists of four probes in the upper storage tank and two probes in the lower reservoir.

### 5.1 Main Storage Tank

Four conductive sensing points represent different water-level thresholds.

| Probe | Water-Level Threshold |
|---|---:|
| Main Tank Probe 1 | 25% |
| Main Tank Probe 2 | 50% |
| Main Tank Probe 3 | 75% |
| Main Tank Probe 4 | 100% |

The ESP32 evaluates the wet/dry state of each sensing point and interprets the resulting combination as a discrete tank-level state.

The controller also considers contradictory probe combinations to identify invalid sensing conditions.

### 5.2 Lower Reservoir / Sump

The sump includes two sensing points:

**Lower-Level Probe**

- Detects the minimum water availability condition.
- Prevents a new pump start when the lower cutoff is dry.
- Stops an operating pump when the cutoff condition is reached.
- Supports a cutoff-latching mechanism.

**Upper-Level Probe**

- Confirms sufficient water availability.
- Provides refill confirmation.
- Requires four consecutive wet samples before confirmation.

### 5.3 Pulsed Common Probe Technique

The common sensing reference is controlled through GPIO23.

The documented sensing strategy uses:

| Parameter | Configuration |
|---|---:|
| Common Reference GPIO | GPIO23 |
| Reference Activation | LOW pulse |
| Pulse Duration | 20 ms |
| Probe Acquisition Interval | 500 ms |

The common reference is switched during the sensing process rather than being continuously energized.

This approach is intended to reduce continuous probe energization and support a more controlled sensing arrangement.

### Probe Sensing Diagram

![Conductive Water Level Sensing](assets/images/probe-sensing-diagram.png)

---

## 🔌 06. Hardware Components

The project integrates the following hardware elements.

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| Conductive Probes | Main tank-level sensing |
| Sump Probes | Lower-reservoir protection |
| Relay Interface | Pump switching control |
| LED Indicators | Water-level and system status |
| SH1106 OLED | Local information display |
| Power Supply | Controller power |
| Controller PCB | Electronic connections and integration |

### 6.1 ESP32 Controller

The ESP32 is responsible for sensor acquisition, firmware execution, control decisions, wireless connectivity and dashboard communication.

### 6.2 Relay Interface

The pump relay uses an active-LOW control assignment on GPIO18.

The firmware is configured to command the pump OFF during startup.

### 6.3 LED Indicators

Six LED indicators provide local information:

- Pump status.
- 25% level.
- 50% level.
- 75% level.
- 100% level.
- Sump status.

### 6.4 OLED Display

A 128 × 64 SH1106 OLED provides local system information.

Documented I2C configuration:

| Signal | GPIO |
|---|---:|
| SDA | GPIO21 |
| SCL | GPIO22 |
| I2C Address | 0x3C |

---

## 📍 07. Complete ESP32 GPIO Configuration

The following table documents the ESP32 DevKit V1 signal assignments.

### 7.1 Display and Indicator Connections

| Function | GPIO | Direction |
|---|---:|---|
| Pump Status LED | GPIO12 | Output |
| 25% LED | GPIO13 | Output |
| 50% LED | GPIO14 | Output |
| 75% LED | GPIO16 | Output |
| 100% LED | GPIO17 | Output |
| Sump Status LED | GPIO19 | Output |
| OLED SDA | GPIO21 | I2C |
| OLED SCL | GPIO22 | I2C |

### 7.2 Main Tank Probe Inputs

| Input | GPIO | Function |
|---|---:|---|
| 25% Probe | GPIO32 | Level Detection |
| 50% Probe | GPIO33 | Level Detection |
| 75% Probe | GPIO25 | Level Detection |
| 100% Probe | GPIO26 | Full-Level Detection |

### 7.3 Sump Probe Inputs

| Input | GPIO | Function |
|---|---:|---|
| Lower Probe | GPIO27 | Low-Water Cutoff |
| Upper Probe | GPIO4 | Refill Confirmation |
| Common Probe | GPIO23 | Pulsed Sensing Reference |

### 7.4 Pump Control

| Function | GPIO | Configuration |
|---|---:|---|
| Pump Relay | GPIO18 | Active-LOW Output |

> **Important hardware consideration:** GPIO12 is an ESP32 boot-strapping pin. Its startup behaviour must be verified against the final hardware. The active-LOW relay interface must also be checked to ensure the pump remains OFF during initialization.

### GPIO Wiring Diagram

![ESP32 GPIO Connection Diagram](assets/images/esp32-gpio-wiring.png)

---

## 🧠 08. Embedded Firmware and Control Architecture

The firmware coordinates the operation of all connected hardware interfaces.

Its main responsibilities are:

- ESP32 initialization.
- GPIO configuration.
- Sensor acquisition.
- Water-level interpretation.
- Sump monitoring.
- Pump-control decisions.
- Operating-mode management.
- Fault detection.
- Relay actuation.
- OLED and LED updates.
- Dashboard communication.
- Persistent configuration.
- Optional wireless peer communication.

### 8.1 Firmware Processing Flow

```mermaid
flowchart TD
    A([System Startup]) --> B[Initialize ESP32 and Interfaces]
    B --> C[Initialize Relay in OFF State]
    C --> D[Load Saved Configuration]
    D --> E[Initialize Network and Dashboard]
    E --> F[Acquire Probe Readings]
    F --> G[Interpret Tank and Sump Levels]
    G --> H{Sensor States Valid?}

    H -- No --> I[Activate Sensor Fault]
    I --> J[Command Pump OFF]

    H -- Yes --> K{Emergency STOP Active?}
    K -- Yes --> J
    K -- No --> L{Sump Protection Satisfied?}

    L -- No --> J
    L -- Yes --> M{Evaluate Operating Mode}

    M --> N[AUTO]
    M --> O[MANUAL]
    M --> P[TIMED / SCHEDULED]
    M --> Q[Supervised Override]

    N --> R[Evaluate Target and Fill Progress]
    O --> S[Validate Manual Request]
    P --> T[Evaluate Time Conditions]
    Q --> U[Validate Override Conditions]

    R --> V[Update Pump Command]
    S --> V
    T --> V
    U --> V
    J --> W[Update Status and Dashboard]
    V --> W

    W --> F
```

*Conceptual representation of the documented control responsibilities. The exact execution sequence is defined by the firmware.*

---

## 🚰 09. Pump Operating Modes

The controller supports multiple operating modes.

### 9.1 AUTO Mode

Automatic mode manages water filling based on the detected water level and the selected target.

Operating sequence:

1. Read main-tank probes.
2. Read sump probes.
3. Interpret water-level state.
4. Check sensor consistency.
5. Check sump availability.
6. Evaluate emergency and fault conditions.
7. Evaluate the selected fill target.
8. Command the pump when operation is permitted.
9. Monitor filling progress.
10. Stop the pump when the target or a protection condition is reached.

During initial filling, the controller fills toward the selected target.

For later automatic cycles, filling begins when the upper tank falls below the 25% threshold, subject to protection conditions.

### 9.2 MANUAL Mode

Manual mode allows pump commands from the user interface.

Manual commands remain subject to the configured protection logic.

The user cannot bypass the normal sump, emergency, sensor-fault or fill-progress protections through an ordinary manual request.

### 9.3 TIMED Mode

Timed operation provides a duration-based pump command.

The timer is evaluated alongside normal protection conditions.

### 9.4 SCHEDULED Mode

Scheduled operation allows configured pump-control actions at selected times.

A scheduled command does not override emergency shutdown or protection conditions.

### 9.5 EMERGENCY STOP

Emergency STOP provides a priority shutdown command.

When activated:

- The relay is commanded OFF.
- Pump operation is cancelled.
- Scheduled operation is cancelled.
- Normal pump starts remain blocked until the stop latch is deliberately reset.

### 9.6 EMERGENCY ON

Emergency ON provides a supervised target override.

However, it does not bypass critical protection conditions such as sump lockout, invalid sensor states, fill-progress faults, emergency STOP or stale peer information.

---

## 🛡️ 10. Protection and Fault-Handling Mechanisms

Protection logic is an important part of the project architecture.

### Sump Low-Water Protection

The controller checks lower-reservoir water availability before permitting a pump start.

A dry lower-level probe stops an active pump and activates the configured cutoff behaviour.

### Upper Refill Confirmation

The upper sump probe requires four consecutive wet readings before refill availability is confirmed.

### Sensor Fault Detection

Contradictory or inconsistent probe patterns are treated as invalid sensing states rather than being interpreted as valid tank percentages.

### Fill-Progress Watchdog

The firmware monitors filling progress through the following stages:

```text
0% ──► 25% ──► 50% ──► 75% ──► 100%
```

If an expected stage transition does not occur within its configured timeout, the pump is stopped and the fill-progress fault is latched.

### Wireless Data Protection

In paired-controller operation, fresh tank-level information is required before a new pump start.

Stale peer information blocks new starts.

---

## 🖥️ 11. Web Dashboard and Human-Machine Interface

Smart Nano Tank uses a local Wi-Fi web dashboard for system monitoring and configuration.

The browser interface is designed to provide visibility of tank level, sump state, pump status, operating modes and device settings.

### Main Dashboard

![Main Dashboard](assets/images/dashboard-main.png)

### Water-Level Monitoring

![Water-Level Monitoring](assets/images/dashboard-water-level.png)

### Pump Control Interface

![Pump Control Dashboard](assets/images/dashboard-pump-control.png)

### Device Configuration

![Device Configuration](assets/images/dashboard-settings.png)

### Dashboard Capabilities

| Interface | Purpose |
|---|---|
| Main Dashboard | Overall system monitoring |
| Tank Indicator | Discrete tank-level visualization |
| Sump Indicator | Lower-reservoir state |
| Pump Status | Commanded pump state |
| AUTO Mode | Automatic water filling |
| MANUAL Mode | User-controlled operation |
| Timer | Timed pump operation |
| Schedule | Scheduled operation |
| Emergency Controls | Priority pump control |
| Wi-Fi Manager | Network configuration |
| Device Settings | Device configuration |
| OLED Status | Local system information |

The dashboard is designed for local operation. Core pump-control functions do not require a cloud platform.

**Important:** Pump animations represent the commanded pump state and should not be interpreted as measured water-flow data.

---

## 📡 12. Wireless Communication

The optional wireless architecture allows multiple ESP32 controllers to exchange tank-state information.

The lower-tank control node requires fresh upper-tank information before initiating a new pump run.

The wireless protection strategy includes:

- Peer availability checking.
- Tank-state exchange.
- Freshness validation.
- Blocking new starts when peer data becomes stale.
- Recovery handling when communication returns.

The exact wireless protocol and packet structure should be documented alongside the final firmware source.

---

## 🧩 13. PCB Design and Electronics Integration

A dedicated controller PCB layout was developed using EasyEDA.

The board organizes the primary electrical interfaces required by the ESP32 controller.

### PCB Layout – Top View

![Controller PCB Layout](assets/images/controller-pcb-layout.png)

### PCB Placement – 3D View

![Controller PCB 3D](assets/images/controller-pcb-3d.png)

### PCB Design Elements

- ESP32 DevKit V1 interface.
- Conductive probe inputs.
- Sump sensing interface.
- Pulsed common reference.
- Relay control signal.
- LED indicator connections.
- OLED interface.
- Power and external connections.

### Schematic

![Controller Circuit Schematic](assets/images/controller-schematic.png)

### Hardware Design Files

Native schematic, PCB and fabrication files should be placed in the `hardware/` directory when prepared for publication.

The available design views document layout and 3D placement work. Fabrication and production-release status should only be claimed when supported by the corresponding evidence.

---

## 🧪 14. Testing and Verification

The project includes a verification framework for evaluating sensing, pump control, protection, communication and dashboard behaviour.

The following tests should be recorded with actual observations and results.

| No. | Test | Verification Objective |
|---|---|---|
| 01 | 25% Probe | Confirm threshold detection |
| 02 | 50% Probe | Confirm threshold detection |
| 03 | 75% Probe | Confirm threshold detection |
| 04 | 100% Probe | Confirm full-level detection |
| 05 | Sump Lower Probe | Verify low-water cutoff |
| 06 | Sump Upper Probe | Verify refill confirmation |
| 07 | Automatic Mode | Verify target-based filling |
| 08 | Manual Mode | Verify manual command handling |
| 09 | Timed Operation | Verify timer behaviour |
| 10 | Scheduled Mode | Verify schedule handling |
| 11 | Emergency STOP | Verify immediate pump shutdown |
| 12 | Sensor Fault | Verify fault response |
| 13 | Fill Watchdog | Verify timeout behaviour |
| 14 | OLED and LEDs | Verify local indicators |
| 15 | Dashboard | Verify displayed status |
| 16 | Wireless Link | Verify peer-data handling |
| 17 | Configuration | Verify saved settings |

### Testing Photographs

![Hardware Testing](assets/images/hardware-testing.jpg)

![Working Prototype](assets/images/working-prototype.jpg)

### Test Results

Document actual results here when available:

| Test | Expected Behaviour | Observed Result | Status |
|---|---|---|---|
| Main Tank Level | Correct threshold detection | To be recorded | Pending |
| Sump Protection | Pump blocked/stopped as configured | To be recorded | Pending |
| Automatic Mode | Target-based filling | To be recorded | Pending |
| Emergency STOP | Relay OFF and start lockout | To be recorded | Pending |
| Dashboard | Correct system-state indication | To be recorded | Pending |
| Wireless Link | Fresh/stale data handling | To be recorded | Pending |

> Test procedures and test results are different. Replace the pending entries with actual measurements and observations before claiming formal verification.

---

## ⚠️ 15. Electrical Safety Considerations

Smart Nano Tank includes an electronically controlled pump interface.

Appropriate precautions are required during hardware assembly, testing and operation.

- Verify ESP32 boot behaviour and GPIO assignments.
- Check GPIO12 boot-strapping implications.
- Confirm active-LOW relay behaviour at startup.
- Use a properly rated switching interface.
- Isolate mains-voltage wiring from low-voltage electronics.
- Use suitable fusing and overcurrent protection.
- Verify power-supply and relay ratings.
- Protect electrical connections from water and moisture.
- Test pump shutdown and interlock behaviour before normal operation.
- Use a suitable electrical enclosure and insulation arrangement.

**Engineering disclaimer:** This repository describes an engineering project and prototype. It does not represent a certified industrial pump controller or a substitute for professional electrical installation and protection design.

---

## 🗂️ 16. Repository Structure

The project is organized into separate directories for firmware, hardware, dashboard, technical documentation and testing.

```text
Smart-Nano-Tank-ESP32/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── firmware/
│   ├── Smart_Nano_Tank.ino
│   ├── src/
│   ├── include/
│   └── libraries/
│
├── hardware/
│   ├── schematics/
│   ├── pcb/
│   ├── gerber/
│   ├── bom/
│   └── gpio-map.csv
│
├── dashboard/
│   ├── interface/
│   └── screenshots/
│
├── assets/
│   └── images/
│
├── docs/
│   ├── system-architecture.md
│   ├── hardware-design.md
│   ├── firmware-architecture.md
│   ├── dashboard-documentation.md
│   ├── operating-guide.md
│   └── troubleshooting.md
│
└── testing/
    ├── test-cases.md
    └── test-results/
```

---

## 💻 17. Development Environment and Installation

### Required Hardware

- ESP32 DevKit V1.
- Conductive water-level probes.
- Sump sensing probes.
- Relay interface.
- OLED display.
- LED indicators.
- Suitable regulated power supply.
- Pump and appropriately rated switching hardware.

### Required Software

- Arduino IDE.
- ESP32 Arduino Core.
- C++ toolchain.
- Libraries required by the firmware.
- EasyEDA for PCB design review.

### Firmware Setup

1. Install Arduino IDE.
2. Install the ESP32 board support package.
3. Clone or download this repository.
4. Open the firmware project.
5. Install the libraries specified in the source code.
6. Select the correct ESP32 board.
7. Select the correct serial port.
8. Configure Wi-Fi and device settings without publishing credentials.
9. Compile the firmware.
10. Upload it to the ESP32.
11. Open the Serial Monitor for startup diagnostics.
12. Verify the sensing inputs and safe relay state.
13. Open the local dashboard through the configured device address.

**Note:** Confirm the exact firmware filename, dependencies, board configuration and network settings against the published source files before following the setup instructions.

---

## 🚀 18. Future Development

Potential areas for further development include:

- Complete hardware validation and recorded test results.
- PCB fabrication and assembled-board testing.
- Electrical enclosure design.
- Long-duration operational testing.
- Improved sensor-fault diagnostics.
- Water-flow sensor integration.
- Measured flow-rate reporting.
- Historical water-level logging.
- Dashboard analytics and event history.
- Enhanced wireless diagnostics.
- Improved device configuration and network management.

These are potential improvements and are not represented as completed features.

---

## 👨‍💻 19. Developer Information

<p align="center">
  <b>ANEES UR REHMAN</b><br>
  PEC Registered Mechatronics Engineer<br>
  University of Engineering and Technology, Peshawar
</p>

My engineering interests include embedded systems, PCB design, electronics, IoT, industrial automation, robotics and intelligent monitoring solutions.

### Connect With Me

| Platform | Link |
|---|---|
| GitHub | [Master-Anee](https://github.com/Master-Anee) |
| LinkedIn | [Anees Ur Rehman](https://linkedin.com/in/anees-ur-rehman-21pwmct0795) |
| Email | [eng.aneesrehman@gmail.com](mailto:eng.aneesrehman@gmail.com) |

---

## 📄 20. License and Usage

Copyright (c) 2026 Anees Ur Rehman.

No open-source license has been selected for this repository. Until a license is added, all rights are reserved. Contact the author before reusing, modifying or distributing project materials.

---

<p align="center">
  <b>SMART NANO TANK</b><br>
  Intelligent Water Management Through Embedded Engineering
  <br><br>
  <i>Designed and Developed by Anees Ur Rehman</i>
</p>
