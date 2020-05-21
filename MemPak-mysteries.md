# MemPak mysteries

**MPKEdit** already works extremely well. It can read and edit any valid MPK file, and even fixes corruption problems. The only tangible room for improvement here is to be able to repair `IndexTable` problems as good or better as libultra.

However one overlooked area is how to represent the initial state of the data. All emulators create the exact same initial file for MPK saves, and they leave in information that indicates it underwent a repair operation. But this is not how the data was formatted in the factory.

I think it would be useful to try to figure out what the original contents were. Both historically important, since it would be preserving something that time would make more difficult to determine (when all paks die out, etc.). And simply more pedantically correct, even if it doesn't impact the games.

Official information on this is sparse, and the actual implementation is loose, with many bytes seemingly unused. Theoretically, we can write **anything** in the "serial number" area and "label area" and games won't give a damn. But it makes logical sense to try and match what originally came out of the production lines.