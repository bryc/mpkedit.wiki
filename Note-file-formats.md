**MPKEdit** uses custom binary formats for save exports which is described here. 

## MPKNote header Revision 1

Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Format version number (should be set to `0x01` for Version 1)
0x01 | 7 | Magic string `MPKNote`
0x08 | 7 | Unused
0x0F | 1 | Number of 16-byte blocks used by Comment text
0x10 | - | Comment text (UTF-8, NUL-terminated)
– | – | Raw Note file data

This is a header that appears before the **Raw Note file** data. The comment block size is variable, controlled by `NUM_BLOCKS` field at offset `0x0F`. The comment data is decoded as UTF-8 and can be up to 4080 bytes in size (limited by `NUM_BLOCKS` field). Possible sizes is represented by formula `n * 16` where `n` can be 0-255.

**Here is an example of the header as a hexdump:**

```
01 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 02
4C 6F 72 65 6D 20 69 70 73 75 6D 20 64 6F 6C 6F
72 20 73 69 74 20 61 6D 65 74 2C 20 63 6F 6E 73
```

The `0x01` at offset `0x00` indicates the version is set to **1**. At offset `0x01`, the magic string MPKNote (`4D 50 4B 4E 6F 74 65`) is used to identify the presence of the header. `0x02` at offset `0x0F` (last byte) indicates that the comment length consists of **2 blocks** of 16 bytes, 32 bytes in total. Comment is 32 bytes of UTF-8 data, represented by the text "Lorem ipsum dolor sit amet, cons" in this case. If any NULL byte is found early, consider that to be the end of the comment string.

Potential new features for Revision 2:
* Compression for the UTF-8 text (only if found viable)
* Internal Date/time saving
* Potentially increased header size (+16 bytes)
* Checksum/hash support

There is a Unix timestamp saved with comment data for testing purposes (32-bit unsigned, up to year 2106). This is not part of the spec as it's not included in the MPKMeta just yet. Just for testing purposes and as a redundancy to Windows date-modified field.

## Basic Note file (Raw note data format)

Name | Size
---- | ----
Note Entry | 32 bytes
Raw save data | n * 256 bytes

The **Note Entry** (32 bytes) serves as the header. The **IndexTable entry point** at offset `0x07` is not required in a note export, and is overwritten with the file magic number `0xCAFE`. Following the Note Entry is the **save data itself**, it's size being a multiple of 256.

To detect basic note files, it is only required to check for the existence of `0xCAFE` at offset `0x07`, and check that the size of the Raw save data is a multiple of 256 (optional, but good practice).

Further parsing hardening is not recommended. Theoretically you could regex the gameCode but this breaks compatibility with non-standard codes by homebrew apps which are technically still valid notes. Nintendo themselves even broke convention with Wave Race 64 and used the hex code 0x01 for their publisher code instead of "01" in ASCII.

****

## MPKNote header - Revision 0 (Deprecated)
> *This initial `MPKNote` version existed only for a short period of time, so future versions may drop import support. Don't use it.*

Offset | Size | Description
---- | ---- | ----
0x000 | 1 | Version code (should be set to `0x00` for Version 0)
0x001 | 7 | `MPKNote` magic string
0x010 | 256 | Comment text (NUL-terminated), fixed 256-byte block of `00` (ASCII or ISO-8859-1 encoding)
0x110 | – | Raw Note file data (follows above format)

MPKNote header allows for storing N64 Note comments. Only 256 characters per comment (Like DexDrive). Comment data is parsed in raw `ISO-8859-1` single-byte encoding, allowing some European characters.

