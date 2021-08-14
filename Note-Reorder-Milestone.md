# So what really needs to be done, practically?

So in essence, I need to make it so that comments are saved to a better location in the MPKEdit object, and not be tied to a specific ID. Such that, when performing a re-order, it keeps the link from comment <-> to noteEntry.

I need to program it so that when parsing/loading the UI, the CommentHandler has to do a proper scan of the IndexTable.

This will also have to be implemented by the MPKMeta decoder, whereby it decodes the MPKMeta data into the object.

Furthermore, this has to be done with timestamps as well. And at this point, I should implement timestamps into the MPKMeta binary data.

So yeah, not a small job, but a necessary one.

# Fix remaining reorder issues

Reordering works well, but it strips comment data (AND timestamp data). This should not be happening.

Comment data should work regardless of order, because it only relies on the IndexTable value and the GameCode. So it would seem that this is a simple issue of comment data being stripped during the reorder process.

OK, so I believe the issue stems from the fact that the State's NoteTable object is the de facto source of comments. 

I coded a "comment salvaging" feature, which would restore comments when deleting or importing a note, when it results in modified data.
This works because it relies on the NoteTable index being the same, and loads it back into `tmpComments`. It also breaks timestamp data.

This happens because reordering notes changes the NoteTable index.

There are two solutions:

1. Code a way to 'move' timestamp and comment data to the correct location.
2. Store timestamp in MPKMeta block, and refer to this data block during operations.

It might be a big job, we'll see.


# Previous Comments

After implementing Note reordering, I realized some of my monkey patched code is coming back to haunt me.

It has to do with my attempt of combining **internal Note data** (e.g. noteName, pubCode) with **external metadata** (such as comments and timestamps). Essentially, I used the **NoteTable** structure to store comments and timestamps, and during edit operations MPKEdit triggers a **reparse operation**. This in turn ends up rebuilding the NoteTable structure from scratch, stripping any custom data contained in it.

So it effectively strips my metadata. I coded a monkey-patch solution that attempts to salvage comments and timestamps, but this method does not cover re-ordering of notes, as it relies on the specific index of a note within the NoteTable.

Rather than find a new monkey patch solution, I think I should remove these 'hacks', and find a proper solution.

My `MPKMeta` data structure is able to identify a specific note regardless of its ordering, by using the specific **IndexTable id** in conjunction with the **gameCode**. This is a more reliable method that should be usable.

### DexDrive complications

I will likely have to rewrite part of the DexDrive comment code, as it uses similar infrastructure. AFAICT, DexDrive comments are unavoidably linked to the order of the NoteTable. There may be sync issues where a comment exists that can't necessarily point to the correct note. 

For simplicity sake, we'll assume a 1:1 link, and if there's no link, there's no comment. But I'll have to scan for any issues and perhaps attempt a work around.

I will have to convert DexDrive comments directly into MPKMeta data.

Here's a quick look at the before/after parsing method:
Before | After
--- | ---
1 Check all 16 DexDrive comments, finding non-empty ones.<br>2 Verify that comments point to valid notes.<br>3 Store comment in the NoteTable at the specific ID. | 1 Check all 16 DexDrive comments, finding non-empty ones.<br>2 Verify that comments point to valid notes.<br>3 Store this in MPKMeta using startIndex+gameCode rather than ID.

OK, so the solution? Stop storing this data in the NoteTable, store it in a new object representing the MPKMeta data.

We can also use this for storing the 'current file' filename data. But I shouldn't get ahead of myself too much.

- Add MPKMeta object to MPKEdit root object. It's an array of objects. It should mirror the MPKMeta binary data.
- Add Timestamp field to MPKMeta format. It's time.


## Filename and Filesize of Input File

To really grasp this problem, we should look at all angles. The Filename and Filesize of the input file is also a monkey-patched aspect. 

In order to obtain certain important file info, it is passed through `MPKEdit.Parser`:

```js
// https://github.com/bryc/mempak/blob/master/js/init.js#L15
reader.onload = function(e) {
    MPKEdit.Parser(new Uint8Array(e.target.result), files[i].name, files[i].lastModified, files[i].size);
};

// This area also controls the cutoff point for data size. We stop at 98144, but this will need to be increased to fully support MPK4 and SRM.
```

Parser is where the magic happens.

One of the first thing it does, is check the filesize here, and set `origsize` to true if it matches two specific sizes. In this case, the first 2048 bytes are stripped off.

It also sets curfile to the filename, which is a cache of the current filename. This is used to check if the parser is currently parsing a loaded file, or if it is simply reparsing data after the internal data is modified. It's a bit hacky.

```js
// https://github.com/bryc/mempak/blob/master/js/parser.js#L570

curfile = filename;

if(origsize === 296960 || origsize === 34816) origsize = true, data = data.slice(2048);
```

After that, these values are stored in the `State` object.


```js
MPKEdit.State.filename = filename || MPKEdit.State.filename;
MPKEdit.State.filemod = filemod || MPKEdit.State.filemod;
MPKEdit.State.MupenNext = origsize || MPKEdit.State.MupenNext;
```

As far as `MupenNext` is concerned, we move to state.js. It is used to determine whether or not to save data as SRM format or not. Again, a bit hacky.

```js
// https://github.com/bryc/mempak/blob/master/js/state.js#L118

if(State.MupenNext === true) outputMPK = MPKEdit.Uint8Concat(new Uint8Array(2048),outputMPK);


if(State.MupenNext === true) fn = fn.slice(0,-4);
```

As far as `filemod` is concerned, it gets used for setting the timestamp of note files internally.

```js
// https://github.com/bryc/mempak/blob/master/js/parser.js#L576
insertNote(data, filemod);
```

It is used again here, and we see a reference to `tmpComments`.

```js
// https://github.com/bryc/mempak/blob/master/js/parser.js#L483

// tmpComments must be used here because saving directly to MPKEdit.State
// will cause comments to be lost when MPK data is re-parsed.
if(cmt) tmpComments[i] = cmt; // TODO: This is POSSIBLY not needed anymore, due to presence of MPKCmts block in State.data???
tmpStamp[i] = tS || Math.round(filemod/1000);
```

tmpComments and tmpStamp are global variables used to store stuff that needs to be retained between parsings.

```js
// https://github.com/bryc/mempak/blob/master/js/parser.js#L234
                // Load any temporary comments (DexDrive or insertNote)
                if(tmpComments[id]) {
                    comment = tmpComments[id] || undefined;
                } else if(!curfile) {
                    // Salvage pre-existing comments in NoteTable.
                    comment = (MPKEdit.State.NoteTable[id]||{}).comment || undefined;
                }
                // Load any timestamp
                if(tmpStamp[id]) {
                    timeStamp = tmpStamp[id] || undefined;
                } else if(!curfile) {
                    // Salvage pre-existing comments in NoteTable.
                    timeStamp = (MPKEdit.State.NoteTable[id]||{}).timeStamp || undefined;
                }
```

So this should help me wrangle about. But definitely a lot of rethinking needs to occur.