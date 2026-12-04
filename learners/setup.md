---
title: Setup
---

Do this at home **before Week 1**. It takes about 30 minutes plus download time. The full step-by-step guide, with screenshots of what to expect and fixes for common problems, is **[SETUP.md in the labs repository](https://github.com/ADCI-Perth/reverse-engineering-docker-labs/blob/main/SETUP.md)**. This page is the short checklist.

::::::::::::::::::::::::::::::::::::::: discussion

### Checklist

1. **Install Docker Desktop** and start it. Wait until it shows "Engine running".
2. **Give Docker enough memory:** Docker Desktop → Settings → Resources → Memory. At least **4 GB**; **5.5 to 6 GB** is recommended. On an 8 GB laptop, set swap to 0 to 1 GB.
3. **Get the lab files:** clone or download [reverse-engineering-docker-labs](https://github.com/ADCI-Perth/reverse-engineering-docker-labs) and open a terminal in that folder.
4. **Windows only, once:** allow PowerShell scripts with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
5. **Download the lab images** (a few GB, so use home internet).
6. **Check your machine.** Every check should say `OK`.
7. **Try Week 1 once**, then stop it.

::::::::::::::::::::::::::::::::::::::::::::::::::

## The commands

Run these in the `reverse-engineering-docker-labs` folder.

| Step | Windows (PowerShell) | macOS / Linux |
|---|---|---|
| Download the lab images | `.\re.ps1 pull` | `make pull` |
| Check your machine | `.\re.ps1 check-setup` | `make check-setup` |
| Start Week 1 | `.\re.ps1 run-week 1` | `make run-week1` |
| Stop Week 1 | `.\re.ps1 stop-week 1` | `make stop-week1` |

Windows has no `make`, so always use `.\re.ps1` there.

When a week is running, Ghidra opens in your browser at <http://localhost:3070>. It is reachable from your own laptop only.
New to Ghidra? Start with [Ghidra basics](../episodes/ghidra-basics.md).

::::::::::::::::::::::::::::::::::::::: callout

### No home internet?

Your lecturer has the lab images on a USB stick. SETUP.md explains how to load them.

::::::::::::::::::::::::::::::::::::::::::::::::::
