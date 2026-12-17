---
title: 'Week 7: Case File 07 - Live fire'
teaching: 5
exercises: 110
---

::::::::::::::::::::::::::::::::::::: questions

- How do I run a suspicious program without putting anything at risk?
- What can I see while a program runs that reading it could not show?
- How do I check last week's triage card against what really happens?
- Can I find out what a sample does on the network and on the machine by running it safely?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain what the lab's internal network and fake internet protect, and what they do not.
- Trace a program's system calls with re-trace and find its file and network activity.
- Capture a program's traffic with tcpdump and read it with tshark.
- Stop a program with re-debug and read a decoded string from memory.
- Compare a static triage card with a live run, in both directions.
- Run a training sample under capture and trace in a fake internet.
- Find its server, the file it writes, its server's reply and a backup server held only in memory.

::::::::::::::::::::::::::::::::::::::::::::::::


**CYB307 Reverse Engineering · Guided lab · 50 minutes · Work in pairs, write your own notes**

## Let it run, and watch

Sam has the client's second email open.

> They found another copy of GhostBeacon on a different server, a newer build. Last week we read it from the outside. This week we let it run, somewhere it can't hurt anyone, and watch. What does it look up, what does it write, what does it send, and what comes back? Then we check last week's card: what did we get right, and what could only running it tell us?

Last week was **static analysis**: you read the file and never ran it. This week is **dynamic analysis**: you run the program and watch what it does. You will see its **system calls** (every time it asks the Linux kernel to do something), its **network traffic**, and its **memory** while it runs. The worksheet uses the two programs you triaged in Week 6: first `updater`, then GhostBeacon v1. The sprint runs the client's new build, v2.

| Part | What you do | Time |
|------|-------------|------|
| 0 | Safe start | 5 min |
| 1 | Is the internet fake? | 5 min |
| 2 | Run it | 5 min |
| 3 | Trace it: system calls | 8 min |
| 4 | Capture it: the network | 8 min |
| 5 | Debug it: read memory | 7 min |
| 6 | GhostBeacon v1 against your Week 6 card | 9 min |
| 7 | Reflect | 3 min |

## Part 0: Safe start (5 min)

Week 7 runs two small containers, the workbench and a **fake internet** (about 1.2 GB of memory). There is no Ghidra and no CyberChef this week. Stop any other week first.

**Windows (PowerShell, in the repository folder):**

```powershell
.\re.ps1 stop-all
.\re.ps1 run-week 7
docker exec -it week07-workbench bash
```

**Mac or Linux (terminal, in the repository folder):**

```bash
make run-week7
docker exec -it week07-workbench bash
```

Inside the workbench, make a folder for your own files and work there:

```bash
mkdir -p /workspace/week07-work
cd /workspace/week07-work
```

The samples are in `/workspace/week07/lesson` (read-only). This week they **are** executable, because today we run them. That is only safe because of where they run:

- The workbench (10.30.7.10) and the fake internet (10.30.7.53) share an **internal** Docker network with **no route out**. Nothing here can reach the real internet.
- The fake internet answers every name with its own address, accepts web connections, and writes down everything it sees.
- You run the samples only inside the workbench, with `re-run`, `re-trace` or `re-debug`.

The rule for the whole unit: **never run a sample on your own machine, and never on a bridged or host network.** A bridged or host network puts the program on your real network, next to your own files and accounts and with a path to the real internet. Week 8 looks at how a lab like this one can be set up badly, and what that exposes.

![The live lab. The workbench and the fake internet share an internal network with no route out. Every name a sample looks up leads to the fake internet, which answers and logs everything it sees.](fig/live-lab.png){alt='Inside a dashed box labelled internal network week07_net, 10.30.7.0/24, no route out: on the left the Workbench, 10.30.7.10, where you work with re-run, re-trace, re-debug, tcpdump and tshark; on the right the Fake internet (fakenet), 10.30.7.53, highlighted, with DNS on port 53 (every name is 10.30.7.53), HTTP on port 80 (logs and answers), TLS on port 443 (accepts, closes at once), and its log file /workspace/week07-fakenet/fakenet.log. Arrows between them: a DNS question, the answer 10.30.7.53, an HTTP check-in or port 443 connection, and a reply. Outside the box, a crossed-out link marked no route leads to the Real internet, never reached. A red note says: run samples only here, never on your own machine, and never on a bridged or host network; capture first, then run.'}

::::::::::::::::::::::::::::::::::::: challenge

## Q1

Give two things that could go wrong if you ran a real backdoor on your own laptop with a normal internet connection. Then name one thing this lab's internal network stops, and one thing it does **not** protect you from (think: the sample is still running on your computer, inside a container).

:::::::::::::::: solution

On your own laptop a real backdoor could: reach its real server and take orders (download more tools, send your files out); install itself so it starts again at every login; read or encrypt your own files, browser data and saved logins; and scan or spread to other machines on your home or work network. It would also tell the attacker that someone is looking at it.

The internal network stops the sample from reaching anything outside the lab: there is no route to the real internet and no path to the other machines on your network. It does **not** protect you from the program itself: it still runs on your computer's kernel, inside a container. A bug in the container setup, or a badly written Compose file (for example one that shares the host's network or gives the container too much power), can let it out. That is Week 8.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 1: Is the internet fake? (5 min)

`getent hosts` asks the system to look up a name, the same way a program does. Try a real name and a name that cannot exist on the real internet (`.invalid` is reserved for that):

```bash
getent hosts www.google.com
getent hosts anything.example.invalid
```

The fake internet keeps a log. Read its last few lines:

```bash
tail -n 5 /workspace/week07-fakenet/fakenet.log
```

Each line has a time, a kind (`dns`, `http` or `tls`), who asked, and what happened. For example, `dns  10.30.7.10 asked A www.google.com -> 10.30.7.53` means the workbench asked for the IPv4 address (`A`) of `www.google.com` and was told `10.30.7.53`. You will also see `AAAA` lines (IPv6), which it answers with nothing.

::::::::::::::::::::::::::::::::::::: challenge

## Q2

What address did each name get? What does that tell you about every name a sample looks up in this lab? Why is that useful for an analyst, and why does it mean "the name resolved" proves nothing about the real internet?

:::::::::::::::: solution

Both names got `10.30.7.53`, the fake internet's own address. In this lab **every** name resolves, to the fake internet, so whatever server a sample looks for, it finds "its" server, and you see what it does next. That is the point: a sample whose server is missing often just stops (like `updater` did in Week 6's reading). The catch is that "it resolved" proves nothing: in this lab even a name that cannot exist resolves. Only the real internet could tell you whether a server is really there, and we never ask it.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q3

In the log, which address asked the questions, and whose is it? Why is it useful to have a second record of the traffic, kept by a different machine from the one running the sample?

:::::::::::::::: solution

The questions came from `10.30.7.10`, the workbench, where you ran `getent`. A second record from a different machine is harder to fool: a sample can hide from tools running on its own machine, or delete its own files, but it cannot change the fake internet's log. It also confirms what the capture shows, and keeps a timeline (each line has a time).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 2: Run it (5 min)

In Week 6 you read `updater` and found it checks two servers: a visible update server and a hidden licence server. Now run it. `re-run` runs an x86-64 program on any laptop (on Apple Silicon it uses an emulator called qemu, and you do not have to do anything different):

```bash
re-run /workspace/week07/lesson/updater
```

You should see three lines, starting `SysUpdate helper 2.3.1 on ...` and ending `... would log to /tmp/.sysupd.log`.

::::::::::::::::::::::::::::::::::::: challenge

## Q4

In Week 6, Ghidra showed that if either server cannot be reached, `updater` prints `No update server reachable. Nothing to do.` and stops. Why did it not print that here? What value did it fill in for `os=` in the URL, and where do you think it got it from? What does this tell you about results from a run: do they describe the program, or the program in this particular place?

:::::::::::::::: solution

It did not print the offline message because both names resolved (to the fake internet) and port 443 accepted the connection, so `server_reachable` returned 1 both times. `os=` was filled in with `kali`: it reads the `ID=` line of `/etc/os-release` (Week 6 Q13), and the workbench runs Kali Linux. So a run tells you what the program did **in this place**: with this network, this operating system, this date and this user. On another machine, or with no network, the same file does something else.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 3: Trace it: system calls (8 min)

A program cannot open a file, send a packet or sleep on its own. It asks the kernel, with a **system call** (syscall). `re-trace` runs the program under `strace`, which prints every syscall, its arguments and what came back. The trace goes to stderr, so `2>` saves it to a file, and `>/dev/null` throws away the program's normal output:

```bash
re-trace /workspace/week07/lesson/updater 2> updater-trace.txt >/dev/null
grep -E 'openat|connect' updater-trace.txt
```

`openat` opens a file. `connect` connects a socket to an address and port. Each line ends with `=` and the result: a number of 0 or more means it worked (for `openat`, the number is the new file descriptor), and `-1` with a name such as `ENOENT` means it failed.

::::::::::::::::::::::::::::::::::::: challenge

## Q5

The first two `openat` lines are the loader opening libraries, before `updater`'s own code runs. Which file does `updater` itself open, and why (Week 6 Q11, "get Linux distribution")? Then look at the `connect` lines that use `AF_INET`: which address and port does each one go to? The port 53 lines go to `127.0.0.11`, Docker's own name server, which passes the questions on to the fake internet. How many times does `updater` connect to port 443, and why that many?

:::::::::::::::: solution

`updater` opens `/etc/os-release` (read only): it is finding out which Linux it runs on, which is capa's "get Linux distribution". The `AF_INET` connects are: port 53 on `127.0.0.11` (a name lookup, through Docker's name server, which forwards it to the fake internet), then port 443 on `10.30.7.53` (the fake internet). The same pair happens twice: two lookups and two connects to port 443, one for the update server and one for the licence server, because `main` calls `server_reachable` twice. The `AF_UNIX` lines to `nscd` that fail with `ENOENT` are the C library looking for a name cache that is not there: normal, and not the program's own doing.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Count the lines in the whole trace:

```bash
grep -c . updater-trace.txt
```

::::::::::::::::::::::::::::::::::::: challenge

## Q6

About how many lines did you get? `updater` is a small program with a handful of calls in `main`. Where do most of the lines come from? (Look at the top of the file: the loader, the C library, the name lookup.) Why do analysts `grep` a trace for the calls they care about instead of reading it top to bottom?

:::::::::::::::: solution

About 110 to 120 lines natively (more under qemu). Most come from the loader mapping the C library into memory, the C library setting itself up, and the name lookups (reading `/etc/nsswitch.conf`, `/etc/hosts`, `/etc/resolv.conf`). The program's own work is a dozen lines. Real samples make thousands of calls, so analysts search for the calls that matter (files, network, processes, sleeping) and then read the lines around each hit.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Week 6's FLOSS found the stack string `/tmp/.sysupd.log`, and the program just said it "would log" there. Does it? A program that writes a file opens it with `O_WRONLY` (write only) or `O_CREAT` (create):

```bash
grep -E 'creat|O_WRONLY' updater-trace.txt
```

::::::::::::::::::::::::::::::::::::: challenge

## Q7

What did this print, and what does that tell you? A string in a program is a clue about what it **might** do. What kind of evidence do you now have that it did not write the log, and how is it stronger than the string alone?

:::::::::::::::: solution

Nothing. No file was opened for writing or created, so `updater` never wrote `/tmp/.sysupd.log`: it only prints that it "would" log there. You now have evidence from a run: a complete list of every file it opened, with none opened for writing. That is stronger than the string, because a string only shows that some text is in the file, not that any code uses it. (It is still only one run: a different path through the code might write it. Week 6's Ghidra reading of `main` agrees that nothing opens the log.)

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


**On Apple Silicon** (`re-env` says `mode=qemu`), `re-trace` uses qemu's own tracer instead of `strace`. The lines look different: each starts with a process number, `AT_FDCWD` shows as `-100`, `connect` shows only a memory address (`connect(3,0x...,16) = 0`) with no IP or port, and some calls show numbers instead of names (`prctl(15,...)` instead of `PR_SET_NAME`). The `grep` commands still work. For the ports, use the capture in Part 4: the network does not care which laptop you have.

## Part 4: Capture it: the network (8 min)

A trace shows what the program asked for. A **capture** shows what actually went over the wire. `tcpdump` records packets to a `.pcap` file, and `tshark` (the text version of Wireshark) reads it. The habit: **capture first, then run**. Start `tcpdump` in the background (`&`), give it two seconds to start, run the sample, then stop the capture:

```bash
sudo tcpdump -i eth0 -w updater.pcap -U 2>/dev/null &
sleep 2
re-run /workspace/week07/lesson/updater
sleep 1
sudo pkill tcpdump
```

`-i eth0` is the workbench's network card, `-w` writes the packets to a file, and `-U` writes each packet straight away. Now list every name the workbench asked about (DNS queries, not the answers):

```bash
tshark -r updater.pcap -Y 'dns.flags.response == 0' -T fields -e dns.qry.name
```

`-r` reads the file, `-Y` is a display filter, and `-T fields -e` prints only the fields you name.

::::::::::::::::::::::::::::::::::::: challenge

## Q8

Which names were looked up? Which one could `strings` not find in Week 6, and how did it end up on the wire? Why does each name appear twice? (Hint: look back at the `A` and `AAAA` lines in the fake internet's log.)

:::::::::::::::: solution

`updates.sysupdate.invalid` and `licence.sysupdate.invalid`. In Week 6 `strings` could not find the licence host: it is stored XOR-encoded and decoded at run time. To look a name up, the program has to send it in plain text, so the decoded name ends up on the wire, where anyone capturing can read it. Each name appears twice because the C library asks two questions per name: one for an IPv4 address (`A`) and one for an IPv6 address (`AAAA`), which is how the fake internet's log shows them too.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now list the connections it started. A TCP connection starts with a packet that has the SYN flag and not the ACK flag:

```bash
tshark -r updater.pcap -Y 'tcp.flags.syn == 1 && tcp.flags.ack == 0' -T fields -e ip.dst -e tcp.dstport
tail -n 8 /workspace/week07-fakenet/fakenet.log
```

::::::::::::::::::::::::::::::::::::: challenge

## Q9

Where did the connections go (address and port)? What did the fake internet's log say about them? In Week 6 you found that `updater` imports `connect` but no `send` or `recv`. Does the network agree? What would you expect to see in the capture if it had sent a request?

:::::::::::::::: solution

Two connections, both to `10.30.7.53` port 443. The fake internet's log has a `tls ... connected to port 443 (closed at once)` line for each. Nothing else happened: no request, no data. That matches Week 6: with `connect` but no `send` or `recv`, `updater` can only check that a server is there. If it had sent a request, you would see packets carrying data after the connection was set up, and an `http` line (with the request) in the fake internet's log.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 5: Debug it: read memory (7 min)

In Week 6 you found the loop in `decode_licence_host` and decoded the licence host with CyberChef. A debugger gets there another way: stop the program at the right moment and read the answer out of memory. `re-debug` starts the program under `gdb` with GEF (the extra panels you met in Week 4). This one command does it all without stopping for you (`-batch`), and `-ex` gives gdb one command at a time:

```bash
re-debug /workspace/week07/lesson/updater -batch -ex 'gef config context.enable 0' -ex 'break server_reachable' -ex continue -ex 'x/s $rdi' -ex continue -ex 'x/s $rdi' -ex kill
```

`re-debug` starts the program paused at its very first instruction, so the first `continue` is always needed. GEF prints one big screen of registers there; ignore it. Then, in order: turn off GEF's big panels (they flood the screen in batch mode), set a breakpoint at the start of `server_reachable`, continue to it, print the string that `rdi` points to (on x86-64 Linux, `rdi` holds a function's first argument), continue to the second call, print again, and stop the program.

You can do the same by hand. Type `re-debug /workspace/week07/lesson/updater`, and at the `gef>` prompt type `break server_reachable`, then `continue`, then `x/s $rdi`. GEF shows the registers, stack and code each time the program stops. Type `continue` for the next stop, and `quit` when you are done.

::::::::::::::::::::::::::::::::::::: challenge

## Q10

What string does `rdi` point to at each stop? Look at the two addresses gdb prints before the strings. One is inside `.rodata` (Week 6 Q10: it starts at `0x402000`) and one is not. Which is which, and why? (Where was the licence host stored in the file, and where does `decode_licence_host` write its answer?)

:::::::::::::::: solution

First stop: `"updates.sysupdate.invalid"`, at an address starting `0x402...`. Second stop: `"licence.sysupdate.invalid"`, at an address starting `0x7ff...` (the numbers can differ on Apple Silicon, but only the first one is inside `.rodata`). The update host is stored in the file as plain text, in `.rodata`, so the program passes a pointer straight into it. The licence host is not in the file as text: `decode_licence_host` writes the decoded name into a buffer on the stack, and `main` passes a pointer to that buffer.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q11

Compare this with your Week 6 decode. What did the debugger let you skip? Give one case where the debugger would **not** get you the answer, but reading the code would.

:::::::::::::::: solution

The debugger let you skip finding the decoding loop, working out the key and the byte count, copying the scrambled bytes and building a CyberChef recipe: you waited until the program had done the work and read the result. But the debugger only sees code that runs. If the program decides not to decode the name (for example the first server does not answer, or it notices it is being debugged, or it waits for a date), the breakpoint is never reached, while reading the code still shows you the loop and the bytes.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 6: GhostBeacon v1 against your Week 6 card (9 min)

`ghostbeacon-v1` is the same file you triaged in the Week 6 sprint, byte for byte. Get out your Week 6 triage card. This time capture and trace it in one go. It checks in three times and then exits, which takes about 20 seconds: wait for the prompt to come back.

```bash
sudo tcpdump -i eth0 -w v1.pcap -U 2>/dev/null &
sleep 2
re-trace /workspace/week07/lesson/ghostbeacon-v1 2> v1-trace.txt
sleep 1
sudo pkill tcpdump
sleep 1
```

What did it do to the machine? `prctl` changes the process's settings (here its name), `mkdir` makes a folder, and `O_CREAT` opens a file to create it:

```bash
grep -E 'prctl|mkdir|O_CREAT' v1-trace.txt
```

::::::::::::::::::::::::::::::::::::: challenge

## Q12

What name does it give itself, which folder does it make (with what permissions), and which file does it open for writing? Compare with your Week 6 card: does the file name match your foothold answer? Is the folder where a real backdoor would install itself, or where this training sample writes instead? If you ran `re-trace` twice, why might `mkdir` say `EEXIST` the second time?

:::::::::::::::: solution

It renames itself `kworker/0:1` (`prctl(PR_SET_NAME, ...)`), the disguise your Week 6 card found in `strings`. It makes the folder `/tmp/.gb-training` with mode `0700` (only its owner can open it), and opens a `.service` file inside it with `O_WRONLY|O_CREAT|O_TRUNC`. The file name should match the one at the end of your Week 6 foothold path, but the folder is not the same: a real backdoor would put a user unit in the systemd folder under the home folder, so it starts at every login. This training sample writes into `/tmp/.gb-training` instead, so it never installs itself. `EEXIST` means "already exists": the first run made the folder, so a second run cannot make it again (and carries on).

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


Now the network. List each web request with its time (seconds from the start of the capture), host and path:

```bash
tshark -r v1.pcap -Y http.request -T fields -e frame.time_relative -e http.host -e http.request.uri
```

::::::::::::::::::::::::::::::::::::: challenge

## Q13

How many check-ins are there? Compare the host, the path and the `c=` value with the config you decrypted in Week 6. Do they match? Now work out the gaps between the check-in times. Do they match the interval on your card?

:::::::::::::::: solution

Three check-ins. The host, the path and the `c=` value should match the config you decrypted in Week 6 (if they do not, check your card). The `id=` value is the machine's host name, `workbench`. The gaps between check-ins are much shorter than the interval on your card: about 5 to 12 seconds instead.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


The fake C2 answered every check-in. `follow,tcp,ascii` prints one whole conversation (a TCP **stream**) as text: what the program sent, then what came back. This line finds the number of the first stream with a web request and follows it:

```bash
tshark -r v1.pcap -q -z follow,tcp,ascii,"$(tshark -r v1.pcap -Y http.request -T fields -e tcp.stream | head -n1)"
```

::::::::::::::::::::::::::::::::::::: challenge

## Q14

What did the fake C2 send back (three lines after the headers)? In Week 6, `strings` showed `sleep=` in GhostBeacon: its beacon code looks for that word in the reply and uses the number after it as the new wait. Use that to explain the gaps you found in Q13. The `order=` line is v1's own and is not a scoreboard flag. Why is "what the server sends back" something static analysis could never have told you?

:::::::::::::::: solution

`ok`, `sleep=5`, and an `order=` line. GhostBeacon reads `sleep=` in the reply and uses the number as its new wait. Its random extra is still added, so the gaps are 5 seconds plus a few: that is why they did not match your card. Your card was right about the program; the server changed its behaviour while it ran. Static analysis can show that the program **reads** a reply and what it looks for, but not what a server will send: that only exists on the server, at the time of the run. (In a real case, even a run in a fake internet would not show you the real server's orders. You would see them only in traffic captured from a real infection.)

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Part 7: Reflect (3 min)

You now have two views of the same programs: reading them (Week 6) and running them (today).

::::::::::::::::::::::::::::::::::::: challenge

## Q15

Fill in a short "predicted against observed" table for GhostBeacon v1 or `updater`, with at least four rows: what your Week 6 card predicted, what the run showed, and whether it was confirmed, wrong or new. Include one thing that only static analysis showed (think about code that never ran today) and one thing that only running it showed.

:::::::::::::::: solution

An example for GhostBeacon v1:

| Week 6 card predicted | Run showed | Result |
|---|---|---|
| Disguises itself as `kworker/0:1` | `prctl(PR_SET_NAME, "kworker/0:1")` | confirmed |
| Plans a systemd user unit under the home folder | Writes the unit into `/tmp/.gb-training` instead | corrected (training sample) |
| Beacons to the C2 with its host name and campaign | Three HTTP check-ins, the same host, path and `c=` | confirmed |
| Waits the interval on the card between beacons | Waits about 5 to 12 seconds after the server's `sleep=5` | new: the server changed it |
| (not on the card) | Its user agent ends `GB/1`; the C2's reply has an order line | new |

Only static analysis showed: the persistence path it **would** use, the key and how the config is decrypted, and code that did not run today (what it does when the server cannot be found). Only the run showed: the server's reply and its effect on timing, the real order of events, and that the unit file really is written.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Q16

Give three limits of what you did today. (Think: one run takes one path through the code; the fake internet says yes to everything, which a real server might not; a sample can check whether it is being watched or wait a long time before it does anything.) For each, say what you could do about it.

:::::::::::::::: solution

- **One run, one path.** Code that runs only on a certain date, user or reply stays hidden. Run it more than once with different conditions, and use static analysis to find the branches it did not take.
- **The fake internet says yes to everything.** A real server might be down, answer differently, or send other orders. Note it on the card as "seen in a fake internet", and compare with captures from the real incident if there are any.
- **The sample may notice it is being watched**, or wait a long time before it does anything. It may check for a debugger or a tracer, or sleep longer than the analyst waits. Look for those checks in the code (Week 10), and watch the trace for long sleeps.

::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


## Ready for the sprint?

The sprint is **Live fire**: the client's new build, GhostBeacon v2, in the same lab. Read `/workspace/week07/ctf/README.txt` first. You will need:

- `tcpdump` running before the sample starts, and `tshark` to read what it caught
- `re-trace` and `grep` to see what it does to the machine
- `re-debug` to stop it and read its memory
- the fake internet's log as a second record
- `live-check` to turn each finding into a flag

## Field notes

For each finding, write:

- what you saw, the command that showed it, and the line that proves it
- whether it confirms, corrects or adds to your Week 6 card
- one dead end, if you had one

## CTF challenge: Live fire {#ctf}


**CYB307 Reverse Engineering · Challenge sprint · 60 minutes · Teams of 2 or 3**

### The brief

Sam forwards the client's second email.

> The new copy is in your ctf folder: GhostBeacon v2. New key, new servers, new campaign, so last week's card will not give you the answers. Their incident team wants four things today: which server it calls, what it leaves on the machine, what its server tells it to do, and whether it has a plan B. Run it in the lab, capture everything, and write it down.

*GhostBeacon* is a **training sample** written for this unit. It behaves like simple Linux malware (a backdoor that calls home), but it is harmless: its server names end in `.invalid`, so they can never be reached on the real internet, it checks in at most three times and then exits, and it writes only under `/tmp/.gb-training`. Treat it as if it were real anyway. That habit is the point.

Four flags. Every flag goes on the scoreboard.

### How it works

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

### The client's four questions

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

### Your triage card, version 2

Take a copy of your Week 6 card and update it for v2:

- the C2 name, the path and the campaign you saw on the wire
- the file it wrote, the name it gave itself, the wait between check-ins
- what the server replied, and what that did to the program
- the backup server, and how you found it
- a "seen running" column next to each static finding: confirmed, wrong, or new

### Rules

- Run the sample only inside the Week 7 workbench, with `re-run`, `re-trace` or `re-debug`. Never copy it to your own machine.
- Capture first, then run.
- Share ideas and commands, not flags or answers.
- Stuck for ten minutes? Ask your tutor for a hint. A hint costs nothing.

### Field notes

For each flag, write:

- the command that showed it, and the line of output that proves it
- whether static analysis (Week 6) could have found it, and how
- one dead end, if you had one

Ties on the scoreboard are broken by field notes. In 3 to 5 sentences, explain how you found the backup server: why it never appeared on the wire, where you stopped the program, and what you read. Show your tutor before the debrief.

::::::::::::::::::::::::::::::::::::: keypoints

- Run samples only in the lab: never on your own machine, never on a bridged or host network.
- Capture first, then run.
- A trace shows what a program asks the kernel for; a capture shows what crossed the wire.
- A debugger reads decoded values at run time, but only on code that runs.
- Dynamic results describe the program in one place, on one run: static analysis still sees the rest.
- Three records of one run: the trace, the capture and the fake internet's log.
- Some values never go on the wire: read them from memory.
- Never share flags or answers; explaining a tool is fine.

::::::::::::::::::::::::::::::::::::::::::::::::
