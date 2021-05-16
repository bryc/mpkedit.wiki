MPKEdit has basic support for DexDrive .N64 files for importing. It can even scrape comment text, but it doesn't incorporate a full understanding of the format.

So, here's my attempt to document it a bit better.

## 64-byte header

Offset | Len | Description
---- | ---- | ----
0x00 | 12 | ASCII string `123-456-STD`, plus a `NULL` terminator.
0x0C | 4 | Unknown.
0x10 | 4 | Unknown. Always `00 00 01 00`.
0x14 | 1 | Unknown. Always either `0x00` or `0x01`. Could mean DexPlorer version.
0x15 | 16 | Unknown. May refer to 16 note slots or comments. Bytes are often set to `0x03`.
0x25 | 27 | No clue. All sorts of random data here. Often set to `0x00` (for version `0x00`)

### Notes
- DexPlorer is surprisingly lenient when opening files; it doesn't seem to validate the header.
- NRage's input plugin creates .N64 files that only contain the string '123-456-STD'. Thus based on incomplete information. These are the only files that do not contain `00 00 01 00` at `0x10`.
- To detect this format, the string `123-456-STD` is more than sufficient due to it being 11 bytes. ALL .N64 files have this.
- `d[16] === 0 && d[17] === 0 && d[18] <= 1 && d[19] === 0 && d[20] <= 1` is possible, but overly verbose.

### Unknown data statistics

So, there are 113 unique 64-byte headers in the dataset. This implies quite a bit of variation. I suspect it may store something regarding the note entries or comment text.

However, one particular area of bytes at `0x10-0x1A` is comparatively constant. 

Looking at just that area, there are 20 repeating patterns:

- `0000010000 0303030303` = 327 matches
- `0000010001 0303030303` = 57 matches
- `0000010001 0000004E00` = 69 matches
- `0000010001 8100004E00` = 12 matches
- `0000010001 000000DE00` = 10 matches
- `0000010001 0001013B00` = 5 matches
- `0000010001 0000003B00` = 4 matches
- `0000010001 8100003B00` = 3 matches
- `0000010001 0000004E4E` = 3 matches
- `0000010001 8000004E00` = 2 matches
- `0000010001 1000004E00` = 2 matches
- `0000010001 FF00004E00` = 2 matches
- `0000010001 0000000000` = 2 matches
- `0000010001 8100004E4E` = 2 matches
- `0000010001 0002024E00` = 1 match
- `0000010001 0007074E00` = 1 match
- `0000010001 0000004E3B` = 1 match
- `0000010001 FE00004E00` = 1 match
- `0000010001 810000004E` = 1 match
- `0000010001 8101013B00` = 1 match

Still, I don't see any clear logic, One byte seems to often be `0x4E` (N), but it can also be `0x3B` (;), or `0xDE` (Þ)


