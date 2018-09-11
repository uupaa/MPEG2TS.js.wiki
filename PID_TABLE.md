``` 
Program Specific Information / Service Information.
    PID === 0x0000 -> `PAT` Program Association Table
    PID === 0x0001 -> `CAT` Conditional Access Table
    PID === 0x0002 ->       Transport Stream Description Table
    PID === 0x0003 ->       IPMP Control Information Table
    PID === 0x0004..0x000F -> Reserved
    PID === 0x0010 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `NIT` として使用
    PID === 0x0011 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `SDT` として使用
    PID === 0x0012 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `EIT` として使用
    PID === 0x0014 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `TOT` として使用
    PID === 0x0024 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `BIT` として使用
              :
    PID === 0x1FFE -> Network_PID or Program_map_PID or elementary_PID.
    PID === 0x1FFF -> Null packet
```