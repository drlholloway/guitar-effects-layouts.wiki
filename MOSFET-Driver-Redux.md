| Front | Guts |
|-------|------|
| ![Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-complete.jpg) | ![Guts](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-guts.jpg) |

## Table of Contents
1. [Introduction](#introduction)
2. [Schematic](#schematic)
3. [PCB](#pcb)
4. [Faceplate](#faceplate)
5. [Tayda Drill Template](#tayda-drill-template)
6. [BOM](#bom)
7. [Notes](#notes)

## Introduction
**MOSFET Driver Redux** is a PCB and faceplate for [Chuck D. Bones'](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-mosfet-driver-redux.8761/) redesign of the MOSFET Driver, which he also calls the Box of Timmys. An LF356 stage with a Timmy style bass control and LED soft clippers drives two BS170 MOSFET gain stages, then a Timmy style treble control and a BS170 source follower. It has a ton of gain and is really easy to dial in. The circuit design is all Chuck's. His breadboard runs the MOSFETs from +25V with a voltage tripler; this board runs everything from 9V and has no charge pump.

The faceplate is styled after the Butler Tube Driver, and the little tube in the middle lights up with the status LED.

You can see the build report [here](https://forum.pedalpcb.com/threads/chuck-d-bones-mosfet-drive-redux.30434/).

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Level   | Pot  | Output volume |
| Drive   | Pot  | Gain of the op-amp stage |
| Hi      | Pot  | Timmy style treble control after the second MOSFET stage |
| Lo      | Pot  | Timmy style bass control on the op-amp stage |
| Voice   | Switch (Tight / Lo / Loud) | Gain of the first MOSFET stage: Tight rolls off the lows, Lo is the cleaner low gain setting, Loud is wide open |
| Gain    | Trimmer | Gain of the second MOSFET stage, set it once inside the box |
| Bias    | Trimmer | Bias of the MOSFET stages, see the notes |

## Schematic
![Schematic](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-schematic.svg)

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-pcb-front-2026-10-15.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-pcb-back-2026-10-15.png) |

The back is shown as viewed from the back of the board, without the silkscreen artwork so the traces are visible.

The r2026.10.15 board is the verified r2026.09.15 layout with the "MOSTFET" typo in the board's name label fixed. The traces and parts are unchanged.

Gerbers: [MosfetDriverRedux_r2026-10-15-GERBER.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/MOSFET-Driver-Redux/MosfetDriverRedux_r2026-10-15-GERBER.zip)

## Faceplate
![Faceplate](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/MOSFET-Driver-Redux/mosfet-driver-redux-faceplate-2026-10-15.png)

Gerbers: [MosfetDriverRedux-Faceplate-r2026-10-15-GERBER.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/MOSFET-Driver-Redux/MosfetDriverRedux-Faceplate-r2026-10-15-GERBER.zip)

The render shows the default green solder mask, the one in the photos was ordered in black. The faceplate in the photos is the first version: its pot holes were spaced wider than the board's, and the Voice switch was labeled Tight / Low · Gain / Loud. The r2026.10.15 faceplate moves the pot holes to match the board and labels the middle position Lo.

## Tayda Drill Template
The pedal is designed to use a 125B enclosure. You can purchase an enclosure from Tayda and use the following template: [MOSFET Driver Redux Drill Template](https://drill.taydakits.com/box-designs/new?public_key=Y2FGT3VGU3ltalVESUtVVjFxaCtwUT09Cg==).

The template lines up with the faceplate. It matches the r2026.10.15 faceplate, not the first version in the photos. Besides the pots, the Voice switch and the footswitch, it has a 10.2 mm hole behind the tube, which also clears the status LED (D101) at the tube's base. The DC and audio jack holes on the top are the same as the Ground Fault's.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 1M    | Pull down resistor |
| R2             | 1M    |                    |
| R3             | 10k   |                    |
| R4             | 10k   |                    |
| R5             | 1k5   |                    |
| R6             | 470k  |                    |
| R7             | 150k  |                    |
| R8             | 15k   |                    |
| R9             | 3k3   |                    |
| R10            | 56R   |                    |
| R11            | 220k  |                    |
| R12            | 220k  |                    |
| R13            | 2k2   |                    |
| R14            | 12k   |                    |
| R15            | 3k3   |                    |
| R16            | 56R   |                    |
| R17            | 3k3   |                    |
| R100           | 4k7   | Current limiting resistor, choose to taste |
| R101           | 10k   |                    |
| R102           | 10k   |                    |
| R103           | 47k   | Sets the bias trimmer's range |
| R104           | 100k  | Sets the bias trimmer's range |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 22nF  | Film               |
| C2             | 47pF  | Film               |
| C3             | 120pF | Film               |
| C4             | 100nF | Film               |
| C5             | 22nF  | Film               |
| C6             | 4.7uF | Tantalum           |
| C7             | 470pF | Film               |
| C8             | 2.2uF | Tantalum, Voice switch (Tight) |
| C9             | 47uF  | Tantalum, Voice switch (Loud) |
| C10            | 22nF  | Film               |
| C11            | 47uF  | Tantalum           |
| C12            | 470pF | Film, treble control |
| C13            | 1uF   | Film               |
| C100           | 100uF | Electrolytic       |
| C101           | 100nF | Film               |
| C102           | 47uF  | Electrolytic       |
| C103           | 22uF  | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | LED green | Soft clipper     |
| D2             | LED green | Soft clipper     |
| D100           | 1N5817  |                    |
| D101           | LED 3mm | Status LED, lights the tube on the faceplate. Choose your poison, 5mm works as well. |

### Transistors and ICs

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | BS170   |                    |
| Q2             | BS170   |                    |
| Q3             | BS170   |                    |
| U1             | LF356   | Any FET input op-amp will work |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| DRIVE                 | 100kA   | 16mm right angle pot |
| LEVEL                 | 50kA    | 16mm right angle pot |
| BASS (Lo)             | 10kC    | 16mm right angle pot |
| TREBLE (Hi)           | 500kB   | 16mm right angle pot |
| GAIN                  | 1k      | Trimmer              |
| RV1 - BIAS            | 100k    | Trimmer, the 4th pad is the Q1 drain test point |
| S2 - VOICE            | SPDT    | On / Off / On        |
| J1 - POWER            | 2 pin header | To the DC jack  |
| J2 - JACK IN          | 2 pin header | To the input jack |
| J3 - JACK OUT         | 2 pin header | To the output jack |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. Biasing: adjust the RV1 trimmer until you read around 5V at the Q1D test point (the 4th pad of the trimmer, which is the drain of Q1). R103 and R104 give the trimmer enough range for BS170s with a threshold anywhere from about 0.8V to 2.8V.
2. The Gain trimmer sets how hard the second MOSFET stage drives. Set it with Drive and Voice where you play most and leave it.
3. This circuit has a lot of gain, so keep the input and output wiring as far apart as you can. With everything turned up, even a fraction of a picofarad between the output and input wires can make it squeal.
4. The 3PDT foot switch connects to the row of pads at the bottom of the board (JI, IN, GND, SW, OUT, JO) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board. Ground the board's input in bypass, as the standard wiring does.

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

This layout is licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike). The MOSFET Driver Redux circuit was designed by Chuck D. Bones.

## Versions
* **2026.09.15** - PCB, verified with a build.
* **2026.10.15** - PCB: fixed the "MOSTFET" typo in the board's name label. Faceplate: pot holes moved to match the board, Voice switch labels changed to Tight / Lo / Loud.

---
Files for this pedal live in the main repository: [MOSFET-Driver-Redux/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/MOSFET-Driver-Redux)
