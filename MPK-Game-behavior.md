This document describes how games interpret the Note data, one criteria at a time, including any notable differences between games.

## `00 00 00 00` Game Code & `00 00` Publisher Code

Libultra will erase any Note that has a null game code or publisher code. At least one bit is required in both fields to avoid this. Normally this should never occur in an MPK dump, as it effectively causes save data to be erased without even prompting the user to 'repair Controller Pak'.

Strangely, there is a single occurrence of this in the wild. On GameFAQs there is a [DexDrive save](https://www.gamefaqs.com/n64/470189-tony-hawks-pro-skater-2/saves/1163) for Tony Hawk's Pro Skater 2 that contains both `00 00 00 00` and `00 00`. This causes the data to be erased upon boot, but _it is repairable_ if the game code and publisher code is manually replaced with the correct values `4E 54 51 45` and `35 32` respectively.

As another example, the publisher code used in Wave Race 64 is `00 01` and contains only a single bit set. This was a goof on the developers, as the publisher code for Nintendo in other games is `01` in ASCII (`30 31` in hex). If the publisher code is changed to `00 00`, the save data is erased as expected. Also interesting: Wave Race 64's Note uses the Japanese game code even on the American version.