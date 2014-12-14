## FR8x set file format

File 

### SC (Set Common) block

This is based on the FR7x set file format. The FR8x SC block is substantially longer so has some unknown fields, and some may have been moved.

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
| 7 | 4 | CREATOR | 4 ASCII-coded chars, seems to be "FR-7" on default sets |
| 7 | 4 | TYPE | 4 ASCII-coded chars, seems to be "FR7X" (even on FR-8X sets!) |
| 7 | 4 | VER | 4 ASCII-coded chars, 4-digit number expressed as a string |
| 7 | 4 | NUM | 4 ASCII-coded chars, seems to be all spaces on given sets |
| 7 | 8 | NAME | 8 ASCII-coded chars |
| 7 | 1 | REV_CHARACTER | |
| 7 | 1 | REV_PRELPF | |
| | | REV_TIME |
| | | REV_DELAY |
| | | REV_PREDELAY |
| | | REV_LEVEL |
| | | REV_SELECTED |
| | | CHO_PRELPF |
| | | CHO_FEEDBACK |
| | | CHO_DELAY |
| | | CHO_RATE |
| | | CHO_DEPTH |
| | | CHO_SENDREV |
| | | CHO_SENDDELAY |
| | | CHO_LEVEL |
| | | CHO_SELECTED |
| | | DLY_PRELPF |
| | | DLY_TIMECENTER |
| | | DLY_TIMERATIOLEFT |
| | | DLY_TIMERATIORIGHT |
| | | DLY_LEVELCENTER |
| | | DLY_LEVELLEFT |
| | | DLY_LEVELRIGHT |
| | | DLY_FEEDBACK |
| | | DLY_SENDREVERB |
| | | DLY_LEVEL |
| | | DLY_SELECTED |
| | | MSTRBAR_RCL_REG |
| | | IDX_ICON |
| | | BASSOON | 
| | | EDITED |
| | | DUMMY | 


