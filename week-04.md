---
title: 'Week 4: Case File 04 - Vault 307'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- What happens to the stack when one function calls another?
- Where do arguments, the return value and the return address live?
- How do I stop a running program and read its registers and memory?
- Can I find what a program wants by watching it check my input?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain what call, ret, push and pop do to rsp and the stack.
- Find a function's arguments, return value and return address in gdb.
- Read a stack frame with x, and list the frames of a recursive call with bt.
- Explain why a buffer in a stack frame can be dangerous.
- Compare Ghidra's decompiled C with the assembly that actually runs.
- Use breakpoints, finish, x and print to recover the input each check expects.
- Read arrays, a lookup table and linked structures from a running program's memory.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## The lockbox

Sam slides a USB stick across the desk.

> The contractor kept his real secrets in a lockbox program. He called it Vault 307. Six locks, and every wrong answer sets off an alarm that he logs. The answers are not written in the file, but the vault has to check them, and we can watch it do that. First you learn to drive the debugger. Then you open the vault.

Last week you read assembly that sat still on the page. This week you watch it **run**. A debugger pauses a program, lets you look at its registers and memory, and lets it carry on one step at a time. You will use `gdb` (the GNU debugger) with the GEF add-on, started through `re-debug` so it works the same on every laptop.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Get onto the workbench | 5 min |
| 1 | Watch a call: arguments in, answer out | 8 min |
| 2 | The stack: the seventh argument and the way back | 10 min |
| 3 | Frames: a function that calls itself | 8 min |
| 4 | Pointers and a buffer | 7 min |
| 5 | First contact with the vault | 7 min |
| 6 | Ghidra's view of the same code | 5 min |

## Part 0: Get onto the workbench (5 min)

Week 4 runs the workbench and Ghidra together (about 4 GB of memory). Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 4
docker exec -it week04-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week4
docker exec -it week04-workbench bash
```

Inside the workbench, make a folder for your own files, read today's practice program, and run it:

```bash
mkdir -p /workspace/week04-work
cd /workspace/week04-work
cat /workspace/week04/lesson/frames.c
re-run /workspace/week04/lesson/frames
```

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Write down the four lines `frames` prints. For `weigh`, show the sum that gives its answer.

:::::::::::::::: solution

```text
area(6, 7) = 42
weigh(1, 2, 3, 4, 5, 6, 7) = 721
fact(5) = 120
Hello, analyst
```

`weigh` adds the first six and gives the seventh a weight of 100: 1 + 2 + 3 + 4 + 5 + 6 + 7 × 100 = 21 + 700 = 721.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## How to read the debugger lines

Every debugger step today is a single line like this one (you will run it in Part 1):

```text
re-debug PROGRAM -batch -ex 'gef config context.enable 0' -ex 'break area' -ex continue ...
```

| Piece | What it does |
|-------|--------------|
| `re-debug PROGRAM` | Starts the program under gdb, **stopped** before its first instruction. |
| `-batch` | Runs the `-ex` commands in order, then quits. |
| `-ex 'gef config context.enable 0'` | Turns off GEF's big dashboard, so your answers are easy to find. GEF still prints one dashboard at the start: scroll past it. |
| `-ex 'break area'` | Sets a breakpoint: pause when the function `area` starts. |
| `-ex continue` | Lets the program run until it hits a breakpoint. |

Want to work by hand instead? Run `re-debug PROGRAM` on its own and type the same commands at the `gef➤` prompt, one at a time. Type `quit` to leave.

## Part 1: Watch a call: arguments in, answer out (8 min)

Last week's table said the first argument travels in `rdi`, the second in `rsi`, and the answer comes back in `rax`. Now you can watch it happen. `finish` runs to the end of the current function and stops back in the caller. `print/d` prints a number in decimal (GEF shows hex by default).

```bash
re-debug /workspace/week04/lesson/frames -batch -ex 'gef config context.enable 0' \
  -ex 'break area' -ex continue -ex 'info registers rdi rsi' -ex finish -ex 'print/d $rax'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q2

What are `rdi` and `rsi` when `area` starts? Which line of `frames.c` put them there?

:::::::::::::::: solution

`rdi` is 6 and `rsi` is 7. They come from `area(6, 7)` in `main`: the first argument goes in `rdi`, the second in `rsi`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q3

After `finish`, which function are you in, and what is `rax`? Why does `main` look in `rax` for the answer?

:::::::::::::::: solution

You are back in `main` (gdb prints the address just after the call, `in main ()`), and `rax` is 42. A function always leaves its answer in `rax` (`eax` for an `int`), so the caller knows exactly where to look as soon as `call` returns.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now read `area` itself:

```bash
objdump -d -M intel --disassemble=area /workspace/week04/lesson/frames
```

::::::::::::::::::::::::::::::::::::: challenge

## Q4

`area` copies its two arguments into memory below `rbp`, multiplies them, and stores the result in one more slot. Give the three slots (`[rbp-0x..]`) for `w`, `h` and the local variable `a`.

:::::::::::::::: solution

| Value | Slot |
|-------|------|
| `w` (from `edi`) | `[rbp-0x14]` |
| `h` (from `esi`) | `[rbp-0x18]` |
| local `a` | `[rbp-0x4]` |

At `-O0` the compiler gives every value its own home in memory, even when it does not need one.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: The stack: the seventh argument and the way back (10 min)

There are only six argument registers: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`. `weigh` takes seven. Look at how `main` calls it:

```bash
objdump -d -M intel --disassemble=main /workspace/week04/lesson/frames | grep -B8 -A1 'call.*<weigh>'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q5

How do the values 1 to 6 reach `weigh`? How does 7 get there? What is the address of the instruction straight **after** the `call`?

:::::::::::::::: solution

The values 1 to 6 are loaded into `edi`, `esi`, `edx`, `ecx`, `r8d` and `r9d` with `mov`. The seventh has no register left, so `main` runs `push 0x7` and it goes on the stack. (The `sub rsp,0x8` just before it keeps the stack lined up on 16 bytes.) The instruction after the `call` is at `0x40127c`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


The stack is memory that grows **down**. `push` moves `rsp` down 8 bytes and stores a value there. `call` pushes the address of the next instruction (the *return address*) and jumps. The function's first two instructions, `push rbp` and `mov rbp, rsp`, save the caller's `rbp` and make `rbp` this function's fixed point. Stop inside `weigh` and look at the three 8-byte slots starting at `rbp`. `x/3gx` means "examine 3 giant (8-byte) words in hex"; `x/a` prints one slot as an address, with the function it points into.

```bash
re-debug /workspace/week04/lesson/frames -batch -ex 'gef config context.enable 0' \
  -ex 'break weigh' -ex continue -ex 'info registers rdi rsi rdx rcx r8 r9' \
  -ex 'x/3gx $rbp' -ex 'x/a $rbp+8'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

Label the three slots from `x/3gx $rbp` (lowest address first): which one is the saved `rbp`, which is the return address, and which is the seventh argument? Which numbers match your answer to Q5?

:::::::::::::::: solution

From the lowest address up:

1. `rbp+0`: the saved `rbp` of `main` (an address starting `0x7fff...`, which is stack memory). `push rbp` put it there.
2. `rbp+8`: `0x40127c`, the return address. `call` pushed it. It matches the address you found in Q5.
3. `rbp+16`: `7`, the seventh argument that `main` pushed.

The registers show the other six: `rdi` = 1 up to `r9` = 6.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


![The frame of weigh(1, 2, 3, 4, 5, 6, 7) at the breakpoint: the saved rbp at rbp+0, the return address into main at rbp+8, and the seventh argument at rbp+16. weigh calls nothing, so rsp has not moved below rbp.](fig/stack-frame.png){alt='Five stacked boxes, higher addresses at the top. From the top: main&#39;s locals; rbp+16 holds 7, the 7th argument, pushed by main; rbp+8 holds 0x40127c, the return address, pushed by call; rbp+0 holds main&#39;s saved rbp, with an arrow marking rbp and rsp; below rbp, weigh&#39;s copies of a to f.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q7

`x/a` names the return address `main+79`. When `weigh` reaches `ret`, what does the CPU do with this slot?

:::::::::::::::: solution

`ret` pops this slot into `rip`, so the CPU carries on at `0x40127c` in `main`, the instruction straight after the call. Whoever controls this slot controls where the program goes next, which is why attackers try to overwrite it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Frames: a function that calls itself (8 min)

Every call gets its own *frame*: its own return address, saved `rbp` and locals. `fact` calls itself, so several frames of `fact` exist at once. `bt` (backtrace) lists them, newest first. This breakpoint has a condition: it only pauses when the first argument is 1.

```bash
re-debug /workspace/week04/lesson/frames -batch -ex 'gef config context.enable 0' \
  -ex 'break fact if $rdi == 1' -ex continue -ex bt -ex 'x/a $rbp+8'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q8

How many `fact` frames does `bt` show, and which function sits at the bottom? Why does the condition say `$rdi == 1` and not `n == 1`?

:::::::::::::::: solution

Five `fact` frames (for n = 5, 4, 3, 2 and 1), with `main` at the bottom. The program was built without debug information, so gdb does not know any variable called `n`. It only knows registers and addresses, and the first argument is in `rdi`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q9

The return address of this frame points into `fact`, not `main`. Why? Which frame will finally return to `main`?

:::::::::::::::: solution

This call to `fact` was made by another `fact` (the one working on n = 2), so its return address points back into `fact` (`fact+37`, just after the recursive `call`). Each frame returns to the one below it. Only the first call, `fact(5)`, returns to `main`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Pointers and a buffer (7 min)

`greet` receives a *pointer*: the address of a string, not the string itself. It builds a message in a 32-byte local buffer. The second breakpoint, `*greet+46`, is an address: the instruction just after the call to `snprintf`.

```bash
re-debug /workspace/week04/lesson/frames -batch -ex 'gef config context.enable 0' \
  -ex 'break greet' -ex continue -ex 'x/s $rdi' -ex 'break *greet+46' -ex continue -ex 'x/s $rbp-0x20'
objdump -d -M intel --disassemble=greet /workspace/week04/lesson/frames
```

::::::::::::::::::::::::::::::::::::: challenge

## Q10

What does `x/s $rdi` show? Is the string itself in `rdi`, or something else? How does that explain the `x` in front of `/s`?

:::::::::::::::: solution

`x/s $rdi` shows `"analyst"`. `rdi` does not hold the text: it holds the address where the text starts (here `0x402058`, in the program's read-only data). `x` means "examine the memory at this address", and `/s` means "show it as a string". Without `x`, `print $rdi` would just show the number.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q11

The buffer starts at `rbp-0x20`, and the return address is at `rbp+8`. How many bytes apart are they? `greet` uses `snprintf` with a limit of 32. What could a very long name do if it used a copy with no limit?

:::::::::::::::: solution

`0x20 + 8 = 0x28`, which is 40 bytes from the start of the buffer to the return address (32 bytes of buffer, then the 8-byte saved `rbp`). A copy with no limit, such as `strcpy` or `sprintf`, would keep writing past the 32 bytes: over the saved `rbp`, then over the return address. When `greet` reached `ret`, the program would jump wherever those bytes said. This is a stack buffer overflow. `snprintf(buf, 32, ...)` stops at 32 bytes, so it is safe.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: First contact with the vault (7 min)

Try the vault once with a guess, from your work folder (the vault writes its alarm log in the current folder):

```bash
printf 'open sesame\n' | re-run /workspace/week04/ctf/vault307
cat alarms.log
objdump -d -M intel --disassemble=lock_1 /workspace/week04/ctf/vault307 | grep call
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

What happened, and what does `alarms.log` record? Why is it good practice for the log *not* to keep the guess?

:::::::::::::::: solution

The vault printed `ALARM! Lock 1 did not open.` and stopped (exit code 1). `alarms.log` holds one line: the date, the time and `lock 1`. A log that kept every guess would itself become something worth stealing: people often type real passwords by mistake. Logging when and where is enough to notice an attack.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q13

Which functions does `lock_1` call? At the moment it calls `strcmp`, which register holds your input, and which holds what it is compared with? (Do not open the lock yet: that is the sprint.)

:::::::::::::::: solution

`lock_1` calls `strcmp` (to compare), then `alarm_bell` if they differ, or `open_lock` if they match. At the call to `strcmp`, `rdi` (first argument) holds your input and `rsi` (second argument) holds the text it is compared with. Week 1's bronze vault worked the same way.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: Ghidra's view of the same code (5 min)

Open Ghidra at <http://localhost:3070> (the user agreement is already accepted if you did Week 1). Create or reopen your project in `/workspace`, then:

1. **File → Import File**, choose `/workspace/week04/lesson/frames`, click OK, open it and let it analyse with the defaults.
2. In the **Symbol Tree**, open **Functions** and click `weigh`, then `area`. The **Decompile** window shows Ghidra's C for each.

::::::::::::::::::::::::::::::::::::: challenge

## Q14

How many parameters does Ghidra list for `weigh`, and which of them did you find on the stack in Part 2? Ghidra's `area` has no local variable `a`, but the assembly in Q4 stored one. Which view tells you exactly what the program does?

:::::::::::::::: solution

Seven parameters, `param_1` to `param_7`. `param_7` is the one you found on the stack at `rbp+16`. The other six arrived in registers. Ghidra's `area` is just `return param_1 * param_2;` because it tidies away the extra copy. The assembly (and the debugger) show exactly what the CPU does. Ghidra's C is a helpful guess built from it, so check it against the assembly when it matters.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is **Vault 307**: six locks, six flags. Read `/workspace/week04/ctf/README.txt` first. You will need:

- `break` on a function or on an address (`break *lock_2+95`), then `continue`
- `finish` to read a function's answer in `rax`, and `print/d`
- `x/s`, `x/3gx`, `x/a` and `bt` to read memory, the stack and the frames
- an `answers.txt` in your work folder with the locks you have already opened, one per line

Alarms cost nothing. Write each one in your field notes with what you learned from it.

## Field notes

For each lock you open, write:

- the breakpoint(s) you set and why
- what you read (register, address, value)
- how that told you the answer
- one dead end, if you had one

## CTF challenge: Vault 307 {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam puts the USB stick back on the desk.

> Six locks. Each one checks your line in a different way, and each one opens with a flag. You will not find the answers in the file with `strings`: the vault hides them or works them out while it runs. So run it, stop it, and read its mind.

Six locks, six flags. Every flag goes on the scoreboard.

### How it works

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

### The locks

| Lock | Points | Asks for | Intel from the case team |
|------|--------|----------|--------------------------|
| 1 | 100 | a phrase | "It builds the phrase in memory just before it checks yours." |
| 2 | 100 | six numbers | "Watch where they land on the stack, then read the rule in the loop." |
| 3 | 200 | two numbers | "A helper function knows both. Let it tell you." |
| 4 | 200 | one number | "The function calls itself. gdb can call it too." |
| 5 | 300 | six letters | "A table decides what they spell." |
| 6 | 300 | six numbers | "Six nodes, linked together. Put them in order." |

### Debugger moves you will want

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

### Rules of engagement

1. Work only on Vault 307, inside your own lab.
2. Any honest method counts: the debugger, objdump, Ghidra, pencil and paper. Write down how you opened each lock.
3. Do not patch the vault to skip a check. Opening a lock means finding the line that opens it.
4. Do not attack the scoreboard and do not share flags or answers with other teams. Explaining a debugger command is fine.

### Your team's log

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


### Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you opened your hardest lock: which breakpoint told you the most, what you read there, and one alarm that taught you something. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Field note

Field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Six arguments travel in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`; the rest go on the stack. The answer comes back in `rax`.
- `call` pushes the return address; `ret` pops it into `rip`.
- In a frame, `[rbp+8]` is the return address, `[rbp+16]` the first stack argument, and locals sit below `rbp`.
- `re-debug` starts the program stopped: `break`, then `continue`, then read with `x`, `print` and `bt`.
- A pointer is an address. `x/s` follows it to the string.
- Every check ends in a compare. Stop just before it and read both sides.
- Let the program do the work: `finish` out of a helper, or have gdb call it.
- An alarm is information: write down what the check rejected.
- Never share flags or answers; explaining a debugger command is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
