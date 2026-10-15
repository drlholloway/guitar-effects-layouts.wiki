![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-proco-rat-layout.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Layout](#layout)
3. [BOM](#bom)
4. [Notes](#notes)

## Introduction
**ProCo Rat** is a turret board layout of the ProCo Rat by **EfektPol** ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), who shared it to be hosted here. The ProCo Rat: an LM308 op-amp gain stage, silicon clipping diodes, the Filter control and a JFET output buffer.

The layout is a DIY Layout Creator drawing of two terminal strips. EfektPol shares it under the same Creative Commons BY-NC-SA 4.0 license as the layouts on this wiki.

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Drive | Pot | Distortion |
| Filter | Pot | Treble cut |
| Volume | Pot | Output volume |

## Layout
![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-proco-rat-layout.png)

Layout file: [efektpol-proco-rat.diy](https://github.com/drlholloway/guitar-effects-layouts/raw/main/EfektPol-Turret-Layouts/efektpol-proco-rat.diy) (open it in [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) to zoom in or edit it)

The image is rendered from the layout file. Electrolytic capacitors show their negative stripe and diodes their cathode band at the marked end.

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R1 | 10k |  |
| R2 | 10k |  |
| R3 | 1.5k |  |
| R4 | 1M |  |
| R5 | 1k |  |
| R6 | 47R |  |
| R7 | 560R |  |
| R8 | 100R |  |
| R9 | 100k |  |
| R10 | 100k |  |
| R12 | 2.2M |  |
| R13 | 2.2M |  |
| R14 | 1k |  |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1 | 1uF | Electrolytic |
| C2 | 22nF | Film |
| C3 | 3.3nF | Film |
| C4 | 4.7uF | Electrolytic |
| C5 | 10nF | Film |
| C6 | 100pF | Ceramic |
| C7 | 2.2uF | Electrolytic |
| C8 | 4.7uF | Electrolytic |
| C9 | 100uF | Electrolytic |
| C10 | 47uF | Electrolytic |
| C11 | 22nF | Film |
| C12 | 1nF | Film |
| C13 | 33pF | Ceramic |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D1 | 1N4148 |  |
| D2 | 1N4148 |  |
| D3 | 1N4001 | Reverse polarity protection |

### Transistors and ICs

| Component Name | Value | Note |
|----------------|-------|------|
| IC1 | LM308 | Pins are labeled on the terminals |
| Q1 | 2N5458 | Output buffer, pinout GDS as drawn |

### Potentiometers and Switches

| Component Name | Value | Note |
|----------------|-------|------|
| DRIVE | 100kA | 16mm pot |
| VOLUME | 100kA | 16mm pot |
| FILTER | 100kA | 16mm pot |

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
