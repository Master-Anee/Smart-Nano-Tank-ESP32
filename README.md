<a id="top"></a>

<div align="center">

# 💧 NANO TANK TRON

### SMART WATER-TANK MONITORING & AUTOMATIC PUMP CONTROL

**Sense smarter. Fill safer. Stay in control.**

An ESP32-powered embedded system that monitors two water tanks, manages pump operation, and puts live system information at your fingertips.

<p>
  <img src="https://img.shields.io/badge/Platform-ESP32-00979D?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-008184?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino C++">
  <img src="https://img.shields.io/badge/Interface-Local%20Web%20Dashboard-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Local web dashboard">
  <img src="https://img.shields.io/badge/Connectivity-Wi--Fi-7C3AED?style=for-the-badge&logo=wifi&logoColor=white" alt="Wi-Fi">
  <img src="https://img.shields.io/badge/Stage-Engineering%20Prototype-F59E0B?style=for-the-badge" alt="Engineering prototype">
</p>

<p>
  <a href="https://github.com/Master-Anee">GitHub Profile</a> &nbsp; • &nbsp;
  <a href="https://linkedin.com/in/anees-ur-rehman-21pwmct0795">LinkedIn</a> &nbsp; • &nbsp;
  <a href="https://drive.google.com/drive/folders/1praNxHYyrrGUPNPyIvxIXTlMfx6yrW6l?usp=drive_link">Project Documentation</a>
</p>

</div>

<table>
  <tr>
    <td width="48%" align="center" valign="middle">
      <br>
      <h2><img width="3024" height="4032" alt="Nano Tank Tron IDE code Snipt" src="https://github.com/user-attachments/assets/f4570004-f93e-4636-8e0e-9c415b6a2ad3" />

</h2>
      <p><sub><img width="1224" height="900" alt="Live Animation" src="https://github.com/user-attachments/assets/0b5ce2d4-a0dc-4e16-b871-048fec48bd16" />
</sub></p>
      <br>
    </td>
    <td width="52%" valign="middle">
      <h3>🚀 Meet Nano Tank Tron</h3>
      <p><strong>Nano Tank Tron</strong> is a smart water-management project built around an ESP32 controller. It monitors an upper storage tank and a lower/source tank, then manages pump operation according to tank level, selected operating mode, fill target, and protection states.</p>
      <p>The complete system brings together six conductive water probes, a custom PCB, relay interface, OLED display, status LEDs, local Wi-Fi connectivity, and a responsive browser dashboard.</p>
      <p><strong>Designed & developed by</strong><br>
      Anees Ur Rehman<br>
      <sub>Mechatronics Engineering · University of Engineering and Technology, Peshawar, Pakistan</sub></p>
    </td>
  </tr>
</table>

<div align="center">

| 💧 **6 SENSING PROBES** | 📊 **4 UPPER-TANK LEVELS** | 🧠 **2 CONTROLLER MODES** | 📱 **1 LOCAL DASHBOARD** |
|:---:|:---:|:---:|:---:|
| 4 upper + 2 source | 25% · 50% · 75% · 100% | Single · Dual wireless | Phone · Tablet · PC |

</div>

> [!IMPORTANT]
> **Firmware compatibility:** This README documents the uploaded `Nano_Tank_Tron.ino` sketch, which targets a **classic ESP32-WROOM-32 / ESP32 DevKit V1-style board**. It is not an ESP32-S3 pinout. Do not flash it to an ESP32-S3 or another board without adapting and validating the GPIO assignments, peripheral setup, and hardware design.

> [!CAUTION]
> **Pump and electrical safety:** This controller may switch mains-powered equipment. Incorrect installation can cause electric shock, fire, pump damage, or flooding. Mains and pump wiring must be designed and checked by a qualified electrician. The **Emergency ON** feature intentionally overrides software interlocks; understand its risks before using it.

---

## ✨ Why Nano Tank Tron?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💦 Intelligent Tank Sensing</h3>
      Four upper-tank thresholds and two source-tank probes provide discrete level awareness and source-water monitoring.
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Flexible Pump Control</h3>
      AUTO, MANUAL, timed operation, selectable fill targets, Emergency STOP, and a separate Emergency ON override.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ Protection-Oriented Logic</h3>
      Low-source cutoff, refill confirmation, probe consistency checks, watchdog logic, and wireless peer freshness checks.
    </td>
    <td width="50%" valign="top">
      <h3>📲 Local Live Dashboard</h3>
      Monitor tank status, pump state, modes, settings, and system messages from a phone or computer on the local network.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖥️ On-Device Feedback</h3>
      OLED status screen and six indicator LEDs keep essential information visible at the controller.
    </td>
    <td width="50%" valign="top">
      <h3>🔗 Two Deployment Options</h3>
      Use one controller for both tanks or two wireless ESP32 nodes with separate sensing and pump-control roles.
    </td>
  </tr>
</table>

## 🧭 Start Here

| Your goal | Jump to |
|---|---|
| Understand what the system does | [Project Overview](#1-project-overview) · [System Architecture](#4-system-architecture) |
| Check components and pin connections | [Hardware Requirements](#9-hardware-requirements) · [ESP32 Pin Mapping](#10-esp32-pin-mapping) |
| Build the controller | [Building the Hardware](#12-building-the-hardware) |
| Install the software | [Development Environment](#13-firmware-development-environment) · [Flash Firmware](#14-installing-and-flashing-the-firmware) |
| Connect to the dashboard | [First Boot](#15-first-boot-and-device-setup) · [Home Wi-Fi](#16-connecting-to-home-wi-fi) |
| Operate and maintain the system | [Daily Operation](#18-daily-operation) · [Maintenance](#20-settings-and-maintenance) |
| Diagnose a problem | [Troubleshooting](#23-troubleshooting) |

<details>
<summary><strong>📚 Full Table of Contents — expand to navigate all sections</strong></summary>

1. [Project Overview](#1-project-overview)
2. [Project Goals](#2-project-goals)
3. [Features](#3-features)
4. [System Architecture](#4-system-architecture)
5. [Controller Configurations](#5-controller-configurations)
6. [Water-Level Sensing](#6-water-level-sensing)
7. [Automatic and Manual Pump Logic](#7-automatic-and-manual-pump-logic)
8. [Safety, Interlocks, and Fault Handling](#8-safety-interlocks-and-fault-handling)
9. [Hardware Requirements](#9-hardware-requirements)
10. [ESP32 Pin Mapping](#10-esp32-pin-mapping)
11. [Sensor Wiring Reference](#11-sensor-wiring-reference)
12. [Building the Hardware](#12-building-the-hardware)
13. [Firmware Development Environment](#13-firmware-development-environment)
14. [Installing and Flashing the Firmware](#14-installing-and-flashing-the-firmware)
15. [First Boot and Device Setup](#15-first-boot-and-device-setup)
16. [Connecting to Home Wi-Fi](#16-connecting-to-home-wi-fi)
17. [Dashboard Guide](#17-dashboard-guide)
18. [Daily Operation](#18-daily-operation)
19. [Dual-Controller Pairing](#19-dual-controller-pairing)
20. [Settings and Maintenance](#20-settings-and-maintenance)
21. [Installation and Commissioning](#21-installation-and-commissioning)
22. [Testing Checklist](#22-testing-checklist)
23. [Troubleshooting](#23-troubleshooting)
24. [Limitations and Important Design Notes](#24-limitations-and-important-design-notes)
25. [Project Images and Demonstrations](#25-project-images-and-demonstrations)
26. [Suggested Repository Structure](#26-suggested-repository-structure)
27. [Security Before Publishing](#27-security-before-publishing)
28. [Safety Notice](#28-safety-notice)
29. [License](#29-license)
30. [Developer](#30-developer)

</details>

<div align="center">
  <h3>⚡ Quick Start — From Source Code to First Dashboard</h3>
  <table>
    <tr>
      <td align="center" width="20%"><strong>01 · Prepare</strong><br><sub>ESP32 Dev Module + U8g2</sub></td>
      <td align="center" width="20%"><strong>02 · Configure</strong><br><sub>Pinout, serial, credentials</sub></td>
      <td align="center" width="20%"><strong>03 · Flash</strong><br><sub>Upload with pump isolated</sub></td>
      <td align="center" width="20%"><strong>04 · Connect</strong><br><sub>Device AP at 192.168.4.1</sub></td>
      <td align="center" width="20%"><strong>05 · Commission</strong><br><sub>Verify probes and interlocks</sub></td>
    </tr>
  </table>
  <sub>Use the detailed instructions in Sections 13–22 before connecting a live pump.</sub>
</div>

---

<a id="1-project-overview"></a>
## 🔍 1. Project Overview

Nano Tank Tron is an ESP32-based smart water-tank monitoring and pump-control system. It reads discrete water-level points in an upper storage tank and monitors water availability in a lower/source tank. The firmware uses this information to decide when the pump may start, when it must continue running, and when it must stop.

The project is designed around local embedded control. The ESP32 runs the pump-control logic and hosts a web dashboard that can be opened from a phone, tablet, or computer. A router or Internet connection is not required when connecting directly to the controller's Wi-Fi access point.

### Project at a glance

| Item | Description |
|---|---|
| Project name | Nano Tank Tron |
| Main application | Water-level monitoring and automatic pump control |
| Firmware | Arduino-framework C++ for ESP32 |
| Board targeted by this sketch | Classic ESP32-WROOM-32 / ESP32 DevKit V1-style board |
| Upper tank sensing | Four conductive probes: 25%, 50%, 75%, and 100% |
| Lower/source tank sensing | Two probes: lower cutoff and upper refill confirmation |
| Pump output | Relay command, active LOW in the supplied firmware |
| Local display | 1.3-inch, 128×64 I²C OLED; SH1106 driver selected |
| Local indicators | Six direct-GPIO LEDs with PWM brightness patterns |
| User interface | Responsive local web dashboard |
| Network setup | ESP32 access point and optional 2.4 GHz home Wi-Fi |
| Dual-controller communication | Wireless peer link using ESP-NOW and encrypted Wi-Fi transport |
| PCB design | Custom PCB designed in EasyEDA, according to the project notes |
| Cloud requirement | None for normal local operation |
| External automation platform | Not required; no Blynk dependency |

### What the system does

1. Reads the four upper-tank probes and estimates the tank level in 25% steps.
2. Checks the lower/source tank before allowing a new pump run.
3. Stops the pump when the lower-tank cutoff condition is detected.
4. Requires a defined refill-confirmation sequence before restarting after a lower-tank cutoff.
5. Supports AUTO and MANUAL operating modes.
6. Supports a selectable fill target and a timed manual run.
7. Provides Emergency STOP and a separate Emergency ON override.
8. Displays operating information on the OLED, LEDs, and local web dashboard.
9. Saves important operating settings and control state in non-volatile storage.
10. Supports a single ESP32 or a dual-ESP32 wireless arrangement.

### Implementation scope and system boundaries

| Included in the supplied project | Not part of the supplied firmware |
|---|---|
| Conductive point-level sensing | Continuous ultrasonic, pressure, or radar level measurement |
| Local pump relay command | Direct motor drive from an ESP32 GPIO |
| Local OLED and indicator LEDs | A separate cloud-hosted dashboard service |
| Browser dashboard over the controller AP or local Wi-Fi | A dedicated iOS/Android application |
| Optional dual-node wireless communication | A wired inter-controller protocol in the uploaded sketch |
| Local settings and non-volatile state storage | Blynk, virtual-pin infrastructure, or a valve-control channel |

The dashboard's animated water-flow effect is a visualization of controller/pump-command state. It is not proof of measured water flow. No flow sensor is defined in the supplied hardware list.

> **Compatibility note:** The uploaded `Nano_Tank_Tron.ino` targets a classic ESP32-WROOM-32 / ESP32 DevKit V1-style board. The dual-controller implementation in this sketch is wireless (`ESP_UT` to `ESP_LT`); the wired dual-controller description in earlier planning notes is not implemented by this firmware.

---

<a id="2-project-goals"></a>
## 🎯 2. Project Goals

The project was developed to bring practical automation, monitoring, and protective logic into a compact water-tank controller.

- Automate the filling of an upper storage tank.
- Monitor source-water availability so a normal pump run is not started with an unconfirmed source supply.
- Provide discrete water-level indication at 25%, 50%, 75%, and 100%.
- Reduce unnecessary pump operation through a selectable fill target.
- Stop a running pump when the source-tank lower cutoff is reached.
- Require a refill-confirmation sequence after a source-water cutoff.
- Give the operator local access to live system information and pump controls.
- Provide local visual indication through an OLED and external LEDs.
- Support installations where one controller handles both tanks or two controllers divide the sensing tasks.
- Demonstrate the complete engineering workflow: sensing design, PCB development, assembly, firmware, enclosure integration, and dashboard development.

---

<a id="3-features"></a>
## ✨ 3. Features

### Water-level monitoring

- Four upper-tank sensing thresholds.
- Two source-tank sensing points.
- Wet/dry probe status shown in the dashboard.
- Highest-wet-probe level calculation.
- Probe-pattern validation for inconsistent sensor states.
- Brief pulsed sensing-common operation to reduce continuous DC exposure of conductive probes.

### Pump management

- AUTO mode with one-time initial fill behavior.
- Normal automatic refill when the 25% probe becomes dry.
- Selectable target: 0%, 25%, 50%, 75%, or 100%, subject to configured availability.
- MANUAL mode with operator-requested pump ON/OFF.
- Timed manual operation from 1 to 180 minutes.
- Five-second target-reached stop delay for ordinary filling.
- Persistent run intent and startup-phase handling.

### Safety and fault handling

- Source-tank low-water cutoff.
- Lower-tank refill hysteresis and confirmation.
- Upper-probe consistency checks.
- Emergency STOP latch.
- Optional fill-progress watchdog.
- Wireless peer freshness checks in dual mode.
- Pump-off initialization and reset handling for selected unexpected-reset conditions.
- Clear system messages to help explain why a run is blocked or stopped.

### User interface and connectivity

- Responsive mobile and desktop dashboard.
- Live main-tank and lower-tank status.
- Pump-state visualization and animated water-flow presentation.
- OLED startup animation and live operating screen.
- Six local indicator LEDs.
- Device access point at `192.168.4.1`.
- Optional home-router Wi-Fi connection.
- Local `.local` hostname generated from the configured device name.
- Dashboard appearance options and English/Urdu language selection.
- Browser-based firmware update route restricted to company-level authentication.

### Controller communication

- Single-controller operation.
- Dual-controller wireless operation with `ESP_UT` and `ESP_LT` roles.
- Peer discovery and password-based pairing.
- Acknowledged command delivery and duplicate-packet handling.
- Encrypted peer traffic for the router-based Wi-Fi transport.

---

<a id="4-system-architecture"></a>
## 🏗️ 4. System Architecture

The system can be understood as five functional stages.

| Stage | Description |
|---|---|
| 1. Sensing | Conductive probes report wet or dry states at specific tank heights. |
| 2. Interpretation | The ESP32 converts probe states into an upper-tank level and a source-tank safety state. |
| 3. Decision | Firmware checks mode, target, source-water permission, sensor health, emergency state, and peer status where applicable. |
| 4. Actuation | The pump-control ESP32 commands the relay interface when the request is permitted. |
| 5. Feedback | OLED, LEDs, dashboard, telemetry, and event messages report the controller state. |

### Functional flow

```text
UPPER TANK PROBES (25 / 50 / 75 / 100%)
                 │
                 ▼
         Level interpretation ─────────┐
                                        │
LOWER TANK PROBES                       ▼
(Lower cutoff / upper refill) ──► CONTROL + SAFETY CHECKS
                                        │
                                        ▼
                                  PUMP RELAY
                                        │
                 ┌──────────────────────┼──────────────────────┐
                 ▼                      ▼                      ▼
              OLED                STATUS LEDs            WEB DASHBOARD
```

**Visual system flow**

```mermaid
flowchart TD
    A[Upper Tank Probes<br/>25% · 50% · 75% · 100%] --> C[ESP32 Sensing & Level Interpretation]
    B[Source Tank Probes<br/>Low Cutoff · Refill Confirmation] --> C
    C --> D{Mode, Target & Safety Checks}
    D -->|All required conditions satisfied| E[Pump Relay Command]
    D -->|Protection or fault active| F[Pump OFF / Start Blocked]
    C --> G[OLED Display]
    C --> H[Status LEDs]
    C --> I[Local Web Dashboard]
    J[ESP_UT Upper Node] -. Wireless Peer Data .-> K[ESP_LT Pump-Control Node]
    K --> D
```

In a dual-controller installation, upper-tank state is sent from `ESP_UT` to `ESP_LT`. The `ESP_LT` controller remains the pump authority and evaluates the pump-side conditions before driving its relay output.

The Mermaid diagrams above document the architecture in text. The project photographs are collected in [Section 25](#25-project-images-and-demonstrations).

### System topology — single-controller installation

```mermaid
flowchart LR
    U[Upper tank<br/>4 level probes] --> C[ESP32 controller]
    S[Source tank<br/>2 protection probes] --> C
    C --> R[Relay interface]
    R --> P[Water pump]
    C --> O[OLED + 6 LEDs]
    C --> W[Local Wi-Fi dashboard]
```

### System topology — dual-controller installation

```mermaid
flowchart LR
    U[Upper tank probes] --> UT[ESP_UT<br/>Upper-tank node]
    UT -. ESP-NOW / encrypted Wi-Fi peer link .-> LT[ESP_LT<br/>Pump authority]
    S[Source tank probes] --> LT
    LT --> R[Active-LOW relay interface]
    R --> P[Water pump]
    UT --> DU[Local display / dashboard]
    LT --> DL[Local display / dashboard]
```

**Important architecture rule:** in dual mode, `ESP_UT` reports the upper-tank state; `ESP_LT` is the pump authority and owns the relay output. The upper node must not be treated as a second pump controller.

---

<a id="5-controller-configurations"></a>
## 🔀 5. Controller Configurations

**Photo references:** Images 02–04 in the [project gallery](#25-project-images-and-demonstrations) show the single-controller and dual-node enclosures.

The supplied firmware contains two main system modes.

### 5.1 Single-controller mode

One ESP32 reads all six level probes, evaluates the upper- and lower-tank conditions, runs the pump-control logic, and commands the pump relay.

Use this arrangement when the controller can be wired to both tanks and the pump interface within the limits of the installation.

**Single-controller responsibilities:**

- Read upper-tank probes at 25%, 50%, 75%, and 100%.
- Read lower-tank cutoff and refill-confirmation probes.
- Interpret tank levels and validate sensor patterns.
- Run AUTO/MANUAL/timed control.
- Apply source-water and sensor protections.
- Drive the relay, OLED, LEDs, and dashboard.

### 5.2 Dual-controller wireless mode

Two ESP32 units divide the sensing and control tasks.

| Device role | Primary responsibility |
|---|---|
| `ESP_UT` | Monitors the upper tank and reports its water-level/probe state. It does not directly control the pump relay. |
| `ESP_LT` | Monitors the lower/source tank and has pump authority. It receives upper-tank state from `ESP_UT` and controls the relay. |

The supplied firmware uses wireless peer communication. It includes ESP-NOW messaging and an encrypted router-based Wi-Fi peer transport. Peer state is transmitted periodically; stale or missing peer information prevents normal new pump starts.

> [!NOTE]
> Earlier project notes may describe a wired dual-controller arrangement. The uploaded `Nano_Tank_Tron.ino` implements **wireless dual-controller communication**; it does not define a wired inter-controller protocol or wired-link pinout. Do not advertise or wire a wired dual-controller mode for this firmware unless a matching hardware and firmware revision is added.

### Configuration summary

| Configuration | Controller count | Pump authority | Inter-controller link |
|---|---:|---|---|
| Single | 1 | The single controller | Not required |
| Dual wireless | 2 | `ESP_LT` | ESP-NOW and encrypted Wi-Fi peer transport |

---

<a id="6-water-level-sensing"></a>
## 💧 6. Water-Level Sensing

**Photo references:** Images 05–09 show the tank units, probe cables, and OLED display.

### 6.1 Upper storage tank

The upper tank uses four conductive probes installed at nominal level thresholds.

| Probe | Nominal level | Purpose |
|---|---:|---|
| `25%` | 25% | Low-level threshold used by normal automatic refill logic |
| `50%` | 50% | Intermediate level indication |
| `75%` | 75% | Intermediate level indication |
| `100%` | 100% | Full-level/upper target indication |

The firmware selects the **highest wet probe** to estimate the tank level:

| Highest wet probe | Reported level |
|---|---:|
| None | 0% |
| 25% | 25% |
| 50% | 50% |
| 75% | 75% |
| 100% | 100% |

This is a discrete estimate. It is not a continuous depth, volume, or flow measurement.

### 6.2 Lower/source tank

The lower tank uses two probes for source-water protection.

| Probe | Purpose |
|---|---|
| Lower probe | Low-water cutoff. When this probe becomes dry, an active normal pump run is stopped and a cutoff latch is set. |
| Upper probe | Confirms that the source tank has refilled sufficiently before a new run is permitted. |

The refill sequence is designed to prevent a restart from occurring merely because the lower cutoff probe becomes wet again:

1. The lower probe becomes dry and the pump is stopped.
2. The controller latches the cutoff condition.
3. The upper refill probe must be observed dry after the cutoff.
4. The lower probe must be wet again.
5. The upper probe must then be wet for **four consecutive samples** to confirm refill.
6. The normal pump-start permission can then be restored, provided all other conditions are healthy.

During an already-authorized normal run, the upper source-tank probe may become dry as the water level falls. The lower probe remains the hard cutoff while the pump is running.

### 6.3 Probe electrical logic

The supplied firmware configures probe inputs using the ESP32 internal pull-ups.

| Electrical reading | Firmware interpretation |
|---|---|
| `LOW` | WET |
| `HIGH` | DRY |

The sensing common is normally held inactive and is pulsed during sampling. The sketch drives the common output LOW briefly, waits approximately 20 ms, reads the probes, and returns the common output HIGH. This reduces continuous DC exposure of the conductive electrodes.

**Important:** The sketch defines one pulsed common output (`GPIO23`). The project notes also describe separate tank-common leads. The way the PCB routes the pulsed common to the physical tank connectors must be confirmed from the schematic for the exact PCB revision. Do not guess, merge, or relocate common wires based only on color.

### 6.4 Sensor consistency

A higher probe reporting wet while a lower required probe reports dry can indicate an inconsistent probe pattern. Possible causes include incorrect probe heights, crossed wires, moisture in a connector, cable damage, or a failed probe. The controller can report a sensor fault and block ordinary pump operation.

### 6.5 Source-tank protection state machine

The lower/source tank uses a two-point hysteresis arrangement rather than relying on a single low-level switch.

```mermaid
flowchart TD
    A[Normal state] --> B{New pump start requested?}
    B -->|No| A
    B -->|Yes| C{Lower probe WET?}
    C -->|No| D[Keep pump OFF]
    C -->|Yes| E{Upper probe confirmed WET?}
    E -->|No| D
    E -->|Yes| F[Normal start permission]
    F --> G[Pump may run]
    G --> H{Lower probe remains WET?}
    H -->|Yes| G
    H -->|No| I[Stop pump and latch cutoff]
    I --> J[Observe upper probe DRY after cutoff]
    J --> K{Lower probe WET again?}
    K -->|No| J
    K -->|Yes| L{Upper probe WET for 4 samples?}
    L -->|No| J
    L -->|Yes| M[Clear cutoff latch]
    M --> A
```

This logic has two different thresholds for two different jobs:

- **Upper source probe:** confirms sufficient recovery before a new normal run.
- **Lower source probe:** acts as the hard low-water cutoff during an active normal run.

The upper source probe is allowed to become DRY during a normal running cycle; the lower probe remains the active cutoff. After a cutoff, the controller must see the upper probe DRY and later confirm it WET while the lower probe is WET. The upper probe must be WET for four consecutive sensor samples before refill confirmation is accepted.

### 6.6 Sensor sampling and interpretation reference

| Firmware behavior | Value / rule | Why it matters |
|---|---:|---|
| Sensor read interval | 500 ms | Probe states are refreshed twice per second. |
| Common-electrode pulse | Approximately 20 ms LOW per sample | Limits continuous DC exposure of conductive probes. |
| Probe input mode | `INPUT_PULLUP` | No external 5 V signal should be applied to ESP32 inputs. |
| WET interpretation | Digital `LOW` | Probe has a conductive path to the pulsed common while sampled. |
| DRY interpretation | Digital `HIGH` | No detected conductive path while sampled. |
| Upper refill confirmation | 4 consecutive WET samples | Rejects brief contact bounce before restart permission. |
| Sump probe-pattern debounce | 1.5 seconds | Filters a transient impossible higher-WET/lower-DRY pattern. |

> **Electrical note:** These values describe the supplied firmware, not a universal probe design. Water conductivity, probe material, cable length, corrosion, contamination, and installation geometry can affect sensing reliability. Validate the final probe arrangement in the actual tank.

---

<a id="7-automatic-and-manual-pump-logic"></a>
## ⚙️ 7. Automatic and Manual Pump Logic

### 7.1 AUTO mode

AUTO mode is the normal automatic filling mode.

**First automatic fill after a fresh installation or initial-fill migration:**

- The controller fills toward the currently selected target.
- The source tank must satisfy the required start permission.
- The initial-fill phase is recorded so the first-fill behavior is not repeated after it has been completed and saved.

**Normal automatic refill cycles after the first fill:**

1. The upper tank falls below the 25% threshold.
2. The 25% probe becomes DRY and a new refill cycle may be requested.
3. The source-tank, sensor, emergency, target, and communication checks must permit the start.
4. The pump runs while the tank fills through the level thresholds.
5. The pump stops when the selected fill target is reached, subject to the normal five-second target stop delay.

The selected target is stored in non-volatile memory.

### 7.2 Fill-target options

| Selected target | Meaning |
|---:|---|
| 0% | Normal filling disabled |
| 25% | Fill to 25%; this option is disabled by default in the supplied firmware and may require enabling in Security Settings |
| 50% | Fill to 50% |
| 75% | Fill to 75% |
| 100% | Fill to 100%; default target in the supplied firmware |

The target selector itself can be disabled through the restricted Security Settings. When target selection is disabled, the firmware uses the full-level target behavior.

### 7.3 MANUAL mode

MANUAL mode allows an operator to request pump operation from the dashboard.

- Select **MANUAL** before using the normal manual pump ON/OFF controls.
- A normal manual ON request still passes through the ordinary pump-safety checks.
- The selected target, sensor state, source-tank permission, Emergency STOP, fill-progress fault, and dual-link freshness still matter.
- Manual OFF is always available to stop the pump and cancel an active timed run.

Changing between AUTO and MANUAL is a mode selection, not automatically a relay command. The firmware is designed to preserve the current relay state when the mode changes; always check the displayed pump state after changing modes.

### 7.4 Timed manual run

The timed run operates the pump for a selected duration.

| Setting | Value |
|---|---:|
| Minimum duration | 1 minute |
| Maximum duration | 180 minutes (3 hours) |
| Mode required | MANUAL |
| Timer behavior | Countdown run; stops at expiry or earlier when a stop condition occurs |

This is **not** a daily or weekly clock schedule. It is a single manual countdown operation. It is blocked when relevant safety faults or target/source restrictions are active.

### 7.5 Target stop delay

For an ordinary fill, the firmware applies a five-second delay after the selected target is first detected. This is intended to avoid stopping at the instant of a threshold transition. Critical conditions such as Emergency STOP, sensor faults, and the source lower-probe cutoff take priority and stop the pump without waiting for that delay.

### 7.6 Emergency STOP

Emergency STOP:

- Commands the relay OFF.
- Cancels the active manual timer.
- Clears the normal run request.
- Latches a stop state that blocks normal pump starting until deliberately reset.

Use Emergency STOP whenever an unsafe or unexpected condition occurs.

### 7.7 Emergency ON — read before use

The supplied firmware's Emergency ON command is a deliberate **all-software-interlocks override**. It clears the Emergency STOP latch and commands the pump relay ON, even when ordinary software checks such as tank levels, sensor faults, fill-progress faults, target settings, or peer-state checks would normally block operation.

This feature can cause dry running, overflow, equipment damage, or flooding. It is not the normal manual mode and must not be treated as a safe way to bypass a fault. Use it only under direct, qualified supervision after independently confirming that the pump and water path can operate safely. The separate Emergency Run Reset command turns the pump OFF and clears the override.

### 7.8 Normal pump-request decision sequence

The following diagram illustrates the normal AUTO/MANUAL decision path. Emergency ON is intentionally separate because it is an override, not part of ordinary control.

```mermaid
flowchart TD
    A[Read latest probe and peer states] --> B{Emergency STOP latched?}
    B -->|Yes| X[Relay OFF; normal starts blocked]
    B -->|No| C{Emergency ON override active?}
    C -->|Yes| Y[Force relay ON until override reset or STOP]
    C -->|No| D{Sensor or fill-progress fault?}
    D -->|Yes| X
    D -->|No| E{Dual mode peer data fresh?}
    E -->|No| Z[Block new ordinary starts; apply link-loss handling]
    E -->|Yes| F{Target is 0% or target already reached?}
    F -->|Yes| X
    F -->|No| G{Selected mode?}
    G -->|AUTO| H{Initial fill pending OR 25% probe DRY?}
    H -->|No| I[Standby; pump OFF]
    H -->|Yes| J{Source-tank start permission?}
    G -->|MANUAL| J
    J -->|No| X
    J -->|Yes| K[Start / continue normal pump run]
    K --> L{Target, timer, cutoff, or fault stop?}
    L -->|No| K
    L -->|Yes| X
```

### 7.9 Important behavior distinctions

| Condition | Normal pump behavior |
|---|---|
| Upper target reached | Ordinary run stops after the configured target-confirmation delay. |
| Source lower probe becomes DRY | Immediate normal pump cutoff; refill latch is set. |
| Source upper probe becomes DRY during a valid run | Run may continue while the lower probe remains WET. |
| Source upper probe is WET but lower is DRY | Invalid source-probe pattern; normal start is not permitted. |
| Mode changed AUTO ↔ MANUAL | The mode selection itself is not intended as an immediate relay toggle; verify the actual pump state on the dashboard. |
| Timed run reaches zero | Timer ends and the pump is commanded OFF. |
| Emergency STOP | Relay OFF and normal run demand/timer cancelled. |
| Emergency ON | Explicit override; can energize the relay despite normal software interlocks. |

---

<a id="8-safety-interlocks-and-fault-handling"></a>
## 🛡️ 8. Safety, Interlocks, and Fault Handling

Normal pump requests are evaluated against a set of independent conditions. A blocked start may be a deliberate protection response; identify and correct the reason rather than bypassing it.

| Protection | Expected behavior |
|---|---|
| Upper-tank probe pattern | Inconsistent level-probe states can raise a sensor fault and block normal operation. |
| Lower/source low-water cutoff | A dry lower source probe stops a normal active run and prevents a new run. |
| Source refill hysteresis | A refill sequence is required after a lower-probe cutoff before normal restart permission returns. |
| Emergency STOP | Relay OFF, timer cancelled, normal start blocked until reset. |
| Fill-progress watchdog | Optional monitor measures accumulated pump-ON time for level transitions; a timeout stops the pump and latches a fault. |
| Dual-controller peer freshness | Stale or missing peer data blocks new starts. An already-running pump has a limited communication-loss grace period, subject to local protection behavior. |
| Unexpected reset | The relay is initialized OFF. Brownout, panic, watchdog, and selected unexpected-reset conditions hold the pump OFF pending a deliberate safe start. |
| Loop watchdog | If the main control loop stops making progress, a supervisor task commands the relay OFF and restarts the controller. |

### Fill-progress watchdog

The optional fill-progress watchdog monitors four stages:

- 0% → 25%
- 25% → 50%
- 50% → 75%
- 75% → 100%

The monitor:

- Is disabled by default in the supplied firmware and is controlled through restricted settings.
- Measures accumulated pump-ON time, not wall-clock time while the pump is OFF.
- Has a default stage timeout of 60 minutes.
- Allows each stage timeout to be configured from 1 to 240 minutes.
- Stops the pump and latches a fault if the expected next level is not detected before the selected stage timeout.
- Requires investigation and explicit fault acknowledgement before a normal deliberate restart.

A fill-progress fault may indicate a failed pump, blocked pipe, empty source, leak, incorrectly positioned probe, or damaged sensor wiring.

### Wireless communication-loss behavior

In dual mode, peer state is sent periodically. The firmware defines a peer state interval of approximately 500 ms and a stale-data timeout of approximately 3.5 seconds. A limited 15-second grace behavior is provided for an already-running pump after loss of fresh peer data, subject to local checks. This is not permission to start a new run while the peer is unavailable. Verify the actual behavior during commissioning of the two installed units.

### Firmware timing and default-value reference

| Parameter | Supplied firmware value | Notes |
|---|---:|---|
| Sensor sampling | 500 ms | Upper and source probe refresh interval. |
| Main control evaluation | 100 ms | Pump-control decision cadence. |
| Wi-Fi status check | 10 seconds | Connection-monitor interval. |
| Target confirmation delay | 5 seconds | Applies to ordinary target-reached stops; critical stops take priority. |
| Upper refill confirmation | 4 consecutive samples | At a 500 ms sensor cadence, roughly 2 seconds of stable WET samples. |
| Sump pattern debounce | 1.5 seconds | Higher source probe WET while lower source probe DRY. |
| Dual peer state transmission | 500 ms | Approximate state-message interval. |
| Dual peer stale-data threshold | 3.5 seconds | Fresh peer state is required for normal new starts. |
| Existing-run link-loss grace | Up to 15 seconds | Only for a run already active; local protections still apply. |
| Pairing preparation window | 60 seconds | Start pairing again if the window expires. |
| Fill-progress stage default | 60 minutes | Four independent stages; monitor is disabled by default. |
| Fill-progress stage range | 1–240 minutes | Applies when fill-progress monitoring is enabled. |
| Manual countdown range | 1–180 minutes | MANUAL mode only. |

These are firmware constants, not universal installation recommendations. Tune only the settings exposed by the installed firmware and validate any changed value under supervised conditions.

### Persistent data and reboot behavior

The sketch uses EEPROM emulation and ESP32 Preferences/NVS for selected settings and control records. The intent is to preserve configuration and selected state across restarts, while still starting from an explicitly commanded relay-OFF initialization and re-evaluating live safety conditions.

| Data / behavior | Persistence note |
|---|---|
| Operating mode and selected target | Saved in non-volatile storage. |
| Device identity and device password | Saved separately from the main pump-state record. |
| Router Wi-Fi credentials | Stored in ESP32 Preferences/NVS. |
| Dual peer identity and pairing key material | Stored for a previously paired peer. |
| Source lower-cutoff/refill latch | Included in the versioned control-state persistence. |
| Fill-progress configuration/runtime | Stored in Preferences/NVS when configured/updated. |
| Level history and recent event list | Runtime telemetry held in RAM; do not assume it survives reboot. |
| Active timed manual run | Cancelled after a reboot; it is not resumed as a continuing countdown. |

A saved pump demand is not a guarantee that the pump will restart. After boot, the firmware checks current sensors, source permission, mode, fault conditions, and (in dual mode) peer freshness.

---

<a id="9-hardware-requirements"></a>
## 🧰 9. Hardware Requirements

The following is a functional hardware list based on the supplied firmware and project notes. It is not a substitute for the final schematic or a rated bill of materials.

| Component | Quantity / detail | Purpose |
|---|---|---|
| Classic ESP32-WROOM-32 development board | 1 for single mode; 2 for dual mode | Main controller, Wi-Fi, ESP-NOW, control logic |
| Conductive tank-level probes | 6 sensing probes | Four upper-tank levels and two lower-tank levels |
| Probe common electrode connection(s) | As required by the matching PCB/wiring design | Provides the sensing reference for conductive probes |
| Relay module/interface | 1 at the pump-control controller | Receives active-LOW pump command from GPIO18 |
| 1.3-inch I²C OLED | 128×64; SH1106 selected; address 0x3C | Local operating display |
| Indicator LEDs | 6 | Pump, four upper levels, and lower/source status |
| LED series resistors | One per LED; 330–470 Ω per project notes | Limits LED current |
| Custom PCB | 1 per controller | Connectors, ESP32 module, relay interface, display, indicators, and sensor interface |
| Regulated low-voltage supply | Match the actual ESP32 board and relay design | Powers the controller electronics |
| Enclosure | Suitable for the installation environment | Protects the controller and connections |
| Sensor cable and connectors | Suitable for cable distance and environment | Connects probes to the controller |
| Pump and plumbing | Installation-specific | Water movement and filling |

### Hardware selection notes

- Verify the exact ESP32 module pinout before connecting anything.
- Select the relay interface for the pump's voltage, steady-state current, and motor inrush current. A relay's printed resistive-load rating is not automatically a suitable motor rating.
- Do not drive a pump directly from an ESP32 GPIO.
- Keep the low-voltage controller electronics protected from water and condensation.
- The OLED constructor in the supplied sketch is for SH1106. If the installed display is SSD1306, the constructor must be changed and tested.
- Use a dedicated series resistor for every indicator LED.
- GPIO12 is an ESP32 boot-strapping pin; follow the wiring note in the pin map and validate cold boot behavior.
- The uploaded sketch selects an SH1106 128×64 OLED constructor at I²C address `0x3C`; confirm the actual display controller before assembly.
- The supplied pin map is for a classic ESP32-WROOM-32 / DevKit V1-style board, not an ESP32-S3.
- The exact power-supply voltage/current, relay part number, fuse rating, PCB connector ratings, and pump rating must come from the physical design and component datasheets; they are not specified by the uploaded sketch.

### Hardware assembly inspection checklist

Before applying power to an assembled controller:

- [ ] Confirm the ESP32 module orientation and solder/socket condition.
- [ ] Check for solder bridges, cold joints, lifted pads, and loose terminals.
- [ ] Verify supply polarity and continuity of the low-voltage power rails.
- [ ] Confirm that the relay interface defaults to the pump-OFF state.
- [ ] Confirm the OLED connector orientation and I²C wiring.
- [ ] Confirm each LED has its own current-limiting resistor.
- [ ] Verify the probe input and pulsed-common routes against the PCB schematic.
- [ ] Keep the pump and all mains wiring disconnected during first power-up.
- [ ] Check that the enclosure provides strain relief and protects electronics from moisture.

---

<a id="10-esp32-pin-mapping"></a>
## 🔌 10. ESP32 Pin Mapping

The following pin map is taken from the uploaded firmware and is specific to the **classic ESP32-WROOM-32 / DevKit V1-style board**.

| Signal | GPIO | Direction / behavior | Notes |
|---|---:|---|---|
| Upper tank 25% probe | 32 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Upper tank 50% probe | 33 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Upper tank 75% probe | 25 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Upper tank 100% probe | 26 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Lower tank cutoff probe | 27 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Lower tank refill-confirmation probe | 4 | Digital input, `INPUT_PULLUP` | `LOW` = WET |
| Pulsed probe common | 23 | Digital output | Normally HIGH; driven LOW during probe sampling |
| Pump relay control | 18 | Digital output | Active LOW: LOW = relay command ON; HIGH = OFF |
| Pump status LED | 12 | PWM output | GPIO12 is a boot-strapping pin; see warning below |
| Upper 25% LED | 13 | PWM output | Individual series resistor required |
| Upper 50% LED | 14 | PWM output | Individual series resistor required |
| Upper 75% LED | 16 | PWM output | Individual series resistor required |
| Upper 100% LED | 17 | PWM output | Individual series resistor required |
| Lower/source status LED | 19 | PWM output | Blink/breathing patterns show source state |
| OLED SDA | 21 | I²C | OLED data |
| OLED SCL | 22 | I²C | OLED clock |

### Relay logic

The supplied firmware defines:

```cpp
#define RELAY_ON  LOW
#define RELAY_OFF HIGH
```

The relay output is initialized to OFF during startup. Confirm the actual relay module's input polarity and startup behavior before connecting a pump.

### GPIO12 boot-strapping warning

GPIO12 is used by the supplied pin plan for the pump-status LED. The firmware comments require the LED to be connected from GPIO12 through its series resistor to the LED anode, with the cathode to GND, and specifically warn against adding a pull-up. GPIO12 is a strapping pin on the classic ESP32, so verify reliable cold starts with the actual board and LED circuit. Do not copy this assignment to a different ESP32 module without checking its datasheet and boot configuration.

> [!WARNING]
> This table is not a universal ESP32 pinout. A different development board, ESP32-S3, custom module, or PCB revision may use different pins or have different boot constraints. Always compare the firmware, schematic, PCB silkscreen, and board datasheet before wiring.

---

<a id="11-sensor-wiring-reference"></a>
## 🧵 11. Sensor Wiring Reference

The project notes provide the following wire-color guide for the documented cable arrangement. These colors are references only; labels on the actual PCB and the matching wiring diagram take priority.

| Tank circuit | Wire marking in the project guide | Probe role |
|---|---|---|
| Upper tank | Black | Upper-tank common |
| Upper tank | Red | 25% probe |
| Upper tank | White | 50% probe |
| Upper tank | Yellow | 75% probe |
| Upper tank | Orange | 100% probe |
| Lower/source tank | Red | Lower-tank common |
| Lower/source tank | White | Lower cutoff probe |
| Lower/source tank | Black | Upper refill-confirmation probe |

Some builds may use a marked multi-core cable instead of separate solid-color conductors. Never identify an unknown wire by color alone.

### Sensor installation principles

1. Mount upper-tank probes at the intended 25%, 50%, 75%, and 100% heights.
2. Mount the lower cutoff probe at the minimum source-water level that still permits safe pump operation.
3. Mount the lower refill-confirmation probe at the required source recovery level.
4. Keep probe connections dry and mechanically secure.
5. Protect long sensor cables from abrasion, moisture ingress, and interference from pump/mains wiring.
6. Follow the exact PCB routing for the pulsed common connection.
7. Do not connect any sensor common to building protective earth or mains neutral.
8. Confirm each input individually in the dashboard before allowing a pump run.

---

<a id="12-building-the-hardware"></a>
## 🛠️ 12. Building the Hardware

**Photo references:** Images 23–34 document PCB design, fabrication, assembly, and enclosure fit checks.

The documented project workflow progresses from requirements and sensor placement through PCB design, assembly, enclosure integration, firmware loading, and commissioning.

### Step 1 — Define the installation

- Identify the upper storage tank, lower/source tank, pump, and intended controller location.
- Decide whether one controller can reach both tanks or whether the two-controller wireless arrangement is more appropriate.
- Select the physical heights for all six level probes.
- Decide which pump and relay interface will be used, then verify their electrical ratings independently.

### Step 2 — Plan the electronics

- Confirm the ESP32-WROOM-32 board and GPIO allocation.
- Design the probe-input and pulsed-common interface.
- Design the relay-control interface with a safe default OFF state.
- Add the OLED I²C connection and six LED outputs.
- Add appropriate connectors, power conditioning, protection, and enclosure mounting provisions.
- Keep hazardous-voltage circuitry physically separated from low-voltage sensing and controller circuitry.

### Step 3 — Create the PCB in EasyEDA

The project notes state that the custom PCB was designed in EasyEDA.

A recommended PCB workflow is:

1. Create and review the schematic.
2. Assign footprints to the selected modules and components.
3. Place connectors so field wiring is clearly labeled and serviceable.
4. Route low-voltage signals and power with suitable clearances.
5. Apply design-rule checks.
6. Print the PCB at 1:1 scale and compare connector, mounting-hole, and component placement with the physical parts.
7. Export the fabrication files only after the schematic and layout have been checked.

The current upload does not include the EasyEDA source project, Gerbers, drill files, or a complete manufacturing BOM. Add those files to the repository if you want others to reproduce the PCB.

### Step 4 — Fabricate and inspect the PCB

- Submit the verified fabrication files to a PCB manufacturer.
- Inspect the delivered board for shorts, open tracks, damaged pads, and fabrication defects.
- Compare the manufactured board with the approved design and the 1:1 printout.

### Step 5 — Assemble the electronics

- Solder or install the components according to the schematic and PCB labels.
- Check polarity and orientation of every component.
- Inspect solder joints under good lighting.
- Check for shorts between power rails and ground before applying power.
- Test the ESP32, display, LEDs, probe inputs, and relay interface separately before connecting the pump.

### Step 6 — Integrate the enclosure

- Mount the PCB securely.
- Provide strain relief for the sensor and power cables.
- Keep cable entries protected against moisture.
- Ensure the OLED is visible and the enclosure can be serviced safely.
- Do not place exposed mains terminals where a user can touch them.

### Step 7 — Load and test the firmware

Follow the software setup and commissioning instructions in the next sections. Keep the pump disconnected or electrically isolated during initial firmware and sensor testing.

---

<a id="13-firmware-development-environment"></a>
## 💻 13. Firmware Development Environment

### Required software

| Software / library | Purpose |
|---|---|
| Arduino IDE | Firmware editing and upload |
| ESP32 board package by Espressif Systems | Compiler, board definitions, and ESP32 Arduino core |
| U8g2 by olikraus | OLED graphics and SH1106 display support |
| Serial Monitor | Startup messages and diagnostics at 115200 baud |

The following libraries are used by the sketch and are normally supplied with the ESP32 Arduino core or toolchain:

- `WiFi.h`
- `WiFiUdp.h`
- `Wire.h`
- `WebServer.h`
- `math.h`
- `ESPmDNS.h`
- `DNSServer.h`
- `EEPROM.h`
- `Update.h`
- `Preferences.h`
- ESP-NOW / ESP Wi-Fi support headers
- ESP system, random, watchdog, and mbedTLS headers

**External library to install:** `U8g2` by olikraus.

### Build reproducibility and release notes

The uploaded sketch does not pin a specific ESP32 Arduino core or U8g2 version in a dependency manifest. For a reproducible build, record the versions you actually compile and test with, rather than assuming that every newer package release behaves identically.

A useful release record should include:

| Build item | Record before publishing a release |
|---|---|
| Firmware source | Git commit or source archive checksum |
| ESP32 board package | Installed Espressif ESP32 core version |
| Display library | Installed U8g2 version |
| Board target | Exact board selection in Arduino IDE |
| Hardware | PCB revision and ESP32 module type |
| Configuration | Single/dual mode and role (if dual) |
| Test outcome | Startup, probes, relay-off, dashboard, and protection checks |

### Board selection

For the uploaded sketch, select the classic ESP32 board entry matching the installed module, commonly:

- **Board:** `ESP32 Dev Module`
- **Target module:** ESP32-WROOM-32 / classic ESP32
- **Upload speed:** choose a stable speed supported by the board and USB-UART adapter
- **Port:** the serial port assigned to the ESP32

The sketch uses GPIO assignments and peripheral setup intended for the classic ESP32. A board selection that merely compiles is not proof that the physical pinout is compatible.

---

<a id="14-installing-and-flashing-the-firmware"></a>
## ⬆️ 14. Installing and Flashing the Firmware

### 14.1 Install Arduino IDE

1. Download and install Arduino IDE from the official Arduino website.
2. Open Arduino IDE.
3. Open **File → Preferences**.
4. Add Espressif's ESP32 boards package URL to **Additional Boards Manager URLs** if it is not already configured.
5. Open **Tools → Board → Boards Manager**.
6. Search for **esp32** and install **esp32 by Espressif Systems**.
7. Open **Sketch → Include Library → Manage Libraries**.
8. Search for **U8g2** and install the library by olikraus.

Use the current project-tested ESP32 Arduino core version where one is specified by your development setup. The uploaded source does not declare a pinned core version, so record the version used for your own verified release.

### 14.2 Prepare the sketch

1. Download or clone this repository.
2. Open the `Nano_Tank_Tron.ino` sketch in Arduino IDE.
3. Confirm that the `.ino` file is inside a folder named `Nano_Tank_Tron` if Arduino IDE requests the standard sketch-folder layout.
4. Review the hardware pin definitions and confirm that they match your PCB.
5. Set a unique device serial number for each ESP32 unit before its first firmware build.
6. Review all credential constants and follow the [Security Before Publishing](#27-security-before-publishing) section.
7. Select the correct classic ESP32 board and serial port.

### 14.3 Compile and upload

1. Connect the ESP32 to the computer over USB.
2. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module** or the exact matching classic ESP32 board entry.
3. Select the correct **Tools → Port** entry.
4. Click **Verify** to compile the sketch.
5. Resolve any missing-library or board-package errors.
6. Click **Upload**.
7. If the board does not enter upload mode automatically, use the board's BOOT/EN controls according to its manufacturer's instructions.
8. Open **Tools → Serial Monitor** and set the baud rate to **115200**.
9. Confirm that startup messages appear and that the pump relay output is initialized OFF.

### 14.4 First firmware test

Keep the pump power isolated during the first test. Verify that:

- The ESP32 boots without repeated resets.
- The OLED initializes and displays the device screen.
- The six indicator LEDs operate as intended.
- Each probe changes between WET and DRY in the dashboard.
- The relay remains OFF when the controller starts.
- The web dashboard is reachable over the device access point.

### 14.5 Browser-based firmware update

The firmware includes a browser firmware-update page that accepts a compiled ESP32 `.bin` file and is restricted to company-level authentication. Use a `.bin` compiled for the exact same board target and partition layout. Do not interrupt the update or remove power while flashing is in progress.

---

<a id="15-first-boot-and-device-setup"></a>
## 🚀 15. First Boot and Device Setup

### 15.1 Start the controller

1. Apply the correctly rated low-voltage supply to the controller.
2. Wait for the startup sequence and OLED splash screen to finish.
3. Confirm that the pump relay is OFF before connecting or enabling pump power.
4. Look for the controller's Wi-Fi access point on a phone or computer.

The access-point name is generated from the configured device name and its serial number. The default device name in the firmware is `Nano Tank Tron`; the serial suffix is configurable in the restricted system settings.

### 15.2 Connect to the controller access point

1. Open Wi-Fi settings on your phone or computer.
2. Select the Nano Tank Tron network shown on the device label or in the firmware's setup information.
3. Enter the device's current Wi-Fi password.
4. If the operating system reports **No Internet**, remain connected to the controller network. This is expected for direct local access.
5. Open a browser and navigate to:

   `http://192.168.4.1/`

6. Open the dashboard at:

   `http://192.168.4.1/dashboard`

7. Sign in using the normal dashboard account. The username is `admin`; the password is the current device password.

The device's Wi-Fi password and normal dashboard password are the same in this firmware.

### 15.3 Change the device name and password

After first login:

1. Open **Device Information** from the dashboard settings/navigation.
2. Enter a meaningful device name.
3. Set a strong, unique password of 8–63 characters.
4. Save the settings.
5. The access point restarts; reconnect using the updated network name and password.
6. Sign in again using the updated password.

Do not keep factory or shared credentials on an installed controller. Do not publish them in source code, screenshots, issue reports, or project videos.

### 15.4 Local hostname

The firmware derives a `.local` hostname from the device name. After connecting to the same local network, the dashboard can usually be opened using:

`http://<device-hostname>.local/dashboard`

For example, a device named `Nano Tank Tron` uses a hostname based on `nanotanktron`. If `.local` name resolution is not available on the phone or computer, use the controller's current IP address shown by the network/router or device status page.

---

<a id="16-connecting-to-home-wi-fi"></a>
## 📶 16. Connecting to Home Wi-Fi

The firmware can keep its own access point active while connecting to a home Wi-Fi router.

1. Connect to the Nano Tank Tron access point.
2. Sign in to the dashboard.
3. Open **Wireless Connectivity** or the **Wi-Fi** page.
4. Scan for available networks.
5. Select the required **2.4 GHz** network.
6. Enter the router password.
7. Start the connection and wait for the status page to report the result.
8. Connect your phone or computer to the same home network.
9. Open the device's `.local` hostname or its current local IP address.

### Wi-Fi behavior

- The ESP32 uses 2.4 GHz Wi-Fi.
- The controller access point is configured at `192.168.4.1`.
- The controller can operate its access point and home-network station connection together, subject to the shared ESP32 radio channel behavior.
- The access point remains available according to the firmware's Wi-Fi state handling.
- In dual mode, router credentials can be synchronized to a paired peer when the required peer connection is available.
- Normal monitoring and pump control do not require a cloud service.

---

<a id="17-dashboard-guide"></a>
## 📊 17. Dashboard Guide

**Photo references:** Images 14–22 cover the dashboard, settings, Wi-Fi setup, and local access screens. Redact credentials before publishing.

The dashboard is served by the ESP32 itself. It is designed for mobile and desktop browsers and does not require a separate mobile application.

### 17.1 Dashboard overview

The main dashboard provides a quick view of:

- Upper-tank level and individual probe states.
- Lower/source-tank probe state and refill permission.
- Pump ON/OFF state.
- AUTO or MANUAL operating mode.
- Selected fill target.
- Wi-Fi and peer connectivity state where applicable.
- Current system message, warning, or fault state.

### 17.2 Live Data view

The Live Data area provides more detailed state and telemetry. The firmware includes:

- Live tank and pump status.
- Animated tank and pump visualization.
- Animated water-flow presentation tied to controller pump state.
- A rolling level-history buffer of up to 60 samples at approximately 10-second intervals (about 10 minutes).
- A RAM event log with up to 15 recent events.
- Pump runtime and cycle telemetry while the controller is running.

The history and event arrays are in RAM in the supplied sketch; do not assume they survive a reboot or represent a permanent database.

### 17.3 Device Settings

The user-facing settings include:

- Dashboard theme selection.
- English or Urdu interface language.
- Reduced-motion preference.
- Compact-layout preference.
- Device information and password management.

Display preferences are stored in the browser, not as a cloud account.

### 17.4 Wireless Connectivity

Use this page to:

- Scan for nearby Wi-Fi networks.
- Connect the controller to a home 2.4 GHz router.
- Review Wi-Fi connection status.
- Configure or manage the wireless peer link in dual-controller mode.

### 17.5 Security Settings

The Security Settings section is restricted to company-level authentication. It contains advanced installation and maintenance controls, which may include:

- Single/Dual system mode selection.
- `ESP_UT` / `ESP_LT` role selection.
- Tank-monitoring enable/disable options.
- Target-selector and 25% target availability.
- Fill-progress monitor enable/disable and timeout values.
- Firmware update.
- Registered maintenance commands.

Changing a system mode or role can stop the pump, remove the existing peer association, and restart the controller. Make these changes only while the installation is in a safe maintenance state.

### Dashboard areas at a glance

| Dashboard area | Main purpose | Typical use |
|---|---|---|
| Dashboard | Tank overview, operating mode, target, pump state, main controls | Daily operation and quick status checks |
| Live Data | Animated tank/pump view, telemetry, history, recent events | Observe behavior and diagnose irregular operation |
| Settings | Theme, language, device details, password, layout preferences | Personalize the local browser experience and maintain device identity |
| Wireless Connectivity | Home Wi-Fi, network status, dual-node discovery/pairing | Network setup and two-node commissioning |
| Security Settings | Restricted system configuration and firmware maintenance | Installer/maintainer tasks only |

### Dashboard display preferences

The firmware includes browser-side preferences for:

- **Appearance:** Special, Dark, and Light themes.
- **Language:** English and Urdu.
- **Reduced motion:** limits decorative movement/transitions.
- **Compact layout:** reduces spacing for smaller displays.

These are browser preferences, not cloud account settings. A preference saved in one browser should not be assumed to appear automatically on another phone or computer.

---

<a id="18-daily-operation"></a>
## 🎛️ 18. Daily Operation

### Operator controls at a glance

| Control / setting | What it does | Important operating rule |
|---|---|---|
| **AUTO** | Runs the normal automatic fill logic | Initial fill may run toward the selected target; subsequent refill is requested below the 25% threshold. |
| **MANUAL** | Allows an operator to request pump ON/OFF | A normal manual ON request still passes through ordinary software interlocks. |
| **Timed run** | Runs a manual request for a countdown duration | MANUAL mode only; 1–180 minutes; not a calendar or repeating schedule. |
| **Fill target** | Selects 0%, 25%, 50%, 75%, or 100% | 0% disables normal filling; 25% is disabled by default in the supplied sketch. |
| **Emergency STOP** | Commands the relay OFF and latches a stop state | Normal starts remain blocked until the latch is deliberately reset. |
| **Emergency ON** | Forces the pump relay ON through a software override | Overrides software interlocks. It is hazardous and is not a normal operating mode. |

> [!CAUTION]
> **Emergency ON is not a safe fault-clearing method.** In the supplied firmware it bypasses software interlocks. It can result in dry running, overflow, flooding, or equipment damage. Keep the pump isolated during development and use this command only under a controlled procedure after independently verifying the water path and equipment.

### Recommended normal operating sequence

1. Confirm that the controller is powered and the dashboard is reachable.
2. Confirm that the upper-tank and lower-tank probe states match the physical water levels.
3. Confirm that there is no active sensor fault, fill-progress fault, Emergency STOP latch, or wireless-link warning.
4. Confirm that the selected target is appropriate for the installation.
5. Select **AUTO** for normal automatic filling.
6. Observe the pump state and system message during operation.
7. Confirm that the pump stops at the selected target or earlier when a protection requires it.

### Manual operation

1. Open the dashboard.
2. Select **MANUAL**.
3. Confirm that the displayed tank and source-water states are correct.
4. Request **Pump ON** only when a normal manual fill is appropriate.
5. Use **Pump OFF** to stop the run.
6. Return to AUTO when automatic refill should resume.

### Timed manual operation

1. Select MANUAL mode.
2. Enter a whole-number duration between 1 and 180 minutes.
3. Start the timed run.
4. Confirm the countdown and pump status in the dashboard.
5. Remember that a safety cutoff or fault can stop the pump before the timer expires.

### After a source-water cutoff

Do not repeatedly press Pump ON. Restore source water and verify the required lower-tank refill sequence. The controller must observe the upper refill probe dry after cutoff and then confirm it wet while the lower probe is wet before an ordinary restart is permitted.

### When a fault is displayed

- Read the complete system message.
- Identify which probe, tank, pump, pipe, or peer connection is involved.
- Keep the pump OFF while investigating an unexplained state.
- Correct the physical cause.
- Acknowledge a latched fault only after inspection.
- Use a deliberate start command and verify the result.

---

<a id="19-dual-controller-pairing"></a>
## 🔗 19. Dual-Controller Pairing

**Photo references:** Images 03 and 04 show the two wireless controller enclosures; pairing and network screens are included in the dashboard gallery.

Use these instructions only for a two-controller wireless installation.

### 19.1 Assign the roles

1. Power the first ESP32 and connect to its dashboard.
2. Open the restricted **Security Settings** section.
3. Select **Dual** system mode.
4. Assign the first controller the `UT` role (`ESP_UT`).
5. Save; the controller restarts.
6. Repeat for the second ESP32, assigning the `LT` role (`ESP_LT`).
7. Ensure that one controller is `ESP_UT` and the other is `ESP_LT`.

The `ESP_LT` controller is the pump authority. Do not assign both units the same role.

### 19.2 Pair the controllers

1. Connect to the controller that will initiate pairing.
2. Open **Wireless Connectivity**.
3. Enter the current device password of the target ESP32 that you want to pair with.
4. Choose the action to prepare/start pairing.
5. Scan for available dual-mode ESP32 devices.
6. Select the discovered controller with the opposite role.
7. Press **Connect/Pair** and wait for the pairing result.
8. Confirm that the dashboard reports a paired peer and fresh status.
9. Verify that upper-tank information is visible on the pump-authority controller.

The pairing process uses the target controller's device password to derive the pairing secret. The password is not broadcast as plain discovery data. The pairing preparation window is time-limited; if the target is not found, prepare pairing again and rescan.

### 19.3 Verify dual operation

- `ESP_UT` reads the upper-tank probes.
- `ESP_LT` reads the source-tank probes and controls the relay.
- The peer link must be fresh before normal pump starts are allowed.
- Verify commands and confirmed states on both dashboards.
- Test link loss in a controlled, pump-isolated commissioning setup.
- Reconnect the peer and confirm that fresh state resumes.

If a peer is replaced, unpair/reset the old association using the documented maintenance procedure before pairing the replacement.

---

<a id="20-settings-and-maintenance"></a>
## 🔧 20. Settings and Maintenance

### 20.1 Common operator settings

| Setting | Description |
|---|---|
| Operating mode | AUTO or MANUAL |
| Fill target | 0%, 25%, 50%, 75%, or 100%, according to enabled options |
| Timed run | 1–180 minutes in MANUAL mode |
| Device name | Used to identify the device and form its local hostname/access-point name |
| Device password | Used for Wi-Fi access and normal dashboard login |
| Home Wi-Fi | Optional 2.4 GHz router credentials |
| Display preferences | Theme, language, motion, and compact-layout choices in the browser |

### 20.2 Restricted installation settings

Advanced settings are protected by the firmware's company-level authentication. They should be changed by the installer or maintainer who understands the actual hardware.

The uploaded code supports options for enabling/disabling the lower-tank and upper-tank monitoring, enabling the target-level selector, enabling the 25% target, and enabling/disabling fill-progress monitoring. Disabling a tank's monitoring changes the safety model; do not change these settings simply to clear a warning.

### 20.3 Fill-progress timeout settings

When the fill-progress monitor is enabled, each stage can be configured independently from 1 to 240 minutes. The default configured value in the sketch is 60 minutes per stage. Set values based on the real tank size, pump flow, pipework, and installation behavior, then validate them with supervised tests.

### 20.4 Persistent settings

The firmware uses EEPROM emulation and ESP32 Preferences/NVS storage for selected configuration and control records. Depending on the setting, saved values include the device name/password, network credentials, selected target, system mode/role, operating mode, initial-fill phase, and source-tank cutoff state.

A saved state does not mean the relay will always restart ON. Startup logic initializes the relay OFF and evaluates current sensor and protection conditions before any restoration behavior.

### 20.5 Firmware update

The web updater accepts a compiled `.bin` image through the restricted firmware-update page. Only update with an image compiled for the exact target board and compatible flash/partition layout. Keep a known-good firmware backup and test updates with the pump electrically isolated.

### 20.6 Firmware defaults and operator reference

| Setting | Supplied default / allowed values | Notes |
|---|---|---|
| System mode | Single | Dual mode must be enabled for a two-node installation. |
| Default dual role | `ESP_LT` in the code's role variable | Assign the correct role deliberately on each unit; never rely on defaults for a two-node deployment. |
| Upper tank monitoring | Enabled | Restricted setting. |
| Source tank monitoring | Enabled | Restricted setting. |
| Operating mode | AUTO on first setup if no saved selection exists | Saved operating mode is restored on subsequent boots. |
| Fill target | 100% | Allowed target values are 0, 25, 50, 75, and 100, subject to enabled options. |
| Target selector | Enabled | If disabled, the firmware forces full-level target behavior. |
| 25% target option | Disabled | Can be enabled through restricted installation settings. |
| Fill-progress monitor | Disabled | Four independent stage timers are stored with a 60-minute default. |
| Stage timeout range | 1–240 minutes | Applied individually to each of the four level transitions. |
| Timed manual duration | 1–180 minutes | MANUAL mode only. The project manual describes a 5-minute initial UI value; verify the actual installed build's displayed value. |
| Device AP address | `192.168.4.1` | Direct local access. |
| OLED address | `0x3C` | Confirm against the fitted module. |

The default table is a documentation reference for the supplied sketch, not a recommended configuration for every tank, pump, or installation. Adjust only through supported controls and validate changes safely.

### 20.7 After a power interruption

- The controller starts by initializing the relay output OFF.
- Saved configuration and selected control state may be restored from non-volatile storage.
- Live probe readings are sampled again before normal pump decisions are made.
- A timed manual run that was active before a reboot is cancelled; start a new timed run only after checking the system.
- A dual-controller pump-authority unit requires fresh peer information before an ordinary new start.
- Unexpected reset reasons can hold the pump OFF until an explicit safe start is requested.

### 20.8 Routine maintenance checklist

The inspection interval depends on water quality, probe material, cable length, installation environment, and pump duty. Use the site maintenance schedule and applicable electrical requirements; the project notes do not define a universal calendar interval.

| Area | What to inspect | Action when an issue is found |
|---|---|---|
| Enclosure | Cracks, loose cover, moisture, condensation, dust ingress | Keep the controller out of service until the enclosure and ingress protection are restored. |
| Sensor probes | Corrosion, deposits, movement, incorrect mounting height | Clean or replace using an approved method; re-check probe ordering and threshold indication. |
| Sensor cables | Abrasion, cuts, water ingress, loose terminals, damaged insulation | Isolate the controller and repair/replace the affected cable before operation. |
| PCB and connectors | Corrosion, discoloration, loose terminals, damaged solder joints | Have a competent technician inspect with power isolated. |
| Relay and pump circuit | Abnormal noise, heat, contact wear, unexpected switching | Stop operation and have a qualified electrician inspect the switching circuit. |
| Dashboard and logs | Repeated faults, stale peer state, repeated restarts | Record the event and investigate the underlying cause rather than repeatedly resetting it. |
| Firmware/configuration | Changed settings, firmware update, replaced controller | Re-run the relevant commissioning tests before returning to service. |

### 20.9 Maintenance record template

Copy this template into `docs/maintenance-log.md` if you want to keep a service history for each installation.

```markdown
# Nano Tank Tron — Maintenance Record

- Date: 
- Controller serial / device name: 
- Hardware / PCB revision: 
- Firmware version or Git commit: 
- Technician / operator: 

| Inspection item | Observation | Action taken | Follow-up required |
|---|---|---|---|
| Enclosure and cable entries | | | |
| Upper-tank probes and mounting | | | |
| Source-tank cutoff/refill probes | | | |
| Sensor cables and connectors | | | |
| OLED and indicator LEDs | | | |
| Relay / pump operation | | | |
| Dashboard, Wi-Fi, and peer link | | | |
| Firmware and saved settings | | | |
```

---

<a id="21-installation-and-commissioning"></a>
## 🏡 21. Installation and Commissioning

**Installation photo:** See Image 35 in the [project gallery](#25-project-images-and-demonstrations).

> [!CAUTION]
> Disconnect and isolate all hazardous electrical power before wiring or changing the installation. A qualified electrician must make and inspect mains and pump connections. This README is not a mains wiring diagram.

### 21.1 Before installation

- Identify the exact PCB and firmware revision.
- Confirm the board is the classic ESP32-WROOM-32 pinout described in this README.
- Obtain the matching PCB schematic and terminal labels.
- Confirm the controller's low-voltage supply requirements.
- Confirm relay contact ratings and suitability for the actual pump motor.
- Confirm the protective enclosure, cable entries, strain relief, and environmental rating.
- Mount probes at the intended tank heights.
- Keep sensor cables separated from mains/pump wiring where practicable.
- Keep all electronics and connectors protected from water and condensation.
- Keep sensor commons away from protective earth and mains neutral.

### Physical installation sequence

1. **Identify the build:** record the PCB revision, firmware build, ESP32 module, and single/dual configuration.
2. **Select the controller location:** choose a dry, protected, accessible mounting location within the actual enclosure and environmental ratings.
3. **Mount the probes:** install upper-tank probes in ascending 25%, 50%, 75%, and 100% order; install the source cutoff and refill-confirmation probes at the intended heights.
4. **Label every conductor:** label each tank cable, probe function, and controller terminal before making connections.
5. **Route the sensor wiring:** protect low-voltage cables from abrasion, heat, water, sharp edges, and mechanical strain. Keep them separated from pump/mains conductors where practicable.
6. **Connect the low-voltage system:** with power isolated, follow the exact schematic and PCB terminal labels. Keep upper-tank and source-tank sensing references in their designated circuits.
7. **Complete the pump circuit:** have a qualified electrician verify the relay interface, motor load, supply, protective devices, isolation, cable sizing, and protective earthing.
8. **Inspect before energizing:** verify terminal tightness, cable strain relief, enclosure closure, separation, and absence of loose conductors or tools.

Do not use wire color, a photograph, or this README's GPIO table as the sole basis for field wiring. The matching schematic and product labels for the installed revision take priority.

### 21.2 Bench commissioning — pump isolated

1. Power the ESP32 controller only.
2. Confirm the relay output is OFF at startup.
3. Connect to the local access point and sign in.
4. Confirm the dashboard and OLED are working.
5. Test each upper probe individually and verify its reported wet/dry state.
6. Confirm the upper-tank percentage follows the highest wet probe.
7. Test the lower cutoff and upper refill-confirmation probes.
8. Confirm the cutoff/refill latch sequence.
9. Check that inconsistent probe patterns are reported.
10. Test AUTO, MANUAL, target selection, and the manual countdown with the relay disconnected from the pump.
11. Test Emergency STOP and verify that the relay command remains OFF until reset.
12. Do not test Emergency ON with a connected pump until a qualified person has reviewed the override behavior and independently secured the water path.

### 21.3 Dual-controller commissioning

For dual mode, additionally:

1. Confirm one device is configured as `ESP_UT` and the other as `ESP_LT`.
2. Pair the controllers.
3. Confirm the peer status is fresh on both units.
4. Confirm the upper-tank state received by `ESP_LT` matches the physical probes.
5. Confirm the pump relay is controlled only by `ESP_LT`.
6. Test loss and restoration of peer communication in a controlled setup with the pump isolated.
7. Confirm that stale peer data blocks new ordinary pump starts.

### 21.4 Field installation

Only connect the pump after the low-voltage controller, sensors, relay logic, protection behavior, and enclosure have passed bench checks. A qualified electrician must verify the complete pump circuit, isolation, protective devices, earthing, enclosure, and local electrical-code requirements.

### 21.5 First live fill

- Keep a person in attendance.
- Confirm the source tank contains enough water.
- Confirm all probes are physically secure and their displayed states are correct.
- Confirm the selected target.
- Start with AUTO and observe the complete fill cycle.
- Verify pump stop at the target and source cutoff behavior.
- Inspect for leaks, abnormal pump sound, heating, or unexpected relay operation.
- Do not leave the installation unattended until it has been fully validated under realistic conditions.

---

<a id="22-testing-checklist"></a>
## ✅ 22. Testing Checklist

Use this checklist to record actual test results. Do not mark a test as passed unless it has been performed on the relevant hardware and firmware revision.

| Test | Expected observation | Result |
|---|---|---|
| Controller startup | Relay initializes OFF; OLED and dashboard start | [ ] Not tested |
| Upper 25% probe | Correct WET/DRY state and level update | [ ] Not tested |
| Upper 50% probe | Correct WET/DRY state and level update | [ ] Not tested |
| Upper 75% probe | Correct WET/DRY state and level update | [ ] Not tested |
| Upper 100% probe | Correct full-level indication | [ ] Not tested |
| Upper-probe inconsistency | Fault/warning is reported and normal pump run is blocked | [ ] Not tested |
| Lower cutoff probe | Dry cutoff stops a normal run | [ ] Not tested |
| Refill confirmation | Required dry-to-wet upper-probe confirmation is enforced | [ ] Not tested |
| AUTO initial fill | Fills toward the selected target when all conditions permit | [ ] Not tested |
| Normal AUTO refill | Starts below the 25% threshold and stops at selected target | [ ] Not tested |
| MANUAL ON/OFF | Manual request works only in MANUAL and under normal interlocks | [ ] Not tested |
| Timed run | Ends at the selected timer duration or earlier on a stop condition | [ ] Not tested |
| Emergency STOP | Relay OFF; run/timer cancelled; latch blocks ordinary starts | [ ] Not tested |
| Emergency ON override | Behavior understood and tested only under a controlled safety procedure | [ ] Not tested |
| Fill-progress watchdog | Timeout stops the pump and latches a fault when enabled | [ ] Not tested |
| Dashboard | Displayed level, probe states, pump state, and messages match controller state | [ ] Not tested |
| Wi-Fi setup | Direct AP access and optional home Wi-Fi access work | [ ] Not tested |
| Dual peer link | Pairing, state freshness, command delivery, loss, and recovery are verified | [ ] Not tested |
| Reset behavior | Unexpected reset cases hold pump OFF as designed | [ ] Not tested |

For a formal test record, add the hardware revision, firmware commit/hash, date, test setup, measured results, and pass/fail status.

### Suggested test-record template

Copy this template into a separate `docs/test-report.md` file when documenting a validated build:

```markdown
# Nano Tank Tron — Test Record

- Date:
- Hardware / PCB revision:
- ESP32 module:
- Firmware commit or checksum:
- ESP32 Arduino core version:
- U8g2 version:
- Configuration: Single / Dual
- Dual roles (if applicable):
- Test operator:
- Test setup / instruments:

| Test ID | Test condition | Expected result | Observed result | Pass / Fail | Notes |
|---|---|---|---|---|---|
| T-01 | Startup, pump isolated | Relay OFF; OLED/dashboard available | | | |
| T-02 | Each upper probe | Correct discrete level | | | |
| T-03 | Source cutoff | Normal pump stops | | | |
| T-04 | Refill confirmation | Latch clears only after required sequence | | | |
| T-05 | Emergency STOP | Relay OFF; run request cancelled | | | |
| T-06 | Peer-link loss (dual) | No unsafe new start; documented stop behavior | | | |
```

Do not use this template to imply certification. It is a way to make prototype verification repeatable and traceable.

---

<a id="23-troubleshooting"></a>
## 🧯 23. Troubleshooting

| Symptom | Possible cause | Recommended action |
|---|---|---|
| Pump does not start in AUTO | Tank has not reached the normal refill threshold; target is reached/disabled; source refill is not confirmed; sensor fault; Emergency STOP; stale peer link | Read the dashboard message and inspect all displayed probe states and interlocks. |
| Pump does not start in MANUAL | AUTO is still selected; source tank is not permitted; target reached; sensor/fill fault; Emergency STOP; peer unavailable | Select MANUAL, correct the displayed condition, then make a deliberate start request. |
| Pump stops while filling | Lower source probe became dry; target reached; timer expired; Emergency STOP; sensor fault; fill watchdog fault; peer protection | Read the stop message and inspect the source tank, upper probes, pipework, and peer link. |
| Upper level appears too high or too low | Probe positions incorrect; cable open/short; wet connector; crossed sensor wires | Keep pump OFF, isolate power, and inspect probe height and wiring against the schematic. |
| Upper probe shows WET continuously | Moisture bridge, cable short, contaminated connector, or probe touching water | Isolate power and inspect the probe/cable path. |
| Source tank blocks operation after refilling | Required upper refill probe dry-to-wet sequence has not occurred | Verify the upper probe was observed DRY after cutoff and is now stably WET while the lower probe is WET. |
| Dashboard cannot be opened | Phone is not connected to the device AP or same home network; wrong IP/hostname; changed password | Reconnect to the controller network and use `http://192.168.4.1/dashboard` or the current local IP. |
| Device not visible on home Wi-Fi | Router is not 2.4 GHz; wrong credentials; weak signal; connection attempt failed | Use the controller AP to retry Wi-Fi setup and check the router settings. |
| OLED is blank | Incorrect display type/address; wiring issue; power problem; incompatible I²C connection | Check 3.3 V/GND, SDA/SCL, I²C address, and SH1106/SSD1306 constructor. |
| LEDs do not match the state | Incorrect GPIO/wiring, missing resistor, wrong LED polarity, or board mismatch | Compare with the pin map and PCB revision; inspect only with power isolated. |
| Pump relay behaves unexpectedly at boot | Relay polarity mismatch, wiring error, GPIO12 boot behavior on LED circuit, or different ESP32 board | Keep pump isolated and inspect the relay interface and exact board pinout. |
| Fill-progress fault appears | Expected probe transition did not happen within the configured pump-ON time | Inspect source supply, pump, valves/pipework, leaks, probe position, and wiring before acknowledging the fault. |
| Dual mode reports link loss | Peer is off, roles are incorrect, pairing is missing, signal/channel issue, or peer is outside range | Check power, roles, pairing, router/AP state, and peer status on both controllers. |
| Firmware upload fails | Wrong `.bin`, incompatible board/partition layout, interrupted transfer, or restricted login not authorized | Rebuild for the exact board and retry with stable power and the correct maintenance authorization. |

Do not bypass an interlock to force a pump run. If the displayed state does not match the physical installation, keep the pump disabled until the cause has been found.

---

<a id="24-limitations-and-important-design-notes"></a>
## 📝 24. Limitations and Important Design Notes

- Tank level is estimated from four discrete conductive probes; it is not a continuous measurement.
- The dashboard's animated water flow represents controller/pump-command state. It is not measured flow unless a separate flow sensor is added and integrated.
- The current sketch is written for a classic ESP32-WROOM-32 / DevKit V1-style board, not ESP32-S3.
- The current sketch's dual-controller arrangement is wireless. A wired inter-controller implementation is not defined in this firmware file.
- The dashboard is local-network based. Cloud hosting, public-Internet access, and a dedicated mobile app are not part of the supplied firmware.
- The fill-progress monitor is disabled by default in the supplied sketch and must be configured and validated before it can provide that additional protection.
- Emergency ON bypasses software interlocks and can create serious equipment and flooding hazards.
- Relay ratings, electrical isolation, enclosure rating, protective devices, and pump compatibility must be confirmed for the actual installation.
- PCB fabrication files, a complete schematic, a complete BOM, and a formal electrical test report were not included with the uploaded source files.
- This is an engineering prototype and project demonstration, not a certified industrial pump controller.

---

<a id="25-project-images-and-demonstrations"></a>
## 🖼️ 25. Project Images, Build Gallery & Demonstrations

This gallery is mapped to the **35 original image filenames** listed in the project notes. Every cell is intentionally left as a placeholder for your own project photograph. **No images have been generated or inserted into this README.** Add your original photos yourself after uploading them to the repository.

The hero-image area near the top of this README is a separate presentation space; Image 01 is also mapped below in the numbered gallery. You can use the same original photograph for both locations if it suits the layout.

### How to add each photo

1. Open the source image folder supplied with the project.
2. Find the exact source filename shown below.
3. Review the image and redact passwords, private network names, credentials, and private identifiers.
4. Upload the image using the recommended `assets/images/...` destination.
5. Replace `📷 PASTE IMAGE HERE` with an image, for example:

```html
<img src="assets/images/project/nano-tank-tron-hero.jpg" alt="Nano Tank Tron complete water-tank controller project" width="100%">
```

> **Hero-image recommendation:** Use Image 01 as the main project photograph if it clearly shows the two controller enclosures and custom PCB. A separate dashboard screenshot can be added beside it later.

### 🏆 Project Overview & Controller Units

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 01 · Complete project, two controller enclosures, and PCB</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Both Device in front of Pcb.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/project/nano-tank-tron-hero.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 02 · Single-controller unit for both tanks</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Single Device for both Tanks.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/single-controller.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 03 · ESP_UT upper-tank wireless node</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Wireless Upper Tank Device.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/upper-tank-node.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 04 · ESP_LT lower-tank / pump wireless node</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/WireLess Lower Tank Device.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/lower-tank-node.jpg</code></sub>
    </td>
  </tr>
</table>

### 💧 Sensors, Enclosures & Local Display

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 05 · Upper-tank controller and sensor cable</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Upper Nano Tank Tron.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/upper-tank-sensor-cable.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 06 · Lower-tank controller enclosure and OLED</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Lower Tank Tron.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/lower-tank-controller.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 07 · Second view of the lower-tank controller</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Lower Tank Tron 1.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/lower-tank-controller-detail.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 08 · OLED tank-status screen close-up</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Nano Tank Tron Dispaly.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/oled-display.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 09 · Upper node compared with printed PCB layout</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/upper Tank Device Circuit Comparision on pcb printred on paper.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/upper-node-layout-comparison.jpg</code></sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

### 💻 Firmware & Dashboard Controls

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 10 · Firmware source open in the development environment</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/Nano Tank Tron IDE code Snipt.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/firmware/firmware-development.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 11 · AUTO, MANUAL, target, and timer controls</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/All Auto,Manual,target,timer Settings.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/control-settings.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 12 · Live tank and pump animation</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Live Animation.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/live-animation.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 13 · Live telemetry and operating data</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Live Data.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/live-data.jpg</code></sub>
    </td>
  </tr>
</table>

### 📲 Dashboard, Login & Network Setup

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 14 · Dashboard landing page</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/DashBoard.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/dashboard-home.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 15 · Dashboard navigation tabs</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/All Tabs.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/dashboard-tabs.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 16 · Device configuration screen</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Device Settings.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/device-settings.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 17 · Home Wi-Fi connected status</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Wifi Connected.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/wifi-connected.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 18 · Device login page and local browser address</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Device Login  search nanotanktron.local in chrome.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/device-login.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 19 · Laptop showing the live dashboard beside controller</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Dashboard/Nano Tank TRon Live Dashboard.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/dashboard/live-dashboard-laptop.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 20 · Dashboard accessed through the home Wi-Fi network</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device Installing & Setting/Accessing Device Through Home Wifi.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/installation/home-wifi-dashboard-access.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 21 · Connecting the controller to home Wi-Fi</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device Installing & Setting/Connecting to Home Wifi.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/installation/home-wifi-setup.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 22 · Phone Wi-Fi connection/setup screens — redact credentials first</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device Installing & Setting/Device Connection.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/installation/phone-wifi-setup-redacted.jpg</code></sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

### 🧩 PCB Design, Fabrication & Assembly

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 23 · Full EasyEDA PCB layout</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/PCB_Design_EasyEDA1.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/easyeda-layout-full.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 24 · Detailed PCB artwork, pads, connectors, and labels</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/PCB_Design_EasyEDA2.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/easyeda-layout-detail.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 25 · Printed PCB layout used for physical fit checking</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Checking PCB On Paper.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/pcb-paper-fit-check.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 26 · Manufactured PCB received from fabrication</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/PCB Received.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/manufactured-pcb.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 27 · Second view of the manufactured PCB</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/PCB Received 1.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/manufactured-pcb-detail.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 28 · Assembled PCB with ESP32, relay, and components — view 1</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Components Solder On PCB 1.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/assembled-pcb-01.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 29 · Assembled PCB — view 2</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Components Solder On PCB 2.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/assembled-pcb-02.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 30 · Assembled PCB — component placement close-up</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Components Solder On PCB 3.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/assembled-pcb-03.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 31 · Assembled PCB — side and terminal view</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/PCB/Components Solder On PCB 4.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/pcb/assembled-pcb-04.jpg</code></sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

### 🛠️ Enclosure Fit Checks & Installation

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 32 · Enclosure placed over the printed board reference — view 1</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/pcb printred on paper 1.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/enclosure-pcb-fit-01.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 33 · Controller enclosure and wiring over printed reference — view 2</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/pcb printred on paper 2.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/enclosure-pcb-fit-02.jpg</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 34 · Controller and cable placement over printed reference — view 3</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device/pcb printred on paper3.jpeg</code><br><strong>Recommended repository path:</strong> <code>assets/images/devices/enclosure-pcb-fit-03.jpg</code></sub>
    </td>
    <td width="50%" valign="top" align="center">
      <strong>IMAGE 35 · Complete installation wiring overview</strong>
      <p>📷 <strong>PASTE IMAGE HERE</strong></p>
      <sub><strong>Original file:</strong> <code>Images/Device Installing & Setting/NanoTankTron Installation.jpg</code><br><strong>Recommended repository path:</strong> <code>assets/images/installation/nano-tank-tron-installation.jpg</code></sub>
    </td>
  </tr>
</table>

### 🎬 Project documents and demonstration media

| Resource | Link | Use |
|---|---|---|
| User manual and project documents | [Open documentation folder](https://drive.google.com/drive/folders/1praNxHYyrrGUPNPyIvxIXTlMfx6yrW6l?usp=drive_link) | Operating instructions and project records |
| Original project images | [Open image folder](https://drive.google.com/drive/folders/12XSSQZh49fKUnTtyKKh2mon5g22oe2Tw?usp=drive_link) | Source photographs mapped to the 35 placeholders above |
| Project videos | [Open video folder](https://drive.google.com/drive/folders/1nbLcSd78o-stb8ZVPlKBmjEF-ONd9-fE?usp=drive_link) | PCB paper check, PCB unboxing, and working-device demonstration |
| Related FYP project | [Open related project folder](https://drive.google.com/drive/folders/1jNq4hGeBd0mo_9_zX875OO-P09NawR9b?usp=drive_link) | Additional project material supplied by the developer |

Access to these folders depends on Google Drive sharing permissions. Before uploading any photograph publicly, inspect it for passwords, login details, router names, private serials, and confidential information.

---

<a id="26-suggested-repository-structure"></a>
## 🗂️ 26. Suggested Repository Structure

A clean repository layout could look like this:

```text
Nano-Tank-Tron/
│
├── README.md
│
├── firmware/
│   └── Nano_Tank_Tron/
│       └── Nano_Tank_Tron.ino
│
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   ├── gerber/
│   └── bom/
│
├── assets/
│   ├── images/
│   │   ├── project/
│   │   ├── devices/
│   │   ├── pcb/
│   │   ├── dashboard/
│   │   └── installation/
│   └── videos/
│
├── docs/
│   ├── user-manual.pdf
│   ├── installation-guide.pdf
│   └── test-report.md
│
├── .gitignore
└── LICENSE
```

Suggested repository practices:

- Keep the main README at the repository root.
- Add the actual EasyEDA project and fabrication files if public hardware reproduction is intended.
- Include a real wiring diagram for each supported PCB revision.
- Keep credentials and private configuration out of version control.
- Use short, descriptive image filenames.
- Add a hardware revision and firmware version to every published release.
- Keep a changelog when pump logic, pin assignments, wireless communication, or safety behavior changes.
- Store each published firmware binary with the matching source commit and hardware revision.
- Keep raw manufacturing files and assembly records in a clearly named hardware release folder.
- Do not upload unredacted photos or local configuration backups.

### Suggested first public release contents

| File / folder | What to include |
|---|---|
| `README.md` | Project overview, full setup/operation guide, and the 35 image placeholders completed with your photos. |
| `firmware/` | The sanitized sketch and any example configuration required to compile it. |
| `hardware/` | Only the schematic, PCB source, fabrication outputs, and BOM that are ready for public release. |
| `assets/images/` | Redacted project photos using the recommended gallery paths. |
| `docs/` | Public user manual, installation guide, commissioning checklist, and verified test report. |
| `LICENSE` | The license you have chosen for the materials you own and intend to share. |

Do not imply that a schematic, BOM, Gerber set, or formal test report is included until those files have actually been added and reviewed.

### Public repository release checklist

- [ ] README image placeholders are replaced or intentionally retained.
- [ ] The main hero image contains no exposed credentials or private identifiers.
- [ ] Every image path used in the README exists in the repository.
- [ ] Firmware source uses safe, non-production example credentials only.
- [ ] No device password, company password, Wi-Fi credential, key, or secret appears in source history.
- [ ] Board target and hardware/PCB revision are clearly stated.
- [ ] Wiring diagrams match the firmware pin mapping.
- [ ] The license is selected and added, or reuse is explicitly left without permission.
- [ ] Test records distinguish verified behavior from untested behavior.
- [ ] README links and external media permissions are checked.

---

<a id="27-security-before-publishing"></a>
## 🔐 27. Security Before Publishing

<div align="center">
  <strong>🔒 PUBLIC-REPOSITORY SECURITY CHECK</strong>
</div>

The uploaded firmware contains hard-coded default device credentials and a separate company-level support credential. **Do not publish or distribute the firmware unchanged as a production-ready secure release.** The actual credential strings are intentionally not reproduced in this README. Rotate any value that may already have been shared, and remove secrets from the source before committing the firmware publicly.

Before making the repository public:

1. Replace all default credentials with unique values for development and deployment.
2. Remove hard-coded support/master credentials from the public source, or move secrets to a private configuration mechanism that is excluded from Git.
3. Provide a safe example configuration file containing placeholders only.
4. Set a unique `DEVICE_SERIAL_NUMBER` for every physical controller.
5. Review maintenance commands, password-reset behavior, pairing, and firmware-update authorization.
6. Redact Wi-Fi passwords and login fields from screenshots and videos.
7. Remove saved router credentials, device passwords, keys, and private identifiers from any files being committed.
8. Do not treat the local dashboard as suitable for direct exposure to the public Internet.
9. Use a strong device password and restrict physical access to the controller.
10. Re-test normal access, restricted access, pairing, and firmware update after changing the authentication design.

A `.gitignore` file should exclude private credential/configuration files, local build outputs, and any unredacted installation screenshots. Never commit a real password and then assume deleting it in a later commit removes it from Git history.

---

<a id="28-safety-notice"></a>
## ⚠️ 28. Safety Notice

This project controls a pump and may be installed near mains-voltage equipment. Mains electricity, motors, water, and conductive sensor wiring create hazards that must be handled correctly.

- Isolate power before installing, inspecting, or changing wiring.
- Have a qualified electrician make and inspect mains and pump connections.
- Verify the pump voltage, current, inrush, relay contact rating, protective devices, cable size, enclosure, and required protective earth.
- Never connect ESP32 GPIOs to mains voltage.
- Never connect a sensor common to mains neutral or protective earth.
- Keep the controller PCB, connectors, and cable joints dry and protected.
- Do not bypass source-water, probe, or other protection logic during normal use.
- Remember that Emergency ON bypasses software interlocks and can run the pump in an unsafe water condition.
- Verify pump-OFF behavior and all protections before unattended use.
- Do not leave the first live fill unattended.

This README is for educational and engineering documentation. It is not a substitute for the exact product schematic, installation instructions, professional electrical assessment, or applicable local regulations.

---

<a id="29-license"></a>
## 📄 29. License

No license has been selected in the supplied project material. Until a license is added to the repository, users should not assume they have permission to reuse, modify, manufacture, or redistribute the firmware, PCB design, images, or documentation.

Choose and add a license only after deciding how the firmware, hardware design, photographs, and documentation may be used. A license for the code does not automatically grant rights to third-party images or other separately owned materials.

---

<a id="30-developer"></a>
## 👨‍💻 30. Developer

**Anees Ur Rehman**  
Mechatronics Engineering  
University of Engineering and Technology, Peshawar, Pakistan

- **GitHub:** [Master-Anee](https://github.com/Master-Anee)
- **LinkedIn:** [Anees Ur Rehman](https://linkedin.com/in/anees-ur-rehman-21pwmct0795)

---

<div align="center">
  <h2>💧 NANO TANK TRON</h2>
  <p><strong>Smarter sensing. Safer control. Better water management.</strong></p>
  <p>Designed & developed by <strong>Anees Ur Rehman</strong></p>
  <p>
    <a href="https://github.com/Master-Anee">GitHub</a> &nbsp; • &nbsp;
    <a href="https://linkedin.com/in/anees-ur-rehman-21pwmct0795">LinkedIn</a>
  </p>
  <sub>Built with embedded systems, electronics, and a passion for automation.</sub>
  <br><br>
  <a href="#top">⬆ Back to top</a>
  <br>
  <sub>Project documentation describes the supplied firmware and project notes; always validate the exact hardware revision before installation.</sub>
</div>
