<div align="center">

# LMN-3 - Kailh Choc Redo

**A redesign of the LMN-3 open-source macropad, re-laid for Kailh Choc low-profile switches.**

<p>![Complete%20-%20both%20boards%20built%20and%20working](https://img.shields.io/badge/Complete%20-%20both%20boards%20built%20and%20working-1a7f37) &nbsp; ![Big%20Project](https://img.shields.io/badge/Big%20Project-8250df)</p>

<p>![KiCad](https://img.shields.io/badge/KiCad-8250df) ![Teensy%204.1](https://img.shields.io/badge/Teensy%204.1-8250df) ![Matrix%20Scanning](https://img.shields.io/badge/Matrix%20Scanning-8250df) ![PCB%20Design](https://img.shields.io/badge/PCB%20Design-8250df) ![Kailh%20Choc](https://img.shields.io/badge/Kailh%20Choc-8250df)</p>

<img src="photos/11-choc-board-assembled.jpg" width="880" alt="The Choc board assembled with low-profile black and white keycaps, an OLED and a single large rotary encoder">

</div>

---

## At a glance

|  |  |
|---|---|
| **Category** | Big Project &middot; Input device and matrix scanning |
| **Started** | 2022 (reference design) / 2024 (Choc redesign) |
| **Status** | Complete - both boards built and working |
| **Core hardware** | Teensy 4.1, 1N4148 diode matrix, EC11 encoders, OLED, Kailh Choc switches |
| **Design tools** | KiCad, soldering, 3D printing, Teensyduino |
| **Scope** | Schematic capture, PCB layout, matrix design, fabrication, assembly and firmware bring-up |

## Overview

The LMN-3 is an open-source macropad built around a Teensy 4.1 and a diode-scanned switch matrix, with rotary encoders, a joystick and an OLED. The reference design uses full-height mechanical keyboard switches, which set the board's height and the depth of the case.

My version re-lays the board around **Kailh Choc** low-profile switches. Choc switches sit far lower, which changes the mechanical constraint on the PCB: the board can be thinner, the case can be shorter, and the keycaps sit closer to the desk. Making that change properly meant redoing the footprint placement, the plate and the case rather than dropping different switches into the existing board.

Both boards are in this repository. The blue board is the Choc redesign documented here; the teal board is the reference design, built alongside it so the two could be compared side by side on the desk and in the hand.

### Goals

- Re-design the board so it is correct for low-profile Choc switches rather than mechanically compatible with them.
- Keep the diode-matrix approach so ghosting is handled in hardware.
- Keep the matrix scan rate high enough for no perceptible latency.
- Produce a case that suits the lower profile instead of reusing the original depth.
- Build the reference design as well, so the two could be compared directly.

### Planning and design

Choc switches have a different footprint, a different travel and a different stem, so the switch positions on the board all had to move. The matrix rows and columns stay the same logically; only the physical placement changes.

The diode count follows the matrix size rather than the switch count - one 1N4148 per matrix node - so the layout has to leave room for 49 diodes as well as the switch footprints. Getting that right on a dense board is most of the layout work.

The board is L-shaped, with the main key field on one edge and the encoder, display and control cluster on a return leg, which keeps the footprint narrow on a desk.

The 3D-printed case was designed around the new key height, with the display and the encoder reachable in the same place as the original.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Keep the 1N4148 diode matrix rather than switch to a microcontroller with a native key-matrix peripheral | The matrix is the proven part of the reference design and it scales to the full key count without any changes to the scan firmware. |
| Re-place every switch footprint rather than adapting the original layout | Choc's low profile makes the original spacing look wrong and would leave tall standoffs where they are no longer needed. |
| L-shaped board outline | It gives a wide key field with a narrow return leg for the encoder and display, which keeps the overall footprint small. |
| Build the reference board as well | Having both on the same desk made the profile and layout differences obvious in a way that reading the two schematics never did. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Teensy 4.1 | Main microcontroller | 1 |
| 1N4148 | Switch matrix diodes, one per node | 49 |
| EC11 rotary encoder | Rotary encoders | 4 |
| Kailh Choc switches | Low-profile key switches | as laid out |
| OLED display | Status and layer display | 1 |
| Joystick | COM-09032 analogue thumbstick | 1 |
| Arduino header strips | Expansion headers | 2 |
| USB-C connector | Power and data | 1 |
| 3D-printed case | Choc-height enclosure | 1 |

### Build and testing

Below is the full sequence: design files, the Choc board, the reference board, and the two cases.

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-reference-board-top-down.jpg" width="93" alt="Top-down view of the reference board showing the full key layout"><br><sub>Reference board, top down</sub></td>
<td width="3100%" align="center"><img src="photos/02-pcb-layout.png" width="93" alt="KiCad PCB layout of the macropad board showing the switch matrix, encoder footprints and routing"><br><sub>PCB layout</sub></td>
<td width="3100%" align="center"><img src="photos/03-schematic.png" width="93" alt="KiCad schematic showing the switch matrix rows and columns with the diode network and the Teensy 4.1"><br><sub>Schematic</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-choc-board-first-look.jpg" width="93" alt="The Choc board held in the hand beside the 3D-printed case and its small display"><br><sub>The Choc board</sub></td>
<td width="3100%" align="center"><img src="photos/05-choc-board-in-case.jpg" width="93" alt="Choc board mounted in the purple 3D-printed case with the small display powered up and showing a value"><br><sub>Board in its case</sub></td>
<td width="3100%" align="center"><img src="photos/06-reference-board-assembled.jpg" width="93" alt="The reference LMN-3 board assembled with its purple icon keycaps and coloured encoder knobs"><br><sub>Reference board, assembled</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-reference-board-powered.jpg" width="93" alt="The reference board with the display and indicator LEDs lit"><br><sub>Reference board, powered</sub></td>
<td width="3100%" align="center"><img src="photos/08-reference-icon-keycaps.jpg" width="93" alt="Close-up of the reference board's icon keycaps and its rotary encoder knobs"><br><sub>Reference icon keycaps</sub></td>
<td width="3100%" align="center"><img src="photos/09-reference-board-angle.jpg" width="93" alt="Angled view of the assembled reference board"><br><sub>Reference board, angled</sub></td>
</tr>
</table>
</div>

### Results

**What worked**

- Building both boards made the redesign legible. Sitting the two next to each other showed immediately what the low-profile switches bought in terms of board height.
- The diode matrix behaved exactly as expected - no ghosting on multi-key presses once every node had its own diode.
- The OLED and the encoder cluster ended up in the same relative position as the original, so muscle memory from the reference design transferred.
- The 3D-printed case fit the Choc board without modification once the plate height was correct.

**What did not work**

- The first attempt at the Choc layout inherited the original switch spacing, which left the keys looking lost on the board once the low-profile caps went on.
- The 74HCT-style level shifting and diode routing had to be redone once the matrix density changed - there was no room for the original's trace style.
- The case was printed twice: the first version had the display window and the encoder in the wrong positions.
- Firmware brought up on the Choc board initially reused the reference build, so the encoder step size and the layer switching had to be retuned for the new layout.

**What I would change in the next iteration**

- Replace the diode matrix with a hardware key-matrix peripheral if a newer Teensy supports the key count directly.
- Route the matrix so the diodes sit in a single regular bank rather than scattered, which would make the board easier to rework.
- Print the case with a translucent lid so the matrix is visible when debugging.
- Add a second encoder bank for a four-encoder variant, since the original design proved that four encoders fit comfortably.
- Design a matching low-profile companion pad once the Choc layout is settled.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-reference-board-top-down.jpg" width="93" alt="Top-down view of the reference board showing the full key layout"><br><sub>Reference board, top down</sub></td>
<td width="3100%" align="center"><img src="photos/02-pcb-layout.png" width="93" alt="KiCad PCB layout of the macropad board showing the switch matrix, encoder footprints and routing"><br><sub>PCB layout</sub></td>
<td width="3100%" align="center"><img src="photos/03-schematic.png" width="93" alt="KiCad schematic showing the switch matrix rows and columns with the diode network and the Teensy 4.1"><br><sub>Schematic</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-choc-board-first-look.jpg" width="93" alt="The Choc board held in the hand beside the 3D-printed case and its small display"><br><sub>The Choc board</sub></td>
<td width="3100%" align="center"><img src="photos/05-choc-board-in-case.jpg" width="93" alt="Choc board mounted in the purple 3D-printed case with the small display powered up and showing a value"><br><sub>Board in its case</sub></td>
<td width="3100%" align="center"><img src="photos/06-reference-board-assembled.jpg" width="93" alt="The reference LMN-3 board assembled with its purple icon keycaps and coloured encoder knobs"><br><sub>Reference board, assembled</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-reference-board-powered.jpg" width="93" alt="The reference board with the display and indicator LEDs lit"><br><sub>Reference board, powered</sub></td>
<td width="3100%" align="center"><img src="photos/08-reference-icon-keycaps.jpg" width="93" alt="Close-up of the reference board's icon keycaps and its rotary encoder knobs"><br><sub>Reference icon keycaps</sub></td>
<td width="3100%" align="center"><img src="photos/09-reference-board-angle.jpg" width="93" alt="Angled view of the assembled reference board"><br><sub>Reference board, angled</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/10-reference-board-in-case.jpg" width="93" alt="Side view of the reference board sitting in its 3D-printed case with the USB-C port and knob visible"><br><sub>Reference board in its case</sub></td>
<td width="3100%" align="center"><img src="photos/12-choc-board-underside.jpg" width="93" alt="Underside of the Choc board showing the matrix diodes and the LMN 3 silkscreen"><br><sub>Choc board, underside</sub></td>
<td width="3100%" align="center"><img src="photos/13-choc-board-component-side.jpg" width="93" alt="Component side of the Choc board held in the hand"><br><sub>Choc board, component side</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/14-choc-board-switch-field.jpg" width="93" alt="The Choc board with the keycaps removed, showing the switch field and the matrix"><br><sub>Choc board, switch field</sub></td>
<td width="3100%" align="center"><img src="photos/15-choc-board-assembled-detail.jpg" width="93" alt="Close-up of the assembled Choc board with its OLED and encoder"><br><sub>Choc board detail</sub></td>
<td width="3100%" align="center"><img src="photos/16-choc-board-component-side-flat.jpg" width="93" alt="The Choc board laid flat with the component side up"><br><sub>Choc board, component side</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/17-both-layouts-orientation.jpg" width="93" alt="The two boards oriented against each other to compare their outlines"><br><sub>Comparing the two outlines</sub></td>
<td width="3100%" align="center"><img src="photos/18-choc-board-keycaps-detail.jpg" width="93" alt="Close-up of the Choc board's low-profile keycaps and its OLED"><br><sub>Low-profile keycaps</sub></td>
<td width="3100%" align="center"><img src="photos/19-both-boards-side-by-side.jpg" width="93" alt="Both boards side by side on the desk, one still on the bench with wiring attached"><br><sub>Both boards side by side</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/20-reference-board-in-hand.jpg" width="93" alt="The reference board lifted in the hand to show its underside and profile"><br><sub>Reference board in hand</sub></td>
<td width="3100%" align="center"><img src="photos/21-reference-board-edge-profile.jpg" width="93" alt="Edge-on view of the reference board showing the height of the full-height switches"><br><sub>Edge profile of the reference board</sub></td>
<td width="3100%" align="center"><img src="photos/22-printed-case-bottom.jpg" width="93" alt="The 3D-printed case bottom with its standoffs and internal ribs"><br><sub>Printed case bottom</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/23-desk-build-setup.jpg" width="93" alt="The board connected to a laptop on the desk during firmware bring-up"><br><sub>Bring-up on the bench</sub></td>
<td width="3100%" align="center"><img src="photos/24-choc-board-wired-in-case.jpg" width="93" alt="The Choc board wired inside the purple case with the display connected"><br><sub>Choc board wired into the case</sub></td>
<td width="3100%" align="center"><img src="photos/25-case-internals.jpg" width="93" alt="The purple case with the board and display fitted, wiring visible"><br><sub>Case internals</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/26-reference-board-icon-caps-detail.jpg" width="93" alt="Detailed view of the reference board's purple icon keycaps"><br><sub>Icon keycap detail</sub></td>
<td width="3100%" align="center"><img src="photos/27-reference-board-macro-keys.jpg" width="93" alt="Close-up of the macro key group on the reference board"><br><sub>Macro keys</sub></td>
<td width="3100%" align="center"><img src="photos/28-reference-board-front.jpg" width="93" alt="Front-on view of the assembled reference board"><br><sub>Reference board, front</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/29-reference-board-front-lit.jpg" width="93" alt="Front-on view of the reference board with the indicators lit"><br><sub>Reference board, front, lit</sub></td>
<td width="3100%" align="center"><img src="photos/30-reference-board-case-side.jpg" width="93" alt="Side view of the reference board in its case"><br><sub>Reference board in case, side</sub></td>
<td width="3100%" align="center"><img src="photos/31-reference-board-angled.jpg" width="93" alt="Angled view of the reference board"><br><sub>Reference board, angled</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/32-choc-board-underside-detail.jpg" width="93" alt="Underside of the blue Choc board showing the matrix area and the encoder footprint outlines"><br><sub>Choc board underside detail</sub></td>
<td width="3100%" align="center"><img src="photos/33-choc-board-top-row.jpg" width="93" alt="The upper return leg of the Choc board, component side up"><br><sub>Choc board, return leg</sub></td>
</tr>
</table>
</div>

### Credits and references

- **LMN-3** by [stonepreston](https://github.com/FundamentalFrequency/LMN-3-ECAD) - the reference open-source design this project redesigns (CC BY-SA 4.0). The schematic, layout and case work in this repository are my own.
- **[keyswitch-kicad-library](https://github.com/perigoso/keyswitch-kicad-library)** by perigoso - used for the reference design's switch footprints.
- KiCad footprints and 3D models for the encoders, Teensy 4.1 and the joystick come from the vendors' own libraries.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
