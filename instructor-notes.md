---
title: 'Instructor Notes'
---

## About this site

- This site holds the **learner-facing** practical material only: each week's worksheet and CTF challenge sheet, word for word as in the Word/PDF versions. Students may use either.
- **Tutor guides, worked answers and flags are distributed to staff separately and are never published here.** The CTF flags live only in the class scoreboard (CTFd).
- The labs run on the Docker images in [reverse-engineering-docker-labs](https://github.com/ADCI-Perth/reverse-engineering-docker-labs). Students set up at home using its SETUP.md.

## Updating the site

1. Edit the week's sheet (`worksheet.md` or `ctf-challenge.md`) in the private instructor repository, under `content/weekNN/`.
2. Run `python tools/publish_week.py N` there. It rewrites the Word and PDF sheets and this site's `episodes/week-NN.md` (the worksheet with the CTF challenge as its last section), lists it in `config.yaml` and updates the Weeks table on the home page.
3. Run the instructor repository's hygiene test, which scans this site for flags and passwords.
4. Commit and push this repository. GitHub Actions rebuilds the site in a few minutes.

Never edit the week pages here directly: the next publish overwrites them.
