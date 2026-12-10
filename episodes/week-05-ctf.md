---
title: 'Week 5 CTF: Cheat codes'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I make a rigged program behave the way I want by changing a few bytes?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Find and patch the checks in a game, including an anti-debugging check.
- Match stripped, optimised functions to their source.
- Decode an encoded string table in a malware mimic.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam turns the laptop around.

> Courier 307 has three ways to lose and no way to win. The contractor's notes are behind the rigging. Patch copies of his game until it plays our way. When you are done, two more jobs: match his optimised code to its source, and take a first look at a field sample the case team picked up.

Seven flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 5 workbench, in your own folder `/workspace/week05-work`. The challenge files are read-only in `/workspace/week05/ctf`.

```bash
docker exec -it week05-workbench bash
cd /workspace/week05/ctf
cat README.txt
```

Everything in this sprint is in-house software written for this unit. You may copy it and patch the copies.

## Part A: Courier 307 (four flags)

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

## Part B: Match the decompiler (two flags)

`/workspace/week05/ctf/match307` was built with `-O2` and **stripped**: no function names. `main` prints `f01 = ...` to `f10 = ...`, one line per function it calls. `snippets.txt` holds ten C snippets, A to J; each function was compiled from exactly one of them.

1. Import `match307` into Ghidra. Open `main`, follow each call, and rename the functions `f01` to `f10` as you go (right-click → **Rename Function**).
2. Read each one in the decompiler and in the listing, and match it to a snippet. Optimised code looks different from the source: loops become pointer walks, a `switch` may become a table of values, and the compiler may even swap a whole loop for a library call.
3. Check your matches. Only the right answer gives a flag the scoreboard accepts.

| Flag | Points | Functions | Check with |
|------|--------|-----------|------------|
| Match 1 | 100 | f01 to f05 | `match-check 1 "f01=? f02=? f03=? f04=? f05=?"` |
| Match 2 | 200 | f06 to f10 (one of them is obfuscated) | `match-check 2 "f06=? f07=? f08=? f09=? f10=?"` |

## Part C: Mirage 307 (one flag, 300 points)

In 2016, the **Mirai** malware took over hundreds of thousands of home routers and cameras by trying factory default passwords, then used them to flood websites off the internet. Its code hid its settings in an encoded string table.

*Mirage 307* is a **training mimic** written for this unit. It copies that one idea, and nothing else: it has **no network code** at all. When it runs it only prints what a real sample *would* do. It still hides its secrets the way Mirai did.

- `/workspace/week05/ctf/mirage307` is the x86-64 build. `mirage307-arm64` is the same program built for ARM, the kind of processor inside many routers and cameras. Run it with `qemu-aarch64` and compare `file` on both.
- `strings` will not help much. Find where the table is decoded, and either decode it yourself (CyberChef works) or let the program decode it and read the result in the debugger.

Report two things with `field-check C2-NAME USER:PASSWORD`:

- the **C2 name** (the "command and control" server it would report to; it ends in `.invalid`, a name that can never exist on the internet);
- the **third** default login in its list, as `user:password`.

## Rules

- Patch only the copies in your own folder. Never change the originals (they are read-only anyway).
- Share ideas and commands, not flags or patch bytes.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

## Field notes

For each flag, write:

- what you looked at, and the instruction or bytes that mattered
- what you changed (or decoded), and how you checked it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain your hardest patch: the instruction you changed, why your new bytes fit, and how you checked them. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Find the decision, then change the smallest thing that flips it.
- The decompiler is a guess: when it disagrees with the listing, the listing wins.
- Encoded strings must be decoded before use, so the program can decode them for you.
- Never share flags or patch bytes; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
