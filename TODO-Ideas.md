## Immediate
* **Code clean-up/refactor**
* [[Test games|Game tests]] and figure out remaining parts of MPK format
* Look into UTF-8 comment support for note files. 
* Find out a good way to add comments to .MPK files, or a new format/extension to use.
* Note title renaming (Advanced feature)
* <s>Design/implement new note format with comment support</s>
* <s>Fix CSS alignment issue</s>

## Game Testing stuff
* Figure out what unused header areas does.
* Game testing - collect data on game behaviours (concurrently with issue 4)
* Investigate [issue 4](https://github.com/bryc/mempak/issues/4) - follow N64 lib functions closely (study it)
* Investigate [issue 8](https://github.com/bryc/mempak/issues/8) - duplicate note entry behaviour
* MPK/DexDrive/note archive

## Ideas
* Verbose file debugging (plan exactly how it should be done)
* Allow user to specify output filename
* Undo support
* Themes
* Drag (or copy/paste) notes between MPKEdit instances
* [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14). Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* Hex view: Display save data as raw hex/ascii. **Currently implemented for note table data**
* Import (replace) raw save data ([issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080))
* Save as DexDrive .n64 (probably wont do this).
* Show in Config if file opened is DexDrive file and how many comments were found within it.
* Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of load entire thing?