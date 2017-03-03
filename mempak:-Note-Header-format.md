**mpkedit** currently uses a very simple format for game note exports. 

Name | Size
---- | ----
Header (Note entry) | 32 bytes
Raw save data | n * 256 bytes

The header is just a copy of the 32-byte note entry data from the Note table itself. The only difference is that the INODE entry point is repurposed as a magic number (which must be `0xCAFE`) for detection of the note file. After the header, the raw save data is appended. The size in bytes is expected to be a multiple of 256 (`n * 256`), and can have a maximum of `n=123` pages in size.

mpkedit validates these .note files by first checking for `0xCAFE`, then checking if the size of the raw save data is a multiple of 256. mpkedit rejects any notes that do not fit within the pages remaining in a MPK file.

### New note format

Planned is a new format to be implemented that adds **comment support** similar to DexDrive and *.a64 files. Perhaps additional info will be added, including easier format detection and a CRC32 checksum for file validation. This will be a tentative process.

The previous format will always be supported and can be selected in settings as an output format.

--------

Note: In the wild there are DexDrive saves that contain comment text but refer to non-existent notes. For example, note1 could have a comment, but have no data, but note1 has data but no comment. I cannot tell if this is a glitch of the file or if DexPlorer handles this some way. Assuming there is a 1:1 link between the DexDrive comment fields and the note fields, that comment would be lost. Also I will not support *.a64 files, they are too shoddy (PJ64 created corrupt ones a few times) and the note section is only modifiable in a text editor.

An example of files created in a64 format:

```
a64-notes
description of game save goes here...
a64-data
NWRJ }
5445C863FFFFFFFF0100000000FFFFFF522E484159414D4900FF442E4D415249
4E455200412E53544557415254004D2E4A4554455200FFFF0505050505050505
05050505050505050505050505050505000503000503000503FFFFFFFFFF....
```

```
a64-notes
description of game save goes here...
a64-data
NPDE 4Y 0200 0 {} {perfect dark}
284305F2FFFFFFFF0805B080F691200A2B2B2B2B2B2B2B2B2B2B2B2B2B2B2B2B
0003000300030003000300030003000300030003000300030003000300030003
000300030003000300030003000300030003000300030003000300030003....
```
Notice that there is some corruption in the first file: note name is missing, publisher is missing, etc. Basically unusable. Also the `a64-notes` section is essentially only able to be modified in a text editor, which few users would ever bother to do. 

Since the user will almost always have a MPK file instead, they should extract the note file with mpkedit instead.