# Servo bus blocks

Two independent servo bus interfaces, taken from amos (Servo Bus A).
Status: schematic only. No layout yet, and the Molex headers have not been built.

| File | Content |
|---|---|
| `servo_ttl.kicad_sch` | 5 V half-duplex TTL bus |
| `servo_rs485.kicad_sch` | 12 V RS-485 bus |
| `servo.kicad_sch` | Test bench only: wires both blocks to rails and test points so ERC can run |

## Sheet pins

| Pin | TTL block | RS-485 block |
|---|---|---|
| `VIN_5V` / `VIN_12V` | servo power in, 5 V | servo power in, 12 V |
| `VDD_3V3` | logic supply | logic supply |
| `TXD` | in, 3.3 V UART | in, 3.3 V UART |
| `RXD` | out, high-impedance while `TNOW` is high | out, high-impedance while `TNOW` is high |
| `TNOW` | in, high = transmit | in, high = transmit |

GND is global.

## Servo connectors

| Pin | CN201, Molex 22-03-5035 (TTL) | CN301, Molex 22-03-5045 (RS-485) |
|---|---|---|
| 1 | GND | GND |
| 2 | 5 V, switched by the eFuse | 12 V, switched by the eFuse |
| 3 | DATA | A (D+) |
| 4 | | B (D−) |

## Host side

- Hold `TNOW` low when idle. amos does this with a 4.7 kΩ pull-down at the controller.
- Give each block its own UART. Both receivers drive `RXD` while `TNOW` is low, so two blocks on one UART need select logic (amos used a jumper).

## Notes

- Servo power goes through an eFuse: TPS259531 on 5 V (limit set by R202; amos `PARTS.md` gives about 2 A), TPS16630 on 12 V (limit set by R305). Change these resistors for other loads.
- R306 (120 Ω bus termination) is not populated.
- Differences from amos: Molex SPOX headers instead of JST EH, the bus-select jumper and its two pull-ups are gone, generic parts come from `jlc_common`.
- The Molex symbols use KiCad's stock SPOX footprints with `FT Rotation Offset` 180. Check the connector orientation in the JLCPCB placement preview on the first order.
