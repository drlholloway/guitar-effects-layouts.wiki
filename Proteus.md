| Front | Guts |
|-------|------|
| To Do | To Do |

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Faceplate](#faceplate)
5. [Tayda Drill Template](#tayda-drill-template)
6. [BOM](#bom)
7. [Notes](#notes)

## Introduction
**Proteus** is a PCB and faceplate for a four transistor fuzz built around 2N5088s. It is based on MicTester's Si Tone Bender, the silicon Tone Bender that Fuzz Dog sells as the [PitBull](https://shop.pedalparts.co.uk/product/pitbull). A common emitter boost stage drives a Fuzz Face style pair, and an emitter follower drives a passive tone control that blends between two low-pass filters. Girth sets how much bass gets into the fuzz, Bias and Volts let you take it from smooth to sputtery and starved.

The faceplate art is the Proteus emblem from Andrea Alciato's *Emblemata*, and the moon in its sky lights up with the status LED.

You can see the build report: To Do

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Vol     | Pot  | Output volume |
| Tone    | Pot  | Blends between two low-pass filters |
| Fuzz    | Pot  | Gain, the amount of fuzz from the Fuzz Face pair |
| Bias    | Pot  | Bias of the Fuzz Face pair (Q3's collector load), from smooth and fat to gated and sputtery |
| Volts   | Pot  | Voltage starve for dying battery sputter. Lower voltage also opens up lower gain sounds and oscillation |
| Girth   | Pot  | Input blend between a 10uF and a 10nF coupling cap, from crispy to booming |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Proteus/proteus-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Proteus/proteus-pcb-front-2026-10-15.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Proteus/proteus-pcb-back-2026-10-15.png) |

The back is shown as viewed from the back of the board, without the silkscreen artwork so the traces are visible.

The r2026.10.15 board is the verified r2026.09.19 layout with the pots nudged (by 0.3 mm at most) onto the PedalPCB 125B control spacing. The traces and parts are unchanged.

Gerbers: [GERBER-Proteus-r2026-10-15.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Proteus/GERBER-Proteus-r2026-10-15.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Proteus/proteus-faceplate-2026-10-15.png) | ![Faceplate lit red](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Proteus/proteus-faceplate-lit-red.png) |

Gerbers: [GERBER-Proteus-Faceplate-r2026-10-15.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Proteus/GERBER-Proteus-Faceplate-r2026-10-15.zip)

The moon is a window in the faceplate, so the status LED shines through it.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [Proteus Drill Template](https://drill.taydakits.com/box-designs/new?public_key=Q3ZrZVU4V25NdzNseFlrdTJ5cXZwdz09Cg==).

The template lines up with the faceplate. Besides the pots and the footswitch, it has a 10.2 mm hole behind the moon for the status LED (D101). The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 1M    | Pull down resistor |
| R2             | 150k  |                    |
| R3             | 22k   |                    |
| R4             | 10k   |                    |
| R5             | 1k    |                    |
| R6             | 10k   |                    |
| R7             | 100R  |                    |
| R8             | 47k   |                    |
| R9             | 100R  |                    |
| R10            | 1k    |                    |
| R11            | 470R  |                    |
| R12            | 10k   |                    |
| R13            | 10k   |                    |
| R14            | 4k7   |                    |
| R15            | 2k2   |                    |
| R100           | 4k7   | Current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 10uF  | Electrolytic, 4mm  |
| C2             | 10nF  | Film               |
| C3             | 100nF | Film               |
| C4             | 100pF | Film               |
| C5             | 100pF | Film               |
| C6             | 4.7uF | Electrolytic, 4mm  |
| C7             | 100nF | Film               |
| C8             | 5.6nF | Film               |
| C9             | 100nF | Film               |
| C100           | 100uF | Electrolytic       |
| C101           | 100nF | Film               |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D100           | 1N5817  |                    |
| D101           | LED 3mm | Status LED, lights the moon on the faceplate. Choose your poison, 5mm works as well. |

### Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | 2N5088  |                    |
| Q2             | 2N5088  |                    |
| Q3             | 2N5088  |                    |
| Q4             | 2N5088  |                    |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VOL                   | 100kA   | 16mm right angle pot |
| TONE                  | 50kB    | 16mm right angle pot |
| FUZZ                  | 1kC     | 16mm right angle pot |
| BIAS                  | 25kB    | 16mm right angle pot |
| VOLTS                 | 2kB     | 16mm right angle pot |
| GIRTH                 | 100kB   | 16mm right angle pot |
| J1 - POWER            | 2 pin header | To the DC jack, square pad is + |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (IN, −, SW, OUT) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board. The IG and OG pads are grounds for the input and output jacks.
2. The board is an inverted T so the power header sits in the tab between the jacks. The Vol and Volts pot bodies hang over the cut-away on purpose, their pads are on the board.
3. Volts sits between the supply filter and everything else, so turning it down starves all four transistors. Expect the bias sweet spot to move as you turn it.
4. Almost any medium gain NPN transistor works in any of the four spots. Fuzz Dog's PitBull doc says BC108/9 and 2N3904 also sound great.
5. Volts is 2kB on purpose. A larger pot works, but once there is more than about 2K between the power and the circuit it stops being usable.
6. Compared to the PitBull: C1 (the bass side of Girth) is 10uF instead of 1uF, the reverse polarity diode is a series 1N5817 instead of a shunt 1N4001, C101 100nF is added on the supply, and the LED resistor is 4k7.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The Si Tone Bender circuit is MicTester's, and Fuzz Dog (Pedal Parts Ltd) makes a version of it as the PitBull.

## Versions
* **2026.09.19** - PCB, verified with a build.
* **2026.10.15** - PCB: pots nudged onto the PedalPCB 125B control spacing, traces and parts unchanged. Faceplate: first version.

---
Files for this pedal live in the main repository: [Proteus/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Proteus)
