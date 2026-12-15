---
title: 'Week 7 CTF: Live fire'
teaching: 0
exercises: 60
---

::::::::::::::::::::::::::::::::::::: questions

- Can I find out what a sample does on the network and on the machine by running it safely?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Run a training sample under capture and trace in a fake internet.
- Find its server, the file it writes, its server's reply and a backup server held only in memory.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

## The brief

Sam forwards the client's second email.

> The new copy is in your ctf folder: GhostBeacon v2. New key, new servers, new campaign, so last week's card will not give you the answers. Their incident team wants four things today: which server it calls, what it leaves on the machine, what its server tells it to do, and whether it has a plan B. Run it in the lab, capture everything, and write it down.

*GhostBeacon* is a **training sample** written for this unit. It behaves like simple Linux malware (a backdoor that calls home), but it is harmless: its server names end in `.invalid`, so they can never be reached on the real internet, it checks in at most three times and then exits, and it writes only under `/tmp/.gb-training`. Treat it as if it were real anyway. That habit is the point.

Four flags. Every flag goes on the scoreboard.

## How it works

- **Flag format:** `CYB307{...}`.
- **Scoreboard:** [CTFd address: ask your lecturer] (on the campus network). One account per team; pick a clean team name. The scoreboard is just for fun and is not graded.
- **Where to work:** inside the Week 7 workbench, in your own folder `/workspace/week07-work`. The sample is read-only in `/workspace/week07/ctf`.

```bash
docker exec -it week07-workbench bash
cd /workspace/week07/ctf
cat README.txt
live-check --help
```

**Capture first, then run.** Same order as Part 6 of the worksheet. Set a short name for the ctf folder, start the capture, run v2 under `re-trace`, then stop the capture. A run takes about 20 to 25 seconds: wait for the prompt.

```bash
C=/workspace/week07/ctf
cd /workspace/week07-work
sudo tcpdump -i eth0 -w v2.pcap -U 2>/dev/null &
sleep 2
re-trace $C/ghostbeacon-v2 2> v2-trace.txt
sleep 1
sudo pkill tcpdump
```

Now you have three records of one run: `v2.pcap` (the wire), `v2-trace.txt` (the system calls) and the fake internet's log (`/workspace/week07-fakenet/fakenet.log`). Run it again whenever you need to: each run is the same. For the last question you will also need `re-debug`.

## The client's four questions

Three answers give a flag through `live-check`. A wrong answer also gives a flag, but the scoreboard will not accept it: that just means "look again". The fourth flag is in the server's reply: submit it as it is.

| Flag | Points | Question | Check with | Intel from the case team |
|------|--------|----------|------------|--------------------------|
| Live fire: phone home | 100 | Which server name does GhostBeacon v2 look up? | `live-check dns NAME` | "Every name it asks for is a DNS query on the wire, and a line in the fake internet's log." |
| Live fire: footprint | 100 | What file does it write on the machine? Give the full path. | `live-check drop /FULL/PATH` | "Week 6's foothold was where a real one *would* go. Today we want where this one *did* write. A file opened to be created says `O_CREAT`." |
| Live fire: orders | 200 | The fake C2 answers every check-in. What did it send back? | submit the flag in the reply | "A capture holds both sides of a conversation. `tshark` can follow a TCP stream and print it as text." |
| Live fire: plan B | 300 | v2 carries a backup server that it never uses in this lab. Name it. | `live-check backup NAME` | "The backup is not in `strings` and never goes on the wire, because the main server always answers here. But the whole config is decrypted in memory before it is split into pieces. Which import splits text at a `;`?" |

Tips:

- `tshark -Y` filters you met today: `dns.flags.response == 0` (DNS questions), `http.request` (web requests), `tcp.flags.syn == 1 && tcp.flags.ack == 0` (new connections).
- `-T fields -e tcp.stream` gives the stream number of each packet; `-q -z follow,tcp,ascii,N` prints stream `N` as text.
- `grep` the trace for the calls you care about. A full path is in the `openat(...)` line itself.
- In `re-debug`, `break` can take the name of a library function, not just the program's own. Stop there, and `x/s $rdi` prints the first argument as a string. Add `-ex 'gef config context.enable 0'` to batch commands to keep the output short.
- `live-check` ignores upper and lower case in server names, and a trailing dot.

## Your triage card, version 2

Take a copy of your Week 6 card and update it for v2:

- the C2 name, the path and the campaign you saw on the wire
- the file it wrote, the name it gave itself, the wait between check-ins
- what the server replied, and what that did to the program
- the backup server, and how you found it
- a "seen running" column next to each static finding: confirmed, wrong, or new

## Rules

- Run the sample only inside the Week 7 workbench, with `re-run`, `re-trace` or `re-debug`. Never copy it to your own machine.
- Capture first, then run.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

## Field notes

For each flag, write:

- the command that showed it, and the line of output that proves it
- whether static analysis (Week 6) could have found it, and how
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you found the backup server: why it never appeared on the wire, where you stopped the program, and what you read. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Three records of one run: the trace, the capture and the fake internet's log.
- Some values never go on the wire: read them from memory.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
