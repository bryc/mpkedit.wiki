## Importing and exporting Game Notes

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


## Sequences

Any sequences which share an index will be considered invalid, and removed.

    [5] -> 7  -> 1
    [6] -> 7 -> 1
    [8] -> 1

In the above situation, we have three key indexes (5, 6, and 8). They all end correctly with a 1.
However, 5 and 6 seem to share the index 7. This is interpreted as an error, and both 5 and 6 are removed from the IndexTable. 

    [5] -> 6  -> 7 -> 8 -> 6

In this example, index 8 indicates to go to index 6. This exhibits an infinite loop. All of the examples thus far happen because an index is used more than once.


    [5] -> 6 -> 5

This example is different because it references a key index. As a result, it would be ignored by the parser. In a situation like this, this can be detected by comparing all indexes by all parsed indexes, looking for a match.

Lessons learned:

1. All Note Indexes in the NoteTable MUST exist as key indexes in the IndexTable.
2. An Index can only be used ONCE within the IndexTable.
3. All sequences MUST end with `0x01`. Therefore, There are as many sequences as occurrences of `0x01`.
4. The list of parsed indexes must exactly match the original list of indexes.



--------------------------------------






1. Parser: Enforce Maximum Number of notes (16) (Does the implementation already take care of this?)
2. Parser: Enforce Maximum Number of Indexes (123)


**`parseNoteTable`:**

1. `gameCode` typically must exist, and cannot be `00 00 00 00`. Most games rely on this for identifying associated notes.    For example, Gex 64 (NX2E) relies on the noteName only (In the format `GEX:%s`), and any gameCode will function as long as it's not completely empty.
2. `publisherCode` also typically must exist, and cannot be `00 00` although some games don't care.
3. `noteName` is typically not empty, and many games rely on this, especially when making use of **extensions**.
Perhaps use a more strict mode by default, and have an option for a more lax mode (for salvaging repairable data).


**`headerCheck`:**
1. Certain bits in the data must be set to avoid some errors (Pak is full, etc). However, `headerCheck` validates checksums without setting it. These bits should be fixed if they are not set, to be more robust.

--------------------------------------------------------------------------

    4E 54 55 45 35 31 00 05 FF 23 00 00 00 00 00 00
    2D 2E 2B 28 24 0F 25 2F 25 0F 18 00 00 00 00 00
    4E 54 55 45 35 31 00 05 FF 23 00 00 00 00 00 00
    2D 2E 2B 28 24 0F 25 2F 25 0F 18 00 00 00 00 00

Here are two notes, they're duplicate Turok save headers that point to `0x05` on the IndexTable. The game allows it - allows you to choose from two different files, but they use the same data.

I've yet to see this occur legitimately, so it could well be that this behavior is simply not checked on the  N64. Could use some investigating.

What happens when you save your game? Does it create a new file, or overwrite the current file?
Does it change the noteName? Does the game rely on the noteName in any way? Try with other games.

--------------------------------------------------------------------------


Most titles ignore *Notes* that have a completely empty `gameCode` and `companyCode`. 
e.g. 00 00 00 00 and 00 00.

Some titles won't rely on either codes, and instead use the `noteName`, such as Gex 64 and Gex 3. Some titles only rely on the `gameCode`, and ignore the `companyCode`, but some titles such as Wave Race 64 require a specific `companyCode`.

The offset `0x08` must have bit 1 set. If it's not set, most games cannot load saves.
One error message is "CONTROLLER PAK NOT INSERTED". Buck Bumble reports "CORRUPT OR DAMAGED CONTROLLER PAK"



<!--

`06 00 07 00 06` INFINITE LOOP

1. MemPak : Actual data to be read
2. Filesystem Class
      0. Initialisation
      1. Parsing
      2. Repairing/processing
      3. Note prototype: delete, export etc.
      4. Save file
3. User Interface
-->