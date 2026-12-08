---
title: 'Week 2 before class: Everything is a number'
teaching: 0
exercises: 20
---

::::::::::::::::::::::::::::::::::::: questions

- How can a file hold text, a picture or a number when a computer only stores 0s and 1s?
- How do I read the numbers that `xxd` shows?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Convert between decimal, binary and hex for one byte.
- Decode ASCII and UTF-8 text from its bytes.
- Explain pixels, bit depth and image metadata, and find them in a file.
- Tell a number stored as text from one stored as a little-endian binary number.

::::::::::::::::::::::::::::::::::::::::::::::::


In Week 2 you will open files with `xxd` and see screens full of numbers like `4869 2043`. This page shows where those numbers come from, so they look familiar by the time you arrive. It takes about 20 minutes. Do it before the Week 2 workshop.

Every file on a computer, whether it holds a photo, a song, an essay or a program, is stored the same way: as a long list of numbers. A file format is an agreement about what those numbers mean.

## Get the files

Start the Week 2 lab as you did in Week 1, then open the workbench:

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
cd /workspace/week02/basics
ls -l
```

You should see six small files. The biggest is under 100 bytes. No lab handy? Every output is printed on this page, so you can read along and try the commands later.

## 1. Bits, bytes and hex

A computer stores everything as **bits**: 0 or 1. Eight bits make a **byte**. One byte can hold any number from 0 (`00000000`) to 255 (`11111111`).

Long strings of 0s and 1s are hard to read, so we write bytes in **hexadecimal** (base 16). Hex has sixteen digits, `0` to `9` and then `a` to `f`. One hex digit stands for exactly four bits, so **every byte is exactly two hex digits**.

| Decimal | Binary | Hex |
|---------|--------|-----|
| 0 | 0000 0000 | 00 |
| 9 | 0000 1001 | 09 |
| 10 | 0000 1010 | 0a |
| 15 | 0000 1111 | 0f |
| 16 | 0001 0000 | 10 |
| 65 | 0100 0001 | 41 |
| 255 | 1111 1111 | ff |

To turn hex into decimal, multiply the first digit by 16 and add the second: `41` is 4 × 16 + 1 = 65. In this unit hex numbers are often written with `0x` in front, for example `0x41`.

## 2. Text is numbers

Text is stored by giving every character a number. The basic table is **ASCII**: `A` is 65 (`0x41`), `a` is 97 (`0x61`), a space is 32 (`0x20`) and the digit `0` is 48 (`0x30`). The full table is at the end of this page.

```bash
xxd hello.txt
```

```
00000000: 4869 2043 5942 3330 370a 6361 66c3 a90a  Hi CYB307.caf...
```

How to read an `xxd` line:

- **Left:** the offset, meaning how far into the file this row starts, in hex.
- **Middle:** the bytes in hex. `xxd` groups them in pairs to make them easier to read, but each two-digit number is one byte: `48`, `69`, `20`, `43`...
- **Right:** the same bytes shown as characters. A dot means the byte is not a printable character.

So `48` is `H`, `69` is `i` and `20` is the space. The byte `0a` is the **newline**, the invisible "end of line" character. Windows text files put `0d` in front of it.

ASCII has no `é`. Modern text uses **UTF-8**, which keeps ASCII exactly as it is and uses two to four bytes for every other character, from `é` to `你` to an emoji.

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Using the table at the end of this page, decode bytes 3 to 9 of `hello.txt` (`43` to `37`) back into characters. How many bytes does the word `café` take, and which bytes are the `é`?

:::::::::::::::: solution

`43` = C, `59` = Y, `42` = B, `33` = 3, `30` = 0, `37` = 7: the text "CYB307".

`café` takes five bytes: one each for c, a and f, then two (`c3` and `a9`) for the `é`. The `xxd` text column shows those two bytes as dots, because neither is a printable ASCII character on its own.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## 3. Pictures are numbers

A picture is a grid of tiny squares called **pixels**. The computer stores one number for each pixel, row by row from the top left. The number of bits per pixel is the **bit depth**:

| Bit depth | Colours per pixel | Typical use |
|-----------|-------------------|-------------|
| 1 bit | 2 (black or white) | fax, simple icons |
| 8 bits | 256 | grey-scale photos, GIFs |
| 24 bits | 16.7 million (8 bits each for red, green, blue) | ordinary photos |

The pixels alone are not enough. To draw them, a program also needs the width, the height and the bit depth. That information is called **metadata**, and it is stored in a **header** at the start of the file.

`hi.pbm` is a very simple image format: a short text header, then 1 bit per pixel (1 = black). Look at the header first:

```bash
xxd -l 8 hi.pbm
```

```
00000000: 5034 0a31 3620 390a                      P4.16 9.
```

`P4` names the format (a 1-bit image), then the width is 16 and the height is 9. Now skip those 8 header bytes and show the rest as bits, two bytes (16 pixels) per row:

```bash
xxd -b -c 2 -s 8 hi.pbm
```

```
00000008: 00000000 00000000  ..
0000000a: 00100010 01110000  "p
0000000c: 00100010 00100000  "
0000000e: 00100010 00100000  "
00000010: 00111110 00100000  >
00000012: 00100010 00100000  "
00000014: 00100010 00100000  "
00000016: 00100010 01110000  "p
00000018: 00000000 00000000  ..
```

::::::::::::::::::::::::::::::::::::: challenge

## Q2

Look at the 1s in the bit rows above (lean back from the screen if it helps). What does the picture show? Which numbers in the header told a program how to cut this run of bits into rows?

:::::::::::::::: solution

The 1s spell **HI**. Here are the same rows with every 1 drawn as a dark square:

![The bit rows of hi.pbm with each 1 shaded, showing the letters H and I](fig/hi-pbm-bits.png)

The header said the width is 16 and the height is 9. With 1 bit per pixel, 16 pixels fill exactly 2 bytes, so a program reads the bits 2 bytes at a time, row after row, 9 times. Give it the wrong width and the same bits come out as a scrambled picture.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


`colours.ppm` uses 24 bits per pixel: one byte each for red, green and blue, from `00` (none) to `ff` (full). Its header is `P6`, the width, the height and the largest value (255).

```bash
xxd colours.ppm
```

```
00000000: 5036 0a32 2032 0a32 3535 0aff 0000 00ff  P6.2 2.255......
00000010: 0000 00ff ffff ff                        .......
```

::::::::::::::::::::::::::::::::::::: challenge

## Q3

The header ends at the `0a` after `255`. Split the 12 bytes after it into four groups of three (red, green, blue). What colour is each of the four pixels?

:::::::::::::::: solution

The four pixels are `ff 00 00` (red), `00 ff 00` (green), `00 00 ff` (blue) and `ff ff ff` (white, all three colours at full strength):

![The four pixels of colours.ppm drawn large: red and green on the top row, blue and white on the bottom row, each labelled with its three bytes](fig/colours-ppm.png)

The width of 2 in the header puts red and green on the top row and blue and white on the bottom.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Real photos are rarely stored this plainly. `hi.png` holds exactly the same "HI" picture, but PNG **compresses** the pixels to save space:

```bash
xxd hi.png | head -n 3
```

```
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
00000010: 0000 0010 0000 0009 0802 0000 00b4 483b  ..............H;
00000020: 6500 0000 2849 4441 5478 da63 f84f 2260  e...(IDATx.c.O"`
```

::::::::::::::::::::::::::::::::::::: challenge

## Q4

You can still find the metadata: the width and height are in the second row, stored as four-byte numbers (`0000 0010` and `0000 0009`). What are they in decimal? Why can't you see the "HI" pattern anywhere in this file?

:::::::::::::::: solution

`0x10` = 16 and `0x09` = 9: the same 16 x 9 as `hi.pbm`. PNG stores the pixel data compressed (it starts after the `IDAT` marker), so the bytes no longer line up with the pixels. Compressed data looks random, and in Week 2 you will measure that "randomness" as entropy.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## 4. One number, two ways

The number one thousand can be stored as **text**, one ASCII character per digit, or as a **binary number**.

```bash
xxd number.txt
xxd number.bin
```

```
00000000: 3130 3030 0a                             1000.
00000000: e803                                     ..
```

As text it takes five bytes: `31 30 30 30` are the characters `1 0 0 0`, then a newline. As a binary number, 1000 is `0x03e8`, which fits in two bytes. But the file holds `e8 03`, with the **lowest byte first**. This order is called **little-endian**, and Intel and AMD processors use it. Programs and file headers store their numbers this way, which is why a header can look like nonsense until you know the rule.

::::::::::::::::::::::::::::::::::::: challenge

## Q5

Which is smaller, the text or the binary version? A file's `xxd` shows the two bytes `10 00` where a program stores a little-endian number. What is the number in hex, and in decimal?

:::::::::::::::: solution

The binary version is smaller: 2 bytes against 5 for the text.

Little-endian means the first byte is the lowest, so `10 00` is `0x0010`: 16 in decimal.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## What to bring to class

- You can read an `xxd` line: offset, bytes in hex, characters.
- Text, pictures and numbers are all bytes; the format says what they mean.
- Headers (metadata) come first and tell a program how to read the rest.

You will use all three in the first ten minutes of the workshop.

## ASCII cheat card

The printable ASCII characters, from `0x20` (space) to `0x7e` (`~`). Find the row for the first hex digit and the column for the second: `0x4` row, `8` column is `H` (`0x48`).

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | a | b | c | d | e | f |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **2** | space | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| **3** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| **4** | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| **5** | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \\ | ] | ^ | _ |
| **6** | &#96; | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| **7** | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | |

Two non-printing bytes you will meet a lot: `0a` is a newline and `00` is a zero byte (`xxd` shows both as dots).

## Further reading

- Alekya Ragipally, [How images are stored on a computer?](https://alekya3.medium.com/how-images-are-stored-in-a-computer-f364d11b4e93) (Medium, 2020): a short explanation of pixels, bit depth and image metadata.

::::::::::::::::::::::::::::::::::::: keypoints

- Every file is a list of bytes; a format is an agreement about what they mean.
- One byte is 0 to 255, written as two hex digits.
- Text stores one number per character (ASCII; UTF-8 for everything else).
- A picture stores one number per pixel, after a header that gives the width, height and bit depth.
- Programs store numbers little-endian, lowest byte first.

::::::::::::::::::::::::::::::::::::::::::::::::
