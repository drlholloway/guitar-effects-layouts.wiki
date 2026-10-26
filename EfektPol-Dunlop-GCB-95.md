![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-dunlop-gcb-95-layout.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Layout](#layout)
3. [BOM](#bom)
4. [Notes](#notes)

## Introduction
**Dunlop GCB-95 Cry Baby** is a turret board layout of the Dunlop GCB-95 Cry Baby by **EfektPol** ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), who shared it to be hosted here. The Cry Baby wah: an inductor-based resonant filter swept by the treadle pot.

The layout is a DIY Layout Creator drawing of two terminal strips. EfektPol shares it under the same Creative Commons BY-NC-SA 4.0 license as the layouts on this wiki.

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Wah | Pot | Wah treadle pot |

## Layout
![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-dunlop-gcb-95-layout.png)

Layout file: [efektpol-dunlop-gcb-95.diy](https://github.com/drlholloway/guitar-effects-layouts/raw/main/EfektPol-Turret-Layouts/efektpol-dunlop-gcb-95.diy) (open it in [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) to zoom in or edit it)

The image is rendered from the layout file. Electrolytic capacitors show their negative stripe and diodes their cathode band at the marked end.

### Revisions

| Date | Change |
|------|--------|
| 2026-10-26 | EfektPol's updated layout: R14 (470k) and the green wire to the 220nF output capacitor now start on Q2's collector turret, alongside R8, instead of the turret with R9 (82k). If you built from the earlier layout, move both. |
| 2026-10-15 | First version hosted here. |

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R1 | 2.2M |  |
| R2 | 1k |  |
| R3 | 10k |  |
| R4 | 1.8M |  |
| R5 | 68k |  |
| R6 | 22k |  |
| R7 | 390R |  |
| R8 | 470k |  |
| R9 | 82k |  |
| R10 | 33k |  |
| R11 | 1.5k |  |
| R12 | 10k |  |
| R13 | 1k |  |
| R14 | 470k |  |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1 | 10nF | Film |
| C2 | 22pF | Ceramic |
| C3 | 10nF | Film |
| C4 | 4.7uF | Electrolytic |
| C5 | 10nF | Film |
| C6 | 220nF | Film |
| C7 | 220nF | Film |
| C8 | 100nF | Film |
| C9 | 220uF | Electrolytic |

### Inductors

| Component Name | Value | Note |
|----------------|-------|------|
| L1 | 500mH | Wah inductor |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D1 | 9V1 zener | Supply protection |

### Transistors and ICs

| Component Name | Value | Note |
|----------------|-------|------|
| Q1 | MPSA13 | Pinout CBE as drawn |
| Q2 | MPSA18 | Pinout CBE as drawn |
| Q3 | MPSA18 | Pinout EBC as drawn |

### Potentiometers and Switches

| Component Name | Value | Note |
|----------------|-------|------|
| VR1 - WAH | 100kA | Wah treadle pot |

### Hardware

| Component Name | Value | Note |
|----------------|-------|------|
| Terminal strips | 2 | As drawn |
| Footswitch | 3PDT | |
| audio jack x2 | mono | |
| dc jack | 9v | |

## Notes

1. The parts list is read from the layout file. Transistors and op-amps that the drawing shows only as labels are listed with the pinout the layout gives.
2. Check every transistor's pinout against its datasheet before you solder it; the layout labels the leg order it was drawn for.
3. Off-board wires (input, output, 9V and ground) are labeled at their ends; wire the 3PDT footswitch with a standard true-bypass scheme.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout by EfektPol is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). Credit EfektPol when you share it. To get in touch with EfektPol, message [@efektpol on Instagram](https://www.instagram.com/efektpol/).

---
Files for this layout live in the main repository: [EfektPol-Turret-Layouts/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/EfektPol-Turret-Layouts)
