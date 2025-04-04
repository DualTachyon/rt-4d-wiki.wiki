The channel bank contains 1024 entries. Each entry has the following format:

<h1>Header</h1>

| Offset | Analogue | Comments | DMR | Comments
| - | - | - | - | - |
| 0x00 | Modulation | <ol start="0"><li>FM</li><li>AM</li><li>SSB</li></ol> | Flags | 0x01 = Use channel ID |
| 0x01 | Unused | | Unused | |
| 0x02 | 0x01 | Analogue channel | 0x00 | DMR channel |

From offset 0x03 to 0x1F, the data has different meaning depending on whether a channel is analogue or DMR.

<h1>Analogue</h1>

| Offset | Name | Comments |
| - | - | - |
| 0x03 | Bandwidth | <ol start="0"><li>Wide</li><li>Narrow</li> |
| 0x04 .. 0x05 | RX code | Bits [11:0]: Code |
| 0x04 .. 0x05 | RX code type | Bits [15:12]: <ol start="0"><li>OFF</li><li>CTCSS</li><li>DCS N</li><li>DCS I</li></ol> |
| 0x06 .. 0x09 | RX frequency | Frequency divided by 10, little endian |
| 0x0A .. 0x0D | TX frequency | Frequency divided by 10, little endian |
| 0x0E .. 0x0F | TX code type| Bits[11:0]: Code |
| 0x0E .. 0x0F | TX code | Bits[15:12]: <ol start="0"><li>OFF</li><li>CTCSS</li><li>DCS N</li><li>DCS I</li></ol> |
| 0x10 | TX power | <ol start="0"><li>High</li><li>Low</li></ol> |
| 0x11 | TX priority | <ol start="0"><li>Off</li><li>Carrier match</li><li>CTC/DCS match</li></ol> |
| 0x12 | TX timeout | Bottom 5 bits |
| 0x12 | DCS encryption | Top 3 bits: <ol start="0"><li>Standard</li><li>Encrypt 1</li><li>Encrypt 2</li>Encrypt 3</li><li>Mute code</li></ol> |
| 0x13 | Scramble | Bottom 4 bits |
| 0x13 | Tail tone | Bits [6:4]: <ol start="0"><li>Off</li><li>55Hz no shift</li><li>120° shift</li><li>180° shift</li><li>240° shift</li></ol> |
| 0x13 | Scan list | Bit [7]: <ol start="0"><li>Included</li><li>Excluded</li></ol> |
| 0x14 .. 0x17 | Mute code 0 | |
| 0x18 .. 0x1B | Mute code 1 | |
| 0x1C .. 0x1F | Mute code 2 | |
| 0x20 .. 0x2F | Name | |

<h1>DMR</h1>

| Offset | Name | Comments |
| - | - | - |
| 0x00 | Time slot | <ol start="0"><li>TS1</li><li>TS2</li></ol> |
| 0x01 | Color code | |
| 0x02 | Dual Capacity Dual Mode | <ol start="0"><li>Off</li><li>On</li></ol> |
| 0x06 .. 0x09 | RX frequency | Frequency divided by 10, little endian |
| 0x0A .. 0x0D | TX frequency | Frequency divided by 10, little endian |
| 0x0E | Promiscuous mode | <ol start="0"><li>Off</li><li>On</li></ol> |
| 0x0F | Unused | |
| 0x10 | TX power | <ol start="0"><li>High</li><li>Low</li></ol> |
| 0x11 | TX priority | <ol start="0"><li>Impolite</li><li>Carrier match</li><li>CC match</li></ol> |
| 0x12 | Unused | |
| 0x13 | Scan list | Bit [7]: <ol start="0"><li>Included</li><li>Excluded</li></ol> |
| 0x14 | TX timeout | Bottom 5 bits |
| 0x15 | Call alarm | ??? Not used by firmware |
| 0x16 .. 0x17 | RX Group | <ul><li>0 = Off</li><li>Other = group ID</li></ol> |
| 0x18 .. 0x19 | Contact | Index of contact to dial |
| 0x1A .. 0x1B | Key | <ul><li>0 = Off</li><li>Other = key ID</li></ol> |
| 0x1C .. 0x1F | ID | Local ID to use when enabled by offset 0x00 |
| 0x20 .. 0x2F | Name | |
