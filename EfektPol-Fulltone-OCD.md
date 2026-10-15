![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-fulltone-ocd-layout.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Layout](#layout)
3. [BOM](#bom)
4. [Notes](#notes)

## Introduction
**Fulltone OCD** is a turret board layout of the Fulltone OCD by **EfektPol** ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), who shared it to be hosted here. Fulltone's OCD: a 4558 op-amp drive with a pair of 2N7000 MOSFETs as clippers and an HP/LP switch.

The layout is a DIY Layout Creator drawing of two terminal strips. EfektPol shares it under the same Creative Commons BY-NC-SA 4.0 license as the layouts on this wiki.

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Gain | Pot | Drive |
| Tone | Pot | Treble cut |
| Volume | Pot | Output volume |
| Sw1 | Switch | HP/LP switch |

## Layout
![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-fulltone-ocd-layout.png)

Layout file: [efektpol-fulltone-ocd.diy](https://github.com/drlholloway/guitar-effects-layouts/raw/main/EfektPol-Turret-Layouts/efektpol-fulltone-ocd.diy) (open it in [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) to zoom in or edit it)

The image is rendered from the layout file. Electrolytic capacitors show their negative stripe and diodes their cathode band at the marked end.

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R1 | 22k |  |
| R2 | 33k |  |
| R3 | 18k |  |
| R4 | 10k |  |
| R5 | 150k |  |
| R6 | 10k |  |
| R7 | 220k |  |
| R8 | 10k |  |
| R9 | 2.5k |  |
| R10 | 1M |  |
| R11 | 39k |  |
| R12 | 10k |  |
| R13 | 10k |  |
| R14 | 470k |  |
| R15 | 100R |  |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1 | 47nF | Film |
| C2 | 68nF | Film |
| C3 | 100nF | Film |
| C4 | 100nF | Film |
| C5 | 100uF | Electrolytic |
| C6 | 10uF | Electrolytic |
| C7 | 10uF | Electrolytic |
| C8 | 22nF | Film |
| C9 | 220pF | Ceramic |
| C10 | 220pF | Ceramic |
| C11 | 1nF | Film |
| C12 | 1nF | Film |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D1 | 1N34A |  |

### Transistors and ICs

| Component Name | Value | Note |
|----------------|-------|------|
| Q1 | 2N7000 | MOSFET clipper |
| Q2 | 2N7000 | MOSFET clipper |
| IC1 | LM4558 | Not drawn as a part: its pins 1 to 8 are labeled on the terminals |

### Potentiometers and Switches

| Component Name | Value | Note |
|----------------|-------|------|
| SW1 - HP/LP | SPDT | On / On |
| VOLUME | 500kB | 16mm pot |
| TONE | 1kB | 16mm pot |
| GAIN | 1MA | 16mm pot |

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
