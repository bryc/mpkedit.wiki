**mpkedit** uses a simple binary format for game save exports. 

Name | Size
---- | ----
MPKNote comment block (_optional extension_) | 16+512 bytes
Note Entry Header (Note entry) | 32 bytes
Raw save data | n * 256 bytes



## Raw Note files (no comments)
The raw **Note Entry** (32 bytes) serves as a basic file header, with the identifying magic number `0xCAFE` in place of the starting IndexTable offset (since it is not required). Following the header is the save data itself, it's size being a multiple of 256. When parsing the note file, it would only need to check for `0xCAFE` at offset `0x07`, and optionally check that the size of the save data is a multiple of 256.

This format is currently used when comments aren't present.

## Version 0 (Deprecated)
To add support for comments, an additional 16-byte header block is prepended to the raw format, with a fixed 256-byte block for comment data. Only single-byte "raw" characters are supported in version 0, so it's effectively using the `ISO-8859-1` encoding (limited to Latin-based languages). MPKEdit supports import of this format but not export.

The 16-bit header used for detection/parameters look like this:
```
00 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 00
```
_`4D 50 4B 4E 6F 74 65` is the identifying string "MPKNote"._

Detection by setting version byte to `0x00`. 

## Version 1
Building on Version 0, the comment block size is now arbitrary and uses `UTF-8` encoded text. Offset `0x0F` of the MPKNote header is the number of 16-byte blocks of data used by the comment, supporting up to 4080 bytes.

Here is an example of the header:

```
01 4D 50 4B 4E 6F 74 65 00 00 00 00 00 00 00 02
```
The `0x02` at offset `0x0F` (last byte) indicates that the comment length consists of 32 (2*16) bytes. It should be considered a null-terminated string, discarding anything after the first null-byte found. UTF-8 characters contain no null bytes, beside the "NUL" character, which has no place here.

Detection by setting version byte to `0x01`. 

## MPK Comment Block (TODO)
Implementing a comment block extension at the end of *.MPK files. Will need to test this implementation in actual emulators, but it's no big deal if emulators erase it (32KB limit), this extension is more 'archival' than anything. However, MPKEdit should differentiate between raw MPK and enhanced MPK, and allow the option to save without comments, if needed.

1. Must support 1-16 comments.
2. 16-byte header, immediately after MPK data (indicating presence of comments), contains identifying string and the number of comments in the file.
3. zlib is not used to compress the strings here, as alignment/size is not an issue.
4. First byte of comment-node is an identifying mark `0xA5 (10100101)`
5. Second byte of comment-node is "save fingerprint (CRC-8)"
6. 3rd + 4th byte of comment-node is "comment length in bytes", 16-bit unsigned integer (enforce 4096 byte maximum per comment)
7. CRC-8 is calculated based on: **starting IndexTable offset** + **gameCode** bytes (Identifies actual game save in the MPK itself).
8. The next comment-node follows immediately after the string, and continues until comment amount from `MPKCmts` header is satisfied. (Example: Node 2 exists at: **Offset 0 + 4 + commentLength.** Node 3 then: **Offset 0 + 4 + commentLength1 + 4 + commentLength2.** - basically add 4 to each node when addressing the next node. Look-ahead behavior obeys the value in header, there is no termination mark at the end of the file. However If header value exceeds file's size, an error should be detected. Perhaps compare actual file size to the calculated size of comment block to make sure it matches.)
9. External 'definition' file support: Perhaps the 4-byte "PakID" code could be utilized to identify individual mempaks, and this could allow comments to be saved in an external file. The PakID could be stored as hexadecimal in the filename itself.
10. XML or JSON variant. Since comments are UTF-8, and the binary data involved is minimal, we can simply store the comment digest in XML for separate files. Binary format would be preferred when appended to raw MPK saves.


***


### New note format (old notes)

Initially, comments will only be able to be saved/loaded within note files. The problem is that MPK files can be modified by games. You can create new saves, delete/erase saves, and even reset the entire Controller Pak data. If I implement comment metadata as an 'extension' to normal MPK files, it is very possible that the comment<->note association could be lost. Some emulators may choose to overwrite, erase, or crop files to 32KB, losing the data. I will have to do tons of testing and busywork to figure out the best option.

1. MPK extension after 32KB: Comments designated to numerical note slots.
2. MPK extension after 32KB: Comments designated to hash codes representing unique notes. (**This is probably best option**)
3. An alternative export mode, "extended MPK" which is for archival purposes and not emulator?

We could extend the MPK header or INODE table in such a way that it could be used to detect the extended MPK format unobtrusively. Ideally, the extended MPK format should be robust enough to be supported by most emulators, assuming they don't bother checking the memory size of the MPK data. But if emulators cannot reliably support it, we can just make it an archival format. 

--------
Notes:

a) For now I will not be attempting to support *.a64 note files. The only existing software/plugin that uses *.a64 (basically just the N-Rage plugin) has a shoddy implementation, and there is no complete description of the format.

Examples of files created in a64 format (notice missing data that essentially makes them unreadable):

**waverace64.a64**
```
a64-notes
description of game save goes here...
a64-data
NWRJ }
5445C863FFFFFFFF0100000000FFFFFF522E484159414D4900FF442E4D415249
4E455200412E53544557415254004D2E4A4554455200FFFF0505050505050505
05050505050505050505050505050505000503000503000503FFFFFFFFFF....
```
**perfect dark.a64**
```
a64-notes
description of game save goes here...
a64-data
NPDE 4Y 0200 0 {} {perfect dark}
284305F2FFFFFFFF0805B080F691200A2B2B2B2B2B2B2B2B2B2B2B2B2B2B2B2B
0003000300030003000300030003000300030003000300030003000300030003
000300030003000300030003000300030003000300030003000300030003....
```

In fact, the format is flawed, as the publisher code or game code is not necessarily going to be ASCII. 
Wave Race 64 actually uses a binary `0x01` as the publisher, which cannot be expressed in printable ASCII characters, so this note would be unreadable by Wave Race 64 upon importing. Furthermore, it is impossible to modify the a64-notes section without manually opening the a64 in a text editor. Essentially meaning no one will ever add a note/comment to their save file.

Another reason for not supporting a64 is that, if you can create an a64 file, 99% of the time you already have the *.MPK file which is compatible with mpkedit. Users can just extract a note using mpkedit. Maybe in the future, the mpkedit .note format can be added to other software.

b) The comments in DexDrive files often become decoupled. For example, comments could still exist for notes that have been erased, or comments no longer point to the correct note. Without manually 'repairing' these files, comments can be incorrect, or lost when loading into mpkedit. There is no way around this. 

I believe the best way around this, is to generate a hashcode based on **non-changing, identifiable information**. This could include the Game Code, Publisher Code, Note Name, and perhaps all the other associated data. We can ignore the INODE number, and even the data itself, because those could possibly change. We should also ignore the order and position of the notes. Essentially > Generate a hashcode of all existing notes > lookup the hashcode in the comment data structure > load comments that match.

_Update August 2017: Actually, the 'INODE number' mentioned above may not actually change, and may be more static than the Game Code/Publisher Code and other mentioned possibilities. The theory is, that the N64 MPK doesn't employ any sort of 'defragmentation', so unless you erase a note, the data would essentially occupy the same memory locations that it did when it was first saved, meaning it could be a reliable note identifier. This of course can be a problem if multiple notes use the same INODE offset, but I think that is not possible to occur in a legitimate MPK file. This will need to be tested when the time comes to implement comment support to MPK files, which will be a fun time!_

If hashcodes are identical, (which might be possible if we ignore data/inode!), it should load comments in the order of the notes themselves (0,1,2,3...15). Assuming they were saved in that order, they would be retrieved back successfully even if duplicate hashcodes exist.

***

<s>Detection of MPKEdit-modified file: There are some bits in the header that are possibly always set to 0. If MPKEdit-modified files set these bits, then a real N64 unsets them, it can be detected and any MPKEdit-specific data can be discarded (like comments). Note order can change, breaking location of the comments. Alternatively we can modify the note header itself for comment purposes. Could only store comments in note-file, or custom n64-incompatible MPK format.</s>

_Update August 2017: Okay, so this idea may be flawed, if I'm referring to offset 0x1A as the "always 0" bits. The game may behave oddly by messing with that offset too much, even with correct checksums.
I think that mpkedit can simply discard comment data that isn't associated with any specific note without resorting to 'nuking' everything if MPKEdit detects a modified MPK file. Ideally we want to see if the comment data can be retained even when modified by emulators, etc._