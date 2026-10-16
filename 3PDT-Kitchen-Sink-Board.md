### Verified

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Pads](#pads)
5. [BOM](#bom)
6. [Notes](#notes)

## Introduction

The Kitchen Sink board puts every off-board connection a simple pedal needs onto one footswitch board. It has pads for the DC jack, the input and output jacks, a 9 V battery clip, the status LED and the effect board, and the LED's current limiting resistor is on the board. It was developed for Julius Audio.

The footswitch is wired for true bypass with the effect input grounded in bypass, and its third pole switches 9 V to the LED, so the LED lights when the effect is on.

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Kitchen-Sink-Board/3pdt-kitchen-sink-board-schematic.svg)

## PCB
| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Kitchen-Sink-Board/3pdt-kitchen-sink-board-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-Kitchen-Sink-Board/3pdt-kitchen-sink-board-pcb-back.png) |

The back is shown as viewed from the back of the board. The board is 25.1 x 20.6 mm.

Gerbers: [GERBER-3PDT-Kitchen-Sink-Board-r2026-04-25.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/3PDT-Kitchen-Sink-Board/GERBER-3PDT-Kitchen-Sink-Board-r2026-04-25.zip)

## Pads

| Pad | Connects to |
|-----|-------------|
| DC JACK + | DC jack positive (the sleeve on a center-negative jack) |
| DC JACK GND | DC jack negative (the center pin) |
| DC JACK DET | DC jack switched lug, connected to the battery + |
| IN TIP / RING / GND | Input jack, use a stereo (TRS) jack so the ring can switch the battery |
| OUT TIP / GND | Output jack |
| BATT + / - | 9 V battery clip |
| LED + / - | Status LED (R1 is in series on the - side) |
| FX BOARD V+ / GND | Power to the effect board |
| FX BOARD TO / FROM | TO goes to the effect input, FROM comes back from the effect output |

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R1 | 4k7 | LED current limiting resistor, choose to taste |

### Switches

| Component Name | Value | Note |
|----------------|-------|------|
| U1 | 3PDT | Footswitch, mounts on the side marked "3PDT THIS SIDE" |

## Notes
1. The battery is disconnected when the DC plug is in (DET) and when the input cable is pulled out (the ring of the input jack switches the battery -).
2. V+ to the effect board is always on; only the LED is switched.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike).

## Versions
* **2026.04.25** - First release.

---
Files for this board live in the main repository: [Utility-Boards/3PDT-Kitchen-Sink-Board/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Utility-Boards/3PDT-Kitchen-Sink-Board)
