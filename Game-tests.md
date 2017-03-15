_Note: This page is a WIP. 0x8:1 refers to a bit in the checksummed header that has an effect in-game (trying to figure out what exactly). This page basically documents different behaviours shown in various circumstances. Should add screenshots and more concise info. A glossary would also be nice._

1. How many notes can be saved to a single MPK? (Something else to consider)

<!-- DUKE ZERO HOUR, ROAD RASH 64 -->
# General rules
* gameCode and publisherCode cannot be `00 00 00 00`

## Buck Bumble
    4E 42 4C 45 34 31 00 05 82 02 00 00 00 00 00 00
    1B 2E 1C 24 0F 1B 2E 26 1B 25 1E 00 00 00 00 00

gameCode|publisherCode|0x8:1|noteName
---|---|---|---
**Must** be `NBLE` |**Must** be `41`|Must be set<br>(Corrupt/Damaged Error)|`noteName` cannot change

* Only reads first NBLE note; ignores others
* All 4 bytes of `noteName` extension must be `00`
* MemPak menu shows only first character of extension

## Gex 3: Deep Cover Gecko
    4E 58 33 45 34 5A 00 05 02 03 00 00 00 00 00 00
    20 1E 31 13 3E 0F 0F 0F 0F 0F 0F 0F 0F 0F 0F 00

gameCode|publisherCode|0x8:1|noteName
---|---|---|---
ignored|ignored|Must be set<br>(Fails to load save)|`noteName` must start with 'GEX3:'
<!-- Does Gex 3 truly ignore the general rule at the top? -->

## Turok: Dinosaur Hunter
    4E 54 55 45 35 31 00 05 02 00 00 00 1A 00 00 00
    2D 2E 2B 28 24 0F 25 2F 25 0F 11 00 00 00 00 00

gameCode|publisherCode|0x8:1|noteName
---|---|---|---
**Must** be `NTUE` |**Must** be `51`|Must be set<br>("Error: Game Not Loaded")|Can be anything

* MemPak menu shows only first character of extension.