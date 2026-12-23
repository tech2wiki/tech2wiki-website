---
sort: 650
---
# Inside a .bin file

A .bin file is an exact copy of the memory on a Tech2 PCMCIA card. This page shows how such a file is built up: the header, the directory, the files inside it and the place of each file in memory.

There is no official description of this format. The information below was found by comparing the 274 card files in this wiki. Anything that is only a likely explanation is marked as such.

## Overview

| Property | Value |
| --- | --- |
| Size | 32 MB (33,554,432 bytes) or 10 MB (10,485,760 bytes) |
| Byte order | Big-endian: the highest byte comes first |
| Memory layout | Banks of 1 MB (`0x100000` bytes) |
| Empty space | Filled with `FF`, the value of erased flash memory |
| Compression | The card as a whole isn't compressed |

A card consists of three parts:

1.  A header of 24 bytes
2.  A directory with 38 bytes for each file
3.  The files themselves, spread over the banks

All numbers that start with `0x` are hexadecimal.

## Header

The header is at the very start of the file. This is the header of the SAAB v148.000 English card:

```
54 32 20 20  00 00 09 75  00 36  43 14 00 00  FF FF FF FF FF FF FF FF FF FF
```

| Position | Size | Example | Meaning |
| --- | --- | --- | --- |
| `0x00` | 4 | `54 32 20 20` | The text `T2` and two spaces. All 274 cards start with this. |
| `0x04` | 4 | `00 00 09 75` | Number that is the same for most versions of a brand. Probably identifies the type of software. |
| `0x08` | 2 | `00 36` | Number of files in the directory, here 54 |
| `0x0A` | 4 | `43 14 00 00` | Software version as a 32-bit floating-point number, here 148.0 |
| `0x0E` | 10 | `FF FF ...` | Usually empty. Some cards have a text here, such as `NAO` or `ISUZU`. |

## Directory

The directory starts directly after the header, at `0x18`. This is the entry of `t1apps.dwn` on the same card:

```
74 31 61 70 70 73 2E 64 77 6E 20 20 20 20  00 01  00 25 70 00  00 02 8E 32  E6 8A  FF ... FF
```

| Position in the entry | Size | Example | Meaning |
| --- | --- | --- | --- |
| `0x00` | 14 | `t1apps.dwn` | File name, filled up with spaces |
| `0x0E` | 2 | `00 01` | Bank, here 1 |
| `0x10` | 4 | `00 25 70 00` | Address in the memory of the Tech2, here `0x257000` |
| `0x14` | 4 | `00 02 8E 32` | Size of the file in bytes, here 167,474 |
| `0x18` | 2 | `E6 8A` | Checksum |
| `0x1A` | 12 | `FF ... FF` | Usually empty |

### Checksum

The checksum is the sum of all bytes of the file, of which only the last 16 bits are kept. This is correct for 15,110 of the 15,377 files on all cards. The exceptions are mostly:

*   `calibrat0.sps` to `calibrat5.sps`, which are storage space rather than fixed files
*   `opsys.dwn` on 52 cards, for an unknown reason

This checksum is part of the card itself. It is not the same as the SHA-256 checksum next to the download link.

### Reserved space

After the last counted file, the directory goes on with entries that are not included in the number of files. They reserve space in which the Tech2 can store data, for example `REPORT_0.PRT` and `CALIBRAT0.SPS`. The space is usually empty, but on a card that has been used it can contain data of a vehicle, such as the VIN. Keep this in mind before you share a copy of your own card.

## Memory mapping

The Tech2 doesn't see the whole card at once. It looks at one bank of 1 MB at a time, always through the same window: the addresses `0x200000` to `0x2FFFFF`. The directory therefore gives a bank and an address for each file.

You can calculate the position in the .bin file like this:

```
position = bank x 0x100000 + address - 0x200000
```

For `t1apps.dwn` this gives `1 x 0x100000 + 0x257000 - 0x200000 = 0x157000`.

The programs on the card use the same method. `t1apps.dwn` starts with the value `01 27 F6 86`: the first byte is the bank and the rest is the address `0x27F686`. On all 272 cards with this file, that address lies within the file itself.

No file on any card crosses the border between two banks. That is probably why large parts, such as `scrcode0.ext` and `scrcode1.ext`, are split up.

### Map of a 32 MB card

This is the SAAB v148.000 English card. Each row is one bank.

[![Memory map of the SAAB v148.000 card, with one row for each bank of 1 MB](bin_file_memory_map.svg)](bin_file_memory_map.svg)

The 54 files take up 6.0 million bytes, about 18% of the card. The positions seem to be fixed: on the English and German versions, all files that they share are at exactly the same place.

### Fixed positions

Some files are at the same place on nearly every card:

| File | Position in the file | On how many cards |
| --- | --- | --- |
| `info.inf` | `0x001FF00` | 268 |
| `opsys.dwn` | `0x07C0000` | 243 |
| `boot.dwn` | `0x07F7FE8` | 243 |
| `vci_init.dwn` | `0x07FBFE8` | 243 |
| `opschk.dwn` | `0x07FDFE8` | 243 |

On 29 other cards the last four are at `0x0735000`, `0x076D000`, `0x0771000` and `0x0773000`.

### All files on this card

| Bank | Position in the file | Address in the Tech2 | Size | File |
| --- | --- | --- | --- | --- |
| 0 | `0x0000000` | `0x200000` | 2,076 | Header and directory |
| 0 | `0x001FF00` | `0x21FF00` | 24 | `info.inf` |
| 0 | `0x0020000` | `0x220000` | 8 | `t2cfg.dwn` |
| 0 | `0x0020100` | `0x220100` | 69,208 | `screens.ext` |
| 0 | `0x0039000` | `0x239000` | 14,504 | `scenlst1.ext` |
| 0 | `0x0040000` | `0x240000` | 32 | `scrcode.gbl` |
| 0 | `0x0042000` | `0x242000` | 7,150 | `scrindex.ext` |
| 0 | `0x0050000` | `0x250000` | 13,886 | `cpid.ext` |
| 0 | `0x0060000` | `0x260000` | 201,004 | `vinproc.ext` |
| 0 | `0x00F0000` | `0x2F0000` | 43,892 | `candiapp.blk` |
| 1 | `0x0100000` | `0x200000` | 167,246 | `datadisp.ext` |
| 1 | `0x0157000` | `0x257000` | 167,474 | `t1apps.dwn` |
| 1 | `0x0180000` | `0x280000` | 2,658 | `dispconv.dwn` |
| 1 | `0x0181400` | `0x281400` | 56,604 | `scenconv.dwn` |
| 2 | `0x0220000` | `0x220000` | 371,012 | `scens.dwn` |
| 2 | `0x02E8400` | `0x2E8400` | 840 | `pstruct1.ext` |
| 2 | `0x02EA400` | `0x2EA400` | 520 | `pstrthdr.ext` |
| 3 | `0x0300000` | `0x200000` | 83,206 | `datastrm.ext` |
| 3 | `0x0340000` | `0x240000` | 98,982 | `epid.ext` |
| 3 | `0x0360000` | `0x260000` | 261,166 | `scrcode0.ext` |
| 3 | `0x03A0000` | `0x2A0000` | 127,920 | `scrcode1.ext` |
| 3 | `0x03E0000` | `0x2E0000` | 86,952 | `sev.ext` |
| 4 | `0x0400000` | `0x200000` | 72,778 | `dispconv.ext` |
| 4 | `0x0440000` | `0x240000` | 4,680 | `actscr_t.ext` |
| 4 | `0x0449000` | `0x249000` | 393 | `script.ini` |
| 4 | `0x044A000` | `0x24A000` | 4,755 | `scrdbgli.ext` |
| 4 | `0x0460000` | `0x260000` | 1,016 | `scrdbglx.ext` |
| 4 | `0x046E000` | `0x26E000` | 16 | `scrdbgls.ext` |
| 4 | `0x046E800` | `0x26E800` | 11 | `scrdbgsi.ext` |
| 4 | `0x0470800` | `0x270800` | 16 | `scrdbgss.ext` |
| 4 | `0x0471000` | `0x271000` | 194 | `scrdbgvi.ext` |
| 4 | `0x0475000` | `0x275000` | 388 | `scrdbgvx.ext` |
| 4 | `0x047D000` | `0x27D000` | 16 | `scrdbgvs.ext` |
| 5 | `0x0500000` | `0x200000` | 987,376 | `t3apps.dwn` |
| 6 | `0x0600000` | `0x200000` | 494,928 | `strhdren.ext` |
| 6 | `0x06E0000` | `0x2E0000` | 76,822 | `scenmsg.ext` |
| 7 | `0x0700000` | `0x200000` | 4,096 | `1252font.dwn` |
| 7 | `0x0740000` | `0x240000` | 1,534 | `devdynm.ext` |
| 7 | `0x0750000` | `0x250000` | 7,810 | `tableapp.ext` |
| 7 | `0x0760000` | `0x260000` | 2,326 | `fffr.ext` |
| 7 | `0x0764000` | `0x264000` | 48,350 | `graphics.ext` |
| 7 | `0x0770000` | `0x270000` | 10,322 | `ecu.ext` |
| 7 | `0x0778000` | `0x278000` | 20 | `ecutable.dwn` |
| 7 | `0x0780000` | `0x280000` | 254,558 | `api.dwn` |
| 7 | `0x07C0000` | `0x2C0000` | 229,352 | `opsys.dwn` |
| 7 | `0x07F7FE8` | `0x2F7FE8` | 16,384 | `boot.dwn` |
| 7 | `0x07FBFE8` | `0x2FBFE8` | 8,184 | `vci_init.dwn` |
| 7 | `0x07FDFE8` | `0x2FDFE8` | 8,184 | `opschk.dwn` |
| 8 | `0x0800000` | `0x200000` | 158,936 | `sps.dwn` |
| 8 | `0x08E0000` | `0x2E0000` | 4,096 | `VIT1.SPS` (reserved) |
| 8 | `0x08E0000` | `0x2E0000` | 131,072 | `T3COMMON.MEM` (reserved) |
| 8 | `0x08E1000` | `0x2E1000` | 4,096 | `VIT2.SPS` (reserved) |
| 8 | `0x08E2000` | `0x2E2000` | 122,880 | `UTILITY.SPS` (reserved) |
| 9 | `0x0900000` | `0x200000` | 1,048,576 | `CALIBRAT0.SPS` (reserved) |
| 10 | `0x0A00000` | `0x200000` | 1,048,576 | `CALIBRAT1.SPS` (reserved) |
| 11 | `0x0B00000` | `0x200000` | 1,048,576 | `CALIBRAT2.SPS` (reserved) |
| 12 | `0x0C00000` | `0x200000` | 1,048,576 | `CALIBRAT3.SPS` (reserved) |
| 14 | `0x0E00000` | `0x200000` | 817,384 | `saabeoln.ext` |
| 15 | `0x0F00000` | `0x200000` | 43,920 | `dtc95.ext` |
| 15 | `0x0FC0000` | `0x2C0000` | 2,048 | `SAABDTC.NFO` (reserved) |
| 15 | `0x0FE0000` | `0x2E0000` | 714 | `SSA_DATA` (reserved) |
| 16 | `0x1000000` | `0x200000` | 395,888 | `docen.ext` |
| 17 | `0x1100000` | `0x200000` | 549,359 | `strngsen.ext` |
| 18 | `0x1260000` | `0x260000` | 13,062 | `devschp.ext` |
| 18 | `0x1280000` | `0x280000` | 19,836 | `ddepid.ext` |
| 19 | `0x1300000` | `0x200000` | 131,072 | `REP_IDDAT.PRT` (reserved) |
| 19 | `0x1320000` | `0x220000` | 65,536 | `REP_VSC_H.PRT` (reserved) |
| 19 | `0x1330000` | `0x230000` | 65,536 | `REP_VSC_K.PRT` (reserved) |
| 19 | `0x1340000` | `0x240000` | 131,072 | `REPORT_0.PRT` (reserved) |
| 19 | `0x1360000` | `0x260000` | 131,072 | `REPORT_1.PRT` (reserved) |
| 19 | `0x1380000` | `0x280000` | 131,072 | `REPORT_2.PRT` (reserved) |
| 19 | `0x13A0000` | `0x2A0000` | 131,072 | `REPORT_3.PRT` (reserved) |
| 19 | `0x13C0000` | `0x2C0000` | 131,072 | `REPORT_4.PRT` (reserved) |
| 19 | `0x13E0000` | `0x2E0000` | 131,072 | `REPORT_5.PRT` (reserved) |
| 20 | `0x1400000` | `0x200000` | 131,072 | `REPORT_6.PRT` (reserved) |
| 20 | `0x1420000` | `0x220000` | 131,072 | `REPORT_7.PRT` (reserved) |

`t3common.mem` uses the same space as `vit2.sps` and `utility.sps`.

## What the files are for

The names, the content and the texts inside the files give a good idea of their purpose. These are likely explanations, not official ones.

| Files | Purpose |
| --- | --- |
| `boot.dwn` | Start-up program. Begins with the start table of a Motorola 68000-type processor, which fits the [MC68332 in the Tech2](/content/tech2/tech2_kit/tech2_components.html). |
| `opsys.dwn`, `api.dwn`, `opschk.dwn` | Operating system, functions for other programs, and a check of the operating system |
| `vci_init.dwn` | Starts the VCI module. Contains the text `TECH 2 VCI INIT`. |
| `candiapp.blk` | Software for the CANdi module |
| `sps.dwn` | Service Programming System, for programming control units |
| `info.inf` | Name of the software, for example `SAAB Automobile AB` |
| `t1apps.dwn`, `t3apps.dwn`, `scens.dwn`, `scrcode*.ext` | Diagnostic programs |
| `ecu.ext`, `vinproc.ext`, `datadisp.ext`, `datastrm.ext`, `cpid.ext`, `epid.ext` and most other `.ext` files | Tables with vehicles, control units and measured values |
| `strngs*.ext`, `strhdr*.ext`, `doc*.ext` | Texts, the index of the texts, and longer documents |
| `1252font.dwn` | Font for the screen |
| `graphics.ext`, `screens.ext` | Images and screen layouts |
| `scrdbg*.ext`, `script.ini` | Settings and information for finding errors in the programs |

## File formats

### Tables

Many `.ext` files have the same structure. They start with the number of tables, followed by 10 bytes for each table:

| Size | Meaning |
| --- | --- |
| 4 | Position of the table in this file |
| 2 | Size of one record in bytes |
| 4 | Number of records |

`cpid.ext`, for example, starts with `00 00 00 01`, `00 00 00 0E`, `00 08` and `00 00 06 C6`. It has one table that starts at `0x0E`, with 1,734 records of 8 bytes. Together that is 13,886 bytes, exactly the size of the file.

### Texts

The texts are in `strngs` files and the index is in `strhdr` files. The last two letters of the name are the language, so `strngsen.ext` contains English and `strngsde.ext` German. The first bytes of the file show the language as well.

*   Each text ends with `00`.
*   Some texts contain a control code: `03` followed by two other bytes. Its meaning is not known.
*   The first table in the index has the start of each block of 250 texts. The second table has the distance from there to each text.

The SAAB v148.000 English card has 64,778 texts.

### Font

`1252font.dwn` contains 256 characters of 16 bytes. Each byte is one row of 8 pixels. This is the letter A:

```
..###...
.#####..
##...##.
##...##.
##...##.
#######.
##...##.
##...##.
##...##.
##...##.
```

The number refers to the Windows character set. There are also cards with `1250font.dwn` (Central European) and `1251font.dwn` (Cyrillic).

### Images

`graphics.ext` starts with the position of each image. On the SAAB v148.000 card there are 17 images, each 320 by 240 pixels, the size of the Tech2 screen.

## Differences between cards

*   __Languages__: the English and German versions of SAAB v148.000 differ in only three files: `strngs`, `strhdr` and `doc`.
*   __Tech2 and Tech2Win__: the SAAB v148.000 cards for the Tech2 and Tech2Win have the same files at the same positions. Only `opsys.dwn` and the number at `0x04` in the header differ. Six other cards are completely identical in both lists.
*   __10 MB cards__: these have the same structure, but only 10 banks.
*   __Suzuki v01.240.022 and v01.262.025__: the directory lists only one file and the version in the header is 1.0. The rest of the card has a different structure that isn't described here.

## Reading a card yourself

This script for [Python](https://www.python.org/) shows the version and all files on a card. It only reads the file and doesn't change anything.

```python
import struct
import sys

data = open(sys.argv[1], "rb").read()
magic, card_id, count, version = struct.unpack(">4sIHf", data[:14])
if magic != b"T2  ":
    sys.exit("This is not a Tech2 card file")
print(f"Version {version:.3f}, {count} files")

for i in range(count):
    entry = data[24 + 38 * i : 24 + 38 * (i + 1)]
    name = entry[:14].decode("latin-1").strip(" \0")
    bank, address, size, checksum = struct.unpack(">HIIH", entry[14:26])
    start = bank * 0x100000 + address - 0x200000
    content = data[start : start + size]
    result = "OK" if sum(content) % 65536 == checksum else "differs"
    print(f"{start:#010x}  {size:>8}  {name:<14}  {result}")
```

Save it as `read_card.py`, extract the .bin file from the .zip file and run:

```sh
python3 read_card.py tech2_card_saab_v148.000_en.bin
```

The result starts like this:

```
Version 148.000, 54 files
0x00020000         8  t2cfg.dwn       OK
0x00020100     69208  screens.ext     OK
0x00039000     14504  scenlst1.ext    OK
0x00040000        32  scrcode.gbl     OK
```

`differs` doesn't have to mean that the card is damaged, see [Checksum](#checksum).

Do you know more about this format? Please [report it on GitHub]({{ site.repo }}issues) or change this page.
