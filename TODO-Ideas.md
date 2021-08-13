

## TODO (2021)
* (High priority) Fix Bug: Comments don't load in RetroArch format.
* (High priority) Fix Bug: Reorder notes don't reorder comments as well.
* (High priority) Incorporate deviceid bit check, and '01' bank check.
* * Think about skipping the ID check entirely. Some MPK files can have a corrupt ID, but are recoverable. Perhaps a prompt such as "This file appears corrupt, but may be repairable. Attempt repair?"
* (High priority) Add way to change region of a save file.
* (High priority) Add support for RetroArch SRM file somehow (they're weird)
* (High priority) Fix bug in pixicon - top right pixel is missing.
* (Med priority) Add a filename `prompt()`, allowing the user to set filename. Default to normal names, but allow user to change the name.
* (Med priority) Explore Emulator/DexDrive etc. detection heuristics, for adding that information to Note Info window.

----
* (High priority) Improved ability to repair/parse `IndexTable` as good or better as libultra.
  * Design test cases that libultra can repair but not MPKEdit. Improve `checkIndexes`.
  * `IndexTable` Defrag (Rebuild) and Randomize (for debugging purposes/fun).
* (High priority) GameTests: Game note tests (Data Constraints, [Duplicate data use between notes](https://github.com/bryc/mempak/issues/8), etc.)



## RetroArch .srm support

Note: Already added basic support. Some issues need ironing out regarding comments. Also, I need to think about games which may have EEPROM, SRAM, or Flash in addition to MPK. I don't want to worry about the pak slots 3-4 for now.

RetroArch's Mupen64Plus-Next emulator saves a single 290 KiB `.srm` file for each game. This file contains allocated memory for all possible save data, even if the game does not support one or the other. Here's the layout:

Type | Offset | Size
---- | ------ | ----
EEPROM | 0 | 2048
MPK P1 | 2048 | 32768
MPK P2 | 34816 | 32768
MPK P3 | 67584 | 32768
MPK P4 | 100352 | 32768
SRAM | 133120 | 32768
FLASH | 165888 | 131072

The primary focus is MPKEdit is to read and write single 32 KiB .MPK files. The DexDrive format is supported for import-only, because it can be easily converted to a plain .MPK. The MPK4 format contains 4 paks in one, and is currently supported by simply loading the first pak. This of course means an MPK4 that only has pak data in port 2-4 cannot be read.

MPKEdit is not going to support '4 controllers' at once, because it's not an emulator. The best I can do is allow choosing which port (1-4) to load. and the chosen port will be the port that gets updated.

Mupen64Plus-NX's format adds additional complexity because it contains EEPROM, SRAM and FLASH. But it can be handled much in the same way as MPK4.

### MPK4 proposal

- If a file's size is exactly 131072 bytes, we assume it contains 4 independent structures.
- If a file's size is exactly 165888 bytes, we assume it is .SRM

----

* (Medium priority) Heuristics for existing DexDrive comments that aren't perfectly matched to a note (wwf_no_mercy_caw_b.N64, etc). Find all the affected files, and see if an automated solution can be applied.
* (Medium priority) Add Note title renaming (find a way to ensure user can only type or paste valid characters, find a way to handle NULs).






-----


## TODO (2020)
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
  * Per-game data parsing engine for displaying save variable contents.
* (Low priority) Graceful fallback for custom hex GameCode / Company Code. (Detect printable ASCII). Only affects future unknown homebrew type things.
* (Low priority) GameTests: Checksummed header bits (See how games react to various differences in the ID header)

## Ideas
<!-- * DONE - (Medium priority) Themes (Dark Theme etc.) - Would require a lot of CSS trickery, may end up using CSS variables. But could help make the CSS robust. -->
* (Low priority) Add support for MMF note files (isolated to v64jr users). Would be fun.
* (Very Low priority) Add support for Adaptoid note files. I was against it at first, but might be interesting to look at (it's heavily limited, however).
* (Medium-Low priority) Hold SHIFT or CTRL when loading a N64/MPK to import notes instead of replacing. Maybe add checkboxes for which notes to import?
* (Medium-Low priority) Drag (or copy/paste) notes between MPKEdit instances. Could be useful.
* (Low priority but interesting) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`
* (Very low priority) Undo support (Undo a delete, etc.) - this might be a big job for very little gain. Just don't click delete.
* (Very Low priority) Allow user to specify/modify output filename. Not really an issue if the user already supplies a MPK file. Perhaps, specify the name for "New.mpk" on launch?

## TODO (Heat death of the universe)
* Code clean-up (Always going to be an issue I guess)
  * Refactoring/optimization/Variable renaming (prefer ES6)

## Abandoned ideas
* Import a note to a specific slot when a "Note info" window is open. Support Raw save data.
* (Medium priority) Show DexDrive stats in config or somewhere.
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool. Perhaps using WebP spritesheets? 32x32 each cover ... 1024x512 could store all games. But would be low quality. Probably won't ever do this.
* (Very Low priority) Able to save notes in internal web browser database, retrieve saves from it. Would be a lot of work, and would take a lot of space. Probably best to use IndexedDB for this rather than LocalStorage.
* (Very Low priority) Flexible and verbose, configurable debug output - This would require a Rewrite of the whole app. I have enough debug info for now.