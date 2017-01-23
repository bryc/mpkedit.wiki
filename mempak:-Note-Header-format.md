**mpkedit** currently uses a very simple format for game note exports. 

Name | Size
---- | ----
Header (Note entry) | 32 bytes
Raw save data | n * 256 bytes

The header is just a copy of the 32-byte note entry data from the Note table itself. The only difference is that the INODE entry point is repurposed as a magic number (`0xCAFE`) for easily detecting a note file. After the header, the raw save data is appended. The size is expected to be a multiple of 256 (`n * 256`), and can have a maximum of `n=123` bytes in size.

mpkedit validates these .note files by first checking for `0xCAFE`, then checking if the size of the raw save data is a multiple of 256.

### New note format

Planned is a new format to be implemented that adds **comment support** from DexDrive and *.a64 files. Perhaps additional info will be added, including easier format detection and a CRC32 checksum for file validation.

The previous format will always be supported and can be selected in settings as an output format.



--------

Note: In the wild there are DexDrive saves that contain comment text but refer to non-existent notes. For example, note1 could have a comment, but have no data, but note1 has data but no comment. I cannot tell if this is a glitch of the file or if DexPlorer handles this some way. Assuming there is a 1:1 link between the DexDrive comment fields and the note fields, that comment would be lost. Also I will not support *.a64 files, they are too shoddy (PJ64 created corrupt ones a few times) and the note section is only modifiable in a text editor.