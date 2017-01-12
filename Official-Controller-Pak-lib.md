## MemPak initialization

Using a real N64, I tested the MemPak initialization/repair functions that are built into N64 games. First I overwrite the controller pak with all `FF` bytes, and ran a game. It typically detects that the pak is corrupt and offers to repair it in various ways. I can then check the data that has been written, and seeing which FFs turned to 00, what parts of the MemPak had been addressed.

Games differ in how they do this. Some games automatically repair the mempak with no input, some ask you to confirm. Some insert a save file all by itself without your knowledge at the very beginning of booting. For now I tested 40 games where Controller Pak was a secondary save (like Perfect Dark, Blast Corps or Crusin' USA) and determined a couple different variant output types:

1. 
- 
- 
- 
- 
- 



1. Standard initialization and most common. Each game essentially does the same thing: (Page 0) generate and write a pak ID, calculate and write checksum, then copy to all checksum slots. (Page 1 & 2) initialize all INODE tables and calculate checksum and write 8-bit inode checksum. Only portions of the note table were overwritten (seen below). No note entries were written. 

2. Initially, only the first page (Page 0 aka header block) is written. Upon continuing the game, the other data is eventually written. However, the final output appears to overwrite the entire Note table with `00`, unlike how it is done in [1]. This break between initialization steps could mean that separate functions are used to init different sections of the mempak, but only specific games pause between those steps. However the final output being different than [1] doesn't support this too well, unless these specific games all used the same codebase for mempak functions. 

3. Similar to the final output of [2], however there is no intermediate pause (at least from my observations).  Examples include: Excitebike 64, Bomberman 64: Second Attack, Rampage 2: Universal Tour

4. ExtremeG and ExtremeG2 outlier. These two games react like [1], however the first note entry is completely overwritten with `00` (like in [2]), while all other note entries are like [1], where only portions of the note entry are written. Also, it appears to write the inode checksum as a 16-bit number (ie. `00 71`) unlike [1], which writes only the `71` in `FF 71`. 
5. Wrote Note save data automatically: SCARS, Perfect Dark


It is interesting to note that Banjo-Kazooie also interacts with the Controller Pak and initializes its data as per [2], despite having any official support for the device. It could have been that the Controller Pak was originally planned to be used before switching to EEPROM, and they left some of the Controller Pak functions in the game.