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
**Colonel Angus** is a PCB and faceplate for [Chuck D. Bones'](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-the-pussy-melter-aka-colonel-angus.29701/) reworking of the Steel Panther Pussy Melter. Chuck stripped out about ten parts: the MOSFET input buffer is gone because the CA3140 already has MOSFET inputs, and a single op-amp replaces the half-used dual. What's left is a CA3140 gain stage with red LED clipping in its feedback loop, followed by a BS170 MOSFET gain stage with a bias trimmer, a treble cut and the output level. The Humidity switch became ON/OFF/ON with a new middle setting. With everything dimed, Chuck measured about 96 dB of gain at 1 kHz. The circuit design is all Chuck's (Celestial Engineering on the board).

The faceplate art is the Colonel himself, and his sunglasses and tongue light up with the status LED.

You can see the build report: To Do

### Controls

| Control  | Type   | Description |
|----------|--------|-------------|
| Deep     | Pot    | Output volume |
| Love     | Pot    | Gain of the op-amp stage |
| Heat     | Pot    | Treble cut |
| South    | Pot    | Source bypass of the MOSFET stage, sets its gain and bass |
| Humidity | Toggle | Three gain and voicing settings for the op-amp stage (ON/OFF/ON) |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Colonel-Angus/colonel-angus-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Colonel-Angus/colonel-angus-pcb-front-2026-10-16.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Colonel-Angus/colonel-angus-pcb-back-2026-10-16.png) |

The back is shown as viewed from the back of the board.

Gerbers: [GERBER-Colonel-Angus-r2026-10-16.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Colonel-Angus/GERBER-Colonel-Angus-r2026-10-16.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Colonel-Angus/colonel-angus-faceplate-2026-10-23.png) | ![Faceplate lit red](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Colonel-Angus/colonel-angus-faceplate-lit-red.png) |

Gerbers: [GERBER-Colonel-Angus-Faceplate-r2026-10-23.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Colonel-Angus/GERBER-Colonel-Angus-Faceplate-r2026-10-23.zip)

The Colonel's sunglass lenses and tongue are windows in the faceplate. The single status LED sits between them, under the 18 mm hole in the [drill template](#tayda-drill-template), so it lights the windows from directly behind.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [Colonel Angus Drill Template](https://drill.taydakits.com/box-designs/new?public_key=cTBSbm43d2N1Q3hnbTYyZXp2UEsxZz09Cg==).

The template lines up with the faceplate. Besides the pots, the Humidity toggle and the footswitch, it has an 18 mm hole behind the sunglasses and tongue, centered on the status LED (D4), so the LED lights the windows from directly behind. The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 4.7M  |                    |
| R2             | 1M    |                    |
| R3             | 10K   |                    |
| R4             | 220R  |                    |
| R5             | 2.7K  |                    |
| R6             | 2.4K  |                    |
| R7             | 1.5K  |                    |
| R8             | 10K   |                    |
| R9             | 47K   |                    |
| R10            | 4.7K  |                    |
| R11            | 3.9K  |                    |
| R12            | 4.7K  |                    |
| R13            | 10K   |                    |
| R14            | 10R   |                    |
| R15            | 47K   |                    |
| R16            | 47K   |                    |
| RLED1          | 10K   | Current limiting resistor, choose to taste |
| TR1            | 10K   | Bias trimmer       |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 47nF  | Film               |
| C2             | 100pF | Film or silver mica |
| C3             | 220pF | Film or silver mica |
| C4             | 470nF | Film               |
| C5             | 1uF   | Film               |
| C6             | 100nF | Film               |
| C7             | 470nF | Film               |
| C8             | 10uF  | Tantalum           |
| C9             | 1uF   | Film               |
| C10            | 100nF | Film               |
| C11            | 3.9nF | Film               |
| C12            | 100uF | Electrolytic       |
| C13            | 10uF  | Tantalum           |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | Red LED, 3mm | Clipping      |
| D2             | Red LED, 3mm | Clipping      |
| D3             | 1N5817  |                    |
| D4             | LED 3mm | Status LED, lights the sunglasses and tongue on the faceplate. Choose your poison, 5mm works as well. |

### ICs and Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| U1             | CA3140  | Any FET-input single op-amp works |
| Q1             | BS170   |                    |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VR1 - LOVE            | 500kA   | 16mm right angle pot |
| VR2 - SOUTH           | 5kC     | 16mm right angle pot |
| VR3 - HEAT            | 10kA    | 16mm right angle pot |
| VR4 - DEEP            | 100kA   | 16mm right angle pot |
| S2 - HUMIDITY         | SPDT on/off/on | Mini toggle   |
| J1 - POWER            | 4 pin header | Gnd / + / − / Gnd. + and − go to the DC jack, the Gnd pads are for the audio jack sleeves |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (IN, −, SW, OUT) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board.
2. With no signal, set the Bias Trim for about 5V on the BS170's drain, then adjust to taste.
3. Chuck's breadboard used film or silver mica caps everywhere except C8 and C13 (tantalum) and C12 (aluminum electrolytic).
4. The gain is huge, so keep the input and output wiring apart. It's also very loud, so start with Deep low.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The Colonel Angus circuit was designed by Chuck D. Bones (Celestial Engineering).

## Versions
* **2026.10.16** - PCB, verified with a build. Faceplate: first version.
* **2026.10.23** - Faceplate: 1 mm pilot holes added at the cutouts so the fab house sees a drill file. Verified.

---
Files for this pedal live in the main repository: [Colonel-Angus/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Colonel-Angus)
