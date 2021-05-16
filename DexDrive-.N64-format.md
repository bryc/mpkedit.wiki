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