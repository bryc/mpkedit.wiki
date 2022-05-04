<!--
I don't see a new revision as important at all right now, but here my notes/ideas:

Potential new features for Revision 2:
* ~Compression support~ (needless complexity, files dont need compression)
* Internal timestamp
* Checksum/hash support
* Potentially increased header size (+16 bytes)

Note: There is a Unix timestamp saved with comment data for testing purposes (32-bit unsigned, up to year 2106). This is just for testing purposes, so don't rely on it.
-->

Note file formats supported in MPKEdit are described below. The current version of MPKNote is `0x01` (Scroll past "version 3 and 2" which I'm still brainstorming).

## MPKNote header - Version 3

Planning ahead a bit. Version 3 will likely need a larger header size. Version byte will be 3, and it would be interesting to make Version 2 "forwards compatible - ignoring any extra features v3 may add.

I need to decide on a size, be it 16 extra or 32 extra bytes. Or perhaps one byte which defines extra header rows, like how comments are done?

Ideas....

- ~Parse comment as JSON or something similar (establish metadata standard)~
- Checksum or hash - a solution for file integrity. Not enough room, has to use extensions.
- File attributes/flag
  - ~Emulator save origin (if the file originates from an emulator)~ (will be unreliable as mpk file generation becomes more accurate)
  - ~Dexdrive save origin (if the file originates from a DexDrive)~  (Rethink this one: DexDrive is obsolete, why support a special indicator?)
  - ~Flashcart save origin (if the file originates from flashcart)~ (Not reliable)
  - Hacked/cheat file (allow user to specify if the file is modified or illegitimate)
  - ~ROM hack save (Save file is for a ROM hack of a game)~ (Left to user comments ideally.)
  - ~Undefined / Empty / In-progress / Complete (Save completion indicator)~ (can be left to user comments)
- Extra timestamp (Latest save date) - could look into it, but not that interested

## MPKNote header - Version 2

Still a draft while I massage everything out. I think I will force this to be the default .note format, as it is most useful.

Offset | Len | Description
---- | ---- | ----
0x00 | 1 | Format version number (should be set to `0x02` for Version 2)
0x01 | 7 | Magic string `MPKNote`
0x08 | 1 | 
0x09 | 1 | 
0x0A | 5 | 40-bit timestamp (unix time) - best possible reference to original save time
0x0F | 1 | Number of 16-byte blocks used for comment data, `n`
0x10 | n × 16 | Comment data (UTF-8, NUL-terminated)
– | – | **Basic Note file** data (see below for structure)


<!-- `0000 00xx`: (**extend**) 0=none, 1=+1 row (32b), 2=+2 row (48b), 3=+3 row (64b)<br>`0000 xx00`: (**origin**) 0=none, 1=emu, 2=dex/other, 3=reserved<br>`x000 0000`: (**cheated**) 0=genuine save, 1=modified or cheat used -->

This is a backwards compatible addition to the previous version. This version adds a 40-bit timestamp. The timestamp value is defined as (in priority order):

1. The stored timestamps in the MPKMeta data itself.
2. The stored internal timestamp found in imported .note file.
3. The `date-modified`of an imported .note file without any internal timestamp.
4. The collective `date-modified` of an MPK file containing notes.

There may be a checksum/hash value, I am not sure yet. 16-bits is not a lot - maybe it's better spent as bitflags. If used, I will propose a simple algorithm called cyrb16. It will protect all of the data, starting from the timestamp all the way to the end of the file, allowing it detect any errors the comment data (if existing) as well as the note data.

We will see. but the timestamps are important.

## MPKNote header - Version 1

The MPKNote header format was made to allow embedding text comments to notes.

Offset | Len | Description
---- | ---- | ----
0x00 | 1 | Format version number (should be set to `0x01` for Version 1)
0x01 | 7 | Magic string `MPKNote`
0x08 | 7 | Reserved for future use
0x0F | 1 | Number of 16-byte blocks used for comment data, `n`
0x10 | n × 16 | Comment data (UTF-8, NUL-terminated)
– | – | **Basic Note file** data (see below for structure)

When comment text is supplied, this header should appear first before the **Basic Note file** data. The comment block size is variable, represented here by `n` at offset `0x0F`. The comment data is UTF-8 encoded and can be up to 4080 bytes in size. The comment data length can be calculated using `n * 16` where `n` is 0-255. The comment data should be terminated by a `NULL` character.

Note: MPKEdit currently implements some features of version 2, namely timestamps (so that old files still save timestamps). The 5 bytes of the Unix timestamp are written in Big Endian byte order at `0x0A`.

## Basic Note file

This is a simple binary format for saving notes as files. The `MPKNote` header format uses this as the main payload.

Offset | Len | Name
---- | ---- | ----
0x00 | 32 | Note Entry
0x20 | n × 256 | Raw save data

The file header is constructed using the associated 32-byte **Note Entry** from the MPK data. The **IndexTable entry point** located at offset `0x07` is not required in a note export, and is thus repurposed with the magic number `0xCAFE` for use in file identification. Following the Note Entry is the actual **save data itself**, it's length being a multiple of 256. 

To **detect Basic Note files**, it is only required to check for the existence of `0xCAFE` at offset `0x07`. Optionally, advance to offset `0x20`, and check that the length of the remaining save data is a **multiple of 256**.

<!--
Further data parsing is not currently recommended, as the remaining header bytes lack strict interpretation.

Theoretically you could regex the gameCode but this breaks compatibility with non-standard codes by homebrew apps which are technically still valid notes. Nintendo themselves even broke convention with Wave Race 64 and used the hex code 0x01 for their publisher code instead of "01" in ASCII. -->

<!--
## MPKNote header - Revision 0 (Deprecated)
> *This initial `MPKNote` version existed only for a short period of time, so future versions may drop import support. Don't use it.*

Offset | Len | Description
---- | ---- | ----
0x000 | 1 | Version code (should be set to `0x00` for Version 0)
0x001 | 7 | `MPKNote` magic string
0x010 | 256 | Comment text (NUL-terminated), fixed 256-byte block of `00` (ASCII or ISO-8859-1 encoding)
0x110 | – | Raw Note file data (follows above format)

MPKNote header allows for storing N64 Note comments. Only 256 characters per comment (Like DexDrive). Comment data is parsed in raw `ISO-8859-1` single-byte encoding, allowing some European characters.
-->