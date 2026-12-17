---
title: 'Week 2: Case File 02 - Evidence locker'
teaching: 5
exercises: 105
---

::::::::::::::::::::::::::::::::::::: questions

- How can I tell what a file really is when its name might lie?
- What do the headers of Linux and Windows programs tell me?
- How can I tell plain, compressed and encrypted data apart?
- Why is evidence never run or uploaded to public websites?
- Can I recover what is hidden in all three files?
- Which technique does each file need?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Identify a file's real format from its first bytes with `file` and `xxd`.
- Explain why file extensions cannot be trusted.
- Read the class, machine, type and entry point of an ELF header.
- Follow the MZ header to the PE header and read the machine type.
- Read little-endian numbers.
- Use entropy and file signatures to tell plain, compressed and encrypted data apart.
- Repair a damaged file signature so the file opens again.
- Find and extract a second file format hidden inside a first.
- Carve a filesystem out of a firmware image and find what it hides.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## A USB stick full of lies

Good work on the vaults last week. The police went back to the contractor's flat and bagged a USB stick. Sam drops the evidence bag on your desk.

> Eight files. The names look boring: an invoice, a holiday photo, some notes. But the evidence locker's scanner flagged every one of them. I need to know what each file *really* is before anyone opens anything. And nobody runs anything. Clear?

A file name, and the extension at the end of it, is only a label. Anyone can change it. The bytes inside the file are the evidence. Today you will identify files from their bytes, read the headers of Linux and Windows programs, and tell plain, compressed and encrypted data apart.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Get onto the workbench | 5 min |
| 1 | Mislabelled evidence: magic numbers | 15 min |
| 2 | Linux and Windows program headers | 15 min |
| 3 | Entropy: plain, compressed or encrypted? | 10 min |
| 4 | Handling check | 5 min |

## Part 0: Get onto the workbench (5 min)

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 run-week 2
docker exec -it week02-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week2
docker exec -it week02-workbench bash
```

Inside the workbench:

```bash
cd /workspace/week02
ls -R
```

You should see five folders: `basics` (from the pre-class page), `evidence` (today's eight files), `entropy`, `tools` and `ctf` (for the sprint). The `week02` folder is read-only, so you cannot damage the evidence by accident. Anything you make goes in `/workspace`.

::::::::::::::::::::::::::::::::::::: challenge

## Q1

List the eight file names in `evidence`. Just from the names, what would a normal user expect each one to be?

:::::::::::::::: solution

The eight files are `invoice.pdf`, `setup.exe`, `holiday.jpg`, `notes.txt`, `report.docx`,
`driver.exe`, `IMG_0412` and `backup.png`. From the names, a user would expect a PDF invoice, a
Windows installer, a photo, a text file, a Word document, a Windows driver, a photo straight off a
phone camera (no extension), and a PNG image.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Mislabelled evidence (15 min)

Most file formats start with a fixed pattern of bytes, called a **magic number** or **file signature**. Programs check it before they trust the rest of the file. The extension plays no part.

| Format | First bytes (hex) | As text |
|--------|-------------------|---------|
| Linux program (ELF) | `7f 45 4c 46` | `.ELF` |
| Windows program (PE) | `4d 5a` | `MZ` |
| PDF document | `25 50 44 46 2d` | `%PDF-` |
| ZIP archive | `50 4b 03 04` | `PK..` |
| PNG image | `89 50 4e 47 0d 0a 1a 0a` | `.PNG....` |
| JPEG image | `ff d8 ff` | `...` |
| gzip data | `1f 8b` | `..` |

First ask `file`. It ignores the name and reads the bytes, comparing them with a large database of signatures.

```bash
cd evidence
ls -l
file *
```

Now check `file`'s work yourself. `xxd` shows a file's raw bytes: offset on the left, bytes in hex in the middle, the same bytes as text on the right (a `.` means "not printable"). `-l 16` shows only the first 16 bytes.

```bash
xxd -l 16 invoice.pdf
xxd -l 16 setup.exe
```

Run `xxd -l 16` on the other six files too, then fill in the table.

| File name | First bytes (hex) | What it really is |
|-----------|-------------------|-------------------|
| `invoice.pdf` | | |
| `setup.exe` | | |
| `holiday.jpg` | | |
| `notes.txt` | | |
| `report.docx` | | |
| `driver.exe` | | |
| `IMG_0412` | | |
| `backup.png` | | |

::::::::::::::::::::::::::::::::::::: challenge

## Q2

How many of the eight labels lie? Which lie would worry you most if a colleague double-clicked the file on a Windows laptop, and why?

:::::::::::::::: solution

| File name | First bytes (hex) | What it really is |
|-----------|-------------------|-------------------|
| `invoice.pdf` | `4d 5a` (`MZ`) | Windows program (PE, x86-64) |
| `setup.exe` | `25 50 44 46 2d` (`%PDF-`) | PDF document |
| `holiday.jpg` | `50 4b 03 04` (`PK`) | ZIP archive |
| `notes.txt` | `7f 45 4c 46` (`.ELF`) | Linux program (ELF, x86-64) |
| `report.docx` | `50 4b 03 04` (`PK`) | a real Word document (a ZIP inside) |
| `driver.exe` | `89 50 4e 47` (`.PNG`) | PNG image |
| `IMG_0412` | `ff d8 ff` | JPEG image |
| `backup.png` | `23 21` (`#!`) | shell script (plain text) |

Six labels lie. `report.docx` is honest, and `IMG_0412` has no label at all.

The most worrying is `invoice.pdf`: it is a Windows program dressed up as a document. On a Windows
laptop the extension decides what happens on a double-click, so this one would open in a PDF
reader and fail. Renamed back to `.exe`, or sent as `invoice.pdf.exe`, it would run.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


`report.docx` is the odd one. `file` says it is a Word document, but its first bytes are a ZIP signature. Look inside it:

```bash
python3 -m zipfile -l report.docx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q3

What is a `.docx` file underneath? Which file name inside it do you think told `file` that this ZIP is a Word document?

:::::::::::::::: solution

A `.docx` file is a ZIP archive of XML files. `python3 -m zipfile -l` lists
`[Content_Types].xml`, `_rels/.rels` and `word/document.xml`. `file` sees the ZIP signature, then
looks at the first entry's name (`[Content_Types].xml`) and the `word/` folder, and decides this
ZIP is a Word document.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now `backup.png`. Its first bytes match no signature in the table.

```bash
xxd -l 16 backup.png
head -n 3 backup.png
```

::::::::::::::::::::::::::::::::::::: challenge

## Q4

What is `backup.png` really? Plain text has no magic number, so how did `file` decide? (Hint: the first two characters `#!` are a signature too. Which program does this line name?)

:::::::::::::::: solution

`backup.png` is a shell script: plain text. Text formats have no fixed signature, so `file` guesses
from the content. Here the first line `#!/bin/sh` gives it away: `#!` (bytes `23 21`) tells the
operating system which program should run the script, in this case `/bin/sh`. So `#!` is a kind of
magic number too.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q5

Windows hides "known" file extensions by default. Explain how an attacker could use that, plus a renamed file like `invoice.pdf`, to trick a user.

:::::::::::::::: solution

Windows hides "known" extensions, so a program called `invoice.pdf.exe` is shown as
`invoice.pdf`. If it also has a PDF-style icon, a user sees a document and double-clicks it, and the
program runs. Turning on file name extensions in Explorer, and checking the bytes, defeats the trick.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Linux and Windows program headers (15 min)

Two of the files are programs: `notes.txt` is a Linux ELF and `invoice.pdf` is a Windows PE. Both formats start with a **header**: a fixed layout of fields that tells the operating system how to load the program. You will read both without running either.

**The ELF header.** `readelf -h` decodes it field by field.

```bash
readelf -h notes.txt
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

Write down the `Class`, `Machine`, `Type` and `Entry point address` lines. In your own words, what does the entry point tell the operating system?

:::::::::::::::: solution

```text
Class:                             ELF64
Machine:                           Advanced Micro Devices X86-64
Type:                              EXEC (Executable file)
Entry point address:               0x4...
```

It is a 64-bit program for x86-64 CPUs, and it is an executable (not a library). The entry point
is the address of the first instruction the operating system runs when it starts the program. It
is a start-up routine from the C library, which later calls `main`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**The PE header.** Windows programs carry an old MS-DOS header first, which is why they start with `MZ`. At offset `0x3c` that header holds a 4-byte number: the offset of the real Windows header.

```bash
xxd -l 64 invoice.pdf
```

![The first 64 bytes of invoice.pdf. The MZ signature starts the file; the four bytes at offset 0x3c sit in the last row, columns 13 to 16.](fig/xxd-e-lfanew.png){alt='Terminal showing xxd -l 64 invoice.pdf. The bytes 4d5a and the text MZ are boxed in yellow on the first row; the bytes 8000 0000 at the end of the 0x30 row are boxed in red and labelled as the 4 bytes at offset 0x3c, little-endian.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q7

Find the four bytes at offset `0x3c` (the last row, columns 13 to 16). Numbers in these headers are stored *little-endian*: the lowest byte comes first. What offset do they give, in hex?

:::::::::::::::: solution

The four bytes at `0x3c` are `80 00 00 00`. Read little-endian (lowest byte first) they give
`0x00000080`, so the Windows header starts at offset `0x80` (128).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Jump to that offset. This lab's file gives `0x80`; if yours gave something else, use your number.

```bash
xxd -s 0x80 -l 16 invoice.pdf
```

::::::::::::::::::::::::::::::::::::: challenge

## Q8

Which four bytes start the Windows header? The next two bytes name the CPU (machine type). Write them in the right order for little-endian. Which CPU is it? (`0x8664` = x86-64, `0x014c` = 32-bit x86, `0xaa64` = 64-bit ARM.)

:::::::::::::::: solution

The Windows header starts with `50 45 00 00`: the letters `PE` and two zero bytes. The next two
bytes are `64 86`. Written the right way round for little-endian that is `0x8664`, which means
x86-64: the same CPU as `notes.txt`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Between the two headers sits a tiny MS-DOS program called the *stub*:

```bash
strings -n 20 invoice.pdf | head -n 3
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

What does the stub print if someone runs this file under MS-DOS? Why might every Windows program still carry it?

:::::::::::::::: solution

The stub prints `This program cannot be run in DOS mode.` Every PE file keeps an MS-DOS header and
this tiny stub for backward compatibility: if the file is started under MS-DOS, the stub prints the
message and exits instead of crashing.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


`rabin2` (part of radare2) reads both formats and prints a summary in the same layout, which makes them easy to compare.

```bash
rabin2 -I notes.txt
rabin2 -I invoice.pdf
```

::::::::::::::::::::::::::::::::::::: challenge

## Q10

Compare the `bintype`, `os`, `arch` and `bits` lines. Which fields differ and which are the same? What does that tell you about the CPU each program needs?

:::::::::::::::: solution

`bintype` (`elf` or `pe`) and `os` (`linux` or `windows`) differ. `arch` (`x86`) and `bits` (`64`)
are the same. Both programs need a 64-bit x86 CPU, but each one needs its own operating system's
loader: Linux cannot run the PE, and Windows cannot run the ELF.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Entropy: plain, compressed or encrypted? (10 min)

**Entropy** measures how unpredictable a file's bytes are, from 0 bits per byte (one byte repeated) to 8 (every byte value equally likely). Text uses a small set of characters, so its entropy is low. Compressed and encrypted data look random, so theirs is close to 8.

```bash
cd /workspace/week02/entropy
python3 ../tools/entropy.py ledger.csv ledger.csv.gz ledger.enc
```

::::::::::::::::::::::::::::::::::::: challenge

## Q11

Rank the three files from lowest to highest entropy. On which of them would `strings` find anything useful, and why?

:::::::::::::::: solution

Lowest to highest: `ledger.csv` (about 5), then `ledger.csv.gz` (just under 8), then `ledger.enc`
(closest to 8). Only `ledger.csv` gives `strings` anything useful: it is readable text. The other
two look random, so any "strings" found in them are just chance.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Two files score close to 8. Entropy alone cannot tell compressed from encrypted, but the first bytes often can:

```bash
xxd -l 8 ledger.csv.gz
xxd -l 8 ledger.enc
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

Which file has a signature, and which format is it? What does the lack of any signature suggest about the other file?

:::::::::::::::: solution

`ledger.csv.gz` starts with `1f 8b`, the gzip signature: it is compressed. `ledger.enc` matches no
signature at all, which suggests encrypted (or otherwise scrambled) data rather than a known file
format.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


The compressed file opens with the right tool:

```bash
zcat ledger.csv.gz | head -n 3
```

::::::::::::::::::::::::::::::::::::: challenge

## Q13

What does the decompressed file contain? Without the key, what could you still say about `ledger.enc` in a report? (Look at its size compared with `ledger.csv`.)

:::::::::::::::: solution

It is the CSV ledger: a header line (`date,payee,amount_aud,reference`) and rows of payments. For
`ledger.enc` you can still report that it is exactly the same size as `ledger.csv`, has no
signature, has entropy close to 8, and sits next to the plain and compressed ledger. That points to
an encrypted copy of the same ledger, made with a method that does not change the length.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Handling check (5 min)

A colleague suggests: "Just drag the files into one of those free online decoder websites. Faster."

![The lab's own CyberChef at localhost:3071: (1) pick operations, (2) they stack up as a recipe, (3) paste or open data as input, (4) read the result as output. Nothing leaves your machine.](fig/cyberchef-tour.png){alt='CyberChef in a browser at localhost:3071 with four numbered red boxes: Operations list on the left, Recipe column holding From Base64, Input pane with a Base64 string, and Output pane showing the decoded sentence.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q14

Give two reasons why evidence should not be uploaded to a public website. Today's lab runs CyberChef locally at `http://localhost:3071` instead. Why is that better?

:::::::::::::::: solution

Uploading evidence to a public website can leak confidential data to a third party, can warn an
attacker who watches those sites that their file has been found, and breaks the chain of custody
(you can no longer say who has had the file). A local CyberChef does the same work, but the
evidence never leaves your laptop.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**Unit rule:** never run a file from an evidence folder. Identify it first, from its bytes.

## Ready for the sprint?

The sprint files are in `/workspace/week02/ctf`. You will need:

- the signature table from Part 1 (one file has lost its signature)
- `binwalk FILE`, which scans a file for signatures at *every* offset, not just the start
- `dd`, to cut bytes out of a file from a given offset: `dd if=IN of=/workspace/OUT bs=1 skip=OFFSET`
- CyberChef at `http://localhost:3071` (try its **Render Image** and **From Base64** operations)

## CTF challenge: Evidence Locker {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Solo or pairs**

### The brief

Sam again. "The lab cleared the eight files. Now the hard ones: three items the contractor clearly *wanted* hidden. Get me what is inside them."

Three files, three flags. Every flag you recover goes on the scoreboard.

### How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). Use any team name you like (keep it clean). The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 2 workbench, in `/workspace/week02/ctf`, plus CyberChef at `http://localhost:3071`. Save anything you make in `/workspace`: on your laptop it appears in the repository's `workspace` folder.

```bash
docker exec -it week02-workbench bash
cd /workspace/week02/ctf
ls -l
```

### The files

| File | Points | Intel from the case team |
|------|--------|--------------------------|
| `evidence_photo.png` | 100 | "Our viewer refuses to open it. Says it is not an image." |
| `brochure.pdf` | 200 | "Opens fine as a PDF. Strangely large for one page, though." |
| `router_fw.bin` | 300 | "Firmware for the contractor's home router. He said he 'left himself a way back in'." |

There are no hints on this sheet. Everything you need was in today's lecture and worksheet.

### Rules of engagement

1. Work only on the three Week 2 files, inside your own lab. Never run them.
2. Any method counts: hex editing, carving, scripting, CyberChef. If it works, write down how.
3. Do not attack the scoreboard and do not share flags. Helping someone understand a technique is fine; handing them a flag is not.

### Your evidence log

::::::::::::::::::::::::::::::::::::: challenge

## Photo flag

and the bytes you changed:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Brochure flag

and the two formats the file contains:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Firmware flag

Firmware flag:

::::::::::::::::::::::::::::::::::::::::::::::::


### Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you got into the firmware: which offsets you found and how, what you carved out, and what the "way back in" was. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Firmware field note

Firmware field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- An extension is a label; the first bytes (the magic number) are evidence.
- `file` and `xxd` read a file's bytes and ignore its name.
- Plain text has no magic number, and Office documents are ZIP archives underneath.
- ELF and PE headers say which operating system and CPU a program needs.
- x86 stores numbers little-endian, lowest byte first.
- Compressed and encrypted data both have entropy near 8; only compressed data usually has a signature.
- `file` reads only the start of a file; `binwalk` searches every offset.
- `dd` cuts bytes out of a file from a given offset.
- Write down offsets and steps, not just the flag.
- Never share flags; helping someone understand a technique is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
