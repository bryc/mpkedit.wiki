Update:
Three patches need to be applied

1. Checksums blocks in the ID Area should be copied to all backup slots (Issue arises in Quest64's Mpk reading)
2. Invalid primary IndexTable needs to be replaced with _valid_ backup IndexTable if it exists
3. If the final integrity check is successful, in some cases the IndexTable's checksum needs to be updated. This should be performed.

#### Updating the ID Area Checksum blocks
```js
function updateChecksum(data, offset) // offset = 0x20, 0x60, 0x80, 0xC0
{
    for(var i = 0; i < 32; i++)
    {
        data[offset + i] = data[0x20 + i];
    }
}
```
#### Calculating IndexTable checksum
```js
Parser.checksum = 0;
Parser.checksum += (p + p2); // literally 1 line for calculating the checksum

// though keep in mind, you have to AND it with 0xFF after the loop when comparing:
Parser.checksum &= 0xFF;

// For example, this updates the IndexTable checksum if it's invalid:
if(data[0x101] !== (indexTable.checksum & 0xFF))
{
    data[0x101] = (indexTable.checksum & 0xFF);
}
```

#### Restoring a valid backup IndexTable
```js
    if(indexTable.error.count > 0 && indexTable2.error.count === 0)
    {
        for(var i = 0x100; i < 0x200; i++)
        {
            data[i] = data[i + 0x100];
        }
        var indexTable  = readIndexTable(data, false); // Redo the read operation, so everything's current
    }
```
----
[Checksum Generator](http://jsbin.com/tugeme)

----

tom_and_jerry.n64
turok_3_e.n64

Both games main INODE table has an incorrect checksum. The backup INODE table is valid, but empty.
They both contain valid note entries, which agree with the main INODE table, despite having an invalid checksum.

Tom and Jerry example:

First INODE: 0x05
[05] = 0x06
[06] = 0x01

Page 05 contains data: "00 9B FF DF 03 FF 04 79 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00" page 6 is all zeroes.


I don't think there is a practical way to determine if data is present in the data pages.


The most reliable way to workaround an invalid checksum is probably to read the note's INODE information, parse it, and make sure it ends with an 0x01.





------

duke_nukem_64.N64 seems to have a seriously messed up initial inode table, but a valid second one.

------


The focus of this software is to allow users to read and edit mempak files. 
Some files may contain errors, and unfortunately these errors may not be easily fixed.

The software can be used to detect these errors, but is not designed to repair or recover them.
Only fully valid mempak files will be supported. In the future, the ability to repair
these files may be added.

Both INODES are the same, but invalid
-----------------------------------------------------
    winback.n64                  
    tesnwpal.n64                 
    southpkb.n64                 
    mission_impossible_a.n64     
    mission_impossible.n64       
    killer_instinct_gold.N64     
    goldeneye.n64                
    goldeneye (1).n64            
    extreme_g2.n64               
    crusin_usa.n64               
    crusin_usa (1).n64           
    battle_tanx.n64              
    batltnxb.n64                 
    
    
INODES are not the same. Chk1 is valid, Chk2 is not
-----------------------------------------------------
    GOLDENEYE.mpk
    GOLDENEYE (2).mpk
    
    
INODES are not the same. Chk1 is invalid, Chk2 is valid
-----------------------------------------------------
    v.mpk.bak
    turok_3_e.n64
    tom_and_jerry.n64
    pokemon_snap.n64
    perfdark.n64_full_out.bin.bak
    perfdark.n64_full_out.bin
    perfdark.n64
    mystical_ninja_pal.N64
    goemons_great_adventure.n64
    goemons_great_adventure (2).n64
    goemons_great_adventure (1).n64
    duke_nukem_64_b.n64
    duke_nukem_64_a.n64
    duke_nukem_64.N64
    conkers_bad_fur_day.n64
    
    
    


                if(i >= 0x10A && i % 2 == 1 && i !== 0 ) {
                    var p = ref.data[i + 0x100];
                    if(((p >= 5 && p <= 0x7F) || p==3 || p==1) === false) {
                        inodesOK = false;
                    }
                }




---


    /* Initialize drag and drop */
    //r2rbrnd2.n64
    function isDragFile(types) {
        for(var i = 0; i < types.length; i++) {
            if(types[i] == "Files") {return true;}
        }
        return false;
    }
    var dragIsFile = false;

    window.addEventListener("dragenter", function(e) {
        dragIsFile = isDragFile(e.dataTransfer.types);
    });

    window.addEventListener("dragover", function(e) {
        e.preventDefault();
        if(!dragIsFile) {e.dataTransfer.dropEffect = "none";}
    });

    function extractMPK(data, name)
    {
        var A      = document.createElement('a');
        A.download = name + "_" + "full" + "_out.mpk";
        A.href     = "data:application/octet-stream;base64," +
                 btoa(String.fromCharCode.apply(null, data));
        A.dispatchEvent(new MouseEvent('click'));
    }

        function isIDValid(o, data)
        {
            for(var i = 0, sum = 0; i < 28; i += 2, sum &= 0xFFFF) {
                sum += (data[o + i] << 8) + data[o + i + 1];
            }
            var sum2 = 0xFFF2 - sum,
                sumA = (data[o + 28] << 8) + data[o + 29],
                sumB = (data[o + 30] << 8) + data[o + 31];
            
            if(sumA == sum && sumB != sum2 && sumB == sum2 ^ 0x0C) {
                sum2 ^= 0x0C;
                data[o + 31] ^= 0x0C;
            }
            return (sumA == sum && sumB == sum2);
        }
        

    var mpk = {};

    window.addEventListener("drop", function(e) {
        e.preventDefault();
        var fl = e.dataTransfer.files;
        for(var i = 0; i < fl.length; i++)
        {
            var f = new FileReader();
            f.name=  fl[i].name;
            f.readAsArrayBuffer(fl[i].slice(0,36928));
            f.onload = function(evt) {
                var d = new Uint8Array(evt.target.result);
                for(var i=0,q="";i<11;i++){q+=String.fromCharCode(d[i]);}
                if(q=="123-456-STD"){d = d.subarray(4160);}
                var validID = isIDValid(0x20, d);
                if(validID){
                    mpk.filename = evt.target.name;
                    mpk.data = d;
                    checkIntegrity();
                }
                else{console.log("Invalid header in file: "+evt.target.name);}
            }
        }
    });

    // If the header is valid...
    function checkIntegrity()
    {
        // Initial INODE sanity
        var _a=[], _b=[];
        for(var i = 0x10A, y=false; i < 0x200; i+=2)
        {
            var p = mpk.data[i+1], p2 = mpk.data[i];
            if(p != 3){
            _a.push((i - 0x100) / 2); _b.push(p);
            }
            
            if(p2 !=0 || p!=1 && p!=3 && p<5 || p>127  ){y = true;}
        }
        if(y){console.log(mpk.filename);}
        start = _a.filter(function(n){return _b.indexOf(n) == -1;});
        console.log(mpk.filename, start);
    }