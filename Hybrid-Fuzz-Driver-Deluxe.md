> [!NOTE]
> This board is hosted here with permission. The circuit is [Chuck D. Bones'](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-the-hybrid-fuzz-driver-deluxe.25456/) and the PCB was laid out by Naegele Audio ([PedalBuilder](https://forum.pedalpcb.com/members/pedalbuilder.487/) on the PedalPCB forum). The Creative Commons license on the rest of this wiki does not cover it.

## Table of Contents
1. [Introduction](#introduction)
2. [PCB](#pcb)
3. [Tayda Drill Template](#tayda-drill-template)
4. [BOM](#bom)
5. [Notes](#notes)
6. [Credits](#credits)

## Introduction
**Hybrid Fuzz Driver Deluxe** is Chuck D. Bones' expanded take on the Skreddy Hybrid Fuzz Driver, a germanium and silicon fuzz-drive. Chuck went back to a BJT input stage because it cleans up well with the guitar's volume knob, kept the Mid Boost knob as Gain (the mids get more focused as it goes up), gave the Fuzz control more range, and added a cut-only Midrange control, a pair of buffers and a Big Muff style Treble control that both cuts and boosts. Six knobs, and they all do something good.

Naegele Audio laid out this PCB for Chuck's circuit, checked it against his schematic, and added a bias pad for measuring Q3's collector voltage. The gerbers were shared in [Chuck's thread](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-the-hybrid-fuzz-driver-deluxe.25456/).

Chuck's schematic and build notes are in [his thread](https://forum.pedalpcb.com/threads/this-week-on-the-breadboard-the-hybrid-fuzz-driver-deluxe.25456/).

### Controls

| Control  | Type | Description |
|----------|------|-------------|
| Gain     | Pot  | The Hybrid Fuzz Driver's Mid Boost: focuses the mids as it goes up |
| Fuzz     | Pot  | Fuzz |
| Level    | Pot  | Output volume |
| Bass     | Pot  | Bass |
| Midrange | Pot  | Cut-only mid control |
| Treb     | Pot  | Treble cut and boost |
| Bias     | Trimmer | Sets Q3's collector voltage |

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hybrid-Fuzz-Driver-Deluxe/hybrid-fuzz-driver-deluxe-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Hybrid-Fuzz-Driver-Deluxe/hybrid-fuzz-driver-deluxe-pcb-back.png) |

Rendered from the gerbers.

Gerbers: [Gerber_Boneyard-Hybrid-Fuzz-Driver_PCB_Boneyard-Hybrid-Fuzz-Driver_2025-03-26.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Hybrid-Fuzz-Driver-Deluxe/Gerber_Boneyard-Hybrid-Fuzz-Driver_PCB_Boneyard-Hybrid-Fuzz-Driver_2025-03-26.zip)

If you order from JLCPCB, choose "Remove Mark" for the "Mark on PCB" setting.

## Tayda Drill Template
Naegele Audio's drill template: [Hybrid Fuzz Driver Deluxe on Tayda](https://drill.taydakits.com/box-designs/new?public_key=S05WU21uQytpUDFJSVRaZlpqOG8yQT09Cg==)

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 1M    |                    |
| R2             | 10k   |                    |
| R3             | 1M    |                    |
| R4             | 1M    |                    |
| R5             | 10k   |                    |
| R6             | 22k   |                    |
| R7             | 100k  |                    |
| R8             | 56k   |                    |
| R9             | 150k  |                    |
| R10            | 2k2   |                    |
| R11            | 24k   |                    |
| R12            | 10k   |                    |
| R13            | 33k   |                    |
| R14            | 220k  |                    |
| R15            | 330k  |                    |
| R16            | 10k   |                    |
| R101           | 100R  |                    |
| R102           | LEDR  | LED current limiting resistor, choose to taste |
| TRIM1          | 10k   | Trimmer, Q3 bias   |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 47nF  |                    |
| C2             | 220pF |                    |
| C3             | 220nF |                    |
| C4             | 2u2   | Electrolytic       |
| C5             | 5n6   |                    |
| C6             | 22uF  | Electrolytic       |
| C7             | 100pF |                    |
| C8             | 470pF |                    |
| C9             | 4n7   |                    |
| C10            | 4n7   |                    |
| C11            | 5n6   |                    |
| C12            | 10nF  |                    |
| C13            | 1uF   |                    |
| C101           | 100uF | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D101           | 1N5817  | Reverse polarity protection |
| D102           | LED     | Status LED         |

### Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | BC549C  |                    |
| Q2             | 2N4123  |                    |
| Q3             | MP35    | Any low to mid gain NPN germanium with an EBC pinout (Chuck used an MP38A or AC127) |
| Q4             | BC549C  |                    |
| Q5             | BC549C  |                    |

### Potentiometers, Switches, Jacks, etc.

| Component Name | Value   | Note                 |
|----------------|---------|----------------------|
| VR1 - GAIN     | 5kC     |                      |
| VR2 - FUZZ     | 1kC     |                      |
| VR3 - LEVEL    | 100kA   |                      |
| VR4 - BASS     | 250kC   |                      |
| VR5 - MIDRANGE | 100kB   |                      |
| VR6 - TREB     | 100kB   |                      |
| Footswitch     | 3PDT    |                      |
| audio jack x2  | mono    |                      |
| dc jack        | 9v      |                      |

## Notes

1. Biasing: set TRIM1 with a meter on the BIAS pad (Q3's collector), following the voltage Chuck gives in his thread.
2. Q3 is a germanium transistor with an EBC pinout. Naegele Audio used a General Instrument 2N1304 (hFE 57, leakage 13µA); a low-gain silicon part works in a pinch.
3. The 3PDT footswitch connects to the IN, GND, LED and OUT pads at the bottom of the board.

## Credits
Circuit by Chuck D. Bones, from the Skreddy Hybrid Fuzz Driver. PCB layout and BOM by Naegele Audio, hosted here with permission; the board is not covered by this wiki's Creative Commons license. Naegele Audio also sells PCBs for other circuits, plus relay bypass and I/O boards: [message PedalBuilder on the PedalPCB forum](https://forum.pedalpcb.com/members/pedalbuilder.487/).

---
Files for this pedal live in the main repository: [Hybrid-Fuzz-Driver-Deluxe/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Hybrid-Fuzz-Driver-Deluxe)
