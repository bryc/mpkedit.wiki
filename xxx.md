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