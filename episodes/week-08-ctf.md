---
title: 'Week 8 CTF: Containment breach'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I find every way a container setup could let a sample out, and fix it?
- Can I tell what a macro would download, without running it?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Audit an unsafe Compose file line by line and sort its problems by risk.
- Write a safe Compose file that still does its job.
- Decode a macro's hidden download address and file name from olevba's output.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam forwards two files from the client.

> First, the "malware sandbox" their contractor built on a shared laptop. They want to start using it on Monday. I want to know every way it could hurt them before anyone types `docker compose up`. Second, the "invoice" that started all this. Their mail filter kept a copy. Tell me where it would have downloaded from and what it would have saved, without opening it.

Both files are in `/workspace/week08/ctf`. Both are harmless: the sandbox file uses fake image names, so it could not start even if someone tried, and the invoice is a **training sample** written for this unit, whose download address ends in `.invalid` and can never be reached. Treat them as real anyway. That habit is the point.

Two rules:

- **Do not run** `case08/docker-compose.unsafe.yaml`. Read it. It is evidence.
- **Never open** `invoice-0815.docm` in Word or LibreOffice. Read its macro with `olevba`.

Five flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 8 workbench. The case files are read-only in `/workspace/week08/ctf`; your own files go in `/workspace/week08-work`.

```bash
docker exec -it week08-workbench bash
cd /workspace/week08/ctf
cat README.txt
audit-check --help
macro-check --help
compose-check --help
```

## Part A: the sandbox (600 points)

Read the file with line numbers. It is 30 lines long:

```bash
cat -n case08/docker-compose.unsafe.yaml
```

Then see what `compose-check` thinks of it:

```bash
compose-check case08/docker-compose.unsafe.yaml
```

`compose-check` lists problems by setting, not by line, and some lines cause more than one problem. Your job is to read every line yourself and sort the dangerous ones into three groups. Each line belongs to one group only.

| Flag | Points | Group | What belongs in it | Check with |
|------|--------|-------|--------------------|------------|
| Containment breach: way out | 100 | `network` | lines that connect samples to the real internet or open the sandbox to others | `audit-check network LINES` |
| Containment breach: evidence | 200 | `handling` | lines that damage the evidence or run samples with nobody watching | `audit-check handling LINES` |
| Containment breach: jailbreak | 300 | `escape` | lines that give a sample power over the host machine | `audit-check escape LINES` |

`LINES` is a comma-separated list of line numbers as `cat -n` shows them, in any order, for example:

```text
audit-check network 4,9
```

Every answer gives a flag, but only the exact set of lines scores. A wrong flag just means "look again": a line is missing, or one is in the wrong group.

Intel from the case team:

- "For each line ask: if the sample ran here, what could it reach, change or control? The host, the internet, or the evidence?"
- "Comments and names are not problems. Settings are."
- "A line can look harmless on its own. `dns:` and `ports:` are both worth a second look."

### Unscored: write a safe copy

Make your own fixed version, `safe-compose.yaml`, in your work folder. There is no editor in the workbench, but `/workspace` is the repository's `workspace` folder on your laptop, so you can edit the file there with any text editor (VS Code, Notepad, TextEdit) and check it in the workbench:

```text
cp /workspace/week08/ctf/case08/docker-compose.unsafe.yaml /workspace/week08-work/safe-compose.yaml
compose-check /workspace/week08-work/safe-compose.yaml
```

Keep `name: case08`. The sandbox must still do its job: it needs the samples (read-only) and somewhere to write reports, and the dashboard may still show reports, but only to your own laptop. Fix until `compose-check` says `SAFE`, and bring it to the debrief. Still never run it.

## Part B: the invoice (400 points)

Read the macro without opening the document:

```bash
olevba invoice-0815.docm
```

`olevba -c` prints only the code, which is easier to save and search:

```bash
olevba -c invoice-0815.docm
```

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| The invoice: download | 200 | Where would the macro download from? Give the full address. | `macro-check url ADDRESS` |
| The invoice: dropped file | 200 | What file name would it save the download as? Name only, no folder. | `macro-check drop NAME` |

Intel from the case team:

- "Start with the table at the end: what makes it run, and what does it reach for?"
- "The address is built in pieces and glued together with `&`. Find where each piece comes from."
- "`olevba --deobf` will not undo all of it: this macro has its own little helper function. Read what it does, then do the same by hand, in Python or in CyberChef (worksheet Part 6)."
- "`Chr(46)` is one character too. Look it up."

`macro-check` ignores upper and lower case in the host and the file name, and ignores a folder in front of the file name.

## Your containment report

Write it as if the client will read it on Monday:

- every dangerous line, its group, what it would let a sample do, and your fix
- your `safe-compose.yaml` and `compose-check`'s verdict on it
- the invoice: how it starts, what it would download, where it would save it, and which `olevba` rows told you
- the IOCs you would give the client's mail and web filters

## Rules

- Do not run the unsafe Compose file. Never open the `.docm` files in Office.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

## Field notes

For each flag, write:

- the command that showed it, and the line of output that proves it
- for each audit line: what it allows, and the safe replacement
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain which single line of the unsafe file you would fix first, and why. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Read a Compose file before you run it, every time.
- Keyword tables point; the code decides.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
