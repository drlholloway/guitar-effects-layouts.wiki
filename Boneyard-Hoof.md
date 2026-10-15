> [!NOTE]
> This board is hosted here with permission. The circuit is [Chuck D. Bones'](https://forum.pedalpcb.com/threads/the-week-on-the-breadboard-eqd-hoof-boneyard-mod.21830/) and the PCB was laid out by Naegele Audio ([PedalBuilder](https://forum.pedalpcb.com/members/pedalbuilder.487/) on the PedalPCB forum). The Creative Commons license on the rest of this wiki does not cover it.

## Table of Contents
1. [Introduction](#introduction)
2. [PCB](#pcb)
3. [Tayda Drill Template](#tayda-drill-template)
4. [BOM](#bom)
5. [Notes](#notes)
6. [Credits](#credits)

## Introduction
**Boneyard Hoof** is Chuck D. Bones' reworking of the EarthQuaker Devices Hoof, a Big Muff with germanium transistors and LEDs in the clipping stages. Chuck revisited the design on the breadboard: low-gain germanium transistors in the clipping stages keep the distortion from ever getting harsh, the tone stack values were changed so the Tone and Mids (Shift) controls are usable over their whole range, a Voice (Fat) switch at the input clears up the Big Muff's bottom end for humbuckers, and the Volume control moved ahead of a JFET last stage so the output never saturates.

Naegele Audio laid out this PCB for Chuck's circuit and shared the gerbers in [Chuck's thread](https://forum.pedalpcb.com/threads/the-week-on-the-breadboard-eqd-hoof-boneyard-mod.21830/). The silkscreen calls it the Pink Panther.

Chuck's schematic and build notes are in [his thread](https://forum.pedalpcb.com/threads/the-week-on-the-breadboard-eqd-hoof-boneyard-mod.21830/).

### Controls

| Control | Type | Description |
|---------|------|-------------|
| Sustain | Pot  | Fuzz |
| Mids    | Pot  | Mid shift |
| Tone    | Pot  | Big Muff tone |
| Volume  | Pot  | Output level, ahead of the last stage |
| Voice   | Switch | Fat switch: bass cut at the input |

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Boneyard-Hoof/boneyard-hoof-pcb-front.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Boneyard-Hoof/boneyard-hoof-pcb-back.png) |

Rendered from the gerbers.

Gerbers: [Boneyard-Hoof-PedalBuilder-GERBER.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Boneyard-Hoof/Boneyard-Hoof-PedalBuilder-GERBER.zip)

## Tayda Drill Template
Naegele Audio's drill template: [Boneyard Hoof on Tayda](https://drill.taydakits.com/box-designs/new?public_key=Vys1dE9PMVpzUmN5b3g5Y1poTkhHdz09Cg==)

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R1             | 33k   |                    |
| R2             | 39k   |                    |
| R3             | 100k  |                    |
| R4             | 470k  |                    |
| R5             | 15k   |                    |
| R6             | 100R  |                    |
| R7             | 2k2   |                    |
| R8             | 8k2   |                    |
| R9             | 100k  |                    |
| R10            | 470k  |                    |
| R11            | 15k   |                    |
| R12            | 100R  |                    |
| R13            | 8k2   |                    |
| R14            | 100k  |                    |
| R15            | 470k  |                    |
| R16            | 15k   |                    |
| R17            | 100R  |                    |
| R18            | 33k   |                    |
| R19            | 3k3   |                    |
| R20            | 4M7   |                    |
| R21            | 4M7   |                    |
| R22            | 4k7   |                    |
| R23            | 1k    |                    |
| R24            | 100k  |                    |
| RPD            | 1M    | Pull down resistor |
| R101           | CLR   | LED current limiting resistor, choose to taste |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 100nF |                    |
| C2             | 6n8   |                    |
| C3             | 470pF |                    |
| C4             | 100nF |                    |
| C5             | 100nF |                    |
| C6             | 470pF |                    |
| C7             | 100nF |                    |
| C8             | 100nF |                    |
| C9             | 470pF |                    |
| C10            | 100nF |                    |
| C11            | 18nF  |                    |
| C12            | 10nF  |                    |
| C13            | 10nF  |                    |
| C14            | 100nF |                    |
| C101           | 100uF | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | LED red | 3mm, clipping      |
| D2             | LED red | 3mm, clipping      |
| D3             | LED red | 3mm, clipping      |
| D4             | LED red | 3mm, clipping      |

### Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | BC549C  | Naegele Audio's build had an hFE of 550 |
| Q2             | MP35    | Low-gain germanium, hFE around 50 |
| Q3             | MP35    | Low-gain germanium, hFE around 50 |
| Q4             | 2N7000  |                    |

### Potentiometers, Switches, Jacks, etc.

| Component Name | Value   | Note                 |
|----------------|---------|----------------------|
| VR1 - SUSTAIN  | 50kA    |                      |
| VR2 - MIDS     | 50kA    |                      |
| VR3 - TONE     | 100kB   |                      |
| VR4 - VOLUME   | 100kA   |                      |
| U1 - VOICE     | SPDT    | On / On              |
| Footswitch     | 3PDT    |                      |
| audio jack x2  | mono    |                      |
| dc jack        | 9v      |                      |

## Notes

1. Q2 and Q3 are the clipping stages. Chuck found low-gain germanium works best there (he used MP38s with an hFE of 50 to 55, Naegele Audio used MP35s with an hFE around 50 and leakage around 100µA). Higher gain parts like a 2N1308 were too nasty.
2. Chuck warns against lowering the resistor in series with the Voice (Fat) cap too far: at 10k it resonated with the pickup's inductance and gave a stuck-wah honk.
3. The 3PDT footswitch connects to the IN, GND, LED and OUT pads at the bottom of the board.

## Credits
Circuit by Chuck D. Bones, from the EarthQuaker Devices Hoof. PCB layout and BOM by Naegele Audio, hosted here with permission; the board is not covered by this wiki's Creative Commons license. Naegele Audio also sells PCBs for other circuits, plus relay bypass and I/O boards: [message PedalBuilder on the PedalPCB forum](https://forum.pedalpcb.com/members/pedalbuilder.487/).

---
Files for this pedal live in the main repository: [Boneyard-Hoof/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Boneyard-Hoof)
