## TODO
* (Very High priority) Fix note sort bug.. can't drag to empty slots when they're shown. Did I not test that?
* (Very High priority) Make comment box larger, or at least resizable; feels too small to read anything of value.
* (Very High priority) Add timestamp support to the MPK Block format.
* (Medium priority) Fix bug in pixicon - top right pixel is missing.
* (Medium priority) More robust NoteName editing (deal with extension issue.)
* (Medium priority) Do a direct libultra port for comparing parsing results. Could be very insightful.
  * Design test cases that libultra can repair but not MPKEdit. Improve `checkIndexes`.
* (Very High priority) Option to put timestamp in filenames instead of hash. I find it actually more useful.
* (High priority) Add way to change region of a save file.
* (Low priority) `IndexTable` Defrag (Rebuild) and Randomize (for debugging purposes/fun).
* (Low priority) Improve the `IndexTable` diagrams a bit, with opacity and mouseover stuff.
* (Low priority) Attempt 'emulator detection' of MPK files. i.e. display a message if the file originates from emulator. DexDrive too maybe.
  * Just for fun. I abandoned the idea of using flags to store that info in note files, and its not reliable anyway.

Honestly everything below here is pretty unimportant or not good enough to do.

---- 

## TODO (Old)
* (Medium priority) Develop heuristic detection ASCII GameCode/Company Code. Typically check if bit 7 is set. If check fails, display the hex as monospace text instead, e.g. DEADBEEF. This is simply to allow undocumented homebrew stuff to not look ugly.
* (High priority) Add Note export to the detail modal. Not hugely important but seems like quality of life improvement.
* (High priority) Incorporate deviceid bit check, and '01' bank check. **This is possibly unnecessary if I do the libultra port first**.
  * Think about skipping the ID check entirely. Some MPK files can have a corrupt ID, but are recoverable. Perhaps a prompt such as "This 
file appears corrupt, but may be repairable. Attempt repair?"

----

## TODO (Low priority)
* (Low priority) GameTests battery: Go through games and see how they react to changes to ID header bits. Possibly unnecessary now.
* (High priority) GameTests battery: Game note tests (Data Constraints, [Duplicate data use between notes](https://github.com/bryc/mempak/issues/8), etc.)
* (Low priority) Heuristics for mismatched DexDrive comments. Some files may have mismatched comments, such as wwf_no_mercy_caw_b.N64. It may be possible to find unused comments and apply them to existing save data. I'll need to first find all the affected files.

## Idea box (Super low priority)
* (Low priority but interesting) Note name _beautify_ database, e.g. `ASB '99 ROSTER` > `All-Star Baseball 99: Roster` or `DKRACING-TIMES` > `Diddy Kong Racing: Track records`. This would be tedious.
* (Low priority) Drag (or copy/paste) notes between MPKEdit instances. Could be useful, but is it even possible?
* (Low priority) Hex view: Display save data as raw hex/ascii. **Currently done for note table data**
  * Per-game data parsing engine for displaying save variable contents.
* (Medium priority) Allow user to specify/modify output filename. Not really an issue if the user already supplies a MPK file. Perhaps, specify the name for "New.mpk" on launch?

# Main Tasks

## Automatic ID repair

*This issue will likely be resolved by studying libultra decomp and doing a custom port/full analysis.*

Two users have shown examples of MPK files which do not load in MPKEdit, yet are able to repair the data on a real game. This happens because MPKEdit rejects any MPK files which fail all four checksums. On the other hand, the games provide a last ditch option to 'repair' or 'reformat' the pak, also providing a warning to indicate that data may be lost.

MPKEdit aims to do everything as correctly as possible, and so blindly taking a risk like that would be against the design philosophy. Not to mention, I don't want to concern the user with making such a choice unless absolutely necessary. There are already parts of MPKEdit that silently repair minor issues; the user doesn't need to be concerned about operations that are necessary and 100% risk-free.

In any case, this issue appears relatively common, and it's not even the first time I've heard of a corrupt ID block getting in the way of valid data. So it looks like this issue should be fixed.

The question then becomes, how can I detect this situation, and silently repair the ID block? It can't be too complicated or deeply nested in parsing logic; this is still the initial line of defense; and it has to be rock solid, as we don't want to let any invalid files in. So what are our options?

I previously considered the parity of the ID blocks, but this doesn't appear universally reliable. The solution would have to be 100% reliable. There only seems to be one good option...

#### IndexTable sanity

The IndexTable's structure is specific enough that it follows certain rules, that we may be able to exploit here.

![image](https://user-images.githubusercontent.com/1408749/129498556-fb9abee7-36db-49ac-9c2a-16f4030fdd29.png)

In general, all the `00`s that are highlighted green _must be zero_. And because there's a backup of the IndexTable, we can do this test twice. Testing for the existence of 246 zero bytes in specific locations is likely an extremely good sanity check. And as a cherry on top, we can also verify the IndexTable checksums during the same process.

This seems to be the best option. Although there is one buggy DexDrive file that will fail this (1 out of ~500, so it's quite rare), so I'd have to look into that as well.

## RetroArch Mupen64Plus-Next .SRM Support

_Update Dec 1 2022: I decided I will keep **only basic .SRM support**. EEPROM/SRAM is stripped, and only the first MPK can be seen/edited. A full solution will be more complicated than I care to do it. The main intention is to at least be able to extract note files._

_Current status: I implemented basic .SRM support, however MPKEdit will strip away EEPROM, SRAM, etc. Some games may use both native and MPK, so a complete solution should be done next. Also, there seems to be an issue regarding comments being lost._

RetroArch's Mupen64Plus-Next emulator saves a single 290 KiB `.srm` file for each game. This file allocates memory for all possible save data, even if the game does not support one or the other. Here's the structure:

Type | Offset | Size
---- | ------ | ----
EEPROM | 0 | 2048
MPK P1 | 2048 | 32768
MPK P2 | 34816 | 32768
MPK P3 | 67584 | 32768
MPK P4 | 100352 | 32768
SRAM | 133120 | 32768
FLASH | 165888 | 131072

### A proposal for enhanced MPK4 support...

**This is mostly theoretical stuff and would rely on a full SRM implementation. Unlikely to bother.**

The primary focus is MPKEdit is to read and write single 32 KiB .MPK files. The DexDrive format is supported for import-only, because it can be easily converted to a plain .MPK. Similar to .SRM, MPK4 format used by Raphnet contains 4 paks in one, and is currently supported by simply loading the first pak. This of course means an MPK4 that only has pak data in port 2-4 cannot be read.

MPKEdit is not going to support '4 controllers' at once, because it's not an emulator. The best I can do is a**llow choosing which port (1-4) to load**. and the chosen port will be the port that gets updated.  Alternatively, one may be able to **switch between banks on-the-fly**.

Luckily, detection is not an impossible task.

- If a file's size is exactly 131072 bytes, we assume it contains 4 independent structures.
- If a file's size is exactly 165888 bytes, we assume it is .SRM

However, some substantial modifications will be needed to properly support both .SRM and MPK4.