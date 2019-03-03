**MPKEdit** uses a block-extension format to extend the capabilities of .MPK files, allowing comment text for save files. 

When saving comments to .MPK files, the MPKMeta block is appended _to the end_ of the .MPK. In the future, it may also be used for metadata other than comments such as **date-saved timestamps**.

The current version code is `0x00`. The format is described below.

## MPKMeta block - version 0

### MPKMeta header

A 16-byte header that is expected to be at the very end of a 32KB .MPK file. The hashsum is calculated from the start of this block, all the way to the end of the file (there is no "end of file" marker for MPKMeta, however the full data length can be calculated through parsing the individual entries).

Offset | Size | Description
---- | ---- | ----
0x00 | 7 | `MPKMeta` magic string
0x07 | 1 | Format version code (Current = `0x00`). Return an error for any unsupported version codes.
0x08 | 4 | Hash of _entire_ MPKMeta block, with hashfield zeroed out (using 32-bits MurmurHash3_128).
0x0C | 3 | Unused
0x0F | 1 | Number of entries (1-16)

Note: In the next format version (`0x01`), the checksum range will be revised. It will **not** cover the **magic string**, **version code** or **itself** (the 4-byte hashfield), ~and instead start at offset `0x0C`~. This will simplify things and avoid having to skip or zero-out the hashfield when computing the hash. **Edit: Maybe just append the checksum as a trailer? Checksums everything, opens 4 bytes in header for further expansion, still backwards compatible and probably not require much code change. And theoretically makes parsing a bit more robust with the existence of a trailer/footer.**

### Meta entry

Immediately after the 16-byte header is where meta entries are stored. The number of entries is defined in the header, and the first byte of each entry is used as an integrity check. The comment length acts as a pointer to get to the next meta entry (if it exists).

Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Entry sanity byte (Result of XORing `0xA5` and offsets 1-4 of Note Entry)
0x01 | 1 | IndexTable offset for specified note
0x02 | 3 | Last 3 bytes of Game Code (eg. 'OPE' of N**OPE**)
0x05 | 2 | Comment length in bytes (1-4080)
0x07 | 1-4080 | Raw UTF-8 text comment data

The **Entry sanity byte** is computed as follows: It is the XOR of bytes 1^2^3^4 and `0xA5`. It's essentially a very simple checksum to let the parser know the Meta entry is valid. The second byte (offset `0x01`) specifies the IndexTable location for the specific note in question. And bytes 2-4 specify the Note game code and region. These 4 bytes are what MPKEdit needs to pair comment data to actual save data in the .MPK file itself. If MPKEdit cannot find the data, the comment is discarded (which would happen if a note was erased by an emulator without updating the MPKMeta block).

### Calculating the block size.

First of all, the header is 16 bytes, and stores the number of meta entries present. In version `0x00`, Every meta entry consists of 7 bytes plus a variable-length comment (4080 bytes maximum). The length of the comment is conveniently stored in the meta entry. The size of the meta entry (7 bytes) is subject to change if any new features get added, removed, or changed, in a future format revision. So that should be kept in mind when supporting multiple format variants.

Thus the formula for calculating the full block size is: `16 + EntryCount * (7 + commentLength)`.

One would of course have to parse the full entry list to obtain all the `commentLength` values, and total them. The full block size could have been stored in the header, but I don't see a reason. The block itself is checksum-protected, appending extra padding bytes will invalidate the block during parsing, as will trimming any bytes at the end. So a file-end marker or block size int isn't necessary for parsing purposes.

<!-- Hidden note:
Taking the last 3 bytes of game code is the best solution. Another solution could potentially shave off one byte to store
the same information, however it is not elegant. The 3-byte method, while requiring an extra byte, is efficient and yet more measurable. Since it is just an 24-bit ASCII string that would be compared against another ASCII string.
In fact, we could ignore the 3rd character, ignoring game region, but it wouldn't be robust.

I also considered 1-byte hashes, but due to collisions that could undermine the accuracy of identifying the data.
-->


## MPKCmts block

Before I finalized the first version format, `MPKCmts` was the original name for the magic string, now `MPKMeta`. The format changed many times before being finalized in version 0. I was originally experimenting with a CRC-8 checksum in various places. Ultimately I chose a simple XOR sanity byte to aid in parsing, and an overall MurmurHash3 hash to protect the full block from any data corruption.