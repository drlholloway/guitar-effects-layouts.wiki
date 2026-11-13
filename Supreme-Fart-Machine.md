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
**Supreme Fart Machine** is a PCB and faceplate for [Chuck D. Bones'](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-the-ehx-ripped-speaker.30266/) reworking of the EHX Ripped Speaker. Chuck dropped the op-amps and the input buffer, redid the fuzz, and swapped the active tone circuit for a Big Muff style tone control followed by a BS170 MOSFET buffer. The Rip control moves the bias of Q3 from cutoff to saturation, so it goes from a splatty, gated fuzz to wide open. It has over 80 dB of gain, so there's no clean setting unless you roll the guitar's volume back. The name is Chuck's: "Ripper Fuzz" was already taken. The circuit design is all Chuck's (Celestial Engineering on the board and faceplate).

The faceplate art is a Minion with a fart gun, and his goggle eye lights up with the status LED.

You can see the build report: To Do

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Level   | Pot  | Output volume |
| Rip     | Pot  | Bias of Q3, from gated and splatty to wide open |
| Tone    | Pot  | Big Muff style tone control |
| Fuzz    | Pot  | Amount of fuzz |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Supreme-Fart-Machine/supreme-fart-machine-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Supreme-Fart-Machine/supreme-fart-machine-pcb-front-2026-10-09.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Supreme-Fart-Machine/supreme-fart-machine-pcb-back-2026-10-09.png) |

The back is shown as viewed from the back of the board.

Gerbers: [GERBER-Supreme-Fart-Machine-r2026-10-09.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Supreme-Fart-Machine/GERBER-Supreme-Fart-Machine-r2026-10-09.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Supreme-Fart-Machine/supreme-fart-machine-faceplate-2026-10-23.png) | ![Faceplate lit](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Supreme-Fart-Machine/supreme-fart-machine-faceplate-lit-yellow.png) |

Gerbers: [GERBER-Supreme-Fart-Machine-Faceplate-r2026-10-23.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Supreme-Fart-Machine/GERBER-Supreme-Fart-Machine-Faceplate-r2026-10-23.zip)

The goggle eye is a window in the faceplate, so the status LED shines through it. No silkscreen is printed over the pupil, so it stays black when lit.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. Drill template: To Do

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 1M    |                    |
| R2             | 10k   |                    |
| R3             | 1M    |                    |
| R4             | 680k  |                    |
| R5             | 10k   |                    |
| R6             | 470k  |                    |
| R7             | 47k   |                    |
| R8             | 10k   |                    |
| R9             | 330R  |                    |
| R10            | 10k   |                    |
| R11            | 330R  |                    |
| R12            | 33k   |                    |
| R13            | 2k7   |                    |
| R14            | 15k   |                    |
| R15            | 100k  |                    |
| R16            | 10k   |                    |
| R17            | 10M   |                    |
| R18            | 3M3   |                    |
| R19            | 4k7   |                    |
| R20            | 100k  |                    |
| R21            | 10R   |                    |
| RLED1          | 10k   | Current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 1uF   | Film               |
| C2             | 1uF   | Film               |
| C3             | 10uF  | Electrolytic       |
| C4             | 10uF  | Electrolytic       |
| C5             | 100nF | Film               |
| C6             | 3.3nF | Film               |
| C7             | 3.3nF | Film               |
| C8             | 10nF  | Film               |
| C9             | 1uF   | Film               |
| C10            | 100uF | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | 1N5817  |                    |
| D2             | LED 3mm | Status LED, lights the goggle eye on the faceplate. Choose your poison, 5mm works as well. |

### Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | 2N5089  | Chuck used a BC109C on the breadboard |
| Q2             | 2N2222  | Chuck says Q2 and Q3 can be pretty much whatever you want |
| Q3             | 2N2222  | Silicon, Chuck tried germanium and preferred silicon |
| Q4             | BS170   | Output buffer |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VR1 - FUZZ            | 10kC    | 16mm right angle pot |
| VR2 - RIP             | 100kA   | 16mm right angle pot |
| VR3 - TONE            | 100kB   | 16mm right angle pot |
| VR4 - LEVEL           | 250kA   | 16mm right angle pot |
| J1 - JACK IN          | 2 pin header | To the input jack (T / R) |
| J2 - JACK OUT         | 2 pin header | To the output jack (T / R) |
| J3 - POWER            | 2 pin header | To the DC jack (+ / −) |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (JI, IN, −, SW, OUT, JO) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board.
2. The gain is huge (over 80 dB by Chuck's count), so keep the input and output wiring apart.
3. Q4 and its parts are an optional unity gain buffer. Chuck warns against driving a Fuzz Face from this pedal: a Fuzz Face does not like a low impedance source.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The Supreme Fart Machine circuit was designed by Chuck D. Bones (Celestial Engineering). The Minion on the faceplate belongs to Illumination and is not covered by this license.

## Versions
* **2026.10.09** - PCB, verified with a build. Faceplate: first version.
* **2026.10.23** - Faceplate: 1 mm pilot holes added at the cutouts so the fab house sees a drill file. Verified.

---
Files for this pedal live in the main repository: [Supreme-Fart-Machine/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Supreme-Fart-Machine)
