## TODO
* Test games to determine remaining behaviors of MPK format (note entry bits, checksummed header bit, edge cases such as [issue 8](https://github.com/bryc/mempak/issues/8))
* Code clean-up/refactor
* Fix bug in HTML entities code for multiple occurances in comments. `function fixHTML(r) {return r.replace(/&/g,"&amp;").replace(/"/g,"&quot;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/'/g,"&apos;");`

## Ideas
* (Medium priority) [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14). Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* (Medium priority) Add Note title renaming (advanced feature)
* (Medium priority) Drag (or copy/paste) notes between MPKEdit instances
* (Medium priority) Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing.
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
* Load a note when a "Note info" window is open: Replace data if gameID is same (Ask for confirmation). Support Raw save data. ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))
* Match the N64 lib functions closely (specifically on repairing and parsing, etc.)
* Flexible and verbose, configurable debug output (plan exactly how it should be done)
* Themes
* Allow user to specify/modify output filename
* (Low priority) Show in Config if file opened is DexDrive file and how many comments were found within it.
* (Low priority) Undo support (Undo a delete, etc.)
* (Very Low priority) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool.