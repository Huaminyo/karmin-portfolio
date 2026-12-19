# Case Study: Verdict — BSC Prediction Market

> **Publication note:** The owner approved publishing this case study on his
> public portfolio website with his name attached (decision 29 Nov 2026).
>
> **Status:** MVP built + fork-E2E verified · Testnet deploy pending · Mainnet deferred by owner decision
> **Date:** November 2026 (as of 29 Nov 2026)
> **Role:** Product owner + technical director

## Project

Verdict is a binary YES/NO prediction market on BNB Smart Chain (BSC). Users bet on an outcome; winners split the losing side's pool. No AMM, no oracle price feed for settlement — parimutuel pools.

## Problem

Most prediction markets are either centralised (the operator holds funds and decides outcomes) or over-engineered (AMM pricing, complex oracle dependencies). The goal was a minimal, auditable on-chain market that a small team could actually ship and verify end-to-end:

- Funds must be safe even if the operator disappears.
- Payout math must be exact, not approximately right.
- Edge cases (no bets on the winning side, nobody bets at all) must refund, not trap funds.

## Goal

Build a working MVP — smart contract + frontend — prove the payout math exactly on a mainnet fork, and prepare a testnet deployment. Mainnet only after the website is finished and the owner decides.

## His role

Product owner and technical director. He defined the product spec, the fee and refund rules, the architecture, and the verification bar. He directed the AI-assisted build, reviewed outputs, and verified results against on-chain data himself.

**What he did:** spec and architecture decisions, fee/refund rules (2% fee, capped at 5% in code; minimum bet 0.001 BNB; full refund if no winner-side bets), E2E verification criteria, go/no-go decisions on testnet and mainnet.

**What AI agents did (under his direction):** wrote the Solidity contract and Foundry tests, built the React + Vite + viem frontend (4 pages), ran the fork tests, drafted documentation. He reviewed and verified the outputs — he does not present agent-written code as hand-typed code.

## Tech used

- Solidity (Foundry) — smart contract, unit tests
- React + Vite + viem — frontend (4 pages, English-only)
- Anvil — BSC mainnet-fork testing
- BSC testnet / mainnet

## Strategy / approach

1. **Spec first.** The rules were written down before code: parimutuel pools, 2% fee, minimum bet, refund rules, reentrancy guard, checks-effects-interactions.
2. **Test the money math first.** 62 Foundry unit tests before any frontend polish.
3. **Prove it on a fork, not just in unit tests.** Ran end-to-end flows against a real BSC mainnet fork (anvil, block 135680827) and checked every payout to the exact wei.
4. **Ship the frontend, pause the launch.** The public site is live as a web space ("Queued for launch"). Testnet deployment is pending testnet BNB; mainnet is deliberately deferred.

## Technical challenges & how they were solved

| Challenge | Solution |
|---|---|
| Payout rounding could leave dust or short-change winners | Parimutuel math verified to the exact wei on a fork — see verified results below |
| No bets on the winning side would trap the pool | Contract refunds all bettors in full; verified in fork E2E (Market 1) |
| Reentrancy / fund-safety risk | Reentrancy guard + checks-effects-interactions pattern in the contract |
| Testnet deployment blocked | Testnet BNB sourcing in progress (Alchemy / QuickNode signup); launch not faked or rushed |
| Seed-market timing | Seed markets resolve 1 Dec 2026 — schedule tracked, not improvised |

## Verified results (numbers only — no invented metrics)

- **62 Foundry unit tests pass.**
- **Fork E2E on BSC mainnet fork (anvil, block 135680827) — PASSED with exact math:**
  - Market 0: pool 0.09 BNB, fee 0.0018 BNB, claims 0.0588 / 0.0294 BNB — exact.
  - Market 1: no-winner full refund — verified.
- **Contract on fork:** `0xa82449d82bc455c376a88f2ae0285cbba8a5dd59`
- **Frontend:** complete, 4 pages.
- **Public site:** live as a web space ("Queued for launch").
- **What is NOT claimed:** no mainnet deployment yet, no users, no trading volume, no revenue. Testnet deploy is pending; mainnet is deferred by owner decision.

## Repo / demo links

- Source: `~/workspace/verdict/SPEC.md`, `~/workspace/verdict/FORK-E2E-REPORT.md`, `~/workspace/verdict/repo/` (local workspace — not a public link; do not publish without approval)
- Public site: live web space, "Queued for launch" (URL not published in this kit — confirm before sharing)

## What this proves

He can take a DeFi product from spec → contract → exact-math verification on a mainnet fork → frontend → staged launch decision, and he can say "not yet" to mainnet when the conditions are not right. That discipline — verifying payout math to the wei and deferring launch rather than shipping untested — is the point of this case study.
