# RobotAnno SJ603-A (SJ603A-R540) Robotic Arm Documentation

Official technical drawings, kinematic specifications, and operation manuals for the **RobotAnno SJ603-A (SJ603A-R540)** 6-axis robotic arm.

## Repository Contents

| Suggested Filename | Original Drawing / Title | Description |
| :--- | :--- | :--- |
| `01_SJ603A-R540_Assembly_BOM_GearRatios.pdf` | `SJ603A-R540总装图1` (`SJ603A-R540-ASM1`) | Internal cross-section assembly drawing, Bill of Materials (BOM), joint reduction gear ratios (`A1`–`A6`), base mounting dimensions (`Ø200±0.05 P.C.D`), and fastener specifications. |
| `02_SJ603A-R540_Assembly_DH_Parameters.pdf` | `SJ603A-R540总装图2` (`SJ603A-R540-ASM2`) | External assembly drawing detailing Denavit-Hartenberg (DH) link lengths (`L1`–`L7`), end-effector flange mounting dimensions (`Ø64±0.05 P.C.D`), and housing cover fasteners. |
| `03_SJ603A-R540_Internal_Wiring_Reference.pdf` | `SJ603A-R540做线参考尺寸图` | Internal layout showing servo motor power ratings (`DC24V 100W` / `50W`), internal cable routing reference dimensions, and base placement for the controller and battery pack. |
| `04_SJ603A-R540_Workspace_Dimensions.pdf` | Workspace & Installation Dimensions | Range-of-motion envelope illustrating maximum reach (`R541.6 mm`), vertical height (`881.6 mm`), joint angle limits, base footprint, and tool flange dimensions. |
| `05_SJ603-A_User_Manual_EN_2021.pdf` | `SJ603-A Robotic Arm Manual` (Feb 2021) | Complete operation manual covering safety guidelines, USB-to-RS232 driver setup, `RobotAnno V2.0` software usage, multi-turn zero-point calibration, DB8 I/O pinouts, controller parameters (`Parameter.ini` / `AM.ST`), and G-code examples. |

## Quick Hardware Reference

* **Axes:** 6-DOF
* **Max Reach:** `541.6 mm`
* **Max Vertical Height:** `881.6 mm`
* **Power Supply:** `DC 24V` (`100W` motors on J1–J4, `50W` motors on J5–J6)
* **Communication:** RS232 (`115200` baud rate)
* **Default Software Password:** `1101` (required for downloading files in `RobotAnno V2.0`)

### Joint Reduction Ratios (`ASM1`)
* **J1 (A1):** `81.6`
* **J2 (A2):** `101`
* **J3 (A3):** `81`
* **J4 (A4):** `81.6`
* **J5 (A5):** `81`
* **J6 (A6):** `50`

### Kinematic Link Lengths (`ASM2`)
* **L1:** `163 mm`
* **L2:** `260 mm`
* **L3:** `30 mm`
* **L4:** `280 mm`
* **L5:** `65 mm`
* **L6 / L7:** `0 mm`

## Manufacturer Information
* **Manufacturer:** Robot Anno (Shenzhen) Co., Ltd
* **Website:** [robotanno.com](http://robotanno.com)
