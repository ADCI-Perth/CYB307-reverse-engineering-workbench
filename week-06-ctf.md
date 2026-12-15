---
title: 'Week 6 CTF: First contact'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I answer a client's questions about a suspicious program without running it?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Triage a stripped, optimised training sample with static tools only.
- Find a beacon interval, a persistence path, a config key and a campaign ID.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam forwards the client's email.

> The file our client found is in your ctf folder. We call it GhostBeacon. Their incident team has four questions and they want answers today, before anyone decides whether to run it. Same routine as this morning: hash it, read it, list what it asks for, check each lead in Ghidra, and write it all on a triage card.

*GhostBeacon* is a **training sample** written for this unit. It looks and behaves like simple Linux malware (a "backdoor" that calls home), but it is harmless: its server names end in `.invalid`, so they can never be reached on the real internet, and it writes nothing outside `/tmp/.gb-training`. Treat it as if it were real anyway. That habit is the point.

Four flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 6 workbench, in your own folder `/workspace/week06-work`. The sample is read-only in `/workspace/week06/ctf`.

```bash
docker exec -it week06-workbench bash
cd /workspace/week06/ctf
cat README.txt
case-check --help
```

**Static only.** `ghostbeacon` is not executable, and you do not need it to be. Do not change its permissions and do not try to run it. Every answer can be found by reading the file: `sha256sum`, `file`, `strings`, `floss`, `nm -D`, `readelf`, `objdump`, `capa`, `r2`, Ghidra (<http://localhost:3070>) and CyberChef (<http://localhost:3071>).

`ghostbeacon` is **stripped**: unlike `updater`, its own functions have no names. Ghidra calls them `FUN_` plus their address. Start from `entry`, follow the call to `main` (the first argument of `__libc_start_main`), and rename functions as you work out what they do (right-click → **Rename Function**).

## The client's four questions

Each answer gives a flag through `case-check`. A wrong answer also gives a flag, but the scoreboard will not accept it: that just means "look again".

| Flag | Points | Question | Check with | Intel from the case team |
|------|--------|----------|------------|--------------------------|
| First contact: heartbeat | 100 | How many seconds does GhostBeacon wait between beacons, before its random extra? | `case-check interval SECONDS` | "Its imports include `sleep`, `rand` and `srand`. Find the call to `sleep` and work out what its argument is made of." |
| First contact: foothold | 100 | Where would GhostBeacon install itself, from the home folder (`~/...`)? | `case-check persist ~/PATH` | "`strings` shows the text of a systemd unit file, but not where it goes. Where does a user's own systemd unit live? FLOSS might know." |
| First contact: the key | 200 | GhostBeacon unlocks its config with an 8-character key. What is it? | `case-check key KEY` | "capa says *encode data using XOR (2 matches)*. One match makes the key; the other uses it. Do not trust a string until you have seen the code that makes it." |
| First contact: who sent it | 300 | Decrypt GhostBeacon's config. Which campaign ID does it report? | `case-check camp ID` | "The config is a block of scrambled bytes in `.rodata`, XORed with the key, the key repeating every 8 bytes. Copy the bytes from Ghidra; CyberChef can do the rest." |

Tips:

- `capa -v` gives the address of every match. In Ghidra, press **G** and type the address.
- In Ghidra, the bytes a loop reads from are often shown as `DAT_` plus an address. Double-click it to see the bytes in the Listing, then select them, right-click, **Copy Special → Byte String**.
- In CyberChef, **XOR** takes the key as **HEX** or **UTF8**: pick the one that matches what you have.
- A path "from the home folder" starts `~/`. `case-check` also accepts `$HOME/...` or `/home/NAME/...`.

## Your triage card

Fill in a second copy of the triage card for GhostBeacon as you go:

- hashes, file type, stripped or not
- the strings that look like a disguise, a network message or a file to write
- the imports and capa capabilities that matter, each with an address you checked in Ghidra
- your four findings, and how you found each one
- what you would watch for when it runs (that is next week)

## Rules

- Never run the sample, and never upload it anywhere. To look it up, search by its hash only.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

## Field notes

For each flag, write:

- what you looked at, and the address, section or instruction that mattered
- what you decoded or worked out, and how you checked it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you found the key: which tool gave you a lead, and what in the code proves it. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Start from the leads (imports, FLOSS, capa addresses), then prove each one in the code.
- A string from a tool is a clue; the code that makes it is the evidence.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
