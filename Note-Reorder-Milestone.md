After implementing Note reordering, I realized some of my monkey patched code is coming back to haunt me.

It has to do with my attempt of combining **internal Note data** (e.g. noteName, pubCode) with **external metadata** (such as comments and timestamps). Essentially, I used the **NoteTable** structure to store comments and timestamps, and during edit operations MPKEdit triggers a **reparse operation**. This in turn ends up rebuilding the NoteTable structure from scratch, stripping any custom data contained in it.

So it effectively strips my metadata. I coded a monkey-patch solution that attempts to salvage comments and timestamps, but this method does not cover re-ordering of notes, as it relies on the specific index of a note within the NoteTable.

Rather than find a new monkey patch solution, I think I should remove these 'hacks', and find a proper solution.

My `MPKMeta` data structure is able to identify a specific note regardless of its ordering, by using the specific **IndexTable id** in conjunction with the **gameCode**. This is a more reliable method that should be usable.

### DexDrive complications

I will likely have to rewrite part of the DexDrive comment code, as it uses similar infrastructure. AFAICT, DexDrive comments are unavoidably linked to the order of the NoteTable. There may be sync issues where a comment exists that can't necessarily point to the correct note. 

For simplicity sake, we'll assume a 1:1 link, and if there's no link, there's no comment. But I'll have to scan for any issues and perhaps attempt a work around.

I will have to convert DexDrive comments directly into MPKMeta data.

Here's a quick look at the before/after parsing method:
Before | After
--- | ---
1 Check all 16 DexDrive comments, finding non-empty ones.<br>2 Verify that comments point to valid notes.<br>3 Store comment in the NoteTable at the specific ID. | 1 Check all 16 DexDrive comments, finding non-empty ones.<br>2 Verify that comments point to valid notes.<br>3 Store this in MPKMeta using startIndex+gameCode rather than ID.

OK, so the solution? Stop storing this data in the NoteTable, store it in a new object representing the MPKMeta data.

We can also use this for storing the 'current file' filename data. But I shouldn't get ahead of myself too much.

- Add MPKMeta object to MPKEdit root object. It's an array of objects. It should mirror the MPKMeta binary data.
- Add Timestamp field to MPKMeta format. It's time.
- 