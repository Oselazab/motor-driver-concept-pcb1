# Discrete Dual MOSFET H-Bridge Motor Driver (IR2103PBF + RU3560L)

![Discrete Dual H-Bridge Cover Banner](assets/banner.png)

A **69.5 mm × 67.6 mm** discrete dual-channel H-bridge motor driver designed in **EasyEDA Pro** for high-current inductive loads exceeding the limits of integrated motor driver ICs. The power stage uses **eight `RU3560L` (40 V / 50 A, 28 mΩ) TO-252 N-channel MOSFETs** driven by **four `IR2103PBF` half-bridge gate drivers**, stitched with **153 thermal/power vias** across **24 copper pour zones**, and equipped with **four onboard tactile switches** for standalone bench testing.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Dimensions** | 69.5 mm × 67.6 mm with 4× corner M3 mounting holes |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), **153 vias**, **24 copper pour zones**, 766 mm tracks |
| **Routing & Parts** | 61 components, 33 nets, **0 unrouted** |
| **Power MOSFETs** | 8× RU3560L TO-252 N-channel MOSFETs (40 V, 50 A, 28 mΩ) + 8× SS56U SMA Schottky diodes |
| **Gate Drivers** | 4× IR2103PBF DIP-8 half-bridge drivers + 4× US2M bootstrap diodes + 4× 680 nF bootstrap caps + 8× 10 Ω gate resistors |
| **Filtering & Logic** | 2× 470 µF electrolytic + 5× 10 µF ceramic caps, 4× 10 kΩ pull-downs |
| **Interfaces & Debug** | Top-edge 6-pin KF127-5.0 power/motor block (`MOTOR_1`, `-`, `+`, `MOTOR_2`); Bottom-edge XH2.54-5P (`CN1`), 4× YTS-E004 tactile test buttons (`SW1–SW4`), 4× direction LEDs |
| **Validation Status** | Concept design — fully routed, unbuilt (hardware bring-up pending) |

---

## System Architecture

![Discrete Dual H-Bridge Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Full-Discrete N-Channel H-Bridge Topology:** Using all-N-channel `RU3560L` MOSFETs with bootstrapped `IR2103PBF` half-bridge drivers achieves lower conduction losses and higher surge capability than integrated monolithic drivers, with built-in cross-conduction/dead-time protection from the IR2103PBF.
- **Thermal & High-Current Copper Design:** Heavy Top and Bottom copper polygons (24 distinct zones) stitched with **153 through-vias** maximize current-carrying capacity and heat spreading across the TO-252 drain tabs.
- **Strict Signal-to-Power Segregation:** High-current power and motor terminals occupy the top edge while low-voltage logic inputs (`CN1`) and manual test buttons (`SW1–SW4`) sit on the opposite bottom edge to minimize EMI coupling into the control harness.
- **Standalone Bench Verification:** Four onboard tactile pushbuttons and direction LEDs allow testing each half-bridge channel directly on a bench power supply without a microcontroller attached.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of Discrete Dual H-Bridge](motor-driver-concept-pcb1.png)

### 2D Copper Layout (EasyEDA Pro)
![Discrete Dual H-Bridge 2D PCB Layout](assets/pcb-2d.png)

### Schematic (EasyEDA Pro)
![Discrete Dual H-Bridge Schematic](assets/schematic.png)
