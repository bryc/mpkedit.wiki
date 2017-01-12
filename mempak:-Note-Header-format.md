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