## TODO (2020)
* Add way to change region of a save file.
* Add support for RetroArch SRM file somehow (they're weird)
* Add support for MMF note files.
* Add Heuristics for existing DexDrive comments that aren't perfectly matched to a note (wwf_no_mercy_caw_b.N64, etc).
* Graceful fallback for custom hex GameCode / Company Code. (Detect printable ASCII)
* (High priority) Fix bug in pixicon - top right pixel is missing.
* (High priority) [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14).
  * Likely going to be a separate mode, as that is most practical.
  * Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* (Medium priority) Add Note title renaming (advanced feature, for debugging purposes)
  * Just a JS command thing maybe for testing MPKs with strange Note Names.
* Finish gametesting to gain insight into remaining behaviors of MPK format (note entry bits, checksummed header bit, edge cases such as [issue 8](https://github.com/bryc/mempak/issues/8))
* Reverse engineer the libultra code for: 1) NoteEntry writing 2) Checksummed header writing 3) IndexTable writing. 4) Parsing/Repairing, etc.
* Improved ability to repair `IndexTable` problems as good or better as libultra.
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
* Per-game data parsing engine for displaying save variable contents.
* (Medium priority) IndexTable Defrag (Rebuild) and Randomize (for debugging purposes)
  * Test and rewrite checkIndexes (I assume this is related)
* Import a note to a specific slot when a "Note info" window is open. Support Raw save data. ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))

## TODO (Heat death of the universe)
* Code clean-up (Always going to be an issue I guess)
  * Refactoring/optimization/Variable renaming (prefer ES6)
<!-- * Add a config setting which sets "raw" data export as the default. -->

## Ideas
* (Low priority but interesting) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* (Medium priority) Themes (Dark Theme etc.) - Would require a lot of CSS trickery, may end up using CSS variables. But could help make the CSS robust.
* (Medium-Low priority) Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing. Maybe add checkboxes for which notes to import?
* (Medium-Low priority) Drag (or copy/paste) notes between MPKEdit instances. Could be useful.
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool. Perhaps using WebP spritesheets? 32x32 each cover ... 1024x512 could store all games. But would be low quality.
* (Very Low priority) Allow user to specify/modify output filename. Not really an issue if the user already supplies a MPK file. Perhaps, specify the name for "New.mpk" on launch?
* (Very low priority) Undo support (Undo a delete, etc.) - this might be a big job for very little gain. Just don't click delete.
* (Very Low priority) Able to save notes in internal web browser database, retrieve saves from it. Would be a lot of work, and would take a lot of space. Probably best to use IndexedDB for this rather than LocalStorage.
* (Very Low priority) Flexible and verbose, configurable debug output - This would require a Rewrite of the whole app. I have enough debug info for now.
<!-- * (Medium priority) Show DexDrive stats in config or somewhere. Honestly what was I thinking, what's the point? DexDrive has nothing else to offer. -->
<!-- * Default to MPKNote format for all note exports. Add option to use Raw files if no comment is present. Why? Not unless there's something super useful that applies to all note files, not just comments. -->



## Notes
- Virtual Pro Wrestling 64 contains the hexspeak `CAFE4ABE`.
- Jikkyou Powerful Pro Yakyuu 5 uses a simple 8-bit checksum in final byte.
- Susume! Taisen Puzzle Dama Toukon! Marumata Chou uses a simple 8-bit checksum in final byte.
- J.League Eleven Beat 1997 uses a simple 8-bit checksum 16 bytes before the end.


## Games with garbage (uninitialized) MPK data
- Bakushou Jinsei 64 leaves a lot of garbage data at the end. 15,840 bytes.
- 64 Oozumou 2 leaves a lot of garbage data near the beginning (after 32 bytes of actual data). 10,944 bytes. Then at the end, it writes 768 bytes of real data, then leaves 32 bytes (or 128? all over the place) of garbage data.
- Parlor Pro 64 leaves 96 bytes of garbage data in final page.
- Hamster Monogatari leaves 128 bytes of garbage data in final page.
- SD Hiryuu no Ken Densetsu leaves 64 bytes of garbage data in final page.
- Ultraman 64 leaves 128 bytes of garbage data in final page.
- Chou Kuukan Night Pro Yakyuu King 2 leaves 160 bytes of garbage data in final page.
- Nushi Tsuri 64 leaves 70 bytes and 116 bytes of garbage data in its _only_ page. Two different sections. When note is first created, the entire page is entirely uninitialized.

## blah

- http://n64.icequake.net/mirror/64scener.parodius.com/tools/nfo/obs-eve3.txt
- http://n64.icequake.net/mirror/64scener.parodius.com/tools/nfo/memconv.txt
- http://n64.icequake.net/mirror/64scener.parodius.com/tools/nfo/mpk2n64.txt
