## FR8x set file format

The file opens with 4 bytes with unknown significance.

It is followed by the XML preamble: a block of XML with document element "roland_fr_set", an inner element SET giving the size (in bytes) of the data block - see below, followed by an index into the data block.

The index consists of a series of XML element where the element type gives the type of data chunk, and three attributes are included: offset (gives the byte offset of the chunk ''from the start of the data block'' (not from the start of the file)), number (gives the number of records) and size (gives the size of ''each record'').

Contents of data blocks are described below. Data blocks are packed bitwise. Numbers are stored and packed MSB-first. Because of the 7-bit packing, most of the ASCII values can't be read with a hex editor.

The blocks present in the file are:

* SC (set common) - also appears in FR-7x files but the FR-8x version is 78 bytes longer
* O_R - same properties as FR-7x - 26 records, probably registers (2 per key)
* OB_R - same properties as fr-7x - 7 records, probably bass registers
* OBC_R - same properties at FR-7x - 8 records, probably bass registers
* OFB_R - same properties as FR-7x - 8 records
* TR - same properties as FR-7x - 16 records, probably registers
* BR - same properties as FR-7x
* BCR - same properties as FR-7x
* ORR - same properties as FR-7x, 26 records, probably registers (2 per key)
* OBR - 7 records, size is 42 on FR-8x but 32 on FR-7x
* OBCR - 8 records, size is 124 on FR-8x but 30 on fr-7x
* OFBR - 8 records, size is 118 on FR-8x but 24 on FR-7x
* ORCH1 - 28 records, new for FR-8x
* ORCH2 - 28 records, new for FR-8x
* SC2 - new for FR-8x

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
| 7 | 1 | REV_TIME |
| 7 | 1 | REV_DELAY |
| 7 | 1 | REV_PREDELAY |
| 7 | 1 | REV_LEVEL |
| 7 | 1 | REV_SELECTED |
| 7 | 1 | CHO_PRELPF |
| 7 | 1 | CHO_FEEDBACK |
| 7 | 1 | CHO_DELAY |
| 7 | 1 | CHO_RATE |
| 7 | 1 | CHO_DEPTH |
| 7 | 1 | CHO_SENDREV |
| 7 | 1 | CHO_SENDDELAY |
| 7 | 1 | CHO_LEVEL |
| 7 | 1 | CHO_SELECTED |
| 7 | 1 | DLY_PRELPF |
| 7 | 1 | DLY_TIMECENTER |
| 7 | 1 | DLY_TIMERATIOLEFT |
| 7 | 1 | DLY_TIMERATIORIGHT |
| 7 | 1 | DLY_LEVELCENTER |
| 7 | 1 | DLY_LEVELLEFT |
| 7 | 1 | DLY_LEVELRIGHT |
| 7 | 1 | DLY_FEEDBACK |
| 7 | 1 | DLY_SENDREVERB |
| 7 | 1 | DLY_LEVEL |
| 7 | 1 | DLY_SELECTED |
| 7 | 1 | MSTRBAR_RCL_REG |
| 7 | 1 | IDX_ICON |
| 7 | 1 | BASSOON | 0-1 ?
| 7 | 1 | EDITED | 0-1 ?
| 15 | 1 | DUMMY | 

### O_R Block

FR-8x has the same size and structure as the FR-7x?

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
| 7 | 12 | CUSTOM_NAME |
| 7 | 1 | PATCH_CC00 |
| 7 | 1 | PATCH_CC32 | 
| 7 | 1 | PATCH_PC | 
| 7 | 1 | PATCH_1_CC00 | 
| 7 | 1 | PATCH_1_CC32 | 
| 7 | 1 | PATCH_1_PC |
| 7 | 1 | PATCH_1_VOLUME | 
| 7 | 1 | PATCH_1_OCTAVE | 
| 7 | 1 | DYNAMIC_MODE | 
| 7 | 1 | REG_EDITED | 
| 7 | 1 | VTW_PRESET_REF | 
| 7 | 1 | VTW_PRESET_EDITED |
| 7 | 8 | DUMMY |

