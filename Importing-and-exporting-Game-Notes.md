## Overview

For the purpose of exporting and importing game notes, a simple format is used.

The output file consists of the **Game Note Record**, and immediately follows with the **Game Data**. There are no custom headers or spacing involved, only taking into account the fixed size of the Game Note Record, _32 bytes_. The `initialIndex` value is discarded and replaced with `0xCAFE` for identifying the file when importing, and is replaced when inserting the note into the Controller Pak.

The program would read bytes `0x00` to `0x1F` and interpret that as the Game Note Record, and read from bytes `0x20` until the end of the file, and interpret that as the Game Data. The length of the Game Data _must_ be a multiple of `256`.

 Offset | Description 
 -------|-----------------
 `0x00` | Game Note Record (32 bytes)
 `0x20` | Game Data

### Verifying the size of _Game Data_
A quick and easy way to verify the length of the Game Data is to check if it's modulo 256 equals zero:
```javascript
    if(gameData.length % 256 === 0)
    {
        // gameData's size is a multiple of 256.
    }
```

### The _Initial Index_ value can be repurposed

Edit: Instead of using `0xCAFE`, we can simply check if offsets `0x06`, `0x0A` and `0x0B` are equal to zero, because they are always zero (most definitely `0x06`, because any value other than zero destroys the I-NODE link)

Normal game notes contain a value for the initial index in the IndexTable, however this value will need to change depending if the specified slots are in use. Because of this, the value will be often have to be changed when importing. Importing game notes will insert them in the nearest free slot in sequence. 

Instead of leaving the value alone and simply changing it later, we can define a custom value such as `0xCAFE` so the file can easily be identified.

```javascript
    if(gameNote[0x06] === 0xCA && gameNote[0x07] === 0xFE)
    {
        // 0xCAFE was found; this is a game note file!
    }
```
### Output filename
When exporting files, the filename should be of the form `{GAME_CODE}.sav`, where `{GAME_CODE}` is the associated 4-byte ASCII code for that game.

For example, A Perfect Dark note would be saved as `NPDE.sav`

This is only for convention. The `.sav` extension is not required for importing. The user can rename the file however he or she wishes. The file is checked internally via the `0xCAFE` magic number and by ensuring that the page bytes are a multiple of 256 and does not exceed `31488` bytes.