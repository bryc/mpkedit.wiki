**MPKEdit** supports a block-extension format to store additional metadata in .MPK files, mostly intended for adding user comments to save files, but may be extended in the future. When saving comments to .MPK files, the MPKMeta block is appended _to the end_ of the .MPK.

The current MPKMeta version is `0x00`. The format is described below.

This data may be stripped by emulators that aren't aware of its existence (although some emulators I tested leave it alone). It however *will* be stripped when transferring to a real MPK. It's mostly useful for adding comments to your saves and archiving online somewhere.

In the future it would be great if N64 emulators supported this format directly, to allow automatic note timestamps or in-app commenting. I'm still drafting the timestamp specs, but if you are an emulator author and think keeping track of each note index being written to is plausible for timestamping, please get in touch. :)

## MPKMeta block - Revision 0

### MPKMeta header


Offset | Size | Description
---- | ---- | ----
0x00 | 7 | `MPKMeta` magic string
0x07 | 1 | Format version code (Current = `0x00`). Return an error for any unsupported version codes, because future versions may not be backwards compatible.
0x08 | 4 | Hash of _entire_ MPKMeta block, with hashfield always zero (using first 32-bit chunk of [MurmurHash3_128](https://github.com/bryc/code/blob/master/jshash/hashes/murmurhash3_128.js)).
0x0C | 3 | Unused
0x0F | 1 | Number of Metadata Entries (1-16)

When comments are present, a 16-byte header is expected to be at the end of a 32 KB .MPK file. A 32-bit hash is calculated from the start of this block, all the way to the end of the file. There is no "end of file" marker for MPKMeta, instead, the data length can be calculated through parsing the individual entries.

`0x0F` represents the number of Meta entries, a value between 1-16, which correspond to the Note slots. Meta entries are stored immediately after the 16-byte header.

### Metadata Entry

Offset | Size | Description
---- | ---- | ----
0x00 | 1 | Entry sanity byte (Result of XORing `0xA5` and offsets 1-4 of Note Entry)
0x01 | 1 | IndexTable offset for specified note
0x02 | 3 | Last 3 bytes of Game Code (eg. 'OPE' of N**OPE**)
0x05 | 2 | Comment length in bytes (1-4080) (Ideally only use first 12 bits)
0x07 | 1-4080 | Raw UTF-8 text comment data


The **Entry sanity byte** is computed as follows: It is the XOR sum of `0xA5` with bytes at offset `0x01`, `0x02`, `0x03` and `0x04` of the current entry. It's essentially a very simple checksum to let the parser know the Metadata Entry is valid. The second byte (offset `0x01`) specifies the IndexTable location for the note in question. And bytes 2-4 specify the Note game code and region. 

These 4 bytes (offset `0x1` and `0x2`) are required for MPKEdit to pair comment data to actual save data in the .MPK file itself. If MPKEdit cannot find the data, the comment is discarded.

Note: The size of the comment cannot exceed 4080 bytes, and only 12 bits are required to store this number. It is possible that the upper 4 bits could be repurposed in a future format version.

### Calculating the block length

Firstly, the header is 16 bytes, and stores the number of Meta Entries present. Each Meta entry consists of 7 bytes plus a variable-length comment (**no more than 4080 bytes**). The length of the comment is conveniently stored in the meta entry. The size of the meta entry (7 bytes) is subject to change if any new features get added, removed, or changed, in a future format revision. So that should be kept in mind when supporting multiple format variants.

Thus the formula for calculating the full block would be: `16 + EntryCount * (7 + commentLength)`.

One of course has to parse the full entry list to obtain and sum all the individual `commentLength` values.

<!-- Note about MurmurHash3: Apparently, MMH3 has a low "hamming distance" of 1 and is not good for reliably (i.e mathematically) detecting tiny errors such as bit flips or 'bit rot'. In hindsight, a CRC32 might have in fact been the better choice, though the only reason I used it is for parsing verbosity so that it rejects any file that fails the checksum. A CRC32 would do nothing but _guarantee_ that a bit flip would get detected (hashes don't have this guarantee, but most of the time, will). This does nothing to provide a means of recovery from such a bit flip, so it's quite pointless. In fact, I'm tempted to remove the MMH3 hash as it's almost overkill; you can parse the file without it, it simply provides more confidence that the data is valid. So I'm leaving it for now. -->

<!-- Hidden note:

> Note: Possibly going to swap magic and format version to be more in-line with MPKNote format.

Note: In the next format version (`0x01`), the checksum range will be revised. It will **not** cover the **magic string**, **version code** or **itself** (the 4-byte hashfield), ~and instead start at offset `0x0C`~. This will simplify things and avoid having to skip or zero-out the hashfield when computing the hash. **Edit: Maybe just append the checksum as a trailer? Checksums everything, opens 4 bytes in header for further expansion, still backwards compatible and probably not require much code change. And theoretically makes parsing a bit more robust with the existence of a trailer/footer.**

### Storing the block size

With bytes 0x08, 0x09, 0x0A, 0x0B no longer occupying the checksum, we have a bit of wiggle room. I'm considering adding a field to store the full blocksize in bytes. The maximum possible file size is `16 + 16 * (7 + 4080) + 4 = 65412`. This is just 123 bytes shy of being 65535, the maximum 16-bit number. So we can use two bytes to store this. If for some reason future extensions bump the max size above 65535, it won't matter since we'd still be able to verify 99% of the bits.

Storing the block size is technically optional, because it can be deduced via parsing. However it aids robustness, allowing us to know the intended size of the block without parsing. And of course, we can check to make sure the parsed size matches the intended size.

### Handling the trailer

Because we are appending the checksum to the data, we make the assumption that the last 4 bytes will be the checksum. Since we are hashing the entire block, we would need to subtract 4 from the length to stop where we need to, to avoid including the checksum in the hash. And we can extract the stored checksum by working in reverse - all without needing to parse the variable-length data. So in theory, the trailer doesn't need to be parsed, we just need to rip it out first, so to speak.


### Revised entry sanity byte
I'm also thinking of revising the **entry sanity byte** for version `0x01`. Rather than XOR with just `0xA5`, a sort of deterministic sequence would be better. Something like the following changes only 3 lines in encoder.

```js
  // Line 93: Add h value to loop scope, initialize it with 0xA5.
  for(var h = 0xA5, i = 0; i < notes.length; i++) {
  // Line 102: For each iteration, compute a new hash value.
  h = Math.imul(h ^ h >>> 9, 9**9); // extremely simple but effective 32-bit hash.
  // Line 103: Static value of 0xA5 is replaced with (h & 255).
  var id = (idx ^ c0 ^ c1 ^ c2) ^ (h & 255); // take only 8 bits then xor with the rest.
```

At the decoder side, required changes are similarly uncomplicated, and backwards compatibility with the old method is accomplished with a simple check:

```js
  // Check if version byte is at least 1 before updating the hash.
  if(MPKCmts[7] > 0) h = Math.imul(h ^ h >>> 9, 9**9);
```




## MPKCmts block
Before I finalized the first version format, `MPKCmts` was the original name for the magic string, now `MPKMeta`. The format changed many times before being finalized in version 0. I was originally experimenting with a CRC-8 checksum in various places. Ultimately I chose a simple XOR sanity byte to aid in parsing, and an overall MurmurHash3 hash to protect the full block from any data corruption.
-->