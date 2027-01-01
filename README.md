# 🔌 PCB Designs in Altium Designer

![Altium](https://img.shields.io/badge/EDA-Altium_Designer-gold) ![Boards](https://img.shields.io/badge/Boards-2-blue)

Two boards I drew in Altium Designer, with their schematics and libraries.

## IR sensor board
An LM358 op-amp board with three IR333C-A infrared parts and a potentiometer to set the threshold.

![Component placement of the IR sensor board](images/ir-sensor-top.png)

*Placement and silkscreen, drawn from the PCB file. The copper routing is not finished in this file.*

| Part | Qty | Designators |
|---|---|---|
| 0603 ±5% 10K | 3 | R1, R3, R4 |
| LM358P | 1 | U1 |
| 3362P-1-503 | 1 | R2 |
| PZ254V-11-03P | 1 | H1 |
| IR333C-A | 3 | 1r2, IR1, IR3 |

## Arduino Mega Pro shield
A carrier shield for the Arduino Mega Pro 2560 with an XL4015 step-down regulator and an XT60 power connector.

| Part | Qty | Designators |
|---|---|---|
| C0805 | 6 | C1, C2, C3, C4, C5, C6 |
| MT-0-102-A101-M200-RS | 1 | S0 |
| XL4015E1 | 1 | B1 |
| BZT52C12 | 1 | D1 |
| 0805 Res | 3 | R1, R2, R3 |
| XT60 | 1 | U1 |
| Arduino Mega pro 2560 | 1 | U2 |

## Files
| Folder | Contents |
|---|---|
| `arduino-mega-pro-shield/` | Project, schematic, PCB document, symbol and footprint libraries |
| `ir-sensor-board/` | Project, schematic, PCB document, symbol and footprint libraries |

## Opening a design
Open the `.PrjPcb` file in Altium Designer. Document paths may need re-linking after cloning.

## Next steps
Finish the routing, run the design rule check and export Gerber files before ordering.

---

**Aws Gharaibeh** · Mechatronics engineering student · [All my projects](https://github.com/awsalgharaibeh) · [LinkedIn](https://www.linkedin.com/in/aws-gharaibeh-ba1755332/) · [Email](mailto:awsalgharaibeh@gmail.com)
