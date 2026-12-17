---
title: 'Week 9 CTF: Shrink-wrapped'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I repair and unpack a UPX file whose label was filed off, with no banner to help?
- Can I find a sample's key and decode its configuration without running it?
- Can I peel a layered shell command without pasting it into a shell?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Find changed UPX markers by offset, repair them exactly and verify the unpack by hash.
- Recover an XOR key with FLOSS or Ghidra and decode a base64 and XOR configuration in CyberChef.
- Decode a crontab line layer by layer (base64, gzip, base64 of an XOR) to the address it fetches.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam forwards two files from the client's server.

> One line in their `/etc/crontab` runs a long base64 command every 20 minutes. And there is a file in `/var/tmp` called `.kworker-update` that their scanner passed as clean. The scanner unpacks UPX before it looks. This file says it isn't UPX. I think someone shrink-wrapped GhostBeacon and filed the label off. Put the label back, unwrap it, read its config, and tell me what that cron line fetches.

Both files are in `/workspace/week09/ctf`. Both are **training samples** written for this unit: every server name ends in `.invalid` and can never be reached. Treat them as real anyway:

- **Do not run** `kworker-update`. It is not executable on purpose. This sprint is static only.
- **Never paste** any part of `crontab.txt` into a shell. Read it, and decode it in CyberChef or Python.

Five flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`. You get each flag from `case-check`, which turns your answer into a flag. Only the right answer gives a flag the scoreboard accepts, so a wrong flag just means "look again".
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 9 workbench. The case files are read-only in `/workspace/week09/ctf`; work on copies in `/workspace/week09-work`. Ghidra is at <http://localhost:3070> and CyberChef at <http://localhost:3071>.

```bash
docker exec -it week09-workbench bash
cd /workspace/week09/ctf
cat README.txt
case-check --help
```

Start the way the worksheet taught you: copy, hash, and log before you change anything.

```bash
cp kworker-update /workspace/week09-work/
sha256sum kworker-update /workspace/week09-work/kworker-update
```

## Part A: the label (300 points)

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the label | 100 | All four `UPX!` markers in `kworker-update` were overwritten with the same 4 characters. What are they? | `case-check marker TEXT` |
| Shrink-wrapped: unwrapped | 200 | Repair the markers and unpack it. What is the SHA-256 of the unpacked file? | `case-check unpacked HASH` |

Intel from the case team:

- "No banner this time: `strings | grep -i upx` finds nothing. Worksheet Part 5 told you where the first marker always sits."
- "Find the first one, then search the whole file for the same 4 characters."
- "`upx -t` tells you which check fails. Keep going until it says `[OK]`, and put all four back before `upx -d`."
- "Only an exact repair gives the right hash. If your hash is wrong, compare your repaired file with the original using `cmp -l`: only 12 bytes should differ (the `!` already matches)."

## Part B: what is inside (500 points)

Work on the unpacked file only.

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the key | 200 | GhostBeacon unlocks its config with an 8-character key. What is it? | `case-check key KEY` |
| Shrink-wrapped: the server | 300 | Decode the config. What is the C2 server name? | `case-check c2 NAME` |

Intel from the case team:

- "Week 6's habits work again now that it is unwrapped: FLOSS first, then Ghidra."
- "Version 3 keeps its config as one long base64 line. Base64 outside, XOR inside, like the third note in `layers`."
- "The config reads like `c2=...;path=...;camp=...`. If you see that shape, your key is right."

## Part C: the cron line (200 points)

| Flag | Points | Question | Check with |
|------|--------|----------|------------|
| Shrink-wrapped: the delivery | 200 | What full address does the crontab line download from? | `case-check drop URL` |

Intel from the case team:

- "Only one line is not a normal system job. Read it from right to left: what does each command after a `|` do to the text?"
- "In CyberChef, each `|` becomes one recipe step. Then read what comes out: it has another layer inside, and the key is right there."
- "Copy the blob carefully: one missing character breaks base64."

## Your case notes

Write them as if Sam will paste them into the client report:

- the hashes: the file as received, your repaired copy and your unpacked copy, and which is which
- how the label was hidden, and the exact repair (offsets, bytes before and after)
- GhostBeacon v3's config: every field, and how you decoded it
- the crontab line: each layer, in order, and the address it would fetch
- the IOCs you would give the client: names, address, file paths, hashes

## Rules

- Never run `kworker-update`. Never paste the cron line into a shell.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

## Field notes

For each flag, write:

- the command or CyberChef recipe that showed it, and the line of output that proves it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain why the client's scanner passed this file, and what one change to their scanner would have caught it. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Work on copies, hash before and after every change, and never run the sample.
- One CyberChef step per layer, outside first.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
