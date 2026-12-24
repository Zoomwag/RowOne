# RowOne electronics

[RowOne](../README.md) / Electronics

Open [RowOne.kicad_pro](RowOne.kicad_pro) in **KiCad 10**. Keep the two library tables, the `JLCImport` files and the [supporting libraries](lib) beside the project. The [one-page schematic](RowOne-schematic.pdf) is also available without KiCad.

[![KiCad render of RowOne showing the top side of the board](../images/pcb/board.png)](../images/pcb/board.png)

## Board map

| Reference | Part | Role |
| --- | --- | --- |
| U1 | ESP32-S3-WROOM-1 | Main controller |
| U2, J4 | MAX-M10S and U.FL connector | Satellite positioning and antenna connection |
| IC1 | BMI270 | Motion sensing |
| U3, IC2 | BQ24074RGT and TPS63001DRCR | Battery charging and voltage regulation |
| J1, J2 | JST PH and USB-C | Battery connection and USB |
| J3 | 21-pin display connector | Midas MDTR0420A-SPI display interface |
| SW3, SW4, SW7 | M22K095111F5 | Three top keys |
| SW5 | ED08902M-SP13_5S6_5-C10-20G | Rotary encoder with push switch |
| SW10 | K3-1391B-51 | Sliding power control beside USB-C |

The [layout](RowOne.kicad_pcb) has four copper layers and specifies a 1.6 mm board thickness. The [board-only STEP](../enclosure/cad/RowOne-board-outline.step) comes from the KiCad layout and excludes components.

## Fabrication snapshot

> **Prototype.** Check the [open issues](#before-ordering) before ordering. Regenerate the fabrication files after changes.

| File | Contents |
| --- | --- |
| [RowOne.zip](production/RowOne.zip) | Original Gerber layers, edge cuts, PTH and NPTH drill files and drill maps |
| [bom.csv](production/bom.csv) | 37 lines covering 66 placements. 28 lines have no LCSC code. |
| [positions.csv](production/positions.csv) | Component centres, rotations and side |
| [designators.csv](production/designators.csv) | Reference list from the fabrication toolkit |
| [netlist.ipc](production/netlist.ipc) | IPC netlist |
| [Fabrication toolkit settings](fabrication-toolkit-options.json) | Project export preferences |

The BOM covers the PCB. The battery, display panel, printed parts, sheet materials and mounting hardware are separate. In particular, J3 is the **connector** for the display.

## Libraries and 3D models

- [fp-lib-table](fp-lib-table) and [sym-lib-table](sym-lib-table) use the project directory variable `${KIPRJMOD}`. The two footprint nicknames `jlc` and `JLCImport` refer to different sets of parts.
- [JLCImport.pretty](JLCImport.pretty), [JLCImport.kicad_sym](JLCImport.kicad_sym) and [JLCImport.3dshapes](JLCImport.3dshapes) are the original project libraries. [lib](lib) contains the extra footprints, symbols and models referenced from the design computer.
- Install KiCad's standard symbols, footprints and 3D libraries. The PCB also contains embedded models. The installed model set used for this export lacked three standard STEP references for U3, J1 and J2. The custom J1 and J2 shapes are included. Some components may appear as pads only in the 3D view.
- Preserve the placed footprint assignments when updating symbols. The source TPS63001DRCR symbol has a different default footprint from the one assigned to IC2. Review IC2 before replacing either part.

Use the PCB pads and the actual purchased parts to check connector positions, switch travel and cable routing. The render is a visual reference.

## Before ordering

KiCad 10 flagged 12 board errors, 13 schematic errors and 8 warnings about differences between the board and schematic. Review these items before manufacturing.

- **IC2 exposed pad.** The schematic connects EP1 to ground. KiCad could not match EP1 to a footprint pad. Check pad numbering and the ground connection.
- **U1 drill size.** Twelve holes on pad 41 measure 0.20 mm. The project minimum is 0.30 mm. Check the footprint and your fabricator's limits.
- **Power and unused pins.** Check power to U3 pin 13 and U1 pins 1 and 2. Confirm that the ten unconnected U1 pins are intentional.
- **Board layout.** Review silkscreen clearances, duplicate footprints and the U1 library mismatch. Run the electrical and design rule checks again after editing.
