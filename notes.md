tom_and_jerry.n64
turok_3_e.n64

Both games main INODE table has an incorrect checksum. The backup INODE table is valid, but empty.
They both contain valid note entries, which agree with the main INODE table, despite having an invalid checksum.

Tom and Jerry example:

First INODE: 0x05
[05] = 0x06
[06] = 0x01

Page 05 contains data: "00 9B FF DF 03 FF 04 79 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00" page 6 is all zeroes.


I don't think there is a practical way to determine if data is present in the data pages.


The most reliable way to workaround an invalid checksum is probably to read the note's INODE information, parse it, and make sure it ends with an 0x01.





------

duke_nukem_64.N64 seems to have a seriously messed up initial inode table, but a valid second one.
