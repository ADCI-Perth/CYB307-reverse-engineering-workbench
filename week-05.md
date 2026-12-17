---
title: 'Week 5: Case File 05 - Cheat codes'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- What shapes does a compiler give loops, switches, structs and strings?
- How does obfuscation try to hide them, and can tools undo it?
- How do I change what a program does by editing its bytes, safely and provably?
- Can I make a rigged program behave the way I want by changing a few bytes?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Recognise a loop, a jump table, struct offsets and a string loop in -O0 and -O2 code.
- Explain stack strings, junk code and opaque predicates.
- Patch a copy of a program with Radare2 and with Ghidra, choosing bytes that fit.
- Prove a patch with cmp -l or radiff2 and by running the copy.
- Explain when reverse engineering is allowed under ss47D and 47F of the Copyright Act.
- Find and patch the checks in a game, including an anti-debugging check.
- Match stripped, optimised functions to their source.
- Decode an encoded string table in a malware mimic.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## The rigged game

Sam drops a folder on the desk.

> The contractor wrote a little game for the office, Courier 307. His last notes only show up for a winner, and he made sure nobody wins. We are not going to play fair. Today you learn to recognise what a compiler does to loops, switches, structs and strings, how to see through code that has been made hard to read on purpose, and how to change a program's bytes. Then you rig his game back.

Last week you watched code run. This week you read it in **patterns**: once you know the shape a compiler gives a loop or a `switch`, you can spot it in any program. Then you **patch**: change a few bytes in a copy of a program so it does what you want.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Get onto the workbench | 5 min |
| 1 | Loops, at -O0 and -O2 | 7 min |
| 2 | A switch becomes a jump table | 7 min |
| 3 | Structs are offsets | 7 min |
| 4 | Strings are loops over bytes | 4 min |
| 5 | Obfuscation: code made hard to read | 6 min |
| 6 | Your first patch, in r2 and in Ghidra | 10 min |
| 7 | When is this allowed? | 4 min |

## Part 0: Get onto the workbench (5 min)

Week 5 runs the workbench and Ghidra together (about 4 GB of memory). Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 5
docker exec -it week05-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week5
docker exec -it week05-workbench bash
```

Inside the workbench, make a folder for your own files, read today's practice program, and run it:

```bash
mkdir -p /workspace/week05-work
cd /workspace/week05-work
cat /workspace/week05/lesson/patterns.c
re-run /workspace/week05/lesson/patterns
```

`patterns` is built from `patterns.c` at `-O0` (no optimisation) and not stripped, so every function keeps its name. `patterns-O2` is the same source built with `-O2`.

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Write down the five lines `patterns` prints. Which function prints the last line, and can you find that text anywhere in `patterns.c` as a normal string?

:::::::::::::::: solution

```text
sum_scores = 480
rank_name(3) = captain
player analyst: lives 2, level 2, score 100
HELLO COURIER
MEET AT DOCK 7
```

The last line comes from `shout_obf`. The text is not in `patterns.c` as a string: the source writes it one character at a time (`m[0] = 'm'; m[1] = 'e'; ...`), which is the point of Part 5.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Loops, at -O0 and -O2 (7 min)

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=sum_scores /workspace/week05/lesson/patterns
```

A `for` loop at `-O0` has a fixed shape: set the counter, **jump down** to the test, do the body, add 1 to the counter, test, and **jump back up** while the test holds.

::::::::::::::::::::::::::::::::::::: challenge

## Q2

Which stack slot holds `i`, and which holds `total`? Which instruction jumps back to the top of the loop, and what does the `cmp` just before it compare?

:::::::::::::::: solution

`i` is at `[rbp-0x8]` (it starts at 0 and `add DWORD PTR [rbp-0x8],0x1` adds 1 each time round). `total` is at `[rbp-0x4]` (the body does `add DWORD PTR [rbp-0x4],eax`, and it is returned at the end). `jl 401151` jumps back to the top of the body. The `cmp eax,DWORD PTR [rbp-0x1c]` before it compares `i` with `n`, the second argument (copied from `esi` into `[rbp-0x1c]`), so the loop runs while `i < n`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now the optimised build of the same function:

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=sum_scores /workspace/week05/lesson/patterns-O2
```

::::::::::::::::::::::::::::::::::::: challenge

## Q3

The `-O2` loop has no counter `i` and never touches `rbp`. What does it walk through instead (look at `add rdi,0x4` and `lea rdx,[rdi+rsi*4]`), and how does it know when to stop?

:::::::::::::::: solution

It walks a **pointer** through the array. `rdi` starts at `scores[0]` and moves on 4 bytes (one `int`) each time with `add rdi,0x4`. Before the loop, `lea rdx,[rdi+rsi*4]` works out the address just past the last element. The loop stops when `rdi` reaches `rdx` (`cmp rdi,rdx; jne`). Everything lives in registers, so there is no frame and no stack slot for `i` or `total`: `eax` holds the running total. The first `test esi,esi; jle` handles `n <= 0` by returning 0.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: A switch becomes a jump table (7 min)

`rank_name` is a `switch` with six cases. With that many cases the compiler builds a **jump table**: a list of addresses in memory, one per case, and a single indirect `jmp`.

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=rank_name /workspace/week05/lesson/patterns
```

Find the three key lines: the `cmp` with `0x5`, the `ja` after it, and `mov rax,QWORD PTR [rax*8+0x402040]` followed by `jmp rax`. The table itself starts at `0x402040`. Read it with the debugger (`x/6a` prints six addresses and the label of each):

```bash
re-debug /workspace/week05/lesson/patterns -batch -ex 'gef config context.enable 0' -ex 'x/6a 0x402040'
```

![rank_name's jump table, with the real addresses from patterns. One bounds check, then the rank picks one of six addresses from the table at 0x402040, and an indirect jmp goes to that case.](fig/jump-table.png){alt='Three columns. Left: rank_name&#39;s code, cmp with 5, ja to the default case, mov rax from the table at rax times 8 plus 0x402040, jmp rax. Middle: six table rows from 0x402040 to 0x402068, each pointing to rank_name plus 26, 33, 40, 47, 54 and 61; row 3 is highlighted. Right: six cases, each loading one string address: cadet, pilot, courier, captain (highlighted), commander, admiral.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q4

What does `cmp DWORD PTR [rbp-0x4],0x5` followed by `ja` protect against? What happens to `rank_name(9)` or `rank_name(-1)`? (`ja` compares as unsigned, so think about what -1 looks like.)

:::::::::::::::: solution

It stops the program from reading past the end of the table. Only 0 to 5 have entries; any larger number jumps (`ja`) to the `default` case and returns "unknown". `ja` is an **unsigned** comparison, and -1 as an unsigned number is huge, so negative numbers fail the test too. One compare covers both ends. Without it, `rank_name(9)` would read an "address" from whatever bytes follow the table and jump there.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q5

Entry 3 of the table points to `rank_name+47`. Find that address in the `objdump` listing: which address does the code there put in `eax`? Read it as a string by adding `-ex 'x/s ADDRESS'` to the `re-debug` line. Does it match what `patterns` printed for `rank_name(3)`?

:::::::::::::::: solution

At `rank_name+47` the code is `mov eax,0x40201c`, then a jump to the end of the function. `x/s 0x40201c` prints `"captain"`, which is what `patterns` printed for `rank_name(3)`. Each case just loads the address of its string into `eax` (the return value) and jumps to the shared exit.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Structs are offsets (7 min)

`struct player` holds a 16-byte `name`, then three `int`s: `lives`, `level` and `score`. Through a pointer, every field is just **the pointer plus a fixed offset**.

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=level_up /workspace/week05/lesson/patterns
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

Which offsets does `level_up` read and write, and which fields are they? Why does `lives` sit at offset `0x10`?

:::::::::::::::: solution

`level_up` reads and writes `[rax+0x14]` (`level`) and `[rax+0x18]` (`score`); `rax` holds the pointer `p`. `lives` is at `0x10` because `name` takes the first 16 bytes (offsets `0x00` to `0x0f`), and `0x10` is 16. Each `int` is 4 bytes, so `level` is at `0x14` and `score` at `0x18`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now open Ghidra at <http://localhost:3070>. **File → Import File**, choose `/workspace/week05/lesson/patterns`, open it and let it analyse with the defaults. In the **Symbol Tree**, open **Functions** and click `hit`. The decompiler shows lines like `*(int *)(param_1 + 0x10)`.

In the **Decompile** window, right-click `param_1` and choose **Auto Create Structure**. Then click `level_up` too.

::::::::::::::::::::::::::::::::::::: challenge

## Q7

How did the decompiled C of `hit` change after Auto Create Structure? Why is a named struct (in Ghidra you can rename the fields to `lives`, `level`, `score`) worth the minute it takes?

:::::::::::::::: solution

Before, every field access was pointer arithmetic with a cast, like `*(int *)(param_1 + 0x10) = *(int *)(param_1 + 0x10) + -1`. After Auto Create Structure, `param_1` becomes a pointer to a new structure, and the same line reads as a field access (`param_1->field..._0x10 = ...`). Once you rename the fields `lives`, `level` and `score`, `hit` reads almost like the source, and so does every other function that uses the same struct. In a big program, one struct definition can make hundreds of lines readable at once.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Strings are loops over bytes (4 min)

A C string is bytes ending in a zero byte. Code that walks one reads a byte, tests it, and moves on.

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=shout /workspace/week05/lesson/patterns
```

::::::::::::::::::::::::::::::::::::: challenge

## Q8

`shout` compares each byte with `0x60` and `0x7a`, and the loop ends after `test al,al`. What are `0x60` and `0x7a` as characters, why does subtracting 32 make a letter upper case, and what does `test al,al` look for?

:::::::::::::::: solution

`0x60` is the backtick, the character just before `a` (`0x61`), and `0x7a` is `z`. So the two tests mean "if the byte is between `a` and `z`". In ASCII each upper case letter is exactly 32 (`0x20`) below its lower case letter (`a` is `0x61`, `A` is `0x41`), so subtracting 32 turns `a` to `z` into `A` to `Z`. `test al,al` checks for the zero byte at the end of the string: when the byte is 0 the loop stops.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: Obfuscation: code made hard to read (6 min)

`shout_obf` does the same job as printing a message with `shout`, but it was written the way malware hides its text: the message is never stored as a string, and the code is padded with instructions that do nothing useful.

```bash
strings -n 6 /workspace/week05/lesson/patterns
objdump -d -M intel --disassemble=shout_obf /workspace/week05/lesson/patterns
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

`strings` shows the rank names but not the message `shout_obf` prints. Look at the run of `mov BYTE PTR [rbp-0x10],0x6d`, `mov BYTE PTR [rbp-0xf],0x65` ... lines. What are they doing, and why can `strings` not see the result? (`0x6d` is `m`.)

:::::::::::::::: solution

They build the message on the stack one byte at a time: `0x6d` is `m`, `0x65` is `e`, `0x65` is `e`, `0x74` is `t`, then a space, `a`, `t`, and so on, ending with a 0 byte. The finished string `meet at dock 7` only exists in memory while the function runs. In the file it is scattered through the *instructions* as single bytes, each one between other bytes of code, so `strings` (which looks for runs of printable bytes) never sees it. Malware uses this trick to hide names and addresses from quick scans.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q10

Find the **junk**: instructions that change a value and then change it back (look for `xor eax,edx` on a value with itself, and `add eax,0x5` followed by `sub eax,0x5`). Then find the **opaque predicate**: a test whose answer never changes (`imul edx,eax`, then `and edx,0x3` and `cmp eax,0x2`). It squares `x` and checks whether the result is 2 more than a multiple of 4. Why is that never true?

:::::::::::::::: solution

Junk: the value at `[rbp-0x14]` (starts as 307) is loaded twice and `xor`ed with itself, which always gives 0. Later it gets `add eax,0x5` and then `sub eax,0x5`, which puts it straight back. None of it affects the message. Opaque predicate: `imul edx,eax` squares `x` (11), the shifts and `and edx,0x3` work out the remainder after dividing by 4, and `cmp eax,0x2` tests whether that remainder is 2. A square number is always 0 or 1 more than a multiple of 4 (even numbers squared give 0, odd numbers squared give 1), so the test is never true and the `m[0] = 'X'` branch never runs. It is there to make the code look like it has a real decision in it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


In Ghidra, click `shout_obf` in the Symbol Tree.

::::::::::::::::::::::::::::::::::::: challenge

## Q11

What does Ghidra's decompiler show for `shout_obf`? What happened to the junk and to the branch that could never run? What does that tell you about tools versus obfuscation?

:::::::::::::::: solution

Ghidra shows almost nothing: a single `builtin_strncpy(local_18,"meet at dock 7",0xf)`, then `shout` and `puts`. A comment at the top says it removed an unreachable block. The decompiler worked out that the junk had no effect and that the branch could never run, so it threw both away and put the stack bytes back together into a string. Simple obfuscation slows down a person reading assembly, but a good tool can undo it. Real malware uses stronger tricks, and analysts check the assembly when the decompiler's answer looks too neat.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: Your first patch, in r2 and in Ghidra (10 min)

`door` asks for a PIN. The program keeps only a hash of the PIN, so the PIN cannot be read out of it. You will not find the PIN: you will change the door. **Always patch a copy, never the original.**

Radare2 (`r2`) is a command-line reverse engineering tool, like a terminal Ghidra. Ignore the `WARN` and `INFO` lines it prints first.

```bash
cp /workspace/week05/lesson/door door-open
r2 -q -A -c 'afl' door-open
r2 -q -A -c 'pdf @ main' door-open
```

`afl` lists the functions; `pdf @ main` prints `main` with each instruction's address and **bytes**. Find the call to `sym.check_pin`, the `test eax,eax` after it, and the conditional jump after that.

::::::::::::::::::::::::::::::::::::: challenge

## Q12

Which instruction decides between ACCESS GRANTED and ACCESS DENIED? Give its address and its bytes. Which byte is the opcode, and what is the other byte?

:::::::::::::::: solution

The `je 0x40124f` at `0x40123c`, bytes `74 11`. After `call sym.check_pin`, `test eax,eax` sets the flags, and `je` jumps to ACCESS DENIED when `check_pin` returned 0. `74` is the opcode (`je` with a short, one-byte distance) and `11` is the distance: jump 0x11 bytes forward from the end of this instruction (`0x40123e + 0x11 = 0x40124f`).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Every instruction has a length, and a patch must fit in the bytes it replaces. `rasm2` turns an instruction into bytes (the number is how far the jump goes):

```bash
rasm2 -a x86 -b 64 'jne 0x13'
rasm2 -a x86 -b 64 'jmp 0x200'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q13

`jne` over a short distance is 2 bytes, like the `je` it would replace. How long is the far `jmp`, and what would go wrong if you wrote it over the 2-byte `je`?

:::::::::::::::: solution

The far `jmp` is 5 bytes (`e9` and a 4-byte distance). Written over the 2-byte `je`, it would also overwrite the first 3 bytes of the next instruction. The processor would then read the leftover bytes as different instructions, and the program would do something random or crash. A patch has to fit exactly in the bytes it replaces (or fill the rest with `nop`, `90`).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Try the copy, patch the one byte, check what changed, and try again:

```bash
printf '1234\n' | re-run ./door-open
r2 -q -w -c 's 0x40123c; wx 75' door-open
r2 -q -c 'pd 1 @ 0x40123c' door-open
cmp -l /workspace/week05/lesson/door door-open
radiff2 /workspace/week05/lesson/door door-open
printf '1234\n' | re-run ./door-open
```

`s` seeks to an address, `wx` writes hex bytes there, and `-w` opens the file for writing.

::::::::::::::::::::::::::::::::::::: challenge

## Q14

`cmp -l` prints `4669 164 165` and `radiff2` prints `0x0000123c 74 => 75`. Explain how both describe the same change (`cmp` counts bytes from 1, in decimal, and prints the bytes in octal). Now the door opens for `1234`: would it still open for the real PIN?

:::::::::::::::: solution

`cmp -l` counts from 1, in decimal: byte 4669 is offset 4668 counting from 0, and 4668 is `0x123c`. It prints the byte values in octal: 164 is `0x74` and 165 is `0x75`. `radiff2` prints the same offset in hex with the bytes in hex. So both say: one byte at file offset `0x123c` changed from `74` (`je`) to `75` (`jne`). The door now opens for any **wrong** PIN, but the jump is flipped, not removed, so the real PIN would now be refused. To open for everything, a patch should make the jump never happen (two `nop`s, `90 90`) or always go to the GRANTED side.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**The same patch in Ghidra.** Import `/workspace/week05/lesson/door` into Ghidra and open `main`. In the **Listing** window, click the `JZ` just after the call to `check_pin`, right-click and choose **Patch Instruction**, change `JZ` to `JNZ` and press Enter. Then **File → Export Program**, format **Original File**, and save it as `/workspace/week05-work/door-ghidra`. Back in the workbench:

```bash
chmod +x door-ghidra
printf '1234\n' | re-run ./door-ghidra
```

Ghidra's export does not mark the file as a program, so `chmod +x` is needed before it runs. The sprint's `patch-check` reminds you if you forget.

## Part 7: When is this allowed? (4 min)

Everything today is in-house software written for this unit, and you patched copies of it. Outside the classroom, changing someone else's program can break a licence or the law. Australia's *Copyright Act 1968* allows some reverse engineering of computer programs, including:

- **section 47D**: to make a program work with another program (interoperability), when the information is not readily available;
- **section 47F**: to test, investigate or fix a security flaw, by or for the owner of a lawfully obtained copy.

Neither section lets you break the licence terms you agreed to for other purposes, give away a cracked copy, or cheat in an online game.

::::::::::::::::::::::::::::::::::::: challenge

## Q15

For each case, say whether it sounds allowed and which section (if any) applies: (a) a security consultant, hired by a council, patches the council's copy of a parking-meter program to test a flaw; (b) a student cracks a paid game's licence check and shares the patched file; (c) a developer studies an old file format so that their new program can open files made by a discontinued one.

:::::::::::::::: solution

(a) Sounds allowed under **s47F**: security testing, done for the owner of a lawfully obtained copy. (b) Not allowed: s47D and s47F do not cover cracking a licence check, and sharing the patched file is copying and distributing someone else's work. (c) Sounds allowed under **s47D**: studying a program to make a new program work with its files is interoperability, as long as the information is not readily available. In real work, check the licence and get permission in writing.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is **Cheat codes**: four patches to Courier 307, a matching round against the decompiler, and a field sample. Read `/workspace/week05/ctf/README.txt` first. You will need:

- `objdump` or Ghidra to find the check, and the bytes of the instruction behind it
- `rasm2` to work out new bytes that fit, and `r2 -w` (or Ghidra's Patch Instruction) to write them into a **copy**
- `cmp -l` or `radiff2` to confirm you changed only what you meant to
- `patch-check`, `match-check` and `field-check` to turn your work into flags

## Field notes

For each patch, write:

- the function and the instruction you changed, with its address
- the bytes before and after, and why the new bytes fit
- what the program did before and after
- one dead end, if you had one

## CTF challenge: Cheat codes {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam turns the laptop around.

> Courier 307 has three ways to lose and no way to win. The contractor's notes are behind the rigging. Patch copies of his game until it plays our way. When you are done, two more jobs: match his optimised code to its source, and take a first look at a field sample the case team picked up.

Seven flags. Every flag goes on the scoreboard.

### How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 5 workbench, in your own folder `/workspace/week05-work`. The challenge files are read-only in `/workspace/week05/ctf`.

```bash
docker exec -it week05-workbench bash
cd /workspace/week05/ctf
cat README.txt
```

Everything in this sprint is in-house software written for this unit. You may copy it and patch the copies.

### Part A: Courier 307 (four flags)

Play it first: `re-run /workspace/week05/ctf/courier307`. Type `0` for the orders.

For each patch:

1. Copy the game into your work folder with a new name, for example `cp /workspace/week05/ctf/courier307 shields`. Use a **fresh copy** for every patch.
2. Find the check. `courier307` is not stripped, so the functions have names: `objdump --disassemble=take_hit`, or Ghidra.
3. Work out new bytes that **fit** in the old ones (`rasm2` helps), write them with `r2 -w` or Ghidra's **Patch Instruction** + **Export Program → Original File** (then `chmod +x`).
4. Check what you changed with `cmp -l` or `radiff2`, then run `patch-check N yourcopy`. If the copy behaves as asked, `patch-check` prints the flag.

| Patch | Points | Change | Change bytes only inside | Intel from the case team |
|-------|--------|--------|--------------------------|--------------------------|
| 1 | 100 | Shields never go down | `take_hit` | "Find where it takes one away." |
| 2 | 200 | The jump gate in sector 4 opens without a key | `jump_gate` | "One test, one jump." |
| 3 | 200 | The game flies with a debugger attached | `preflight` | "Try `re-debug` on it first. Then read what it asks the system." |
| 4 | 300 | Order 7 is accepted | `command_loop` | "The decompiler will tell you order 7 does not exist. The disassembly and the jump table disagree." |

`patch-check` only accepts copies that are the same size as the original and changed only inside the named function. It runs your copy with a fixed list of orders, and the flag comes from that run, so a copy that does not really work gets no flag. For patch 3 it pretends a debugger is attached.

Courier 307 has one more trick you may find: the final duel. There is no flag for it, but if you beat it, write in your notes how.

### Part B: Match the decompiler (two flags)

`/workspace/week05/ctf/match307` was built with `-O2` and **stripped**: no function names. `main` prints `f01 = ...` to `f10 = ...`, one line per function it calls. `snippets.txt` holds ten C snippets, A to J; each function was compiled from exactly one of them.

1. Import `match307` into Ghidra. Open `main`, follow each call, and rename the functions `f01` to `f10` as you go (right-click → **Rename Function**).
2. Read each one in the decompiler and in the listing, and match it to a snippet. Optimised code looks different from the source: loops become pointer walks, a `switch` may become a table of values, and the compiler may even swap a whole loop for a library call.
3. Check your matches. Only the right answer gives a flag the scoreboard accepts.

| Flag | Points | Functions | Check with |
|------|--------|-----------|------------|
| Match 1 | 100 | f01 to f05 | `match-check 1 "f01=? f02=? f03=? f04=? f05=?"` |
| Match 2 | 200 | f06 to f10 (one of them is obfuscated) | `match-check 2 "f06=? f07=? f08=? f09=? f10=?"` |

### Part C: Mirage 307 (one flag, 300 points)

In 2016, the **Mirai** malware took over hundreds of thousands of home routers and cameras by trying factory default passwords, then used them to flood websites off the internet. Its code hid its settings in an encoded string table.

*Mirage 307* is a **training mimic** written for this unit. It copies that one idea, and nothing else: it has **no network code** at all. When it runs it only prints what a real sample *would* do. It still hides its secrets the way Mirai did.

- `/workspace/week05/ctf/mirage307` is the x86-64 build. `mirage307-arm64` is the same program built for ARM, the kind of processor inside many routers and cameras. Run it with `qemu-aarch64` and compare `file` on both.
- `strings` will not help much. Find where the table is decoded, and either decode it yourself (CyberChef works) or let the program decode it and read the result in the debugger.

Report two things with `field-check C2-NAME USER:PASSWORD`:

- the **C2 name** (the "command and control" server it would report to; it ends in `.invalid`, a name that can never exist on the internet);
- the **third** default login in its list, as `user:password`.

### Rules

- Patch only the copies in your own folder. Never change the originals (they are read-only anyway).
- Share ideas and commands, not flags or patch bytes.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

### Field notes

For each flag, write:

- what you looked at, and the instruction or bytes that mattered
- what you changed (or decoded), and how you checked it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain your hardest patch: the instruction you changed, why your new bytes fit, and how you checked them. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- A backward conditional jump is a loop. `cmp`, `ja`, then `jmp` through a table is a switch.
- Small fixed offsets from one pointer are struct fields.
- Obfuscation slows people and scanners down; a decompiler can sometimes undo it, but not always.
- A patch must fit in the bytes it replaces: `74`/`75`/`eb` for short jumps, `90` for nop.
- Always patch a copy, and show the bytes before and after.
- Find the decision, then change the smallest thing that flips it.
- The decompiler is a guess: when it disagrees with the listing, the listing wins.
- Encoded strings must be decoded before use, so the program can decode them for you.
- Never share flags or patch bytes; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
