# Case Study: Bug-Bounty Vulnerability Research — Authorised Audits

> **Status:** Audits complete · PoCs written but NOT executed · NOT submitted · No payouts
> **Date:** 26–28 Nov 2026
> **Role:** Security researcher (directed AI-assisted audit workflow)
>
> **Honest summary, up front:** findings were assessed, proof-of-concept code was written, but no PoC was executed, no report was submitted, and no bounty was paid. This case study describes research capability — not bounty wins.

## Project

Authorised vulnerability research on public bug-bounty programs: survey the programs, audit the highest-value targets, and write findings with proof-of-concept code — under the programs' own rules, on public scope only.

## Problem

Bug-bounty platforms list dozens of programs with very different scope, rewards, and rules. Blindly picking one wastes weeks. The work needed a triage step first: which programs are actually worth auditing, what is in scope, and what does a valid finding look like for each?

## Goal

Survey the landscape, audit the top targets methodically, produce findings with severity assessments and PoC code, and submit only when authorised, KYC/reputation gates are met, and the PoC is proven.

## His role

Security researcher. He directed the audit workflow, set the target priorities, reviewed findings, and made the submit / don't-submit decisions.

**What he did:** program triage and prioritisation, audit direction (which vulnerability classes to check per target), severity judgement, the decision to hold PoC execution and submission pending his explicit authorisation.

**What AI agents did (under his direction):** read program pages and contract code, ran checklist-based analysis, drafted findings and Foundry PoC code. He reviewed the findings; the PoCs were written, not executed.

## Tech used

- Claude-BugHunter-style checklists (DeFi + token + Solidity vulnerability classes)
- Foundry (`forge test`) — PoC tooling; Anvil mainnet-fork testing
- Platforms: Immunefi, HackenProof, Sherlock, Guardian, Cantina, Vigil

## Strategy / approach

1. **Survey before auditing.** 28 programs surveyed from official platform pages — full study in `~/workspace/bug-bounty/STUDY.md`.
2. **Tier the targets.** Tier S: RAAC (Guardian, $100k, deadline 9 Dec 2026), Metric (Immunefi, $500k). Tier A: Nado ($500k), Veda ($1M/report), Relay ($100k/report cap).
3. **Correct the record.** Several advertised figures were wrong and were corrected in the study (e.g. Stoa ended 17 Nov; Whitechain paused 23 Nov; Quantova max $3k, not $250k; Relay's $100k is a per-report cap).
4. **Audit by class, not by vibe.** Each target was checked against DeFi/token/Solidity vulnerability classes systematically.
5. **Hold the line on submission.** PoCs were written but not executed (forge tests need his explicit authorisation); nothing was submitted without meeting KYC/reputation gates.

## Verified results — findings as assessed in the audit files

| Target | Program / reward | Findings (assessed severity) | Submission state |
|---|---|---|---|
| **Veda** | Sherlock, $1M/report (Critical min $100k) | **1 CRITICAL** — Uniswap V4 swap without SWEEP: swap output is left in the router and anyone can sweep 100% of vault swap output. + 1 Info. | PoC written, **unexecuted**. **Not submitted.** No KYC needed to submit on Sherlock (KYC only before payout) — best submission candidate. |
| **Nado** | HackenProof, $500k | **1 HIGH** — spread health inversion (health_I +40 vs health_M −20) → liquidation deadlock. + 1 Med + 2 Low. | PoC written, unexecuted. Not submitted. Blocked: KYC + HackenProof reputation ≥100 required. |
| **RAAC** | Guardian, $100k pool, deadline 9 Dec 2026 22:00 WIB | 2 Med + 1 Low + 1 Info. | PoC written, unexecuted. Not submitted. KYC required. |
| **Relay** | $100k/report cap | 1 Low + 2 Info. No fund-theft path in EVM settlement (third token in a fixed leg can get stuck in the resolver with no rescue). | PoC written, unexecuted. Not submitted. |
| **Metric** | Immunefi, $500k | **0 valid findings** — do not submit. | Correctly closed with no submission. |

**Survey:** 28 programs studied (see `~/workspace/bug-bounty/STUDY.md`).

**What is NOT claimed:** no submitted reports, no accepted findings, no payouts, no rankings. Any CV or profile that says otherwise is wrong.

## Repo / demo links

- Study: `~/workspace/bug-bounty/STUDY.md` (local workspace — audit detail is not published publicly; share only with explicit approval and after removing any sensitive detail)
- No public PoC repo is linked here — PoCs are unexecuted and unsubmitted.

## What this proves

He can triage 28 programs, audit DeFi contracts by vulnerability class, find a credible Critical (Veda: permissionless sweep of 100% of swap output), and — just as importantly — refuse to over-claim: zero findings at Metric is reported as zero, unexecuted PoCs are reported as unexecuted, and submission gates (KYC, reputation, authorisation) are treated as real constraints. For security work, that honesty is the credential.
