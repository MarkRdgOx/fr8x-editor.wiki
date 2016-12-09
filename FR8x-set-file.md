## FR8X set file format (.ST8)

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

Since the size of the data blocks cannot vary, the preamble should always be the same on all .ST8 files. This is now stored in fr8x-data/standard.preamble and just copied when a set file is saved.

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
| 7 | 1 | DUMMY-FR7X |  
| 7 | 2 | CHIN_SWITCH_1 |  
| 7 | 2 | CHIN_SWITCH_2 |  
| 7 | 2 | CHIN_SWITCH_3 |
| 7 | 1 | TRBL_KBD_ZONE_SPLIT |
| 7 | 2 | TRBL_ACC_L_LIMIT |
| 7 | 2 | TRBL_ACC_H_LIMIT |
| 7 | 2 | TRBL_OR1_L_LIMIT |
| 7 | 2 | TRBL_OR1_H_LIMIT |
| 7 | 2 | TRBL_OR2_L_LIMIT |
| 7 | 2 | TRBL_OR2_H_LIMIT |
| 7 | 2 | TRBL_ORG_L_LIMIT |
| 7 | 2 | TRBL_ORG_H_LIMIT |
| 7 | 2 | TRBL_DRUM_L_LIMIT |
| 7 | 2 | TRBL_DRUM_H_LIMIT |
| 7 | 2 | TRBL_DRUM_SHIFT |
| 7 | 1 | TRBL_DRUM_MODE |
| 7 | 1 | DRUM_SET_SELECTED |
| 7 | 1 | DRUM_SET_LEVEL |
| 7 | 1 | DRUM_SET_PANPOT |
| 7 | 1 | DRUM_SET_ASSIGNMENT |
| 7 | 2 | DRUM_BASS_NOTE_ON_NUM1 |
| 7 | 2 | DRUM_BASS_VOL_ON_NUM1 |
| 7 | 2 | DRUM_BASS_NOTE_ON_NUM2 |
| 7 | 2 | DRUM_BASS_VOL_ON_NUM2 |
| 7 | 2 | DRUM_BASS_NOTE_ON_NUM3 |
| 7 | 2 | DRUM_BASS_VOL_ON_NUM3 |
| 7 | 2 | DRUM_BASS_NOTE_OFF_NUM1 |
| 7 | 2 | DRUM_BASS_VOL_OFF_NUM1 |
| 7 | 2 | DRUM_BASS_NOTE_OFF_NUM2 |
| 7 | 2 | DRUM_BASS_VOL_OFF_NUM2 |
| 7 | 2 | DRUM_BASS_NOTE_OFF_NUM3 |
| 7 | 2 | DRUM_BASS_VOL_OFF_NUM3 |
| 7 | 2 | DRUM_CHORD_NOTE_ON_NUM1 |
| 7 | 2 | DRUM_CHORD_VOL_ON_NUM1 |
| 7 | 2 | DRUM_CHORD_NOTE_ON_NUM2 |
| 7 | 2 | DRUM_CHORD_VOL_ON_NUM2 |
| 7 | 2 | DRUM_CHORD_NOTE_ON_NUM3 |
| 7 | 2 | DRUM_CHORD_VOL_ON_NUM3 |
| 7 | 2 | DRUM_CHORD_NOTE_OFF_NUM1 |
| 7 | 2 | DRUM_CHORD_VOL_OFF_NUM1 |
| 7 | 2 | DRUM_CHORD_NOTE_OFF_NUM2 |
| 7 | 2 | DRUM_CHORD_VOL_OFF_NUM2 |
| 7 | 2 | DRUM_CHORD_NOTE_OFF_NUM3 |
| 7 | 2 | DRUM_CHORD_VOL_OFF_NUM3 |
| 7 | 1 | DRUM_REVERB_SEND |
| 7 | 1 | DRUM_CHORUS_SEND |
| 7 | 1 | DRUM_DELAY_SEND |
| 7 | 1 | DRUM_DYNAMIC_TOUCH |
| 7 | 1 | DRUM_MIDI_TX_BASS |
| 7 | 1 | DRUM_MIDI_TX_CHORD |
| 7 | 1 | DRUM_MIDI_TX_TREBLE |
| 7 | 2 | UP_KBD_MODE_LEFT |
| 7 | 1 | UP_PART_SELECT_LEFT |
| 7 | 2 | UP_KBD_MODE_RIGHT |
| 7 | 1 | UP_PART_SELECT_RIGHT |
| 7 | 2 | UP_TREBLE_REGISTER |
| 7 | 2 | UP_ORCH1_REGISTER |
| 7 | 2 | UP_ORCH2_REGISTER |
| 7 | 2 | UP_VTW_REGSITER |
| 7 | 2 | UP_BASS_REGISTER |
| 7 | 2 | UP_ORCH_BASS_REGISTER |
| 7 | 2 | UP_ORCH_CHORD_REGISTER |
| 7 | 2 | UP_ORCH_FBASS_REGISTER |
| 7 | 20 | USR_PRG_NAME |
| 7 | 1 | DRUM_ON_OFF |
| 7 | 1 | DRUM_TB_DYNAMIC_TOUCH |
| 7 | 2 | UP_TREBLE_MODE |
| 7 | 1 | DUMMY |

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
| 7 | 74 | UNKNOWN |
| 2 | 1 | Padding? |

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
| 7 | 56/63 | Unknown (56 on OB_R, 63 on others) |
| 2/3 | 1 | Padding? (2 on OB_R, 3 on others) |

### TR (Treble Register) block

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
| 7 | 8 | REGISTER_NAME |
| 7| 10 | VOICEx_TIMBRE_CC00 | MIDI three part program value for reed sounds.
| 7| 10 | VOICEx_TIMBRE_CC32 | Non-reed sounds can be entered here. If entered, they will work, but if edited on the accordion they will revert to reed sounds.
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
| 7| 1 | REED_COMBINATION_TYPE |
| 7| 7 | DUMMY |
| 7| 1 | DUMMY_FR7X |
| 7| 2 | RELEASE_TIME |
| 7| 10 | VOICEx_OCTAVE |
| 7| 128 | CUSTOM_MUS_VAL |
| 7| 1 | MUSETTE_NUM |
| 7| 2 | MUSETTE_PERC |
| 7| 1 | MFX_MIN |
| 7| 1 | MFX_MACRO |
| 7| 1 | MFX_SW |
| 7| 1 | MFX_TYPE |
| 7| 1 | MFX_DRY_SEND |
| 7| 1 | MFX_CHO_SEND |
| 7| 1 | MFX_REV_SEND |
| 7| 1 | MFX_DELY_SEND |
| 7| 1 | MFX_CTRL1_SRC |
| 7| 1 | MFX_CTRL1_SEND |
| 7| 1 | MFX_CTRL2_SRC |
| 7| 1 | MFX_CTRL2_SEND |
| 7| 1 | MFX_CTRL3_SRC |
| 7| 1 | MFX_CTRL3_SEND |
| 7| 1 | MFX_CTRL4_SRC |
| 7| 1 | MFX_CTRL4_SEND |
| 7| 1 | MFX_SUB |
| 7| 4 | MFX_CTRL_ASGNx |
| 7| 32x4 | MFX_PRMx |
| 7| 4 | MFX_DUMMY |
| 7| 1 | BASE_PART_SELECT |
| 7| 1 | TREBLE_PAR_SELECT |
| 7| 1 | DUMMY |


### BR (Bass Register) block

| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
|7 | 13 | REGISTER_NAME |
|7 | 10 | VOICEx_TIMBRE_CC00 | MIDI three part program value for reed sounds.
|7 | 10 | VOICEx_TIMBRE_CC32 | The accordion will allow non-reed sounds in these slots, but accordion sounds may not play properly at the same time as others.
|7 | 10 | VOICEx_TIMBRE_PC |
|7 | 10 | VOICEx_ON_OFF | 10 values corresponding to reed feet - 1 if the reed is enabled or 0 if it is not. Not clear why there are 10 values when there are only 8 reed feet supported. Order of voices seems to be: bassoon, clarinet, left musette, right musette, piccolo, extra1, extra2, unknowns.
|7 | 10 | VOICEx_VOLUME | Volume, excess 64 format
|7 |1| KEYRANGE_16 | 0-3 
|7 |1| KEYRANGE_8 | 0-3
|7 |1| ACTIVE_BASS_STATE | 0-1
|7 |1| NOTE_TX_FILTER | 0-1
|7 |1| NOTE_ON_VELOCITY |
|7 |1| MIDI_OCTAVE | Excess 4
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

### BCR (Bass Chord Register?) block
| Item part length (bits) | Item part count | Field Name | Notes |
| --- | --- | --- | --- |
|7 |13| REGISTER_NAME |
|7 |10 | VOICE_TIMBRE_CC00 |
|7 |10 | VOICE_TIMBRE_CC32 |
|7 |10 | VOICE_TIMBRE_PC |
|7 |10 | VOICE_ON_OFF
|7 |10 | VOICE_VOLUME |
|4+8 |3| DRUMKIT_NOTE_NUMB |
|4+8 |3| DRUMKIT_NOTE_VOL |
| |1| REVERB_SEND |
| |1| CHORUS_SEND |
| |1| DELAY_SEND |
| |1| BELLOW_PITCH_DETUNE |
| |1| GROWL_NS_ON_OFF |
| |1| GROWL_NS_VOLUME |
| |1| GROWL_NS_TMB_16_CC00 |
| |1| GROWL_NS_TMB_16_CC32 |
| |1| GROWL_NS_TMB_16_PC |
| |1| GROWL_NS_TMB_84_CC00 |
| |1| GROWL_NS_TMB_84_CC32 |
| |1| GROWL_NS_TMB_84_PC |
| |1| BTN_NS_ON_OFF |
| |1| BTN_NS_VOLUME |
| |1| BTN_NS_TMB_CC00 |
| |1| BTN_NS_TMB_CC32 |
| |1| BTN_NS_TMB_PC |
| |1| NOTE_TX_FILTER | 0-1
| |1| NOTE_ON_VELOCITY |
| |1| MIDI_OCTAVE | Excess 4
|4+8 |1| MIDI_CC00 |
|4+8 |1| MIDI_CC32 |
|4+8 |1| MIDI_PC |
|2p |1| MIDI_VOLUME |
|2p |1| MIDI_PANPOT |
|2p |1| MIDI_REVERB |
|2p |1| MIDI_CHORUS |
|7 |1| MIDI_BELLOW |
|1 |1| EDITED |
|1 |1| MIDI_DRUM_TX |
|5 |1| DUMMY_EDITED |
|7 |?| DUMMY |



## MIDI instrument values

Midi data has been moved into data files within the project as the program will need to use them. See fr8x-data/midivoices.txt and midireeds.txt .

