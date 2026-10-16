### Verified

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Pads](#pads)
5. [BOM](#bom)
6. [Notes](#notes)

## Introduction

The 3PDT Utility Board is the smallest of the footswitch boards: a 3PDT and six pads, wired for true bypass with the effect input grounded in bypass. The pads follow the common JI / In / Gnd / Sw / Out / JO layout, so it drops into most pedal builds.

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Utility-Board/3pdt-utility-board-schematic.svg)

## PCB
| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Utility-Board/3pdt-utility-board-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Utility-Board/3pdt-utility-board-pcb-back.png) |

The back is shown as viewed from the back of the board. The board is 18.5 x 21.4 mm.

Gerbers: [GERBER-3PDT-Utility-Board-r2026-01-02.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/3PDT-Utility-Board/GERBER-3PDT-Utility-Board-r2026-01-02.zip)

## Pads

| Pad | Connects to |
|-----|-------------|
| JI | Input jack tip |
| In | To the effect input |
| Gnd | Ground |
| Sw | LED switch: grounded when the effect is on |
| Out | From the effect output |
| JO | Output jack tip |

## BOM

### Switches

| Component Name | Value | Note |
|----------------|-------|------|
| SW1 | 3PDT | Footswitch, mounts on the side marked "Switch on this side" |

## Notes
1. Sw is grounded when the effect is on, so connect it to the LED cathode (the LED and its resistor go from +9 V on the effect board).

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike).

## Versions
* **2026.01.02** - First release.

---
Files for this board live in the main repository: [Utility-Boards/3PDT-Utility-Board/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Utility-Boards/3PDT-Utility-Board)
