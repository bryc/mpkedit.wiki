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