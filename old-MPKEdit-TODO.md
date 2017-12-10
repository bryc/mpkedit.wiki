```
TODO:

Look through app.js, state.js etc. Find shit to fix.
Clean up JS files.
Do thourough testing before moving on.

Logging is important. Do the console log shit. Separate the GUI, and clean it
up. See what can be done for extensions.



. A visualization of the INODE data, to gain an understanding of
how its doing its thing.


`````````````````. Disable prototype shit, use normal objects.
`````````````````. Move saveAS to its own file.
`````````````````. Rename js files!
`````````````````. Rename State.insert to State.insertNote ?
------------------------------------------------
. Rename  o to ofs or offset?
. Rename origin to reorderOrigin? or dragOrigin?
------------------------------------------------
. Hold SHIFT to re-order notes. Allow dragging notes outside browser?
. Create a Publisher ID database... ?
------------------
. Analysis: "Defrag"/Organize/Reorder the IndexTable
	OR... Reverse it, or Randomize it.
------------------
. An "info" page about the current MPK file? Statistics? "Reserved bits in file extension in use?"
------------------
.Load RAW save file into a specific Save slot
------------------
.Add full support for DexDrive file features!
.Add support for other note file types?

----POTENTIAL SHIT----
.Make Blue bar into a progress bar? of space remaining etc.
. Confirm Delete? Confirm Save? etc.
.What if a Note file is larger than physically possible? Almost never possible.
-------------------------------


1. Sophisticated and configurable logging system
----
	I want to be able to configure the output of console logs,
	not just rely on hard-coded logs.

	Example:

	msg("ERROR: Data invalid: %file", "w", filename);

	In the above line, we throw a hard warning that a file couldn't
	be opened.

	msg("ERROR: No room to import note", "w");

	Another example of a hard warning, this would occur when attempting
	to import a note that won't fit in the current file.

	Ideally, these hard warnings would be enabled by default. 


	Soft warnings?


	msg("Reserved bits of ext used in note: %noteName", "sw", noteName);

	This for example would give useful info, or indicate a potential problem.



	Verbose Info

	msg("Opening: %filename", "v1", filename);

	This could provide multiple levels of verbose messages,
	displaying file information for debugging purposes.

~~~~~~~~~~~~~~~~~~~
Referenced TODOs:
. Add Message when attempting to load a note that is too large

~~~~~~~~~~~~~~~~~~


2. Retain original file structure of MPK file.
----

	Currently the program will 'rewrite' the NoteTable, deleting invalid
	data, wiping it clean, and moving note headers to the top, keeping 
	the general order.

	This is done because the app is designed to hide empty rows, and allow
	note-reordering. 

	However, this potentially discards information, such as the original
	positions in the note table, as well as ghost entries.


	Some options:

	1) Do not modify the NoteTable until the last minute, such as when a
	user re-orders a note, or saves the file.

	2) Retain the original note data and order in a secondary mode
	that shows ghost entries.

	The second option is probably the best one, but it would take
	a lot of work to implement. Still important though.

	Other notes:

	This secondary mode could also involve or support other advanced features I have been thinking about. 

~~~~~~~~~~~~~~~~~~~
Referenced TODOs:
. Advanced Display: Show NoteIDs, note-checksum, etc. Serial code?
	Page and Note count could be part of advanced view.

~~~~~~~~~~~~~~~~~~
```