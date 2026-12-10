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
**Hodag** is a PCB and faceplate for a four transistor fuzz based on the Maestro FZ-1B Fuzz-Tone (version 2). An emitter follower buffers the input, a single transistor gain stage drives a stacked pair that does the fuzzing, and Texture blends the signal from the gain stage with the fuzz pair's output. It is a fairly quiet circuit.

The faceplate art is the Hodag, the horned beast of Rhinelander, Wisconsin, and its open mouth lights up with the status LED.

You can see the build report: To Do

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Volume  | Pot  | Output volume |
| Texture | Dual gang pot | Blends the gain stage's output with the fuzz pair's output. Labeled FUZZ on the PCB |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hodag/hodag-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hodag/hodag-pcb-front-2026-11-11.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hodag/hodag-pcb-back-2026-11-11.png) |

The back is shown as viewed from the back of the board.

The r2026.11.11 board is the verified r2026.10.11 layout with only the silkscreen changed: the transistors are now marked with the gain range to use (hFE 150 - 300) instead of "NPN Ge". The traces and parts are unchanged.

Gerbers: [GERBER-Hodag-r2026-11-11.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Hodag/GERBER-Hodag-r2026-11-11.zip)

## Faceplate

| Faceplate | Lit |
|-----------|-----|
| ![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hodag/hodag-faceplate-2026-10-23.png) | ![Faceplate lit red](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hodag/hodag-faceplate-lit-red.png) |

Gerbers: [GERBER-Hodag-Faceplate-r2026-10-23.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Hodag/GERBER-Hodag-Faceplate-r2026-10-23.zip)

The Hodag's mouth is a window in the faceplate, so the status LED shines through it.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [Hodag Drill Template](https://drill.taydakits.com/box-designs/new?public_key=OEFLdDY1cHllYUh3VTFzYjhOdWRUQT09Cg==).

The template lines up with the faceplate. Besides the pots and the footswitch, it has a 10.2 mm hole behind the Hodag's mouth for the status LED (D101). The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 33k   |                    |
| R2             | 470k  |                    |
| R3             | 3k3   |                    |
| R4             | 8k2   |                    |
| R5             | 470k  |                    |
| R6             | 100k  |                    |
| R7             | 47k   |                    |
| R8             | 330k  |                    |
| R9             | 470k  |                    |
| R10            | 3M3   |                    |
| R11            | 100k  |                    |
| R12            | 18k   |                    |
| R13            | 33k   |                    |
| R14            | 33k   |                    |
| R100           | 4k7   | Current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 10nF  | Film               |
| C2             | 2nF   | Film (2.2nF works) |
| C3             | 100nF | Film               |
| C4             | 1nF   | Film               |
| C5             | 47nF  | Film               |
| C6             | 100nF | Film               |
| C7             | 100nF | Film               |
| C8             | 4.7nF | Film               |
| C100           | 100uF | Electrolytic       |
| C101           | 100nF | Film               |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | Ge      | Germanium diode    |
| D100           | 1N5817  |                    |
| D101           | LED 3mm | Status LED, lights the Hodag's mouth on the faceplate. Choose your poison, 5mm works as well. |

### Transistors

| Component Name | Value          | Note               |
|----------------|----------------|--------------------|
| Q1             | NPN, hFE 150 - 300 |                |
| Q2             | NPN, hFE 150 - 300 |                |
| Q3             | NPN, hFE 150 - 300 |                |
| Q4             | NPN, hFE 150 - 300 |                |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VOLUME                | 50kB    | 16mm right angle pot |
| TEXTURE               | 50kB dual | 16mm right angle dual gang pot, labeled FUZZ on the PCB |
| J1 - POWER            | 2 pin header | To the DC jack, square pad is + |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. The 3PDT footswitch connects to the row of pads at the bottom of the board (IN, −, SW, OUT) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board. The IG and OG pads are grounds for the input and output jacks.
2. Use NPN transistors with an hFE between 150 and 300 in all four spots.
3. This is a fairly quiet circuit.
4. The Texture control is labeled FUZZ on the PCB silkscreen and TEXTURE on the faceplate. They are the same control.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The FZ-1B Fuzz-Tone circuit is Maestro's (Gibson).

## Versions
* **2026.10.11** - PCB, verified with a build.
* **2026.10.12** - Faceplate: first version.
* **2026.10.23** - Faceplate: 1 mm pilot holes added at the cutouts so the fab house sees a drill file. Verified.
* **2026.11.11** - PCB: silkscreen only, the transistors are marked hFE 150 - 300 instead of NPN Ge. Traces and parts unchanged.

---
Files for this pedal live in the main repository: [Hodag/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Hodag)
