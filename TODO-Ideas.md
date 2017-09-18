## TODO
* Test games to determine remaining behaviors of MPK format (note entry bits, checksummed header bit, edge cases such as [issue 8](https://github.com/bryc/mempak/issues/8))
* Code clean-up/refactor
* Try to match the N64 lib functions closely (such as parsing, repairing etc)
* Randomized/standard `PakId` for newly generated MPK data.
* Add Note title renaming (advanced feature)
* <s>UTF-8 support for comments (note files + MPK)</s>
* <s>Append comments to .MPK files: test implementation on emulators (Use TextEncoder/TextDecoder API)</s>

## Ideas
* Drag (or copy/paste) notes between MPKEdit instances
* [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14). Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* Verbose, configurable debug output (plan exactly how it should be done)
* Show in Config if file opened is DexDrive file and how many comments were found within it.
* Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing.
* Import (replace) raw save data ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))
* Undo support
* Themes
* Allow user to specify output filename
* Hex view: Display save data as raw hex/ascii. **Currently implemented for note table data**
* Save as DexDrive .n64 (probably wont do this).
* Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* MPK/DexDrive/note archive