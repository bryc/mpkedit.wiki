## MemPak initialization

Using a real N64, I tested the MemPak initialization/repair functions that are built into N64 games. First I overwrite the controller pak with all `FF` bytes, and ran a game. It typically detects that the pak is corrupt and offers to repair it in various ways. I can then check the data that has been written, and seeing which bytes turned to `00`, what parts of the MemPak had been addressed.

Games differ in how they do this. Some games automatically repair the mempak with no input, some ask you to confirm. Some insert a save file all by itself without your knowledge at the very beginning of booting. For now I tested 40 games where Controller Pak was a secondary save (like Perfect Dark, Blast Corps or Crusin' USA) and determined a couple different variant output types:

GAME | TYPE
---- | ----
Turok |
ExciteBike64 |
KobeBryant|
PerfectDark|
BigMountain2000|
BlastCorps|
Bomberman64|
Bomberman64SecondAttack|
CrusinUSA|
FightersDestiny|
GT64|
KillerInstinctGold|
MarioKart64|
MultiRaceChampionShip|
PennyRacer|
WaveRace64|
DiddyKongRacing|
WWFNoMercy|
NewTetris|
WrestleMania2000|
Armorines|
Doom64|
BanjoKazooie|
ExtremeG|
ExtremeG2|
Gex64|
MortalKombatMyth|
NightmareCreatures|
Quake64|
Rampage2UniversalTour|
Rush2|
SCARS|
SanfranciscoRush|
Vigilante8|


1. Standard initialization and most common. Each game essentially does the same thing: (Page 0) generate and write a pak ID, calculate and write checksum, then copy to all checksum slots. (Page 1 & 2) initialize all INODE tables and calculate checksum and write 8-bit inode checksum. Only portions of the note table were overwritten (seen below). No note entries were written. 

2. Initially, only the first page (Page 0 aka header block) is written. Upon continuing the game, the other data is eventually written. However, the final output appears to overwrite the entire Note table with `00`, unlike how it is done in [1]. This break between initialization steps could mean that separate functions are used to init different sections of the mempak, but only specific games pause between those steps. However the final output being different than [1] doesn't support this too well, unless these specific games all used the same codebase for mempak functions. 

3. Similar to the final output of [2], however there is no intermediate pause (at least from my observations).  Examples include: Excitebike 64, Bomberman 64: Second Attack, Rampage 2: Universal Tour

4. ExtremeG and ExtremeG2 outlier. These two games react like [1], however the first note entry is completely overwritten with `00` (like in [2]), while all other note entries are like [1], where only portions of the note entry are written. Also, it appears to write the inode checksum as a 16-bit number (ie. `00 71`) unlike [1], which writes only the `71` in `FF 71`. 
5. Wrote Note save data automatically: SCARS, Perfect Dark


_It is interesting to note that Banjo-Kazooie also interacts with the Controller Pak and initializes its data as per [2], despite having any official support for the device. It could have been that the Controller Pak was originally planned to be used before switching to EEPROM, and they left some of the Controller Pak functions in the game._

## Visual example

First lets look at **page 0** as its the same in all examples. Keep in mind that `FF` essentially indicates that nothing was written to those bytes.

a. The very first byte is written as `81`.  As far as I know this has no real function. It doesn't have to be there, but the games write it anyway.
b. The `912AB841` appears to be a randomly generated controller pak ID number. It's different each time a pak is initialized, even on the same game.
c. There's two separate entities on this line (technically three since the checksum is in two parts). First, the `01` is written, and I am unaware of its function. If one of the adjacent bytes is also `01`, the pak is oddly regarded as **full**. The `4B5F` and `B493` are the checksums regarding the previous 28 bytes (offset `0x20` to `0x3B`), including all pre-set FF bytes.

The remaining sections are just identical copies of the first checksum block.

```
81 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF [a]
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF 91 2A B8 41 FF FF FF FF FF FF FF FF [b]
FF FF FF FF FF FF FF FF FF FF 01 FF 4B 5F B4 93 [c]
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF 91 2A B8 41 FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF 01 FF 4B 5F B4 93
FF FF FF FF 91 2A B8 41 FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF 01 FF 4B 5F B4 93
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF 91 2A B8 41 FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF 01 FF 4B 5F B4 93
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
```

### Next we shall look at the INODE table.

In the example below,  we see that all INODE entries are written as `00 03`, all 123 I believe. This reinforces the belief that the first byte of an INODE entry must be 00 (IIRC, stuff fails if its not `00`).

The checksum byte at offset 2 (`0x71`) also appears to be a 8-bit checksum. It is calculated by overflow so this makes sense, but its interesting to see that the first byte is not touched. _Oddly this doesn't occur in ExtremeG or ExtremeG2, which appear to write the first byte as `00`, possibly indicating a 16-bit integer write._

The area where there is a long string of untouched FFs so far has no known use from previous observations, and these results seem to reflect that lack of usage here.
```
FF 71 FF FF FF FF FF FF FF FF 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
00 03 00 03 00 03 00 03 00 03 00 03 00 03 00 03
``` 

It is worth mentioning that PJ64, Mupen64 and cen64 all incorrectly write `00 03` past where it should end. I'm not sure where this practice comes from, but it ends up being garbage data placed in both the Note table and the game save sectors.


### Finally the Note table

```
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
00 00 00 00 00 00 00 00 00 FF 00 00 FF FF FF FF
```

The above hexdump is an example of Type 1 initialization data. 

It appears to write `00` in the following fields: gameCode (4) publisherCode (2) firstINODE (2) unknown thing (1). then it skips one byte (that is sometimes used by games!), then writes (2) bytes of unknown data, that are almost always `00 00` in wild save files. Quite interesting, I once suspected that those bits MUST be `00 00`, but was wary of that assumption being wrong, despite it never being used I think.

The noteName and noteExtension are completely untouched, kept as FF's. However in some variants, these are also initialized to 00, making the entire note table `00`. ExtremeG and ExtremeG2 are unique in that only the first not entry is completely initialized as `00`, while the other 15 are initialized in the first way.

Some games save data to the first free note available without your consent. In the two below examples, there are some major differences in how the games handle offset `0x08` and `0x09`.

SCARS:

```4E 43 53 45 34 31 00 05 82 2B 00 00 00 00 00 00 2C 1C 1A 2B 2C 0F 2C 1A 2F 1E 0F 20 1A 26 1E 00```

Perfect Dark:

```4E 50 44 45 34 59 00 05 02 00 00 00 00 00 00 00 29 1E 2B 1F 1E 1C 2D 0F 1D 1A 2B 24 00 00 00 00```