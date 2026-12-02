---
title: 'Week 1: Case File 01 - Recruitment'
teaching: 5
exercises: 45
---

::::::::::::::::::::::::::::::::::::: questions

- How do I start the Week 1 lab and check that it works?
- What can basic tools tell me about a program before I run it?
- How do I read a program's logic in Ghidra?
- How does a debugger show me values that only exist while the program runs?
- When is reverse engineering legal and ethical?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Start the Week 1 workbench and open Ghidra at localhost:3070.
- Triage a binary with `file` and `strings`.
- Find and read a simple decoding loop in Ghidra's decompiler.
- Stop a program at a comparison in the debugger and read its arguments.
- Tell static analysis from dynamic analysis.
- Explain the permission and purpose limits on reverse engineering in Australia.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## Your first morning at Perth Threat Response

Welcome aboard, analyst. Your access badge works, your coffee is lukewarm, and your team lead, Sam, has already dropped a case file on your desk.

> Last night police seized a laptop from a former contractor. On it were three copies of an in-house "password vault" program, each one hardened a little more than the last. Every vault guards an evidence code. We need all three codes for the case file, and we do not have the source code. Open them.

That is reverse engineering: working out how a program works, and what it hides, from the compiled program alone. By the end of today you will have opened at least one vault yourself, and you will know how to attack the other two.

**How to use this sheet.** Every question is tied to something you have just done. Treat your answers as *field notes*: what you ran, what you saw, what it means. That is exactly the habit Assessment 1 (the Crackme Field Notebook) rewards.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Get onto the workbench | 5 min |
| 1 | Triage the vaults and open bronze with `strings` | 10 min |
| 2 | Read the silver vault's code in Ghidra | 20 min |
| 3 | Watch the compare happen in the debugger | 10 min |
| 4 | Ethics checkpoint | 5 min |

## Part 0: Get onto the workbench (5 min)

You should have done the setup before class. If `check-setup` shows any `FAIL` line, put your hand up now; your tutor has a fix for every one of them.

**Windows (PowerShell, in the repository folder).** If PowerShell refuses to run scripts, do this one-time step first (see the lab README):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
Get-ChildItem -Recurse | Unblock-File
```

Then:

```powershell
.\re.ps1 check-setup
.\re.ps1 run-week 1
docker exec -it week01-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make check-setup
make run-week1
docker exec -it week01-workbench bash
```

Your prompt changes to something like `analyst@workbench:/workspace$`. You are now inside the workbench: a Linux box with the analyst's toolkit already installed. Every command from here on is typed there, on any laptop.

```bash
cd /workspace/week01
re-env
```

::::::::::::::::::::::::::::::::::::: challenge

## Q1

What `mode` does `re-env` report on your laptop (`native` or `qemu`)? In one sentence, what does that tell you about how the vault programs will run on your machine?

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Triage, then open the bronze vault (10 min)

Analysts look before they poke. Start with what the files *are*.

```bash
ls -l
file vault_bronze vault_silver vault_gold
```

::::::::::::::::::::::::::::::::::::: challenge

## Q2

From the `file` output: which CPU architecture are the vaults built for, and are they statically or dynamically linked?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q3

Two vaults are "stripped" and one is "not stripped". Which is the odd one out? What do you think "stripped" takes away from an analyst?

::::::::::::::::::::::::::::::::::::::::::::::::


Now run the bronze vault and make a guess. Always start programs with `re-run`: on an Apple-silicon Mac it quietly handles the x86-64 emulation for you.

```bash
re-run ./vault_bronze
```

Type any guess and press Enter. You should see `ACCESS DENIED`. Fair enough. Now ask the file itself what text it carries. `strings` prints every run of readable characters in a file; `-n 8` keeps only runs of 8 or more, which cuts the noise.

```bash
strings -n 8 vault_bronze
```

::::::::::::::::::::::::::::::::::::: challenge

## Q4

Which line looks like a password? What makes it stand out from the lines around it?

::::::::::::::::::::::::::::::::::::::::::::::::


Run `re-run ./vault_bronze` again and try it.

::::::::::::::::::::::::::::::::::::: challenge

## Q5

Write down the evidence code the vault printed (format `CYB307{...}`). Keep it for the challenge sprint.

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q6

In one sentence: how could `strings` find the password without ever running the program?

::::::::::::::::::::::::::::::::::::::::::::::::


Well done: that is your first vault, opened in your first hour. Now for one that fights back.

## Part 2: Read the silver vault in Ghidra (20 min)

Try the same trick first.

```bash
strings -n 8 vault_silver
```

::::::::::::::::::::::::::::::::::::: challenge

## Q7

Is the password there this time? Is there a line that might be the password in disguise?

::::::::::::::::::::::::::::::::::::::::::::::::


Time for a proper tool. Ghidra is a free disassembler and decompiler from the US National Security Agency: it turns machine code back into readable, C-like code. Yours runs in your browser.

> Ghidra has two kinds of window. The **project window** (title `Ghidra: case01`) holds File → New Project and File → Import File. The **CodeBrowser**, where you read code, does not. To get back to the project window, use **File → Close Tool** in the CodeBrowser. Closed Ghidra by mistake and the screen is black? Right-click the desktop and choose **Ghidra**.

1. Open `http://localhost:3070` in your browser. The first time only, read and accept Ghidra's user agreement.
2. **File → New Project → Non-Shared Project.** Set the project directory to `/workspace` and the name to `case01`. (Projects must live under `/workspace`; the `week01` folder is read-only.)
3. **File → Import File**, choose `/workspace/week01/vault_silver`, and click OK. Ghidra detects an x86-64 ELF.
4. Double-click `vault_silver` in the project window. When Ghidra asks to analyse it, click **Yes**, then **Analyze** with the default options. Wait for the progress bar (bottom right) to finish.
5. Find the code that asks for the password. The file is stripped, so there is no function called `main`. Instead open **Window → Defined Strings**, find `PTR vault v2 - password:` and double-click it. In the Listing, the cross-reference (`XREF`) next to the string names the function that uses it: double-click that name. The Decompile pane now shows the vault's main function.

::::::::::::::::::::::::::::::::::::: challenge

## Q8

What name has Ghidra given the vault's main function? Why does it have a made-up name instead of `main`?

::::::::::::::::::::::::::::::::::::::::::::::::


Look at the first loop in the decompiled code. It builds something one byte at a time, before the program even asks for your password.

::::::::::::::::::::::::::::::::::::: challenge

## Q9

Copy the loop's body here. Which operator does it apply to each byte, and with which key (in hex)?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q10

Which address (a `DAT_...` label) does it read the encoded bytes from, and how many bytes does the loop process?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q11

Find the call to `strcmp`. Which two things does it compare, and which of them is the decoded password?

::::::::::::::::::::::::::::::::::::::::::::::::


You now know the key and where the encoded bytes are. Double-click the `DAT_...` label to see those bytes in the Listing. Decoding them and opening the silver vault is your first challenge in the sprint. If you want a head start, this one-liner XORs a run of hex bytes with a key (replace the two placeholders; the last byte decodes to `00`, the end-of-string marker, so leave it off):

```text
python3 -c "print(bytes(b ^ KEY for b in bytes.fromhex('HEX BYTES HERE')).decode())"
```

Tip: in Ghidra, select the bytes in the Listing, right-click, and choose **Copy Special → Byte String (No Spaces)**.

## Part 3: A second opinion from the debugger (10 min)

Every vault has to compare your guess with the real password at some point, and these vaults use the C library's `strcmp` to do it. On 64-bit Linux, the first two arguments to a function travel in the CPU registers `rdi` and `rsi`. So if you pause the program at the exact moment it calls `strcmp`, both strings are sitting there to be read.

The bronze vault is the safe place to practise, because you already know the answer. Run this single line:

```bash
printf 'guess\n' | re-debug ./vault_bronze -batch \
  -ex "break 'strcmp@plt'" -ex continue \
  -ex 'x/s $rdi' -ex 'x/s $rsi'
```

| Piece | What it does |
|-------|--------------|
| `printf 'guess\n' \|` | Types `guess` and Enter into the program for you. Inside the debugger, always feed input with a pipe like this. |
| `re-debug ./vault_bronze` | Starts the vault under gdb (the GNU debugger, with the GEF add-on), on any laptop. |
| `-batch` | Runs the commands that follow, then exits. |
| `break 'strcmp@plt'` | Pauses when the program calls `strcmp`. Keep the quotes and the `@plt`: a plain `break strcmp` lands in the wrong place inside the C library, and the program runs straight past it to `ACCESS DENIED`. |
| `continue` | Runs until the breakpoint is hit. |
| `x/s $rdi`, `x/s $rsi` | Examine memory as a string at the address held in each register. |

When the breakpoint hits, GEF prints a large coloured dashboard (registers, stack, code). Your answers are the two lines at the very end.

::::::::::::::::::::::::::::::::::::: challenge

## Q12

What do the last two lines show? Which register holds your guess, and which holds the real password?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q13

You have now opened bronze two ways. Which way was *static* analysis and which was *dynamic*? Describe a vault where only the dynamic way would work.

::::::::::::::::::::::::::::::::::::::::::::::::


Hold on to Q13. You will need it for the gold vault.

## Part 4: Ethics checkpoint (5 min)

You just pulled a secret out of a program without its source code. In some situations that is a valued professional skill; in others it can be a crime. In Australia the deciding question is usually **authorisation**: did the owner of the system or data allow you to do this, and for this purpose? Discuss these four scenarios with your partner.

1. Your housemate has forgotten the password to a vault app that holds *their own* files, on *their own* laptop, and asks you to recover it.
2. A colleague leaves their work laptop unlocked. You copy the company's licence-checking tool onto a USB stick to try today's tricks on it at home.
3. You extract a hard-coded API key from a mobile app you downloaded, then use the key to pull records from the vendor's server.
4. Your employer gives you written instructions to analyse a suspicious file found on a compromised company server.

::::::::::::::::::::::::::::::::::::: challenge

## Q14

Pick the scenario you think is most clearly *not* okay. What is missing: the owner's permission, a legitimate purpose, or both?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q15

In scenario 3, the analysis happened on your own phone. Why might *using* the key still be a problem under Australia's computer offence laws?

::::::::::::::::::::::::::::::::::::::::::::::::


**Unit rule:** analyse only the binaries we give you, in your own lab. This worksheet is not legal advice; real-world work needs written authorisation, and sometimes a lawyer.

## Ready for the sprint?

Before the challenge sprint starts, check you have:

- the bronze evidence code from Q5
- the silver vault's key and the location of its encoded bytes (Q9 and Q10)
- the debugger one-liner from Part 3, and your answer to Q13

The gold vault is next, and it does not keep its password in the file at all.

::::::::::::::::::::::::::::::::::::: keypoints

- Reverse engineering works out what a program does from the compiled program alone.
- Static analysis reads the program without running it; dynamic analysis watches it run.
- `strings` finds text stored in a binary, so a secret kept in plain text is not a secret.
- Ghidra turns machine code back into readable C-like code, even when the binary is stripped.
- Always have the owner's permission and a legitimate purpose before you reverse engineer software.

::::::::::::::::::::::::::::::::::::::::::::::::
