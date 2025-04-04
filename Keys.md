The key bank contains 256 entries. Each entry has the following format:

| Offset | Name | Comments |
| - | - | - |
| 0x00 | Unused | |
| 0x01 | Type | <ol start="0"><li>ARC</li><li>AES 128</li><li>AES 256</li></ol> |
| 0x02 .. 0x0F | Name | |
| 0x10 .. 0x1F | Key| Key data |
