**MPKEdit** uses a custom binary format for save exports which are described here. 


## Raw Note file (no comments)
*Note: Still used for exports without comments until version 2(?)*

The first and most basic format.

Name | Size
---- | ----
Note Entry | 32 bytes
Raw save data | n * 256 bytes

The raw **Note Entry** (32 bytes) serves as the header. The **IndexTable entry point** at offset `0x07` is not required in a note export, and is overwritten with the file identifying mark `0xCAFE`. Following the Note Entry is the **save data itself**, it's size being a multiple of 256.

To detect raw note files, it is only required to check for the existence of `0xCAFE` at offset `0x07`, and check that the size of the Raw save data is a multiple of 256 (optional, but good practice).

## MPKNote file Version 0 (Deprecated)
Initial comment support.

Offset | Size | Description
---- | ---- | ----
0x000 | 1 | Version code (should be set to `0x00` for Version 0)
0x001 | 7 | `MPKNote` magic string
0x010 | 256 | Comment text (NUL-terminated), fixed 256-byte block of `00` (ASCII or ISO-8859-1 encoding)
0x110 | – | Raw Note file data (follows above format)

To add support for comments, an additional 16-byte header block is prepended to the basic **Raw Note format**, with a fixed 256-byte block for comment data. Only single-byte "raw" characters are supported in version 0, so it's effectively using the `ISO-8859-1` encoding (limited to Latin-based languages). MPKEdit supports import of this format but not export.

The 16-bit header used for detection/parameters look like this:
```
00 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 00
```
_`4D 50 4B 4E 6F 74 65` is the identifying string "MPKNote"._

## MPKNote file Version 1

Offset | Size | Description
---- | ---- | ----
0x000 | 1 | Version code (should be set to `0x01` for Version 1)
0x001 | 7 | `MPKNote` magic string
0x00F | 1 | Number of 16-byte blocks used by the comment data
0x010 | n | Comment text (NUL-terminated), size represented by `n * 16`, where n is 0-255.
– | – | Raw Note file data

Building on Version 0, the comment block size is now variable and uses `UTF-8` encoding. Offset `0x0F` of the `MPKNote` header is the number of 16-byte blocks of data used by the comment, supporting 0-4080 bytes. This is represented by formula `n * 16` where `n` can be 0-255. This makes a maximum of 4080 bytes because there can only be 255 rows of 16-byte blocks (`16 * 255 = 4080`).

Here is an example of the header:

```
01 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 02
```
The `0x02` at offset `0x0F` (last byte) indicates that the comment length consists of 32 (2*16) bytes. The comment data should be considered a null-terminated string, discarding anything after the first null-byte found. UTF-8 characters contain no null bytes, beside the "NUL" character, which has no place here.

## MPK Comment Block (Version 0)

This is used within MPK files (appended) for retaining comment data.
### 16-byte MPKCmts header

Offset | Size | Description
---- | ---- | ----
0x00 | 1 | CRC-8 of all proceeding bytes (including all comment entries)
0x01 | 7 | `MPKCmts` magic string
0x08 | 1 | Version code (should be set to `0x00` for Version 0)
0x0F | 1 | Number of comments (1-16)

### Comment entry (5 + n)
Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Identifying mark `0xA5`
0x01 | 1 | Starting index of NoteEntry
0x02 | 1 | CRC-8 of first 8 bytes of target NoteEntry<br>(gameCode, publisherCode, startingIndex)<br>Identifies specific game etc.
0x03 | 2 | Length of UTF-8 text data (in bytes)
0x05 | 1-4080 | UTF-8 text data 

### Description

The above structures are appended directly after the 32KB MPK data. The initial 16-bit header provides detection of the presence of `MPKCmts`, a CRC-8 checksum for validating, and the number of comments contained in the list of entries. Comment entries target notes first by the starting index. If a note in the NoteTable uses that index as the starting index of the data, the comment will be associated to it. Comment entries also target the specific `gameCode` and `publisherCode` of the note through hashing, meaning if a different game occupies that index and the hash doesn't match, the comment is not displayed.

It would also be possible to store this structure in separate `.cmt` files named by `pakId` (the randomly-assigned unique ID in the MPK data header). In fact, it could be better stored in plain-text JSON or XML format instead of the binary format here, which is used to follow the binary nature of the MPK formatting. However, many emulators do not produce random pakIds unless the in-game repair function is used and rewrites the header.

***
## MPK Comment Block (Version 1)

Version 0 of MPKCmts had some serious issues, which will be addressed in Version 1. Version 0 files will become incompatible after this is implemented.

Offset | Size | Description
---- | ---- | ----
0x00 | 7 | `MPKCmts` magic string
0x07 | 1 | Version code (should be set to `0x01` for Version 1)
0x08 | 4 | 32-bit hash of entire MPKCmts block (with hash field set to `00000000`)
0x0F | 1 | Number of comments (1-16)

### Comment entry (8 + n)
Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Note identifying mark (computed by hash values)
0x01 | 3 | **Note selector**:<br>`00000000 00000000 01111111` = Index<br>`00000000 00111111 00000000` = gameCode 1<br>`00001111 11000000 00000000` = gameCode 2<br>`11110000 00000000 00000000` = regionCode
0x04 | 2 | Length of UTF-8 text data (in bytes)
0x06 | 2 | 16-bit data hash (optional, to identify changes between saves. `0x0` to disable)
0x08 | 4 | *(unimplemented)* 32-bit last-modified timestamp of Note
0x0C | 1-4080 | UTF-8 text comment data

**List of changes:**
1. Header: `0x08` is now format version number (8-bits), and the first valid value will start at 1.
2. ...

## MPKNote file Version 2

Version 2 of MPKNote will have support for 32-bit timestamps, and unlikely but possible, hash verification (might require increasing the header size).







<!--
There is no immediate need for a new version but I have some ideas:

1. **Data verification/checksum**: A checksum providing validation of `MPKNote` file data. Current magic+heuristic method works fine but an added checksum of comment+data would be useful for detecting bit-rot or corruption in the data. An option in the program to "ignore CRC checks" (default off) should be provided.
2. **Internal display name**: In addition to the comment, a short name (32 characters max?) that can be used for note export filename, as well as a "Display name" for the note (instead of its original internal name). Should exist in its own field, perhaps controlled by a boolean. If this feature is implemented, we should also implement it for the global MPK.
3. **Internal timestamp**: Store Comment's "last modified" time in a 32-bit timestamp (epoch 1996-01-01, round 2 seconds, max date=2268). _Pipedream: An **additional 32-bit timestamp** derived from an emulator's reported **time of save**, if available._
4. **Increase header to 32-bytes**: To support additional fields, it may be necessary to increase the header lengths from 16 to 32 in both `MPKNote` and `MPKCmts`. Hopefully I can do so while still allowing backwards compatibility with previous note formats.

-->











<!--
**Notes:**
1. <s>**Rethink comment identification**: Comments are linked to a hash of IndexTable + GameName + PublisherName. For the most part, this correctly invalidates comments with mismatched data (trying to load a comment for wrong gameName or an empty MPK). I decided against linking it to a hash of the save data itself, since the comment would be lost if the save data changed later on. This brings on an easily missed issue: There's no certainty that your comment is valid for the current version of the save if the user has overwritten it. Perhaps we can store a checksum of the save data (16-bit or 24-bit CRC? we really do want to avoid false positives here.) and safely notify the user that the comment refers to a different or correct version of the save data. For example, the comment icon can turn crimson red, indicating that the user has overwritten the save file since last updating the comment--the comment may still be valid, but the user may want to update it. While not super important and adds complexity, it would add verbosity and might be useful or interesting. We could also reuse the checksum which is produced already. And when the MPK is saved, the stored checksum is updated and corrected.</s> ~ Appears to be implemented properly.
2. <s>Replace Identifying mark with a deterministic (seeded) sequence (possibly based on the master CRC-8). Provides better confidence in validating comment entries when parsing, but adds complexity/confusion in implementation. Need to find the best algorithm for this (maybe the LCG PRNG is fine?). At first thought the Identifying mark could be removed entirely, but this adds ambiguity, requiring more stringent parsing conditions. The format should be designed with it in mind, and a single byte per comment entry is not expensive. It should be kept.</s> ~Identifying marks are now computed based on the number of comments, save data hash, and comment lengths. This way this is no ambiguity when parsing.

3. <s>Replace CRC-8 checksum. CRC-8 is VERY slow as a hashing function. It also is limited to 8-bits.</s> ~ CRC-8 is no longer used anymore. Comment identification is done by direct comparison, and cyrb32 is used elsewhere.

-->