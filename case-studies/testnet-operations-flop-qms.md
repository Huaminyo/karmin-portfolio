# Case Study: Testnet Operations — FLOP + QMS Network

> **Status:** Ongoing testnets (FLOP scored phase not yet started; QMS testnet resets early Dec 2026)
> **Date:** 27–28 Nov 2026
> **Role:** Testnet participant + auditor (FLOP) · Testnet operator (QMS)

## Project

Hands-on participation in two live testnets, treated as operations work: claim faucets, execute on-chain actions, verify proofs, complete community onboarding — and document everything with transaction / sequence evidence.

## Problem

Testnets reward disciplined, verifiable participation — not clicking around. Each network has its own identity system, faucet rules, cooldowns, and community gates. The work is to participate correctly, keep proof, and not lose progress to a reset or a missed onboarding step.

## Goal

Participate in both testnets end-to-end, produce verifiable on-chain / protocol proof, and complete the community onboarding each project requires for participation to count.

## His role

He operated both testnets directly: ran the transactions, managed identities and cooldowns, completed Discord verification, and kept the audit trail.

**What he did:** faucet claims, swaps, LP positions, gameplay transactions, DID identity management, Discord onboarding, proof verification.

**What AI agents did (under his direction):** drafted scripts and clients (e.g. the FLOP curl wrapper), monitored cooldowns, kept the tracker updated. He executed and verified.

## Tech used

- FLOP: DID identity (`did:key`), `say` / `proof` gameplay protocol, faucet with IP cooldown
- QMS Network: L1 testnet, chain 19480, faucet (10 QMS/request, 4×/24h, PoW argon2d + Turnstile), WQMS→USDC swaps, LP
- Discord: Pandez Guard verification, QMSBot authorisation
- Tooling: `~/workspace/qms/qms_faucet.py`, `~/workspace/qms/qms_swap.sh`, `~/workspace/flop/flop_curl_say.py`

---

## Part A — FLOP testnet + DID gameplay audit

- **Identity:** DID `did:key:z6Mkg51h3k2sYhiVA9rHrqrbVYHSgWTjFWjn1xh7SDESv7N9`; SS58 `5CcCJYVa6RkgSTU9QDmon2wLtZvRasAnVgFvnDTZHowbnyPm`
- **Verified (28 Nov):** `say` lobby seq **172883266** + hx seq **6857** sent; `proof` v2 **VALID**.
- **Public audit repo:** https://github.com/Huaminyo/technocore-did-gameplay-audit (commit `6b32ea1`, `proof.json` `061ae28`)
- **Decisions:** a `tclk` deal was **not** taken (job unclear, PaperRail unaudited). Balances: testnet + devnet 0.
- **Operations:** faucet IP cooldown until ~21:35 WIB 28 Nov (retry 21:37); daily `say` cron `flop-daily-say` ~15:52 WIB.
- **Status:** scored phase not yet started; ongoing.

## Part B — QMS Network testnet

- **Verified (27 Nov):** faucet claimed **2× (20 QMS total)**; WQMS→USDC swap executed; LP positions opened. Chain 19480.
- **Community onboarding (27 Nov 05:31–05:39 WIB, browser):** joined the QMS Network Official Discord server (guild `1537025615616811059`, 27,932 members) via `discord.gg/qmsnetwork`; passed Pandez Guard verification (captcha 4-2-2-5-3-6, 10 rules approved); authorised QMSBot (`verify.qms.finance`, "No X account linked").
- **Honest blocker:** the QMSBot checklist shows "0 of 2 done" — (1) link X account, (2) follow @QMSNetwork — which needs a manual browser step with X login/authorisation, then a checklist refresh in #waiting-room to earn the Qubits role and unlock #quanta-testnet + #quanta-raffle. A later Discord login attempt (27 Nov 07:08–07:27) failed — saved password rejected, reset required. Wallet submission + Week 3 raffle post are therefore **on hold**, not done.
- **Status:** ongoing; testnet **resets early Dec 2026**. Remaining: submit wallet in Discord #quanta-testnet + raffle content in #quanta-raffle — without these, swaps/LP may not be counted by Quanta.

## Repo / demo links

- FLOP audit repo: https://github.com/Huaminyo/technocore-did-gameplay-audit
- QMS tooling (local): `~/workspace/qms/qms_faucet.py`, `~/workspace/qms/qms_swap.sh`
- FLOP tooling (local): `~/workspace/flop/flop_curl_say.py`

## What this proves

He runs testnets as operations, not tourism: identities managed, proofs validated and published, cooldowns respected, community gates completed — and blockers reported plainly (the QMS X-link step and the Discord password reset) instead of claimed as done. That is exactly the discipline testnet and DevRel-adjacent roles need.
