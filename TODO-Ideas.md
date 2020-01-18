## TODO (2020)
* (High priority) [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14).
  * Likely going to be a separate mode, as that is most efficient.
  * Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* (Medium priority) Add Note title renaming (advanced feature, for debugging purposes)
  * Just a JS command thing maybe for testing MPKs with strange Note Names.
* Finish gametesting to gain insight into remaining behaviors of MPK format (note entry bits, checksummed header bit, edge cases such as [issue 8](https://github.com/bryc/mempak/issues/8))
* Reverse engineer the libultra code for: 1) NoteEntry writing 2) Checksummed header writing 3) IndexTable writing. 4) Parsing/Repairing, etc.
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
* Per-game data parsing engine for displaying save variable contents.
* (Medium priority) IndexTable Defrag (Rebuild) and Randomize (for debugging purposes)

* Add a config setting which sets "raw" data export as the default.

## TODO
<!-- * Default to MPKNote format for all note exports. Add option to use Raw files if no comment is present. -->
* Code clean-up (always going to be an issue I guess)
* More refactoring/optimization & Variable renaming (prefer ES6)
    * Test and rewrite checkIndexes.

## Ideas
* Able to save notes in internal web browser database, retrieve saves from it.
* Load a note when a "Note info" window is open: Replace data if gameID is same (Ask for confirmation). Support Raw save data. ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))
* (Low priority) Show in Config if file opened is DexDrive file and how many comments were found within it.
* (Medium-Low priority) Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing.
* (Medium-Low priority) Drag (or copy/paste) notes between MPKEdit instances
* Themes (Dark Theme etc.)
* (Low priority but interesting) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* Flexible and verbose, configurable debug output (plan exactly how it should be done) (High priority)
* Allow user to specify/modify output filename. Aka "Save As".
* (Very low priority) Undo support (Undo a delete, etc.)
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool.