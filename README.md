# Smart Nano Tank – ESP32 Intelligent Water Management System

### Intelligent Water-Level Monitoring | Automated Pump Control | Embedded Systems | IoT | PCB Design

**Developed by:** Anees Ur Rehman  
**Engineering Discipline:** Mechatronics Engineering  
**Controller:** ESP32 DevKit V1  
**Programming Language:** Embedded C++ (Arduino Framework)  
**Project Year:** 2026  
**Project Status:** Completed Project  

---

<!-- ====================================================== -->
<!-- PROJECT HERO IMAGE                                      -->
<!-- Add your main Smart Nano Tank hardware photograph here. -->
<!-- Suggested path: assets/images/smart-nano-tank-overview.jpg -->
<!-- ====================================================== -->

<!-- ![Smart Nano Tank Project](assets/images/smart-nano-tank-overview.jpg) -->

---

## 1. Project Overview

Smart Nano Tank is an ESP32-based intelligent water-management system developed to automate water-level monitoring and pump operation.

The system uses conductive water-level probes to monitor the upper storage tank and a lower water reservoir (sump). Based on the detected water levels, configured operating modes and safety conditions, the controller manages the water pump through an active-low relay interface.

The project combines embedded firmware, electronic hardware, PCB design, sensor interfacing, wireless communication and a browser-based monitoring dashboard into an integrated engineering solution.

The system provides automatic water filling, manual pump control, scheduled operation, emergency control, sump protection, local visual indication and configurable monitoring through a Wi-Fi-based web interface.

The design supports both a single-controller configuration and an optional two-controller arrangement in which tank information can be exchanged wirelessly.

## 2. Project Objectives

The primary objectives of Smart Nano Tank are:

- Develop an intelligent water-level monitoring system.
- Automate water filling according to configurable tank-level targets.
- Prevent pump operation when the lower reservoir has insufficient water.
- Provide manual, automatic and scheduled pump operation.
- Implement emergency pump shutdown and protection interlocks.
- Develop a local web-based monitoring and configuration interface.
- Provide real-time visual feedback through LEDs and an OLED display.
- Design a dedicated ESP32 controller PCB.
- Support optional wireless communication between two controller nodes.
- Develop a modular and expandable embedded control architecture.

## 3. Key Features

### 3.1 Intelligent Water-Level Monitoring

- Four upper-tank sensing thresholds:
  - 25%
  - 50%
  - 75%
  - 100%
- Two lower-reservoir sensing points:
  - Lower-level cutoff
  - Upper-level refill confirmation
- Conductive-probe-based sensing.
- Pulsed common sensing reference.
- Detection of inconsistent probe states.

### 3.2 Intelligent Pump Management

- Automatic water filling.
- Manual pump control.
- Timed pump operation.
- Scheduled operation.
- Emergency STOP functionality.
- Supervised emergency ON operation.
- Automatic pump shutdown based on protection conditions.
- Fill-progress monitoring.
- Sump-level protection.

### 3.3 Local Monitoring and User Interface

- Wi-Fi-based local web dashboard.
- Tank-level visualization.
- Pump operating-state indication.
- Sump monitoring.
- Operating-mode selection.
- Timer and scheduling controls.
- Network and device-status information.
- Device configuration interface.
- Six local LED indicators.
- 128 × 64 SH1106 OLED display.

### 3.4 Wireless Communication

The system supports an optional two-device architecture.

In this arrangement:

- One ESP32 controller monitors the upper storage tank.
- A second ESP32 controller monitors the lower reservoir and pump-control interface.
- Tank information is exchanged through the configured wireless peer communication mechanism.
- Stale or unavailable peer information blocks new pump-start commands.

The system can also operate using a single ESP32 controller connected to both tank sensing interfaces.

---

## 4. System Architecture

The Smart Nano Tank system is divided into hardware sensing, embedded control, pump actuation, local indication and user-interface components.

### Functional Architecture

<!-- IMAGE PLACEHOLDER:
Add your system architecture block diagram here.
Suggested path: assets/images/system-architecture.png
-->

<!-- ![Smart Nano Tank System Architecture](assets/images/system-architecture.png) -->

The general control architecture is:

```text
                 WATER LEVEL SENSING
                         |
             +-----------+-----------+
             |                       |
        MAIN TANK                 SUMP
       4 PROBES                2 PROBES
             |                       |
             +-----------+-----------+
                         |
                    ESP32 CONTROLLER
                         |
             +-----------+-----------+
             |           |           |
          FIRMWARE    MONITORING   COMMUNICATION
          CONTROL     INTERFACE    INTERFACE
             |           |           |
             |       WEB DASHBOARD   |
             |       OLED DISPLAY    |
             |       LED INDICATORS  |
             |                       |
             +-----------+-----------+
                         |
                  PUMP CONTROL LOGIC
                         |
                   RELAY INTERFACE
                         |
                     WATER PUMP
