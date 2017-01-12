Just a list of things to do, from issues, etc.

**TODO**
* Verbose file debugging
* Create a publisherCode database
* Revamp the GUI code and implement a Settings menu to enable/disable features
* <s>Investigate [issue 14](https://github.com/bryc/mempak/issues/14) - Note drag and reorder improvements (high priority)</s> - Half done - Fix the note-reordering completely, once and for all - drag notes between browser windows?
instantly.
* Implement DexDrive comment support, and saving as DexDrive.
* Implement a64 import
* Implement new note format (support a64 and dexdrive comments)
Game Testing stuff
* Investigate [issue 8](https://github.com/bryc/mempak/issues/8) - duplicate note entry behaviour
* Investigate [issue 4](https://github.com/bryc/mempak/issues/4) - follow N64 lib functions closely (study it)
* Game testing - collect data on game behaviours (concurrently with issue 4)
* Figure out what unused header areas does, possibly add a wipe feature, or something else.


**Ideas...**
* A percentage bar for used pages and used notes.
* Customize colors... Needs an Options menu.
* MPK/DexDrive archive - maybe clean up/maintain my collection of test MPK/N64 files collected across the net. Maybe aim collect valid-working saves for every game! :)
* Raw data importing. Exporting is supported, but not import? Useful for hackers who want to hex-edit without the noteheader. Low priority because its trivial to workaround (Just ignore 32byte header!)
* Improved Note format -A checksum to ensure validity of the data would be nice. Implement it as an extension to the current format.
* Import raw save data [Issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080)
* <s>Full DexDrive support - Currently DexDrive files are import-only and lose all DexDrive-specific info. DexDrive support could be nice for those who use that device.</s> Files mostly useless and software 16bit only.
* Advanced view - For data purists, the note table isn't wiped, sorted, and all 16 slots are visible. Stuff like that. Allows editing of MPK files with minimal modification to the file structure.
* Hex view - Able to view Hex/Ascii of the game's data. maybe the note table data too. Useful for debugging and hacking.




***

**Code for resetting origin sort:**
```js
		if(!origin || origin.nodeName !== "TR") {return false;}

		var origin_id = parseInt(origin.id);
		var origin_slot = parseInt(origin.parentNode.children[origin.id].id);

		if(origin_id > origin_slot) {
			origin.parentNode.insertBefore(
				origin, origin.parentNode.children[origin_id+1]);
		}

		if (origin_id < origin_slot) {
			origin.parentNode.insertBefore(
				origin, origin.parentNode.children[origin.id]);
		}
```