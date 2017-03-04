*<div align=right>bryc | https://github.com/bryc/mempak | 2015 (WIP)</div>*

## Comparison with other file systems
The Controller Pak filesystem (also known as PFS) shares many concepts originating in the FAT filesystem, particularly FAT16. It contains analogues of the *boot sector*, *File Allocation Table*, and *Directory Entry structure* that originated with FAT. However there are many distinct differences that make it unique.

Unlike FAT, PFS has no concept of a data cluster, which is a contiguous group of sectors. Instead, the entire memory is divided into 256-byte sectors. The boot sector has been entirely repurposed and is used to store a serial number, some configuration bits, as well as an undefined label area. There is also a checksum protecting part of this sector.

The file allocation table in PFS uses different values than FAT for markers such as _free space_ and _end-of-file_. It also contains a simple 8-bit checksum in the first node.

Sector 4 and 5 (starting from 1) contain a fixed file entry structure. There are only sixteen available file entries, with directories not supported. Entries have a unique format that doesn't include fields such as a "date created" timestamp or filesize, and are referred to as _notes_.

## Terms 

**Page**: A page refers to a sector. Save data is made up of _n_ pages.<br>
**Note**: Notes refer to a file-entry structure that represents a game save file.<br>
**Page 0**: Boot sector. MPK Header. Serial/label area.<br>
**Page 1**: Index table. File allocation table (Sector allocation table). Index node table. Linked list of nodes.<br>
**Page 2**: Backup of **Page 1**.<br>
**Page 3**: (1/2) File entry structures. Note entry structures. Table? List?<br>
**Page 4**: (2/2) continuation of **Page 3**<br>
**Page 5**: First free page. Further pages are also free.<br>



------------------



#N64 Controller Pak data format
The N64 Controller Pak contains 32 KiB (32,768 bytes) battery-backed SRAM. The entire capacity is divided into 128 sections (known as _“pages”_) of 256 bytes each. 123 of these pages are reserved for game saves, whereas the first 5 pages hold system data cruical to the function of the Controller Pak. Among other things, it holds 16 save entries (known as _“notes”_), meaning that no more than 16 save files can be stored on one Controller Pak. Each note can use any number of pages, so long as it does not exceed the 123 page limit.

+ **[Page 0](#page-0-header-0x0000--0x00ff)**: Header
+ **[Page 1](#page-1-index-table-primary-0x0100--0x01ff)**: Index table, primary
+ **[Page 2](#page-2-index-table-backup-0x0200--0x02ff)**: Index table, backup
+ **[Page 3 & 4](#page-3-and-4-note-table-0x0300--0x04ff)**: Note table

###Page 0: Header (`0x0000 – 0x00FF`)

There are four checksum-protected blocks here, each 32 bytes in size. The first
block serves as the primary copy, and the other three are simply backup copies
that are used if the primary becomes corrupt.

The checksum algorithm used takes the sum of the first fourteen 16-bit words, and stores them
as two seperate checksums in the remaining 15th and 16th word respectively.
The first checksum (word 15) is the sum of the previous fourteen 16-bit words, and is stored
as a 16-bit integer with overflow (simulated by AND-masking with `0xFFFF`).
The second checksum takes the first checksum (after overflow), and subtracts it from `0xFFF2`.

The offsets for the checksum sections are as follows:

`0x0020`:`0x003F` – Primary copy<br>
`0x0060`:`0x007F` – Backup copy #1<br>
`0x0080`:`0x009F` – Backup copy #2<br>
`0x00C0`:`0x00DF` – Backup copy #3

###Page 1: Index table, primary (`0x0100 – 0x01FF`)

The Index table is divided into 128 two-byte chunks, where each chunk maps directly to each of the 128 pages in the overall file system. The first 5 chunks are unused, besides the first chunk, which holds an 8-bit checksum of chunks `0x05` - `0x7F`. The format of the two-byte chunks look like this: `00 xx`. The first byte _must_ be `00`, and the second byte is the actual value.

If the value at an index is `0x01` or `0x05-0x7F`, then **that** page is in use. `0x01` means that it is the **last page in a sequence**, and any digit from `0x05-0x7F` specify the **next page in a sequence**. The first page of a sequence is defined in the Note Table (Page 3 & 4).

**Table of values:**

Code    |  Purpose
--------|------------
`0x0001`  | "Used, Last page in sequence"
`0x0003`  | "Free page"
`0x0005` to `0x007F`  | "Used, Next page in sequence"

###Page 2: Index table, backup (`0x0200 – 0x02FF`)

This is an **exact backup** of the primary Index table and is restored if the primary is invalid.

###Page 3 and 4: Note table (`0x0300 – 0x04FF`)

The Note table occupies two pages (page 3 and 4). It stores header information for each game note. A total of 16 notes can be saved, each consisting of 32 bytes.

Offset        | Description
--------------|---------------------
`0x00`:`0x03` | Game ID (ASCII, e.g. "NSME")
`0x04`:`0x05` | Publisher code, (ASCII, e.g. "01")
`0x06`        | Part of initial index? Must be `0x00`
`0x07`        | Initial index (First page in sequence)
`0x08`        | Unknown, Games require bit `0x02` to be read by a game
`0x09`        | Unknown, might be game-specific? `0x03` is common
`0x0A`        | Unknown, Typically set to `0x00`
`0x0B`        | Unknown, Typically set to `0x00`
`0x0C`        | Filename extension (N64 encoding)
`0x0D`        | Filename extension, non-standard (N64 encoding)
`0x0E`        | Filename extension, non-standard (N64 encoding)
`0x0F`        | Filename extension, non-standard (N64 encoding)?, 0 / 15 / 38 / 178
`0x10`:`0x1F` | Note name (N64 character encoding)



DexDrive N64 format is simple:

    64 + (16*256)
    64bytes - header
    16*256 - 16 slots of 256 bytes - used for save text descriptions