Note: Most titles will ignore notes that have a completely empty `gameCode` and `companyCode`. 
e.g. 00 00 00 00 and 00 00.

Some titles won't rely on either codes, and instead use the `noteName`, such as Gex 64 and Gex 3. Some titles only rely on the `gameCode`, and ignore the `companyCode`, but some titles such as Wave Race 64 require a specific `companyCode`.

The offset `0x08` must have bit 1 set. If it's not set, most games cannot load saves.
One error message is "CONTROLLER PAK NOT INSERTED".

// 1. MemPak : Actual data to be read
// 2. Filesystem Class
//      0. Initialisation
//      1. Parsing
//      2. Repairing/processing
//      3. Note prototype: delete, export etc.
//      4. Save file
// 3. User Interface