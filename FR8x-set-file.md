## FR8x set file format (.ST8)

The first three bytes of the file must be EF BB BF. 

This is followed by 4 bytes with unknown significance. On most files this is 00 00 03 28.

It is followed by the XML preamble: a block of XML with document element "roland_fr_set", an inner element SET giving the size (in bytes) of the data block - see below, followed by an index into the data block.

The index consists of a series of XML element where the element type gives the type of data chunk, and three attributes are included: offset (gives the byte offset of the chunk ''from the start of the data block'' (not from the start of the file)), number (gives the number of records) and size (gives the size of ''each record'').

Contents of data blocks are described below. Data blocks are packed bitwise. Numbers are stored and packed MSB-first. Because of the 7-bit packing, most of the ASCII values can't be read with a hex editor.

The blocks present in the file are:

* SC (set common) - also appears in FR-7x files but the FR-8x version is 78 bytes longer
* O_R - same properties as FR-7x - 26 records, probably registers (2 per key)
* OB_R - same properties as fr-7x - 7 records, probably bass registers
* OBC_R - same properties at FR-7x - 8 records, probably orchestra bass registers
* OFB_R - same properties as FR-7x - 8 records, probably free bass registers
* TR - same properties as FR-7x - 16 records which seem to correspond to registers, but there are only 14 registers. In file under test the extra two records are duplicates of the ACCORD and PICCOLO registers. 
* BR - same properties as FR-7x
* BCR - same properties as FR-7x
* ORR - same properties as FR-7x, 26 records, probably registers (2 per key)
* OBR - 7 records, size is 42 on FR-8x but 32 on FR-7x
* OBCR - 8 records, size is 124 on FR-8x but 30 on fr-7x
* OFBR - 8 records, size is 118 on FR-8x but 24 on FR-7x
* ORCH1 - 28 records, new for FR-8x
* ORCH2 - 28 records, new for FR-8x
* SC2 - new for FR-8x, does not always appear (maybe only on sets exported from 2.00 firmware??)

Since the size of the data blocks cannot vary, the preamble should always be the same on all .ST8 files.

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

### OB_R, OBC_R, OFB_R blocks

Seem to have the same structure. Probably Bass, Orchestra Bass, and Free Bass registers.

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
| 7 | 12 | CUSTOM_NAME |
| 7 | 1 | PATCH_CC00 | 
| 7 | 1 | PATCH_CC32 | 
| 7 | 1 | PATCH_PC | 
| 7 | 1 | DYNAMIC_MODE | 
| 7 | 1 | REG_EDITED | 
| 7 | 1 | VTW_PRESET_REF | 
| 7 | 1 | VTW_PRESET_EDITED |
| 7 | 8 | DUMMY |

### TR block

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
| 7 | 8 | REGISTER_NAME |
| 7| 10 | VOICEx_TIMBRE_CC00 | MIDI three part program value for reed sounds.
| 7| 10 | VOICEx_TIMBRE_CC32 |
| 7| 10 | VOICEx_TIMBRE_PC |
| 7| 10 | VOICEx_ON_OFF | 10 values corresponding to reed feet - 1 if the reed is enabled or 0 if it is not. Not clear why there are 10 values when there are only 8 reed feet supported. Order of voices seems to be: bassoon, clarinet, left musette, right musette, piccolo, extra1, extra2, unknowns.
| 7| 10 | VOICEx_CASSOTTO |
| 7| 10 | VOICEx_VOLUME | Volume, excess 64 format
| 7| 1 | ORCHESTRAL_MODE |
| 7| 1 | ORCHESTRAL_TONE_NUM |
| 7| 1 | MUSETTE_DETUNE |
| 7| 1 | REVERB_SEND |
| 7| 1 | CHORUS_SEND |
| 7| 1 | DELAY_SEND | 
| 7| 1 | BELLOW_PITCH_DETUNE | 
| 7| 1 | OCTAVE | 
| 7| 1 | VALVE_NOISE_ON_OFF |
| 7| 1 | VALVE_NOISE_VOLUME |
| 7| 1 | VALVE_NOISE_CC00 |
| 7| 1 | VALVE_NOISE_CC32 |
| 7| 1 | VALVE_NOISE_PC |
| 7| 1 | LNK_BASS_R |
| 7| 1 | LNK_ORCH_BASS_R |
| 7| 1 | LNK_ORCH_CHORD_FB_R | 
| 7| 1 | AFTERTOUCH_PITCH_DOWN |
| 7| 1 | NOTE_TX_FILTER |
| 7| 1 | NOTE_ON_VELOCITY |
| 7| 1 | MIDI_OCTAVE |
| 4+8 | 2 | MIDI_CC0 |
| 4+8 | 2 | MIDI_CC32 |
| 4+8 | 2 | MIDI_PC |
| 4+8 | 2 | MIDI_AFTERT |
| 4+8 | 2 | MIDI_VOLUME |
| 4+8 | 2 | MIDI_PANPOT | 
| 4+8 | 2 | MIDI_REVERB | 
| 4+8 | 2 | MIDI_CHORUS |
| 7| 1 | MIDI_BELLOW |
| 7| 1 | EDITED |
| 244| 1 | UNKNOWN | This definitely contains some extra data on FR-8x.


### BR block

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
|7 | 13 | REGISTER_NAME |
|7 | 10 | VOICEx_TIMBRE_CC00 | MIDI three part program value for reed sounds.
|7 | 10 | VOICEx_TIMBRE_CC32 | The accordion will allow non-reed sounds in these slots, but accordion sounds may not play properly at the same time as others.
|7 | 10 | VOICEx_TIMBRE_PC |
|7 | 10 | VOICEx_ON_OFF | 10 values corresponding to reed feet - 1 if the reed is enabled or 0 if it is not. Not clear why there are 10 values when there are only 8 reed feet supported. Order of voices seems to be: bassoon, clarinet, left musette, right musette, piccolo, extra1, extra2, unknowns.
|7 | 10 | VOICEx_VOLUME | Volume, excess 64 format
| |1| KEYRANGE_16 | 0-3 
| |1| KEYRANGE_8 | 0-3
| |1| ACTIVE_BASS_STATE | 0-1
| |1| NOTE_TX_FILTER | 0-1
| |1| NOTE_ON_VELOCITY |
| |1| MIDI_OCTAVE | Excess 4
|4+8 |3| DRUMKIT_NOTE_NUMB |
|4+8 |3| DRUMKIT_NOTE_VOL |
|4+8 |1| MIDI_CC0 |
|4+8 |1| MIDI_CC32 |
|4+8 |1| MIDI_PC |
|4+8 |1| MIDI_VOLUME |
|4+8 |1| MIDI_PANPOT |
|4+8 |1| MIDI_REVERB |
|4+8 |1| MIDI_CHORUS |
|4+8 |1| MIDI_BELLOW |
|1 |1| EDITED |
|1/5/7? |9| DUMMY |


## MIDI instrument values

All CC32-CC00-PC value are MIDI instrument settings, these should be from a common set?

| CC32 Value | CC00 Value | PC Value | Desc |
| ---- | ---- | ---- | ---- |
| 0 | 0 | 0 | Jazz Bassoon |
| 0 | 0 | 2 | I-Folk Bassoon |
| 0 | 0 | 4 | D-Folk Bassoon |
| 0 | 0 | 14 | Concerto Bassoon |
| 0 | 0 | 16 | Classic Bassoon |
| 0 | 0 | 17 | F-Jazz Bassoon |
| 0 | 0 | 18 | Bayan Bassoon |
| 0 | 0 | 19 | I-Scala Bassoon |
| 0 | 0 | 68 | O_R Mute Harmonica |
| 0 | 0 | 71 | O_R Nylon/Steel Guitar |
| 0 | 0 | 77 | O_R Vibrophone |
| 0 | 0 | 81 | O_R Scat Voice |
| 0 | 0 | 88 | O_R Electric Piano |
| 0 | 0 | 93 | O_R String |
| 0 | 0 | 100 | O_BR Picked Bass |
| 0 | 0 | 103 | O_BR Contrabass |
| 0 | 0 | 106 | O_R Pizzicato Violin |
| 0 | 0 | 107 | O_R Pan Flute |
| 0 | 0 | 108 | O_R Zampogna? |
| 0 | 0 | 109 | O_R Highland |
| 0 | 0 | 114 | O_R AC Piano |
| 0 | 0 | 115 | O_R Harmonica |
| 0 | 0 | 116 | O_R Acoustic Guitar |
| 0 | 0 | 117 | O_R Mandolin |
| 0 | 0 | 118 | O_R Violin |
| 0 | 0 | 120 | O_R Trumpet |
| 0 | 0 | 122 | O_R Alto Sax |
| 0 | 0 | 123 | O_R Tenor Sax |
| 0 | 0 | 124 | O_R Oboe |
| 0 | 0 | 125 | O_R Clarinet |
| 0 | 0 | 126 | O_R Flute |
| 0 | 1 | 17 | O_BR Fingered |
| 0 | 1 | 18 | O_BR PolkaBass |
| 0 | 1 | 44 | O_BR FolkTuba1 |
| 0 | 1 | 90 | O_BR AcBass 88 |
| 1 | 0 | 0 | Jazz Clarinet |
| 1 | 0 | 2 | I-Folk Clarinet |
| 1 | 0 | 4 | D-Folk Clarinet |
| 1 | 0 | 14 | Concerto Clarinet |
| 1 | 0 | 16 | Classic Clarinet |
| 1 | 0 | 17 | F-Jazz Clarinet |
| 1 | 0 | 18 | Bayan Clarinet |
| 1 | 0 | 19 | I-Scala Clarinet |
| 2 | 0 | 0 | Jazz Left Musette |
| 2 | 0 | 2 | I-Folk Left Musette |
| 2 | 0 | 4 | D-Folk Left Musette |
| 2 | 0 | 14 | Concerto Left Musette |
| 2 | 0 | 16 | Classic Left Musette |
| 2 | 0 | 17 | F-Jazz Left Musette |
| 2 | 0 | 18 | Bayan Left Musette |
| 2 | 0 | 19 | I-Scala Left Musette |
| 3| 0| 0 | Jazz Right Musette |
| 3| 0| 2 | I-Folk Right Musette |
| 3|0 | 4 | D-Folk Right Musette |
| 3 | 0 | 14 | Concerto Right Musette |
| 3 | 0 | 16 | Classic Right Musette |
| 3 | 0 | 17 | F-Jazz Right Musette |
| 3 | 0 | 18 | Bayan Right Musette |
| 3 | 0 | 19 | I-Scala Right Musette |
| 4 | 0 | 0 | Jazz Piccolo |
| 4 | 0 | 2 | I-Folk Piccolo |
|4 | 0 | 4 | D-Folk Piccolo |
| 4 | 0 | 14 | Concerto Piccolo |
| 4 | 0 | 16 | Classic Piccolo |
| 4 | 0 | 17 | F-Jazz Piccolo |
| 4 | 0 | 18 | Bayan Piccolo |
| 4 | 0 | 19 | I-Scala Piccolo |
| 5 | 0 | 17 | F-Jazz Extra1 |
| 6 | 0 | 17 | F-Jazz Extra2 |
| 18 | 0 | 0 | Jazz Valve Noise |
| 18 | 0 | 4 | D-Folk Valve Noise |
| 18 | 0 | 14 | F-Jazz, Concerto, I-Scala Valve Noise |
| 18 | 0 | 16 | Classic Valve Noise |
| 80 | 1 | 33 | Dallape Centenary Bassoon |
| 80 | 1 | 34 | Dallape Centenary Clarinet |
| 80 | 1 | 35 | Dallape Centenary Left Musette |
| 80 | 1 | 36 | Dallape Centenary Right Musette | 
| 80 | 1 | 37 | Dallape Centenary Piccolo |
| 80 | 1 | 65 | Dallape Liturgi2 Bassoon |
| 80 | 1 | 66 | Dallape Liturgi2 Clarinet |
| 80 | 1 | 67 | Dallape Liturgi2 Left Musette |
| 80 | 1 | 68 | Dallape Liturgi2 Right Musette |
| 80 | 1 | 69 | Dallape Liturgi2 Piccolo |
| 80 | 1 | 97 | Dallape Liturgi2 BASS32 Bassoon |
| 80 | 1 | 115 | Dallape Valve Noise |
| 80 | 2 | 65 | Dallape Organtone Bassoon | 
| 80 | 2 | 66 | Dallape Organtone Clarinet | 
| 80 | 2 | 67 | Dallape Organtone Left Musette |
| 80 | 2 | 68 | Dallape Organtone Right Musette | 
| 80 | 2 | 69 | Dallape Organtone Piccolo |
| 110 | 0 | 0 | Organ (used for multiple O_Rs, varying value in dummy?) |
| 110 | 2 | 0 | OB_R Fretless |
| 127 | 127 | 14 | Unknown voice used in unassigned reed feet |
| 127 | 127 | 127 | Unknown voice used in usassigned reed feet |

