# Power converter blocks

Five buck converters taken from amos. Status: schematic only, no layout yet.

Files are named `power_<input>_to_<output>[_<load>].kicad_sch`, so a version for another input voltage gets its own file next to these.

| File | Converter | Input pin | Output pin | Load in amos |
|---|---|---|---|---|
| `power_19v_to_12v_servo.kicad_sch` | LM5146 controller, two CSD18532Q5B, 4.7 µH | `VIN_19V` | `VOUT_12V` | servo power, 10 to 20 A |
| `power_19v_to_5v_servo.kicad_sch` | LM5146 controller, two CSD18532Q5B, 3.3 µH | `VIN_19V` | `VOUT_5V` | servo power, 5 to 10 A |
| `power_19v_to_5v_usb.kicad_sch` | TPS54560, 7.2 µH | `VIN_19V` | `VOUT_5V` | USB power, 5 A |
| `power_5v_to_3v3.kicad_sch` | TLV62569 (2 A converter), 2.2 µH | `VIN_5V` | `VOUT_3V3` | logic supply |
| `power_5v_to_1v1.kicad_sch` | TLV62569 (2 A converter), 2.2 µH | `VIN_5V` | `VOUT_1V1` | USB hub core |

`power.kicad_sch` is the test bench only. It wires the blocks as amos does: 19 V into the three large converters, and the USB 5 V output into the two small ones.

The load figures are the ones in the amos README. GND is global.

## Notes

- Every block has a test point on its output. All but the 1.1 V block also have an indicator LED there.
- LM5146 blocks: the solder jumper (JP201 / JP301) ties SYNCIN to GND as delivered; the other position ties it to VCC.
- Not populated, as in amos: the snubbers (C208 and R212 on 12 V, C309 and R312 on 5 V servo) and the enable divider on the USB converter (R401, R402).
- Difference from amos: the 470 µF output capacitors use the library's polarised symbol with KiCad's `CP_Elec` footprint. amos drew them as plain capacitors with the imported footprint.
