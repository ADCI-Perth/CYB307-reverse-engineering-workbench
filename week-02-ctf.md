---
title: 'Week 2 CTF: Evidence Locker'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I recover what is hidden in all three files?
- Which technique does each file need?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Repair a damaged file signature so the file opens again.
- Find and extract a second file format hidden inside a first.
- Carve a filesystem out of a firmware image and find what it hides.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Solo or pairs**

## The brief

Sam again. "The lab cleared the eight files. Now the hard ones: three items the contractor clearly *wanted* hidden. Get me what is inside them."

Three files, three flags. Every flag you recover goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). Use any team name you like (keep it clean). The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 2 workbench, in `/workspace/week02/ctf`, plus CyberChef at `http://localhost:3071`. Save anything you make in `/workspace`: on your laptop it appears in the repository's `workspace` folder.

```bash
docker exec -it week02-workbench bash
cd /workspace/week02/ctf
ls -l
```

## The files

| File | Points | Intel from the case team |
|------|--------|--------------------------|
| `evidence_photo.png` | 100 | "Our viewer refuses to open it. Says it is not an image." |
| `brochure.pdf` | 200 | "Opens fine as a PDF. Strangely large for one page, though." |
| `router_fw.bin` | 300 | "Firmware for the contractor's home router. He said he 'left himself a way back in'." |

There are no hints on this sheet. Everything you need was in today's lecture and worksheet.

## Rules of engagement

1. Work only on the three Week 2 files, inside your own lab. Never run them.
2. Any method counts: hex editing, carving, scripting, CyberChef. If it works, write down how.
3. Do not attack the scoreboard and do not share flags. Helping someone understand a technique is fine; handing them a flag is not.

## Your evidence log

::::::::::::::::::::::::::::::::::::: challenge

## Photo flag

and the bytes you changed:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Brochure flag

and the two formats the file contains:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Firmware flag

Firmware flag:

::::::::::::::::::::::::::::::::::::::::::::::::


## Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you got into the firmware: which offsets you found and how, what you carved out, and what the "way back in" was. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Firmware field note

Firmware field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- `file` reads only the start of a file; `binwalk` searches every offset.
- `dd` cuts bytes out of a file from a given offset.
- Write down offsets and steps, not just the flag.
- Never share flags; helping someone understand a technique is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
