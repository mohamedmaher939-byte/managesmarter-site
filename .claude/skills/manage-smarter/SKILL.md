---
name: manage-smarter
description: The living master skill for everything Manage Smarter, public-site edition (marketing site, landing pages, links shared by Maher, his side services). Load it first for ANY request from Maher: standing rules, how he talks, what was built on the site, decisions, open items, and the protocol to update itself after every order. Reply in Egyptian Arabic. This repo is PUBLIC.
---

# Manage Smarter: master skill, PUBLIC site edition

Owner: **Mohamed Maher** (non-coder, Chromebook + iPhone). He treats the chat as "all Manage Smarter work". There are two repos and each has its own copy of this skill:
- **Private app repo** `managesmarter-app` (the platform: apps, database, reports, parent/student material). Its `manage-smarter` skill holds the FULL memory and order log.
- **This public repo** `managesmarter-site` (managesmarter.app marketing site and unlisted landing pages). This copy holds only public-safe memory.
Other skill here: `managesmarter-magic` (site change playbook). THIS skill is the memory and the protocol on top of it.

## 0. The protocol (every order)
1. **Start:** read this file, `references/open-items.md`, the tail of `references/log.md`; read `memory.md` when the order touches a known area. Say what you will touch.
2. **Understand the order:** use `references/how-maher-talks.md`. Ask ONE short question only if a wrong guess is costly; otherwise choose the sensible default and say what you chose.
3. **Do it:** read first, `git pull` before pushing, test (local `python3 -m http.server`, Playwright at 390 px and 1280 px, check the language switch if any, no page errors), push `main`.
4. **Finish:** report in Egyptian Arabic: what changed, the link to try, what he must do (hard refresh; the sandbox cannot open the live site). Update this skill in the SAME commit: dated entry in `log.md`, durable facts/preferences in `memory.md`, `open-items.md`, `lessons.md` if a mistake repeated.
5. **Suggestions and corrections** from Maher ("خليها عربي بس") are system-wide rules: store them in `memory.md` (Preferences) and apply them everywhere.
6. **If an order touches both repos** (e.g. a landing page here plus a form in the app), update the log in BOTH skills, and keep the Preferences and the interpretation guide identical in both.
7. **Never store here:** school names, logos, real photos, student/parent data, parent codes, keys, database ids, security findings, internal notes. Put those only in the private repo (or nowhere).

## 1. Standing rules
- Egyptian Arabic, short, step by step, exact link and button names, ONE recommendation.
- Read before editing; no deletion or change of real data without his approval by name.
- Public repo: nothing about schools or people's data. Always `git pull` before pushing.
- Test before pushing; at the end say what changed, the link, what he must do.
- Update the skills after substantial work, in the same commit.
- Site rules also live in `managesmarter-magic/SKILL.md` (CSP, i18n keys, pricing facts, no tracking, no fake numbers).

## 2. Files
`memory.md` (public-safe facts/decisions/preferences) · `log.md` (order log) · `open-items.md` · `how-maher-talks.md` · `lessons.md`.
