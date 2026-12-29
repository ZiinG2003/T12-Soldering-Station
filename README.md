# T12 Soldering Station

Hardware design of a temperature-controlled soldering station for
T12 tips, designed in Altium Designer.

> **Status:** hardware design. Not yet tested. Firmware not started.

## Handpiece interface
| Block           | Implementation |
|-----------------|----------------|
| Heater supply   | 24 V, high-side P-MOSFET (AOD403) |
| Gate driver     | NPN transistor (MMBT5551) |
| Tip temperature | Thermocouple amplifier, MCP601, gain 250 |
| Cold junction   | 10k NTC |
| Sleep detection | Shake sensor input |
| Connector       | GX12, 5-pin |

## PCB
| Top | Bottom |
|:---:|:---:|
| ![Top](docs/top.png) | ![Bottom](docs/bot.png) |

![PCB layout](docs/layout.png)

## Schematic
![Schematic](docs/schematic.png) 
## Files
- [Schematic (PDF)](docs/schematic.pdf)
- `T12.PrjPcb`: Altium project
- `T12_sch.SchDoc`, `T12_pcb.PcbDoc`: schematic and PCB

## Roadmap
- [x] Schematic
- [ ] PCB layout review
- [ ] Board assembly and power-on test
- [ ] Firmware
