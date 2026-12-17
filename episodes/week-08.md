---
title: 'Week 8: Case File 08 - Containment breach'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- How do I receive, store and hand over a sample so that nobody runs it by accident?
- How do I prove the file I analysed is the file I was given?
- Where is it safe to run a sample, and what can a bad container setup expose?
- How do I read a macro document without opening it?
- Can I find every way a container setup could let a sample out, and fix it?
- Can I tell what a macro would download, without running it?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Classify malware by type, delivery and family.
- Hash a sample and record it in a chain-of-custody log.
- Defuse and store a sample with chmod -x and an encrypted archive, and verify the round trip.
- Compare virtual machines, containers and sandbox services, including what each does not protect.
- Audit a Docker Compose file for settings that break containment.
- Read a macro document's code and keywords with oleid and olevba.
- Audit an unsafe Compose file line by line and sort its problems by risk.
- Write a safe Compose file that still does its job.
- Decode a macro's hidden download address and file name from olevba's output.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## Fix how we handle it

Sam has two emails from the client open.

> GhostBeacon got in through an emailed "invoice". And the contractor who built their "malware sandbox" in Docker has left them the most dangerous machine on their network. Before we analyse anything else, we fix how we handle it. Every sample gets a hash, a custody log and a locked box. Then we audit that sandbox, and we read the invoice without opening it.

Weeks 6 and 7 analysed GhostBeacon. This week is about everything **around** the analysis: how a sample arrives, how you prove it has not changed, how you store it so nobody runs it by accident, and where it is allowed to run. Nothing is run or debugged today. You will:

- sort malware into types, and place GhostBeacon and the invoice
- receive a sample: hash it, check its type, and write it into a **chain-of-custody** log
- defuse it and store it in an encrypted box, then prove nothing changed
- compare virtual machines, containers and sandbox services, honestly
- read a Docker Compose file the way an auditor does
- read a macro document with `oleid` and `olevba`, without ever opening it

| Part | What you do | Time |
|------|-------------|------|
| 0 | Start | 4 min |
| 1 | Malware types | 5 min |
| 2 | Receive a sample | 8 min |
| 3 | Defuse and store | 10 min |
| 4 | Where samples run | 5 min |
| 5 | Read a Compose file | 7 min |
| 6 | Macro documents | 8 min |
| 7 | Assessment 2 | 3 min |

## Part 0: Start (4 min)

Week 8 runs one small container, the workbench (about 1 GB of memory), on an internal network with no route out. There is no fake internet, no Ghidra and no debugger this week. Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 8
docker exec -it week08-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week8
docker exec -it week08-workbench bash
```

Inside the workbench, make a folder for your own files and work there:

```bash
mkdir -p /workspace/week08-work
cd /workspace/week08-work
```

The files are in `/workspace/week08` (read-only): `lesson/` for this worksheet, `ctf/` for the sprint, and `tools/` (`compose-check`, `audit-check`, `macro-check`, already on your PATH). Week 7's lab file is there too, read-only, at `/workspace/week08-examples/week07-compose.yaml`.

Two rules for the whole week:

- **Never run** `case08/docker-compose.unsafe.yaml` (the sprint file). It is evidence. Read it.
- **Never open** a `.docm` file in Word or LibreOffice. Read macros with `olevba`.

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Last week's workbench had the `SYS_PTRACE` permission and a fake internet next to it. This week's has neither. Why does a week where nothing runs need fewer permissions? Give the general rule in one sentence (hint: "least privilege").

:::::::::::::::: solution

The workbench needed `SYS_PTRACE` last week because `re-trace` (strace) and `re-debug` (gdb) attach to a running program, and the fake internet was there because the sample was going to run and look for its server. This week nothing runs or is debugged: we only read files, so neither is needed, and anything not needed is one less thing that can go wrong. The rule is **least privilege**: give a container (or a person, or a program) only the powers its job needs, and nothing "just in case".

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Malware types (5 min)

Malware is sorted by what it **does**. The words overlap, and most real samples are several things at once.

| Type | What it does |
|------|--------------|
| Virus | Infects other files; spreads when an infected file is run |
| Worm | Spreads itself over a network, with no user action |
| Trojan | Pretends to be something useful; does not spread by itself |
| Backdoor / RAT | Gives an attacker remote access or control (RAT: remote access trojan) |
| Bot | One of many infected machines that check in with a command-and-control (C2) server and take orders |
| Ransomware | Encrypts or steals data and demands payment |
| Dropper / downloader | Saves or fetches a second program (the payload) and starts it |
| Rootkit | Hides itself and other malware from the system and its tools |

Three separate questions: the **type** (what it does), the **delivery** (how it arrived, for example an email attachment), and the **family** (the name analysts give related samples, such as Mirai or WannaCry).

::::::::::::::::::::::::::::::::::::: challenge

## Q2

Use what you found in Weeks 6 and 7. Which types fit GhostBeacon, and why? Which do not fit, and why not?

:::::::::::::::: solution

GhostBeacon is a **backdoor** that behaves like a **bot**: it checks in with a C2 server, sends the machine's name and a campaign code, and reads orders from the reply (Week 7's `sleep=` and `order=` lines). It also disguises itself (`kworker/0:1`) and plans persistence, which is trojan-like behaviour: it pretends to be something normal. It is not a **virus** (it does not infect other files) and not a **worm** (it has no code to spread to other machines). It is not ransomware: it does not encrypt anything. And as a training sample, it never actually installs itself.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q3

The client says GhostBeacon arrived in an emailed "invoice" that "did something" when it was opened. Without reading it yet: what type would the invoice itself be, and what is its delivery method? Why is it useful to keep type, delivery and family apart in a report?

:::::::::::::::: solution

The invoice would be a **dropper or downloader**: its job is to get the next program (GhostBeacon) onto the machine. Its **delivery** method is an email attachment: a macro document that runs code when it is opened. Keeping the three apart makes a report clear and useful: "type" tells the reader what the program does, "delivery" tells them what to block (macro attachments, for example), and "family" lets them find other analysts' reports. One sample can be several types, and the same family can arrive in different ways.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Receive a sample (8 min)

The client's admin copied GhostBeacon off the server and sent it to us. It is in `lesson/incoming/`, exactly as it arrived. First, look before you touch:

```bash
ls -l /workspace/week08/lesson/incoming/
sha256sum /workspace/week08/lesson/incoming/ghostbeacon-v1
file /workspace/week08/lesson/incoming/ghostbeacon-v1
```

![The safe-handling path. Every sample takes the same steps in the same order, and the custody log and the hash follow it all the way. Nothing runs outside the isolated lab.](fig/safe-handling.png){alt='Seven boxes joined by arrows, left to right: 1 Receive (incoming/: as it arrived, do not run it, do not open it), 2 Hash (sha256sum: its ID, check it again after every move), 3 Log custody (custody-log.csv: who, when, from where, what changed), 4 Defuse (chmod -x: not executable, a speed bump, not a lock), 5 Encrypt and store (tar and openssl enc, password infected: stops accidents, not a secret), 6 Analyse in an isolated lab (highlighted; internal: true and a fake internet: no route out, never bridged, NAT or host), 7 Report (hashes, IOCs and the custody log: what you found and how you kept it safe). A bar underneath says the custody log has one line for every step that touches the sample, and the hash must match at every step. A red note says: nothing runs outside the isolated lab; never on your own machine, never on a bridged, NAT or host network, and never open a document in Office.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q4

Look at the permissions at the start of the `ls -l` line. What do the three `x` letters mean, and why is that a problem for a sample sitting in an analyst's folder? What does `file` say it is? Write down the SHA-256 hash: you will need it in Part 3. If your Week 6 card has the sample's hash, compare: is this the same file?

:::::::::::::::: solution

`-rwxr-xr-x`: the three `x` letters mean the owner, the group and everyone else may all **run** the file. A sample that arrives executable can be started by a double-click, a mistyped command or a script that runs everything in a folder. `file` says it is an `ELF 64-bit LSB executable, x86-64`, dynamically linked and stripped: a Linux program. Your hash is a 64-character hex string: copy it exactly. It should match the hash of the GhostBeacon v1 file from Week 6 (same file, byte for byte), if you recorded it then.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


A **chain of custody** is a record of everything that happened to a piece of evidence: who had it, when, where it came from, what was done to it, and where it is now. For samples, the hash is what ties each line of the log to the same file. Copy the empty log into your folder and look at its columns:

```bash
cp /workspace/week08/lesson/custody-log.csv .
cat custody-log.csv
```

Now add the first line. The first command saves the hash in a variable called `h`. The second writes one line: the time in UTC, the item, the hash, who sent it, who received it (`whoami` prints your user name in the workbench), what happened, and where it is now:

```bash
h="$(sha256sum /workspace/week08/lesson/incoming/ghostbeacon-v1 | cut -d' ' -f1)"
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ),ghostbeacon-v1,$h,client admin,$(whoami),received,incoming/" >> custody-log.csv
cat custody-log.csv
```

::::::::::::::::::::::::::::::::::::: challenge

## Q5

Why do we hash a sample **before** we do anything else with it? Why does the log use UTC rather than Perth time? What does `received_by` say, and what would you write there in a real case?

:::::::::::::::: solution

The hash is the sample's fingerprint. Taken first, it proves that everything you do later was done to the file as it arrived: if any later copy has a different hash, something changed it, and you know when. UTC is the same everywhere, so your log lines up with the client's logs, other analysts' logs and the times in captures, with no time-zone or daylight-saving mix-ups. In the workbench, `received_by` is `analyst` (the user name inside the container). In a real case you would write your own name or staff ID, so someone could ask you about it later.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q6

A month from now, a lawyer asks: "How do you know the file you analysed is the file that was on our server?" Which columns of your log answer that, and what else would you need from the client's side?

:::::::::::::::: solution

The `sha256` column ties every line to the same exact file, and `date_time_utc`, `received_from`, `received_by` and `stored_at` say who had it, when, and where it went next. Together they show an unbroken chain from the moment you received it. From the client's side you need the other end: who copied it off the server, when, from which path, and the hash they took at the time (ideally before it was sent). If their hash matches yours, the file you analysed is the file that was on the server.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Defuse and store (10 min)

Take a working copy, and make it not executable:

```bash
cp /workspace/week08/lesson/incoming/ghostbeacon-v1 .
chmod -x ghostbeacon-v1
ls -l ghostbeacon-v1
```

::::::::::::::::::::::::::::::::::::: challenge

## Q7

What changed in the permissions? `chmod -x` stops a double-click or a `./ghostbeacon-v1` by mistake. Name two ways a file could still be run or read by a program, even without the `x` bits. So is `chmod -x` a lock or a speed bump?

:::::::::::::::: solution

`-rwxr-xr-x` became `-rw-r--r--`: nobody may run it now, but everyone may still read it. Ways it can still be run or read: a program can be started through the loader (`/lib64/ld-linux-x86-64.so.2 ./file`) or an emulator, which only need to read it; a script is run by its interpreter (`bash file`, `python3 file`), which ignores the `x` bit; anyone with permission can `chmod +x` it straight back; and a document is never "run" anyway, it is opened by Word, which only needs to read it. So `chmod -x` is a **speed bump**, not a lock. Stronger steps: an encrypted box, a read-only folder mounted with `noexec`, and only ever running samples inside the lab.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now put it in a locked box: pack it with `tar`, then encrypt the package with `openssl enc` (AES-256, with `-pbkdf2` to turn the password into a key slowly, and a random salt). The password is `infected`. That is the industry habit: vendors and researchers swap samples in archives (usually 7-Zip or zip with AES) protected with the word `infected`. Everyone knows it. It is not there to keep a secret. Then delete the loose copies:

```bash
tar -czf ghostbeacon-v1.tgz ghostbeacon-v1
openssl enc -aes-256-cbc -pbkdf2 -salt -in ghostbeacon-v1.tgz -out ghostbeacon-v1.tgz.enc -pass pass:infected
rm ghostbeacon-v1 ghostbeacon-v1.tgz
file ghostbeacon-v1.tgz.enc
strings -n 8 ghostbeacon-v1.tgz.enc | grep -c kworker
```

In Week 6, `strings` found the `kworker/0:1` disguise in GhostBeacon. The last command counts how many lines of the box still contain `kworker`.

::::::::::::::::::::::::::::::::::::: challenge

## Q8

What does `file` say the box is, and how many `kworker` lines are left? If everyone knows the password, what does the box protect against? (Think about antivirus on the laptop, an email gateway, a backup tool, and a person who double-clicks.) Why do we not use ZipCrypto (the old zip password option) for this?

:::::::::::::::: solution

`openssl enc'd data with salted password`, and `0` lines with `kworker`: nothing readable is left. The box protects against **accidents**, not people: antivirus on the laptop will not quarantine or delete your evidence, an email gateway or backup tool will not scan it and flag (or open) it, search tools will not index it, and nobody can double-click it. That is why the password can be a word everyone knows. ZipCrypto, the old zip password option, is a weak cipher with known attacks, and it leaves the file names inside the archive readable. If you want a real secret (for example a client's private file), use AES-256 with a strong password you share separately. Vendors use 7-Zip or AES zip with `infected`; our lab image has `openssl` and `tar`, so we use those.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


A box is only useful if what comes out is what went in. Open it into a separate folder and check:

```bash
mkdir -p check
openssl enc -d -aes-256-cbc -pbkdf2 -in ghostbeacon-v1.tgz.enc -pass pass:infected | tar -xzf - -C check
sha256sum check/ghostbeacon-v1
ls -l check/ghostbeacon-v1
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

Compare the hash with the one in your log. Is it the same? Is the copy that came out executable, and why (what does `tar` keep)? If the hash were different, what would that tell you, and what would you do?

:::::::::::::::: solution

The hash is the same as the one in your log: the round trip changed nothing. The copy in `check/` is still `-rw-r--r--`, because `tar` stores each file's permissions and gives them back when it unpacks, and we packed it after `chmod -x`. If the hash were different, the file you have is not the file you received: a copy went wrong, or someone (or something) changed it. Stop, do not analyse it, write it in the log, and go back to the last copy whose hash matches.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Log what you did. This line leaves `received_from` empty (nobody sent it this time) and records the new place:

```bash
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ),ghostbeacon-v1,$h,,$(whoami),chmod -x and encrypted,week08-work/ghostbeacon-v1.tgz.enc" >> custody-log.csv
tail -n 1 custody-log.csv
```

::::::::::::::::::::::::::::::::::::: challenge

## Q10

The hash in the new line is the hash of what? (Not the box.) Why log the hash of the sample rather than of the box? Name one more event that should get its own line before this case is closed.

:::::::::::::::: solution

It is the hash of the **sample**, `ghostbeacon-v1` itself: the same `$h` as the first line. The sample is the evidence; the box is only packaging. The box's hash changes every time you encrypt (the salt is random), but the sample's hash must never change, so that is the one that links every line. Other events that need a line: every time the box is opened for analysis, copied to another machine or handed to another analyst, the analysis itself, and the end of the case (sample deleted or archived, and by whom).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 4: Where samples run (5 min)

When a sample does need to run (like Week 7), there are three common places. None of them is a perfect cage.

| | Virtual machine (VM) | Container (our labs) | Sandbox service (online or in-house) |
|---|---|---|---|
| Kernel | Its own: the guest has a separate kernel on a hypervisor | **Shared with the host**: the container is a fenced-off group of processes on your laptop's kernel | Usually a VM, run by someone else |
| An escape lands on | The hypervisor (a small, well-tested surface) | Your laptop's kernel and Docker | The provider's systems |
| Runs Windows samples | Yes, with a Windows guest | No (a Linux container runs Linux programs) | Usually yes |
| Undo after a run | Snapshot and revert | Throw the container away | Automatic |
| Cost | Gigabytes of memory, slow to start | Small and fast | Free or paid; your sample leaves your hands |

Our labs use containers because they fit on every student laptop within 5 GB, and our samples are harmless training samples written for this unit. For unknown real malware, analysts use a VM (often on a dedicated machine), because a container shares your kernel: one kernel bug or one bad setting, and the sample is on your host.

The network matters as much as the box:

- **Internal network** (`internal: true` in Compose; "host-only" in a VM): containers or VMs can talk to each other, with no route out. This is what our labs use.
- **A fake internet** on that network (Week 7): the sample finds "its" server, and we watch.
- **Never bridged** (the sample sits on your real network, next to your other devices), **never NAT** (the sample can reach the real internet through your laptop), **never the host's network**.
- A VPN or Tor does not make a run safe. It only changes where the sample's traffic comes out. The sample's traffic should not leave the lab at all.

::::::::::::::::::::::::::::::::::::: challenge

## Q11

For each case, pick a place and a network, and give one reason: (a) the GhostBeacon training samples in this unit; (b) a Windows sample from a real client incident; (c) a file you are not allowed to share outside your company. What does a public online sandbox do with what you upload?

:::::::::::::::: solution

- (a) GhostBeacon training samples: a **container** on an **internal** network with a fake internet, like our labs. They are harmless, written for this unit, and fit on a laptop.
- (b) A real Windows sample from an incident: a **VM** with a Windows guest, on a host-only or internal network with a fake internet, taken from a clean snapshot and reverted afterwards, ideally on a machine kept for analysis. A Linux container cannot run it, and a real sample may try to escape.
- (c) A file you may not share: your own **VM or in-house sandbox**. Not a public sandbox: anything you upload can be downloaded or read by other users of the service, it may hold the client's own data, and the attacker may watch those services to see if they have been found. A hash search is fine; an upload is a decision to share.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: Read a Compose file (7 min)

A Compose file says how containers run: what they can see, what powers they have, and which networks they join. Reading one is an audit skill. `compose-check` reads a Compose file (it never runs it) and reports settings that would let a sample escape, reach the real internet, or damage the evidence. Start with a file you trust, the one you used last week:

```bash
compose-check /workspace/week08-examples/week07-compose.yaml
grep -nE 'internal|cap_add|dns:|:ro' /workspace/week08-examples/week07-compose.yaml
```

The `grep` shows the safety lines with their line numbers (`-n`). To read the whole file, `cat -n` it.

::::::::::::::::::::::::::::::::::::: challenge

## Q12

What does `compose-check` say about the Week 7 lab, and what is its `NOTE` about? Using the `grep` lines, explain what each of these does for safety: `internal: true`, the `dns:` entry, `:ro` on `./bin`, and `cap_add` with `SYS_PTRACE`.

:::::::::::::::: solution

`compose-check` prints one `NOTE` (the workbench runs with `seccomp=unconfined`, which is only acceptable together with `SYS_PTRACE` for debugging) and then `SAFE`. Seccomp is a filter on which system calls a container may make; Week 7 switched it off so ptrace works under emulation on Apple Silicon. The lines:

- `internal: true`: the lab network has no route to the internet, or to your home or campus network.
- `dns:` the fake internet's address: every name the sample looks up goes to our own fake server, never to a real resolver.
- `./bin:/workspace/week07:ro`: the samples are mounted **read-only**, so nothing in the container can change or delete the evidence.
- `cap_add` with only `SYS_PTRACE`: one extra power, the one debugging needs, and nothing else.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q13

A classmate's network is "broken" in Week 7, so they change the workbench to `network_mode: host` "just for today". Explain to them what that line does, what a sample could then reach, and what to do instead.

:::::::::::::::: solution

`network_mode: host` puts the container straight onto the laptop's own network: no internal network, no fake internet. A sample could reach the real internet (its real C2 server), every device on the home or campus network, and services on the laptop that only listen locally. It also bypasses the lab's DNS, so the fake internet would see nothing. Instead: check the lab is really running (`docker ps` should show both Week 7 containers), restart the week with `make run-week7` or `.\re.ps1 run-week 7`, and ask for help. A "broken" lab is never fixed by opening it to the real network.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: Macro documents (8 min)

A `.docm` file is a Word document with **macros**: small VBA programs saved inside it. Some macros run by themselves when the document is opened, which is why macro documents have been a favourite delivery method for malware. You will never open one in Office in this unit. `oleid` gives a quick summary, and `olevba` pulls out the macro source and flags what it can do, without running anything.

`lesson/timesheet.docm` is a harmless macro document written for this unit. Read it:

```bash
oleid /workspace/week08/lesson/timesheet.docm
olevba /workspace/week08/lesson/timesheet.docm
```

`oleid` and `olevba` both print a warning about "VBA stomping" for files in memory: you can ignore it here. `olevba` prints each macro module (here an empty `ThisDocument` and one called `Timesheet`), then a table: **AutoExec** rows are ways the macro starts by itself, **Suspicious** rows are things malware often does, and **IOC** rows are indicators of compromise it can see (web addresses, IP addresses, file names).

::::::::::::::::::::::::::::::::::::: challenge

## Q14

What would make this macro run, and what does it do? Which row says it reads the system, and what does it read? Are there any IOC rows? `olevba` also flags "Base64 Strings": look at the source. Is there any Base64 there? What does that tell you about keyword hits?

:::::::::::::::: solution

It would run by itself when the document is opened (`|AutoExec  |AutoOpen`). It reads the user name with `Environ("USERNAME")` (the `|Suspicious|Environ` row) and shows a message box: "Hello" and the name, then "Timesheets are due on Friday." There are no IOC rows: no web address, IP address or file name. There is no Base64 in the source: `olevba` saw the word `USERNAME` (which happens to be valid Base64) and flagged it; `olevba --decode` shows it decodes to junk. Keyword hits are clues, not verdicts: you read the code to decide what they mean.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q15

Why do we read macros with `olevba` instead of opening the document in Word with macros switched off? Name two things that can still go wrong if someone opens a malicious document "just to look".

:::::::::::::::: solution

`olevba` reads the file as data: it unpacks the document, finds the VBA project and decompresses the source, and nothing in the file ever gets the chance to run. Opening the document in Word is running the program that the attacker built the file for. Things that can still go wrong: someone clicks "Enable Content" (the message in the document is written to make them do it); the security setting is not what you think (a trusted folder, or a policy that allows macros); a bug in Word itself or in a viewer is exploited without any macro; the document loads a remote template or object from the internet; and it tells the attacker that someone opened it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Real macros hide their strings. You will meet two tricks in the sprint, and both are easy to undo once you spot them. `Chr(72)` is the character with code 72 (`H`), so a list of codes spells a word; and `StrReverse("olleh")` is `hello`. Here is a made-up example (not from any file in this lab), decoded in Python:

```python
codes = "72,105,33"                                   # a list of character codes
print("".join(chr(int(c)) for c in codes.split(",")))  # -> Hi!
print("olleh"[::-1])                                   # StrReverse -> hello
```

CyberChef does the same with **From Decimal** (delimiter: comma) and **Reverse**. You can also do it by hand with an ASCII table.

## Part 7: Assessment 2 (3 min)

Assessment 2, **Case File 307** (40%), is released on the LMS this week. You get your own GhostBeacon variant as its own Compose stack, and analyse it over Weeks 6 to 10: static, dynamic, unpacking and de-obfuscation. You hand in a technical report, a one-page executive brief, a YARA rule and IOC list, **containment evidence** (your Compose file and screenshots), and a Gen-AI declaration, then walk through one finding live in a short viva. Read the brief on the LMS for the details and dates.

::::::::::::::::::::::::::::::::::::: challenge

## Q16

Which of today's habits belong in your A2 report and containment evidence? List at least four, and for each say what it proves to the marker.

:::::::::::::::: solution

- **Hashes** of the sample and of anything you extract: prove which file you analysed, and let the reader find it again.
- **A custody log**: shows the sample was received, stored and handled safely, and that the hash never changed.
- **chmod -x and an encrypted box** for storage: shows the sample could not be run by accident outside the lab.
- **Your Compose file, checked** (internal network, no extra powers beyond what the job needs, samples read-only, no host mounts, no published ports): the core of your containment evidence.
- **Screenshots** of the lab running with no route out and of the fake internet's log: show where and how the sample ran.
- **olevba-style reading** of anything that should not be opened: shows you analysed without running.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is **Containment breach**. Read `/workspace/week08/ctf/README.txt` first. You will need:

- `cat -n` to read the unsafe sandbox's Compose file with line numbers (never run it)
- what you learned in Parts 4 and 5 about networks, powers and mounts
- `compose-check` to test your own safe copy
- `olevba` to read the invoice's macro, and Python or CyberChef to decode its strings
- `audit-check` and `macro-check` to turn each finding into a flag

## Field notes

For each finding, write:

- what you saw, the command that showed it, and the line that proves it
- what it would let a sample do, and the fix
- one dead end, if you had one

## CTF challenge: Containment breach {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam forwards two files from the client.

> First, the "malware sandbox" their contractor built on a shared laptop. They want to start using it on Monday. I want to know every way it could hurt them before anyone types `docker compose up`. Second, the "invoice" that started all this. Their mail filter kept a copy. Tell me where it would have downloaded from and what it would have saved, without opening it.

Both files are in `/workspace/week08/ctf`. Both are harmless: the sandbox file uses fake image names, so it could not start even if someone tried, and the invoice is a **training sample** written for this unit, whose download address ends in `.invalid` and can never be reached. Treat them as real anyway. That habit is the point.

Two rules:

- **Do not run** `case08/docker-compose.unsafe.yaml`. Read it. It is evidence.
- **Never open** `invoice-0815.docm` in Word or LibreOffice. Read its macro with `olevba`.

Five flags. Every flag goes on the scoreboard.

### How it works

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

### Part A: the sandbox (600 points)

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

#### Unscored: write a safe copy

Make your own fixed version, `safe-compose.yaml`, in your work folder. There is no editor in the workbench, but `/workspace` is the repository's `workspace` folder on your laptop, so you can edit the file there with any text editor (VS Code, Notepad, TextEdit) and check it in the workbench:

```text
cp /workspace/week08/ctf/case08/docker-compose.unsafe.yaml /workspace/week08-work/safe-compose.yaml
compose-check /workspace/week08-work/safe-compose.yaml
```

Keep `name: case08`. The sandbox must still do its job: it needs the samples (read-only) and somewhere to write reports, and the dashboard may still show reports, but only to your own laptop. Fix until `compose-check` says `SAFE`, and bring it to the debrief. Still never run it.

### Part B: the invoice (400 points)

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

### Your containment report

Write it as if the client will read it on Monday:

- every dangerous line, its group, what it would let a sample do, and your fix
- your `safe-compose.yaml` and `compose-check`'s verdict on it
- the invoice: how it starts, what it would download, where it would save it, and which `olevba` rows told you
- the IOCs you would give the client's mail and web filters

### Rules

- Do not run the unsafe Compose file. Never open the `.docm` files in Office.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

### Field notes

For each flag, write:

- the command that showed it, and the line of output that proves it
- for each audit line: what it allows, and the safe replacement
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain which single line of the unsafe file you would fix first, and why. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Hash first. The hash ties every line of the custody log to the same file.
- chmod -x is a speed bump; the encrypted box (password infected) stops accidents, not people.
- A container shares your kernel: one bad setting and the sample is on your host.
- Internal network and a fake internet. Never bridged, NAT or host.
- Never open a macro document in Office: read it with olevba.
- Read a Compose file before you run it, every time.
- Keyword tables point; the code decides.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
