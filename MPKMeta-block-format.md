**MPKEdit** uses a block format to extend the capabilities of .MPK files, allowing comment text for save files. 

When saving comments to .MPK files, the MPKMeta block is appended to the end of the .MPK file for storage. In future versions, it may also be used for metadata other than comments such as date-saved timestamps.

## MPKMeta block - version 0

Offset | Size | Description
---- | ---- | ----
0x00 | 7 | `MPKMeta` magic string
0x07 | 1 | Format version number (Current = `0x00`)
0x08 | 4 | Hash of entire MPKMeta block, with hashfield zeroed out (using 32-bits MurmurHash3_128)
0x0C | 3 | Unused
0x0F | 1 | Number of entries (1-16)

### Meta entry
Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Entry sanity byte (Result of XORing `0xA5` with offsets 1, 2, 3, 4)
0x01 | 1 | IndexTable offset for specified note
0x02 | 3 | Last 3 bytes of Game Code (eg. 'OPE' of N**OPE**)
0x05 | 2 | Comment length in bytes (1-4080)
0x07 | 1-4080 | Raw UTF-8 text comment data

<!-- Hidden note:
Taking the last 3 bytes of game code is the best solution. Another solution could potentially shave off one byte to store
the same information, however it is not elegant. The 3-byte method, while requiring an extra byte, is efficient and yet more measurable. Since it is just an 24-bit ASCII string that would be compared against another ASCII string.
In fact, we could ignore the 3rd character, ignoring game region, but it wouldn't be robust.

I also considered 1-byte hashes, but due to collisions that could undermine the accuracy of identifying the data.
-->