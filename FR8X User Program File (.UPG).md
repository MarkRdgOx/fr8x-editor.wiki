## FR-8X User Program File (.UPG)

The first three bytes of the file must be EF BB BF. 

This is followed by 4 bytes with unknown significance. On most files this is 00 00 02 FA.

It is followed by the XML preamble: a block of XML with document element "Roland_Fr_UPS", an inner element SET giving the size (in bytes) of the data block - see below, followed by an index into the data block.

The index consists of a series of XML element where the element type gives the type of data chunk, and three attributes are included: size (gives the size of ''each record''), number (gives the number of records) and offset (gives the byte offset of the chunk ''from the start of the data block'' (not from the start of the file)).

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
* SC2 - new for FR-8x, does not always appear (most probably on sets exported from 2.00 firmware)