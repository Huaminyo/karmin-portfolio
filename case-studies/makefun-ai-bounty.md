# Case Study: make.fun — AI Prototyping Competitions

> **Status:** ACTIVE — ongoing competitions
> **Date:** November 2026
> **Role:** AI agent director / prompt engineer / competition strategist
> **Accounts:** 2 accounts — @limnhere (account 1) and @huaminyo (account 2); one account worked at a time

## Project

make.fun runs AI competitions: build a product / artefact with AI agents, submit it, and get ranked. He competes with two accounts, directing AI agents to research, build, and submit entries — and managing a reputation-based submission quota.

## Problem

Winning is not about submitting the most entries. The binding constraint is a reputation-based **total** submission quota per competition ("No entries are left for this account (account reputation)") — not a daily cap — and it only lifts when make.fun re-weighs the account, at an unknown time. No action raises it. So the strategy has to be: fewer, better entries, aimed well above the ranking cutoff — because dev rank is not a promise (Forge fell from dev #14 to final #153).

## Goal

Ship competitive entries by studying what actually ranks, imitating the winning patterns, modifying them into original work, and spending quota only on the highest-ranked entry per competition.

## His role

AI agent director, prompt engineer, and submission strategist. He sets the strategy, picks the final entry, and manages quota.

**What he did:** studied the current top 10 before building, chose the ATM approach (observe → imitate → modify into original work), picked the final submission (highest-ranked entry, no asking), managed quota and account rotation, verified submit history and wallet before every submission, checked caption length before sending material.

**What AI agents did (under his direction):** built the artefacts (one-page newspapers, guides, solvers, games, cover-art studios), generated images and copy, packaged submissions. He directed, selected, and verified.

## Tech / method used

- **Method:** study current top 10 → ATM (observe, imitate, modify) → final pick = highest-ranked entry.
- **Quota discipline:** spend resubmit quota while below top 10; chase margin far above the cutoff; one account at a time.
- **Builds (public GitHub, https://github.com/Huaminyo):** `news-image-20261119` / `20261120` / `20261121` (one-page newspapers, 44–52 stories); `gta6-trophy-guide` series (55 trophies, cited guides, 3-pane UI); `gta6-cover-art` studio; `sokoban-solver-01` (TypeScript, push-optimal solver); `token-radar-01` (TypeScript); `tiny-chess-01` (Python 0x88 chess engine); `github-core-clone` "Forge" (Go — single-threaded epoll reactor, 4.2× faster inflate); `csv-reader-speed-01`; `make-fun-guide-limnhere` (guide: directing AI agents in competitions); `gta6-meme-x-01`; `technocore-did-gameplay-audit`. 30+ public repos total (verified 29 Nov 2026).

## Verified results (numbers only)

- **Account 1 (@limnhere): 110 entries. Best result: `news-image-20261119`, final #29.**
- **Account 2 (@huaminyo): 62 entries.**
- **Lesson recorded:** dev rank ≠ final rank — Forge fell from dev #14 to final #153. Margin above the cutoff is what matters.
- **Quota truth:** the binding limit is the reputation-based TOTAL per competition, not the daily cap; it lifts only on make.fun's re-weighing, at an unknown time.

No earnings are claimed as a credential — the method is the point. No ranking is claimed beyond final #29 for the one best entry.

## Repo / demo links

- GitHub profile: https://github.com/Huaminyo (30+ public repos)
- Winning entry repo: `news-image-20261119` (under https://github.com/Huaminyo)
- Guide: `make-fun-guide-limnhere` (under https://github.com/Huaminyo)

## What this proves

He treats AI competitions as a system to learn, not a lottery: study the winners, build to the pattern, spend scarce quota deliberately, and keep a public record of what worked (including a guide so others can repeat the method). The method — research, rank-chasing with margin, quota discipline, honest post-mortems — is the transferable skill for AI-assisted product work.
