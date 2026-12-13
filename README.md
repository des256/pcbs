# PCBs

Making electronics as well

## Prerequisites

KiCad 10.0
install plugin: impart GUI for KiCad
install plugin: Fabrication Toolkit
install plugin: wDark Theme
install repository: CD_FER's KiCad repository (https://raw.githubusercontent.com/CDFER/cd_fer-kicad-repository/main/repository.json)
install plugin: JLCPCB: KiCad Library

## Library setup (once per machine)

All projects, at any folder depth, take their parts from `library/` through one KiCad path variable.

1. Preferences → Configure Paths: add `PCBS_LIBRARY` = `<this repo>/library`
2. Preferences → Manage Symbol Libraries → Global:
   - `easyeda2kicad` = `${PCBS_LIBRARY}/easyeda2kicad.kicad_sym`
   - `jlc_common` = `${PCBS_LIBRARY}/jlc_common.kicad_sym`
3. Preferences → Manage Footprint Libraries → Global:
   - `easyeda2kicad` = `${PCBS_LIBRARY}/easyeda2kicad.pretty`

## Library conventions

- `easyeda2kicad`: parts imported from LCSC with easyeda2kicad (ICs, connectors, some ferrite beads).
- `jlc_common`: generic parts (resistors, capacitors, inductors, LEDs, fuses, TVS, crystals, jumpers). One symbol per LCSC part, named `<kind>_<package>_<value>`, with value, footprint and part number already filled in. Place these, not the stock `Device:` symbols.
- Power inductors are placed from `jlc_common` (`L_*`). These symbols use the imported footprint; the imported inductor symbols in `easyeda2kicad` are not used.
- The symbols `R`, `C`, `CP`, `L`, `LED`, `Fuse`, `FerriteBead`, `D_Schottky`, `D_TVS`, `Jumper_*` in `jlc_common` are drawing bases only. To add a part: Symbol Editor → new symbol derived from the base → set Value, Footprint and `LCSC Part`.
- The LCSC number always goes in the field `LCSC Part`.
- 3D model paths in footprints use `${PCBS_LIBRARY}/easyeda2kicad.3dshapes/...`; fix them after each easyeda2kicad import.
- When the imported footprint is wrong and a KiCad stock footprint fits, point the symbol at the stock footprint and set the field `FT Rotation Offset` if its zero orientation differs (example: the Molex SPOX headers `22035035` and `22035045`).

## Subassemblies

`subassemblies/<name>/` holds reusable circuit blocks. Each folder is a small KiCad project: the root sheet is a test bench so ERC can run, the other `.kicad_sch` files are the blocks. Each folder's README lists the sheet pins.

To use a block in a board: copy its `.kicad_sch` file into the board project, add a hierarchical sheet that points to the copy, wire the sheet pins, then annotate. Power enters through sheet pins; only GND is global.
