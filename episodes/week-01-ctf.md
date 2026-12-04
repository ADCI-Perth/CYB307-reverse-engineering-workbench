---
title: 'Week 1 CTF: Crack the Vaults'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I open all three vaults on my own?
- Which technique does each vault need?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Recover the evidence code from each of the three Week 1 vaults.
- Record the one step that turned the silver vault's encoded bytes into the password.
- Write a field note explaining how you opened the gold vault.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Solo or pairs**

## The brief

Sam is back at your desk. "Bronze is done? Good. The case team needs the other two codes before the debrief. Clock's running."

Three vaults, three evidence codes. Every code you recover goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`. Each vault prints its flag when it accepts the right password.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). Use any team name you like (keep it clean). The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 1 workbench, in `/workspace/week01`, plus Ghidra at `http://localhost:3070`.

```bash
docker exec -it week01-workbench bash
cd /workspace/week01
ls -l
```

## The vaults

| Vault | Points | Intel from the case team |
|-------|--------|--------------------------|
| `vault_bronze` | 100 | "Version 1. The contractor did not try very hard." |
| `vault_silver` | 200 | "Version 2. Somebody read a blog post about hiding strings." |
| `vault_gold` | 300 | "Version 3. The password never touches the disk." |

There are no hints on this sheet. Everything you need was in today's lecture and worksheet.

## Rules of engagement

1. Attack only the three Week 1 vaults, inside your own lab.
2. Any reverse-engineering method counts: reading code, debugging, patching, scripting. If it works, write down how.
3. Do not attack the scoreboard and do not share flags. Helping someone understand a technique is fine; handing them a flag is not.

## Your evidence log

::::::::::::::::::::::::::::::::::::: challenge

## Bronze flag

Bronze flag:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Silver flag

and the one step that turned the encoded bytes into the password:

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Gold flag

Gold flag:

::::::::::::::::::::::::::::::::::::::::::::::::


## Field note (tie-breaker)

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you opened the gold vault: what you tried first, what failed, and the evidence that finally gave you the password. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: challenge

## Gold field note

Gold field note:

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Each vault needs a different technique, from `strings` to Ghidra to the debugger.
- Write down how you solved each vault, not just the flag.
- Never share flags; helping someone understand a technique is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
