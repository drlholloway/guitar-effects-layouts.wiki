### Verified

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [BOM](#bom)
5. [Notes](#notes)

## Introduction

The 3PDT All Lugs board doesn't assume any wiring. Each of the nine footswitch lugs goes straight to its own pad on a numbered row along the top edge, so you can wire true bypass, a buffered bypass, a relay-style LED scheme or anything else with short wires instead of soldering to the switch itself.

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-All-Lugs/3pdt-all-lugs-schematic.svg)

## PCB
| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-All-Lugs/3pdt-all-lugs-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Utility-Boards/3PDT-All-Lugs/3pdt-all-lugs-pcb-back.png) |

The back is shown as viewed from the back of the board. The board is 23.3 x 22.6 mm.

Gerbers: [GERBER-3PDT-All-Lugs-r2026-09-13.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Utility-Boards/3PDT-All-Lugs/GERBER-3PDT-All-Lugs-r2026-09-13.zip)

## BOM

### Switches

| Component Name | Value | Note |
|----------------|-------|------|
| U1 | 3PDT | Footswitch, mounts on the back of the board |

## Notes
1. The pad numbers match the switch lugs. Lugs 1-2-3, 4-5-6 and 7-8-9 are the three poles, and 2, 5 and 8 (the middle row) are the commons.
2. Mount the 3PDT on the side marked "Mount 3PDT On This Side". The pad numbers are printed on both sides.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike).

## Versions
* **2026.09.13** - First release.

---
Files for this board live in the main repository: [Utility-Boards/3PDT-All-Lugs/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Utility-Boards/3PDT-All-Lugs)
