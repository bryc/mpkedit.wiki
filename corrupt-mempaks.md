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