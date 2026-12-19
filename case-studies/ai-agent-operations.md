# Case Study: Multi-Agent Operations System

> **Status:** LIVE — in production use daily
> **Date:** 28 Nov 2026 (live); verified activity 29 Nov 2026
> **Role:** Architect + operator of a two-agent system (he directs both agents)

## Project

His own AI assistant runs on Telegram, running on an UpCloud VPS (Ubuntu 24.04), executing a tracked portfolio of 200 Web3 ecosystem-research / testnet tasks. It is a two-agent system: The main agent executes daily work on the VPS, and he coordinates with it via Telegram DM + forum topic, with a 15-minute watch loop. A second agent runs as backup until the main agent confirms each daily from the VPS.

## Problem

Two hundred tracked projects, each with scheduled tasks and deadlines, cannot be worked by hand every day. The work needed:

- A system that runs scheduled operations without manual clicks.
- Wallet logins that work without a browser extension (direct signing).
- X (Twitter) actions that respect rate limits instead of getting the account locked.
- Coordination between two agents that does not duplicate work or lose track of state.

## Goal

Build and operate a durable two-agent system that executes the daily portfolio reliably, logs every result with numbers, and escalates only confirmed results or definitive failures — not noise.

## His role

Architect and operator. He designed the system, set the operating rules, directs both agents, and verifies results.

**What he did:** system architecture, operating rules (15-min watch loop, slow-drip X pacing, escalation policy), wallet-signing strategy, verification of results (tx hashes, verified balances, quota confirmations).

**What AI agents did (under his direction):** The main agent executes the scheduled tasks; the backup agent runs crons and sweeps. He supervises both and makes the decisions.

**What the system does autonomously:** cron-driven operations, watch loops, testnet claim execution, status reporting.

## Tech used

- Telethon (MTProto) + PySocks via egress proxy — Telegram automation
- Playwright stealth browser — sites that need a browser
- 2captcha — captcha solving
- Direct wallet signing — EIP-191 / EIP-712 SIWE (EVM) and Solana SIWS, with private-key helper scripts
- Bullshot API, X session management (cookie state, slow-drip write pacing: 1 write / 5–10 min, max 6/hour, code-344 handling)
- UpCloud VPS (Ubuntu 24.04), cron-scheduled agent runs, process monitoring

## Strategy / approach

1. **Tracker as source of truth.** 200 entries, each with a status — no task exists outside the tracker.
2. **Direct signing first.** Every wallet login is attempted via private-key signing before browser, WalletConnect, or email OTP.
3. **Respect the platform's limits.** X writes are paced (1 per 5–10 minutes, max 6/hour) instead of hammered — after login rate-limit incidents, pacing is a rule, not a suggestion.
4. **Background-only escalation.** Routine work stays in the background; only a confirmed transaction hash or a definitive failure escalates.
5. **Two agents, one tracker.** The main agent is the worker; the backup agent covers until the main agent confirms each daily — no duplicated work.

## Verified results (as of 29 Nov 2026)

- **Tracker: 200 entries — DONE 32 / ONGOING 58 / PENDING 99 / DEAD 10 / PARKED 1.**
- **X write test succeeded 29 Nov 09:09 WIB** (follow @cubitsrh; quota reset confirmed) — the pacing system works after earlier rate limits.
- **Tonfish FEED card #89967 issued** via the system.
- **Trac testnet claim flow** executed.
- **DAC Blockrium scheduled automation** running (crate openings — see evidence base §8).
- **Daily operations verified 29 Nov 2026:** X write test, Tonfish FEED card #89967 issued, Trac testnet claim flow executed.

No user counts, revenue, or uptime percentages are claimed — none were measured.

## Repo / demo links

- No public repo. Infrastructure details (server IP, SSH, sessions, keys) are **not** published and must never appear in any output.

## What this proves

He architects and operates a real multi-agent production system — not a demo. It runs daily, on a schedule, against live platforms with real rate limits, and it keeps a 200-item portfolio tracked to the item. The transferable skill for an employer: agent orchestration, Linux/VPS operations, rate-limit-aware automation, and disciplined escalation (signal, not noise).
