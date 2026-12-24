> [!NOTE]
> This board has not been verified with a build yet. The schematic is Naegele Audio's ([PedalBuilder](https://forum.pedalpcb.com/members/pedalbuilder.487/) on the PedalPCB forum), from the [original post](https://forum.pedalpcb.com/threads/latent-lemon-hurts-modded-harmonic-percolator-w-octave-down-schematic.26954/); the PCB layout is mine.

## Table of Contents
1. [Introduction](#introduction)
2. [PCB](#pcb)
3. [BOM](#bom)
4. [Notes](#notes)
5. [Credits](#credits)

## Introduction
**Latent Lemon Hurts** is a PCB for the Latent Lemon Audio Hurts, a modded Harmonic Percolator: a germanium PNP and a silicon NPN sharing an emitter rail, with a Sputter bias control, a Deep switch, switchable germanium or silicon clipping, and an Octave trimmer that brings in an octave down.

Naegele Audio traced the schematic and shared it, with notes on transistor gains and diode choices, in the [original post on the PedalPCB forum](https://forum.pedalpcb.com/threads/latent-lemon-hurts-modded-harmonic-percolator-w-octave-down-schematic.26954/). Read that thread before you build: the schematic and the part selection advice live there. This board follows the schematic dated August 24, 2025 (rev 1.0).

You can see the build report: To Do

### Controls

| Control   | Type    | Description |
|-----------|---------|-------------|
| Harmonics | Pot     | Input level into the fuzz |
| Sputter   | Pot     | Bias, from smooth to sputtery and gated |
| Balance   | Pot     | Output volume |
| Deep      | Toggle (on/on) | Adds a 100nF input capacitor beside the 47nF for more low end, and switches in the OSC trimmer |
| GE/SI     | Toggle (on/off/on) | Germanium clipping diodes, no diodes (center), or silicon clipping diodes |
| Octave    | Trimmer | Q2 collector to base, sets the octave down |
| OSC       | Trimmer | Tames the low frequency oscillation the Deep setting can cause |

## PCB

| Front | Back |
|-------|------|
| ![PCB Front](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Latent-Lemon-Hurts/latent-lemon-hurts-pcb-front-2026-12-24.png) | ![PCB Back](https://raw.githubusercontent.com/drlholloway/guitar-effects-layouts/main/Latent-Lemon-Hurts/latent-lemon-hurts-pcb-back-2026-12-24.png) |

The back is shown as viewed from the back of the board. The back silk marks each toggle's type (ON/ON and ON/OFF/ON).

Gerbers: [GERBER-Latent-Lemon-Hurts-r2026-12-24.zip](https://github.com/drlholloway/guitar-effects-layouts/raw/main/Latent-Lemon-Hurts/GERBER-Latent-Lemon-Hurts-r2026-12-24.zip)

The board is sized for a 125B enclosure, with the three pots across the top and the two toggles one row below. There is no drill template or faceplate yet.

## BOM

### Resistors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| R2             | 220k  |                    |
| R3             | 1k    |                    |
| R5             | 91k   |                    |
| R6             | 4k7   |                    |
| R100           | 3k3   | Current limiting resistor for the status LED, choose to taste |
| R101           | 47R   | Supply filter      |

### Capacitors

| Component Name | Value | Note               |
|----------------|-------|--------------------|
| C1             | 100pF | Film or ceramic    |
| C2             | 47nF  | Film               |
| C3             | 100nF | Film               |
| C4             | 47uF  | Electrolytic       |
| C5             | 100nF | Film               |
| C6             | 1nF   | Film               |
| C7             | 100nF | Film               |
| C100           | 100uF | Electrolytic       |

### Diodes

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| D1             | D18     | Germanium          |
| D2             | D18     | Germanium          |
| D3             | 1N914   |                    |
| D4             | 1N914   |                    |
| D100           | 1N5817  | Reverse polarity protection |
| D101           | LED 3mm | Status LED, yellow on the schematic. Choose your poison, 5mm works as well. |

### Transistors

| Component Name | Value   | Note               |
|----------------|---------|--------------------|
| Q1             | MP16B   | Germanium PNP in the Soviet MP-series can. The pads are marked E, B, C. See the original post for the gain range to look for. |
| Q2             | 2N3904  | See the original post for the gain range to look for. |

### Potentiometers, Switches, Jacks, etc.

| Component Name        | Value   | Note                 |
|-----------------------|---------|----------------------|
| VR1 - HARMONICS       | 100kA   | 16mm right angle pot |
| VR2 - SPUTTER         | 100kA   | 16mm right angle pot |
| VR3 - BALANCE         | 100kA   | 16mm right angle pot |
| VR4 - OCTAVE          | 5M      | Trimmer              |
| VR5 - OSC             | 1M      | Trimmer              |
| SW1 - DEEP            | DPDT on/on | Mini toggle       |
| SW2 - GE/SI           | SPDT on/off/on | Mini toggle   |
| J1 - POWER            | 4 pin header | Gnd / + / − / Gnd: the DC jack on the middle two, a jack ground on each end |
| Footswitch            | 3PDT    |                      |
| audio jack x2         | mono    |                      |
| dc jack               | 9v      |                      |

## Notes

1. This board has not been built yet. Check it against the schematic in the [original post](https://forum.pedalpcb.com/threads/latent-lemon-hurts-modded-harmonic-percolator-w-octave-down-schematic.26954/) before you order.
2. The 3PDT footswitch connects to the row of pads at the bottom of the board (IN, −, SW, OUT) and can be wired using a standard true-bypass wiring scheme or a 3PDT breakout board. The jacks wire to the footswitch.
3. Q1's footprint is drawn for the MP-series can (11.7 mm flange) with the leads in E, B, C order. Check your transistor's leads against the letters on the board before you solder it.
4. Fit the toggles so the type on the back silk matches: on/on for DEEP, on/off/on for GE/SI.

## Credits

Schematic by Naegele Audio ([PedalBuilder](https://forum.pedalpcb.com/members/pedalbuilder.487/) on the PedalPCB forum), traced from the Latent Lemon Audio Hurts and shared in the [original post](https://forum.pedalpcb.com/threads/latent-lemon-hurts-modded-harmonic-percolator-w-octave-down-schematic.26954/). PCB layout by Cryptid Effects. Naegele Audio also sells PCBs for other circuits, plus relay bypass and I/O boards: [message PedalBuilder on the PedalPCB forum](https://forum.pedalpcb.com/members/pedalbuilder.487/).

## Versions
* **2026.12.24** - PCB, not verified.

---
Files for this pedal live in the main repository: [Latent-Lemon-Hurts/](https://github.com/drlholloway/guitar-effects-layouts/tree/main/Latent-Lemon-Hurts)
