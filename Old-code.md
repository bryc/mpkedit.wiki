`packNoteInfo` was made to encode game codes and indexes into as few bits as possible (packing 4 bytes into 3 bytes), but I ultimately decided it was pointless, might as well use the 4 bytes, but still cool how it works, almost like a subset of ASCII.

```js
    MPKEdit.packNoteInfo = function(index, gameCode) {
        var map = [
            "ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890",
            "EPJDFISUBAXY" // append any new lang codes. 3 free slots!
        ], gcode1, gcode2, region, output;

        if(index > 0x7F && !gameCode) {
            gcode1 = map[0][index >>> 7 & 0x3F];
            gcode2 = map[0][index >>> 13 & 0x3F];
            region = map[1][index >>> 19 & 0xF];
            output = [index & 0x7F, gcode1+gcode2+region];
        } else if(index < 0x80 && 3 === gameCode.length) {
            gcode1 = map[0].indexOf(gameCode[0]);
            gcode2 = map[0].indexOf(gameCode[1]);
            region = map[1].indexOf(gameCode[2]);
            output = (region << 19) + (gcode2 << 13) + (gcode1 << 7) + (index & 0x7F);
        } else {
            console.error("Something went wrong in packNoteInfo");
            return false;
        }
        return output;
    };
```