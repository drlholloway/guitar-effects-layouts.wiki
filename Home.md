Guitar Effect Pedal Layouts that I've made for sharing with everyone. Each page has the schematic, PCB, faceplate, BOM, and build notes, and links to the gerbers in the [main repository](https://github.com/drlholloway/guitar-effects-layouts).

| Pedal | Status | Enclosure | Description |
|-------|--------|-----------|-------------|
| [Biggus Dickus](Biggus-Dickus) | Verified | 125B | A PCB and faceplate for Chuck D. Bones' Biggus Dickus circuit, with a bias trimmer and eyes that light up as you play. |
| [Colonel Angus](Colonel-Angus) | Verified | 125B | A PCB and faceplate for Chuck D. Bones' Colonel Angus, his stripped-down Steel Panther Pussy Melter: a CA3140 stage with LED clipping into a biased BS170 stage. |
| [The Everlasting Tantrum v2](The-Everlasting-Tantrum-v2) | Verified | 1590BB | My take on an unreleased DOD and Devi Ever collaboration with some fun modifications. |
| [Fresno Nightcrawler](Fresno-Nightcrawler) | Verified | 125B | A PCB and faceplate for The Tone God's Christine, a CD4049 oscillating glitch fuzz with Freq and Power Starve controls. |
| [Ground Fault](Ground-Fault) | Verified | 125B | A PCB of Fuzzhugger FX's long out of production Arc Flash, made from a trace on PedalPCB. |
| [Hodag](Hodag) | Verified | 125B | A PCB and faceplate based on the Maestro FZ-1B Fuzz-Tone (version 2), a fairly quiet four transistor fuzz with a Texture blend control. |
| [MOSFET Driver Redux](MOSFET-Driver-Redux) | Verified | 125B | A PCB and faceplate for Chuck D. Bones' MOSFET Driver Redux, a Timmy style op-amp stage into two MOSFET gain stages, with a Tube Driver styled faceplate. |
| [Proteus](Proteus) | Verified | 125B | A PCB and faceplate for MicTester's Si Tone Bender, a four 2N5088 fuzz with Girth, Bias and Volts controls. |
| [Supreme Fart Machine](Supreme-Fart-Machine) | Verified | 125B | A PCB for Chuck D. Bones' Supreme Fart Machine, his reworked EHX Ripped Speaker: a three transistor fuzz with a Rip gating control. |
| [The Talasam](The-Talasam) | Verified | 125B | A PCB and faceplate for the Bulgarian Fuzz, a three transistor NPN germanium fuzz with Gain, Depth and a Compensation switch. |

## Utility boards

Footswitch, toggle, jack and routing boards that make the off-board wiring of a pedal easier.

| Board | Status | Description |
|-------|--------|-------------|
| [3PDT All Lugs](3PDT-All-Lugs) | Verified | A 3PDT footswitch board that brings all nine lugs out to a numbered row of pads, for any wiring you like. |
| [3PDT Kitchen Sink Board](3PDT-Kitchen-Sink-Board) | Verified | A 3PDT footswitch board with pads for everything: DC jack, input and output jacks, battery, LED (with its resistor) and the effect board. |
| [3PDT LED Board](3PDT-LED-Board) | Verified | A 3PDT footswitch board with the status LED, its resistor and a brightness trimmer on the board. |
| [3PDT Utility Board](3PDT-Utility-Board) | Verified | A small true bypass 3PDT footswitch board with JI / In / Gnd / Sw / Out / JO pads. |
| [4P3T Circuit Order and Blender](4P3T-Circuit-Order-and-Blender) | Not verified | A buffered effect order switcher on a rotary switch: FX1 into FX2, both in parallel with a blend control, or FX2 into FX1, with a phase switch on the second return. Narrow enough to stand between two 125B-size boards in a 1590DD. |
| [4PDT Order Switcher](4PDT-Order-Switcher) | Not verified (wiring verified in another build) | A toggle switch board that swaps the order of two effects (S1 then S2, or S2 then S1), with a bicolor LED that shows which order is selected. |
| [Soft Touch IO Board](Soft-Touch-IO-Board) | Verified | A 125B jack-end board: DC jack with power protection, input and output jacks, and relay soft-touch bypass run by an ATtiny412 (needs the Sheepylove MCU firmware). |

## Hosted boards

Boards other designers share for free, hosted here with their permission. They are not covered by this wiki's Creative Commons license; each page credits the designers.

| Pedal | Circuit | PCB | Description |
|-------|---------|-----|-------------|
| [Boneyard Hoof](Boneyard-Hoof) | Chuck D. Bones | Naegele Audio | Chuck's reworked EarthQuaker Devices Hoof: low-gain germanium clipping stages, a usable tone stack and a Fat switch. |
| [Hybrid Fuzz Driver Deluxe](Hybrid-Fuzz-Driver-Deluxe) | Chuck D. Bones | Naegele Audio | Chuck's six-knob take on the Skreddy Hybrid Fuzz Driver, with a germanium second stage and a bias trimmer. |
| [Latent Lemon Hurts](Latent-Lemon-Hurts) | Latent Lemon Audio, schematic by Naegele Audio | Cryptid Effects | Not verified. A modded Harmonic Percolator with an octave-down trimmer, laid out from the schematic in Naegele Audio's [original post](https://forum.pedalpcb.com/threads/latent-lemon-hurts-modded-harmonic-percolator-w-octave-down-schematic.26954/). |

## Hosted turret layouts

Turret board layouts by EfektPol ([@efektpol on Instagram](https://www.instagram.com/efektpol/)), drawn in DIY Layout Creator and shared under the same Creative Commons BY-NC-SA 4.0 license as my own layouts, with credit to EfektPol. Each page has a render of the layout, the layout file and the parts list.

| Layout | Original | Description |
|--------|----------|-------------|
| [DOD 250 Overdrive Preamp](EfektPol-DOD-250) | DOD 250 Overdrive Preamp | The grey-box DOD 250: a 741 op-amp gain stage into a pair of silicon clipping diodes. |
| [Dunlop GCB-95 Cry Baby](EfektPol-Dunlop-GCB-95) | Dunlop GCB-95 Cry Baby | The Cry Baby wah: an inductor-based resonant filter swept by the treadle pot. |
| [Fulltone OCD](EfektPol-Fulltone-OCD) | Fulltone OCD | Fulltone's OCD: a 4558 op-amp drive with a pair of 2N7000 MOSFETs as clippers and an HP/LP switch. |
| [Green Russian Big Muff](EfektPol-Green-Russian-Big-Muff) | Electro-Harmonix Big Muff Pi (Green Russian) | The Sovtek Green Russian Big Muff Pi: four transistors, two clipping stages and the Big Muff tone control. |
| [MXR Distortion+](EfektPol-MXR-Distortion-Plus) | MXR Distortion+ | The MXR Distortion+: a 741 op-amp gain stage into germanium clipping diodes. |
| [ProCo Rat](EfektPol-ProCo-Rat) | ProCo Rat | The ProCo Rat: an LM308 op-amp gain stage, silicon clipping diodes, the Filter control and a JFET output buffer. |
| [Univox Super-Fuzz](EfektPol-Univox-Super-Fuzz) | Univox Super-Fuzz | The Univox Super-Fuzz: a transistor octave fuzz with a full-wave rectifier and a mid-scooped tone. |

## Licensing

[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

My own layouts (the pedal and utility board tables) and EfektPol's turret layouts are licensed with a Creative Commons BY-NC-SA 4.0 license (Attribution, Non-commercial, Share-alike).
