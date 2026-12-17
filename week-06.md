---
title: 'Week 6: Case File 06 - First contact'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- How do I find out what an unknown program does without running it?
- Which tools do I use, in what order, and what does each one miss?
- How do I write it down so that someone else can act on it?
- Can I answer a client's questions about a suspicious program without running it?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Follow a fixed triage order from hashes to Ghidra.
- Record a sample's hashes and explain how to look them up safely.
- Find plain strings with strings, and stack and decoded strings with FLOSS.
- Read imports, sections and capa capabilities, and check capa's addresses in Ghidra.
- Decode an XOR-encoded string with CyberChef.
- Fill in a triage card with evidence, confidence and a next step.
- Triage a stripped, optimised training sample with static tools only.
- Find a beacon interval, a persistence path, a config key and a campaign ID.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## The process that was not a kernel thread

Sam puts a USB stick on the desk.

> A client found a process called `kworker/0:1` on one of their Linux servers. It looked like a kernel thread, but it was not. Their admin copied the file to us. Before anyone runs anything, we find out what it is from the outside. Hash it, read it, list what it asks the system for, and write it down. That card is what the incident team reads first.

Until now you have read and changed programs you were told about. This week you meet an **unknown** file and **triage** it: a fixed order of quick checks that turns "a strange file" into a one-page summary. Everything today is **static analysis**: you read the file, you never run it. The worksheet practises the routine on `updater`, a small in-house program that acts like a software updater. The sprint uses the same routine on the client's sample.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Safe start | 4 min |
| 1 | Identify: hashes and file type | 6 min |
| 2 | Strings: text in plain sight | 6 min |
| 3 | FLOSS: text that is built or decoded | 7 min |
| 4 | Imports and sections | 6 min |
| 5 | capa: from imports to capabilities | 7 min |
| 6 | Ghidra: check capa's lead | 10 min |
| 7 | The triage card | 4 min |

## Part 0: Safe start (4 min)

Week 6 runs the workbench, Ghidra and CyberChef together (about 4.25 GB of memory). Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 6
docker exec -it week06-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week6
docker exec -it week06-workbench bash
```

Ghidra is at <http://localhost:3070> and CyberChef at <http://localhost:3071>. The workbench has **no route to the internet** this week, on purpose: a suspicious file should never be able to reach anything.

Inside the workbench, make a folder for your own files, copy in a blank triage card, and look at the sample:

```bash
mkdir -p /workspace/week06-work
cd /workspace/week06-work
cp /workspace/week06/lesson/triage-card.md .
ls -l /workspace/week06/lesson/
```

Open `triage-card.md` in a text editor on your laptop (it is in the `workspace/week06-work` folder of the repository). Fill it in as you go.

The samples are **not executable**: their permissions have no `x`. Keep it that way. Do not `chmod +x` them, and do not copy them anywhere they could run. You do not need to run anything today, and on a real case running a sample too early can warn the attacker, damage the machine, or destroy evidence.

![The triage order used all day. Cheap checks from the outside come first, and each step tells you where to look in the next one. Static only: nothing runs.](fig/triage-flow.png){alt='Eight boxes joined by arrows, left to right: 1 Hash (sha256sum, md5sum), 2 Type (file), 3 Strings (strings), 4 Hidden strings (floss), 5 Imports and sections (nm -D, readelf -S), 6 Capabilities (capa), 7 Ghidra (from capa&#39;s address), 8 Triage card (highlighted). A bar underneath runs from seconds, from the outside, to minutes or hours, reading the code. A note says static only: nothing runs.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Read the permissions of `updater` in the `ls -l` output. Who can read it, and who can run it? Give two reasons an analyst looks at a file statically before anyone runs it.

:::::::::::::::: solution

`-rw-r--r--`: the owner (root) can read and write it, and everyone else can only read it. Nobody can run it: there is no `x` anywhere. Reasons to look statically first: running an unknown file can do real harm (delete or encrypt files, spread, steal data); it can tell the attacker someone is looking (a call home from a new address); it can change or destroy evidence; and some samples behave differently, or do nothing, when they notice an analysis machine. Static analysis is also quick, and tells you what to watch for when you do run it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Identify: hashes and file type (6 min)

Work in the lesson folder. It is read-only, which is what you want for evidence.

```bash
cd /workspace/week06/lesson
sha256sum updater
md5sum updater
file updater
```

A **hash** is a fingerprint of every byte in the file. Change one byte and the hash changes completely. Reports and threat-sharing sites name samples by their SHA-256.

::::::::::::::::::::::::::::::::::::: challenge

## Q2

Copy your SHA-256 and MD5 onto the triage card (do not retype them: copy and paste). Why do reports use SHA-256 as the sample's ID, and MD5 only for matching older reports?

:::::::::::::::: solution

Your own values go on the card (they differ between builds, so there is no single right value). SHA-256 is the ID because it is long (256 bits) and nobody can make two different files with the same SHA-256. MD5 is broken: people can make two different files with the same MD5 on purpose, so it cannot prove which file you had. Older reports and some tools still list MD5, so it is kept for matching, not as proof.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q3

What does `file` tell you about `updater`: its format, CPU, how it is linked, and whether it is stripped? Why is "dynamically linked" and "not stripped" good news for an analyst?

:::::::::::::::: solution

`ELF 64-bit LSB executable, x86-64 ... dynamically linked ... not stripped`: a Linux program (ELF), 64-bit, for x86-64 processors, little-endian. Dynamically linked means it loads its library functions (from libc) when it starts, so the file has to list the names of those functions: you can read its imports. Not stripped means the symbol table is still there, so its own functions keep their names (`main`, `decode_licence_host`), which makes Ghidra much easier to read. Most real malware is stripped; this one is a gentle start.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Before you spend an hour on a sample, you check whether someone else already has. Sites such as VirusTotal and MalwareBazaar let you **search by hash**. If the hash is known, you may get a name, a family and other analysts' reports in seconds.

Never upload a client's file to a public site. Anything you upload can be downloaded or read by other subscribers, it may hold the client's own data (names, passwords, internal addresses), and the attacker may watch those sites to learn that they have been found. Search by hash; upload only files you own and are allowed to share.

::::::::::::::::::::::::::::::::::::: challenge

## Q4

Your manager says "just throw it on VirusTotal". What do you do instead, and why? If the hash search finds nothing, what does that tell you (and what does it not tell you)?

:::::::::::::::: solution

Search for the **SHA-256** instead, without uploading the file. An upload shares the client's file with every subscriber to that site, may expose the client's data inside it, and can tell the attacker that they have been found. If the search finds nothing, you only know that nobody has submitted this exact file. It does not mean the file is safe: a new or targeted sample, or one changed by a single byte, has a new hash. (Today's samples are in-house, so they are not on any site.)

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Strings: text in plain sight (6 min)

`strings` prints every run of printable bytes. `-n 8` keeps runs of 8 or more characters, which hides most of the noise.

```bash
strings -n 8 updater | grep -i sysupdate
```

::::::::::::::::::::::::::::::::::::: challenge

## Q5

List what you found: a URL, a user agent, and a host name. What do the URL's `v=` and `os=` parts suggest the program sends to its server? Which of these would you put on the card as **network indicators**?

:::::::::::::::: solution

- URL: `http://updates.sysupdate.invalid/check?v=%s&os=%s`
- User agent: `SysUpdate/2.3.1 (+https://sysupdate.invalid/about)`
- Host: `updates.sysupdate.invalid`
- Also: `SysUpdate helper %s` and `SysUpdate helper %s on %s` (output formats).

`v=%s` and `os=%s` are filled in when the program runs, so it would send its **version** and the **operating system** name to the server. The URL, the host and the user agent all go on the card as network indicators: a defender can search proxy and DNS logs for them. Names ending in `.invalid` can never exist on the internet, which is how this unit keeps its samples harmless.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now look for file paths in `/tmp`, with a shorter minimum length:

```bash
strings -n 6 updater | grep tmp
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

You get only `/tmp/.syH`, which is not a sensible path. Why might a path show up in pieces? (Think about Week 5's stack strings: text built by instructions, a few bytes at a time. What instruction byte might the `H` be?)

:::::::::::::::: solution

The path is built on the stack by instructions, not stored as one string. At `-O0` the compiler writes 8 characters at a time with a `movabs` instruction, so `strings` sees the 8 bytes `/tmp/.sy` inside that instruction. The byte after them belongs to the next instruction: `0x48` (a prefix that starts many 64-bit instructions), which is the letter `H` in ASCII. That is why the fragment ends in `H`. The rest of the path is in another instruction, too short to show up.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: FLOSS: text that is built or decoded (7 min)

**FLOSS** (FLARE Obfuscated String Solver) goes further than `strings`. It finds **stack strings** (text built by `mov` instructions, as in Week 5) and **decoded strings** (text stored scrambled and unscrambled by the program's own code). It works this out by emulating small pieces of the code, never by running the program.

```bash
floss -q --only stack decoded -- updater
```

`-q` hides the progress bars, and `--only stack decoded` skips the plain strings you already have.

::::::::::::::::::::::::::::::::::::: challenge

## Q7

FLOSS prints two strings. Which one is the full version of Q6's fragment, and which one is new? Put both on the card, and write next to each how you found it.

:::::::::::::::: solution

- `/tmp/.sysupd.log` is a **stack string**: the full version of Q6's `/tmp/.syH`.
- `licence.sysupdate.invalid` is a **decoded string**: it is not in the file at all as text. FLOSS found code that decodes it.

On the card: `/tmp/.sysupd.log` under host indicators (FLOSS, stack string) and `licence.sysupdate.invalid` under network indicators (FLOSS, decoded string).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q8

The update server's name was in plain sight, but the licence server's name was hidden. Static analysis cannot read the author's mind, but give one reason a program might hide one name and not the other. Why does a hidden string deserve **more** of your attention, not less?

:::::::::::::::: solution

Possible reasons: the author wanted to hide that a second server exists (from quick scans, from users, or from security products that search for host names); the update server is meant to look normal, the other one is not; or the licence check is something the author did not want to be easy to find or change. Static analysis cannot say which. A hidden string deserves more attention because someone made an effort to hide it. Normal programs rarely hide a server name, so it is often the most interesting thing in the file.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Imports and sections (6 min)

A dynamically linked program lists the library functions it needs: its **imports**. They tell you what the program asks the system for. `nm -D --undefined-only` lists them (each `U` line is one import).

```bash
nm -D --undefined-only updater
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

Sort the imports into three groups: **network** (finding and connecting to a server), **files**, and **text and output**. Which functions you might expect from an updater are **missing**? (Hint: how would it send or receive data?) What does that suggest it actually does with the network?

:::::::::::::::: solution

- **Network:** `getaddrinfo` (look up a name), `freeaddrinfo`, `socket`, `connect`, `close`.
- **Files:** `fopen`, `fgets`, `fclose`.
- **Text and output:** `printf`, `puts`, `snprintf`, `strcmp`, `strncmp`, `strcspn`.
- (`__libc_start_main` starts every C program.)

Missing: `send`, `recv` (or `write` and `read` on the socket). It can connect to a server, but it has no import to send a request or read a reply. So it most likely only checks whether a server is **reachable** (connect, then close). It reads a file but imports nothing that writes one.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Sections are the parts of the file: code, read-only data, writable data.

```bash
readelf -S -W updater
```

::::::::::::::::::::::::::::::::::::: challenge

## Q10

Give the start address of `.text`, `.rodata` and `.data`. Which section holds the program's code, and which holds constant data such as text? Packed or encrypted programs often have strange section names, very few imports and almost no strings: does `updater` look packed?

:::::::::::::::: solution

`.text` starts at `0x401110`, `.rodata` at `0x402000`, `.data` at `0x404000`. `.text` holds the code; `.rodata` holds constant data, such as text and the scrambled licence bytes; `.data` holds variables that can change. It does not look packed: the section names are the normal ones that `gcc` makes, it has a readable list of imports, and plenty of plain strings. A packed file usually has few strings, very few imports (often just enough to unpack itself) and sometimes odd section names. Unpacking comes later in the unit.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: capa: from imports to capabilities (7 min)

**capa** reads the code (not just the import list) and matches it against hundreds of rules written by analysts. Each match is a **capability** with a plain name, and many are tagged with a **MITRE ATT&CK** technique: the shared list of attacker behaviours that reports use.

```bash
capa updater
```

::::::::::::::::::::::::::::::::::::: challenge

## Q11

capa lists four capabilities. Name them. For each, give one import from Part 4 that backs it up. Which ATT&CK technique does capa report, and what does it mean in plain words?

:::::::::::::::: solution

| Capability | Backed by |
|---|---|
| resolve DNS | `getaddrinfo` |
| connect socket | `socket`, `connect` |
| read file on Linux | `fopen`, `fgets` |
| get Linux distribution | `fopen` on `/etc/os-release` (the path is in `strings`), and the `os=` part of the URL |

ATT&CK: **System Information Discovery (T1082)**: the program collects facts about the computer it runs on (here, which Linux it is).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


`-v` (verbose) shows **where** each rule matched:

```bash
capa -v updater 2>&1 | grep -A5 '^connect socket'
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

At which address did `connect socket` match? capa is a lead, not proof: rules can match code that never runs, or miss code they do not know. What would you check in Ghidra before you write "connects to a server" on the card?

:::::::::::::::: solution

`0x4013B0`. Before writing "connects to a server", check in Ghidra that the code at that address really calls `connect`, which host and port it connects to, and that something calls that function (so the code is not dead). Also note what capa did **not** find: no rule for sending or receiving data, which agrees with the missing imports in Q9.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: Ghidra: check capa's lead (10 min)

Open Ghidra at <http://localhost:3070>. **File → Import File**, choose `/workspace/week06/lesson/updater`, open it and let it analyse with the defaults. Ghidra reads the file; it does not run it.

Press **G** (Go To), type `4013b0` and press Enter. The Listing jumps to capa's address, and the Decompile window shows the function around it.

::::::::::::::::::::::::::::::::::::: challenge

## Q13

Which function is capa's address in? Read its decompiled C: which imports does it call, in what order, and what does it return? Who calls it (right-click the function name, **References → Show References to**)?

:::::::::::::::: solution

`0x4013b0` is inside `server_reachable`. It calls `getaddrinfo` (look up the host name it was given, on port 443), `socket`, `connect`, then `close` and `freeaddrinfo`. It returns 1 if the connection worked and 0 if not. Nothing is sent. `main` calls it twice: first with `updates.sysupdate.invalid`, and only if that works, with the decoded licence host. If either fails, it prints "No update server reachable. Nothing to do." So capa's lead is true, but the full story is "checks whether two servers answer", not "talks to a server".

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


`updater` is not stripped, so its function and data names survived. List the ones about the licence:

```bash
nm updater | grep -i licence
objdump -d -M intel --disassemble=decode_licence_host updater
```

`t` is a function in `.text`; `r` is read-only data in `.rodata`. In Ghidra, click `decode_licence_host` in the **Symbol Tree** to read the same function decompiled.

::::::::::::::::::::::::::::::::::::: challenge

## Q14

Read the loop in `decode_licence_host`. Where does it read each byte from, what does it do to it (look for `xor eax,0x41`), where does it write the result, and how many bytes does it handle (the `cmp` with `0x18` and the `jbe` after it)?

:::::::::::::::: solution

Each time round, it reads one byte from `0x4020a0` plus the counter (`licence_enc`, in `.rodata`), XORs it with `0x41`, and writes it to the buffer it was given (the counter is the offset). The counter starts at 0 and the loop runs while it is at most `0x18` (24), so 25 bytes. After the loop it writes a 0 byte, to end the string.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now decode the bytes yourself. Dump the read-only data and find the line that starts at the address of `licence_enc`:

```bash
objdump -s -j .rodata updater
```

Copy those 25 bytes (the line at `4020a0` and the start of the next one) as hex. In Ghidra you can instead select them at `licence_enc` in the Listing, right-click, **Copy Special → Byte String**. In CyberChef (<http://localhost:3071>), paste them into **Input**, add **From Hex**, then **XOR** with the key `41` and the key type **HEX**.

::::::::::::::::::::::::::::::::::::: challenge

## Q15

What does CyberChef show? Does it match one of FLOSS's strings? FLOSS already told you the answer: why is it still worth finding the decoding loop and doing it yourself?

:::::::::::::::: solution

`licence.sysupdate.invalid`, the same as FLOSS's decoded string. Doing it yourself turns "a tool said so" into evidence: you can give the address of the encoded bytes, the key and the function that decodes them. It also works when FLOSS fails: FLOSS can miss strings when the decoding is more complex or spread out, and then your own CyberChef recipe is the only way in. (The scrambled bytes even show up in `strings` as punctuation: XOR with `0x41` turns lower-case letters into symbols.)

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 7: The triage card (4 min)

Finish `triage-card.md` in your work folder. Write what you saw and **where** you saw it (tool, address, section). Mark guesses as guesses.

::::::::::::::::::::::::::::::::::::: challenge

## Q16

In two or three sentences, say what `updater` probably does, for a reader who is not a reverse engineer. Give your confidence (low, medium or high) and why. Then name one thing static analysis could not tell you, that you would check by running it safely next week.

:::::::::::::::: solution

Example: "`updater` looks like a small update helper. It works out which Linux it is running on, then checks whether it can connect to two servers: a visible update server and a hidden licence server, whose name it decodes at run time. It has no code to send or receive data and no code to write files, so it appears to only check whether the servers are there." Confidence: **medium to high**. Every claim is backed by imports, strings and code read in Ghidra, but nothing has been seen running. Not known yet: what it prints and does when the servers answer, whether it ever writes `/tmp/.sysupd.log`, and what a real run looks like on the network. Next week's safe run, in a fake internet, can check each one.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is **First contact**: the client's sample, *GhostBeacon*, with the same routine and four questions from the client. Read `/workspace/week06/ctf/README.txt` first. You will need:

- `sha256sum`, `file`, `strings` and `floss` to see what it hides
- `nm -D` and `capa -v` to find what it can do, and where
- Ghidra to check each lead, and CyberChef to decode what you find
- `case-check` to turn each finding into a flag

## Field notes

For each finding, write:

- what you saw, and the tool and address or section where you saw it
- what it means, and whether it is a fact or a guess
- one dead end, if you had one

## CTF challenge: First contact {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam forwards the client's email.

> The file our client found is in your ctf folder. We call it GhostBeacon. Their incident team has four questions and they want answers today, before anyone decides whether to run it. Same routine as this morning: hash it, read it, list what it asks for, check each lead in Ghidra, and write it all on a triage card.

*GhostBeacon* is a **training sample** written for this unit. It looks and behaves like simple Linux malware (a "backdoor" that calls home), but it is harmless: its server names end in `.invalid`, so they can never be reached on the real internet, and it writes nothing outside `/tmp/.gb-training`. Treat it as if it were real anyway. That habit is the point.

Four flags. Every flag goes on the scoreboard.

### How it works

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

### The client's four questions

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

### Your triage card

Fill in a second copy of the triage card for GhostBeacon as you go:

- hashes, file type, stripped or not
- the strings that look like a disguise, a network message or a file to write
- the imports and capa capabilities that matter, each with an address you checked in Ghidra
- your four findings, and how you found each one
- what you would watch for when it runs (that is next week)

### Rules

- Never run the sample, and never upload it anywhere. To look it up, search by its hash only.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

### Field notes

For each flag, write:

- what you looked at, and the address, section or instruction that mattered
- what you decoded or worked out, and how you checked it
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you found the key: which tool gave you a lead, and what in the code proves it. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Static first: read the file, never run it, never upload a client's file.
- SHA-256 is the sample's ID. Search by hash.
- `strings` sees text in plain sight; FLOSS also finds text that is built or decoded.
- Imports and capa say what a program can do; Ghidra says whether it really does.
- Every line on the triage card says where it came from.
- Start from the leads (imports, FLOSS, capa addresses), then prove each one in the code.
- A string from a tool is a clue; the code that makes it is the evidence.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
