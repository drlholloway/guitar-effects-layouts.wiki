![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-green-russian-big-muff-layout.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Layout](#layout)
3. [BOM](#bom)
4. [Notes](#notes)

## Introduction
**Green Russian Big Muff** is a turret board layout of the Electro-Harmonix Big Muff Pi (Green Russian) by **EfektPol** ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), who shared it to be hosted here. The Sovtek Green Russian Big Muff Pi: four transistors, two clipping stages and the Big Muff tone control.

The layout is a DIY Layout Creator drawing of two terminal strips. EfektPol shares it under the same Creative Commons BY-NC-SA 4.0 license as the layouts on this wiki.

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Sustain | Pot | Gain |
| Tone | Pot | Big Muff tone control |
| Volume | Pot | Output volume |

## Layout
![Layout](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/EfektPol-Turret-Layouts/efektpol-green-russian-big-muff-layout.png)

Layout file: [efektpol-green-russian-big-muff.diy](https://github.com/drlholloway/guitar-effects-layouts/raw/main/EfektPol-Turret-Layouts/efektpol-green-russian-big-muff.diy) (open it in [DIY Layout Creator](https://github.com/bancika/diy-layout-creator) to zoom in or edit it)

The image is rendered from the layout file. Electrolytic capacitors show their negative stripe and diodes their cathode band at the marked end.

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R1 | 12k |  |
| R2 | 100k |  |
| R3 | 470k |  |
| R4 | 390R |  |
| R5 | 10k |  |
| R6 | 12k |  |
| R7 | 100k |  |
| R8 | 470k |  |
| R9 | 390R |  |
| R10 | 10k |  |
| R11 | 100k |  |
| R12 | 10k |  |
| R13 | 470k |  |
| R14 | 2k |  |
| R15 | 20k |  |
| R16 | 22k |  |
| R17 | 12k |  |
| R18 | 1k |  |
| R19 | 100k |  |
| R20 | 390R |  |
| R21 | 470k |  |
| R22 | 39k |  |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1 | 100nF | Film |
| C2 | 47nF | Film |
| C3 | 470pF | Ceramic |
| C4 | 100nF | Film |
| C5 | 47nF | Film |
| C6 | 470pF | Ceramic |
| C7 | 100nF | Film |
| C8 | 100nF | Film |
| C9 | 3.9nF | Film |
| C10 | 10nF | Film |
| C11 | 100nF | Film |
| C12 | 470pF | Ceramic |
| C13 | 100nF | Film |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D1 | 1N4148 | Not named on the layout; Big Muffs use silicon diodes such as 1N4148 |
| D2 | 1N4148 | Not named on the layout; Big Muffs use silicon diodes such as 1N4148 |
| D3 | 1N4148 | Not named on the layout; Big Muffs use silicon diodes such as 1N4148 |
| D4 | 1N4148 | Not named on the layout; Big Muffs use silicon diodes such as 1N4148 |

### Transistors and ICs

| Component Name | Value | Note |
|----------------|-------|------|
| Q1 | 2N5088 | Pinout CBE as drawn |
| Q2 | 2N5088 | Pinout CBE as drawn |
| Q3 | 2N5088 | Pinout CBE as drawn |
| Q4 | 2N5088 | Pinout CBE as drawn |

### Potentiometers and Switches

| Component Name | Value | Note |
|----------------|-------|------|
| VOLUME | 100kA | 16mm pot |
| TONE | 100kB | 16mm pot |
| SUSTAIN | 100kA | 16mm pot |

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
