### Not Verified, all this can change

> ℹ️ **Note:** This board hasn't been built yet.

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Pads](#pads)
5. [BOM](#bom)
6. [Assembly](#assembly)
7. [Notes](#notes)

## Introduction

The 4P3T Circuit Order and Blender puts two effects in either order, or side by side, from one rotary switch. The input, the output and both returns are buffered.

| ORDER position | Signal path | LED (seen from the controls) |
|----------------|-------------|------------------------------|
| 1 | IN > FX1 > FX2 > OUT | Right |
| 2 | IN > FX1 + FX2 in parallel > BLEND > OUT | Middle |
| 3 | IN > FX2 > FX1 > OUT | Left |

In the parallel position the BLEND pot sweeps from one effect to the other. The PHASE toggle inverts the second effect's return, for when the two effects cancel each other in parallel.

The controls are in one column (BLEND, PHASE, ORDER from top to bottom) on a board 35.2 mm wide, so it can stand between two 125B-size boards in a 1590DD.

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/4p3t-circuit-order-and-blender-schematic.svg?v=3)

## PCB
| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/4p3t-circuit-order-and-blender-pcb-front.png?v=4) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/4p3t-circuit-order-and-blender-pcb-back.png?v=4) |

The back is shown as viewed from the back of the board. The main board is 35.2 x 87.7 mm; with the rotary's daughterboard beside it the panel is 66.7 x 87.7 mm.

All of the surface mount parts are on the front. The pot, the toggle, the LEDs and the rotary's knob are on the back, which faces the enclosure's face.

Gerbers: [GERBER-4P3T-Circuit-Order-and-Blender-r2026-12-09.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/GERBER-4P3T-Circuit-Order-and-Blender-r2026-12-09.zip)

Assembly files for the surface mount parts: [BOM](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/BOM-4P3T-Circuit-Order-and-Blender.csv) and [CPL](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/4P3T-Circuit-Order-and-Blender/CPL-4P3T-Circuit-Order-and-Blender.csv)

## Pads

| Pad | Connects to |
|-----|-------------|
| + / - | 9 V and ground |
| IN | From the input jack |
| S1 / R1 | Send to and return from effect 1 |
| S2 / R2 | Send to and return from effect 2 |
| OUT | To the output jack |

## BOM

### Resistors (0603)

| Component Name | Value | Note |
|----------------|-------|------|
| R1, R2, R3 | 10K | LED current limiting resistors |
| R4, R5, R6, R7, R100, R101 | 10K | |
| R8, R9, R10, R11, R26, R27, R28 | 1M | |
| R33, R34, R35, R36 | 1M | Hold the switched nodes while a switch is between contacts, against switching pops |
| R12, R14, R16, R17, R23, R24, R25 | 100K | |
| R13, R15, R29, R30, R31 | 560 | |
| R18, R19, R20, R21 | 15K | |
| R22 | 47K | |
| R32 | 11K | |

### Capacitors

| Component Name | Value | Note |
|----------------|-------|------|
| C1, C2, C3, C4, C9 | 470nF | 0805 |
| C5, C6, C7, C8 | 10uF | 1206 ceramic |
| C101, C102, C103 | 100nF | 0402 |
| C100 | 100uF | SMD electrolytic, 6.3 mm, 25 V |
| C104 | 47uF | SMD electrolytic, 6.3 mm, 25 V |

### Diodes

| Component Name | Value | Note |
|----------------|-------|------|
| D100 | SS14 | SMA |
| D1, D2, D3 | 3 mm LED | Position LEDs, mounted on the back |

### ICs

| Component Name | Value | Note |
|----------------|-------|------|
| U1, U2, U3 | TLC2272 | SOIC-8; for 9 V (16 V maximum). Use a TL072 for an 18 V supply |

### Controls and connectors

| Component Name | Value | Note |
|----------------|-------|------|
| VR1 - BLEND | 10KB | 16 mm pot |
| SW2 - PHASE | SPDT | On / on mini toggle |
| SW1 - ORDER | 4P3T | 26 mm rotary switch (Alpha SR2612F), on the daughterboard |
| J3, J4 | 2 x 8 pin header | 2.54 mm, joins the daughterboard to the main board |
| J1 - POWER | 2 pin header | |
| J2 - ORDER | 6 pin header | IN, S1, R1, S2, R2, OUT |

The LCSC part numbers for the surface mount parts are in the assembly BOM.

## Assembly

The rotary switch stands on its own small round board, which comes joined to the main board by two break-off tabs.

1. Snap the round daughterboard off at the tabs.
2. Solder the rotary switch to the daughterboard with its body on the back of the board (the side without the SW1 lettering).
3. Fit the 2 x 8 pin header between the two boards, with both boards' lettering facing the same way. The switch body passes through the round cut-out in the main board. The header is at the same place relative to the switch on both boards, so the pins line up.
4. Set the spacing so the rotary's bushing reaches the enclosure's face at the same depth as the pot and the toggle, then solder the header on both boards.

## Notes
1. The board-to-board spacing in step 4 has not been checked on a built board.
2. The gerbers hold two outlines joined by tabs. Some board houses treat that as a panel and may charge for it.
3. The capacitor values are not printed on the board; use the BOM.
4. The LEDs are numbered D1, D2, D3 for positions 1, 2, 3.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike).

## Versions
* **2026.12.09** - First release. The board hasn't been built yet. The name and revision are on the back silk, above the BLEND pot. The blend mixer is non-inverting (R32), so the parallel position keeps the same polarity as the two series positions. Four 1M resistors (R33 to R36) hold the PHASE stage's input and the rotary's commons while a switch is between contacts, to reduce switching pops.

---
Files for this board live in the main repository: [Utility-Boards/4P3T-Circuit-Order-and-Blender/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Utility-Boards/4P3T-Circuit-Order-and-Blender)
