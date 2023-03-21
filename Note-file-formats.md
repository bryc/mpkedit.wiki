MPKEdit can save and load individual _Note files_ (saves) which use the **.note** file extension.

In general, there are two types of .note files:

1. **Basic Note File**: `NoteEntry` data, followed by actual save data
2. **Extended Note File**: `MPKNote` header, followed by _Basic Note File_

This page describes the data structure of these files.

## MPKNote header

The `MPKNote` header was made to store **text comments**, as well as an internal timestamp. It is used by default.

Current format version is `0x01`.

Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Format version number
0x01 | 7 | Magic string "`MPKNote`", ASCII-encoded
0x08 | 2 | *Reserved for future use*
0x0A | 5 | Timestamp (big endian 40-bit `unixtime`)
0x0F | 1 | n, Number of 16-byte blocks allocated for comment data
0x10 | n × 16 | Comment data (UTF-8 string, NUL-terminated)
– | – | **Basic Note file** data

If your application does not support these extra features, simply skip to the **Basic note file** offset.

The **Comment data** can have a length up to 4080 bytes, defined by `n` at offset `0x0F`, using the formula `n * 16` where `n` can be **0-255**. The comment data must be terminated by a `NULL` character.

The timestamp is a _truncated_ 64-bit Unix timestamp, essentially an unsigned 40-bit integer in big-endian byte order. It's maximum value represents a date of _Feb 19 36812 at 7:36:15 PM_, effectively valid for 34.5 thousand years. In case it's not obvious, big endian means bytes are written _"in reverse"_, starting at offset `0x0E`, with `0x0A` being the last. The two high bytes remaining are reserved for potential future use, but currently undefined.

In general, the timestamp represents the _earliest possible time of saving_. MPKEdit attempts to choose the earliest timestamp available when saving a note file. If a previously loaded .MPK has a `date-modified` attribute, it will use this date.

This is the actual timestamp priority:

1. The stored timestamps in the [`MPKMeta`](https://github.com/bryc/mempak/wiki/MPKMeta-block-format) extension data itself (yet to be implemented).
2. The stored internal timestamp found in imported .note file.
3. The `date-modified` of an imported .note file without any internal timestamp.
4. The overall `date-modified` of an MPK file containing notes.
5. At time-of-saving note file (technically impossible to trigger).

Note: The initial **Format version number** of `0x00` was used for a short period during initial implementation. It is obsolete, but MPKEdit supports it _just in case_ (Import only). **Supporting it is completely optional** (see code if desired), because likely no one even used it, and those who did can simply use MPKEdit to re-save. I only mention it here for completeness. It's essentially the same as version `0x01`, using the same **magic string**, but the comment data has a fixed length of 256 bytes, and stores an 8-bit NUL-terminated string using the `iso-8859-1` encoding (basically just extended ASCII). This was chosen to match the way DexDrive stored comments.

Note: I am considering using a CRC-16 for the reserved data. It's only purpose would be to alert the user that the data is corrupted. Depending on how important that is will determine if I go that route. CRC-16 is not perfectly reliable if the data is too large.

## Basic Note file

This is a simple binary format for representing notes as files.

Offset | Size | Name
---- | ---- | ----
0x00 | 32 | Note Entry
0x20 | n × 256 | Raw save data

The **Note Entry** is a raw data structure taken directly from MPK data. However, the two-byte **IndexTable entry point** located at offset `0x07` is not relevant in a note export, and has been specially repurposed as a file identifier, using the magic number `0xCAFE`. Immediately after this is the actual **save data itself**, of which the length will always be a multiple of 256. When importing this data, `0xCAFE` must be replaced with the correct entry point.

To **detect Basic Note files**, it is only required to check for the existence of `0xCAFE` at offset `0x07`. 
Optionally, you can check if **filesize minus 32 is a multiple of 256**. Going even further, check that bytes `0x0A` and `0x0B` both equal zero which can be used to strengthen the file magic.