### Not Verified, all this can change

> ℹ️ **Note:** This board hasn't been built and tested as it is, but the same power protection and soft touch bypass circuit is in use in pedals I sell, so it should work.

> ⚠️ **Important:** The footswitch does nothing until the ATtiny412 is programmed. Flash it with the [Sheepylove MCU code](https://github.com/szukalski/sheepylove-mcu) (the `ATtiny412` folder) over the UPDI pads.

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Pads](#pads)
5. [BOM](#bom)
6. [Firmware](#firmware)
7. [Notes](#notes)

## Introduction

The Soft Touch IO Board is the jack end of a 125B pedal on one board: the DC jack, the input and output jacks, reverse-polarity and over-voltage protection for the 9 V supply, and relay bypass switched by a momentary (soft touch) footswitch. An ATtiny412 reads the footswitch and drives a latching relay, and it switches the status LED on the effect board.

The effect board connects the same way it would to a 3PDT footswitch board (IN, ground, SW, OUT), plus two pads for the protected 9 V.

The bypass circuit is the one Sheepylove uses on their SmartIO board, and it runs their firmware.

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/Soft-Touch-IO-Board/soft-touch-io-board-schematic.svg)

## PCB
| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/Soft-Touch-IO-Board/soft-touch-io-board-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/Soft-Touch-IO-Board/soft-touch-io-board-pcb-back.png) |

The back is shown as viewed from the back of the board. The board is 57.6 x 31.1 mm; it is 43 mm wide at the jacks and widens below them.

All of the surface mount parts are on the front, the same side as the jacks, so the board can be assembled on one side.

Gerbers: [GERBER-Soft-Touch-IO-Board-r2026-12-05.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/Soft-Touch-IO-Board/GERBER-Soft-Touch-IO-Board-r2026-12-05.zip)

Assembly files for the surface mount parts: [BOM](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/Soft-Touch-IO-Board/BOM-Soft-Touch-IO-Board.csv) and [CPL](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/Soft-Touch-IO-Board/CPL-Soft-Touch-IO-Board.csv)

## Pads

The board mounts with the parts facing into the enclosure, so the pads are wired from the back. Seen from the back, the EFFECT pads read IN, -, SW, OUT from left to right, so the wires run straight to the effect board without crossing.

| Pad | Connects to |
|-----|-------------|
| GND / 5V / UPDI | Programming header for the ATtiny412 |
| IN | To the effect board's input |
| - | Effect board ground |
| SW | The status LED's cathode on the effect board; switched to ground when the effect is on |
| OUT | From the effect board's output |
| + / - | Protected 9 V and ground, to power the effect board |
| FSW | Momentary (normally open) footswitch; either way around |

## BOM

### Resistors

| Component Name | Value | Note |
|----------------|-------|------|
| R100, R101, R102, R103 | 1M | 0805 |
| R104 | 10k | 0805 |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C100 | 1u | 0805 |
| C101 | 100n | 0805 |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D100 | 15V Zener | SOD-123 |
| D101 | 10V Zener | SOD-123 |
| D102 | 7.5V Zener | SMA |

### Transistors

| Component Name | Value | Note |
|----------------|-------|------|
| Q100, Q101, Q102 | AO3401A | SOT-23 P-channel MOSFET |
| Q103 | 2N7002 | SOT-23 N-channel MOSFET, switches the status LED |

### ICs and relay

| Component Name | Value | Note |
|----------------|-------|------|
| U1 | ATtiny412 | SOIC-8; ships blank, see [Firmware](#firmware) |
| REG100 | 78L05 | SOT-89 |
| K1 | HFD4/4.5-LSR | Latching relay, 4.5 V single coil, surface mount |

### Jacks and connectors

| Component Name | Value | Note |
|----------------|-------|------|
| J1 | DC jack | Board mount 2.1 mm barrel jack, Würth 694106301002 (the footprint is drawn for it). The [Tayda A-4118](https://www.taydaelectronics.com/dc-power-jack-2-1mm-barrel-type-pcb-mount.html) has the same pin layout and should fit too, but hasn't been test fitted |
| J2 - IN, J3 - OUT | 1/4" mono jack | Tayda A-6976 |
| J4 - UPDI | 3 pin header | Programming |
| J5 - EFFECT | 4 pads | IN, -, SW, OUT |
| J6 - POWER | 2 pin header | Protected 9 V out |
| SW1 - FSW | 2 pin header | Momentary SPST footswitch, normally open |

The LCSC part numbers for the surface mount parts are in the assembly BOM.

## Firmware

The ATtiny412 ships blank, and the footswitch, relay and LED do nothing until it is programmed. Use the [Sheepylove MCU code](https://github.com/szukalski/sheepylove-mcu), the `ATtiny412` folder. The board's pin assignments match it: PA6 and PA2 drive the relay coil, PA1 the LED, PA3 reads the footswitch and PA7 senses over-voltage.

Program it through the UPDI header (GND, 5V, UPDI) with a UPDI programmer such as the Adafruit UPDI Friend.

## Notes
1. The supply is 9 V center negative. A reversed plug or too high a voltage is blocked rather than passed on to the effect.
2. The status LED and its current limiting resistor go on the effect board, wired from 9 V to the SW pad, the same as with a 3PDT footswitch board.
3. The effect's input is grounded in bypass.
4. The jacks sit 15 mm either side of the DC jack. Check the fit against your effect board and enclosure before drilling; this board hasn't been test fitted in a 125B yet.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The firmware is Sheepylove's and is not covered by this license.

## Versions
* **2026.12.05** - EFFECT pads turned around: they now read IN, -, SW, OUT from the back of the board, the side you wire from. Traces tidied.
* **2026.12.04** - First release. The board itself hasn't been built yet; the circuit is proven in other builds.

---
Files for this board live in the main repository: [Utility-Boards/Soft-Touch-IO-Board/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Utility-Boards/Soft-Touch-IO-Board)
