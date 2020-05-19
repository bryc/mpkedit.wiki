## Page 0
![image](https://user-images.githubusercontent.com/1408749/82303359-d9637f80-9988-11ea-9ad9-e3ba9750752d.png)

In summary, there are 64 bytes that are 98% reliable for extension in this area. If you count the third area, then there are 96 bytes that are about 95% reliable for extension. 

A full area of 128 bytes is possible, but the label area is not reliable, especially the first byte. 224 bytes could potentially be possible, by overwriting back-up slots. However if pak needs to repair, it will overwrite the backups.

The label area should be initialized as 0. Factory-sealed Paks seem to leave this at 0. The filled value is only due to `pfsSetLabel` being used in rare cases in some games. All other unused areas should be left to 0 as well, unless I can find a way to use it for additional storage of some stuff.

## "Checksummed ID Area" (__OSPackId)

```
typedef struct {
    /* 0x0 */ u32 repaired;
    /* 0x4 */ u32 random;
    /* 0x8 */ u64 serial_mid;
    /* 0x10 */ u64 serial_low;
    /* 0x18 */ u16 deviceid;
    /* 0x1A */ u8 banks;
    /* 0x1B */ u8 version;
    /* 0x1C */ u16 checksum;
    /* 0x1E */ u16 inverted_checksum;
} __OSPackId;
```

Note: The possibility of `repaired` and `random` being `serial_high`, is plausible. Some DexDrive files show this.

![image](https://user-images.githubusercontent.com/1408749/81239544-2e8bb280-8fd3-11ea-9191-05313c29531a.png)


- `banks` has to be exactly 0x01. It is an integer that defines the size of the MPK format. A value higher than 0x01 implies larger than 32K of space - which was never commercially available. It seems games will not behave if this value is higher (but this can be investigated).
- `deviceid` has to be at least `00 01`. It acts as a bitfield. An error occurs if bit 1 is not set. libultra itself does not use it.
- `version` seems to be unused, aside to being written during `osPfsInitPak` or `osPfsRepairId`.
- `serial_low`/`serial_mid` are not used by libultra. however the SDK mentions each Controller Pak has a unique serial number here, and that it is used for insertion/removal. But the "Controller Pak Library" doesn't seem to check it in any way.
- `repaired`. This is set to -1 (`FF FF FF FF`) in `__osRepairPackId`, indicating a repair was done on the pak.
- `random` represents the current value of the **CP0 Count Register**, as obtained by `osGetCount`. It is a u32.
- `checksum`/`inverted_checksum` are checksums which sum the preceeding 14 words (u16).

```c
// for reference: native implementation of osidchecksum.
s32 __osIdCheckSum(u16 *ptr, u16 *csum, u16 *icsum) {
    u16 data;
    u32 j;
    data = 0;
    *icsum = 0;
    *csum = *icsum;
    for (j = 0; j < 28; j += 2) {
        data = *(u16 *)((u8 *)ptr + j);
        *csum += data;
        *icsum += ~data;
    }
    return 0;
}
```

## Note Table / Note Directory (__OSDir)
```
typedef struct {
    /* 0x0 */ u32 game_code;
    /* 0x4 */ u16 company_code;
    /* 0x6 */ __OSInodeUnit start_page;
    /* 0x8 */ u8 status;
    /* 0x9 */ s8 reserved;
    /* 0xA */ u16 data_sum;
    /* 0xC */ u8 ext_name[PFS_FILE_EXT_LEN];
    /* 0x10 */ u8 game_name[PFS_FILE_NAME_LEN];
} __OSDir;
```
- if `status` is set to 0, it is defined as `DIR_STATUS_EMPTY`, meaning it determines the existence of this note.
- `status` has a flag known as `DIR_STATUS_OCCUPIED`, defined as a value of `0x02`. This is checked against in libultra. There also appears to be a `DIR_STATUS_UNKNOWN`, which has the value of 0x01 - but it has no references, so it may be unused.
- Other bits sometimes get set in `status`, as well as `reserved`, which is puzzling. I don't seem to have an answer for it yet.
- `data_sum` seems to be set to `0` when writing to MPK, and is never used for its intended purpose, which was perhaps a checksum.



# Inode Table stuff
```
// __OSInodeUnit
typedef union {
    /* 0x0 */ struct
    {
        /* 0x0 */ u8 bank;
        /* 0x1 */ u8 page;
    } inode_t;
    /* 0x0 */ u16 ipage;
} __OSInodeUnit;


// contpfs.c
// 8-bit inode checksum gets written this way
inode->inode_page[0].inode_t.page = __osSumcalc((u8*)&inode->inode_page[offset], (-offset) * 2 + 256);

// 8-bit inode checksum gets checked this way
sum = __osSumcalc((u8*)&inode->inode_page[offset], (-offset) * 2 + 256);
if (sum != inode->inode_page[0].inode_t.page) { }


// inode and minode written this way
ret = __osContRamWrite(pfs->queue, pfs->channel, pfs->inode_table + bank * 8 + j, addr, FALSE);
ret = __osContRamWrite(pfs->queue, pfs->channel, pfs->minode_table + bank * 8 + j, addr, FALSE);
```