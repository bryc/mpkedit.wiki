## TODO (2020)
* (High priority) Fix bug in pixicon - top right pixel is missing.
* (High priority) Add way to change region of a save file.
* (High priority) Add support for RetroArch SRM file somehow (they're weird)
* (High priority) Emulator/DexDrive etc. detection heuristics, for adding that information to Note Info window.
* (High priority) [Note table re-ordering by drag/drop](https://github.com/bryc/mempak/issues/14).
  * Likely going to be a separate mode, as that is most practical.
  * Consider accidental operations, drag conflicts and data integrity with respect to all display modes.
* (High priority) GameTests: Game note tests (Data Constraints, [Duplicate data use between notes](https://github.com/bryc/mempak/issues/8), etc.)
* (High priority) Improved ability to repair/parse `IndexTable` as good or better as libultra.
  * Design test cases that libultra can repair but not MPKEdit. Improve `checkIndexes`.
  * `IndexTable` Defrag (Rebuild) and Randomize (for debugging purposes/fun).
* (Medium priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
  * Per-game data parsing engine for displaying save variable contents.
* (Medium priority) Heuristics for existing DexDrive comments that aren't perfectly matched to a note (wwf_no_mercy_caw_b.N64, etc). Find all the affected files, and see if an automated solution can be applied.
* (Medium priority) Add Note title renaming (advanced feature, for debugging purposes) - JS console command.
* (Low priority) Graceful fallback for custom hex GameCode / Company Code. (Detect printable ASCII). Only affects future unknown homebrew type things.
* (Low priority) GameTests: Checksummed header bits (See how games react to various differences in the ID header)

## Ideas
* (Medium priority) Themes (Dark Theme etc.) - Would require a lot of CSS trickery, may end up using CSS variables. But could help make the CSS robust.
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
* (Low priority) Reverse engineer the libultra code for: 1) Unknown bits/garbage data, other misc things. Low priority since there's nothing really important to RE - it's mostly studying unused bits, which wont improve MPKEdit.

--------------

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

## Abandoned ideas
* Import a note to a specific slot when a "Note info" window is open. Support Raw save data.
* (Medium priority) Show DexDrive stats in config or somewhere.
* (Very Low priority) Automatic game box/cart art. Copyright may be an issue, as well as a highly inflated size. But would be possible and very cool. Perhaps using WebP spritesheets? 32x32 each cover ... 1024x512 could store all games. But would be low quality. Probably won't ever do this.
* (Very Low priority) Able to save notes in internal web browser database, retrieve saves from it. Would be a lot of work, and would take a lot of space. Probably best to use IndexedDB for this rather than LocalStorage.
* (Very Low priority) Flexible and verbose, configurable debug output - This would require a Rewrite of the whole app. I have enough debug info for now.


## Game test notes
### Blast Corps (NoteTable bit flags)
I played some sessions of Blast Corps (U), capturing the save data each time. I wanted to investigate the NoteTable's *bit flag section*. I had examples of third-party save files of Blast Corps (U) with the following list of values `3A 58`, `82 2E`, `02 B7`, `02 D9`, `02 97`, `02 2D`. However, in my data the first save slot remained unchanged at `02 00` while the latter three empty save slots remained unchanged at `02 03`. This would suggest that at least the NTSC version of the game doesn't rapidly change this value during normal gameplay. This does confirm however that `02 03` is created by the game, and `03` byte is either unknown,  or garbage data. Prior understanding suggests that the `03` byte can be removed without ill effects. I'm left wondering if playing slots 2-4, would it switch to `00` at any point? Or if forced to `00`, would it switch back to `03`?

### List of strange usage of status bytes

The NoteEntry, known as the `__OSDir` struct in libultra, contains 4 odd bytes. `u8 status`, `u8 reserved` and `u16 datasum`. The datasum is almost always 0, in fact it usually overwrites with 0 upon each write. The first byte, the status byte, contains known functionality. The `0x02` bit must be set for save data to be valid, it is a single bit which determines if that slot contains existing data. There is no known function for any other bits, in either the status byte or the reserved byte.

However, by examining games, we see that games tend to write more than just the expected `02 00` to these bytes. Here is a list of oddities I have verified:

Game | Code
---- | ----
California Speed (U) | `47 11`
Dual Heroes (U) | `80 02` (Before Name) / `82 02` (After Name)<br>Status bit is written after unknown bits
Buck Bumble (U) | `82 02`
Knockout Kings 2000 (U) | `82 03`
Bomberman 64 (U) | `82 04`
Mystical Ninja Starring Goemen (U) | `82 04`
Penny Racers (U) | `82 06` (Custom Track)
All-Star Baseball 99 (U) | `82 07`
Quake II (U) | `82 07` (Setup)
Power Rangers (U) | `82 09`
Quest 64 (U) | `82 09`
Space Invaders (U) | `82 09`
Top Gear Hyper Bike (U) | `82 09`
Bust-A-Move 2 (U) | `82 0A`
Namco Museum (U) | `82 0A`
Twisted Edge Snowboarding | `02 03` (Menu) / `02 00` (Game) / `82 0A` (Ghost)
Road Rash 64 (U) | `82 0B`
Shadowgate 64 (U) | `82 0B`
Ogre Battle 64 (U) | `82 0C`
Ready 2 Rumble: Round 2 (U) | `82 0E`
BattleTanx: Global Assault (U) | `82 10`
Hercules (U) | `82 10`
WinBack (U) | `82 12`
Hot Wheels Turbo Racing (U) | `82 12`
Sarge's Heroes (U) | `82 14`
Deadly Arts (U) | `82 15` (Character) / `02 03` (System-PakMenu) / `02 00` (Character-PakMenu)
Vigilante 8 (U) | `82 19`
Duke Nukem 64 (U) | `82 2A`
Polaris SnoCross (U) | `82 38`
Turok: Rage Wars (U) | `CE 0C`
Gauntlet Legends (U) | `E2 3F`
Mortal Kombat 4 (U) | `FF FC`
Wetrix (U) | `02 71`
Turok: Dinosaur Hunter (U) | `02 00`, however `FF 23` after resaving file
Blast Corps (U) | `02 00` / `02 03`
Sarge's Heroes 2 (U) | `02 00`
Cruisin USA (U) | `02 00`
007: TWINE (U) | `02 03`
Fighting Force (U) | `02 03` (Ingame + Menus)
Forsaken 64 (U) | `02 03`
Hybrid Heaven (U) | `02 03`
Spider-Man (U) | `02 03`
Toy Story 2 (U) | `02 03`
