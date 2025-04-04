The group bank contains 256 entries. Each entry has the following format:

| Offset | Name | Comments |
| - | - | - |
| 0x00 | Unused | |
| 0x01 | In Use | <ul><li>0 = group in use></li><li>Others = invalid/not used</li></ol> |
| 0x02 .. 0x0F | Name | |
| 0x10 .. 0x2F | ID list | Array of 16 indices into the contacts bank. Use 0xFFFF for no ID |
