This page is to collect notes/progress on adding comment support to MPK files.


***


August 27 2017
------------------------------
Initial test shows that PJ64 doesn't aggressively strip/remove data past the 32kB mark. This is good. Perhaps once the MPK file is created, it leaves everything else to the N64 software, which probably isn't capable of addressing past the 32kB limit. I should do more testing to ensure that the data doesn't become lost between write cycles, so we know it's actually a viable to retain comment data on "live" MPK files.

If that testing is successful, we can figure out the best method for linking external comments to note files, which can be updated, erased, moved, etc. The best method I can think of, is assigning comments to **inode starting offsets** in the NoteTable (perhaps also taking into account gameCode if it's stable enough). The logic would be like this: 

Step 1: A note comment entry exists with an associated indexing node.

Step 2: The associated indexing node must exist as a starting indexing node in one of the notes in the noteTable.
Once found, stop looking (ignore any additional occurrences of the starting indexing node).
If not found, the note comment entry must be discarded.

Step 3: Incorporate the gameCode as an additional quantifier for the note comment entries. This means that if a completely different gameNote is written at the same starting offset as the old note, the old comment can still be invalidated and discarded. This may be impacted by the fact that certain games notes will work regardless of what the associated gameCode is (like Gex 3). However, every game save appears to have a static, unchanging gameCode associated with it, that is saved to the MPK. It _should_ be reliable in general circumstances.

***

Caveat: It must be understood, that when an emulator is running, updating notes, creating new notes, deleting notes, moving notes, etc---the comment entries appended to the bottom of the file cannot be updated in sync automatically. 

If my theory is correct, that starting inode offsets don't randomly change, move, or re-order themselves, the above method should be compatible with live MPKs when updating saves, and creating new saves. If a new save takes the place of an old save, and the gameCode is different, it can be invalidated, however if a new game is overwritten to the save of the same game, this cannot be invalidated automatically. The only option would be to set a specific value in the note header that is retained when normally saving games, but overwritten when erasing and creating new saves, which may be difficult (or not possible).

We could cover all grounds by linking comments directly to entire game save states. But then comment entries would become invalidated immediately when saving the game again. 

However, since the main goal is to simply add comment support to a new "MPK" format, it's not a requirement that it is compatible with emulators. All that would need to be done, is to always check the comment entries when performing actions on the MPK data in my editor alone. If compatibility with emulators can be achieved, even slightly, it should have a positive effect the final format implementation.

To be completely sure, I need to understand the full possibilities of note headers, etc.