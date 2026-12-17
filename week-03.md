---
title: 'Week 3: Case File 03 - Learn the language'
teaching: 5
exercises: 105
---

::::::::::::::::::::::::::::::::::::: questions

- What is assembly, and why do reverse engineers read it?
- Where do a function's arguments and return value live?
- How do if statements, loops and calls look in assembly?
- What does the optimiser change, and why does that matter?
- Can I write the exact C that a piece of assembly came from?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Name the main x86-64 registers and their jobs in a function call.
- Read mov, add, lea, cmp, conditional jumps, call and ret in Intel syntax.
- Turn a compare-and-jump back into an if, and recognise a loop.
- Produce assembly with gcc -S and disassembly with objdump -d, and match them to the C.
- Explain inlining and constant folding, and why -O2 code is harder to reverse.
- Recognise the same function in x86-64 and ARM64.
- Recover a function's C from its assembly, at -O0, -O2 and on ARM.
- Use a compiler's output to test and refine a guess.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## Language school

Sam drops a printout on your desk. It is page after page of short lines: `mov`, `cmp`, `jle`, `ret`.

> Everything the contractor left us is compiled. No source code, ever. What we *do* always have is this: the instructions the CPU runs. Before you can read his tools, you need to read this language. Today is language school.

That language is **assembly**: one short line for each instruction the CPU runs. A compiler such as `gcc` turns C into assembly, and an assembler turns assembly into the bytes of a program. Today you will run that process yourself and line up each piece of C with the assembly it became.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Get onto the workbench | 5 min |
| 1 | Registers: where the values live | 10 min |
| 2 | Branches, loops and calls | 10 min |
| 3 | What the optimiser does | 10 min |
| 4 | From assembly to bytes | 10 min |
| 5 | Same C, other CPU | 5 min |

## Part 0: Get onto the workbench (5 min)

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 run-week 3
docker exec -it week03-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week3
docker exec -it week03-workbench bash
```

Inside the workbench, make a folder for your own files and copy in today's two source files:

```bash
mkdir -p /workspace/week03-work
cd /workspace/week03-work
cp /workspace/week03/lesson/lesson.c /workspace/week03/lesson/hello.s .
cat lesson.c
```

`lesson.c` holds six tiny functions and a `main` that prints their results. The same program is already built for you. Run it:

```bash
re-run /workspace/week03/lesson/lesson
```

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Write down the five results. For each one, point to the line of C that produced it.

:::::::::::::::: solution

| Result | Line of C |
|--------|-----------|
| `add(2, 3) = 5` | `return a + b;` |
| `max(7, 4) = 7` | `if (a > b) return a;` |
| `sum_to(10) = 55` | the `for` loop adds 1 + 2 + ... + 10 |
| `is_even(6) = 1` | `return x % 2 == 0;` (in C, true is 1) |
| `square_plus(5) = 26` | `return square(x) + 1;`, and `square` returns 5 × 5 = 25 |

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Registers: where the values live (10 min)

First, look at what the compiler really writes. `-S` means "stop after making assembly", and `-masm=intel` picks the Intel style of writing it, which Ghidra also uses. We give gcc its full name, `x86_64-linux-gnu-gcc`, so it makes x86-64 code on any laptop, including a Mac.

```bash
x86_64-linux-gnu-gcc -O0 -S -masm=intel lesson.c
wc -l lesson.s
grep -c '^\s*\.' lesson.s
head -n 30 lesson.s
```

Lines that start with a dot are **directives**: notes for the assembler and the debugger, not instructions the CPU runs.

::::::::::::::::::::::::::::::::::::: challenge

## Q2

How many lines does `lesson.s` have, and how many of them are directives? Name one directive you can see in the first 30 lines and guess what it is for.

:::::::::::::::: solution

`lesson.s` has about 215 lines, and about 98 of them start with a dot. Your numbers can differ a
little with another gcc version. Nearly half the file is notes, not instructions.

Directives you can see near the top:

- `.file` records the source file name.
- `.intel_syntax noprefix` says the file uses Intel style.
- `.globl "add"` makes `add` visible to other files (gcc 16 puts names in quotes).
- `.type "add", @function` marks `add` as a function.
- `.cfi_startproc` and the other `.cfi_` lines tell a debugger how to walk back through function
  calls (CFI means call frame information).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Reading around all those notes gets tiring. The `asm-view` tool runs the same gcc command and shows only the useful lines: function names, instructions and jump labels. It also writes memory the way Ghidra does, `[rbp-4]` rather than gcc's `-4[rbp]`; both mean "4 bytes below `rbp`".

```bash
asm-view lesson.c --fn add
```

The CPU keeps the values it is working on in **registers**: a handful of tiny, very fast storage slots inside the CPU. On x86-64 they have fixed jobs when one function calls another:

| Register | Job in a function call |
|----------|------------------------|
| `rdi` | 1st argument |
| `rsi` | 2nd argument |
| `rdx`, `rcx` | 3rd and 4th arguments |
| `rax` | the return value |
| `rsp` | the stack pointer: top of this function's scratch memory |
| `rbp` | the base pointer: a fixed point in that scratch memory |
| `rip` | the instruction pointer: the next instruction to run |

Each 64-bit register has smaller names for its lower parts. `rax` is all 64 bits, `eax` is its low 32 bits, `ax` the low 16 and `al` the low 8. A C `int` is 32 bits, so `int` values show up in `eax`, `edi` and `esi`.

![One register, four names: rax is all 64 bits, eax the low 32, ax the low 16 and al the low 8. A C int is 32 bits, so ints live in the e-registers.](fig/registers.png){alt='Four coloured bars of shrinking width, right-aligned: rax spans 64 bits for long and pointers, eax the low 32 bits for int, ax the low 16 bits for short, al the low 8 bits for char. Bit 63 is on the left and bit 0 on the right.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q3

In `add`, which register brings in `a`, which brings in `b`, and which holds the answer when `ret` runs? Why does the code use `edi` and not `rdi`?

:::::::::::::::: solution

`a` arrives in `edi` and `b` in `esi`. The answer is in `eax` when `ret` runs: the caller always
looks for the return value in `rax`/`eax`.

`edi` is the low 32 bits of `rdi`. An `int` is 32 bits, so the compiler uses the 32-bit names.
A `long` or a pointer (64 bits) would use `rdi`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q4

At `-O0` the code copies `a` and `b` into memory (`[rbp-4]`, `[rbp-8]`) and then straight back into registers. That is wasted work. Why might a compiler do this when you ask for no optimisation? (Think about what a debugger needs to show you.)

:::::::::::::::: solution

With no optimisation, gcc gives every variable a home in memory and keeps it up to date after
every line of C. A debugger can then stop on any line and show you `a` and `b`. It is slow, but
the code follows the C line by line, which is why `-O0` code is the easiest to read.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Branches, loops and calls (10 min)

Assembly has no `if`, `for` or `while`. It has **compare** and **jump**. `cmp x, y` works out `x - y`, throws the answer away and keeps only some **flags** (was it zero? negative?). The next jump reads those flags.

| Instruction | Jumps when (after `cmp x, y`) |
|-------------|-------------------------------|
| `jmp` | always |
| `je` / `jne` | x equals y / x does not equal y |
| `jg` / `jge` | x > y / x >= y (signed) |
| `jl` / `jle` | x < y / x <= y (signed) |

```bash
asm-view lesson.c --fn max
```

::::::::::::::::::::::::::::::::::::: challenge

## Q5

Which instruction compares `a` and `b`? The C says `if (a > b)`, but the jump in the assembly tests something else. Which jump is it, and when is it taken? Why does the compiler test the opposite of what the C says?

:::::::::::::::: solution

`cmp eax, DWORD PTR [rbp-8]` compares `a` (in `eax`) with `b` (in memory). The jump is `jle L1`:
"jump if `a` is less than or equal to `b`". It skips the "return `a`" lines and lands on
"return `b`".

The CPU only ever jumps *away*. The code for the `if` body comes straight after the compare, so
the jump has to say when to skip it, and that is the opposite test: not (`a > b`) is `a <= b`.

![max in C beside its -O0 assembly, colour-matched: the test lines (mov, cmp, jle) in orange, the return-a lines in green, and the return-b lines starting at label L1 in blue](fig/max-if-jump.png)

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


```bash
asm-view lesson.c --fn sum_to
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

A `for` loop has three parts: start (`i = 1`), test (`i <= n`) and step (`i++`). Find the instruction for each one. Which memory slot holds `total` and which holds `i`? Why does the code jump straight to the test before running the loop body the first time?

:::::::::::::::: solution

- Start: `mov DWORD PTR [rbp-8], 1` sets `i` to 1. Just before it, `mov DWORD PTR [rbp-4], 0` sets
  `total` to 0.
- Body: `mov eax, DWORD PTR [rbp-8]` then `add DWORD PTR [rbp-4], eax` adds `i` to `total`.
- Step: `add DWORD PTR [rbp-8], 1` is `i++`.
- Test: `cmp eax, DWORD PTR [rbp-20]` (`i` against `n`), then `jle` back to the body.

`total` lives at `[rbp-4]`, `i` at `[rbp-8]` and `n` at `[rbp-20]`.

The first `jmp` goes straight to the test because a `for` loop must check `i <= n` before the
first run: if `n` is 0, the body never runs. Putting the test at the bottom means each trip
round the loop costs only one jump.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


```bash
asm-view lesson.c --fn square_plus
```

::::::::::::::::::::::::::::::::::::: challenge

## Q7

Which instruction calls `square`? Which register carries `x` into `square`, and which brings the answer back? What does `add eax, 1` do?

:::::::::::::::: solution

`call square` does the call. Before it, `mov edi, eax` puts `x` into `edi`, the first-argument
register. `square` leaves its answer in `eax`, and `add eax, 1` adds 1 to it. That is the `+ 1`,
and `eax` is already the right place for `square_plus`'s own return value.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: What the optimiser does (10 min)

Real programs are usually built with optimisation turned on (`-O2`). The compiler is allowed to rewrite your code in any way that gives the same results, as long as it is faster or smaller.

```bash
asm-view lesson.c | grep -c '^    '
asm-view lesson.c -O2 | grep -c '^    '
asm-view lesson.c -O2 --fn max
```

::::::::::::::::::::::::::::::::::::: challenge

## Q8

How many instructions are there at `-O0`, and how many at `-O2`? Look at `max` at `-O2`: where did the jump go? (`cmovge` means "move if greater or equal".)

:::::::::::::::: solution

About 100 instructions at `-O0` and about 60 at `-O2` (your numbers can differ a little).

At `-O2`, `max` has no jump at all: `mov eax, esi` assumes the answer is `b`, and
`cmovge eax, edi` replaces it with `a` only if `a >= b`. A conditional move is often faster than a
jump, and the `if` has become one instruction.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


```bash
asm-view lesson.c -O2 --fn square_plus
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

At `-O2`, `square_plus` no longer calls `square`. What did the compiler do instead? This is called **inlining**. Why does it make a reverse engineer's job harder?

:::::::::::::::: solution

The compiler copied the body of `square` (`imul edi, edi`, a multiply) straight into
`square_plus`. `lea eax, [rdi+1]` then adds 1. There is no call any more.

This is harder to reverse because the function boundaries in the C are gone. You may find
`square`'s code in many places, mixed into other functions, and never see a call to it.
Function names in a stripped program are gone too, so you cannot even search for them.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


```bash
asm-view lesson.c -O2 --fn main | head -n 8
```

::::::::::::::::::::::::::::::::::::: challenge

## Q10

`main` passes the number 5 to `printf`, but never calls `add`. Where did the 5 come from? If you were hunting for the `add` function in an `-O2` program, what might you find?

:::::::::::::::: solution

The compiler worked out `add(2, 3)` while compiling: the arguments never change, so the answer is
always 5. This is called **constant folding**. The program just passes 5 to `printf`.

In an `-O2` program you might find no `add` function at all, or a copy of it that nothing calls.
What you see is the result of the calculation, not the calculation.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: From assembly to bytes (10 min)

`objdump -d` turns a finished program back into assembly. This is called **disassembly**. Each line shows the address, the instruction's bytes in hex, and the instruction.

```bash
objdump -d -M intel --disassemble=add /workspace/week03/lesson/lesson
```

::::::::::::::::::::::::::::::::::::: challenge

## Q11

Which single byte means `ret`? Using the first and last addresses, how many bytes long is the whole `add` function? Last week you saw that everything in a file is numbers. How does this output show that a program is too?

:::::::::::::::: solution

`c3` is `ret`. `add` starts at `401126` and its `ret` is at `401139`, so it covers
`0x401139 - 0x401126 + 1 = 20` bytes.

The middle column shows each instruction as bytes: `push rbp` is the single byte `55`, and
`add eax, edx` is `01 d0`. A program is a file of numbers like any other: the CPU reads these
bytes as instructions, and `objdump` just translates them back into words.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


```bash
objdump -d -M intel --disassemble=main /workspace/week03/lesson/lesson | grep call
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

List the functions `main` calls, in order. `printf` is written `printf@plt`. The code for `printf` is not inside `lesson`. Where do you think it comes from when the program runs?

:::::::::::::::: solution

`add`, `max`, `sum_to`, `is_even` and `square_plus`, with a call to `printf@plt` after each one.
(`square` is not called from `main`; `square_plus` calls it.)

`printf` lives in the C library, a shared file (`libc.so.6`) that many programs use. When the
program starts, Linux loads that library and fills in where `printf` really is. `@plt` (the
procedure linkage table) is the small table of jumps that gets there.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now go the other way: from assembly you can read to a program you can run. Read the comments in `hello.s` first (`cat hello.s`), then assemble, link and run it:

```bash
x86_64-linux-gnu-as hello.s -o hello.o
x86_64-linux-gnu-ld hello.o -o hello
re-run ./hello
```

::::::::::::::::::::::::::::::::::::: challenge

## Q13

`hello.s` asks Linux for help twice with `syscall`. Which register picks *what* Linux should do, and what are the two requests? What would the program print if it put 5 in `edx` instead of `len`?

:::::::::::::::: solution

`eax` picks the request: its number is the system call. The two requests are `1` = **write**
(`edi` = 1, the screen; `rsi` = the address of the text; `edx` = how many bytes) and
`60` = **exit** (with exit code 0 from `xor edi, edi`).

With 5 in `edx`, `write` sends only the first 5 bytes: the program prints `Hello` with no new
line after it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: Same C, other CPU (5 min)

Phones, Macs with Apple chips and many routers use ARM CPUs, not x86. The same C compiles to a different language for them.

```bash
file /workspace/week03/lesson/lesson_arm
qemu-aarch64 /workspace/week03/lesson/lesson_arm
asm-view lesson.c -O2 --fn add
asm-view lesson.c -O2 --arm --fn add
```

`qemu-aarch64` pretends to be an ARM CPU, so the ARM program runs on any laptop.

::::::::::::::::::::::::::::::::::::: challenge

## Q14

Write `add` at `-O2` for both CPUs side by side. On ARM, the arguments arrive in `w0` and `w1` and the answer goes back in `w0`. Name one difference between the two versions, and one thing that is the same idea.

:::::::::::::::: solution

| x86-64 | ARM64 |
|--------|-------|
| `lea eax, [rdi+rsi]` | `add w0, w0, w1` |
| `ret` | `ret` |

Differences: the registers have different names (`edi`/`esi`/`eax` against `w0`/`w1`/`w0`). ARM
has a real three-part `add` (answer, first, second). The x86 compiler uses `lea`, an
address-calculation instruction, as a quick three-part add. On ARM the first argument and the
return value share a register (`w0`).

The same idea: arguments arrive in registers, the answer leaves in a register, and the function
ends with `ret`.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is *Guess the C*. The files are in `/workspace/week03/ctf`: eight snippets of assembly, each made from one small C function. Read a snippet, write the C, and let `guess-check` compare your C's assembly with the snippet's. An exact match prints a flag.

You will need:

- the register table from Part 1 and the jump table from Part 2
- `asm-view yourfile.c` to see your own C as assembly while you work
- `guess-check N yourfile.c` to check your guess for snippet N

## CTF challenge: Guess the C {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam again. "Language school is over. Time for the oral exam. I have eight snippets of compiled code. For each one, tell me the C it came from: not roughly, *exactly*."

Eight snippets, eight flags. Every flag goes on the scoreboard.

### How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 3 workbench. The snippets are in `/workspace/week03/ctf`; write your guesses in `/workspace/week03-work`.

```bash
docker exec -it week03-workbench bash
cd /workspace/week03/ctf
cat README.txt
```

1. Read a snippet, for example `cat mystery1.s`. The top lines give the function's C signature and how it was compiled.
2. Write your guess: just the function, with that signature, in its own file, for example `/workspace/week03-work/guess1.c`. Use `nano`, or any editor on your laptop (the `workspace` folder of the repository is the same folder).
3. Look at your own C as assembly with `asm-view`, using the same `-O` level as the snippet (add `--arm` for the ARM one).
4. Check it with `guess-check 1 /workspace/week03-work/guess1.c`.

**MATCH** means your C compiles to exactly the same instructions: `guess-check` prints your flag. **DIFF** shows the snippet and your code side by side, with a `*` on every line that differs. Change your C and try again.

### The snippets

| Snippet | Points | Compiled as | Intel from the case team |
|---------|--------|-------------|--------------------------|
| `mystery1.s` | 100 | x86-64, `-O0` | "Some arithmetic. Watch the `lea`." |
| `mystery2.s` | 100 | x86-64, `-O0` | "One decision." |
| `mystery3.s` | 100 | x86-64, `-O0` | "Goes round and round." |
| `mystery4.s` | 200 | x86-64, `-O0` | "Walks along some text." |
| `mystery5.s` | 200 | x86-64, `-O0` | "Sorts marks into bands." |
| `mystery6.s` | 200 | x86-64, `-O2` | "Short, but the optimiser has been at it." |
| `mystery7.s` | 300 | x86-64, `-O2` | "Mixes a run of bytes into one number." |
| `mystery8.s` | 300 | ARM64, `-O1` | "Not even x86." |

### Tips for an exact match

- Get the types right first: `int` or `unsigned`, pointer or not. They change the instructions.
- At `-O0`, local variables get memory slots in the order the compiler meets them. If your slots
  are swapped (`[rbp-4]` against `[rbp-8]`), swap your declarations.
- `if` and `?:`, or `for` and `while`, can give slightly different code. If the shape is right
  but a few lines differ, try writing the same idea another way.
- At `-O2` the compiler rewrites your arithmetic. Write it plainly and let it optimise: think
  about what `lea`, `sar` and `shr` are computing, then write that in C.

### Rules of engagement

1. Work only on the eight Week 3 snippets, inside your own lab.
2. Any honest method counts: reading, testing ideas in `asm-view`, Compiler Explorer with your own code. Write down how you got each one.
3. Do not attack the scoreboard and do not share flags with other teams. Explaining a technique is fine; handing over C or flags is not.

### Your team's log

::::::::::::::::::::::::::::::::::::: challenge

## The C for mystery1 and mystery2

and the flags:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## The C for mystery3

mystery4 and mystery5, and the flags:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## The C for mystery6 and mystery7

and what each `-O2` trick computes:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## The C for mystery8

and which ARM instruction did the work of an `if`:

::::::::::::::::::::::::::::::::::::::::::::::::


### Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you cracked your hardest snippet: what you recognised first, which guess was closest but wrong, and what the final DIFF told you. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Field note

Field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Arguments arrive in `edi`, `esi`, `edx`, `ecx` (64-bit: `rdi`, `rsi`, ...); the answer leaves in `eax`.
- `cmp` sets flags; the next jump reads them. An `if` becomes a jump that skips the body, so the test is inverted.
- A backward jump is a loop; the test usually sits at the bottom.
- `-O2` code is shorter and stranger: calls vanish (inlining), sums are done in advance (constant folding).
- A program is bytes; objdump turns them back into instructions.
- ARM uses different registers (`w0`, `w1`) and instructions, but the same ideas.
- Types first, then control flow, then the exact arithmetic.
- A DIFF is information: read the starred lines.
- Write down how you cracked each snippet, not just the flag.
- Never share flags or C answers; helping someone understand a technique is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
