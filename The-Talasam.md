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
**The Talasam** is a PCB and faceplate for the Bulgarian Fuzz, a three transistor germanium fuzz from a vintage Bulgarian schematic, redrawn by [PCB Guitar Mania](https://pcbguitarmania.com/?p=24171). Q1 is a single gain stage, and Q2 and Q3 are a direct-coupled pair with the Gain control in a feedback loop from Q3's emitter back to Q2's base. Depth blends a signal taken from the Q2 / Q3 emitters into the output through C6, and the Compensation switch adds a diode from Q3's output back to Q2's input for a second voicing. A passive tone control and the Level control follow.

The Talasam is a shapeless, shadowy spirit from Bulgarian folklore, the ghost that haunts a building. It is drawn on the front of the board and on the faceplate, where its faceless hood lights up with the status LED.

You can see the build report: To Do

### Controls

| Control      | Type | Description |
|--------------|------|-------------|
| Level        | Pot  | Output volume |
| Gain         | Pot  | Feedback around Q2 and Q3, sets the amount of fuzz |
| Tone         | Pot  | Tone control |
| Depth        | Pot  | Blends the Q2 / Q3 emitter signal into the output |
| Compensation | Toggle | Adds D2 (1N4148) from Q3's collector back to Q2's base |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/The-Talasam/the-talasam-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/The-Talasam/the-talasam-pcb-front-2026-10-12.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/The-Talasam/the-talasam-pcb-back-2026-10-12.png) |

The back is shown as viewed from the back of the board.

Gerbers: [GERBER-The-Talasam-r2026-10-12.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/The-Talasam/GERBER-The-Talasam-r2026-10-12.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/The-Talasam/the-talasam-faceplate-2026-10-23.png) | ![Faceplate lit blue](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/The-Talasam/the-talasam-faceplate-lit-blue.png) |

Gerbers: [GERBER-The-Talasam-Faceplate-r2026-10-23.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/The-Talasam/GERBER-The-Talasam-Faceplate-r2026-10-23.zip)

The faceplate is lettered in Bulgarian. The opening of the Talasam's hood is a window in the plate, so the status LED shines through it.

| Faceplate | English | Control |
|-----------|---------|---------|
| ТАЛАСЪМЪТ | The Talasam | Title |
| НИВО | Level | VR4 |
| УСИЛВАНЕ | Gain | VR1 |
| ТОН | Tone | VR3 |
| ДЪЛБОЧИНА | Depth | VR2 |
| КОМПЕНСАЦИЯ | Compensation | SW1: up = ИЗКЛ (off), down = ВКЛ (on) |
| ИЗХОД / 9V / ВХОД | Out / 9V / In | Jacks |

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [The Talasam Drill Template](https://drill.taydakits.com/box-designs/new?public_key=aExqYW5CMWtwQTZ2K21Hb0VCUC8xZz09Cg==).

The template lines up with the faceplate. Besides the pots, the Compensation toggle and the footswitch, it has a 10.2 mm hole behind the Talasam's hood for the status LED (D101). The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 10M   |                    |
| R2             | 68k   |                    |
| R3             | 82k   |                    |
| R4             | 560R  |                    |
| R5             | 10k   |                    |
| R6             | 100k  |                    |
| R7             | 27k   |                    |
| R9             | 1M    |                    |
| R10            | 2M    | 2M2 works          |
| R11            | 2M    | 2M2 works          |
| R12            | 100R  |                    |
| R13            | 470k  |                    |
| R100           | 6k8   | Current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 220nF | Film               |
| C2             | 220nF | Film               |
| C4             | 1nF   | Film               |
| C5             | 220nF | Film               |
| C6             | 39nF  | Film               |
| C7             | 150nF | Film               |
| C8             | 470nF | Film               |
| C9             | 100pF | Film or ceramic    |
| C10            | 100pF | Film or ceramic    |
| C11            | 100pF | Film or ceramic    |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D2             | 1N4148  | Compensation diode |
| D100           | 1N5817  |                    |
| D101           | LED 3mm | Status LED, lights the Talasam's hood on the faceplate. Choose your poison, 5mm works as well. |

### Transistors

| Component Name | Value          | Note               |
|----------------|----------------|--------------------|
| Q1             | NPN germanium  | Gain about 40 - 60, low leakage. MP38A works |
| Q2             | NPN germanium  | Gain about 30 - 50, your lowest leakage part. MP37B or MP38 works |
| Q3             | NPN germanium  | Gain about 50 - 100, leakage doesn't matter much. MP38A works |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VR1 - GAIN            | 1MB     | 16mm right angle pot |
| VR2 - DEPTH           | 25kB    | 16mm right angle pot |
| VR3 - TONE            | 25kA    | 16mm right angle pot |
| VR4 - LEVEL           | 50kA    | 16mm right angle pot |
| SW1 - COMPENSATION    | SPDT on/on | Mini toggle       |
| J1 - POWER            | 2 pin header | To the DC jack (+ / −) |
| J2 - JACK OUT         | 2 pin header | To the output jack (T / R) |
| J3 - JACK IN          | 2 pin header | To the input jack (T / R) |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (JI, IN, −, SW, OUT, JO) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board.
2. The transistors are NPN germanium, so the MP35 to MP38 family works. MP39 to MP42 are PNP and won't work. Leakage matters more than the type: Q1 and Q2 bias themselves through 10M and 2M resistors, so even a microamp or two of leakage pulls their collectors down. Measure the gain and leakage of your transistors and put the lowest leakage part in Q2. Socketing Q1 and Q2 makes swapping easy.
3. With Gain at noon, Q1's collector should sit at about 4 - 6 V and Q2's at about 1 - 2 V. If Q2's collector is down near 0.1 - 0.3 V, Q2 is too leaky, so swap it. Q3's collector sits near the supply, around 8 V, and that's normal.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The Bulgarian Fuzz circuit comes from a vintage Bulgarian schematic, as redrawn by PCB Guitar Mania.

## Versions
* **2026.10.12** - PCB, verified with a build. Faceplate: first version.
* **2026.10.23** - Faceplate: 1 mm pilot holes added at the cutouts so the fab house sees a drill file.

---
Files for this pedal live in the main repository: [The-Talasam/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/The-Talasam)
