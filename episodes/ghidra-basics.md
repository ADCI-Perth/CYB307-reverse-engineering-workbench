---
title: 'Ghidra basics'
teaching: 10
exercises: 10
---

::::::::::::::::::::::::::::::::::::: questions

- What is Ghidra and why do we use it?
- How do I get a program into Ghidra and analyse it?
- Which parts of the CodeBrowser window matter, and how do I move around?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Open Ghidra in your browser and tell the project window from the CodeBrowser.
- Create a project, import a program and run auto-analysis.
- Find a function in the Symbol Tree and read it in the Listing and Decompiler.
- Use the handful of keys you need every week: follow, go back, go to, rename, comment.

::::::::::::::::::::::::::::::::::::::::::::::::

Use this page as a reference whenever you open Ghidra. You do not need to finish it before Week 1: the worksheet walks you through the same steps on a real case file.

## What Ghidra is

Ghidra is a free reverse-engineering tool from the US National Security Agency. It reads a compiled program and shows it to you in two ways:

- **disassembly**: the machine instructions, one per line (`MOV`, `CALL`, `CMP`, ...);
- **decompiled code**: Ghidra's best guess at the C code the program was built from.

The decompiled code is a guess. Names such as `FUN_00101139` and `local_18` are made up by Ghidra because the real names were removed when the program was compiled. Part of your job is to work out what they really are and rename them.

## Opening Ghidra

1. Start the week's lab (Week 1: `.e.ps1 run-week 1` on Windows, `make run-week1` on macOS or Linux).
2. Open <http://localhost:3070> in your browser. Ghidra runs inside the lab and appears as a desktop in the browser tab.
3. The first time only, read and accept Ghidra's user agreement.

Ghidra has **two kinds of window**:

| Window | Title starts with | What you do there |
|--------|-------------------|-------------------|
| Project window | `Ghidra:` | create projects, import programs, open them |
| CodeBrowser | `CodeBrowser:` | read and annotate one program |

File → New Project and File → Import File are only in the project window. To get back to it from the CodeBrowser, use **File → Close Tool**.

## Create a project and import a program

1. In the project window: **File → New Project → Non-Shared Project**, set the project directory to `/workspace` (projects must live there; the week folders are read-only), give the project a name, and click **Finish**.
2. **File → Import File**, choose the program, and click **OK**. Ghidra detects the format (for our labs: an x86-64 ELF for Linux). Click **OK** on the summary.
3. Double-click the program in the project window. It opens in the CodeBrowser.

![The project window after an import: the program appears under the project.](fig/ghidra-project-window.png){alt='Ghidra project window showing one imported program in the project tree'}

4. Ghidra asks whether to analyse the program. Click **Yes**, then **Analyze** with the default options. Wait until the progress bar at the bottom right finishes before you start reading.

![The analysis prompt. Always say Yes on a new program.](fig/ghidra-analyze-prompt.png){alt='Ghidra dialog asking whether to analyze the program now, with Yes and No buttons'}

## A tour of the CodeBrowser

![The CodeBrowser on a small sample program (a temperature converter), showing `main`. The numbers match the list below.](fig/ghidra-codebrowser-tour.png){alt='Ghidra CodeBrowser with four numbered areas: Program Trees, Symbol Tree, Listing and Decompiler'}

1. **Program Trees**: the sections of the file (`.text` holds code, `.rodata` and `.data` hold constants and data).
2. **Symbol Tree**: every function, label and import. Open **Functions** to list functions; type in the **Filter** box to find one by name (the screenshot filters for `main`). `entry` is where the program starts; for a C program it hands over to `main`.
3. **Listing**: the disassembly. Each line shows the address, the raw bytes and the instruction.
4. **Decompiler**: the C-like version of the function under the cursor. Click a line here and the Listing jumps to the matching instruction, and the other way round.

Closed a panel by mistake? Reopen it from the **Window** menu. If the whole layout is broken (for example, only one panel shows), close the CodeBrowser, and in the project window choose **Tools → Import Default Tools**, pick **CodeBrowser**, and open the program again.

## Moving around

| To do this | Do this |
|------------|---------|
| Follow a call or a reference | double-click the name |
| Go back to where you were | **Alt + Left arrow**, or the back arrow on the toolbar |
| Jump to an address or function name | press **G** and type it |
| Rename a function or variable | click it and press **L** |
| Add a comment | click a line and press **;** |
| Who uses this? (references to it) | right-click → **References → Show References to** |
| List all the text in the program | **Window → Defined Strings** (or **Search → For Strings**) |

Renaming is the habit that matters most. Each time you work out what a function or variable does, give it a real name: the decompiled code gets easier to read every time.

::::::::::::::::::::::::::::::::::::: callout

## Troubleshooting

- **Black screen, no Ghidra window.** Right-click the desktop and choose **Ghidra**.
- **Import File is missing from the menu.** You are in the CodeBrowser. Use **File → Close Tool** to get back to the project window.
- **Ghidra says the project is locked.** Ghidra was closed without closing the project. Ask your tutor before deleting anything.

::::::::::::::::::::::::::::::::::::::::::::::::

## Free resources to go further

- **Official beginner class (NSA)**: *Introduction to Ghidra*, a self-paced student guide covering projects, importing, the CodeBrowser and navigation. [Official source on GitHub](https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs/GhidraClass/Beginner) · [readable copy on ghidra.re](https://ghidra.re/ghidra_docs/GhidraClass/Beginner/Introduction_to_Ghidra_Student_Guide.html) (a community mirror of the official docs).
- **HackadayU: Reverse Engineering with Ghidra**: a free four-session video course with exercises. Start with [Class 1 on YouTube](https://www.youtube.com/watch?v=d4Pgi5XML8E), or see the [full playlist](https://www.youtube.com/playlist?list=PL_tws4AXg7auglkFo6ZRoWGXnWL0FHAEi) and the [course page](https://hackaday.io/course/172292). The course installs its own Ghidra; in this unit, use the one in your lab at localhost:3070.

::::::::::::::::::::::::::::::::::::: keypoints

- Ghidra turns machine code into disassembly and a C-like decompiled guess.
- The project window imports and opens programs; the CodeBrowser is where you read them.
- Always run auto-analysis on a new program, then start from the Symbol Tree.
- Double-click to follow, Alt + Left to go back, G to go to, L to rename, ; to comment.

::::::::::::::::::::::::::::::::::::::::::::::::
