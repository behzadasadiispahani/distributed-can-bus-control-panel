# Distributed CAN Bus Industrial Control & Engine Test Panel (STM32F103, STM32H743 & C# WPF)

> **Project Status: Active Development (~60% Complete — Core Architecture & 5 Node Roles Verified)**  
> This repository documents the system architecture, dynamic CAN commissioning protocol, safety interlock logic, and hardware platform design of a modular 31-node industrial control and engine-testing panel.  
> **Current Milestone:** Firmware for **5 distinct `STM32F103` node roles** (Master, 7-Segment Display, Analog Throttle/Sensor, 12V Relay Output, and PWM I/O) alongside the dynamic CAN address assignment and internal Flash storage routines has been implemented and verified on hardware. The remaining ~40% of the work—scaling assembly to all 30 uniform nodes, finalizing chassis wire-harness routing (CAN bus, display lines, and power distribution), and completing the `STM32H743` engine-logging firmware—is actively in progress.

---

## 📋 System Overview

A two-tier heterogeneous **CAN Bus** control and telemetry architecture engineered for engine testbeds and industrial automation panels. The system integrates **30 uniform `STM32F103` field nodes** (1 Master + up to 29 configurable Slaves) with a dedicated, high-performance **`STM32H743` engine data-acquisition node**, powered by a **220V AC charger + battery UPS** with a panel-mounted battery voltage bar-graph.

---

## 🏗️ Heterogeneous Network Architecture (Two-Tier Design)

To optimize cost, scalability, and deterministic real-time performance, processing responsibilities are split across two distinct hardware tiers on the same CAN bus:

### Tier 1: 30 Uniform Field & Panel Nodes (`STM32F103`)
* **Single PCB, Multiple Roles (Hardware Strapping):** All 30 `STM32F103` boards share an identical PCB design. At boot, each board identifies its functional role—**Master**, **7-Segment Display**, **Analog Input** (e.g., resistive throttle potentiometers), **12V Relay Output**, or **PWM I/O**—by reading **hardware pull-up/pull-down strapping resistors**.
* **Plug-and-Play Dynamic CAN Addressing:** Unconfigured slave boards boot with a shared factory default CAN ID. When connected sequentially to the bus, each new slave requests an address from the Master; the Master tracks the highest assigned ID and dynamically provisions a unique, conflict-free CAN address.
* **Internal MCU Flash Persistence:** Each board reserves dedicated pages in its internal Flash memory to retain its assigned CAN ID, board alias, I/O channel names, and display settings across power cycles.

### Tier 2: High-Speed Engine Telemetry Node (`STM32H743` Platform Reuse)
* **Modular Hardware Platform Reuse:** Built upon the custom multi-interface **`STM32H743` carrier platform** (originally developed for the [*Dual-Channel Servo Controller*](https://github.com) project and assembled here with an **application-specific BOM variant** and dedicated engine-telemetry firmware), demonstrating hardware platform reuse across distinct industrial domains.
* **High-Rate Acquisition & Multi-Protocol Connectivity:** Equipped with onboard **`CAN`, `RS232`, `RS422`, and `RS485`** transceivers, high-resolution `ADC` channels for engine temperature sensors, and hardware timer channels for PWM/RPM measurement.
* **Dual-Path Telemetry:** While publishing engine metrics onto the shared CAN bus for panel display, the `STM32H743` node can also connect directly to the **C# WPF** desktop suite for high-speed engine test logging.


| 31-Node Heterogeneous CAN Bus & Control Panel Architecture |
| :---: |
| <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/architecture/can-network-architecture.png" width="840" alt="31-Node CAN Bus Architecture"> |
| *Two-tier CAN network: 30 uniform `STM32F103` nodes (1 Master + 29 Slaves) + 1 high-speed `STM32H743` engine telemetry node* |

---

## ⚙️ Commissioning, Autonomous Routing & Safety Interlocks

### 1. C# WPF Discovery & Standalone Master Routing Table
* **RS232 Commissioning (`Master <-> C# WPF`):** Connecting the C# WPF application to the Master via `RS232` initiates a bus discovery sequence. The Master reports the active node count and retrieves metadata from all registered slaves so operators can edit node aliases and channel labels from the UI.
* **Offline Autonomous Operation:** Operators configure a routing table mapping analog sensor channels (such as throttle position) to specific 7-Segment display nodes. This routing map is saved inside the **Master's internal Flash**, allowing the physical control panel to operate **100% independently** without a connected PC.

### 2. Dual-Mode Safety Interlock (Local Autonomous vs. Remote Authorization)
* **Protected Critical Actuators:** Panel switches wired to slave input nodes do not directly energize high-power relays (such as fuel pumps, warning sirens, or 12V industrial indicator lamps).
* **Mode-Dependent Gating:**
  * **Remote Mode Active:** Switch state changes on the panel are intercepted by the Master and routed to the C# WPF console, requiring explicit operator confirmation before actuating the target relay node.
  * **Local Mode (Standalone):** When the panel's Local/Remote key switch is set to Local, the Master automatically authorizes and executes relay commands deterministically.

---

## 📸 Hardware Prototype & Current Build (~60% Milestone)

| Control Panel Front Chassis (In Progress) | Stacked `STM32F103` Nodes (5 Roles Tested) | `STM32H743` Telemetry Carrier Variant |
| :---: | :---: | :---: |
| <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/hardware/control-panel-enclosure.JPG" width="330" alt="Control Panel Enclosure"> | <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/hardware/stm32f103-node-stack.JPG" width="185" alt="Stacked STM32F103 CAN Nodes"> | <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/hardware/stm32h743-carrier-variant.JPG" width="330" alt="STM32H743 Carrier Board Variant"> |
| *16× 7-segment display slots, dual throttle sliders, battery bar-graph & switch cutouts* | *5 verified `STM32F103` boards on shared CAN bus with relays, 7-seg & RS232 link* | *Custom BOM population on `STM32H743` platform with onboard `MAX3232` & industrial I/O* |


---

## 🔧 Remaining Work & Engineering Roadmap (~40% In Progress)

* **Full-Scale Hardware Assembly & Harness Routing:** Completing assembly of all 30 `STM32F103` modules and engineering clean, noise-immune wiring harnesses for differential CAN lines, 7-segment display buses, and 12V/battery power distribution inside the panel chassis.
* **Full-Bus Stress & Arbitration Testing:** Validating CAN bus load margins, message latency, and fault recovery with all 31 nodes active simultaneously.
* **UI & Firmware Finalization:** Completing the `STM32H743` direct logging integration and finalizing the C# WPF configuration views.

---

## 📂 Repository Structure

```text
├── docs/
│   ├── architecture/                 # Two-tier 31-node CAN topology & Local/Remote safety diagrams
│   └── hardware/                     # Photos of verified STM32F103 nodes, STM32H743 board & panel build
├── README.md                         # System architecture, dynamic CAN protocol & roadmap
└── LICENSE                           # Proprietary All-Rights-Reserved notice
```
