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
**Fresno Nightcrawler** is a PCB and faceplate for Christine, an oscillating glitch fuzz by The Tone God ([tech.thetonegod.com](http://tech.thetonegod.com)). It runs a CD4049 hex inverter in linear mode, the trick Craig Anderton brought to guitar effects in *Electronic Projects for Musicians*. Where Anderton was after a smooth distortion, Christine goes for massive, sputtery, velcro-ripping oscillation, with octave jumps and synth sounds along the way. The input is unbuffered, so your guitar's volume knob controls the oscillation too.

The Fresno Nightcrawlers are the pair of walking legs with a white head caught on a security camera in Fresno, California. They walk across the bottom of the board, and on the faceplate the big one's eyes light up with the status LED.

You can see the build report: To Do

### Controls

| Control     | Type | Description |
|-------------|------|-------------|
| Volume      | Pot  | Output volume |
| Tone        | Pot  | Tone control |
| Gain        | Pot  | Amount of fuzz |
| Freq        | Pot  | Oscillator frequency. Labeled Oscillator Freq on the PCB |
| Starve      | Pot  | Power starve, sags the supply to the CD4049. Labeled Power Starve on the PCB |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Fresno-Nightcrawler/fresno-nightcrawler-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Fresno-Nightcrawler/fresno-nightcrawler-pcb-front-2026-11-15.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Fresno-Nightcrawler/fresno-nightcrawler-pcb-back-2026-11-15.png) |

The back is shown as viewed from the back of the board.

The r2026.11.15 board is the verified r2026.10.15 layout with only the silkscreen changed: one small label nudged and the revision text updated. The traces and parts are unchanged.

Gerbers: [GERBER-Fresno-Nightcrawler-r2026-11-15.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Fresno-Nightcrawler/GERBER-Fresno-Nightcrawler-r2026-11-15.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Fresno-Nightcrawler/fresno-nightcrawler-faceplate-2026-10-23.png) | ![Faceplate lit red](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Fresno-Nightcrawler/fresno-nightcrawler-faceplate-lit-red.png) |

Gerbers: [GERBER-Fresno-Nightcrawler-Faceplate-r2026-10-23.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Fresno-Nightcrawler/GERBER-Fresno-Nightcrawler-Faceplate-r2026-10-23.zip)

The big Nightcrawler's eyes are two small windows in the faceplate, so the status LED shines through them.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [Fresno Nightcrawler Drill Template](https://drill.taydakits.com/box-designs/new?public_key=NmF6R3BBMHI5T0NzVkhjVkNnUzlQdz09Cg==).

The template lines up with the faceplate. Besides the pots and the footswitch, it has a 10.2 mm hole behind the Nightcrawler's eyes for the status LED (D101). The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 1M    |                    |
| R2             | 1k    |                    |
| R3             | 1k    |                    |
| R4             | 100k  |                    |
| R5             | 1k    |                    |
| R6             | 1M    |                    |
| R7             | 100k  |                    |
| R8             | 100k  |                    |
| R9             | 10k   |                    |
| R10            | 1k    |                    |
| R11            | 100k  |                    |
| R12            | 1M    |                    |
| R13            | 1k    |                    |
| R100           | 4k7   | Current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 100nF | Film               |
| C2             | 100nF | Film               |
| C3             | 100uF | Electrolytic       |
| C4             | 1uF   | Electrolytic       |
| C5             | 100nF | Film               |
| C6             | 100nF | Film               |
| C7             | 1uF   | Electrolytic       |
| C8             | 1uF   | Electrolytic       |
| C9             | 10uF  | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D100           | 1N5817  | Reverse polarity protection. The original used a 1N4001 |
| D101           | LED 3mm | Status LED, lights the Nightcrawler's eyes on the faceplate. Choose your poison, 5mm works as well. |

### ICs

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| U1             | CD4049  | Socket it. See the notes |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VOLUME                | 100kA   | 16mm right angle pot |
| TONE                  | 100kB   | 16mm right angle pot |
| GAIN                  | 100kB   | 16mm right angle pot |
| OSCILLATOR FREQ       | 1MB     | 16mm right angle pot |
| POWER STARVE          | 100kB   | 16mm right angle pot |
| J1 - POWER            | 4 pin header | Gnd / + / − / Gnd. + and − go to the DC jack, the Gnd pads are for the audio jack sleeves |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (IN, −, SW, OUT) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board.
2. The chip changes the sound. A CD4049UBE is unbuffered and gives slightly more normal sounds, though still plenty of craziness. A buffered MC14049B is even more glitchy and weird. Socket U1 and try both.
3. The input is unbuffered on purpose, so the guitar's volume knob changes the oscillation. Don't put a buffer in front of it unless you want to lose that.
4. Freq and Starve are labeled Oscillator Freq and Power Starve on the PCB silkscreen. They are the same controls.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The Christine circuit was designed by The Tone God.

## Versions
* **2026.10.15** - PCB, verified with a build. Faceplate: first version.
* **2026.10.23** - Faceplate: 1 mm pilot holes added at the cutouts so the fab house sees a drill file. Verified.
* **2026.11.15** - PCB: silkscreen only, one label moved and the revision text updated. Traces and parts unchanged.

---
Files for this pedal live in the main repository: [Fresno-Nightcrawler/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Fresno-Nightcrawler)
