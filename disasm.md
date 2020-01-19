## Disassembled libultra functions

Obj | Len | API
--- | ---- | ---
[pfsreformat.o](#pfsreformato)           | 768  | `osPfsReFormat(OSPfs*, OSMesgQueue*, int)`
[pfschecker.o](#pfscheckero)             | 1824 | `osPfsChecker(OSPfs*)`
[pfsinit.o](#pfsinito)                   | 160  | `osPfsInit(OSMesgQueue*, OSPfs*, int)`
[pfsallocatefile.o](#pfsallocatefileo)   | 1060 | `osPfsAllocateFile(OSPfs*, u16, u32, u8*, u8*, int, s32*)`
[pfsdeletefile.o](#pfsdeletefileo)       | 532  | `osPfsDeleteFile(OSPfs*, u16, u32, u8*, u8*)`
[pfsreadwritefile.o](#pfsreadwritefileo) | 1088 | `osPfsReadWriteFile(OSPfs*, s32, u8, int, int, u8*)`
[pfsfilestate.o](#pfsfilestateo)         | 404  | `osPfsFileState(OSPfs*, s32, OSPfsState*)`
[pfssearchfile.o](#pfssearchfileo)       | 440  | `osPfsFindFile(OSPfs*, u16, u32, u8*, u8*, s32*)`
[pfssetlabel.o](#pfssetlabelo)           | 192  | `osPfsSetLabel(OSPfs*, u8*)`
[pfsgetlabel.o](#pfsgetlabelo)           | 144  | `osPfsGetLabel(OSPfs*, u8*, int*)`
[pfsisplug.o](#pfsisplugo)               | 724  | `osPfsIsPlug(OSMesgQueue*, u8*)`
[pfsfreeblocks.o](#pfsfreeblockso)       | 272  | `osPfsFreeBlocks(OSPfs*, s32*)`
[pfsnumfiles.o](#pfsnumfileso)           | 256  | `osPfsNumFiles(OSPfs*, s32*, s32*)`
[pfsinitpak.o](#pfsinitpako)             | 708  | `osPfsInitPak(OSMesgQueue*, OSPfs*, int)`
[pfsrepairid.o](#pfsrepairido)           | 88   | `osPfsRepairId(OSPfs*)`
[pfsgetstatus.o](#pfsgetstatuso)         | 516  | `osPfsGetStatus`, `osPfsRequestOneChannel`, `osPfsGetOneChannelData`
[pfsselectbank.o](#pfsselectbanko)       | 100  | `osPfsSelectBank`
[contpfs.o](#contpfso)                   | 2692 | `osSumcalc`, `osIdCheckSum`, `osRepairPackId`, `osCheckPackId`, `osGetId`, `osCheckId` etc.

```c
/* Type def */
/* file system struct */
typedef struct {
	int		status;
	OSMesgQueue 	*queue;
	int		channel;
	u8		id[32];
	u8		label[32];
	int		version;
	int		dir_size;
	int		inode_table;		/* block location */
	int		minode_table;		/* mirrioring inode_table */
	int		dir_table;		/* block location */
	int		inode_start_page;	/* page # */
	u8		banks;
	u8		activebank;
} OSPfs;

typedef struct {
	u32	file_size;	/* bytes */
  	u32 	game_code;
  	u16 	company_code;
  	char  	ext_name[4];
  	char 	game_name[16];
} OSPfsState;

/* Global def */
/* File System size */
#define	OS_PFS_VERSION		0x0200
#define	OS_PFS_VERSION_HI	(OS_PFS_VERSION >> 8)
#define	OS_PFS_VERSION_LO	(OS_PFS_VERSION & 255)

#define PFS_FILE_NAME_LEN       16
#define PFS_FILE_EXT_LEN        4
#define BLOCKSIZE		32		/* bytes */
#define PFS_ONE_PAGE            8		/* blocks */
#define PFS_MAX_BANKS		62

/* File System flag */
#define PFS_READ                0
#define PFS_WRITE               1
#define PFS_CREATE              2

/* File System status */
#define PFS_INITIALIZED		0x1
#define PFS_CORRUPTED		0x2		/* File system was corrupted */
#define PFS_ID_BROKEN		0x4
#define PFS_MOTOR_INITIALIZED	0x8
#define	PFS_GBPAK_INITIALIZED	0x10

/* File System error number */
#define PFS_ERR_NOPACK		1	/* no memory card is plugged or   */
#define PFS_ERR_NEW_PACK        2	/* ram pack has been changed to a */
					/* different one 		  */
#define PFS_ERR_INCONSISTENT    3	/* need to run Pfschecker 	  */
#define PFS_ERR_CONTRFAIL	CONT_OVERRUN_ERROR              
#define PFS_ERR_INVALID         5	/* invalid parameter or file not exist*/
#define PFS_ERR_BAD_DATA        6       /* the data read from pack are bad*/
#define PFS_DATA_FULL           7	/* no free pages on ram pack      */
#define PFS_DIR_FULL            8	/* no free directories on ram pack*/
#define PFS_ERR_EXIST		9	/* file exists 			  */
#define PFS_ERR_ID_FATAL	10	/* dead ram pack */
#define PFS_ERR_DEVICE		11	/* wrong device type*/
#define PFS_ERR_NO_GBCART	12 	/* no gb cartridge (64GB-PAK) */
#define PFS_ERR_NEW_GBCART	13 	/* gb cartridge may be changed */
```

### pfsreformat.o

```nasm
00000000 <osPfsReFormat>:
   0:	27bdfe88 	addiu	sp,sp,-376
   4:	afb40160 	sw	s4,352(sp)
   8:	0080a021 	move	s4,a0
   c:	afb60168 	sw	s6,360(sp)
  10:	00a0b021 	move	s6,a1
  14:	afb7016c 	sw	s7,364(sp)
  18:	00c0b821 	move	s7,a2
  1c:	afbf0174 	sw	ra,372(sp)
  20:	afbe0170 	sw	s8,368(sp)
  24:	afb50164 	sw	s5,356(sp)
  28:	afb3015c 	sw	s3,348(sp)
  2c:	afb20158 	sw	s2,344(sp)
  30:	afb10154 	sw	s1,340(sp)
  34:	0c000000 	jal	0 <osPfsReFormat>
  38:	afb00150 	sw	s0,336(sp)
  3c:	02c02021 	move	a0,s6
  40:	0c000000 	jal	0 <osPfsReFormat>
  44:	02e02821 	move	a1,s7
  48:	00408021 	move	s0,v0
  4c:	12000005 	beqz	s0,64 <osPfsReFormat+0x64>
  50:	00000000 	nop
  54:	0c000000 	jal	0 <osPfsReFormat>
  58:	00000000 	nop
  5c:	080000b3 	j	2cc <osPfsReFormat+0x2cc>
  60:	02001021 	move	v0,s0
  64:	8e820000 	lw	v0,0(s4)
  68:	ae960004 	sw	s6,4(s4)
  6c:	ae970008 	sw	s7,8(s4)
  70:	38420001 	xori	v0,v0,0x1
  74:	0c000000 	jal	0 <osPfsReFormat>
  78:	ae820000 	sw	v0,0(s4)
  7c:	0c000000 	jal	0 <osPfsReFormat>
  80:	02802021 	move	a0,s4
  84:	00408021 	move	s0,v0
  88:	16000090 	bnez	s0,2cc <osPfsReFormat+0x2cc>
  8c:	00000000 	nop
  90:	92820065 	lbu	v0,101(s4)
  94:	10400006 	beqz	v0,b0 <osPfsReFormat+0xb0>
  98:	02802021 	move	a0,s4
  9c:	0c000000 	jal	0 <osPfsReFormat>
  a0:	00002821 	move	a1,zero
  a4:	00408021 	move	s0,v0
  a8:	16000088 	bnez	s0,2cc <osPfsReFormat+0x2cc>
  ac:	00000000 	nop
  b0:	2411001f 	li	s1,31
  b4:	27a20137 	addiu	v0,sp,311
  b8:	a0400000 	sb	zero,0(v0)
  bc:	2631ffff 	addiu	s1,s1,-1
  c0:	0621fffd 	bgez	s1,b8 <osPfsReFormat+0xb8>
  c4:	2442ffff 	addiu	v0,v0,-1
  c8:	8e820050 	lw	v0,80(s4)
  cc:	18400010 	blez	v0,110 <osPfsReFormat+0x110>
  d0:	00008821 	move	s1,zero
  d4:	02c02021 	move	a0,s6
  d8:	8e86005c 	lw	a2,92(s4)
  dc:	02e02821 	move	a1,s7
  e0:	27a70118 	addiu	a3,sp,280
  e4:	afa00010 	sw	zero,16(sp)
  e8:	00d13021 	addu	a2,a2,s1
  ec:	0c000000 	jal	0 <osPfsReFormat>
  f0:	30c6ffff 	andi	a2,a2,0xffff
  f4:	00408021 	move	s0,v0
  f8:	1600ffd8 	bnez	s0,5c <osPfsReFormat+0x5c>
  fc:	26310001 	addiu	s1,s1,1
 100:	8e820050 	lw	v0,80(s4)
 104:	0222102a 	slt	v0,s1,v0
 108:	1440fff3 	bnez	v0,d8 <osPfsReFormat+0xd8>
 10c:	02c02021 	move	a0,s6
 110:	8e820060 	lw	v0,96(s4)
 114:	18400008 	blez	v0,138 <osPfsReFormat+0x138>
 118:	00008821 	move	s1,zero
 11c:	27a30018 	addiu	v1,sp,24
 120:	a4600000 	sh	zero,0(v1)
 124:	8e820060 	lw	v0,96(s4)
 128:	26310001 	addiu	s1,s1,1
 12c:	0222102a 	slt	v0,s1,v0
 130:	1440fffb 	bnez	v0,120 <osPfsReFormat+0x120>
 134:	24630002 	addiu	v1,v1,2
 138:	8e910060 	lw	s1,96(s4)
 13c:	2a220080 	slti	v0,s1,128
 140:	10400009 	beqz	v0,168 <osPfsReFormat+0x168>
 144:	24040003 	li	a0,3
 148:	27a30018 	addiu	v1,sp,24
 14c:	00111040 	sll	v0,s1,0x1
 150:	00431821 	addu	v1,v0,v1
 154:	a4640000 	sh	a0,0(v1)
 158:	26310001 	addiu	s1,s1,1
 15c:	2a220080 	slti	v0,s1,128
 160:	1440fffc 	bnez	v0,154 <osPfsReFormat+0x154>
 164:	24630002 	addiu	v1,v1,2
 168:	00008821 	move	s1,zero
 16c:	8e830060 	lw	v1,96(s4)
 170:	27a20018 	addiu	v0,sp,24
 174:	00409021 	move	s2,v0
 178:	24050080 	li	a1,128
 17c:	00032040 	sll	a0,v1,0x1
 180:	02442021 	addu	a0,s2,a0
 184:	00a32823 	subu	a1,a1,v1
 188:	0c000000 	jal	0 <osPfsReFormat>
 18c:	00052840 	sll	a1,a1,0x1
 190:	a7a20018 	sh	v0,24(sp)
 194:	02c02021 	move	a0,s6
 198:	8e860054 	lw	a2,84(s4)
 19c:	02e02821 	move	a1,s7
 1a0:	02403821 	move	a3,s2
 1a4:	afa00010 	sw	zero,16(sp)
 1a8:	00d13021 	addu	a2,a2,s1
 1ac:	0c000000 	jal	0 <osPfsReFormat>
 1b0:	30c6ffff 	andi	a2,a2,0xffff
 1b4:	00408021 	move	s0,v0
 1b8:	1600ffa8 	bnez	s0,5c <osPfsReFormat+0x5c>
 1bc:	02c02021 	move	a0,s6
 1c0:	8e860058 	lw	a2,88(s4)
 1c4:	02e02821 	move	a1,s7
 1c8:	02403821 	move	a3,s2
 1cc:	afa00010 	sw	zero,16(sp)
 1d0:	00d13021 	addu	a2,a2,s1
 1d4:	0c000000 	jal	0 <osPfsReFormat>
 1d8:	30c6ffff 	andi	a2,a2,0xffff
 1dc:	00408021 	move	s0,v0
 1e0:	1600ff9e 	bnez	s0,5c <osPfsReFormat+0x5c>
 1e4:	26310001 	addiu	s1,s1,1
 1e8:	2a220008 	slti	v0,s1,8
 1ec:	1440ffe9 	bnez	v0,194 <osPfsReFormat+0x194>
 1f0:	26520020 	addiu	s2,s2,32
 1f4:	92820064 	lbu	v0,100(s4)
 1f8:	24150001 	li	s5,1
 1fc:	02a2102a 	slt	v0,s5,v0
 200:	10400031 	beqz	v0,2c8 <osPfsReFormat+0x2c8>
 204:	27a80018 	addiu	t0,sp,24
 208:	afa8013c 	sw	t0,316(sp)
 20c:	241e0003 	li	s8,3
 210:	8fa8013c 	lw	t0,316(sp)
 214:	24110001 	li	s1,1
 218:	25030002 	addiu	v1,t0,2
 21c:	a47e0000 	sh	s8,0(v1)
 220:	26310001 	addiu	s1,s1,1
 224:	2a220080 	slti	v0,s1,128
 228:	1440fffc 	bnez	v0,21c <osPfsReFormat+0x21c>
 22c:	24630002 	addiu	v1,v1,2
 230:	27a4001a 	addiu	a0,sp,26
 234:	0c000000 	jal	0 <osPfsReFormat>
 238:	240500fe 	li	a1,254
 23c:	a7a20018 	sh	v0,24(sp)
 240:	00008821 	move	s1,zero
 244:	001598c0 	sll	s3,s5,0x3
 248:	27b20018 	addiu	s2,sp,24
 24c:	02c02021 	move	a0,s6
 250:	8e860054 	lw	a2,84(s4)
 254:	02e02821 	move	a1,s7
 258:	02403821 	move	a3,s2
 25c:	afa00010 	sw	zero,16(sp)
 260:	00d33021 	addu	a2,a2,s3
 264:	00d13021 	addu	a2,a2,s1
 268:	0c000000 	jal	0 <osPfsReFormat>
 26c:	30c6ffff 	andi	a2,a2,0xffff
 270:	00408021 	move	s0,v0
 274:	1600ff79 	bnez	s0,5c <osPfsReFormat+0x5c>
 278:	02c02021 	move	a0,s6
 27c:	8e860058 	lw	a2,88(s4)
 280:	02e02821 	move	a1,s7
 284:	02403821 	move	a3,s2
 288:	afa00010 	sw	zero,16(sp)
 28c:	00d33021 	addu	a2,a2,s3
 290:	00d13021 	addu	a2,a2,s1
 294:	0c000000 	jal	0 <osPfsReFormat>
 298:	30c6ffff 	andi	a2,a2,0xffff
 29c:	00408021 	move	s0,v0
 2a0:	1600ff6e 	bnez	s0,5c <osPfsReFormat+0x5c>
 2a4:	26310001 	addiu	s1,s1,1
 2a8:	2a220008 	slti	v0,s1,8
 2ac:	1440ffe7 	bnez	v0,24c <osPfsReFormat+0x24c>
 2b0:	26520020 	addiu	s2,s2,32
 2b4:	92820064 	lbu	v0,100(s4)
 2b8:	26b50001 	addiu	s5,s5,1
 2bc:	02a2102a 	slt	v0,s5,v0
 2c0:	1440ffd3 	bnez	v0,210 <osPfsReFormat+0x210>
 2c4:	00000000 	nop
 2c8:	00001021 	move	v0,zero
 2cc:	8fbf0174 	lw	ra,372(sp)
 2d0:	8fbe0170 	lw	s8,368(sp)
 2d4:	8fb7016c 	lw	s7,364(sp)
 2d8:	8fb60168 	lw	s6,360(sp)
 2dc:	8fb50164 	lw	s5,356(sp)
 2e0:	8fb40160 	lw	s4,352(sp)
 2e4:	8fb3015c 	lw	s3,348(sp)
 2e8:	8fb20158 	lw	s2,344(sp)
 2ec:	8fb10154 	lw	s1,340(sp)
 2f0:	8fb00150 	lw	s0,336(sp)
 2f4:	03e00008 	jr	ra
 2f8:	27bd0178 	addiu	sp,sp,376
 2fc:	00000000 	nop
```

### pfschecker.o

```nasm
00000000 <osPfsChecker>:
   0:	27bdfb60 	addiu	sp,sp,-1184
   4:	afb1047c 	sw	s1,1148(sp)
   8:	00808821 	move	s1,a0
   c:	afbe0498 	sw	s8,1176(sp)
  10:	0000f021 	move	s8,zero
  14:	afb60490 	sw	s6,1168(sp)
  18:	241600fe 	li	s6,254
  1c:	afbf049c 	sw	ra,1180(sp)
  20:	afb70494 	sw	s7,1172(sp)
  24:	afb5048c 	sw	s5,1164(sp)
  28:	afb40488 	sw	s4,1160(sp)
  2c:	afb30484 	sw	s3,1156(sp)
  30:	afb20480 	sw	s2,1152(sp)
  34:	0c000000 	jal	0 <osPfsChecker>
  38:	afb00478 	sw	s0,1144(sp)
  3c:	00408021 	move	s0,v0
  40:	24020002 	li	v0,2
  44:	16020004 	bne	s0,v0,58 <osPfsChecker+0x58>
  48:	00000000 	nop
  4c:	0c000000 	jal	0 <osPfsChecker>
  50:	02202021 	move	a0,s1
  54:	00408021 	move	s0,v0
  58:	12000003 	beqz	s0,68 <osPfsChecker+0x68>
  5c:	02202021 	move	a0,s1
  60:	0800010c 	j	430 <osPfsChecker+0x430>
  64:	02001021 	move	v0,s0
  68:	0c000118 	jal	460 <corrupted_init>
  6c:	27a50258 	addiu	a1,sp,600
  70:	00408021 	move	s0,v0
  74:	160000ee 	bnez	s0,430 <osPfsChecker+0x430>
  78:	00000000 	nop
  7c:	8e220050 	lw	v0,80(s1)
  80:	0202102a 	slt	v0,s0,v0
  84:	1040006b 	beqz	v0,234 <osPfsChecker+0x234>
  88:	00009021 	move	s2,zero
  8c:	27b70018 	addiu	s7,sp,24
  90:	8e240004 	lw	a0,4(s1)
  94:	8e26005c 	lw	a2,92(s1)
  98:	8e250008 	lw	a1,8(s1)
  9c:	27a70218 	addiu	a3,sp,536
  a0:	00d23021 	addu	a2,a2,s2
  a4:	0c000000 	jal	0 <osPfsChecker>
  a8:	30c6ffff 	andi	a2,a2,0xffff
  ac:	00408021 	move	s0,v0
  b0:	160000df 	bnez	s0,430 <osPfsChecker+0x430>
  b4:	02001021 	move	v0,s0
  b8:	97a2021c 	lhu	v0,540(sp)
  bc:	14400006 	bnez	v0,d8 <osPfsChecker+0xd8>
  c0:	00000000 	nop
  c4:	8fa20218 	lw	v0,536(sp)
  c8:	10400055 	beqz	v0,220 <osPfsChecker+0x220>
  cc:	2405ffff 	li	a1,-1
  d0:	0800006c 	j	1b0 <osPfsChecker+0x1b0>
  d4:	00000000 	nop
  d8:	8fa20218 	lw	v0,536(sp)
  dc:	14400003 	bnez	v0,ec <osPfsChecker+0xec>
  e0:	00002821 	move	a1,zero
  e4:	0800006c 	j	1b0 <osPfsChecker+0x1b0>
  e8:	2405ffff 	li	a1,-1
  ec:	97b4021e 	lhu	s4,542(sp)
  f0:	0000a821 	move	s5,zero
  f4:	8e220060 	lw	v0,96(s1)
  f8:	08000064 	j	190 <osPfsChecker+0x190>
  fc:	241300ff 	li	s3,255
 100:	0002182b 	sltu	v1,zero,v0
 104:	2c420080 	sltiu	v0,v0,128
 108:	00621824 	and	v1,v1,v0
 10c:	10600028 	beqz	v1,1b0 <osPfsChecker+0x1b0>
 110:	00041a02 	srl	v1,a0,0x8
 114:	326200ff 	andi	v0,s3,0xff
 118:	306700ff 	andi	a3,v1,0xff
 11c:	1047000f 	beq	v0,a3,15c <osPfsChecker+0x15c>
 120:	32c200ff 	andi	v0,s6,0xff
 124:	10470007 	beq	v0,a3,144 <osPfsChecker+0x144>
 128:	00609821 	move	s3,v1
 12c:	02202021 	move	a0,s1
 130:	27a50118 	addiu	a1,sp,280
 134:	0c000000 	jal	0 <osPfsChecker>
 138:	00003021 	move	a2,zero
 13c:	00408021 	move	s0,v0
 140:	0260b021 	move	s6,s3
 144:	0010182b 	sltu	v1,zero,s0
 148:	3a020003 	xori	v0,s0,0x3
 14c:	0002102b 	sltu	v0,zero,v0
 150:	00621824 	and	v1,v1,v0
 154:	146000b6 	bnez	v1,430 <osPfsChecker+0x430>
 158:	02001021 	move	v0,s0
 15c:	02202021 	move	a0,s1
 160:	02802821 	move	a1,s4
 164:	27a60258 	addiu	a2,sp,600
 168:	0c00016e 	jal	5b8 <corrupted>
 16c:	00052c00 	sll	a1,a1,0x10
 170:	00552823 	subu	a1,v0,s5
 174:	14a00014 	bnez	a1,1c8 <osPfsChecker+0x1c8>
 178:	328200ff 	andi	v0,s4,0xff
 17c:	00021040 	sll	v0,v0,0x1
 180:	00571021 	addu	v0,v0,s7
 184:	94540100 	lhu	s4,256(v0)
 188:	8e220060 	lw	v0,96(s1)
 18c:	24150001 	li	s5,1
 190:	3284ffff 	andi	a0,s4,0xffff
 194:	0082102a 	slt	v0,a0,v0
 198:	14400005 	bnez	v0,1b0 <osPfsChecker+0x1b0>
 19c:	00041202 	srl	v0,a0,0x8
 1a0:	92230064 	lbu	v1,100(s1)
 1a4:	0043102b 	sltu	v0,v0,v1
 1a8:	1440ffd5 	bnez	v0,100 <osPfsChecker+0x100>
 1ac:	328200ff 	andi	v0,s4,0xff
 1b0:	54a00006 	bnezl	a1,1cc <osPfsChecker+0x1cc>
 1b4:	27a40218 	addiu	a0,sp,536
 1b8:	3283ffff 	andi	v1,s4,0xffff
 1bc:	24020001 	li	v0,1
 1c0:	10620017 	beq	v1,v0,220 <osPfsChecker+0x220>
 1c4:	00000000 	nop
 1c8:	27a40218 	addiu	a0,sp,536
 1cc:	0c000000 	jal	0 <osPfsChecker>
 1d0:	24050020 	li	a1,32
 1d4:	92220065 	lbu	v0,101(s1)
 1d8:	10400006 	beqz	v0,1f4 <osPfsChecker+0x1f4>
 1dc:	02202021 	move	a0,s1
 1e0:	0c000000 	jal	0 <osPfsChecker>
 1e4:	00002821 	move	a1,zero
 1e8:	00408021 	move	s0,v0
 1ec:	16000090 	bnez	s0,430 <osPfsChecker+0x430>
 1f0:	02001021 	move	v0,s0
 1f4:	8e26005c 	lw	a2,92(s1)
 1f8:	afa00010 	sw	zero,16(sp)
 1fc:	8e240004 	lw	a0,4(s1)
 200:	8e250008 	lw	a1,8(s1)
 204:	27a70218 	addiu	a3,sp,536
 208:	00d23021 	addu	a2,a2,s2
 20c:	0c000000 	jal	0 <osPfsChecker>
 210:	30c6ffff 	andi	a2,a2,0xffff
 214:	00408021 	move	s0,v0
 218:	1600ff91 	bnez	s0,60 <osPfsChecker+0x60>
 21c:	27de0001 	addiu	s8,s8,1
 220:	8e220050 	lw	v0,80(s1)
 224:	26520001 	addiu	s2,s2,1
 228:	0242102a 	slt	v0,s2,v0
 22c:	1440ff98 	bnez	v0,90 <osPfsChecker+0x90>
 230:	00000000 	nop
 234:	8e220050 	lw	v0,80(s1)
 238:	1840001d 	blez	v0,2b0 <osPfsChecker+0x2b0>
 23c:	00009021 	move	s2,zero
 240:	27b30238 	addiu	s3,sp,568
 244:	8e240004 	lw	a0,4(s1)
 248:	8e26005c 	lw	a2,92(s1)
 24c:	8e250008 	lw	a1,8(s1)
 250:	27a70218 	addiu	a3,sp,536
 254:	00d23021 	addu	a2,a2,s2
 258:	0c000000 	jal	0 <osPfsChecker>
 25c:	30c6ffff 	andi	a2,a2,0xffff
 260:	00408021 	move	s0,v0
 264:	16000072 	bnez	s0,430 <osPfsChecker+0x430>
 268:	02001021 	move	v0,s0
 26c:	97a2021c 	lhu	v0,540(sp)
 270:	5040000a 	beqzl	v0,29c <osPfsChecker+0x29c>
 274:	a6600000 	sh	zero,0(s3)
 278:	8fa20218 	lw	v0,536(sp)
 27c:	50400007 	beqzl	v0,29c <osPfsChecker+0x29c>
 280:	a6600000 	sh	zero,0(s3)
 284:	97a3021e 	lhu	v1,542(sp)
 288:	96220062 	lhu	v0,98(s1)
 28c:	0062102b 	sltu	v0,v1,v0
 290:	54400002 	bnezl	v0,29c <osPfsChecker+0x29c>
 294:	a6600000 	sh	zero,0(s3)
 298:	a6630000 	sh	v1,0(s3)
 29c:	8e220050 	lw	v0,80(s1)
 2a0:	26520001 	addiu	s2,s2,1
 2a4:	0242102a 	slt	v0,s2,v0
 2a8:	1440ffe6 	bnez	v0,244 <osPfsChecker+0x244>
 2ac:	26730002 	addiu	s3,s3,2
 2b0:	92220064 	lbu	v0,100(s1)
 2b4:	10400055 	beqz	v0,40c <osPfsChecker+0x40c>
 2b8:	00009821 	move	s3,zero
 2bc:	27b40018 	addiu	s4,sp,24
 2c0:	27b60118 	addiu	s6,sp,280
 2c4:	27b50238 	addiu	s5,sp,568
 2c8:	02202021 	move	a0,s1
 2cc:	27a50118 	addiu	a1,sp,280
 2d0:	00003021 	move	a2,zero
 2d4:	327200ff 	andi	s2,s3,0xff
 2d8:	0c000000 	jal	0 <osPfsChecker>
 2dc:	02403821 	move	a3,s2
 2e0:	00408021 	move	s0,v0
 2e4:	0010182b 	sltu	v1,zero,s0
 2e8:	3a020003 	xori	v0,s0,0x3
 2ec:	0002102b 	sltu	v0,zero,v0
 2f0:	00621824 	and	v1,v1,v0
 2f4:	5460004e 	bnezl	v1,430 <osPfsChecker+0x430>
 2f8:	02001021 	move	v0,s0
 2fc:	16400002 	bnez	s2,308 <osPfsChecker+0x308>
 300:	24050001 	li	a1,1
 304:	8e250060 	lw	a1,96(s1)
 308:	18a0000a 	blez	a1,334 <osPfsChecker+0x334>
 30c:	00009021 	move	s2,zero
 310:	02802021 	move	a0,s4
 314:	02c01821 	move	v1,s6
 318:	94620000 	lhu	v0,0(v1)
 31c:	24630002 	addiu	v1,v1,2
 320:	26520001 	addiu	s2,s2,1
 324:	a4820000 	sh	v0,0(a0)
 328:	0245102a 	slt	v0,s2,a1
 32c:	1440fffa 	bnez	v0,318 <osPfsChecker+0x318>
 330:	24840002 	addiu	a0,a0,2
 334:	2a420080 	slti	v0,s2,128
 338:	10400008 	beqz	v0,35c <osPfsChecker+0x35c>
 33c:	00121040 	sll	v0,s2,0x1
 340:	24040003 	li	a0,3
 344:	00541821 	addu	v1,v0,s4
 348:	a4640000 	sh	a0,0(v1)
 34c:	26520001 	addiu	s2,s2,1
 350:	2a420080 	slti	v0,s2,128
 354:	1440fffc 	bnez	v0,348 <osPfsChecker+0x348>
 358:	24630002 	addiu	v1,v1,2
 35c:	8e220050 	lw	v0,80(s1)
 360:	1840001d 	blez	v0,3d8 <osPfsChecker+0x3d8>
 364:	00009021 	move	s2,zero
 368:	326800ff 	andi	t0,s3,0xff
 36c:	00003021 	move	a2,zero
 370:	02a03821 	move	a3,s5
 374:	90e20000 	lbu	v0,0(a3)
 378:	14480011 	bne	v0,t0,3c0 <osPfsChecker+0x3c0>
 37c:	02a02821 	move	a1,s5
 380:	00a62021 	addu	a0,a1,a2
 384:	94830000 	lhu	v1,0(a0)
 388:	96220062 	lhu	v0,98(s1)
 38c:	0062182b 	sltu	v1,v1,v0
 390:	5460000c 	bnezl	v1,3c4 <osPfsChecker+0x3c4>
 394:	24c60002 	addiu	a2,a2,2
 398:	90820001 	lbu	v0,1(a0)
 39c:	00021040 	sll	v0,v0,0x1
 3a0:	00541021 	addu	v0,v0,s4
 3a4:	94430100 	lhu	v1,256(v0)
 3a8:	a4430000 	sh	v1,0(v0)
 3ac:	00d41021 	addu	v0,a2,s4
 3b0:	a4430220 	sh	v1,544(v0)
 3b4:	90820000 	lbu	v0,0(a0)
 3b8:	1048fff1 	beq	v0,t0,380 <osPfsChecker+0x380>
 3bc:	00000000 	nop
 3c0:	24c60002 	addiu	a2,a2,2
 3c4:	8e220050 	lw	v0,80(s1)
 3c8:	26520001 	addiu	s2,s2,1
 3cc:	0242102a 	slt	v0,s2,v0
 3d0:	1440ffe8 	bnez	v0,374 <osPfsChecker+0x374>
 3d4:	24e70002 	addiu	a3,a3,2
 3d8:	02202021 	move	a0,s1
 3dc:	27a50018 	addiu	a1,sp,24
 3e0:	24060001 	li	a2,1
 3e4:	0c000000 	jal	0 <osPfsChecker>
 3e8:	326700ff 	andi	a3,s3,0xff
 3ec:	00408021 	move	s0,v0
 3f0:	1600ff1b 	bnez	s0,60 <osPfsChecker+0x60>
 3f4:	26730001 	addiu	s3,s3,1
 3f8:	92230064 	lbu	v1,100(s1)
 3fc:	326200ff 	andi	v0,s3,0xff
 400:	0043102b 	sltu	v0,v0,v1
 404:	1440ffb1 	bnez	v0,2cc <osPfsChecker+0x2cc>
 408:	02202021 	move	a0,s1
 40c:	13c00004 	beqz	s8,420 <osPfsChecker+0x420>
 410:	2403fffd 	li	v1,-3
 414:	8e220000 	lw	v0,0(s1)
 418:	0800010a 	j	428 <osPfsChecker+0x428>
 41c:	34420002 	ori	v0,v0,0x2
 420:	8e220000 	lw	v0,0(s1)
 424:	00431024 	and	v0,v0,v1
 428:	ae220000 	sw	v0,0(s1)
 42c:	00001021 	move	v0,zero
 430:	8fbf049c 	lw	ra,1180(sp)
 434:	8fbe0498 	lw	s8,1176(sp)
 438:	8fb70494 	lw	s7,1172(sp)
 43c:	8fb60490 	lw	s6,1168(sp)
 440:	8fb5048c 	lw	s5,1164(sp)
 444:	8fb40488 	lw	s4,1160(sp)
 448:	8fb30484 	lw	s3,1156(sp)
 44c:	8fb20480 	lw	s2,1152(sp)
 450:	8fb1047c 	lw	s1,1148(sp)
 454:	8fb00478 	lw	s0,1144(sp)
 458:	03e00008 	jr	ra
 45c:	27bd04a0 	addiu	sp,sp,1184

00000460 <corrupted_init>:
 460:	27bdfed0 	addiu	sp,sp,-304
 464:	afb20118 	sw	s2,280(sp)
 468:	00809021 	move	s2,a0
 46c:	afb40120 	sw	s4,288(sp)
 470:	00a0a021 	move	s4,a1
 474:	240500ff 	li	a1,255
 478:	268200ff 	addiu	v0,s4,255
 47c:	afbf012c 	sw	ra,300(sp)
 480:	afb60128 	sw	s6,296(sp)
 484:	afb50124 	sw	s5,292(sp)
 488:	afb3011c 	sw	s3,284(sp)
 48c:	afb10114 	sw	s1,276(sp)
 490:	afb00110 	sw	s0,272(sp)
 494:	a0400101 	sb	zero,257(v0)
 498:	24a5ffff 	addiu	a1,a1,-1
 49c:	04a1fffd 	bgez	a1,494 <corrupted_init+0x34>
 4a0:	2442ffff 	addiu	v0,v0,-1
 4a4:	240200ff 	li	v0,255
 4a8:	a2820100 	sb	v0,256(s4)
 4ac:	92420064 	lbu	v0,100(s2)
 4b0:	10400036 	beqz	v0,58c <corrupted_init+0x12c>
 4b4:	00009821 	move	s3,zero
 4b8:	27b50010 	addiu	s5,sp,16
 4bc:	24160001 	li	s6,1
 4c0:	327000ff 	andi	s0,s3,0xff
 4c4:	16000002 	bnez	s0,4d0 <corrupted_init+0x70>
 4c8:	24110001 	li	s1,1
 4cc:	8e510060 	lw	s1,96(s2)
 4d0:	02402021 	move	a0,s2
 4d4:	27a50010 	addiu	a1,sp,16
 4d8:	00003021 	move	a2,zero
 4dc:	0c000000 	jal	0 <osPfsChecker>
 4e0:	02003821 	move	a3,s0
 4e4:	00402021 	move	a0,v0
 4e8:	0004182b 	sltu	v1,zero,a0
 4ec:	38820003 	xori	v0,a0,0x3
 4f0:	0002102b 	sltu	v0,zero,v0
 4f4:	00621824 	and	v1,v1,v0
 4f8:	14600025 	bnez	v1,590 <corrupted_init+0x130>
 4fc:	00801021 	move	v0,a0
 500:	02202821 	move	a1,s1
 504:	28a20080 	slti	v0,a1,128
 508:	1040001a 	beqz	v0,574 <corrupted_init+0x114>
 50c:	32020007 	andi	v0,s0,0x7
 510:	02003821 	move	a3,s0
 514:	00564004 	sllv	t0,s6,v0
 518:	00051040 	sll	v0,a1,0x1
 51c:	00553021 	addu	a2,v0,s5
 520:	94c40000 	lhu	a0,0(a2)
 524:	8e420060 	lw	v0,96(s2)
 528:	3083ffff 	andi	v1,a0,0xffff
 52c:	0062102a 	slt	v0,v1,v0
 530:	1440000d 	bnez	v0,568 <corrupted_init+0x108>
 534:	24a50001 	addiu	a1,a1,1
 538:	00031a02 	srl	v1,v1,0x8
 53c:	1067000a 	beq	v1,a3,568 <corrupted_init+0x108>
 540:	00000000 	nop
 544:	3082007f 	andi	v0,a0,0x7f
 548:	00021082 	srl	v0,v0,0x2
 54c:	30630007 	andi	v1,v1,0x7
 550:	00031940 	sll	v1,v1,0x5
 554:	00431021 	addu	v0,v0,v1
 558:	02821021 	addu	v0,s4,v0
 55c:	90430101 	lbu	v1,257(v0)
 560:	00681825 	or	v1,v1,t0
 564:	a0430101 	sb	v1,257(v0)
 568:	28a20080 	slti	v0,a1,128
 56c:	1440ffec 	bnez	v0,520 <corrupted_init+0xc0>
 570:	24c60002 	addiu	a2,a2,2
 574:	92430064 	lbu	v1,100(s2)
 578:	26730001 	addiu	s3,s3,1
 57c:	326200ff 	andi	v0,s3,0xff
 580:	0043102b 	sltu	v0,v0,v1
 584:	1440ffcf 	bnez	v0,4c4 <corrupted_init+0x64>
 588:	327000ff 	andi	s0,s3,0xff
 58c:	00001021 	move	v0,zero
 590:	8fbf012c 	lw	ra,300(sp)
 594:	8fb60128 	lw	s6,296(sp)
 598:	8fb50124 	lw	s5,292(sp)
 59c:	8fb40120 	lw	s4,288(sp)
 5a0:	8fb3011c 	lw	s3,284(sp)
 5a4:	8fb20118 	lw	s2,280(sp)
 5a8:	8fb10114 	lw	s1,276(sp)
 5ac:	8fb00110 	lw	s0,272(sp)
 5b0:	03e00008 	jr	ra
 5b4:	27bd0130 	addiu	sp,sp,304

000005b8 <corrupted>:
 5b8:	00052c03 	sra	a1,a1,0x10
 5bc:	27bdffc0 	addiu	sp,sp,-64
 5c0:	afb40028 	sw	s4,40(sp)
 5c4:	0080a021 	move	s4,a0
 5c8:	afb1001c 	sw	s1,28(sp)
 5cc:	00c08821 	move	s1,a2
 5d0:	afb20020 	sw	s2,32(sp)
 5d4:	00009021 	move	s2,zero
 5d8:	afb00018 	sw	s0,24(sp)
 5dc:	00008021 	move	s0,zero
 5e0:	30a300ff 	andi	v1,a1,0xff
 5e4:	00031882 	srl	v1,v1,0x2
 5e8:	30a5ffff 	andi	a1,a1,0xffff
 5ec:	00053202 	srl	a2,a1,0x8
 5f0:	30c20007 	andi	v0,a2,0x7
 5f4:	afbf0038 	sw	ra,56(sp)
 5f8:	afb70034 	sw	s7,52(sp)
 5fc:	afb60030 	sw	s6,48(sp)
 600:	afb5002c 	sw	s5,44(sp)
 604:	afb30024 	sw	s3,36(sp)
 608:	92840064 	lbu	a0,100(s4)
 60c:	00021140 	sll	v0,v0,0x5
 610:	10800037 	beqz	a0,6f0 <corrupted+0x138>
 614:	0062b821 	addu	s7,v1,v0
 618:	00a0a821 	move	s5,a1
 61c:	00c0b021 	move	s6,a2
 620:	324700ff 	andi	a3,s2,0xff
 624:	14e00002 	bnez	a3,630 <corrupted+0x78>
 628:	24130001 	li	s3,1
 62c:	8e930060 	lw	s3,96(s4)
 630:	10f60007 	beq	a3,s6,650 <corrupted+0x98>
 634:	02371021 	addu	v0,s1,s7
 638:	90420101 	lbu	v0,257(v0)
 63c:	30e30007 	andi	v1,a3,0x7
 640:	00621007 	srav	v0,v0,v1
 644:	30420001 	andi	v0,v0,0x1
 648:	10400023 	beqz	v0,6d8 <corrupted+0x120>
 64c:	00000000 	nop
 650:	92220100 	lbu	v0,256(s1)
 654:	10e2000c 	beq	a3,v0,688 <corrupted+0xd0>
 658:	02802021 	move	a0,s4
 65c:	02202821 	move	a1,s1
 660:	0c000000 	jal	0 <osPfsChecker>
 664:	00003021 	move	a2,zero
 668:	00402021 	move	a0,v0
 66c:	0004182b 	sltu	v1,zero,a0
 670:	38820003 	xori	v0,a0,0x3
 674:	0002102b 	sltu	v0,zero,v0
 678:	00621824 	and	v1,v1,v0
 67c:	1460001d 	bnez	v1,6f4 <corrupted+0x13c>
 680:	00801021 	move	v0,a0
 684:	a2320100 	sb	s2,256(s1)
 688:	02602821 	move	a1,s3
 68c:	2a020002 	slti	v0,s0,2
 690:	28a30080 	slti	v1,a1,128
 694:	00431024 	and	v0,v0,v1
 698:	1040000c 	beqz	v0,6cc <corrupted+0x114>
 69c:	00051040 	sll	v0,a1,0x1
 6a0:	00512021 	addu	a0,v0,s1
 6a4:	94820000 	lhu	v0,0(a0)
 6a8:	24a50001 	addiu	a1,a1,1
 6ac:	28a30080 	slti	v1,a1,128
 6b0:	00551026 	xor	v0,v0,s5
 6b4:	2c420001 	sltiu	v0,v0,1
 6b8:	02028021 	addu	s0,s0,v0
 6bc:	2a020002 	slti	v0,s0,2
 6c0:	00431024 	and	v0,v0,v1
 6c4:	1440fff7 	bnez	v0,6a4 <corrupted+0xec>
 6c8:	24840002 	addiu	a0,a0,2
 6cc:	2a020002 	slti	v0,s0,2
 6d0:	10400008 	beqz	v0,6f4 <corrupted+0x13c>
 6d4:	24020002 	li	v0,2
 6d8:	92830064 	lbu	v1,100(s4)
 6dc:	26520001 	addiu	s2,s2,1
 6e0:	324200ff 	andi	v0,s2,0xff
 6e4:	0043102b 	sltu	v0,v0,v1
 6e8:	1440ffce 	bnez	v0,624 <corrupted+0x6c>
 6ec:	324700ff 	andi	a3,s2,0xff
 6f0:	02001021 	move	v0,s0
 6f4:	8fbf0038 	lw	ra,56(sp)
 6f8:	8fb70034 	lw	s7,52(sp)
 6fc:	8fb60030 	lw	s6,48(sp)
 700:	8fb5002c 	lw	s5,44(sp)
 704:	8fb40028 	lw	s4,40(sp)
 708:	8fb30024 	lw	s3,36(sp)
 70c:	8fb20020 	lw	s2,32(sp)
 710:	8fb1001c 	lw	s1,28(sp)
 714:	8fb00018 	lw	s0,24(sp)
 718:	03e00008 	jr	ra
 71c:	27bd0040 	addiu	sp,sp,64
```

### pfsinit.o

```nasm
00000000 <osPfsInit>:
   0:	27bdffd8 	addiu	sp,sp,-40
   4:	afb20018 	sw	s2,24(sp)
   8:	00809021 	move	s2,a0
   c:	afb10014 	sw	s1,20(sp)
  10:	00a08821 	move	s1,a1
  14:	afb3001c 	sw	s3,28(sp)
  18:	00c09821 	move	s3,a2
  1c:	afbf0020 	sw	ra,32(sp)
  20:	0c000000 	jal	0 <osPfsInit>
  24:	afb00010 	sw	s0,16(sp)
  28:	02402021 	move	a0,s2
  2c:	0c000000 	jal	0 <osPfsInit>
  30:	02602821 	move	a1,s3
  34:	0c000000 	jal	0 <osPfsInit>
  38:	00408021 	move	s0,v0
  3c:	16000010 	bnez	s0,80 <osPfsInit+0x80>
  40:	02001021 	move	v0,s0
  44:	02202021 	move	a0,s1
  48:	240200ff 	li	v0,255
  4c:	ae320004 	sw	s2,4(s1)
  50:	ae330008 	sw	s3,8(s1)
  54:	ae200000 	sw	zero,0(s1)
  58:	0c000000 	jal	0 <osPfsInit>
  5c:	a2220065 	sb	v0,101(s1)
  60:	00408021 	move	s0,v0
  64:	16000006 	bnez	s0,80 <osPfsInit+0x80>
  68:	02001021 	move	v0,s0
  6c:	0c000000 	jal	0 <osPfsInit>
  70:	02202021 	move	a0,s1
  74:	8e230000 	lw	v1,0(s1)
  78:	34630001 	ori	v1,v1,0x1
  7c:	ae230000 	sw	v1,0(s1)
  80:	8fbf0020 	lw	ra,32(sp)
  84:	8fb3001c 	lw	s3,28(sp)
  88:	8fb20018 	lw	s2,24(sp)
  8c:	8fb10014 	lw	s1,20(sp)
  90:	8fb00010 	lw	s0,16(sp)
  94:	03e00008 	jr	ra
  98:	27bd0028 	addiu	sp,sp,40
  9c:	00000000 	nop
```

### pfsallocatefile.o

```nasm
00000000 <osPfsAllocateFile>:
   0:	27bdfd68 	addiu	sp,sp,-664
   4:	afb00270 	sw	s0,624(sp)
   8:	8fb002ac 	lw	s0,684(sp)
   c:	a7a50256 	sh	a1,598(sp)
  10:	97a50256 	lhu	a1,598(sp)
  14:	afb20278 	sw	s2,632(sp)
  18:	00809021 	move	s2,a0
  1c:	afb60288 	sw	s6,648(sp)
  20:	0000b021 	move	s6,zero
  24:	afb7028c 	sw	s7,652(sp)
  28:	0000b821 	move	s7,zero
  2c:	afb50284 	sw	s5,644(sp)
  30:	0000a821 	move	s5,zero
  34:	afa6025c 	sw	a2,604(sp)
  38:	2cc30001 	sltiu	v1,a2,1
  3c:	afbf0294 	sw	ra,660(sp)
  40:	afbe0290 	sw	s8,656(sp)
  44:	afb40280 	sw	s4,640(sp)
  48:	afb3027c 	sw	s3,636(sp)
  4c:	afb10274 	sw	s1,628(sp)
  50:	2ca20001 	sltiu	v0,a1,1
  54:	00431025 	or	v0,v0,v1
  58:	14400020 	bnez	v0,dc <osPfsAllocateFile+0xdc>
  5c:	afa70264 	sw	a3,612(sp)
  60:	260600ff 	addiu	a2,s0,255
  64:	04c20001 	bltzl	a2,6c <osPfsAllocateFile+0x6c>
  68:	260601fe 	addiu	a2,s0,510
  6c:	00069a03 	sra	s3,a2,0x8
  70:	8fa802a8 	lw	t0,680(sp)
  74:	8fa6025c 	lw	a2,604(sp)
  78:	8fa70264 	lw	a3,612(sp)
  7c:	afa80010 	sw	t0,16(sp)
  80:	8fa802b0 	lw	t0,688(sp)
  84:	02402021 	move	a0,s2
  88:	0c000000 	jal	0 <osPfsAllocateFile>
  8c:	afa80014 	sw	t0,20(sp)
  90:	00401821 	move	v1,v0
  94:	10600003 	beqz	v1,a4 <osPfsAllocateFile+0xa4>
  98:	24020005 	li	v0,5
  9c:	1462008f 	bne	v1,v0,2dc <osPfsAllocateFile+0x2dc>
  a0:	00601021 	move	v0,v1
  a4:	8fa802b0 	lw	t0,688(sp)
  a8:	8d030000 	lw	v1,0(t0)
  ac:	2402ffff 	li	v0,-1
  b0:	1462008a 	bne	v1,v0,2dc <osPfsAllocateFile+0x2dc>
  b4:	24020009 	li	v0,9
  b8:	02402021 	move	a0,s2
  bc:	0c000000 	jal	0 <osPfsAllocateFile>
  c0:	27a50240 	addiu	a1,sp,576
  c4:	8fa20240 	lw	v0,576(sp)
  c8:	0050102a 	slt	v0,v0,s0
  cc:	14400083 	bnez	v0,2dc <osPfsAllocateFile+0x2dc>
  d0:	24020007 	li	v0,7
  d4:	16600003 	bnez	s3,e4 <osPfsAllocateFile+0xe4>
  d8:	02402021 	move	a0,s2
  dc:	080000b7 	j	2dc <osPfsAllocateFile+0x2dc>
  e0:	24020005 	li	v0,5
  e4:	00002821 	move	a1,zero
  e8:	8fa802b0 	lw	t0,688(sp)
  ec:	00003021 	move	a2,zero
  f0:	00003821 	move	a3,zero
  f4:	afa00010 	sw	zero,16(sp)
  f8:	0c000000 	jal	0 <osPfsAllocateFile>
  fc:	afa80014 	sw	t0,20(sp)
 100:	00401821 	move	v1,v0
 104:	10600003 	beqz	v1,114 <osPfsAllocateFile+0x114>
 108:	24020005 	li	v0,5
 10c:	14620073 	bne	v1,v0,2dc <osPfsAllocateFile+0x2dc>
 110:	00601021 	move	v0,v1
 114:	8fa802b0 	lw	t0,688(sp)
 118:	8d030000 	lw	v1,0(t0)
 11c:	2402ffff 	li	v0,-1
 120:	1062006e 	beq	v1,v0,2dc <osPfsAllocateFile+0x2dc>
 124:	24020008 	li	v0,8
 128:	92420064 	lbu	v0,100(s2)
 12c:	1040004a 	beqz	v0,258 <osPfsAllocateFile+0x258>
 130:	00008821 	move	s1,zero
 134:	27b40120 	addiu	s4,sp,288
 138:	02402021 	move	a0,s2
 13c:	27a50020 	addiu	a1,sp,32
 140:	00003021 	move	a2,zero
 144:	323000ff 	andi	s0,s1,0xff
 148:	0c000000 	jal	0 <osPfsAllocateFile>
 14c:	02003821 	move	a3,s0
 150:	00401821 	move	v1,v0
 154:	14600048 	bnez	v1,278 <osPfsAllocateFile+0x278>
 158:	02402021 	move	a0,s2
 15c:	27a50020 	addiu	a1,sp,32
 160:	02603021 	move	a2,s3
 164:	27a70244 	addiu	a3,sp,580
 168:	27a20248 	addiu	v0,sp,584
 16c:	afa20014 	sw	v0,20(sp)
 170:	27a2024c 	addiu	v0,sp,588
 174:	afb00010 	sw	s0,16(sp)
 178:	0c0000c3 	jal	30c <__osPfsDeclearPage>
 17c:	afa20018 	sw	v0,24(sp)
 180:	00401821 	move	v1,v0
 184:	1460003c 	bnez	v1,278 <osPfsAllocateFile+0x278>
 188:	2402ffff 	li	v0,-1
 18c:	8fa30244 	lw	v1,580(sp)
 190:	1062002b 	beq	v1,v0,240 <osPfsAllocateFile+0x240>
 194:	00000000 	nop
 198:	12a0000f 	beqz	s5,1d8 <osPfsAllocateFile+0x1d8>
 19c:	02402021 	move	a0,s2
 1a0:	02802821 	move	a1,s4
 1a4:	00161040 	sll	v0,s6,0x1
 1a8:	02821021 	addu	v0,s4,v0
 1ac:	a0510000 	sb	s1,0(v0)
 1b0:	8fa30244 	lw	v1,580(sp)
 1b4:	24060001 	li	a2,1
 1b8:	32e700ff 	andi	a3,s7,0xff
 1bc:	0c000000 	jal	0 <osPfsAllocateFile>
 1c0:	a0430001 	sb	v1,1(v0)
 1c4:	00401821 	move	v1,v0
 1c8:	10600006 	beqz	v1,1e4 <osPfsAllocateFile+0x1e4>
 1cc:	00000000 	nop
 1d0:	080000b7 	j	2dc <osPfsAllocateFile+0x2dc>
 1d4:	00000000 	nop
 1d8:	306300ff 	andi	v1,v1,0xff
 1dc:	00111200 	sll	v0,s1,0x8
 1e0:	0043f025 	or	s8,v0,v1
 1e4:	8fa20248 	lw	v0,584(sp)
 1e8:	0053102a 	slt	v0,v0,s3
 1ec:	1440000c 	bnez	v0,220 <osPfsAllocateFile+0x220>
 1f0:	27a40020 	addiu	a0,sp,32
 1f4:	00009821 	move	s3,zero
 1f8:	02402021 	move	a0,s2
 1fc:	27a50020 	addiu	a1,sp,32
 200:	24060001 	li	a2,1
 204:	0c000000 	jal	0 <osPfsAllocateFile>
 208:	322700ff 	andi	a3,s1,0xff
 20c:	00401821 	move	v1,v0
 210:	10600011 	beqz	v1,258 <osPfsAllocateFile+0x258>
 214:	00000000 	nop
 218:	080000b7 	j	2dc <osPfsAllocateFile+0x2dc>
 21c:	00000000 	nop
 220:	27a50120 	addiu	a1,sp,288
 224:	0c000000 	jal	0 <osPfsAllocateFile>
 228:	24060100 	li	a2,256
 22c:	8fb6024c 	lw	s6,588(sp)
 230:	8fa20248 	lw	v0,584(sp)
 234:	0220b821 	move	s7,s1
 238:	26b50001 	addiu	s5,s5,1
 23c:	02629823 	subu	s3,s3,v0
 240:	92430064 	lbu	v1,100(s2)
 244:	26310001 	addiu	s1,s1,1
 248:	322200ff 	andi	v0,s1,0xff
 24c:	0043102b 	sltu	v0,v0,v1
 250:	1440ffba 	bnez	v0,13c <osPfsAllocateFile+0x13c>
 254:	02402021 	move	a0,s2
 258:	1e600020 	bgtz	s3,2dc <osPfsAllocateFile+0x2dc>
 25c:	24020003 	li	v0,3
 260:	8fa30244 	lw	v1,580(sp)
 264:	2402ffff 	li	v0,-1
 268:	14620005 	bne	v1,v0,280 <osPfsAllocateFile+0x280>
 26c:	27a50230 	addiu	a1,sp,560
 270:	080000b7 	j	2dc <osPfsAllocateFile+0x2dc>
 274:	24020003 	li	v0,3
 278:	080000b7 	j	2dc <osPfsAllocateFile+0x2dc>
 27c:	00601021 	move	v0,v1
 280:	97a80256 	lhu	t0,598(sp)
 284:	8fa40264 	lw	a0,612(sp)
 288:	a7a80224 	sh	t0,548(sp)
 28c:	8fa8025c 	lw	t0,604(sp)
 290:	24060010 	li	a2,16
 294:	a7be0226 	sh	s8,550(sp)
 298:	a7a0022a 	sh	zero,554(sp)
 29c:	0c000000 	jal	0 <osPfsAllocateFile>
 2a0:	afa80220 	sw	t0,544(sp)
 2a4:	8fa402a8 	lw	a0,680(sp)
 2a8:	27a5022c 	addiu	a1,sp,556
 2ac:	0c000000 	jal	0 <osPfsAllocateFile>
 2b0:	24060004 	li	a2,4
 2b4:	8fa802b0 	lw	t0,688(sp)
 2b8:	8e46005c 	lw	a2,92(s2)
 2bc:	8d020000 	lw	v0,0(t0)
 2c0:	27a70220 	addiu	a3,sp,544
 2c4:	afa00010 	sw	zero,16(sp)
 2c8:	8e440004 	lw	a0,4(s2)
 2cc:	8e450008 	lw	a1,8(s2)
 2d0:	00c23021 	addu	a2,a2,v0
 2d4:	0c000000 	jal	0 <osPfsAllocateFile>
 2d8:	30c6ffff 	andi	a2,a2,0xffff
 2dc:	8fbf0294 	lw	ra,660(sp)
 2e0:	8fbe0290 	lw	s8,656(sp)
 2e4:	8fb7028c 	lw	s7,652(sp)
 2e8:	8fb60288 	lw	s6,648(sp)
 2ec:	8fb50284 	lw	s5,644(sp)
 2f0:	8fb40280 	lw	s4,640(sp)
 2f4:	8fb3027c 	lw	s3,636(sp)
 2f8:	8fb20278 	lw	s2,632(sp)
 2fc:	8fb10274 	lw	s1,628(sp)
 300:	8fb00270 	lw	s0,624(sp)
 304:	03e00008 	jr	ra
 308:	27bd0298 	addiu	sp,sp,664

0000030c <__osPfsDeclearPage>:
 30c:	24020001 	li	v0,1
 310:	8faa0014 	lw	t2,20(sp)
 314:	93ab0013 	lbu	t3,19(sp)
 318:	8fae0018 	lw	t6,24(sp)
 31c:	15600002 	bnez	t3,328 <__osPfsDeclearPage+0x1c>
 320:	00007821 	move	t7,zero
 324:	8c820060 	lw	v0,96(a0)
 328:	00402021 	move	a0,v0
 32c:	28820080 	slti	v0,a0,128
 330:	1040000a 	beqz	v0,35c <__osPfsDeclearPage+0x50>
 334:	00041040 	sll	v0,a0,0x1
 338:	24080003 	li	t0,3
 33c:	00451821 	addu	v1,v0,a1
 340:	94620000 	lhu	v0,0(v1)
 344:	10480006 	beq	v0,t0,360 <__osPfsDeclearPage+0x54>
 348:	24020080 	li	v0,128
 34c:	24840001 	addiu	a0,a0,1
 350:	28820080 	slti	v0,a0,128
 354:	1440fffa 	bnez	v0,340 <__osPfsDeclearPage+0x34>
 358:	24630002 	addiu	v1,v1,2
 35c:	24020080 	li	v0,128
 360:	14820004 	bne	a0,v0,374 <__osPfsDeclearPage+0x68>
 364:	24030001 	li	v1,1
 368:	2402ffff 	li	v0,-1
 36c:	08000107 	j	41c <__osPfsDeclearPage+0x110>
 370:	ace20000 	sw	v0,0(a3)
 374:	ad430000 	sw	v1,0(t2)
 378:	00804021 	move	t0,a0
 37c:	25040001 	addiu	a0,t0,1
 380:	0066182a 	slt	v1,v1,a2
 384:	28820080 	slti	v0,a0,128
 388:	00621824 	and	v1,v1,v0
 38c:	10600015 	beqz	v1,3e4 <__osPfsDeclearPage+0xd8>
 390:	01006821 	move	t5,t0
 394:	240c0003 	li	t4,3
 398:	00041040 	sll	v0,a0,0x1
 39c:	00454821 	addu	t1,v0,a1
 3a0:	95220000 	lhu	v0,0(t1)
 3a4:	144c0008 	bne	v0,t4,3c8 <__osPfsDeclearPage+0xbc>
 3a8:	00081040 	sll	v0,t0,0x1
 3ac:	00a21021 	addu	v0,a1,v0
 3b0:	a04b0000 	sb	t3,0(v0)
 3b4:	a0440001 	sb	a0,1(v0)
 3b8:	8d420000 	lw	v0,0(t2)
 3bc:	00804021 	move	t0,a0
 3c0:	24420001 	addiu	v0,v0,1
 3c4:	ad420000 	sw	v0,0(t2)
 3c8:	8d430000 	lw	v1,0(t2)
 3cc:	24840001 	addiu	a0,a0,1
 3d0:	28820080 	slti	v0,a0,128
 3d4:	0066182a 	slt	v1,v1,a2
 3d8:	00621824 	and	v1,v1,v0
 3dc:	1460fff0 	bnez	v1,3a0 <__osPfsDeclearPage+0x94>
 3e0:	25290002 	addiu	t1,t1,2
 3e4:	24020080 	li	v0,128
 3e8:	14820007 	bne	a0,v0,408 <__osPfsDeclearPage+0xfc>
 3ec:	aced0000 	sw	t5,0(a3)
 3f0:	8d420000 	lw	v0,0(t2)
 3f4:	0046102a 	slt	v0,v0,a2
 3f8:	50400004 	beqzl	v0,40c <__osPfsDeclearPage+0x100>
 3fc:	00081040 	sll	v0,t0,0x1
 400:	08000107 	j	41c <__osPfsDeclearPage+0x110>
 404:	adc80000 	sw	t0,0(t6)
 408:	00081040 	sll	v0,t0,0x1
 40c:	00a21021 	addu	v0,a1,v0
 410:	24030001 	li	v1,1
 414:	a4430000 	sh	v1,0(v0)
 418:	adc00000 	sw	zero,0(t6)
 41c:	03e00008 	jr	ra
 420:	01e01021 	move	v0,t7
```

### pfsdeletefile.o

```nasm
00000000 <osPfsDeleteFile>:
   0:	27bdfea0 	addiu	sp,sp,-352
   4:	afb10144 	sw	s1,324(sp)
   8:	00808821 	move	s1,a0
   c:	8fa80170 	lw	t0,368(sp)
  10:	30a5ffff 	andi	a1,a1,0xffff
  14:	2ca20001 	sltiu	v0,a1,1
  18:	2cc30001 	sltiu	v1,a2,1
  1c:	00431025 	or	v0,v0,v1
  20:	afbf0158 	sw	ra,344(sp)
  24:	afb50154 	sw	s5,340(sp)
  28:	afb40150 	sw	s4,336(sp)
  2c:	afb3014c 	sw	s3,332(sp)
  30:	afb20148 	sw	s2,328(sp)
  34:	10400003 	beqz	v0,44 <osPfsDeleteFile+0x44>
  38:	afb00140 	sw	s0,320(sp)
  3c:	08000062 	j	188 <osPfsDeleteFile+0x188>
  40:	24020005 	li	v0,5
  44:	02202021 	move	a0,s1
  48:	27a20138 	addiu	v0,sp,312
  4c:	afa80010 	sw	t0,16(sp)
  50:	0c000000 	jal	0 <osPfsDeleteFile>
  54:	afa20014 	sw	v0,20(sp)
  58:	1440004b 	bnez	v0,188 <osPfsDeleteFile+0x188>
  5c:	00000000 	nop
  60:	92220065 	lbu	v0,101(s1)
  64:	10400005 	beqz	v0,7c <osPfsDeleteFile+0x7c>
  68:	02202021 	move	a0,s1
  6c:	0c000000 	jal	0 <osPfsDeleteFile>
  70:	00002821 	move	a1,zero
  74:	14400044 	bnez	v0,188 <osPfsDeleteFile+0x188>
  78:	00000000 	nop
  7c:	8e240004 	lw	a0,4(s1)
  80:	8e26005c 	lw	a2,92(s1)
  84:	8fa20138 	lw	v0,312(sp)
  88:	8e250008 	lw	a1,8(s1)
  8c:	27a70118 	addiu	a3,sp,280
  90:	00c23021 	addu	a2,a2,v0
  94:	0c000000 	jal	0 <osPfsDeleteFile>
  98:	30c6ffff 	andi	a2,a2,0xffff
  9c:	1440003a 	bnez	v0,188 <osPfsDeleteFile+0x188>
  a0:	00000000 	nop
  a4:	93b3011e 	lbu	s3,286(sp)
  a8:	92220064 	lbu	v0,100(s1)
  ac:	93b2011f 	lbu	s2,287(sp)
  b0:	327000ff 	andi	s0,s3,0xff
  b4:	0202102b 	sltu	v0,s0,v0
  b8:	10400032 	beqz	v0,184 <osPfsDeleteFile+0x184>
  bc:	27b4013c 	addiu	s4,sp,316
  c0:	24150001 	li	s5,1
  c4:	02202021 	move	a0,s1
  c8:	27a50018 	addiu	a1,sp,24
  cc:	00003021 	move	a2,zero
  d0:	0c000000 	jal	0 <osPfsDeleteFile>
  d4:	02003821 	move	a3,s0
  d8:	1440002b 	bnez	v0,188 <osPfsDeleteFile+0x188>
  dc:	02202021 	move	a0,s1
  e0:	afb40010 	sw	s4,16(sp)
  e4:	27a50018 	addiu	a1,sp,24
  e8:	02403021 	move	a2,s2
  ec:	0c00006b 	jal	1ac <__osPfsReleasePages>
  f0:	02003821 	move	a3,s0
  f4:	14400024 	bnez	v0,188 <osPfsDeleteFile+0x188>
  f8:	02202021 	move	a0,s1
  fc:	27a50018 	addiu	a1,sp,24
 100:	24060001 	li	a2,1
 104:	0c000000 	jal	0 <osPfsDeleteFile>
 108:	02003821 	move	a3,s0
 10c:	1440001e 	bnez	v0,188 <osPfsDeleteFile+0x188>
 110:	00000000 	nop
 114:	97a2013c 	lhu	v0,316(sp)
 118:	10550008 	beq	v0,s5,13c <osPfsDeleteFile+0x13c>
 11c:	00000000 	nop
 120:	93b3013c 	lbu	s3,316(sp)
 124:	92220064 	lbu	v0,100(s1)
 128:	93b2013d 	lbu	s2,317(sp)
 12c:	327000ff 	andi	s0,s3,0xff
 130:	0202102b 	sltu	v0,s0,v0
 134:	1440ffe4 	bnez	v0,c8 <osPfsDeleteFile+0xc8>
 138:	02202021 	move	a0,s1
 13c:	92220064 	lbu	v0,100(s1)
 140:	0262102b 	sltu	v0,s3,v0
 144:	1040000f 	beqz	v0,184 <osPfsDeleteFile+0x184>
 148:	27b00118 	addiu	s0,sp,280
 14c:	02002021 	move	a0,s0
 150:	0c000000 	jal	0 <osPfsDeleteFile>
 154:	24050020 	li	a1,32
 158:	8e26005c 	lw	a2,92(s1)
 15c:	8fa20138 	lw	v0,312(sp)
 160:	afa00010 	sw	zero,16(sp)
 164:	8e240004 	lw	a0,4(s1)
 168:	8e250008 	lw	a1,8(s1)
 16c:	02003821 	move	a3,s0
 170:	00c23021 	addu	a2,a2,v0
 174:	0c000000 	jal	0 <osPfsDeleteFile>
 178:	30c6ffff 	andi	a2,a2,0xffff
 17c:	08000062 	j	188 <osPfsDeleteFile+0x188>
 180:	00000000 	nop
 184:	24020003 	li	v0,3
 188:	8fbf0158 	lw	ra,344(sp)
 18c:	8fb50154 	lw	s5,340(sp)
 190:	8fb40150 	lw	s4,336(sp)
 194:	8fb3014c 	lw	s3,332(sp)
 198:	8fb20148 	lw	s2,328(sp)
 19c:	8fb10144 	lw	s1,324(sp)
 1a0:	8fb00140 	lw	s0,320(sp)
 1a4:	03e00008 	jr	ra
 1a8:	27bd0160 	addiu	sp,sp,352

000001ac <__osPfsReleasePages>:
 1ac:	8fa90010 	lw	t1,16(sp)
 1b0:	00071200 	sll	v0,a3,0x8
 1b4:	30c600ff 	andi	a2,a2,0xff
 1b8:	00461825 	or	v1,v0,a2
 1bc:	24080003 	li	t0,3
 1c0:	30e700ff 	andi	a3,a3,0xff
 1c4:	00601021 	move	v0,v1
 1c8:	304300ff 	andi	v1,v0,0xff
 1cc:	00031840 	sll	v1,v1,0x1
 1d0:	00651821 	addu	v1,v1,a1
 1d4:	94630000 	lhu	v1,0(v1)
 1d8:	304200ff 	andi	v0,v0,0xff
 1dc:	00021040 	sll	v0,v0,0x1
 1e0:	00a21021 	addu	v0,a1,v0
 1e4:	a4480000 	sh	t0,0(v0)
 1e8:	8c820060 	lw	v0,96(a0)
 1ec:	3066ffff 	andi	a2,v1,0xffff
 1f0:	00c2102a 	slt	v0,a2,v0
 1f4:	54400005 	bnezl	v0,20c <__osPfsReleasePages+0x60>
 1f8:	a5230000 	sh	v1,0(t1)
 1fc:	00061202 	srl	v0,a2,0x8
 200:	1047fff1 	beq	v0,a3,1c8 <__osPfsReleasePages+0x1c>
 204:	00601021 	move	v0,v1
 208:	a5230000 	sh	v1,0(t1)
 20c:	03e00008 	jr	ra
 210:	00001021 	move	v0,zero
	...
```

### pfsreadwritefile.o

```nasm
00000000 <osPfsReadWriteFile>:
   0:	27bdfea0 	addiu	sp,sp,-352
   4:	afb60158 	sw	s6,344(sp)
   8:	8fb60170 	lw	s6,368(sp)
   c:	afb00140 	sw	s0,320(sp)
  10:	00808021 	move	s0,a0
  14:	afb50154 	sw	s5,340(sp)
  18:	00a0a821 	move	s5,a1
  1c:	afb10144 	sw	s1,324(sp)
  20:	00e08821 	move	s1,a3
  24:	afbf015c 	sw	ra,348(sp)
  28:	afb40150 	sw	s4,336(sp)
  2c:	afb3014c 	sw	s3,332(sp)
  30:	afb20148 	sw	s2,328(sp)
  34:	8e020050 	lw	v0,80(s0)
  38:	00151fc2 	srl	v1,s5,0x1f
  3c:	02a2102a 	slt	v0,s5,v0
  40:	38420001 	xori	v0,v0,0x1
  44:	00431025 	or	v0,v0,v1
  48:	1440003f 	bnez	v0,148 <osPfsReadWriteFile+0x148>
  4c:	00c0a021 	move	s4,a2
  50:	1ac0003d 	blez	s6,148 <osPfsReadWriteFile+0x148>
  54:	32c2001f 	andi	v0,s6,0x1f
  58:	544000ef 	bnezl	v0,418 <osPfsReadWriteFile+0x418>
  5c:	24020005 	li	v0,5
  60:	06200039 	bltz	s1,148 <osPfsReadWriteFile+0x148>
  64:	3222001f 	andi	v0,s1,0x1f
  68:	144000eb 	bnez	v0,418 <osPfsReadWriteFile+0x418>
  6c:	24020005 	li	v0,5
  70:	8e020000 	lw	v0,0(s0)
  74:	30420001 	andi	v0,v0,0x1
  78:	104000e7 	beqz	v0,418 <osPfsReadWriteFile+0x418>
  7c:	24020005 	li	v0,5
  80:	0c000000 	jal	0 <osPfsReadWriteFile>
  84:	02002021 	move	a0,s0
  88:	24030002 	li	v1,2
  8c:	104300e2 	beq	v0,v1,418 <osPfsReadWriteFile+0x418>
  90:	24020002 	li	v0,2
  94:	92020065 	lbu	v0,101(s0)
  98:	10400006 	beqz	v0,b4 <osPfsReadWriteFile+0xb4>
  9c:	02002021 	move	a0,s0
  a0:	0c000000 	jal	0 <osPfsReadWriteFile>
  a4:	00002821 	move	a1,zero
  a8:	00401821 	move	v1,v0
  ac:	146000da 	bnez	v1,418 <osPfsReadWriteFile+0x418>
  b0:	00000000 	nop
  b4:	8e040004 	lw	a0,4(s0)
  b8:	8e06005c 	lw	a2,92(s0)
  bc:	8e050008 	lw	a1,8(s0)
  c0:	27a70018 	addiu	a3,sp,24
  c4:	00d53021 	addu	a2,a2,s5
  c8:	0c000000 	jal	0 <osPfsReadWriteFile>
  cc:	30c6ffff 	andi	a2,a2,0xffff
  d0:	00401821 	move	v1,v0
  d4:	146000d0 	bnez	v1,418 <osPfsReadWriteFile+0x418>
  d8:	00000000 	nop
  dc:	97a2001c 	lhu	v0,28(sp)
  e0:	104000cd 	beqz	v0,418 <osPfsReadWriteFile+0x418>
  e4:	24020005 	li	v0,5
  e8:	8fa20018 	lw	v0,24(sp)
  ec:	104000ca 	beqz	v0,418 <osPfsReadWriteFile+0x418>
  f0:	24020005 	li	v0,5
  f4:	97a2001e 	lhu	v0,30(sp)
  f8:	8e030060 	lw	v1,96(s0)
  fc:	0043102a 	slt	v0,v0,v1
 100:	1440000d 	bnez	v0,138 <osPfsReadWriteFile+0x138>
 104:	00000000 	nop
 108:	93a2001e 	lbu	v0,30(sp)
 10c:	92030064 	lbu	v1,100(s0)
 110:	0043102b 	sltu	v0,v0,v1
 114:	10400008 	beqz	v0,138 <osPfsReadWriteFile+0x138>
 118:	00000000 	nop
 11c:	93a2001f 	lbu	v0,31(sp)
 120:	2c430001 	sltiu	v1,v0,1
 124:	2c420080 	sltiu	v0,v0,128
 128:	38420001 	xori	v0,v0,0x1
 12c:	00621825 	or	v1,v1,v0
 130:	50600007 	beqzl	v1,150 <osPfsReadWriteFile+0x150>
 134:	328200ff 	andi	v0,s4,0xff
 138:	97a4001e 	lhu	a0,30(sp)
 13c:	24030001 	li	v1,1
 140:	148300b5 	bne	a0,v1,418 <osPfsReadWriteFile+0x418>
 144:	24020003 	li	v0,3
 148:	08000106 	j	418 <osPfsReadWriteFile+0x418>
 14c:	24020005 	li	v0,5
 150:	14400007 	bnez	v0,170 <osPfsReadWriteFile+0x170>
 154:	240200ff 	li	v0,255
 158:	93a20020 	lbu	v0,32(sp)
 15c:	30420002 	andi	v0,v0,0x2
 160:	14400003 	bnez	v0,170 <osPfsReadWriteFile+0x170>
 164:	240200ff 	li	v0,255
 168:	08000106 	j	418 <osPfsReadWriteFile+0x418>
 16c:	24020006 	li	v0,6
 170:	02203821 	move	a3,s1
 174:	04e10002 	bgez	a3,180 <osPfsReadWriteFile+0x180>
 178:	a3a20138 	sb	v0,312(sp)
 17c:	24e7001f 	addiu	a3,a3,31
 180:	97a2001e 	lhu	v0,30(sp)
 184:	00078943 	sra	s1,a3,0x5
 188:	a7a2013a 	sh	v0,314(sp)
 18c:	2a220008 	slti	v0,s1,8
 190:	1440002c 	bnez	v0,244 <osPfsReadWriteFile+0x244>
 194:	02c01021 	move	v0,s6
 198:	27b20038 	addiu	s2,sp,56
 19c:	24130001 	li	s3,1
 1a0:	93a3013a 	lbu	v1,314(sp)
 1a4:	93a20138 	lbu	v0,312(sp)
 1a8:	306700ff 	andi	a3,v1,0xff
 1ac:	10e20007 	beq	a3,v0,1cc <osPfsReadWriteFile+0x1cc>
 1b0:	02002021 	move	a0,s0
 1b4:	a3a30138 	sb	v1,312(sp)
 1b8:	02402821 	move	a1,s2
 1bc:	0c000000 	jal	0 <osPfsReadWriteFile>
 1c0:	00003021 	move	a2,zero
 1c4:	1440001a 	bnez	v0,230 <osPfsReadWriteFile+0x230>
 1c8:	00401821 	move	v1,v0
 1cc:	93a2013b 	lbu	v0,315(sp)
 1d0:	00021040 	sll	v0,v0,0x1
 1d4:	00521021 	addu	v0,v0,s2
 1d8:	94430000 	lhu	v1,0(v0)
 1dc:	a7a3013a 	sh	v1,314(sp)
 1e0:	8e020060 	lw	v0,96(s0)
 1e4:	0062182a 	slt	v1,v1,v0
 1e8:	1460000d 	bnez	v1,220 <osPfsReadWriteFile+0x220>
 1ec:	00000000 	nop
 1f0:	93a2013a 	lbu	v0,314(sp)
 1f4:	92030064 	lbu	v1,100(s0)
 1f8:	0043102b 	sltu	v0,v0,v1
 1fc:	10400008 	beqz	v0,220 <osPfsReadWriteFile+0x220>
 200:	00000000 	nop
 204:	93a2013b 	lbu	v0,315(sp)
 208:	2c430001 	sltiu	v1,v0,1
 20c:	2c420080 	sltiu	v0,v0,128
 210:	38420001 	xori	v0,v0,0x1
 214:	00621825 	or	v1,v1,v0
 218:	50600005 	beqzl	v1,230 <osPfsReadWriteFile+0x230>
 21c:	00001821 	move	v1,zero
 220:	97a2013a 	lhu	v0,314(sp)
 224:	14530002 	bne	v0,s3,230 <osPfsReadWriteFile+0x230>
 228:	24030003 	li	v1,3
 22c:	24030005 	li	v1,5
 230:	14600074 	bnez	v1,404 <osPfsReadWriteFile+0x404>
 234:	2631fff8 	addiu	s1,s1,-8
 238:	2a220008 	slti	v0,s1,8
 23c:	1040ffd8 	beqz	v0,1a0 <osPfsReadWriteFile+0x1a0>
 240:	02c01021 	move	v0,s6
 244:	04420001 	bltzl	v0,24c <osPfsReadWriteFile+0x24c>
 248:	2442001f 	addiu	v0,v0,31
 24c:	00029943 	sra	s3,v0,0x5
 250:	8fb20174 	lw	s2,372(sp)
 254:	5a60004e 	blezl	s3,390 <osPfsReadWriteFile+0x390>
 258:	328300ff 	andi	v1,s4,0xff
 25c:	24160001 	li	s6,1
 260:	24020008 	li	v0,8
 264:	16220028 	bne	s1,v0,308 <osPfsReadWriteFile+0x308>
 268:	00000000 	nop
 26c:	93a3013a 	lbu	v1,314(sp)
 270:	93a20138 	lbu	v0,312(sp)
 274:	306700ff 	andi	a3,v1,0xff
 278:	10e20008 	beq	a3,v0,29c <osPfsReadWriteFile+0x29c>
 27c:	27b10038 	addiu	s1,sp,56
 280:	a3a30138 	sb	v1,312(sp)
 284:	02002021 	move	a0,s0
 288:	02202821 	move	a1,s1
 28c:	0c000000 	jal	0 <osPfsReadWriteFile>
 290:	00003021 	move	a2,zero
 294:	1440001a 	bnez	v0,300 <osPfsReadWriteFile+0x300>
 298:	00401821 	move	v1,v0
 29c:	93a2013b 	lbu	v0,315(sp)
 2a0:	00021040 	sll	v0,v0,0x1
 2a4:	00511021 	addu	v0,v0,s1
 2a8:	94430000 	lhu	v1,0(v0)
 2ac:	a7a3013a 	sh	v1,314(sp)
 2b0:	8e020060 	lw	v0,96(s0)
 2b4:	0062182a 	slt	v1,v1,v0
 2b8:	1460000d 	bnez	v1,2f0 <osPfsReadWriteFile+0x2f0>
 2bc:	00000000 	nop
 2c0:	93a2013a 	lbu	v0,314(sp)
 2c4:	92030064 	lbu	v1,100(s0)
 2c8:	0043102b 	sltu	v0,v0,v1
 2cc:	10400008 	beqz	v0,2f0 <osPfsReadWriteFile+0x2f0>
 2d0:	00000000 	nop
 2d4:	93a2013b 	lbu	v0,315(sp)
 2d8:	2c430001 	sltiu	v1,v0,1
 2dc:	2c420080 	sltiu	v0,v0,128
 2e0:	38420001 	xori	v0,v0,0x1
 2e4:	00621825 	or	v1,v1,v0
 2e8:	50600005 	beqzl	v1,300 <osPfsReadWriteFile+0x300>
 2ec:	00001821 	move	v1,zero
 2f0:	97a2013a 	lhu	v0,314(sp)
 2f4:	14560002 	bne	v0,s6,300 <osPfsReadWriteFile+0x300>
 2f8:	24030003 	li	v1,3
 2fc:	24030005 	li	v1,5
 300:	14600040 	bnez	v1,404 <osPfsReadWriteFile+0x404>
 304:	00008821 	move	s1,zero
 308:	92020065 	lbu	v0,101(s0)
 30c:	93a5013a 	lbu	a1,314(sp)
 310:	10450006 	beq	v0,a1,32c <osPfsReadWriteFile+0x32c>
 314:	00000000 	nop
 318:	0c000000 	jal	0 <osPfsReadWriteFile>
 31c:	02002021 	move	a0,s0
 320:	00401821 	move	v1,v0
 324:	1460003c 	bnez	v1,418 <osPfsReadWriteFile+0x418>
 328:	00601021 	move	v0,v1
 32c:	93a2013b 	lbu	v0,315(sp)
 330:	000210c0 	sll	v0,v0,0x3
 334:	00513021 	addu	a2,v0,s1
 338:	328200ff 	andi	v0,s4,0xff
 33c:	54400008 	bnezl	v0,360 <osPfsReadWriteFile+0x360>
 340:	afa00010 	sw	zero,16(sp)
 344:	8e040004 	lw	a0,4(s0)
 348:	8e050008 	lw	a1,8(s0)
 34c:	30c6ffff 	andi	a2,a2,0xffff
 350:	0c000000 	jal	0 <osPfsReadWriteFile>
 354:	02403821 	move	a3,s2
 358:	080000de 	j	378 <osPfsReadWriteFile+0x378>
 35c:	00401821 	move	v1,v0
 360:	8e040004 	lw	a0,4(s0)
 364:	8e050008 	lw	a1,8(s0)
 368:	30c6ffff 	andi	a2,a2,0xffff
 36c:	0c000000 	jal	0 <osPfsReadWriteFile>
 370:	02403821 	move	a3,s2
 374:	00401821 	move	v1,v0
 378:	14600022 	bnez	v1,404 <osPfsReadWriteFile+0x404>
 37c:	26520020 	addiu	s2,s2,32
 380:	2673ffff 	addiu	s3,s3,-1
 384:	1e60ffb6 	bgtz	s3,260 <osPfsReadWriteFile+0x260>
 388:	26310001 	addiu	s1,s1,1
 38c:	328300ff 	andi	v1,s4,0xff
 390:	24020001 	li	v0,1
 394:	1462001d 	bne	v1,v0,40c <osPfsReadWriteFile+0x40c>
 398:	00000000 	nop
 39c:	93a30020 	lbu	v1,32(sp)
 3a0:	30620002 	andi	v0,v1,0x2
 3a4:	14400019 	bnez	v0,40c <osPfsReadWriteFile+0x40c>
 3a8:	34620002 	ori	v0,v1,0x2
 3ac:	a3a20020 	sb	v0,32(sp)
 3b0:	92020065 	lbu	v0,101(s0)
 3b4:	10400006 	beqz	v0,3d0 <osPfsReadWriteFile+0x3d0>
 3b8:	02002021 	move	a0,s0
 3bc:	0c000000 	jal	0 <osPfsReadWriteFile>
 3c0:	00002821 	move	a1,zero
 3c4:	00401821 	move	v1,v0
 3c8:	14600013 	bnez	v1,418 <osPfsReadWriteFile+0x418>
 3cc:	00000000 	nop
 3d0:	8e06005c 	lw	a2,92(s0)
 3d4:	afa00010 	sw	zero,16(sp)
 3d8:	8e040004 	lw	a0,4(s0)
 3dc:	8e050008 	lw	a1,8(s0)
 3e0:	27a70018 	addiu	a3,sp,24
 3e4:	00d53021 	addu	a2,a2,s5
 3e8:	0c000000 	jal	0 <osPfsReadWriteFile>
 3ec:	30c6ffff 	andi	a2,a2,0xffff
 3f0:	00401821 	move	v1,v0
 3f4:	10600005 	beqz	v1,40c <osPfsReadWriteFile+0x40c>
 3f8:	00000000 	nop
 3fc:	08000106 	j	418 <osPfsReadWriteFile+0x418>
 400:	00000000 	nop
 404:	08000106 	j	418 <osPfsReadWriteFile+0x418>
 408:	00601021 	move	v0,v1
 40c:	8e040004 	lw	a0,4(s0)
 410:	0c000000 	jal	0 <osPfsReadWriteFile>
 414:	8e050008 	lw	a1,8(s0)
 418:	8fbf015c 	lw	ra,348(sp)
 41c:	8fb60158 	lw	s6,344(sp)
 420:	8fb50154 	lw	s5,340(sp)
 424:	8fb40150 	lw	s4,336(sp)
 428:	8fb3014c 	lw	s3,332(sp)
 42c:	8fb20148 	lw	s2,328(sp)
 430:	8fb10144 	lw	s1,324(sp)
 434:	8fb00140 	lw	s0,320(sp)
 438:	03e00008 	jr	ra
 43c:	27bd0160 	addiu	sp,sp,352
```

### pfsfilestate.o

```nasm
00000000 <osPfsFileState>:
   0:	27bdfeb0 	addiu	sp,sp,-336
   4:	afb10134 	sw	s1,308(sp)
   8:	00808821 	move	s1,a0
   c:	afb00130 	sw	s0,304(sp)
  10:	00a08021 	move	s0,a1
  14:	afbf0148 	sw	ra,328(sp)
  18:	afb50144 	sw	s5,324(sp)
  1c:	afb40140 	sw	s4,320(sp)
  20:	afb3013c 	sw	s3,316(sp)
  24:	afb20138 	sw	s2,312(sp)
  28:	8e220050 	lw	v0,80(s1)
  2c:	00101fc2 	srl	v1,s0,0x1f
  30:	0202102a 	slt	v0,s0,v0
  34:	38420001 	xori	v0,v0,0x1
  38:	00431025 	or	v0,v0,v1
  3c:	1440001f 	bnez	v0,bc <osPfsFileState+0xbc>
  40:	00c0a021 	move	s4,a2
  44:	8e220000 	lw	v0,0(s1)
  48:	30420001 	andi	v0,v0,0x1
  4c:	10400048 	beqz	v0,170 <osPfsFileState+0x170>
  50:	24020005 	li	v0,5
  54:	0c000000 	jal	0 <osPfsFileState>
  58:	02202021 	move	a0,s1
  5c:	14400044 	bnez	v0,170 <osPfsFileState+0x170>
  60:	00000000 	nop
  64:	92220065 	lbu	v0,101(s1)
  68:	10400005 	beqz	v0,80 <osPfsFileState+0x80>
  6c:	02202021 	move	a0,s1
  70:	0c000000 	jal	0 <osPfsFileState>
  74:	00002821 	move	a1,zero
  78:	1440003d 	bnez	v0,170 <osPfsFileState+0x170>
  7c:	00000000 	nop
  80:	8e240004 	lw	a0,4(s1)
  84:	8e26005c 	lw	a2,92(s1)
  88:	8e250008 	lw	a1,8(s1)
  8c:	27a70110 	addiu	a3,sp,272
  90:	00d03021 	addu	a2,a2,s0
  94:	0c000000 	jal	0 <osPfsFileState>
  98:	30c6ffff 	andi	a2,a2,0xffff
  9c:	14400034 	bnez	v0,170 <osPfsFileState+0x170>
  a0:	00000000 	nop
  a4:	97a20114 	lhu	v0,276(sp)
  a8:	10400031 	beqz	v0,170 <osPfsFileState+0x170>
  ac:	24020005 	li	v0,5
  b0:	8fa20110 	lw	v0,272(sp)
  b4:	14400003 	bnez	v0,c4 <osPfsFileState+0xc4>
  b8:	00009821 	move	s3,zero
  bc:	0800005c 	j	170 <osPfsFileState+0x170>
  c0:	24020005 	li	v0,5
  c4:	97b00116 	lhu	s0,278(sp)
  c8:	241200ff 	li	s2,255
  cc:	27b50010 	addiu	s5,sp,16
  d0:	8e220060 	lw	v0,96(s1)
  d4:	3203ffff 	andi	v1,s0,0xffff
  d8:	0062102a 	slt	v0,v1,v0
  dc:	14400010 	bnez	v0,120 <osPfsFileState+0x120>
  e0:	00031202 	srl	v0,v1,0x8
  e4:	304700ff 	andi	a3,v0,0xff
  e8:	10f20007 	beq	a3,s2,108 <osPfsFileState+0x108>
  ec:	02202021 	move	a0,s1
  f0:	00409021 	move	s2,v0
  f4:	27a50010 	addiu	a1,sp,16
  f8:	0c000000 	jal	0 <osPfsFileState>
  fc:	00003021 	move	a2,zero
 100:	1440001b 	bnez	v0,170 <osPfsFileState+0x170>
 104:	00000000 	nop
 108:	320200ff 	andi	v0,s0,0xff
 10c:	00021040 	sll	v0,v0,0x1
 110:	00551021 	addu	v0,v0,s5
 114:	94500000 	lhu	s0,0(v0)
 118:	08000034 	j	d0 <osPfsFileState+0xd0>
 11c:	26730001 	addiu	s3,s3,1
 120:	24020001 	li	v0,1
 124:	14620012 	bne	v1,v0,170 <osPfsFileState+0x170>
 128:	24020003 	li	v0,3
 12c:	00131200 	sll	v0,s3,0x8
 130:	ae820000 	sw	v0,0(s4)
 134:	97a20114 	lhu	v0,276(sp)
 138:	27a40120 	addiu	a0,sp,288
 13c:	a6820008 	sh	v0,8(s4)
 140:	8fa20110 	lw	v0,272(sp)
 144:	2685000e 	addiu	a1,s4,14
 148:	24060010 	li	a2,16
 14c:	0c000000 	jal	0 <osPfsFileState>
 150:	ae820004 	sw	v0,4(s4)
 154:	27a4011c 	addiu	a0,sp,284
 158:	2685000a 	addiu	a1,s4,10
 15c:	0c000000 	jal	0 <osPfsFileState>
 160:	24060004 	li	a2,4
 164:	8e240004 	lw	a0,4(s1)
 168:	0c000000 	jal	0 <osPfsFileState>
 16c:	8e250008 	lw	a1,8(s1)
 170:	8fbf0148 	lw	ra,328(sp)
 174:	8fb50144 	lw	s5,324(sp)
 178:	8fb40140 	lw	s4,320(sp)
 17c:	8fb3013c 	lw	s3,316(sp)
 180:	8fb20138 	lw	s2,312(sp)
 184:	8fb10134 	lw	s1,308(sp)
 188:	8fb00130 	lw	s0,304(sp)
 18c:	03e00008 	jr	ra
 190:	27bd0150 	addiu	sp,sp,336
```

### pfssearchfile.o

```nasm
00000000 <osPfsFindFile>:
   0:	27bdffa0 	addiu	sp,sp,-96
   4:	afb30044 	sw	s3,68(sp)
   8:	8fb30070 	lw	s3,112(sp)
   c:	afb00038 	sw	s0,56(sp)
  10:	00808021 	move	s0,a0
  14:	afbe0058 	sw	s8,88(sp)
  18:	00c0f021 	move	s8,a2
  1c:	afb20040 	sw	s2,64(sp)
  20:	00e09021 	move	s2,a3
  24:	afbf005c 	sw	ra,92(sp)
  28:	afb70054 	sw	s7,84(sp)
  2c:	afb60050 	sw	s6,80(sp)
  30:	afb5004c 	sw	s5,76(sp)
  34:	afb40048 	sw	s4,72(sp)
  38:	afb1003c 	sw	s1,60(sp)
  3c:	8e020000 	lw	v0,0(s0)
  40:	8fb40074 	lw	s4,116(sp)
  44:	30420001 	andi	v0,v0,0x1
  48:	1040004e 	beqz	v0,184 <osPfsFindFile+0x184>
  4c:	00a0b821 	move	s7,a1
  50:	0c000000 	jal	0 <osPfsFindFile>
  54:	02002021 	move	a0,s0
  58:	00403821 	move	a3,v0
  5c:	14e0004a 	bnez	a3,188 <osPfsFindFile+0x188>
  60:	00000000 	nop
  64:	8e020050 	lw	v0,80(s0)
  68:	18400044 	blez	v0,17c <osPfsFindFile+0x17c>
  6c:	00008821 	move	s1,zero
  70:	27b60020 	addiu	s6,sp,32
  74:	27b5001c 	addiu	s5,sp,28
  78:	8e06005c 	lw	a2,92(s0)
  7c:	8e040004 	lw	a0,4(s0)
  80:	8e050008 	lw	a1,8(s0)
  84:	27a70010 	addiu	a3,sp,16
  88:	00d13021 	addu	a2,a2,s1
  8c:	0c000000 	jal	0 <osPfsFindFile>
  90:	30c6ffff 	andi	a2,a2,0xffff
  94:	00403821 	move	a3,v0
  98:	14e0003b 	bnez	a3,188 <osPfsFindFile+0x188>
  9c:	00e01021 	move	v0,a3
  a0:	8e040004 	lw	a0,4(s0)
  a4:	0c000000 	jal	0 <osPfsFindFile>
  a8:	8e050008 	lw	a1,8(s0)
  ac:	00403821 	move	a3,v0
  b0:	14e00027 	bnez	a3,150 <osPfsFindFile+0x150>
  b4:	32e2ffff 	andi	v0,s7,0xffff
  b8:	97a30014 	lhu	v1,20(sp)
  bc:	1462002a 	bne	v1,v0,168 <osPfsFindFile+0x168>
  c0:	00000000 	nop
  c4:	8fa20010 	lw	v0,16(sp)
  c8:	145e0027 	bne	v0,s8,168 <osPfsFindFile+0x168>
  cc:	00000000 	nop
  d0:	1240000c 	beqz	s2,104 <osPfsFindFile+0x104>
  d4:	00004021 	move	t0,zero
  d8:	00002021 	move	a0,zero
  dc:	02403021 	move	a2,s2
  e0:	02c02821 	move	a1,s6
  e4:	90a30000 	lbu	v1,0(a1)
  e8:	90c20000 	lbu	v0,0(a2)
  ec:	1462001c 	bne	v1,v0,160 <osPfsFindFile+0x160>
  f0:	24c60001 	addiu	a2,a2,1
  f4:	24840001 	addiu	a0,a0,1
  f8:	28820010 	slti	v0,a0,16
  fc:	1440fff9 	bnez	v0,e4 <osPfsFindFile+0xe4>
 100:	24a50001 	addiu	a1,a1,1
 104:	0013102b 	sltu	v0,zero,s3
 108:	2d030001 	sltiu	v1,t0,1
 10c:	00431024 	and	v0,v0,v1
 110:	1040000c 	beqz	v0,144 <osPfsFindFile+0x144>
 114:	00000000 	nop
 118:	00002021 	move	a0,zero
 11c:	02603021 	move	a2,s3
 120:	02a02821 	move	a1,s5
 124:	90a30000 	lbu	v1,0(a1)
 128:	90c20000 	lbu	v0,0(a2)
 12c:	1462000a 	bne	v1,v0,158 <osPfsFindFile+0x158>
 130:	24c60001 	addiu	a2,a2,1
 134:	24840001 	addiu	a0,a0,1
 138:	28820004 	slti	v0,a0,4
 13c:	1440fff9 	bnez	v0,124 <osPfsFindFile+0x124>
 140:	24a50001 	addiu	a1,a1,1
 144:	15000008 	bnez	t0,168 <osPfsFindFile+0x168>
 148:	00000000 	nop
 14c:	ae910000 	sw	s1,0(s4)
 150:	08000062 	j	188 <osPfsFindFile+0x188>
 154:	00e01021 	move	v0,a3
 158:	08000051 	j	144 <osPfsFindFile+0x144>
 15c:	24080001 	li	t0,1
 160:	08000041 	j	104 <osPfsFindFile+0x104>
 164:	24080001 	li	t0,1
 168:	8e020050 	lw	v0,80(s0)
 16c:	26310001 	addiu	s1,s1,1
 170:	0222102a 	slt	v0,s1,v0
 174:	1440ffc0 	bnez	v0,78 <osPfsFindFile+0x78>
 178:	00000000 	nop
 17c:	2402ffff 	li	v0,-1
 180:	ae820000 	sw	v0,0(s4)
 184:	24020005 	li	v0,5
 188:	8fbf005c 	lw	ra,92(sp)
 18c:	8fbe0058 	lw	s8,88(sp)
 190:	8fb70054 	lw	s7,84(sp)
 194:	8fb60050 	lw	s6,80(sp)
 198:	8fb5004c 	lw	s5,76(sp)
 19c:	8fb40048 	lw	s4,72(sp)
 1a0:	8fb30044 	lw	s3,68(sp)
 1a4:	8fb20040 	lw	s2,64(sp)
 1a8:	8fb1003c 	lw	s1,60(sp)
 1ac:	8fb00038 	lw	s0,56(sp)
 1b0:	03e00008 	jr	ra
 1b4:	27bd0060 	addiu	sp,sp,96
	...
```

### pfssetlabel.o

```nasm
00000000 <osPfsSetLabel>:
   0:	27bdffd8 	addiu	sp,sp,-40
   4:	afb1001c 	sw	s1,28(sp)
   8:	00808821 	move	s1,a0
   c:	afbf0020 	sw	ra,32(sp)
  10:	afb00018 	sw	s0,24(sp)
  14:	8e220000 	lw	v0,0(s1)
  18:	30420001 	andi	v0,v0,0x1
  1c:	14400003 	bnez	v0,2c <osPfsSetLabel+0x2c>
  20:	00a08021 	move	s0,a1
  24:	0800002b 	j	ac <osPfsSetLabel+0xac>
  28:	24020005 	li	v0,5
  2c:	0c000000 	jal	0 <osPfsSetLabel>
  30:	02202021 	move	a0,s1
  34:	00402821 	move	a1,v0
  38:	14a0001c 	bnez	a1,ac <osPfsSetLabel+0xac>
  3c:	00000000 	nop
  40:	1200000a 	beqz	s0,6c <osPfsSetLabel+0x6c>
  44:	00000000 	nop
  48:	00001821 	move	v1,zero
  4c:	92040000 	lbu	a0,0(s0)
  50:	10800006 	beqz	a0,6c <osPfsSetLabel+0x6c>
  54:	00711021 	addu	v0,v1,s1
  58:	a044002c 	sb	a0,44(v0)
  5c:	24630001 	addiu	v1,v1,1
  60:	28620020 	slti	v0,v1,32
  64:	1440fff9 	bnez	v0,4c <osPfsSetLabel+0x4c>
  68:	26100001 	addiu	s0,s0,1
  6c:	92220065 	lbu	v0,101(s1)
  70:	1040000d 	beqz	v0,a8 <osPfsSetLabel+0xa8>
  74:	02202021 	move	a0,s1
  78:	0c000000 	jal	0 <osPfsSetLabel>
  7c:	00002821 	move	a1,zero
  80:	00402821 	move	a1,v0
  84:	14a00009 	bnez	a1,ac <osPfsSetLabel+0xac>
  88:	00a01021 	move	v0,a1
  8c:	afa00010 	sw	zero,16(sp)
  90:	8e240004 	lw	a0,4(s1)
  94:	8e250008 	lw	a1,8(s1)
  98:	24060007 	li	a2,7
  9c:	0c000000 	jal	0 <osPfsSetLabel>
  a0:	2627002c 	addiu	a3,s1,44
  a4:	00402821 	move	a1,v0
  a8:	00a01021 	move	v0,a1
  ac:	8fbf0020 	lw	ra,32(sp)
  b0:	8fb1001c 	lw	s1,28(sp)
  b4:	8fb00018 	lw	s0,24(sp)
  b8:	03e00008 	jr	ra
  bc:	27bd0028 	addiu	sp,sp,40
```

### pfsgetlabel.o

```nasm
00000000 <osPfsGetLabel>:
   0:	27bdffe0 	addiu	sp,sp,-32
   4:	afb10014 	sw	s1,20(sp)
   8:	00808821 	move	s1,a0
   c:	afb00010 	sw	s0,16(sp)
  10:	00a08021 	move	s0,a1
  14:	afb20018 	sw	s2,24(sp)
  18:	00c09021 	move	s2,a2
  1c:	16000003 	bnez	s0,2c <osPfsGetLabel+0x2c>
  20:	afbf001c 	sw	ra,28(sp)
  24:	0800001d 	j	74 <osPfsGetLabel+0x74>
  28:	24020005 	li	v0,5
  2c:	0c000000 	jal	0 <osPfsGetLabel>
  30:	02202021 	move	a0,s1
  34:	24030002 	li	v1,2
  38:	14430003 	bne	v0,v1,48 <osPfsGetLabel+0x48>
  3c:	00001821 	move	v1,zero
  40:	0800001d 	j	74 <osPfsGetLabel+0x74>
  44:	24020002 	li	v0,2
  48:	00711021 	addu	v0,v1,s1
  4c:	9042002c 	lbu	v0,44(v0)
  50:	50400007 	beqzl	v0,70 <osPfsGetLabel+0x70>
  54:	ae430000 	sw	v1,0(s2)
  58:	a2020000 	sb	v0,0(s0)
  5c:	24630001 	addiu	v1,v1,1
  60:	28620020 	slti	v0,v1,32
  64:	1440fff8 	bnez	v0,48 <osPfsGetLabel+0x48>
  68:	26100001 	addiu	s0,s0,1
  6c:	ae430000 	sw	v1,0(s2)
  70:	00001021 	move	v0,zero
  74:	8fbf001c 	lw	ra,28(sp)
  78:	8fb20018 	lw	s2,24(sp)
  7c:	8fb10014 	lw	s1,20(sp)
  80:	8fb00010 	lw	s0,16(sp)
  84:	03e00008 	jr	ra
  88:	27bd0020 	addiu	sp,sp,32
  8c:	00000000 	nop
```

### pfsisplug.o

```nasm
00000000 <osPfsIsPlug>:
   0:	27bdffa0 	addiu	sp,sp,-96
   4:	afb20040 	sw	s2,64(sp)
   8:	00809021 	move	s2,a0
   c:	afb70054 	sw	s7,84(sp)
  10:	00a0b821 	move	s7,a1
  14:	afb30044 	sw	s3,68(sp)
  18:	00009821 	move	s3,zero
  1c:	afb00038 	sw	s0,56(sp)
  20:	24100003 	li	s0,3
  24:	afbf0058 	sw	ra,88(sp)
  28:	afb60050 	sw	s6,80(sp)
  2c:	afb5004c 	sw	s5,76(sp)
  30:	afb40048 	sw	s4,72(sp)
  34:	0c000000 	jal	0 <osPfsIsPlug>
  38:	afb1003c 	sw	s1,60(sp)
  3c:	3c140000 	lui	s4,0x0
  40:	26940000 	addiu	s4,s4,0
  44:	27b10020 	addiu	s1,sp,32
  48:	27b50010 	addiu	s5,sp,16
  4c:	0c00005f 	jal	17c <__osPfsRequestData>
  50:	00002021 	move	a0,zero
  54:	24040001 	li	a0,1
  58:	0c000000 	jal	0 <osPfsIsPlug>
  5c:	02802821 	move	a1,s4
  60:	02402021 	move	a0,s2
  64:	02202821 	move	a1,s1
  68:	0c000000 	jal	0 <osPfsIsPlug>
  6c:	24060001 	li	a2,1
  70:	00002021 	move	a0,zero
  74:	0c000000 	jal	0 <osPfsIsPlug>
  78:	02802821 	move	a1,s4
  7c:	02402021 	move	a0,s2
  80:	02202821 	move	a1,s1
  84:	24060001 	li	a2,1
  88:	0c000000 	jal	0 <osPfsIsPlug>
  8c:	0040b021 	move	s6,v0
  90:	27a40024 	addiu	a0,sp,36
  94:	0c000088 	jal	220 <__osPfsGetInitData>
  98:	27a50010 	addiu	a1,sp,16
  9c:	3c020000 	lui	v0,0x0
  a0:	90420000 	lbu	v0,0(v0)
  a4:	1840000c 	blez	v0,d8 <osPfsIsPlug+0xd8>
  a8:	00002021 	move	a0,zero
  ac:	00402821 	move	a1,v0
  b0:	02a01821 	move	v1,s5
  b4:	90620002 	lbu	v0,2(v1)
  b8:	30420004 	andi	v0,v0,0x4
  bc:	54400003 	bnezl	v0,cc <osPfsIsPlug+0xcc>
  c0:	24840001 	addiu	a0,a0,1
  c4:	08000036 	j	d8 <osPfsIsPlug+0xd8>
  c8:	2610ffff 	addiu	s0,s0,-1
  cc:	0085102a 	slt	v0,a0,a1
  d0:	1440fff8 	bnez	v0,b4 <osPfsIsPlug+0xb4>
  d4:	24630004 	addiu	v1,v1,4
  d8:	3c030000 	lui	v1,0x0
  dc:	90630000 	lbu	v1,0(v1)
  e0:	00831026 	xor	v0,a0,v1
  e4:	0002102b 	sltu	v0,zero,v0
  e8:	00021023 	negu	v0,v0
  ec:	02028024 	and	s0,s0,v0
  f0:	1e00ffd6 	bgtz	s0,4c <osPfsIsPlug+0x4c>
  f4:	00000000 	nop
  f8:	10600011 	beqz	v1,140 <osPfsIsPlug+0x140>
  fc:	00002021 	move	a0,zero
 100:	24060001 	li	a2,1
 104:	00602821 	move	a1,v1
 108:	27a30010 	addiu	v1,sp,16
 10c:	90620003 	lbu	v0,3(v1)
 110:	54400008 	bnezl	v0,134 <osPfsIsPlug+0x134>
 114:	24840001 	addiu	a0,a0,1
 118:	90620002 	lbu	v0,2(v1)
 11c:	30420001 	andi	v0,v0,0x1
 120:	50400004 	beqzl	v0,134 <osPfsIsPlug+0x134>
 124:	24840001 	addiu	a0,a0,1
 128:	00861004 	sllv	v0,a2,a0
 12c:	02629825 	or	s3,s3,v0
 130:	24840001 	addiu	a0,a0,1
 134:	0085102a 	slt	v0,a0,a1
 138:	1440fff4 	bnez	v0,10c <osPfsIsPlug+0x10c>
 13c:	24630004 	addiu	v1,v1,4
 140:	0c000000 	jal	0 <osPfsIsPlug>
 144:	00000000 	nop
 148:	a2f30000 	sb	s3,0(s7)
 14c:	02c01021 	move	v0,s6
 150:	8fbf0058 	lw	ra,88(sp)
 154:	8fb70054 	lw	s7,84(sp)
 158:	8fb60050 	lw	s6,80(sp)
 15c:	8fb5004c 	lw	s5,76(sp)
 160:	8fb40048 	lw	s4,72(sp)
 164:	8fb30044 	lw	s3,68(sp)
 168:	8fb20040 	lw	s2,64(sp)
 16c:	8fb1003c 	lw	s1,60(sp)
 170:	8fb00038 	lw	s0,56(sp)
 174:	03e00008 	jr	ra
 178:	27bd0060 	addiu	sp,sp,96

0000017c <__osPfsRequestData>:
 17c:	27bdfff0 	addiu	sp,sp,-16
 180:	3c050000 	lui	a1,0x0
 184:	90a50000 	lbu	a1,0(a1)
 188:	3c070000 	lui	a3,0x0
 18c:	24e70000 	addiu	a3,a3,0
 190:	00003021 	move	a2,zero
 194:	24020001 	li	v0,1
 198:	240300ff 	li	v1,255
 19c:	3c010000 	lui	at,0x0
 1a0:	ac22003c 	sw	v0,60(at)
 1a4:	24020001 	li	v0,1
 1a8:	a3a20001 	sb	v0,1(sp)
 1ac:	24020003 	li	v0,3
 1b0:	3c010000 	lui	at,0x0
 1b4:	a0240000 	sb	a0,0(at)
 1b8:	a3a30000 	sb	v1,0(sp)
 1bc:	a3a20002 	sb	v0,2(sp)
 1c0:	a3a40003 	sb	a0,3(sp)
 1c4:	a3a30004 	sb	v1,4(sp)
 1c8:	a3a30005 	sb	v1,5(sp)
 1cc:	a3a30006 	sb	v1,6(sp)
 1d0:	18a0000f 	blez	a1,210 <__osPfsRequestData+0x94>
 1d4:	a3a30007 	sb	v1,7(sp)
 1d8:	8ba20000 	lwl	v0,0(sp)
 1dc:	9ba20003 	lwr	v0,3(sp)
 1e0:	8ba30004 	lwl	v1,4(sp)
 1e4:	9ba30007 	lwr	v1,7(sp)
 1e8:	a8e20000 	swl	v0,0(a3)
 1ec:	b8e20003 	swr	v0,3(a3)
 1f0:	a8e30004 	swl	v1,4(a3)
 1f4:	b8e30007 	swr	v1,7(a3)
 1f8:	3c020000 	lui	v0,0x0
 1fc:	90420000 	lbu	v0,0(v0)
 200:	24c60001 	addiu	a2,a2,1
 204:	00c2102a 	slt	v0,a2,v0
 208:	1440fff3 	bnez	v0,1d8 <__osPfsRequestData+0x5c>
 20c:	24e70008 	addiu	a3,a3,8
 210:	240200fe 	li	v0,254
 214:	a0e20000 	sb	v0,0(a3)
 218:	03e00008 	jr	ra
 21c:	27bd0010 	addiu	sp,sp,16

00000220 <__osPfsGetInitData>:
 220:	27bdfff0 	addiu	sp,sp,-16
 224:	00805821 	move	t3,a0
 228:	00a04821 	move	t1,a1
 22c:	00005021 	move	t2,zero
 230:	3c020000 	lui	v0,0x0
 234:	90420000 	lbu	v0,0(v0)
 238:	3c080000 	lui	t0,0x0
 23c:	25080000 	addiu	t0,t0,0
 240:	18400021 	blez	v0,2c8 <__osPfsGetInitData+0xa8>
 244:	00003821 	move	a3,zero
 248:	240c0001 	li	t4,1
 24c:	24a60002 	addiu	a2,a1,2
 250:	89020000 	lwl	v0,0(t0)
 254:	99020003 	lwr	v0,3(t0)
 258:	89030004 	lwl	v1,4(t0)
 25c:	99030007 	lwr	v1,7(t0)
 260:	aba20000 	swl	v0,0(sp)
 264:	bba20003 	swr	v0,3(sp)
 268:	aba30004 	swl	v1,4(sp)
 26c:	bba30007 	swr	v1,7(sp)
 270:	93a20002 	lbu	v0,2(sp)
 274:	304200c0 	andi	v0,v0,0xc0
 278:	00021102 	srl	v0,v0,0x4
 27c:	1440000a 	bnez	v0,2a8 <__osPfsGetInitData+0x88>
 280:	a0c20001 	sb	v0,1(a2)
 284:	93a20005 	lbu	v0,5(sp)
 288:	93a30004 	lbu	v1,4(sp)
 28c:	00021200 	sll	v0,v0,0x8
 290:	00621825 	or	v1,v1,v0
 294:	a5230000 	sh	v1,0(t1)
 298:	93a30006 	lbu	v1,6(sp)
 29c:	00ec1004 	sllv	v0,t4,a3
 2a0:	01425025 	or	t2,t2,v0
 2a4:	a0c30000 	sb	v1,0(a2)
 2a8:	24e70001 	addiu	a3,a3,1
 2ac:	25080008 	addiu	t0,t0,8
 2b0:	3c020000 	lui	v0,0x0
 2b4:	90420000 	lbu	v0,0(v0)
 2b8:	24c60004 	addiu	a2,a2,4
 2bc:	00e2102a 	slt	v0,a3,v0
 2c0:	1440ffe3 	bnez	v0,250 <__osPfsGetInitData+0x30>
 2c4:	25290004 	addiu	t1,t1,4
 2c8:	a16a0000 	sb	t2,0(t3)
 2cc:	03e00008 	jr	ra
 2d0:	27bd0010 	addiu	sp,sp,16
	...
```

### pfsfreeblocks.o

```nasm
00000000 <osPfsFreeBlocks>:
   0:	27bdfed0 	addiu	sp,sp,-304
   4:	afb20118 	sw	s2,280(sp)
   8:	00809021 	move	s2,a0
   c:	afbf0128 	sw	ra,296(sp)
  10:	afb50124 	sw	s5,292(sp)
  14:	afb40120 	sw	s4,288(sp)
  18:	afb3011c 	sw	s3,284(sp)
  1c:	afb10114 	sw	s1,276(sp)
  20:	afb00110 	sw	s0,272(sp)
  24:	8e420000 	lw	v0,0(s2)
  28:	00a0a821 	move	s5,a1
  2c:	30420001 	andi	v0,v0,0x1
  30:	14400003 	bnez	v0,40 <osPfsFreeBlocks+0x40>
  34:	00009821 	move	s3,zero
  38:	0800003a 	j	e8 <osPfsFreeBlocks+0xe8>
  3c:	24020005 	li	v0,5
  40:	0c000000 	jal	0 <osPfsFreeBlocks>
  44:	02402021 	move	a0,s2
  48:	14400027 	bnez	v0,e8 <osPfsFreeBlocks+0xe8>
  4c:	00000000 	nop
  50:	92420064 	lbu	v0,100(s2)
  54:	0262102b 	sltu	v0,s3,v0
  58:	10400020 	beqz	v0,dc <osPfsFreeBlocks+0xdc>
  5c:	00008821 	move	s1,zero
  60:	27b40010 	addiu	s4,sp,16
  64:	02402021 	move	a0,s2
  68:	323000ff 	andi	s0,s1,0xff
  6c:	27a50010 	addiu	a1,sp,16
  70:	00003021 	move	a2,zero
  74:	0c000000 	jal	0 <osPfsFreeBlocks>
  78:	02003821 	move	a3,s0
  7c:	1440001a 	bnez	v0,e8 <osPfsFreeBlocks+0xe8>
  80:	00000000 	nop
  84:	16000002 	bnez	s0,90 <osPfsFreeBlocks+0x90>
  88:	24020001 	li	v0,1
  8c:	8e420060 	lw	v0,96(s2)
  90:	00402021 	move	a0,v0
  94:	28820080 	slti	v0,a0,128
  98:	1040000a 	beqz	v0,c4 <osPfsFreeBlocks+0xc4>
  9c:	00041040 	sll	v0,a0,0x1
  a0:	00541821 	addu	v1,v0,s4
  a4:	94620000 	lhu	v0,0(v1)
  a8:	24840001 	addiu	a0,a0,1
  ac:	38420003 	xori	v0,v0,0x3
  b0:	2c420001 	sltiu	v0,v0,1
  b4:	02629821 	addu	s3,s3,v0
  b8:	28820080 	slti	v0,a0,128
  bc:	1440fff9 	bnez	v0,a4 <osPfsFreeBlocks+0xa4>
  c0:	24630002 	addiu	v1,v1,2
  c4:	92430064 	lbu	v1,100(s2)
  c8:	26310001 	addiu	s1,s1,1
  cc:	322200ff 	andi	v0,s1,0xff
  d0:	0043102b 	sltu	v0,v0,v1
  d4:	5440ffe4 	bnezl	v0,68 <osPfsFreeBlocks+0x68>
  d8:	02402021 	move	a0,s2
  dc:	00131200 	sll	v0,s3,0x8
  e0:	aea20000 	sw	v0,0(s5)
  e4:	00001021 	move	v0,zero
  e8:	8fbf0128 	lw	ra,296(sp)
  ec:	8fb50124 	lw	s5,292(sp)
  f0:	8fb40120 	lw	s4,288(sp)
  f4:	8fb3011c 	lw	s3,284(sp)
  f8:	8fb20118 	lw	s2,280(sp)
  fc:	8fb10114 	lw	s1,276(sp)
 100:	8fb00110 	lw	s0,272(sp)
 104:	03e00008 	jr	ra
 108:	27bd0130 	addiu	sp,sp,304
 10c:	00000000 	nop
```

### pfsnumfiles.o

```nasm
00000000 <osPfsNumFiles>:
   0:	27bdffb0 	addiu	sp,sp,-80
   4:	afb00038 	sw	s0,56(sp)
   8:	00808021 	move	s0,a0
   c:	afb40048 	sw	s4,72(sp)
  10:	00a0a021 	move	s4,a1
  14:	afbf004c 	sw	ra,76(sp)
  18:	afb30044 	sw	s3,68(sp)
  1c:	afb20040 	sw	s2,64(sp)
  20:	afb1003c 	sw	s1,60(sp)
  24:	8e020000 	lw	v0,0(s0)
  28:	00c09821 	move	s3,a2
  2c:	30420001 	andi	v0,v0,0x1
  30:	14400003 	bnez	v0,40 <osPfsNumFiles+0x40>
  34:	00009021 	move	s2,zero
  38:	08000038 	j	e0 <osPfsNumFiles+0xe0>
  3c:	24020005 	li	v0,5
  40:	0c000000 	jal	0 <osPfsNumFiles>
  44:	02002021 	move	a0,s0
  48:	14400025 	bnez	v0,e0 <osPfsNumFiles+0xe0>
  4c:	00000000 	nop
  50:	92020065 	lbu	v0,101(s0)
  54:	10400005 	beqz	v0,6c <osPfsNumFiles+0x6c>
  58:	02002021 	move	a0,s0
  5c:	0c000000 	jal	0 <osPfsNumFiles>
  60:	00002821 	move	a1,zero
  64:	1440001e 	bnez	v0,e0 <osPfsNumFiles+0xe0>
  68:	00000000 	nop
  6c:	8e020050 	lw	v0,80(s0)
  70:	18400015 	blez	v0,c8 <osPfsNumFiles+0xc8>
  74:	00008821 	move	s1,zero
  78:	8e06005c 	lw	a2,92(s0)
  7c:	8e040004 	lw	a0,4(s0)
  80:	8e050008 	lw	a1,8(s0)
  84:	27a70010 	addiu	a3,sp,16
  88:	00d13021 	addu	a2,a2,s1
  8c:	0c000000 	jal	0 <osPfsNumFiles>
  90:	30c6ffff 	andi	a2,a2,0xffff
  94:	14400012 	bnez	v0,e0 <osPfsNumFiles+0xe0>
  98:	00000000 	nop
  9c:	97a20014 	lhu	v0,20(sp)
  a0:	10400004 	beqz	v0,b4 <osPfsNumFiles+0xb4>
  a4:	00000000 	nop
  a8:	8fa20010 	lw	v0,16(sp)
  ac:	0002102b 	sltu	v0,zero,v0
  b0:	02429021 	addu	s2,s2,v0
  b4:	8e020050 	lw	v0,80(s0)
  b8:	26310001 	addiu	s1,s1,1
  bc:	0222102a 	slt	v0,s1,v0
  c0:	1440ffed 	bnez	v0,78 <osPfsNumFiles+0x78>
  c4:	00000000 	nop
  c8:	ae720000 	sw	s2,0(s3)
  cc:	8e020050 	lw	v0,80(s0)
  d0:	ae820000 	sw	v0,0(s4)
  d4:	8e040004 	lw	a0,4(s0)
  d8:	0c000000 	jal	0 <osPfsNumFiles>
  dc:	8e050008 	lw	a1,8(s0)
  e0:	8fbf004c 	lw	ra,76(sp)
  e4:	8fb40048 	lw	s4,72(sp)
  e8:	8fb30044 	lw	s3,68(sp)
  ec:	8fb20040 	lw	s2,64(sp)
  f0:	8fb1003c 	lw	s1,60(sp)
  f4:	8fb00038 	lw	s0,56(sp)
  f8:	03e00008 	jr	ra
  fc:	27bd0050 	addiu	sp,sp,80
```

### pfsinitpak.o

```nasm
00000000 <osPfsInitPak>:
   0:	27bdff90 	addiu	sp,sp,-112
   4:	afb20060 	sw	s2,96(sp)
   8:	00809021 	move	s2,a0
   c:	afb1005c 	sw	s1,92(sp)
  10:	00a08821 	move	s1,a1
  14:	afb30064 	sw	s3,100(sp)
  18:	00c09821 	move	s3,a2
  1c:	afbf0068 	sw	ra,104(sp)
  20:	0c000000 	jal	0 <osPfsInitPak>
  24:	afb00058 	sw	s0,88(sp)
  28:	02402021 	move	a0,s2
  2c:	0c000000 	jal	0 <osPfsInitPak>
  30:	02602821 	move	a1,s3
  34:	0c000000 	jal	0 <osPfsInitPak>
  38:	00408021 	move	s0,v0
  3c:	16000067 	bnez	s0,1dc <osPfsInitPak+0x1dc>
  40:	02001021 	move	v0,s0
  44:	02202021 	move	a0,s1
  48:	ae320004 	sw	s2,4(s1)
  4c:	ae330008 	sw	s3,8(s1)
  50:	0c00007e 	jal	1f8 <__osPfsCheckRamArea>
  54:	ae200000 	sw	zero,0(s1)
  58:	00408021 	move	s0,v0
  5c:	1600005f 	bnez	s0,1dc <osPfsInitPak+0x1dc>
  60:	02202021 	move	a0,s1
  64:	0c000000 	jal	0 <osPfsInitPak>
  68:	00002821 	move	a1,zero
  6c:	00408021 	move	s0,v0
  70:	1600005a 	bnez	s0,1dc <osPfsInitPak+0x1dc>
  74:	24060001 	li	a2,1
  78:	8e240004 	lw	a0,4(s1)
  7c:	8e250008 	lw	a1,8(s1)
  80:	0c000000 	jal	0 <osPfsInitPak>
  84:	27a70010 	addiu	a3,sp,16
  88:	00408021 	move	s0,v0
  8c:	16000053 	bnez	s0,1dc <osPfsInitPak+0x1dc>
  90:	27a40010 	addiu	a0,sp,16
  94:	27a50050 	addiu	a1,sp,80
  98:	0c000000 	jal	0 <osPfsInitPak>
  9c:	27a60052 	addiu	a2,sp,82
  a0:	97a3002c 	lhu	v1,44(sp)
  a4:	97a20050 	lhu	v0,80(sp)
  a8:	14620005 	bne	v1,v0,c0 <osPfsInitPak+0xc0>
  ac:	27b20010 	addiu	s2,sp,16
  b0:	97a3002e 	lhu	v1,46(sp)
  b4:	97a20052 	lhu	v0,82(sp)
  b8:	1062000b 	beq	v1,v0,e8 <osPfsInitPak+0xe8>
  bc:	00000000 	nop
  c0:	02202021 	move	a0,s1
  c4:	0c000000 	jal	0 <osPfsInitPak>
  c8:	02402821 	move	a1,s2
  cc:	00408021 	move	s0,v0
  d0:	12000005 	beqz	s0,e8 <osPfsInitPak+0xe8>
  d4:	00000000 	nop
  d8:	8e230000 	lw	v1,0(s1)
  dc:	34630004 	ori	v1,v1,0x4
  e0:	08000077 	j	1dc <osPfsInitPak+0x1dc>
  e4:	ae230000 	sw	v1,0(s1)
  e8:	96420018 	lhu	v0,24(s2)
  ec:	30420001 	andi	v0,v0,0x1
  f0:	14400015 	bnez	v0,148 <osPfsInitPak+0x148>
  f4:	02402021 	move	a0,s2
  f8:	02202021 	move	a0,s1
  fc:	02402821 	move	a1,s2
 100:	27b20030 	addiu	s2,sp,48
 104:	0c000000 	jal	0 <osPfsInitPak>
 108:	02403021 	move	a2,s2
 10c:	00408021 	move	s0,v0
 110:	12000007 	beqz	s0,130 <osPfsInitPak+0x130>
 114:	2402000a 	li	v0,10
 118:	16020030 	bne	s0,v0,1dc <osPfsInitPak+0x1dc>
 11c:	02001021 	move	v0,s0
 120:	8e220000 	lw	v0,0(s1)
 124:	34420004 	ori	v0,v0,0x4
 128:	08000076 	j	1d8 <osPfsInitPak+0x1d8>
 12c:	ae220000 	sw	v0,0(s1)
 130:	97a20048 	lhu	v0,72(sp)
 134:	30420001 	andi	v0,v0,0x1
 138:	14400003 	bnez	v0,148 <osPfsInitPak+0x148>
 13c:	02402021 	move	a0,s2
 140:	08000077 	j	1dc <osPfsInitPak+0x1dc>
 144:	2402000b 	li	v0,11
 148:	2625000c 	addiu	a1,s1,12
 14c:	0c000000 	jal	0 <osPfsInitPak>
 150:	24060020 	li	a2,32
 154:	8e240004 	lw	a0,4(s1)
 158:	8e250008 	lw	a1,8(s1)
 15c:	9242001b 	lbu	v0,27(s2)
 160:	24060007 	li	a2,7
 164:	ae22004c 	sw	v0,76(s1)
 168:	9243001a 	lbu	v1,26(s2)
 16c:	2627002c 	addiu	a3,s1,44
 170:	24020010 	li	v0,16
 174:	ae220050 	sw	v0,80(s1)
 178:	24020008 	li	v0,8
 17c:	ae220054 	sw	v0,84(s1)
 180:	a2230064 	sb	v1,100(s1)
 184:	92220064 	lbu	v0,100(s1)
 188:	00031840 	sll	v1,v1,0x1
 18c:	24630003 	addiu	v1,v1,3
 190:	ae230060 	sw	v1,96(s1)
 194:	92230064 	lbu	v1,100(s1)
 198:	24420001 	addiu	v0,v0,1
 19c:	000210c0 	sll	v0,v0,0x3
 1a0:	000318c0 	sll	v1,v1,0x3
 1a4:	ae220058 	sw	v0,88(s1)
 1a8:	00431021 	addu	v0,v0,v1
 1ac:	0c000000 	jal	0 <osPfsInitPak>
 1b0:	ae22005c 	sw	v0,92(s1)
 1b4:	00408021 	move	s0,v0
 1b8:	16000008 	bnez	s0,1dc <osPfsInitPak+0x1dc>
 1bc:	02001021 	move	v0,s0
 1c0:	0c000000 	jal	0 <osPfsInitPak>
 1c4:	02202021 	move	a0,s1
 1c8:	8e230000 	lw	v1,0(s1)
 1cc:	34630001 	ori	v1,v1,0x1
 1d0:	08000077 	j	1dc <osPfsInitPak+0x1dc>
 1d4:	ae230000 	sw	v1,0(s1)
 1d8:	02001021 	move	v0,s0
 1dc:	8fbf0068 	lw	ra,104(sp)
 1e0:	8fb30064 	lw	s3,100(sp)
 1e4:	8fb20060 	lw	s2,96(sp)
 1e8:	8fb1005c 	lw	s1,92(sp)
 1ec:	8fb00058 	lw	s0,88(sp)
 1f0:	03e00008 	jr	ra
 1f4:	27bd0070 	addiu	sp,sp,112

000001f8 <__osPfsCheckRamArea>:
 1f8:	27bdff78 	addiu	sp,sp,-136
 1fc:	afb00078 	sw	s0,120(sp)
 200:	00808021 	move	s0,a0
 204:	00002821 	move	a1,zero
 208:	afbf0080 	sw	ra,128(sp)
 20c:	0c000000 	jal	0 <osPfsInitPak>
 210:	afb1007c 	sw	s1,124(sp)
 214:	14400026 	bnez	v0,2b0 <__osPfsCheckRamArea+0xb8>
 218:	00003021 	move	a2,zero
 21c:	8e040004 	lw	a0,4(s0)
 220:	8e050008 	lw	a1,8(s0)
 224:	0c000000 	jal	0 <osPfsInitPak>
 228:	27a70058 	addiu	a3,sp,88
 22c:	14400020 	bnez	v0,2b0 <__osPfsCheckRamArea+0xb8>
 230:	27a30037 	addiu	v1,sp,55
 234:	2402001f 	li	v0,31
 238:	a0620000 	sb	v0,0(v1)
 23c:	2442ffff 	addiu	v0,v0,-1
 240:	0441fffd 	bgez	v0,238 <__osPfsCheckRamArea+0x40>
 244:	2463ffff 	addiu	v1,v1,-1
 248:	afa00010 	sw	zero,16(sp)
 24c:	8e040004 	lw	a0,4(s0)
 250:	8e050008 	lw	a1,8(s0)
 254:	00003021 	move	a2,zero
 258:	0c000000 	jal	0 <osPfsInitPak>
 25c:	27a70018 	addiu	a3,sp,24
 260:	14400013 	bnez	v0,2b0 <__osPfsCheckRamArea+0xb8>
 264:	00003021 	move	a2,zero
 268:	8e040004 	lw	a0,4(s0)
 26c:	8e050008 	lw	a1,8(s0)
 270:	27b10038 	addiu	s1,sp,56
 274:	0c000000 	jal	0 <osPfsInitPak>
 278:	02203821 	move	a3,s1
 27c:	1440000c 	bnez	v0,2b0 <__osPfsCheckRamArea+0xb8>
 280:	27a40018 	addiu	a0,sp,24
 284:	02202821 	move	a1,s1
 288:	0c000000 	jal	0 <osPfsInitPak>
 28c:	24060020 	li	a2,32
 290:	14400007 	bnez	v0,2b0 <__osPfsCheckRamArea+0xb8>
 294:	2402000b 	li	v0,11
 298:	afa00010 	sw	zero,16(sp)
 29c:	8e040004 	lw	a0,4(s0)
 2a0:	8e050008 	lw	a1,8(s0)
 2a4:	00003021 	move	a2,zero
 2a8:	0c000000 	jal	0 <osPfsInitPak>
 2ac:	27a70058 	addiu	a3,sp,88
 2b0:	8fbf0080 	lw	ra,128(sp)
 2b4:	8fb1007c 	lw	s1,124(sp)
 2b8:	8fb00078 	lw	s0,120(sp)
 2bc:	03e00008 	jr	ra
 2c0:	27bd0088 	addiu	sp,sp,136
	...
```

### pfsrepairid.o

```nasm
00000000 <osPfsRepairId>:
   0:	27bdffe8 	addiu	sp,sp,-24
   4:	afb00010 	sw	s0,16(sp)
   8:	00808021 	move	s0,a0
   c:	afbf0014 	sw	ra,20(sp)
  10:	8e020000 	lw	v0,0(s0)
  14:	30420005 	andi	v0,v0,0x5
  18:	5040000a 	beqzl	v0,44 <osPfsRepairId+0x44>
  1c:	24040005 	li	a0,5
  20:	0c000000 	jal	0 <osPfsRepairId>
  24:	00000000 	nop
  28:	00402021 	move	a0,v0
  2c:	14800006 	bnez	a0,48 <osPfsRepairId+0x48>
  30:	00801021 	move	v0,a0
  34:	8e020000 	lw	v0,0(s0)
  38:	2403fffb 	li	v1,-5
  3c:	00431024 	and	v0,v0,v1
  40:	ae020000 	sw	v0,0(s0)
  44:	00801021 	move	v0,a0
  48:	8fbf0014 	lw	ra,20(sp)
  4c:	8fb00010 	lw	s0,16(sp)
  50:	03e00008 	jr	ra
  54:	27bd0018 	addiu	sp,sp,24
	...
```

### pfsgetstatus.o

```nasm
00000000 <__osPfsGetStatus>:
   0:	27bdffc8 	addiu	sp,sp,-56
   4:	afb20028 	sw	s2,40(sp)
   8:	00809021 	move	s2,a0
   c:	afb3002c 	sw	s3,44(sp)
  10:	00a09821 	move	s3,a1
  14:	02602021 	move	a0,s3
  18:	240200fa 	li	v0,250
  1c:	afbf0030 	sw	ra,48(sp)
  20:	afb10024 	sw	s1,36(sp)
  24:	afb00020 	sw	s0,32(sp)
  28:	3c010000 	lui	at,0x0
  2c:	a0220000 	sb	v0,0(at)
  30:	0c00003c 	jal	f0 <__osPfsRequestOneChannel>
  34:	00002821 	move	a1,zero
  38:	24040001 	li	a0,1
  3c:	3c110000 	lui	s1,0x0
  40:	26310000 	addiu	s1,s1,0
  44:	0c000000 	jal	0 <__osPfsGetStatus>
  48:	02202821 	move	a1,s1
  4c:	02402021 	move	a0,s2
  50:	27b00018 	addiu	s0,sp,24
  54:	02002821 	move	a1,s0
  58:	0c000000 	jal	0 <__osPfsGetStatus>
  5c:	24060001 	li	a2,1
  60:	00002021 	move	a0,zero
  64:	0c000000 	jal	0 <__osPfsGetStatus>
  68:	02202821 	move	a1,s1
  6c:	02402021 	move	a0,s2
  70:	02002821 	move	a1,s0
  74:	24060001 	li	a2,1
  78:	0c000000 	jal	0 <__osPfsGetStatus>
  7c:	00408021 	move	s0,v0
  80:	02602021 	move	a0,s3
  84:	0c000061 	jal	184 <__osPfsGetOneChannelData>
  88:	27a50010 	addiu	a1,sp,16
  8c:	93a30012 	lbu	v1,18(sp)
  90:	30620001 	andi	v0,v1,0x1
  94:	10400003 	beqz	v0,a4 <__osPfsGetStatus+0xa4>
  98:	30620002 	andi	v0,v1,0x2
  9c:	1440000d 	bnez	v0,d4 <__osPfsGetStatus+0xd4>
  a0:	24020002 	li	v0,2
  a4:	97a20012 	lhu	v0,18(sp)
  a8:	24030100 	li	v1,256
  ac:	304201ff 	andi	v0,v0,0x1ff
  b0:	10430003 	beq	v0,v1,c0 <__osPfsGetStatus+0xc0>
  b4:	00000000 	nop
  b8:	08000035 	j	d4 <__osPfsGetStatus+0xd4>
  bc:	24020001 	li	v0,1
  c0:	93a30012 	lbu	v1,18(sp)
  c4:	30630004 	andi	v1,v1,0x4
  c8:	14600002 	bnez	v1,d4 <__osPfsGetStatus+0xd4>
  cc:	24020004 	li	v0,4
  d0:	02001021 	move	v0,s0
  d4:	8fbf0030 	lw	ra,48(sp)
  d8:	8fb3002c 	lw	s3,44(sp)
  dc:	8fb20028 	lw	s2,40(sp)
  e0:	8fb10024 	lw	s1,36(sp)
  e4:	8fb00020 	lw	s0,32(sp)
  e8:	03e00008 	jr	ra
  ec:	27bd0038 	addiu	sp,sp,56

000000f0 <__osPfsRequestOneChannel>:
  f0:	27bdfff0 	addiu	sp,sp,-16
  f4:	3c030000 	lui	v1,0x0
  f8:	2463003c 	addiu	v1,v1,60
  fc:	2466ffc4 	addiu	a2,v1,-60
 100:	00003821 	move	a3,zero
 104:	240200fe 	li	v0,254
 108:	3c010000 	lui	at,0x0
 10c:	a0220000 	sb	v0,0(at)
 110:	24020001 	li	v0,1
 114:	ac620000 	sw	v0,0(v1)
 118:	24020001 	li	v0,1
 11c:	a3a20000 	sb	v0,0(sp)
 120:	24020003 	li	v0,3
 124:	a3a20001 	sb	v0,1(sp)
 128:	240200ff 	li	v0,255
 12c:	a3a50002 	sb	a1,2(sp)
 130:	a3a20003 	sb	v0,3(sp)
 134:	a3a20004 	sb	v0,4(sp)
 138:	18800006 	blez	a0,154 <__osPfsRequestOneChannel+0x64>
 13c:	a3a20005 	sb	v0,5(sp)
 140:	a0c00000 	sb	zero,0(a2)
 144:	24e70001 	addiu	a3,a3,1
 148:	00e4102a 	slt	v0,a3,a0
 14c:	1440fffc 	bnez	v0,140 <__osPfsRequestOneChannel+0x50>
 150:	24c60001 	addiu	a2,a2,1
 154:	8ba20000 	lwl	v0,0(sp)
 158:	9ba20003 	lwr	v0,3(sp)
 15c:	83a30004 	lb	v1,4(sp)
 160:	83a40005 	lb	a0,5(sp)
 164:	a8c20000 	swl	v0,0(a2)
 168:	b8c20003 	swr	v0,3(a2)
 16c:	a0c30004 	sb	v1,4(a2)
 170:	a0c40005 	sb	a0,5(a2)
 174:	240200fe 	li	v0,254
 178:	a0c20006 	sb	v0,6(a2)
 17c:	03e00008 	jr	ra
 180:	27bd0010 	addiu	sp,sp,16

00000184 <__osPfsGetOneChannelData>:
 184:	27bdfff0 	addiu	sp,sp,-16
 188:	00a03821 	move	a3,a1
 18c:	3c060000 	lui	a2,0x0
 190:	24c60000 	addiu	a2,a2,0
 194:	18800005 	blez	a0,1ac <__osPfsGetOneChannelData+0x28>
 198:	00001821 	move	v1,zero
 19c:	24630001 	addiu	v1,v1,1
 1a0:	0064102a 	slt	v0,v1,a0
 1a4:	1440fffd 	bnez	v0,19c <__osPfsGetOneChannelData+0x18>
 1a8:	24c60001 	addiu	a2,a2,1
 1ac:	88c20000 	lwl	v0,0(a2)
 1b0:	98c20003 	lwr	v0,3(a2)
 1b4:	80c30004 	lb	v1,4(a2)
 1b8:	80c40005 	lb	a0,5(a2)
 1bc:	aba20000 	swl	v0,0(sp)
 1c0:	bba20003 	swr	v0,3(sp)
 1c4:	a3a30004 	sb	v1,4(sp)
 1c8:	a3a40005 	sb	a0,5(sp)
 1cc:	93a20001 	lbu	v0,1(sp)
 1d0:	304200c0 	andi	v0,v0,0xc0
 1d4:	00021102 	srl	v0,v0,0x4
 1d8:	14400008 	bnez	v0,1fc <__osPfsGetOneChannelData+0x78>
 1dc:	a0e20003 	sb	v0,3(a3)
 1e0:	93a20004 	lbu	v0,4(sp)
 1e4:	93a30003 	lbu	v1,3(sp)
 1e8:	00021200 	sll	v0,v0,0x8
 1ec:	00621825 	or	v1,v1,v0
 1f0:	a4e30000 	sh	v1,0(a3)
 1f4:	93a20005 	lbu	v0,5(sp)
 1f8:	a0e20002 	sb	v0,2(a3)
 1fc:	03e00008 	jr	ra
 200:	27bd0010 	addiu	sp,sp,16
	...
```

### pfsselectbank.o

```nasm
00000000 <__osPfsSelectBank>:
   0:	27bdffb8 	addiu	sp,sp,-72
   4:	afb00038 	sw	s0,56(sp)
   8:	00808021 	move	s0,a0
   c:	afb1003c 	sw	s1,60(sp)
  10:	00a08821 	move	s1,a1
  14:	2403001f 	li	v1,31
  18:	27a20037 	addiu	v0,sp,55
  1c:	afbf0040 	sw	ra,64(sp)
  20:	a0510000 	sb	s1,0(v0)
  24:	2463ffff 	addiu	v1,v1,-1
  28:	0461fffd 	bgez	v1,20 <__osPfsSelectBank+0x20>
  2c:	2442ffff 	addiu	v0,v0,-1
  30:	afa00010 	sw	zero,16(sp)
  34:	8e040004 	lw	a0,4(s0)
  38:	8e050008 	lw	a1,8(s0)
  3c:	24060400 	li	a2,1024
  40:	0c000000 	jal	0 <__osPfsSelectBank>
  44:	27a70018 	addiu	a3,sp,24
  48:	50400001 	beqzl	v0,50 <__osPfsSelectBank+0x50>
  4c:	a2110065 	sb	s1,101(s0)
  50:	8fbf0040 	lw	ra,64(sp)
  54:	8fb1003c 	lw	s1,60(sp)
  58:	8fb00038 	lw	s0,56(sp)
  5c:	03e00008 	jr	ra
  60:	27bd0048 	addiu	sp,sp,72
	...
```

### contpfs.o

```nasm
00000000 <__osSumcalc>:
   0:	27bdfff8 	addiu	sp,sp,-8
   4:	00001821 	move	v1,zero
   8:	18a00007 	blez	a1,28 <__osSumcalc+0x28>
   c:	00003021 	move	a2,zero
  10:	90820000 	lbu	v0,0(a0)
  14:	24630001 	addiu	v1,v1,1
  18:	00c23021 	addu	a2,a2,v0
  1c:	0065102a 	slt	v0,v1,a1
  20:	1440fffb 	bnez	v0,10 <__osSumcalc+0x10>
  24:	24840001 	addiu	a0,a0,1
  28:	30c2ffff 	andi	v0,a2,0xffff
  2c:	03e00008 	jr	ra
  30:	27bd0008 	addiu	sp,sp,8

00000034 <__osIdCheckSum>:
  34:	2487001c 	addiu	a3,a0,28
  38:	a4c00000 	sh	zero,0(a2)
  3c:	a4a00000 	sh	zero,0(a1)
  40:	94830000 	lhu	v1,0(a0)
  44:	94a20000 	lhu	v0,0(a1)
  48:	00431021 	addu	v0,v0,v1
  4c:	a4a20000 	sh	v0,0(a1)
  50:	94c20000 	lhu	v0,0(a2)
  54:	24840002 	addiu	a0,a0,2
  58:	00031827 	nor	v1,zero,v1
  5c:	00431021 	addu	v0,v0,v1
  60:	a4c20000 	sh	v0,0(a2)
  64:	0087102b 	sltu	v0,a0,a3
  68:	1440fff5 	bnez	v0,40 <__osIdCheckSum+0xc>
  6c:	00000000 	nop
  70:	03e00008 	jr	ra
  74:	00001021 	move	v0,zero

00000078 <__osRepairPackId>:
  78:	27bdff80 	addiu	sp,sp,-128
  7c:	afb10064 	sw	s1,100(sp)
  80:	00808821 	move	s1,a0
  84:	afb50074 	sw	s5,116(sp)
  88:	00a0a821 	move	s5,a1
  8c:	afb3006c 	sw	s3,108(sp)
  90:	00c09821 	move	s3,a2
  94:	2402ffff 	li	v0,-1
  98:	afbf007c 	sw	ra,124(sp)
  9c:	afb60078 	sw	s6,120(sp)
  a0:	afb40070 	sw	s4,112(sp)
  a4:	afb20068 	sw	s2,104(sp)
  a8:	afb00060 	sw	s0,96(sp)
  ac:	0c000000 	jal	0 <__osSumcalc>
  b0:	ae620000 	sw	v0,0(s3)
  b4:	ae620004 	sw	v0,4(s3)
  b8:	8ea20008 	lw	v0,8(s5)
  bc:	8ea3000c 	lw	v1,12(s5)
  c0:	ae620008 	sw	v0,8(s3)
  c4:	ae63000c 	sw	v1,12(s3)
  c8:	8ea20010 	lw	v0,16(s5)
  cc:	8ea30014 	lw	v1,20(s5)
  d0:	ae620010 	sw	v0,16(s3)
  d4:	ae630014 	sw	v1,20(s3)
  d8:	92220065 	lbu	v0,101(s1)
  dc:	10400006 	beqz	v0,f8 <__osRepairPackId+0x80>
  e0:	00009021 	move	s2,zero
  e4:	02202021 	move	a0,s1
  e8:	0c000000 	jal	0 <__osSumcalc>
  ec:	00002821 	move	a1,zero
  f0:	14400092 	bnez	v0,33c <__osRepairPackId+0x2c4>
  f4:	00000000 	nop
  f8:	27b40018 	addiu	s4,sp,24
  fc:	27b60038 	addiu	s6,sp,56
 100:	02202021 	move	a0,s1
 104:	0c000000 	jal	0 <__osSumcalc>
 108:	324500ff 	andi	a1,s2,0xff
 10c:	1440008b 	bnez	v0,33c <__osRepairPackId+0x2c4>
 110:	00003021 	move	a2,zero
 114:	8e240004 	lw	a0,4(s1)
 118:	8e250008 	lw	a1,8(s1)
 11c:	0c000000 	jal	0 <__osSumcalc>
 120:	27a70018 	addiu	a3,sp,24
 124:	14400085 	bnez	v0,33c <__osRepairPackId+0x2c4>
 128:	26830001 	addiu	v1,s4,1
 12c:	36420080 	ori	v0,s2,0x80
 130:	a3a20018 	sb	v0,24(sp)
 134:	26840020 	addiu	a0,s4,32
 138:	90620000 	lbu	v0,0(v1)
 13c:	00021027 	nor	v0,zero,v0
 140:	a0620000 	sb	v0,0(v1)
 144:	24630001 	addiu	v1,v1,1
 148:	0064102a 	slt	v0,v1,a0
 14c:	1440fffa 	bnez	v0,138 <__osRepairPackId+0xc0>
 150:	00003021 	move	a2,zero
 154:	afa00010 	sw	zero,16(sp)
 158:	8e240004 	lw	a0,4(s1)
 15c:	8e250008 	lw	a1,8(s1)
 160:	0c000000 	jal	0 <__osSumcalc>
 164:	27a70018 	addiu	a3,sp,24
 168:	14400074 	bnez	v0,33c <__osRepairPackId+0x2c4>
 16c:	00003021 	move	a2,zero
 170:	8e240004 	lw	a0,4(s1)
 174:	8e250008 	lw	a1,8(s1)
 178:	0c000000 	jal	0 <__osSumcalc>
 17c:	27a70038 	addiu	a3,sp,56
 180:	1440006e 	bnez	v0,33c <__osRepairPackId+0x2c4>
 184:	00008021 	move	s0,zero
 188:	02802821 	move	a1,s4
 18c:	02c02021 	move	a0,s6
 190:	90830000 	lbu	v1,0(a0)
 194:	90a20000 	lbu	v0,0(a1)
 198:	14620007 	bne	v1,v0,1b8 <__osRepairPackId+0x140>
 19c:	24020020 	li	v0,32
 1a0:	24a50001 	addiu	a1,a1,1
 1a4:	26100001 	addiu	s0,s0,1
 1a8:	2a020020 	slti	v0,s0,32
 1ac:	1440fff8 	bnez	v0,190 <__osRepairPackId+0x118>
 1b0:	24840001 	addiu	a0,a0,1
 1b4:	24020020 	li	v0,32
 1b8:	16020015 	bne	s0,v0,210 <__osRepairPackId+0x198>
 1bc:	00000000 	nop
 1c0:	1a40000f 	blez	s2,200 <__osRepairPackId+0x188>
 1c4:	02202021 	move	a0,s1
 1c8:	0c000000 	jal	0 <__osSumcalc>
 1cc:	00002821 	move	a1,zero
 1d0:	1440005a 	bnez	v0,33c <__osRepairPackId+0x2c4>
 1d4:	00003021 	move	a2,zero
 1d8:	8e240004 	lw	a0,4(s1)
 1dc:	8e250008 	lw	a1,8(s1)
 1e0:	0c000000 	jal	0 <__osSumcalc>
 1e4:	02803821 	move	a3,s4
 1e8:	14400054 	bnez	v0,33c <__osRepairPackId+0x2c4>
 1ec:	00000000 	nop
 1f0:	93a30018 	lbu	v1,24(sp)
 1f4:	24020080 	li	v0,128
 1f8:	14620005 	bne	v1,v0,210 <__osRepairPackId+0x198>
 1fc:	00000000 	nop
 200:	26520001 	addiu	s2,s2,1
 204:	2a42003e 	slti	v0,s2,62
 208:	1440ffbe 	bnez	v0,104 <__osRepairPackId+0x8c>
 20c:	02202021 	move	a0,s1
 210:	92220065 	lbu	v0,101(s1)
 214:	10400005 	beqz	v0,22c <__osRepairPackId+0x1b4>
 218:	02202021 	move	a0,s1
 21c:	0c000000 	jal	0 <__osSumcalc>
 220:	00002821 	move	a1,zero
 224:	14400045 	bnez	v0,33c <__osRepairPackId+0x2c4>
 228:	00000000 	nop
 22c:	96a20018 	lhu	v0,24(s5)
 230:	2666001e 	addiu	a2,s3,30
 234:	02602021 	move	a0,s3
 238:	0012182a 	slt	v1,zero,s2
 23c:	a272001a 	sb	s2,26(s3)
 240:	3042fffe 	andi	v0,v0,0xfffe
 244:	00621825 	or	v1,v1,v0
 248:	a6630018 	sh	v1,24(s3)
 24c:	92a2001b 	lbu	v0,27(s5)
 250:	2665001c 	addiu	a1,s3,28
 254:	00a03821 	move	a3,a1
 258:	a660001e 	sh	zero,30(s3)
 25c:	a660001c 	sh	zero,28(s3)
 260:	a262001b 	sb	v0,27(s3)
 264:	94830000 	lhu	v1,0(a0)
 268:	94a20000 	lhu	v0,0(a1)
 26c:	00431021 	addu	v0,v0,v1
 270:	a4a20000 	sh	v0,0(a1)
 274:	94c20000 	lhu	v0,0(a2)
 278:	24840002 	addiu	a0,a0,2
 27c:	00031827 	nor	v1,zero,v1
 280:	00431021 	addu	v0,v0,v1
 284:	a4c20000 	sh	v0,0(a2)
 288:	0087102b 	sltu	v0,a0,a3
 28c:	1440fff5 	bnez	v0,264 <__osRepairPackId+0x1ec>
 290:	00008021 	move	s0,zero
 294:	24140001 	li	s4,1
 298:	27b20018 	addiu	s2,sp,24
 29c:	24020001 	li	v0,1
 2a0:	a7a20058 	sh	v0,88(sp)
 2a4:	24020003 	li	v0,3
 2a8:	a7a2005a 	sh	v0,90(sp)
 2ac:	24020004 	li	v0,4
 2b0:	a7a2005c 	sh	v0,92(sp)
 2b4:	24020006 	li	v0,6
 2b8:	a7a2005e 	sh	v0,94(sp)
 2bc:	96460040 	lhu	a2,64(s2)
 2c0:	afb40010 	sw	s4,16(sp)
 2c4:	8e240004 	lw	a0,4(s1)
 2c8:	8e250008 	lw	a1,8(s1)
 2cc:	0c000000 	jal	0 <__osSumcalc>
 2d0:	02603821 	move	a3,s3
 2d4:	14400019 	bnez	v0,33c <__osRepairPackId+0x2c4>
 2d8:	26100001 	addiu	s0,s0,1
 2dc:	2a020004 	slti	v0,s0,4
 2e0:	1440fff6 	bnez	v0,2bc <__osRepairPackId+0x244>
 2e4:	26520002 	addiu	s2,s2,2
 2e8:	8e240004 	lw	a0,4(s1)
 2ec:	8e250008 	lw	a1,8(s1)
 2f0:	24060001 	li	a2,1
 2f4:	0c000000 	jal	0 <__osSumcalc>
 2f8:	27a70018 	addiu	a3,sp,24
 2fc:	10400005 	beqz	v0,314 <__osRepairPackId+0x29c>
 300:	02603021 	move	a2,s3
 304:	080000cf 	j	33c <__osRepairPackId+0x2c4>
 308:	00000000 	nop
 30c:	080000cf 	j	33c <__osRepairPackId+0x2c4>
 310:	2402000b 	li	v0,11
 314:	27a40018 	addiu	a0,sp,24
 318:	24c50020 	addiu	a1,a2,32
 31c:	90830000 	lbu	v1,0(a0)
 320:	90c20000 	lbu	v0,0(a2)
 324:	1462fff9 	bne	v1,v0,30c <__osRepairPackId+0x294>
 328:	24c60001 	addiu	a2,a2,1
 32c:	00c5102a 	slt	v0,a2,a1
 330:	1440fffa 	bnez	v0,31c <__osRepairPackId+0x2a4>
 334:	24840001 	addiu	a0,a0,1
 338:	00001021 	move	v0,zero
 33c:	8fbf007c 	lw	ra,124(sp)
 340:	8fb60078 	lw	s6,120(sp)
 344:	8fb50074 	lw	s5,116(sp)
 348:	8fb40070 	lw	s4,112(sp)
 34c:	8fb3006c 	lw	s3,108(sp)
 350:	8fb20068 	lw	s2,104(sp)
 354:	8fb10064 	lw	s1,100(sp)
 358:	8fb00060 	lw	s0,96(sp)
 35c:	03e00008 	jr	ra
 360:	27bd0080 	addiu	sp,sp,128

00000364 <__osCheckPackId>:
 364:	27bdffb8 	addiu	sp,sp,-72
 368:	afb40038 	sw	s4,56(sp)
 36c:	0080a021 	move	s4,a0
 370:	afbf0040 	sw	ra,64(sp)
 374:	afb5003c 	sw	s5,60(sp)
 378:	afb30034 	sw	s3,52(sp)
 37c:	afb20030 	sw	s2,48(sp)
 380:	afb1002c 	sw	s1,44(sp)
 384:	afb00028 	sw	s0,40(sp)
 388:	92820065 	lbu	v0,101(s4)
 38c:	10400005 	beqz	v0,3a4 <__osCheckPackId+0x40>
 390:	00a09021 	move	s2,a1
 394:	0c000000 	jal	0 <__osSumcalc>
 398:	00002821 	move	a1,zero
 39c:	14400041 	bnez	v0,4a4 <__osCheckPackId+0x140>
 3a0:	00000000 	nop
 3a4:	24130001 	li	s3,1
 3a8:	27b0001a 	addiu	s0,sp,26
 3ac:	24020001 	li	v0,1
 3b0:	a7a20018 	sh	v0,24(sp)
 3b4:	24020003 	li	v0,3
 3b8:	a7a2001a 	sh	v0,26(sp)
 3bc:	24020004 	li	v0,4
 3c0:	a7a2001c 	sh	v0,28(sp)
 3c4:	24020006 	li	v0,6
 3c8:	a7a2001e 	sh	v0,30(sp)
 3cc:	8e840004 	lw	a0,4(s4)
 3d0:	8e850008 	lw	a1,8(s4)
 3d4:	96060000 	lhu	a2,0(s0)
 3d8:	0c000000 	jal	0 <__osSumcalc>
 3dc:	02403821 	move	a3,s2
 3e0:	14400030 	bnez	v0,4a4 <__osCheckPackId+0x140>
 3e4:	02402821 	move	a1,s2
 3e8:	2647001c 	addiu	a3,s2,28
 3ec:	a7a00022 	sh	zero,34(sp)
 3f0:	a7a00020 	sh	zero,32(sp)
 3f4:	94a20000 	lhu	v0,0(a1)
 3f8:	97a30020 	lhu	v1,32(sp)
 3fc:	97a40022 	lhu	a0,34(sp)
 400:	24a50002 	addiu	a1,a1,2
 404:	00623021 	addu	a2,v1,v0
 408:	00021027 	nor	v0,zero,v0
 40c:	00822021 	addu	a0,a0,v0
 410:	00a7102b 	sltu	v0,a1,a3
 414:	a7a60020 	sh	a2,32(sp)
 418:	1440fff6 	bnez	v0,3f4 <__osCheckPackId+0x90>
 41c:	a7a40022 	sh	a0,34(sp)
 420:	9643001c 	lhu	v1,28(s2)
 424:	30c2ffff 	andi	v0,a2,0xffff
 428:	54620006 	bnel	v1,v0,444 <__osCheckPackId+0xe0>
 42c:	26730001 	addiu	s3,s3,1
 430:	9643001e 	lhu	v1,30(s2)
 434:	3082ffff 	andi	v0,a0,0xffff
 438:	10620006 	beq	v1,v0,454 <__osCheckPackId+0xf0>
 43c:	24020004 	li	v0,4
 440:	26730001 	addiu	s3,s3,1
 444:	2a620004 	slti	v0,s3,4
 448:	1440ffe0 	bnez	v0,3cc <__osCheckPackId+0x68>
 44c:	26100002 	addiu	s0,s0,2
 450:	24020004 	li	v0,4
 454:	16620003 	bne	s3,v0,464 <__osCheckPackId+0x100>
 458:	00008021 	move	s0,zero
 45c:	08000129 	j	4a4 <__osCheckPackId+0x140>
 460:	2402000a 	li	v0,10
 464:	24150001 	li	s5,1
 468:	27b10018 	addiu	s1,sp,24
 46c:	52130009 	beql	s0,s3,494 <__osCheckPackId+0x130>
 470:	26100001 	addiu	s0,s0,1
 474:	96260000 	lhu	a2,0(s1)
 478:	afb50010 	sw	s5,16(sp)
 47c:	8e840004 	lw	a0,4(s4)
 480:	8e850008 	lw	a1,8(s4)
 484:	0c000000 	jal	0 <__osSumcalc>
 488:	02403821 	move	a3,s2
 48c:	14400005 	bnez	v0,4a4 <__osCheckPackId+0x140>
 490:	26100001 	addiu	s0,s0,1
 494:	2a020004 	slti	v0,s0,4
 498:	1440fff4 	bnez	v0,46c <__osCheckPackId+0x108>
 49c:	26310002 	addiu	s1,s1,2
 4a0:	00001021 	move	v0,zero
 4a4:	8fbf0040 	lw	ra,64(sp)
 4a8:	8fb5003c 	lw	s5,60(sp)
 4ac:	8fb40038 	lw	s4,56(sp)
 4b0:	8fb30034 	lw	s3,52(sp)
 4b4:	8fb20030 	lw	s2,48(sp)
 4b8:	8fb1002c 	lw	s1,44(sp)
 4bc:	8fb00028 	lw	s0,40(sp)
 4c0:	03e00008 	jr	ra
 4c4:	27bd0048 	addiu	sp,sp,72

000004c8 <__osGetId>:
 4c8:	27bdff98 	addiu	sp,sp,-104
 4cc:	afb00058 	sw	s0,88(sp)
 4d0:	00808021 	move	s0,a0
 4d4:	afbf0060 	sw	ra,96(sp)
 4d8:	afb1005c 	sw	s1,92(sp)
 4dc:	92020065 	lbu	v0,101(s0)
 4e0:	10400006 	beqz	v0,4fc <__osGetId+0x34>
 4e4:	00000000 	nop
 4e8:	0c000000 	jal	0 <__osSumcalc>
 4ec:	00002821 	move	a1,zero
 4f0:	00401821 	move	v1,v0
 4f4:	14600062 	bnez	v1,680 <__osGetId+0x1b8>
 4f8:	00000000 	nop
 4fc:	8e040004 	lw	a0,4(s0)
 500:	8e050008 	lw	a1,8(s0)
 504:	24060001 	li	a2,1
 508:	0c000000 	jal	0 <__osSumcalc>
 50c:	27a70010 	addiu	a3,sp,16
 510:	00401821 	move	v1,v0
 514:	1460005a 	bnez	v1,680 <__osGetId+0x1b8>
 518:	27a50010 	addiu	a1,sp,16
 51c:	27a7002c 	addiu	a3,sp,44
 520:	a7a00052 	sh	zero,82(sp)
 524:	a7a00050 	sh	zero,80(sp)
 528:	94a20000 	lhu	v0,0(a1)
 52c:	97a30050 	lhu	v1,80(sp)
 530:	97a40052 	lhu	a0,82(sp)
 534:	24a50002 	addiu	a1,a1,2
 538:	00623021 	addu	a2,v1,v0
 53c:	00021027 	nor	v0,zero,v0
 540:	00822021 	addu	a0,a0,v0
 544:	00a7102b 	sltu	v0,a1,a3
 548:	a7a60050 	sh	a2,80(sp)
 54c:	1440fff6 	bnez	v0,528 <__osGetId+0x60>
 550:	a7a40052 	sh	a0,82(sp)
 554:	97a3002c 	lhu	v1,44(sp)
 558:	30c2ffff 	andi	v0,a2,0xffff
 55c:	14620005 	bne	v1,v0,574 <__osGetId+0xac>
 560:	27b10010 	addiu	s1,sp,16
 564:	97a3002e 	lhu	v1,46(sp)
 568:	3082ffff 	andi	v0,a0,0xffff
 56c:	10620013 	beq	v1,v0,5bc <__osGetId+0xf4>
 570:	00000000 	nop
 574:	02002021 	move	a0,s0
 578:	0c0000d9 	jal	364 <__osCheckPackId>
 57c:	02202821 	move	a1,s1
 580:	00401821 	move	v1,v0
 584:	2402000a 	li	v0,10
 588:	1462000a 	bne	v1,v0,5b4 <__osGetId+0xec>
 58c:	02002021 	move	a0,s0
 590:	02202821 	move	a1,s1
 594:	27b10030 	addiu	s1,sp,48
 598:	0c00001e 	jal	78 <__osRepairPackId>
 59c:	02203021 	move	a2,s1
 5a0:	00401821 	move	v1,v0
 5a4:	10600005 	beqz	v1,5bc <__osGetId+0xf4>
 5a8:	00000000 	nop
 5ac:	080001a0 	j	680 <__osGetId+0x1b8>
 5b0:	00000000 	nop
 5b4:	14600032 	bnez	v1,680 <__osGetId+0x1b8>
 5b8:	00601021 	move	v0,v1
 5bc:	96220018 	lhu	v0,24(s1)
 5c0:	30420001 	andi	v0,v0,0x1
 5c4:	1440000f 	bnez	v0,604 <__osGetId+0x13c>
 5c8:	02202021 	move	a0,s1
 5cc:	02002021 	move	a0,s0
 5d0:	02202821 	move	a1,s1
 5d4:	27b10030 	addiu	s1,sp,48
 5d8:	0c00001e 	jal	78 <__osRepairPackId>
 5dc:	02203021 	move	a2,s1
 5e0:	00401821 	move	v1,v0
 5e4:	14600026 	bnez	v1,680 <__osGetId+0x1b8>
 5e8:	00000000 	nop
 5ec:	97a20048 	lhu	v0,72(sp)
 5f0:	30420001 	andi	v0,v0,0x1
 5f4:	14400003 	bnez	v0,604 <__osGetId+0x13c>
 5f8:	02202021 	move	a0,s1
 5fc:	080001a0 	j	680 <__osGetId+0x1b8>
 600:	2402000b 	li	v0,11
 604:	2605000c 	addiu	a1,s0,12
 608:	0c000000 	jal	0 <__osSumcalc>
 60c:	24060020 	li	a2,32
 610:	8e040004 	lw	a0,4(s0)
 614:	8e050008 	lw	a1,8(s0)
 618:	9222001b 	lbu	v0,27(s1)
 61c:	24060007 	li	a2,7
 620:	ae02004c 	sw	v0,76(s0)
 624:	9223001a 	lbu	v1,26(s1)
 628:	2607002c 	addiu	a3,s0,44
 62c:	24020010 	li	v0,16
 630:	ae020050 	sw	v0,80(s0)
 634:	24020008 	li	v0,8
 638:	ae020054 	sw	v0,84(s0)
 63c:	a2030064 	sb	v1,100(s0)
 640:	92020064 	lbu	v0,100(s0)
 644:	00031840 	sll	v1,v1,0x1
 648:	24630003 	addiu	v1,v1,3
 64c:	ae030060 	sw	v1,96(s0)
 650:	92030064 	lbu	v1,100(s0)
 654:	24420001 	addiu	v0,v0,1
 658:	000210c0 	sll	v0,v0,0x3
 65c:	000318c0 	sll	v1,v1,0x3
 660:	ae020058 	sw	v0,88(s0)
 664:	00431021 	addu	v0,v0,v1
 668:	0c000000 	jal	0 <__osSumcalc>
 66c:	ae02005c 	sw	v0,92(s0)
 670:	00401821 	move	v1,v0
 674:	0003102b 	sltu	v0,zero,v1
 678:	00021023 	negu	v0,v0
 67c:	00621024 	and	v0,v1,v0
 680:	8fbf0060 	lw	ra,96(sp)
 684:	8fb1005c 	lw	s1,92(sp)
 688:	8fb00058 	lw	s0,88(sp)
 68c:	03e00008 	jr	ra
 690:	27bd0068 	addiu	sp,sp,104

00000694 <__osCheckId>:
 694:	27bdffc8 	addiu	sp,sp,-56
 698:	afb00030 	sw	s0,48(sp)
 69c:	00808021 	move	s0,a0
 6a0:	afbf0034 	sw	ra,52(sp)
 6a4:	92020065 	lbu	v0,101(s0)
 6a8:	1040000c 	beqz	v0,6dc <__osCheckId+0x48>
 6ac:	00000000 	nop
 6b0:	0c000000 	jal	0 <__osSumcalc>
 6b4:	00002821 	move	a1,zero
 6b8:	00401821 	move	v1,v0
 6bc:	24020002 	li	v0,2
 6c0:	14620004 	bne	v1,v0,6d4 <__osCheckId+0x40>
 6c4:	02002021 	move	a0,s0
 6c8:	0c000000 	jal	0 <__osSumcalc>
 6cc:	00002821 	move	a1,zero
 6d0:	00401821 	move	v1,v0
 6d4:	14600019 	bnez	v1,73c <__osCheckId+0xa8>
 6d8:	00601021 	move	v0,v1
 6dc:	8e040004 	lw	a0,4(s0)
 6e0:	8e050008 	lw	a1,8(s0)
 6e4:	24060001 	li	a2,1
 6e8:	0c000000 	jal	0 <__osSumcalc>
 6ec:	27a70010 	addiu	a3,sp,16
 6f0:	00401821 	move	v1,v0
 6f4:	1060000b 	beqz	v1,724 <__osCheckId+0x90>
 6f8:	24020002 	li	v0,2
 6fc:	1462000f 	bne	v1,v0,73c <__osCheckId+0xa8>
 700:	00601021 	move	v0,v1
 704:	8e040004 	lw	a0,4(s0)
 708:	8e050008 	lw	a1,8(s0)
 70c:	24060001 	li	a2,1
 710:	0c000000 	jal	0 <__osSumcalc>
 714:	27a70010 	addiu	a3,sp,16
 718:	00401821 	move	v1,v0
 71c:	14600007 	bnez	v1,73c <__osCheckId+0xa8>
 720:	00000000 	nop
 724:	2604000c 	addiu	a0,s0,12
 728:	27a50010 	addiu	a1,sp,16
 72c:	0c000000 	jal	0 <__osSumcalc>
 730:	24060020 	li	a2,32
 734:	0002102b 	sltu	v0,zero,v0
 738:	00021040 	sll	v0,v0,0x1
 73c:	8fbf0034 	lw	ra,52(sp)
 740:	8fb00030 	lw	s0,48(sp)
 744:	03e00008 	jr	ra
 748:	27bd0038 	addiu	sp,sp,56

0000074c <__osPfsRWInode>:
 74c:	27bdffb0 	addiu	sp,sp,-80
 750:	afb20030 	sw	s2,48(sp)
 754:	00809021 	move	s2,a0
 758:	afb40038 	sw	s4,56(sp)
 75c:	00a0a021 	move	s4,a1
 760:	afb60040 	sw	s6,64(sp)
 764:	00c0b021 	move	s6,a2
 768:	afb70044 	sw	s7,68(sp)
 76c:	00e0b821 	move	s7,a3
 770:	32c200ff 	andi	v0,s6,0xff
 774:	afbf004c 	sw	ra,76(sp)
 778:	afbe0048 	sw	s8,72(sp)
 77c:	afb5003c 	sw	s5,60(sp)
 780:	afb30034 	sw	s3,52(sp)
 784:	afb1002c 	sw	s1,44(sp)
 788:	14400011 	bnez	v0,7d0 <__osPfsRWInode+0x84>
 78c:	afb00028 	sw	s0,40(sp)
 790:	3c030000 	lui	v1,0x0
 794:	90630004 	lbu	v1,4(v1)
 798:	32e200ff 	andi	v0,s7,0xff
 79c:	1443000c 	bne	v0,v1,7d0 <__osPfsRWInode+0x84>
 7a0:	00000000 	nop
 7a4:	8e430008 	lw	v1,8(s2)
 7a8:	3c020000 	lui	v0,0x0
 7ac:	8c420000 	lw	v0,0(v0)
 7b0:	14620007 	bne	v1,v0,7d0 <__osPfsRWInode+0x84>
 7b4:	00000000 	nop
 7b8:	3c040000 	lui	a0,0x0
 7bc:	24840000 	addiu	a0,a0,0
 7c0:	0c000000 	jal	0 <__osSumcalc>
 7c4:	24060100 	li	a2,256
 7c8:	08000295 	j	a54 <__osPfsRWInode+0x308>
 7cc:	00001021 	move	v0,zero
 7d0:	92420065 	lbu	v0,101(s2)
 7d4:	10400006 	beqz	v0,7f0 <__osPfsRWInode+0xa4>
 7d8:	02402021 	move	a0,s2
 7dc:	0c000000 	jal	0 <__osSumcalc>
 7e0:	00002821 	move	a1,zero
 7e4:	00401821 	move	v1,v0
 7e8:	1460009a 	bnez	v1,a54 <__osPfsRWInode+0x308>
 7ec:	00000000 	nop
 7f0:	32e200ff 	andi	v0,s7,0xff
 7f4:	14400002 	bnez	v0,800 <__osPfsRWInode+0xb4>
 7f8:	24150001 	li	s5,1
 7fc:	8e550060 	lw	s5,96(s2)
 800:	32c300ff 	andi	v1,s6,0xff
 804:	24020001 	li	v0,1
 808:	14620011 	bne	v1,v0,850 <__osPfsRWInode+0x104>
 80c:	00008021 	move	s0,zero
 810:	00151040 	sll	v0,s5,0x1
 814:	00542821 	addu	a1,v0,s4
 818:	00002021 	move	a0,zero
 81c:	24020080 	li	v0,128
 820:	00551023 	subu	v0,v0,s5
 824:	00023040 	sll	a2,v0,0x1
 828:	18c00007 	blez	a2,848 <__osPfsRWInode+0xfc>
 82c:	00001821 	move	v1,zero
 830:	90a20000 	lbu	v0,0(a1)
 834:	24840001 	addiu	a0,a0,1
 838:	00621821 	addu	v1,v1,v0
 83c:	0086102a 	slt	v0,a0,a2
 840:	1440fffb 	bnez	v0,830 <__osPfsRWInode+0xe4>
 844:	24a50001 	addiu	a1,a1,1
 848:	a2830001 	sb	v1,1(s4)
 84c:	00008021 	move	s0,zero
 850:	32de00ff 	andi	s8,s6,0xff
 854:	32e200ff 	andi	v0,s7,0xff
 858:	000298c0 	sll	s3,v0,0x3
 85c:	00101140 	sll	v0,s0,0x5
 860:	24080001 	li	t0,1
 864:	17c80015 	bne	s8,t0,8bc <__osPfsRWInode+0x170>
 868:	02828821 	addu	s1,s4,v0
 86c:	8e460054 	lw	a2,84(s2)
 870:	afa00010 	sw	zero,16(sp)
 874:	8e440004 	lw	a0,4(s2)
 878:	8e450008 	lw	a1,8(s2)
 87c:	02203821 	move	a3,s1
 880:	00d33021 	addu	a2,a2,s3
 884:	00d03021 	addu	a2,a2,s0
 888:	0c000000 	jal	0 <__osSumcalc>
 88c:	30c6ffff 	andi	a2,a2,0xffff
 890:	8e460058 	lw	a2,88(s2)
 894:	afa00010 	sw	zero,16(sp)
 898:	8e440004 	lw	a0,4(s2)
 89c:	8e450008 	lw	a1,8(s2)
 8a0:	02203821 	move	a3,s1
 8a4:	00d33021 	addu	a2,a2,s3
 8a8:	00d03021 	addu	a2,a2,s0
 8ac:	0c000000 	jal	0 <__osSumcalc>
 8b0:	30c6ffff 	andi	a2,a2,0xffff
 8b4:	08000238 	j	8e0 <__osPfsRWInode+0x194>
 8b8:	00401821 	move	v1,v0
 8bc:	8e440004 	lw	a0,4(s2)
 8c0:	8e460054 	lw	a2,84(s2)
 8c4:	8e450008 	lw	a1,8(s2)
 8c8:	02203821 	move	a3,s1
 8cc:	00d33021 	addu	a2,a2,s3
 8d0:	00d03021 	addu	a2,a2,s0
 8d4:	0c000000 	jal	0 <__osSumcalc>
 8d8:	30c6ffff 	andi	a2,a2,0xffff
 8dc:	00401821 	move	v1,v0
 8e0:	1460003d 	bnez	v1,9d8 <__osPfsRWInode+0x28c>
 8e4:	26100001 	addiu	s0,s0,1
 8e8:	2a020008 	slti	v0,s0,8
 8ec:	1440ffdc 	bnez	v0,860 <__osPfsRWInode+0x114>
 8f0:	00101140 	sll	v0,s0,0x5
 8f4:	32c200ff 	andi	v0,s6,0xff
 8f8:	5440004c 	bnezl	v0,a2c <__osPfsRWInode+0x2e0>
 8fc:	02802021 	move	a0,s4
 900:	00003821 	move	a3,zero
 904:	00151040 	sll	v0,s5,0x1
 908:	00542821 	addu	a1,v0,s4
 90c:	24020080 	li	v0,128
 910:	00551023 	subu	v0,v0,s5
 914:	00023040 	sll	a2,v0,0x1
 918:	0066102a 	slt	v0,v1,a2
 91c:	10400007 	beqz	v0,93c <__osPfsRWInode+0x1f0>
 920:	00002021 	move	a0,zero
 924:	90a20000 	lbu	v0,0(a1)
 928:	24840001 	addiu	a0,a0,1
 92c:	00e23821 	addu	a3,a3,v0
 930:	0086102a 	slt	v0,a0,a2
 934:	1440fffb 	bnez	v0,924 <__osPfsRWInode+0x1d8>
 938:	24a50001 	addiu	a1,a1,1
 93c:	92830001 	lbu	v1,1(s4)
 940:	30e200ff 	andi	v0,a3,0xff
 944:	10430038 	beq	v0,v1,a28 <__osPfsRWInode+0x2dc>
 948:	32e200ff 	andi	v0,s7,0xff
 94c:	00008021 	move	s0,zero
 950:	000298c0 	sll	s3,v0,0x3
 954:	02808821 	move	s1,s4
 958:	8e440004 	lw	a0,4(s2)
 95c:	8e450008 	lw	a1,8(s2)
 960:	8e460058 	lw	a2,88(s2)
 964:	02203821 	move	a3,s1
 968:	26310020 	addiu	s1,s1,32
 96c:	00d33021 	addu	a2,a2,s3
 970:	00d03021 	addu	a2,a2,s0
 974:	0c000000 	jal	0 <__osSumcalc>
 978:	30c6ffff 	andi	a2,a2,0xffff
 97c:	26100001 	addiu	s0,s0,1
 980:	2a020008 	slti	v0,s0,8
 984:	1440fff4 	bnez	v0,958 <__osPfsRWInode+0x20c>
 988:	24030080 	li	v1,128
 98c:	00151040 	sll	v0,s5,0x1
 990:	00543021 	addu	a2,v0,s4
 994:	00002021 	move	a0,zero
 998:	00751823 	subu	v1,v1,s5
 99c:	00031840 	sll	v1,v1,0x1
 9a0:	18600007 	blez	v1,9c0 <__osPfsRWInode+0x274>
 9a4:	00002821 	move	a1,zero
 9a8:	90c20000 	lbu	v0,0(a2)
 9ac:	24840001 	addiu	a0,a0,1
 9b0:	00a22821 	addu	a1,a1,v0
 9b4:	0083102a 	slt	v0,a0,v1
 9b8:	1440fffb 	bnez	v0,9a8 <__osPfsRWInode+0x25c>
 9bc:	24c60001 	addiu	a2,a2,1
 9c0:	92830001 	lbu	v1,1(s4)
 9c4:	30a200ff 	andi	v0,a1,0xff
 9c8:	10430005 	beq	v0,v1,9e0 <__osPfsRWInode+0x294>
 9cc:	24020003 	li	v0,3
 9d0:	08000295 	j	a54 <__osPfsRWInode+0x308>
 9d4:	00000000 	nop
 9d8:	08000295 	j	a54 <__osPfsRWInode+0x308>
 9dc:	00601021 	move	v0,v1
 9e0:	00008021 	move	s0,zero
 9e4:	32e200ff 	andi	v0,s7,0xff
 9e8:	000298c0 	sll	s3,v0,0x3
 9ec:	02808821 	move	s1,s4
 9f0:	8e460054 	lw	a2,84(s2)
 9f4:	afa00010 	sw	zero,16(sp)
 9f8:	8e440004 	lw	a0,4(s2)
 9fc:	8e450008 	lw	a1,8(s2)
 a00:	02203821 	move	a3,s1
 a04:	26310020 	addiu	s1,s1,32
 a08:	00d33021 	addu	a2,a2,s3
 a0c:	00d03021 	addu	a2,a2,s0
 a10:	0c000000 	jal	0 <__osSumcalc>
 a14:	30c6ffff 	andi	a2,a2,0xffff
 a18:	26100001 	addiu	s0,s0,1
 a1c:	2a020008 	slti	v0,s0,8
 a20:	1440fff3 	bnez	v0,9f0 <__osPfsRWInode+0x2a4>
 a24:	00000000 	nop
 a28:	02802021 	move	a0,s4
 a2c:	3c050000 	lui	a1,0x0
 a30:	24a50000 	addiu	a1,a1,0
 a34:	3c010000 	lui	at,0x0
 a38:	a0370004 	sb	s7,4(at)
 a3c:	0c000000 	jal	0 <__osSumcalc>
 a40:	24060100 	li	a2,256
 a44:	8e430008 	lw	v1,8(s2)
 a48:	00001021 	move	v0,zero
 a4c:	3c010000 	lui	at,0x0
 a50:	ac230000 	sw	v1,0(at)
 a54:	8fbf004c 	lw	ra,76(sp)
 a58:	8fbe0048 	lw	s8,72(sp)
 a5c:	8fb70044 	lw	s7,68(sp)
 a60:	8fb60040 	lw	s6,64(sp)
 a64:	8fb5003c 	lw	s5,60(sp)
 a68:	8fb40038 	lw	s4,56(sp)
 a6c:	8fb30034 	lw	s3,52(sp)
 a70:	8fb20030 	lw	s2,48(sp)
 a74:	8fb1002c 	lw	s1,44(sp)
 a78:	8fb00028 	lw	s0,40(sp)
 a7c:	03e00008 	jr	ra
 a80:	27bd0050 	addiu	sp,sp,80
	...
```