---
title: 'Week 4 CTF: Vault 307'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I find what a program wants by watching it check my input?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Use breakpoints, finish, x and print to recover the input each check expects.
- Read arrays, a lookup table and linked structures from a running program's memory.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam puts the USB stick back on the desk.

> Six locks. Each one checks your line in a different way, and each one opens with a flag. You will not find the answers in the file with `strings`: the vault hides them or works them out while it runs. So run it, stop it, and read its mind.

Six locks, six flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 4 workbench, in your own folder `/workspace/week04-work`. The vault is read-only in `/workspace/week04/ctf`.

```bash
docker exec -it week04-workbench bash
cd /workspace/week04/ctf
cat README.txt
```

1. Run the vault from your work folder: `re-run /workspace/week04/ctf/vault307`. Every lock asks for one line.
2. Debug it: `re-debug /workspace/week04/ctf/vault307`, then `break lock_1` (or another lock) and `continue`. The functions are named `lock_1` to `lock_6`.
3. Keep the lines you have solved in `answers.txt` in your work folder, one per line. The vault reads that file first, then the keyboard, so you never retype an open lock. Inside the debugger the vault reads `answers.txt` too, which is how you get it to the lock you are working on.
4. A wrong line sounds the **ALARM**: the vault logs the time and lock number in `alarms.log` and shuts. Alarms cost nothing. Write each one in your field notes.

## The locks

| Lock | Points | Asks for | Intel from the case team |
|------|--------|----------|--------------------------|
| 1 | 100 | a phrase | "It builds the phrase in memory just before it checks yours." |
| 2 | 100 | six numbers | "Watch where they land on the stack, then read the rule in the loop." |
| 3 | 200 | two numbers | "A helper function knows both. Let it tell you." |
| 4 | 200 | one number | "The function calls itself. gdb can call it too." |
| 5 | 300 | six letters | "A table decides what they spell." |
| 6 | 300 | six numbers | "Six nodes, linked together. Put them in order." |

## Debugger moves you will want

| Move | What it does |
|------|--------------|
| `break lock_3`, `break gate`, `break *lock_2+95` | Pause at a function, or at one exact instruction. |
| `continue`, `finish` | Run to the next breakpoint; run to the end of this function. |
| `print/d $eax` | A function's answer, in decimal, just after `finish`. |
| `x/s $rsi`, `x/6dw $rbp-0x20`, `x/4dw &node1` | Memory as a string, as six 4-byte numbers, or a named object. |
| `print (int)climb(5)` | Ask gdb to call a function of the program for you. |
| `disassemble lock_4` | The assembly of a function, with `=>` where you are paused. |
| `info registers` | All the registers at once. |

You can also put any of these after `-ex` on one line, as in the worksheet.

## Rules of engagement

1. Work only on Vault 307, inside your own lab.
2. Any honest method counts: the debugger, objdump, Ghidra, pencil and paper. Write down how you opened each lock.
3. Do not patch the vault to skip a check. Opening a lock means finding the line that opens it.
4. Do not attack the scoreboard and do not share flags or answers with other teams. Explaining a debugger command is fine.

## Your team's log

::::::::::::::::::::::::::::::::::::: challenge

## Locks 1 and 2

the line that opens each, the breakpoints you used, and the flags:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Locks 3 and 4

what the helper function computes, how you got its answers, and the flags:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Lock 5

how the table works and the flag:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Lock 6

the order of the nodes, how you read them, and the flag:

::::::::::::::::::::::::::::::::::::::::::::::::


## Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you opened your hardest lock: which breakpoint told you the most, what you read there, and one alarm that taught you something. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Field note

Field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Every check ends in a compare. Stop just before it and read both sides.
- Let the program do the work: `finish` out of a helper, or have gdb call it.
- An alarm is information: write down what the check rejected.
- Never share flags or answers; explaining a debugger command is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
