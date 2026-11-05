<div align="center">

# JZ LMN-3

**A Kailh Choc low-profile redesign of the LMN-3 open-source macropad, built on a single custom PCB.**

<p><img src="https://img.shields.io/badge/Complete%20-%20board%20fabricated,%20assembled%20and%20working-1a7f37" alt="Complete - board fabricated, assembled and working" height="20"></p>

<p><img src="https://img.shields.io/badge/KiCad-8250df" alt="KiCad" height="20"> <img src="https://img.shields.io/badge/Fusion%20360-8250df" alt="Fusion 360" height="20"> <img src="https://img.shields.io/badge/Teensy%204.1-8250df" alt="Teensy 4.1" height="20"> <img src="https://img.shields.io/badge/Teensyduino-8250df" alt="Teensyduino" height="20"> <img src="https://img.shields.io/badge/Matrix%20Scanning-8250df" alt="Matrix Scanning" height="20"> <img src="https://img.shields.io/badge/PCB%20Design-8250df" alt="PCB Design" height="20"> <img src="https://img.shields.io/badge/Kailh%20Choc-8250df" alt="Kailh Choc" height="20"></p>

<img src="photos/24-covered-board-top-down.jpg" width="880" alt="Top-down view of the board under its translucent teal printed cover, with the silkscreen visible through the plastic">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Input device and matrix scanning |
| **Started** | 2022 (reference design) / 2024 (Choc redesign) |
| **Status** | Complete - board fabricated, assembled and working |
| **Core hardware** | Teensy 4.1, 45-switch 1N4148 diode matrix, 4x EC11 encoder, CON-09DS9 joystick, Kailh Choc switches |
| **Design tools** | KiCad, Fusion 360, Teensyduino, soldering, 3D printing |
| **Scope** | Schematic capture, PCB layout, matrix design, fabrication, assembly and firmware bring-up |

## Overview

The LMN-3 is an open-source macropad built around a Teensy 4.1 and a diode-scanned switch matrix, with four rotary encoders, a joystick and a display. The reference design uses full-height mechanical keyboard switches, and those switches set the height of the board and the depth of the case.

My version re-lays the board around **Kailh Choc** low-profile switches. Choc switches sit far lower, which changes the mechanical constraint on the PCB: the board can be thinner, the case can be shorter, and the keycaps sit closer to the desk. Doing that properly meant redoing the footprint placement, the plate and the case rather than dropping different switches into the existing board.

There is one board, and it is the blue PCB: a 45-key matrix, four EC11 rotary encoders, a joystick and a Teensy 4.1. It is shown two ways in the photographs - bare, with the low-profile caps and the silkscreen graphics exposed, and fitted with a **translucent teal 3D-printed cover**, which is why the board reads as teal in some of the shots. The silkscreen and the copper are visible straight through the plastic.

### Goals

- Re-design the board so it is correct for low-profile Choc switches rather than mechanically compatible with them.
- Keep the diode-matrix approach so ghosting is handled in hardware.
- Keep the matrix scan rate high enough for no perceptible latency.
- Produce a cover that suits the lower profile instead of reusing the original depth.
- Print a translucent cover so the silkscreen artwork stays visible.

### Planning and design

Choc switches have a different footprint, a different travel and a different stem, so the switch positions on the board all had to move. The matrix rows and columns stay the same logically; only the physical placement changes.

The diode count follows the matrix size rather than the switch count - one 1N4148 per matrix node - so the layout has to leave room for 49 diodes as well as the switch footprints. Getting that right on a dense board is most of the layout work.

The board is L-shaped, with the main key field on one edge and the encoder cluster and joystick on a return leg, which keeps the footprint narrow on a desk.

The cover was printed in a translucent filament so the silkscreen - the LMN 3 logo, the hearts and the robot artwork - reads through the plastic instead of being hidden underneath it.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Keep the 1N4148 diode matrix rather than switch to a microcontroller with a native key-matrix peripheral | The matrix is the proven part of the reference design and it scales to the full key count without any changes to the scan firmware. |
| Re-place every switch footprint rather than adapting the original layout | Choc's low profile makes the original spacing look wrong and would leave tall standoffs where they are no longer needed. |
| L-shaped board outline | It gives a wide key field with a narrow return leg for the encoders and the joystick, which keeps the overall footprint small. |
| Print the cover in a translucent filament | The board carries a lot of silkscreen artwork. A translucent cover keeps it visible while still protecting the switches and the electronics. |
| Keep the encoder and joystick cluster on the return leg | It puts the analogue controls where a thumb and a finger naturally fall, separated from the matrix area so they cannot be hit by accident. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Teensy 4.1 | Main microcontroller, USB-C | 1 |
| 1N4148 | Switch matrix diodes, one per node | 49 |
| Kailh Choc switches | Low-profile key switches | 45 |
| EC11 rotary encoder | Rotary encoders with coloured knobs | 4 |
| Joystick | CON-09DS9 analogue thumbstick (SparkFun COM-09032) | 1 |
| Display module | Status and layer display, fitted at the left end | 1 |
| USB-C connector | Power and data | 1 |
| 12 MHz crystal | Clock for the Teensy | 1 |
| 3D-printed cover | Translucent teal, printed to suit the Choc profile | 1 |
| 3D-printed case | Lower enclosure | 1 |

### Software and tools

The reference design already carried a schematic and a board, so the work here was a re-layout: the same matrix, rebuilt around low-profile switches.

| Tool | Category | What it was used for |
|---|---|---|
| KiCad - Eeschema and Pcbnew | EDA | The re-layout. The switch matrix, the 49 diodes, the encoders, the joystick and the Teensy 4.1 footprint were redrawn so a Choc board fits under a shorter case, and the board and its rules live in the same project as the schematic. |
| KiCad Fabrication Toolkit | Fabrication | The production package - Gerber and Excellon drill set, pick-and-place position file, IPC-D-356 netlist, and the assembly package. |
| Gerber order packages | Fabrication | Ordered-ready packages prepared for Elecrow, FusionPCB, JLCPCB and PCBWay. |
| Fusion 360 | 3D CAD | The cover and the case. Choc switches sit lower than the full-height switches the reference case was drawn around, so the case had to be redrawn as well as the board. |
| Teensyduino | Firmware | Building and flashing the Teensy 4.1 firmware that drives the matrix, the encoders and the joystick. |
| Soldering station and microscope | Assembly | Assembling a 45-switch, 49-diode matrix by hand, where a single cold joint is a switch that does not register. |
| 3D printing | Fabrication | The cover and the case. |

### Build and testing

Below is the full sequence: the design files, the bare board, the board with its translucent cover fitted, the cover on its own, and the finished unit in its case.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-pcb-layout.png" width="280" alt="KiCad PCB layout of the macropad board showing the 45-switch matrix, the four EC11 encoder footprints and the joystick"><br><sub>PCB layout</sub></td>
<td width="33%" align="center"><img src="photos/02-schematic.png" width="280" alt="KiCad schematic showing the switch matrix rows and columns with the diode network and the Teensy 4.1"><br><sub>Schematic</sub></td>
<td width="33%" align="center"><img src="photos/03-bare-board-switch-field.jpg" width="280" alt="The bare board with the keycaps removed, showing the switch field and the matrix"><br><sub>Bare board, switch field</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-bare-board-underside-with-controller.jpg" width="280" alt="Underside of the bare board with the Teensy 4.1 module fitted"><br><sub>Bare board, controller fitted</sub></td>
<td width="33%" align="center"><img src="photos/05-bare-board-underside.jpg" width="280" alt="Underside of the bare board on a patterned cloth, showing the matrix diodes and the LMN 3 silkscreen"><br><sub>Bare board, underside</sub></td>
<td width="33%" align="center"><img src="photos/06-bare-board-underside-in-hand.jpg" width="280" alt="Underside of the bare board held in the hand, with the robot and heart artwork on the silkscreen"><br><sub>Bare board, underside in hand</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-bare-board-underside-on-cloth.jpg" width="280" alt="Underside of the bare blue board lying on a patterned cloth, showing the LMN 3 silkscreen"><br><sub>Bare board underside</sub></td>
<td width="33%" align="center"><img src="photos/08-bare-board-underside-l-shape.jpg" width="280" alt="The underside of the bare board from a wider angle, showing the full L-shaped outline"><br><sub>Bare board, L-shaped outline</sub></td>
<td width="33%" align="center"><img src="photos/09-bare-board-with-display-module.jpg" width="280" alt="The bare board with the display module laid over the top of the key field, still on its protective film"><br><sub>Display module on the board</sub></td>
</tr>
</table>
</div>

### Results

**What went well**

- Printing the cover in a translucent filament was the right call - the silkscreen artwork shows through it, so the board reads as finished rather than as a bare PCB under a lid.
- The diode matrix behaved exactly as expected - no ghosting on multi-key presses once every node had its own diode.
- The board is a single piece, so there is no inter-board connector anywhere in the assembly.
- The encoder and joystick cluster ended up in the same relative position as the reference design, so muscle memory transferred.
- The Choc profile really did pay off - the board is noticeably thinner and the case much shallower than the original arrangement allows.

**What went wrong**

- The first attempt at the Choc layout inherited the original switch spacing, which left the keys looking lost on the board once the low-profile caps went on.
- The diode routing had to be redone once the matrix density changed - there was no room for the original's trace style.
- The cover was printed more than once: the first version had the display window and the encoder openings in the wrong positions.
- Firmware bring-up initially reused the reference build, so the encoder step size and the layer switching had to be retuned for the new layout.
- The first translucent print was too cloudy to read the silkscreen through, and had to be reprinted with a clearer filament.

**What I would change in the next iteration**

- Route the matrix so the diodes sit in a single regular bank rather than scattered, which would make the board easier to rework.
- Print the cover with a clearer filament and a thinner wall so the artwork reads more sharply.
- Add a second encoder bank for a four-encoder variant, since four encoders fit comfortably on the return leg.
- Design a matching low-profile companion pad once this layout is settled.
- Move the display to a fixed mounting rather than clipping it over the joystick area.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-pcb-layout.png" width="280" alt="KiCad PCB layout of the macropad board showing the 45-switch matrix, the four EC11 encoder footprints and the joystick"><br><sub>PCB layout</sub></td>
<td width="33%" align="center"><img src="photos/02-schematic.png" width="280" alt="KiCad schematic showing the switch matrix rows and columns with the diode network and the Teensy 4.1"><br><sub>Schematic</sub></td>
<td width="33%" align="center"><img src="photos/03-bare-board-switch-field.jpg" width="280" alt="The bare board with the keycaps removed, showing the switch field and the matrix"><br><sub>Bare board, switch field</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-bare-board-underside-with-controller.jpg" width="280" alt="Underside of the bare board with the Teensy 4.1 module fitted"><br><sub>Bare board, controller fitted</sub></td>
<td width="33%" align="center"><img src="photos/05-bare-board-underside.jpg" width="280" alt="Underside of the bare board on a patterned cloth, showing the matrix diodes and the LMN 3 silkscreen"><br><sub>Bare board, underside</sub></td>
<td width="33%" align="center"><img src="photos/06-bare-board-underside-in-hand.jpg" width="280" alt="Underside of the bare board held in the hand, with the robot and heart artwork on the silkscreen"><br><sub>Bare board, underside in hand</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-bare-board-underside-on-cloth.jpg" width="280" alt="Underside of the bare blue board lying on a patterned cloth, showing the LMN 3 silkscreen"><br><sub>Bare board underside</sub></td>
<td width="33%" align="center"><img src="photos/08-bare-board-underside-l-shape.jpg" width="280" alt="The underside of the bare board from a wider angle, showing the full L-shaped outline"><br><sub>Bare board, L-shaped outline</sub></td>
<td width="33%" align="center"><img src="photos/09-bare-board-with-display-module.jpg" width="280" alt="The bare board with the display module laid over the top of the key field, still on its protective film"><br><sub>Display module on the board</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/10-bare-board-display-and-keys.jpg" width="280" alt="The bare board with the display fitted at the left end, alongside the keycaps and the joystick"><br><sub>Bare board with the display</sub></td>
<td width="33%" align="center"><img src="photos/11-bare-board-assembled.jpg" width="280" alt="The bare PCB with its low-profile keycaps, the four encoders and the joystick, with no cover fitted"><br><sub>The bare board</sub></td>
<td width="33%" align="center"><img src="photos/12-bare-board-top-down.jpg" width="280" alt="The bare board from directly above, showing the full key field and the four encoders"><br><sub>Bare board, top down</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/13-covered-board-with-icon-caps.jpg" width="280" alt="The board under its translucent teal cover, carrying the icon keycaps and the coloured encoder knobs"><br><sub>Covered, with the icon keycaps</sub></td>
<td width="33%" align="center"><img src="photos/14-covered-board-with-icon-caps-angle.jpg" width="280" alt="The same covered board from a second angle, with the display and the encoders on the return leg"><br><sub>Covered, second angle</sub></td>
<td width="33%" align="center"><img src="photos/15-covered-board-angle.jpg" width="280" alt="Angled view of the covered board, showing the L-shaped outline and the encoder bank"><br><sub>Angled view</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/16-icon-keycaps-detail.jpg" width="280" alt="Close-up of the icon keycaps and the coloured encoder knobs sitting on the translucent cover"><br><sub>Icon keycaps and encoders</sub></td>
<td width="33%" align="center"><img src="photos/17-icon-keycaps-closeup.jpg" width="280" alt="Close-up of the icon keycaps on the covered board"><br><sub>Icon keycaps</sub></td>
<td width="33%" align="center"><img src="photos/18-covered-board-with-icon-caps-angled.jpg" width="280" alt="Angled view of the covered board with the icon keycaps fitted"><br><sub>Covered, angled</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/19-covered-board-icon-caps-angled.jpg" width="280" alt="Angled view of the covered board with the icon keycaps"><br><sub>Covered, angled, icon caps</sub></td>
<td width="33%" align="center"><img src="photos/20-covered-board-front.jpg" width="280" alt="Front-on view of the covered board with the display and the icon keycaps"><br><sub>Covered board, front</sub></td>
<td width="33%" align="center"><img src="photos/21-covered-board-front-detail.jpg" width="280" alt="Front-on view of the covered board from a slightly different angle"><br><sub>Covered board, front, second angle</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/22-covered-board-silkscreen-through-cover.jpg" width="280" alt="The covered board held in the hand, with the LMN 3 silkscreen and the heart artwork visible through the translucent plastic"><br><sub>Silkscreen through the cover</sub></td>
<td width="33%" align="center"><img src="photos/23-covered-board-in-hand.jpg" width="280" alt="The covered board held in the hand, showing the keycaps and the encoder bank"><br><sub>Covered board in hand</sub></td>
<td width="33%" align="center"><img src="photos/25-covered-board-on-the-desk.jpg" width="280" alt="The covered board on the desk next to a keyboard and a single-board computer"><br><sub>Covered board on the desk</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/26-printed-cover-underside.jpg" width="280" alt="Underside of the 3D-printed translucent cover, showing its rubber feet and the mounting holes"><br><sub>The printed cover</sub></td>
<td width="33%" align="center"><img src="photos/27-bare-board-in-hand-with-case.jpg" width="280" alt="The bare blue PCB held in the hand beside the purple case, with the translucent cover and the display already fitted in the case"><br><sub>The bare board and the case</sub></td>
<td width="33%" align="center"><img src="photos/28-board-fitted-in-case.jpg" width="280" alt="The board and its cover fitted in the purple case, with the display powered up"><br><sub>Fitted in the case</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/29-covered-board-in-case.jpg" width="280" alt="The covered board sitting in its purple case, with the USB-C port and a knob visible at the side"><br><sub>Covered board in its case</sub></td>
<td width="33%" align="center"><img src="photos/30-covered-board-in-case-side.jpg" width="280" alt="Side view of the covered board in its case"><br><sub>Covered board in case, side</sub></td>
<td width="33%" align="center"><img src="photos/31-board-wired-in-case.jpg" width="280" alt="The board wired inside the purple case with the display connected"><br><sub>Board wired into the case</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/32-case-interior-detail.jpg" width="280" alt="The case with the board, the cover and the display fitted, wiring visible"><br><sub>Case internals</sub></td>
<td width="33%" align="center"><img src="photos/33-desk-build-setup.jpg" width="280" alt="The board connected to a laptop on the desk during firmware bring-up"><br><sub>Bring-up on the bench</sub></td>
</tr>
</table>
</div>

### Credits and references

- **LMN-3** by [stonepreston](https://github.com/FundamentalFrequency/LMN-3-ECAD) - the open-source design this project redesigns for low-profile switches (CC BY-SA 4.0). My work is the Choc re-layout of the board, the cover and the case design, the assembly and the firmware.
- **[keyswitch-kicad-library](https://github.com/perigoso/keyswitch-kicad-library)** by perigoso - switch footprints used by the reference design.
- The icon artwork in this project's folder (the robot, the hearts and the NES controller) comes from the upstream LMN-3 project and is **not my own work**.
- KiCad footprints and 3D models for the encoders, the Teensy 4.1 and the joystick come from the vendors' own libraries.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
