## Table 2-3 – PID table

T-REC-H.222 (P.20) 

| Value | Description |
|-------|-------------|
| 0x0000 | Program Association Table |
| 0x0001 | Conditional Access Table |
| 0x0002 | Transport Stream Description Table |
| 0x0003 | IPMP Control Information Table |
| 0x0004-0x000F | Reserved |
| 0x0010 ... 0x1FFE | May be assigned as network_PID, Program_map_PID, elementary_PID, or for other purposes |
| 0x1FFF | Null packet |

NOTE – The transport packets with PID values 0x0000, 0x0001, and 0x0010-0x1FFE are allowed to carry a PCR.
