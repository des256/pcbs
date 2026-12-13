# USB3 blocks

Three blocks taken from amos: a Type-A downstream port, the Type-C upstream port and the hub.
Status: schematic only, no layout yet. The circuits are unchanged from amos.

| File | Content |
|---|---|
| `usb3_type_a.kicad_sch` | Type-A downstream port: connector, ESD protection, VBUS switch with current limit |
| `usb3_type_c_upstream.kicad_sch` | Type-C upstream port (device side, goes to the host computer): connector, orientation mux, ESD protection |
| `usb3_hub.kicad_sch` | TUSB8041 hub: three USB 3 downstream ports, one USB 2 only |
| `usb3.kicad_sch` | Test bench only: hub with the Type-C upstream port and one Type-A port on DN1 |

Signal names are the hub's point of view and go straight across: `DN1_SSTX_P` to `SSTX_P`, `DN1_SSRX_P` to `SSRX_P`, and so on. There is no TX/RX swap between blocks.

GND is global. Power conversion is not part of these blocks.

## Type-A port

| Pin | Direction | Function |
|---|---|---|
| `VIN_5V` | in | USB power, switched to the connector by the TPS2553 |
| `VDD_3V3` | in | pull-up for `OVERCUR_N` |
| `SSTX_P`, `SSTX_N` | in | SuperSpeed pair towards the connector (100 nF coupling capacitors are in the block) |
| `SSRX_P`, `SSRX_N` | out | SuperSpeed pair from the connector |
| `DP`, `DM` | bidirectional | USB 2 pair |
| `PWRCTL` | in | high switches VBUS on |
| `OVERCUR_N` | out | low on overcurrent, open drain with 10 kΩ pull-up |

The current limit is set by R202 (15 kΩ).
For more ports, place this sheet once per port.

## Type-C upstream port

| Pin | Direction | Function |
|---|---|---|
| `VIN_5V` | in | 5 V supply of the HD3SS3220 |
| `VDD_3V3` | in | 3.3 V supply of the HD3SS3220 |
| `SSTX_P`, `SSTX_N` | in | SuperSpeed pair towards the host (100 nF coupling capacitors are in the block) |
| `SSRX_P`, `SSRX_N` | out | SuperSpeed pair from the host |
| `DP`, `DM` | bidirectional | USB 2 pair |
| `VBUS` | out | VBUS from the cable, for the hub's `UP_VBUS` |

This is not a downstream port: it has no VBUS switch, so no `OVERCUR_N` or `PWRCTL`. amos has no Type-C downstream port.
TP301 shows the plug orientation (DIR).

## Hub

| Pin | Direction | Function |
|---|---|---|
| `VDD_3V3` | in | 3.3 V supply |
| `VDD_1V1` | in | 1.1 V core supply, filtered in the block (FB401) |
| `UP_SSTX_P/N`, `UP_SSRX_P/N`, `UP_DP`, `UP_DM` | | upstream port |
| `UP_VBUS` | in | upstream VBUS, divided down in the block for detection |
| `DNn_SSTX_P/N`, `DNn_SSRX_P/N`, `DNn_DP`, `DNn_DM` | | downstream ports n = 1 to 3 |
| `DNn_PWRCTL` | out | power enable for port n |
| `DNn_OVERCUR_N` | in | overcurrent from port n, 10 kΩ pull-up in the block |
| `DN4_DP`, `DN4_DM` | bidirectional | downstream port 4, USB 2 only |

Port 4 is for a USB 2 device on the board (amos: the servo bus controller). Its SuperSpeed, `PWRCTL` and `OVERCUR` pins are left open on the chip.
On an unused downstream port, put no-connect flags on its sheet pins, as the test bench does for ports 2 to 4.
