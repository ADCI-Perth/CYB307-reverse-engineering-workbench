---
title: 'Week 9: Case File 09 - Shrink-wrapped'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- How can I tell that a program is packed, when the tools say nothing about it?
- How do I unpack UPX and prove I got the original back?
- What can I do when upx refuses a file that is really UPX?
- How do I peel strings hidden in layers of base64 and XOR?
- Can I repair and unpack a UPX file whose label was filed off, with no banner to help?
- Can I find a sample's key and decode its configuration without running it?
- Can I peel a layered shell command without pasting it into a shell?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain the difference between packing and obfuscation, and why authors use them.
- Gather evidence that an ELF is packed from its size, headers, entropy and strings.
- Unpack a UPX file and verify the result with a hash.
- Compare a packed and an unpacked program in Ghidra.
- Repair damaged UPX markers by offset, using upx -t's messages as a guide.
- Decode base64 and XOR string layers with strings, FLOSS and CyberChef, in the right order.
- Find changed UPX markers by offset, repair them exactly and verify the unpack by hash.
- Recover an XOR key with FLOSS or Ghidra and decode a base64 and XOR configuration in CyberChef.
- Decode a crontab line layer by layer (base64, gzip, base64 of an XOR) to the address it fetches.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## The scanner said it was clean

Sam has the client's scanner report open.

> Their scanner opened `/var/tmp/.kworker-update`, found nothing, and passed it. It found nothing because there was nothing readable to find: the program was **shrink-wrapped**. It was packed, and the packer's label was filed off so the scanner's unpacker would not touch it. Before we unwrap the real thing, learn the wrapping on something harmless.

A **packer** squeezes a program and wraps it in a small **stub**. When the packed file runs, the stub rebuilds the real program in memory and jumps to it. On disk you see only the stub and a block of compressed bytes, so `strings`, FLOSS, capa and Ghidra all see very little. Today you will:

- spot a packed file from its size, headers, entropy and strings
- unpack UPX, the most common packer, and prove you got the original back
- see what Ghidra makes of a packed file
- repair a UPX file whose markers were damaged on purpose, so `upx -d` refuses it
- peel string layers (base64, XOR, both) with `strings`, FLOSS and CyberChef

Everything today is **static**: you read files, you do not run anything except the harmless lesson programs. Next week (Week 10) unpacks a custom packer that `upx` cannot touch, by running it under a debugger.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Start | 4 min |
| 1 | What packers do | 4 min |
| 2 | Spot a packed file | 10 min |
| 3 | Unpack UPX | 6 min |
| 4 | Packed code in Ghidra | 6 min |
| 5 | A broken label | 10 min |
| 6 | String layers | 8 min |
| 7 | Assessment 2 | 2 min |

## Part 0: Start (4 min)

Week 9 runs the workbench (about 1 GB), Ghidra (about 3 GB) and CyberChef (small), the same three as Week 6. The workbench is on an internal network with no route out. Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 9
docker exec -it week09-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week9
docker exec -it week09-workbench bash
```

Ghidra is at <http://localhost:3070> and CyberChef at <http://localhost:3071>, both on this laptop only.

Inside the workbench, make a folder for your own files, then go to the lesson files:

```bash
mkdir -p /workspace/week09-work
cd /workspace/week09/lesson
```

`/workspace/week09` is read-only: `lesson/` for this worksheet, `ctf/` for the sprint and `tools/` (`entropy.py`, already on your PATH). Anything you make goes in `/workspace/week09-work`.

The four lesson files are harmless programs written for this unit:

| File | What it is |
|------|------------|
| `notes` | a tiny to-do list program, not packed |
| `notes.upx` | the same program, packed with UPX |
| `notes-broken` | the same packed program, with its UPX markers damaged |
| `layers` | a program that hides three short notes in three different ways |

## Part 1: What packers do (4 min)

| | Packer | Obfuscation |
|---|---|---|
| What changes | the whole file is compressed or encrypted and wrapped in a stub | the code or its strings are made hard to read, but stay in the file |
| What you see on disk | a stub, a block of random-looking bytes, almost no strings | the real program, with scrambled strings or confusing code |
| How you undo it | unpack: a tool (`upx -d`), or let it unpack itself in memory and copy it out (Week 10) | decode each piece: CyberChef, FLOSS, Ghidra |

**UPX** is free, open source and honest: it writes its name into the file and can undo its own work with `upx -d`. Many legitimate programs use it to save space. Malware authors use it too, and often damage its markers so that `upx -d` (and any scanner that relies on it) refuses the file. **Custom packers** written by the malware author have no `-d` at all.

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Give two reasons a malware author packs a program, and one reason a legitimate developer might. Why does "it is packed" alone not prove a file is malicious?

:::::::::::::::: solution

Malware authors pack a program to hide its strings and code from scanners and signatures (on disk there is only a stub and a block of compressed bytes), and to slow down analysts, who can read almost nothing until it is unpacked. A freshly packed copy can also look different to a scanner from the last one. A legitimate developer might pack to make a program smaller to download or to fit on a small device, or to make their code harder to copy. Because honest programs are packed too, "it is packed" is a clue that makes you look harder, not proof that a file is malicious. You decide that from what the program does once it is unpacked.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Spot a packed file (10 min)

Start with what you always do first: size and type.

```bash
ls -l notes notes.upx
file notes notes.upx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q2

How much smaller is `notes.upx`, as a percentage? `file` describes both as x86-64 ELF programs, but two things are different for `notes.upx`. Which two? Does `file` say anything about UPX?

:::::::::::::::: solution

`notes` is 14248 bytes and `notes.upx` is 5384 bytes: the packed file is about 38% of the original, so it is about 62% smaller. `file` calls `notes` dynamically linked (with an interpreter) and stripped, but calls `notes.upx` **statically linked** with **no section header**. The packed file does not need the system's shared libraries to start, because the stub does its own loading, and it has no section table at all. `file` never says UPX.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


A normal program has **sections** (`.text`, `.rodata` and the rest), which tools use to find things, and **program headers** (segments), which the kernel uses to load it. A packer only needs the second.

```bash
readelf -S notes.upx
readelf -lW notes.upx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q3

What does `readelf -S` say about `notes.upx`? In `readelf -lW`, how many `LOAD` segments are there? For the first one, compare `FileSiz` with `MemSiz`. Why does the stub need memory that is much bigger than what is in the file?

:::::::::::::::: solution

`readelf -S` prints `There are no sections in this file.` `readelf -lW` shows three program headers: two `LOAD` segments and a `GNU_STACK`. The first `LOAD` has a `FileSiz` of 0x001000 (4 KB) but a `MemSiz` of 0x004018 (about 16 KB). The file only holds the compressed program, but when it runs, the stub must write the full, decompressed program into memory. That needs much more room than the compressed bytes take on disk, so the stub asks the loader for memory that is not in the file.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**Entropy** (Week 2) measures how random the bytes are: text and code sit well below 7 bits per byte, and compressed or encrypted data sits near 8.

```bash
entropy.py notes notes.upx
entropy.py --blocks 1024 notes.upx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q4

Write down both whole-file values. With `--blocks 1024`, which part of `notes.upx` has the highest entropy: the start, the middle or the end? What is probably in that part, and what is in the first block?

:::::::::::::::: solution

`notes` has an entropy of 1.25 and `notes.upx` 7.17 bits per byte. `notes` is low partly because much of it is zero padding; the packed file is close to random. With `--blocks 1024`, the highest block is in the **middle** (offset 0x000c00, 7.59): that is the compressed program. The first block is lower (5.55) because it holds the ELF header and program headers, which have many zero bytes, before the packed data starts. The last block, with the stub's code, is lower too.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now the strings. The program's to-do list includes "Water the tomatoes".

```bash
strings notes | grep Water
strings notes.upx | grep Water
strings notes.upx | grep -i upx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q5

Where did "Water the tomatoes" go in `notes.upx`? `strings notes.upx | grep -i upx` finds two long lines and some `UPX!` lines. What do the long lines say? Why are these lines a gift to an analyst, and why would a malware author want them gone?

:::::::::::::::: solution

The text is still in the file, but compressed inside the packed data, so `strings` cannot see it: the second `grep` prints nothing. The two long lines are the UPX banner. One says `$Info: This file is packed with the UPX executable packer http://upx.sf.net $`; the other gives the UPX version and copyright (`$Id: UPX 4.24 ...`). They are a gift because they name the packer and its version, so you know which tool will unpack it (`upx -d`). A malware author wants them gone for the same reason: without them, an analyst or a scanner has to work out what the packer is.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Unpack UPX (6 min)

UPX lists, tests and unpacks its own files:

```bash
upx -l notes.upx
upx -t notes.upx
upx -d notes.upx -o /workspace/week09-work/notes.unpacked
```

Did you get the original back, byte for byte? Compare the two files and their hashes:

```bash
cmp notes /workspace/week09-work/notes.unpacked && echo identical
sha256sum notes /workspace/week09-work/notes.unpacked
```

And a packed program still works. Run both (they are harmless):

```bash
./notes
./notes.upx --count
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

What format does `upx -l` report, and what ratio? Is `notes.unpacked` identical to `notes`? Why is "same hash" the best proof that an unpack worked? Both programs print the same list: what does that tell you about where the unpacking happens?

:::::::::::::::: solution

`upx -l` reports the format `linux/amd64` and a ratio of 37.79% (14248 bytes became 5384). `cmp` prints `identical`, and `sha256sum` prints the same hash for both files. A hash covers every single byte, so the same hash means nothing at all is different: the unpack gave back the original exactly. Both programs print the same list because the unpacking happens in **memory** when the packed program starts: the stub rebuilds the real program and jumps to it. The file on disk stays packed.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Packed code in Ghidra (6 min)

Open Ghidra (<http://localhost:3070>). Make a new project `week09`, then **File → Import File** for both `/workspace/week09/lesson/notes` and `/workspace/week09/lesson/notes.upx`. Open each one, let auto-analysis run with the default options, and look at:

- **Symbol Tree → Functions**: how many functions did Ghidra find?
- **Window → Memory Map**: what are the blocks called?
- the decompiled entry point (**Symbol Tree → Functions → entry**)

::::::::::::::::::::::::::::::::::::: challenge

## Q7

Fill in for both files: number of functions, and the names of the memory blocks (for `notes`, just give three). Ghidra found about a quarter as many functions in `notes.upx`. Where are the real program's functions?

:::::::::::::::: solution

| | Functions | Memory blocks |
|---|---|---|
| `notes` | 21 | named after the sections, for example `.text`, `.rodata`, `.data` |
| `notes.upx` | 6 | `segment_0`, `segment_1` (and an `unallocated_0` block) |

Ghidra uses the section names when there are sections; with none, it names blocks after the program headers. The real program's functions are inside the compressed bytes. Ghidra sees them as data, not code, so it cannot find them. A handful of functions is a clue, not proof on its own: a tiny or stripped program also has few.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q8

Look at `entry` in `notes.upx`. Does it look like a to-do list program? What would you have to do before Ghidra can show you the real `main`? Name the two ways from Part 1.

:::::::::::::::: solution

No. `entry` in `notes.upx` is the stub: short, odd code with jumps and calls into the decompression routine, no to-do text, and no `printf` or `puts`. Before Ghidra can show the real `main`, the program has to be unpacked, and you open the unpacked file. The two ways from Part 1: use a tool that knows the packer (`upx -d`), or let the program unpack itself in memory and copy the result out (Week 10).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: A broken label (10 min)

`notes-broken` is `notes.upx` with its four `UPX!` markers changed. It still runs:

```bash
./notes-broken --count
upx -t notes-broken
strings notes-broken | grep -i upx
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

What does `upx -t` say? Yet the program runs, and the `$Info` banner says UPX. What does that combination tell you about what was done to this file, and why?

:::::::::::::::: solution

`upx -t` says `NotPackedException: not packed by UPX`. Yet the program runs, and the `$Info` banner says it was packed with UPX. So it **is** a UPX file, but someone changed the markers on purpose. The stub does not need them to unpack the program, but `upx` does, so it refuses the file. Any scanner that unpacks UPX with `upx -d` before looking would also give up and see only packed bytes. That is why an author does it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Find where the markers should be in a good file, then look at the same places in the broken one. `grep -abo` prints the byte **offset** of each match; `xxd -s` dumps from an offset.

```bash
grep -abo 'UPX!' notes.upx
xxd -s 236 -l 16 notes-broken
xxd -s 5336 notes-broken
grep -abo 'BAD!' notes-broken
```

![Where the four UPX! markers sit in a UPX-packed ELF, and which ones upx -t checks. The program runs whatever the markers say; only upx refuses it.](fig/upx-layout.png){alt='Title: Inside a UPX-packed file. notes.upx, 5384 bytes; four UPX! markers, upx -t checks three of them, the last one first. A horizontal bar, not to scale, shows the file from offset 0 to 5384 in four parts: the ELF header plus 3 program headers (offsets 0 to 232); l_info; the longest part, the packed program and unpacking code (random-looking bytes, entropy above 7); and the pack header (the last 50 bytes). Red arrows mark four markers, each with a label: UPX! at 236, upx -t says l_info corrupted (checked second); UPX! at 2946, inside the packed part, not checked by upx -t (restore it anyway); UPX! at 5340, upx -t says compressed data violation (checked third); UPX! at 5348, upx -t says not packed by UPX (checked first). A red box at the bottom says: the program runs whatever the markers say: only upx refuses it. Repair in the order upx complains (5348, then 236, then 5340), then put all four back before upx -d, and prove the result with a hash.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q10

List the four offsets from `notes.upx`. What is at those offsets in `notes-broken`? The first marker is always at offset 236 in these files: ELF header (64 bytes) plus three program headers (56 bytes each) plus 4 bytes. Check that sum. Where are the other three, compared with the end of the file (5384 bytes)?

:::::::::::::::: solution

The four offsets in `notes.upx` are 236, 2946, 5340 and 5348. In `notes-broken`, all four hold `BAD!` instead of `UPX!`. The sum: 64 + (3 × 56) = 232, plus 4 = 236. The first marker sits 4 bytes into the l_info block, which starts straight after the program headers. 5340 and 5348 are 44 and 36 bytes before the end of the 5384-byte file: both are in the last 50 bytes. 2946 is near the middle, inside the compressed data.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


UPX checks its markers one at a time, so you can repair them one at a time and watch its complaint change. Each `python3` line copies the file with four bytes replaced at one offset:

```bash
python3 -c "d=open('notes-broken','rb').read(); open('/workspace/week09-work/step1','wb').write(d[:5348]+b'UPX!'+d[5352:])"
upx -t /workspace/week09-work/step1
python3 -c "d=open('/workspace/week09-work/step1','rb').read(); open('/workspace/week09-work/step2','wb').write(d[:236]+b'UPX!'+d[240:])"
upx -t /workspace/week09-work/step2
python3 -c "d=open('/workspace/week09-work/step2','rb').read(); open('/workspace/week09-work/step3','wb').write(d[:5340]+b'UPX!'+d[5344:])"
upx -t /workspace/week09-work/step3
```

::::::::::::::::::::::::::::::::::::: challenge

## Q11

Fill in the table: after each step, what does `upx -t` say?

:::::::::::::::: solution

| After fixing | `upx -t` says |
|---|---|
| nothing | `NotPackedException: not packed by UPX` |
| the marker at 5348 (the pack header, near the end) | `CantUnpackException: l_info corrupted` |
| also the one at 236 (after the program headers) | `Exception: compressed data violation` |
| also the one at 5340 | `testing /workspace/week09-work/step3 [OK]` |

Each message names the next check that fails, so the complaint changes as you go: UPX checks the pack header first, then l_info, then the marker near the end.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


| After fixing | `upx -t` says |
|---|---|
| nothing | |
| the marker at 5348 (the pack header, near the end) | |
| also the one at 236 (after the program headers) | |
| also the one at 5340 | |

The second marker (2946) is not checked by `upx -t`. Put it back anyway: a good repair restores the file exactly as the packer wrote it, so nothing you did can be blamed for what comes out:

```bash
python3 -c "d=open('notes-broken','rb').read(); open('/workspace/week09-work/notes-fixed','wb').write(d.replace(b'BAD!', b'UPX!'))"
upx -d /workspace/week09-work/notes-fixed -o /workspace/week09-work/notes-fixed.unpacked
cmp notes /workspace/week09-work/notes-fixed.unpacked && echo identical
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

Is the repaired and unpacked file identical to `notes`? In the sprint, the banner lines are blanked as well, and the markers are changed to something other than `BAD!`. Without `grep -i upx` and without knowing the new text, how would you find the markers? (Hint: offsets.)

:::::::::::::::: solution

Yes: `cmp` prints `identical`, so the repaired and unpacked file is byte for byte the same as `notes`. To find the markers without the banner or the replacement text: the first one is always at offset 236 in these files (straight after the ELF header and three program headers), so dump 4 bytes there with `xxd -s 236 -l 4`. Whatever is there is the new text. Then search the whole file for the same 4 characters with `grep -abo`, and check the hits fit the layout of a good UPX file: one in the middle and two in the last 50 bytes.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: String layers (8 min)

Packing hides a whole program. Malware also hides single strings, such as server names and keys, in **layers** of encoding and simple encryption. `layers` hides three notes three ways. It is not stripped, so its names show.

```bash
./layers
nm layers | grep -E 'note_|reveal'
strings -n 12 layers | grep -E '^[A-Za-z0-9+/]+=*$'
```

The `grep` keeps lines made only of the base64 alphabet. Base64 is an **encoding**, not encryption: anyone can reverse it. Decode the first line here:

```bash
strings -n 12 layers | grep -E '^[A-Za-z0-9+/]+=*$' | head -n 1 | base64 -d; echo
```

::::::::::::::::::::::::::::::::::::: challenge

## Q13

What does the first note say? Which symbol in `nm` holds it?

:::::::::::::::: solution

The first note is the sentence you decoded with `base64 -d`. It is stored in the symbol `note_b64`, which `nm` lists as read-only data. The program never decodes it: it is plain base64 sitting in the file, so `strings` and one decode were enough.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


The second note is XOR'd with one byte and decoded by the program itself at run time (function `reveal`), so `strings` cannot see it but FLOSS (Week 6) can: FLOSS emulates the decoding code.

```bash
floss -q --only decoded stack tight -- layers
```

::::::::::::::::::::::::::::::::::::: challenge

## Q14

What is the second note? In Ghidra, open `layers`, find `reveal` and read the decompiled loop: which byte is the XOR key? Check your answer with `./layers "the line you found"`.

:::::::::::::::: solution

The second note is the sentence FLOSS printed. In Ghidra, `reveal` has a loop that XORs each byte of `note_x` with the same constant; that constant is the key. Look for the `^` in the decompiled loop, or the `XOR` instruction in the listing, and read the byte (in ASCII it is a capital letter). Running `./layers` with the sentence in quotes prints `Yes: that is the hidden line.`, which proves you have it exactly.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


The third note is base64 of an XOR with a repeating key, and this program never decodes it: it only hands it on to a "stage two" (look at `main` in Ghidra: what goes into `next_stage`?). FLOSS only finds strings the program decodes itself, so it is up to you.

In CyberChef (<http://localhost:3071>), paste the **second** base64 line into **Input**, then drag these into the **Recipe** in this order:

1. **From Base64**
2. **XOR**: put the key in the **Key** box and set the box's format to **UTF8**

::::::::::::::::::::::::::::::::::::: challenge

## Q15

What is the third note, and what is its key? Where did you find the key? Why did FLOSS not find this note, and why did the order of the two recipe steps matter?

:::::::::::::::: solution

The third note is the sentence CyberChef showed you after **From Base64** and then **XOR**. The key is a short, readable word stored in plain text in the symbol `note_key`. In Ghidra, `main` puts two things into `next_stage`: the blob and that key. So the program hands both on to a "stage two" and never decodes the note itself. FLOSS only finds strings that the program decodes (or builds) when its code runs, so it has nothing to find here. The order matters because the note was XOR'd first and base64-encoded last. You must undo the last layer first: From Base64, then XOR. The other way round, you XOR base64 text and then try to decode garbage.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 7: Assessment 2 (2 min)

Your A2 sample is packed and labelled the same way as the sprint's, and its configuration is a string layer like the third note.

::::::::::::::::::::::::::::::::::::: challenge

## Q16

List, in order, the steps from Parts 2, 5 and 6 you will use on your A2 sample before you start reading its code. What must you record in your custody log when you make the repaired and unpacked copies, and why?

:::::::::::::::: solution

In order:

1. `ls -l`, `file`, `readelf -S` and `readelf -l`: small, static, no sections, `MemSiz` much bigger than `FileSiz`.
2. `entropy.py` and `entropy.py --blocks`: high overall, highest where the packed data is.
3. `strings`: almost nothing readable; no banner if it was blanked.
4. `upx -t`: read the error message.
5. Dump 4 bytes at offset 236 to find the new marker text, then `grep -abo` for the other three.
6. On a copy, put `UPX!` back at all four offsets; `upx -t` until it says `[OK]`.
7. `upx -d` with `-o` to your work folder, and `sha256sum` the result.
8. `strings` and FLOSS on the unpacked file; find the base64 blob and the key; CyberChef From Base64, then XOR.

In the custody log, write a line for each new file: the hash of the repaired copy and the hash of the unpacked copy, what you changed (the offsets and the bytes before and after), and the tools and versions you used. Also confirm the original's hash has not changed. This proves the original evidence was never touched, and lets anyone repeat your steps and get the same unpacked file.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**Next:** the challenge sprint, *Shrink-wrapped*. The real `kworker-update` is waiting in `/workspace/week09/ctf`.

## CTF challenge: Shrink-wrapped {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam forwards two files from the client's server.

> One line in their `/etc/crontab` runs a long base64 command every 20 minutes. And there is a file in `/var/tmp` called `.kworker-update` that their scanner passed as clean. The scanner unpacks UPX before it looks. This file says it isn't UPX. I think someone shrink-wrapped GhostBeacon and filed the label off. Put the label back, unwrap it, read its config, and tell me what that cron line fetches.

Both files are in `/workspace/week09/ctf`. Both are **training samples** written for this unit: every server name ends in `.invalid` and can never be reached. Treat them as real anyway:

- **Do not run** `kworker-update`. It is not executable on purpose. This sprint is static only.
- **Never paste** any part of `crontab.txt` into a shell. Read it, and decode it in CyberChef or Python.

Five flags. Every flag goes on the scoreboard.

### How it works

- **Flag format:** `CYB307{...}`. You get each flag from `case-check`, which turns your answer into a flag. Only the right answer gives a flag the scoreboard accepts, so a wrong flag just means "look again".
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 9 workbench. The case files are read-only in `/workspace/week09/ctf`; work on copies in `/workspace/week09-work`. Ghidra is at <http://localhost:3070> and CyberChef at <http://localhost:3071>.

```bash
docker exec -it week09-workbench bash
cd /workspace/week09/ctf
cat README.txt
case-check --help
```

Start the way the worksheet taught you: copy, hash, and log before you change anything.

```bash
cp kworker-update /workspace/week09-work/
sha256sum kworker-update /workspace/week09-work/kworker-update
```

### Part A: the label (300 points)

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the label | 100 | All four `UPX!` markers in `kworker-update` were overwritten with the same 4 characters. What are they? | `case-check marker TEXT` |
| Shrink-wrapped: unwrapped | 200 | Repair the markers and unpack it. What is the SHA-256 of the unpacked file? | `case-check unpacked HASH` |

Intel from the case team:

- "No banner this time: `strings | grep -i upx` finds nothing. Worksheet Part 5 told you where the first marker always sits."
- "Find the first one, then search the whole file for the same 4 characters."
- "`upx -t` tells you which check fails. Keep going until it says `[OK]`, and put all four back before `upx -d`."
- "Only an exact repair gives the right hash. If your hash is wrong, compare your repaired file with the original using `cmp -l`: only 12 bytes should differ (the `!` already matches)."

### Part B: what is inside (500 points)

Work on the unpacked file only.

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the key | 200 | GhostBeacon unlocks its config with an 8-character key. What is it? | `case-check key KEY` |
| Shrink-wrapped: the server | 300 | Decode the config. What is the C2 server name? | `case-check c2 NAME` |

Intel from the case team:

- "Week 6's habits work again now that it is unwrapped: FLOSS first, then Ghidra."
- "Version 3 keeps its config as one long base64 line. Base64 outside, XOR inside, like the third note in `layers`."
- "The config reads like `c2=...;path=...;camp=...`. If you see that shape, your key is right."

### Part C: the cron line (200 points)

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the delivery | 200 | What full address does the crontab line download from? | `case-check drop URL` |

Intel from the case team:

- "Only one line is not a normal system job. Read it from right to left: what does each command after a `|` do to the text?"
- "In CyberChef, each `|` becomes one recipe step. Then read what comes out: it has another layer inside, and the key is right there."
- "Copy the blob carefully: one missing character breaks base64."

### Your case notes

Write them as if Sam will paste them into the client report:

- the hashes: the file as received, your repaired copy and your unpacked copy, and which is which
- how the label was hidden, and the exact repair (offsets, bytes before and after)
- GhostBeacon v3's config: every field, and how you decoded it
- the crontab line: each layer, in order, and the address it would fetch
- the IOCs you would give the client: names, address, file paths, hashes

### Rules

- Never run `kworker-update`. Never paste the cron line into a shell.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

### Field notes

For each flag, write:

- the command or CyberChef recipe that showed it, and the line of output that proves it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain why the client's scanner passed this file, and what one change to their scanner would have caught it. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- file never says UPX. Look at the headers, the entropy and the strings together.
- No sections and MemSiz much bigger than FileSiz: room to unpack in memory.
- Same hash as the original is the best proof an unpack worked.
- Changed markers stop upx, not the program. upx -t tells you which check fails.
- Peel layers from the outside in. FLOSS only finds what the program decodes itself.
- Work on copies, hash before and after every change, and never run the sample.
- One CyberChef step per layer, outside first.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
