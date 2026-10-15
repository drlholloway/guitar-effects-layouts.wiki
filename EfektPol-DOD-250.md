![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-dod-250-layout.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Layout](#layout)
3. [BOM](#bom)
4. [Notes](#notes)

## Introduction
**DOD 250 Overdrive Preamp** is a turret board layout of the DOD 250 Overdrive Preamp by **EfektPol** ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), who shared it to be hosted here. The grey-box DOD 250: a 741 op-amp gain stage into a pair of silicon clipping diodes.

The layout is a DIY Layout Creator drawing of two terminal strips. EfektPol shares it under the same Creative Commons BY-NC-SA 4.0 license as the layouts on this wiki.

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Gain | Pot | Gain of the op-amp stage |
| Level | Pot | Output volume |

## Layout
![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-dod-250-layout.png)

Layout file: [efektpol-dod-250.diy](https://github.com/drlholloway/guitar-effects-layouts/raw/main/EfektPol-Turret-Layouts/efektpol-dod-250.diy) (open it in [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) to zoom in or edit it)

The image is rendered from the layout file. Electrolytic capacitors show their negative stripe and diodes their cathode band at the marked end.

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| CLR | 4k7 | LED current limiting resistor, choose to taste (not given on the layout) |
| R1 | 10k |  |
| R2 | 1M |  |
| R3 | 47k |  |
| R4 | 100R |  |
| R5 | 20k |  |
| R6 | 470k |  |
| R7 | 20k |  |
| R8 | 10k |  |
| R9 | 1.5M |  |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1 | 22uF | Electrolytic |
| C2 | 2.2nF | Film |
| C3 | 25pF | Ceramic |
| C4 | 47nF | Film |
| C5 | 10uF | Electrolytic |
| C6 | 10nF | Film |
| C7 | 2.2nF | Film |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D1 | 1N4148 |  |
| D2 | 1N4148 |  |
| LED | LED 3mm | Status LED |

### Transistors and ICs

| Component Name | Value | Note |
|----------------|-------|------|
| IC1 | LM741 | Pins are labeled on the terminals |

### Potentiometers and Switches

| Component Name | Value | Note |
|----------------|-------|------|
| LEVEL | 100kA | 16mm pot |
| GAIN | 500kC | 16mm pot |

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
