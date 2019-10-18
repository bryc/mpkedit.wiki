## TODO
<!-- * Default to MPKNote format for all note exports. Add option to use Raw files if no comment is present. -->
* Code clean-up
* Implement new [raw note import routine](https://github.com/bryc/mempak/issues/12#issuecomment-469005407).
* Add option that enables a second button for saving raw notes without holding CTRL.
* More refactoring/optimization & Variable renaming (prefer ES6)
    * Test and rewrite checkIndexes.
* Finish gametesting to gain insight into remaining behaviors of MPK format (note entry bits, checksummed header bit, edge cases such as [issue 8](https://github.com/bryc/mempak/issues/8))
* Reverse engineer the libultra code for: 1) NoteEntry writing 2) Checksummed header writing 3) IndexTable writing. 

## Ideas
* Able to save notes in internal database.
* Lightweight tooltip library.
* Flexible and verbose, configurable debug output (plan exactly how it should be done) (High priority)
* (Medium priority) [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14). Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* IndexTable Defrag and Randomize (Medium priority)
* (Medium priority) Add Note title renaming (advanced feature)
* (Medium priority) Drag (or copy/paste) notes between MPKEdit instances
* (Medium priority) Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing.
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
* Load a note when a "Note info" window is open: Replace data if gameID is same (Ask for confirmation). Support Raw save data. ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))
* Match the N64 lib functions closely (specifically on repairing and parsing, etc.)

* Themes
* Allow user to specify/modify output filename
* (Low priority) Show in Config if file opened is DexDrive file and how many comments were found within it.
* (Low priority) Undo support (Undo a delete, etc.)
* (Very Low priority) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool.