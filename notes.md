These are notes for the refactor. In general, I'm going to be reviewing every line of code, checking for any errors, or ways to optimize and improve the code's structure and readability. I need to add comments badly, so I will be commenting the code heavily.

## Better Debug output

Debugging is a mess right now. I want to unify all debugging `console.log` calls, categorize them, and let the debug output be configured in the settings (Log level).

Also, I'd like to look into a more cleaner solution than `curfile` in **parser.js**. It's only used for debug logs, and it's been repurposed for detecting whether **the current parsed file is a newly opened file**. I'd like to find a better solution for both. 

Also, It would be nice to be able to disable debug logs when parsing an already-opened file (i.e. deleting notes, adding notes).

## DnD update

Look into the status with DnD overlays. There is a bug in Firefox still. Is there any new method for this?

## <s>Pixicon</s>

<s>Pixicon is still technically not finished and the updated version differs from whatever version I committed last. It's also minified. I need to finalize pixicon, optimize it, and implement the final version to MPKEdit.</s>

## Modals

The modals (popup windows) need to be cleaned up visually, and there are additional features planned for these. I had already wanted to refactor MPKEdit before implementing modals, so I may have been careless when adding the code - will need attention. Making it look pretty and adding features should be done later, when its implemented properly. 

## <s>Chrome App</s>

<s>I haven't tested the Chrome App since many updates. I should test and make sure everything's working and visually acceptable. The Chrome App code will eventually need to be ported over to NW.js or something.</s>

## Make sure MPKEdit doesn't crash when missing non-essential modules.

Such as fsys.js, codedb.js, FileSaver.min.js...

## ES6 Modules

ES6 now has `import` and `export`... I should look into its suitability for updating my current module pattern. Perhaps consider other patterns as well. CommonJS is a big name for this. 

****

## Reverse engineering of libultra methods

See [[disasm]].

The goal of this project was always to understand as much as possible how the MPK filesystem works. With the little information available, I had to fill in many gaps of knowledge. MPKEdit is the result. As it is now, it works very reliably, even being able to recalculate header checksum. But it lacks some repair functions that libultra provides, such as being able to salvage correct data from a corrupted file.

There are other parts that I need to reverse engineer to figure out:

1. IndexTable has some empty data before the first `00 03` marker. Some DexDrive files strangely stored data in there. I need to figure out if it's ever actually used or not.
2. Label area and checksum blocks - It would be nice to see where the `0x81` comes from, where `FF FF FF FF` and the random pakId comes from, as well as any configuration bits in there. Confirmation of whether the label area can be safely written to would be helpful. 
3. NoteEntry table - The strange `0x02` bit that is required, and all the other bits that vary wildly. Also of interest is the specific handling of the three null bytes.
4. The repair functions. I would like to implement my own analogues of libultra's repair functions, perhaps surpassing its ability.

This will require a lot of work, and is a project unto itself. I will be having to use a debugger, setting breakpoints, isolating entire routines in MIPS assembly, and analyzing them. Might have to actually learn MIPS this time and even assemble ROMs. Would also help if I go through all n64 developer files, specifically getting the libultra binary to analyze.  I should probably do the Mario XOR thing first.