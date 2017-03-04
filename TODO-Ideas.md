Just a list of things to do, from issues, etc.

**TODO**
* Verbose file debugging
* <s>Revamp the GUI code and implement a Settings menu to enable/disable features</s>
 * <s>Investigate [issue 14](https://github.com/bryc/mempak/issues/14) - Note drag and reorder improvements (high priority)</s> - Half done - Fix the note-reordering completely, once and for all - drag notes between browser windows?
instantly.
* Implement new note format (support comments)
* <s>Create a publisherCode database</s>
* <s>Implement DexDrive comment support</s>, and saving as DexDrive (probably wont do this).
* <s>Implement a64 import</s>--forget it, not a viable format(nrage is buggy and creates invalid a64 anyway)

#Game Testing stuff

* Investigate [issue 8](https://github.com/bryc/mempak/issues/8) - duplicate note entry behaviour
* Investigate [issue 4](https://github.com/bryc/mempak/issues/4) - follow N64 lib functions closely (study it)
* Game testing - collect data on game behaviours (concurrently with issue 4)
* Figure out what unused header areas does, possibly add a wipe feature, or something else.


**Ideas...**
* Detection of MPKEdit-modified file: There are some bits in the header that are possibly always set to 0. If MPKEdit-modified files set these bits, then a real N64 unsets them, it can be detected and any MPKEdit-specific data can be discarded (like comments). Note order can change, breaking location of the comments. Alternatively we can modify the note header itself for comment purposes. Could only store comments in note-file, or custom n64-incompatible MPK format.
* If file is a "New" file (ie. not an opened file), open Modal popup to allow user to supply filename
* Undo delete
* Translation table for noteNames ... e.g. "ASB '99 ROSTER" -> "All-Star Baseball '99 - Roster" or "DKRACING-TIMES" -> "Diddy Kong Racing - Track time records"
* Customize colors... Needs an Options menu.
* MPK/DexDrive archive - maybe clean up/maintain my collection of test MPK/N64 files collected across the net. Maybe aim collect valid-working saves for every game! :)
* Raw data importing. Exporting is supported, but not import? Useful for hackers who want to hex-edit without the noteheader. Low priority because its trivial to workaround (Just ignore 32byte header!) - Import raw save data [Issue](https://github.com/bryc/mempak/issues/12#issuecomment-219353080)
* Advanced view - For data purists, the note table isn't wiped, sorted, and all 16 slots are visible. Stuff like that. Allows editing of MPK files with minimal modification to the file structure.
* Hex view - Able to view Hex/Ascii of the game's data. maybe the note table data too. Useful for debugging and hacking.
* <s>A percentage bar for used pages and used notes.</s>
* <s>Full DexDrive support - Currently DexDrive files are import-only and lose all DexDrive-specific info. DexDrive support could be nice for those who use that device.</s> Files mostly useless and software 16bit only (Salvaging comments implemented).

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


```js
// after proper feature detection, consider recommending IE users to upgrade:
var upgrade = (!!document.documentMode || (!!!document.documentMode && !!window.StyleMedia));
```