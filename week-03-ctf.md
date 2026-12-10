---
title: 'Week 3 CTF: Guess the C'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I write the exact C that a piece of assembly came from?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Recover a function's C from its assembly, at -O0, -O2 and on ARM.
- Use a compiler's output to test and refine a guess.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam again. "Language school is over. Time for the oral exam. I have eight snippets of compiled code. For each one, tell me the C it came from: not roughly, *exactly*."

Eight snippets, eight flags. Every flag goes on the scoreboard.

## How it works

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

## The snippets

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

## Tips for an exact match

- Get the types right first: `int` or `unsigned`, pointer or not. They change the instructions.
- At `-O0`, local variables get memory slots in the order the compiler meets them. If your slots
  are swapped (`[rbp-4]` against `[rbp-8]`), swap your declarations.
- `if` and `?:`, or `for` and `while`, can give slightly different code. If the shape is right
  but a few lines differ, try writing the same idea another way.
- At `-O2` the compiler rewrites your arithmetic. Write it plainly and let it optimise: think
  about what `lea`, `sar` and `shr` are computing, then write that in C.

## Rules of engagement

1. Work only on the eight Week 3 snippets, inside your own lab.
2. Any honest method counts: reading, testing ideas in `asm-view`, Compiler Explorer with your own code. Write down how you got each one.
3. Do not attack the scoreboard and do not share flags with other teams. Explaining a technique is fine; handing over C or flags is not.

## Your team's log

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


## Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you cracked your hardest snippet: what you recognised first, which guess was closest but wrong, and what the final DIFF told you. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Field note

Field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Types first, then control flow, then the exact arithmetic.
- A DIFF is information: read the starred lines.
- Write down how you cracked each snippet, not just the flag.
- Never share flags or C answers; helping someone understand a technique is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
