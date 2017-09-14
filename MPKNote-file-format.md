## Raw Note files (no comments)
The raw note entry (32 bytes) serves as a file header, with the identifying magic number `0xCAFE` in place of the starting IndexTable offset. Following the header is the save data itself, it's size being a multiple of 256. The only issue with this format is that it cannot hold comments (a feature I wanted to support, because note names themselves are often ambiguous).

When parsing the file, it would only need to check for `0xCAFE` at a specific offset, and optionally check that the size of the save data is a multiple of 256.

This format is currently used when comments aren't present.

## Version 0 (Deprecated)
To add support for comments, an additional 16-byte header block is prepended to the raw format, with a fixed 256-byte block for comment data. Only single-byte characters are supported, so it's effectively using the `ISO-8859-1` encoding (limited Latin-based languages). 

The 16-bit header used for detection/parameters look like this:
```
00 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 00
```
_`4D 50 4B 4E 6F 74 65` is the identifying string "MPKNote"._

Detection by setting version byte to `0x00`. 

## Version 1
This slightly modified version supports UTF-8, using zlib compression and a fixed size of 512 bytes (instead of 256 from version 0). This should grant plenty of comment text and still allow aligned hex editing.

Detection by setting version byte to `0x01`. 

## MPK Comment Block (TODO)
1. Must support 1-16 comments.
2. 16-byte header, immediately after MPK data (indicating presence of comments), contains identifying string and the number of comments in the file.
3. zlib is not used to compress the strings here, as alignment/size is not an issue.
4. First byte of comment-node is "string length in bytes"
5. Second byte of comment-node is "save fingerprint (CRC-8)"
6. CRC-8 is calculated based on: **starting IndexTable offset** + **gameCode** bytes (Identifies actual game save in the MPK itself).
7. The next comment-node follows immediately after the string, and continues until comment amount from `MPKCmts` header is satisfied.