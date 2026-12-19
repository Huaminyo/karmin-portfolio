# Case Study: AgentPass — Binance Agent ID Hackathon (BSC Mainnet)

> **Status:** Mainnet LIVE · Hackathon submission pending (verification + interaction-count gates)
> **Date:** November 2026 (verified on-chain 20 Nov 2026)
> **Role:** On-chain analyst / technical auditor for the submission
> **Hackathon:** Binance Wallet × BNB Chain Agent ID Hackathon — $60,000 USDC prize pool, submission window 18 Nov–9 Dec 2026

## Project

AgentPass is an NFT + token + staking + forge + marketplace system on BSC mainnet, integrated with Binance Agent ID. Holders mint a Genesis NFT, earn and stake the $APASS token, forge items, and trade on a built-in marketplace.

- **Live site:** https://agentpass.fun (chainId 0x38 = BSC mainnet)

## Problem

A hackathon submission is only as strong as its on-chain evidence. The team needed to prove, before submitting, that:

1. All contracts were actually deployed and live on BSC mainnet.
2. The Agent ID integration was real — enforced in code, not just claimed in a pitch.
3. The submission met the hackathon's verification and usage gates (verified contracts, ≥30 Agent ID addresses interacting).

## Goal

Verify every contract on-chain, confirm the Agent ID integration from source, document the exact state for the submission, and identify honestly what was still blocking submission.

## His role — stated precisely

**On-chain analyst / technical auditor.** He directed verification and hackathon strategy. **He did NOT write the contracts** — they were built by a separate agent. His work was verification, analysis, and submission strategy.

**What he did:** directed the on-chain verification (direct BSC RPC + Sourcify), read contract source to confirm the Agent ID gate, compiled the evidence file, assessed the submission blockers, and made the go/no-go call on what to claim.

**What AI agents did (under his direction):** built the contracts, built the site, fetched on-chain data, drafted reports. He verified the findings against RPC and Sourcify himself.

## Tech used

- BSC mainnet — direct RPC (`eth_call`, contract code checks)
- Sourcify — source verification
- BscScan — contract state (totalSupply, mint counts)
- Binance Agent ID registry

## Strategy / approach

1. **Verify, don't trust.** Checked each of the 7 contracts for deployed code on BSC mainnet via direct RPC.
2. **Read the source.** Confirmed via Sourcify that `genesisMint()` requires the Agent ID registry `balanceOf() > 0` — the integration is enforced on-chain.
3. **Record exact state.** Total supply, mint counts, fixed token supply — all recorded with contract addresses.
4. **Name the blockers.** Submission was not forced through; the two open gates were documented instead.

## Verified results (on-chain, 20 Nov 2026)

**7/7 contracts have code on BSC mainnet:**

| Contract | Address | Verified state |
|---|---|---|
| NFT (Genesis) | `0xab089e3e7f995c5ed0a12e854d19c6756903b7e1` | Sourcify **exact_match**; totalSupply 2,562; genesisMinted 2,518 / 4,444 (4,444 free-holder allocation + 5,556 paid @ 0.0014 BNB) |
| $APASS token | `0xCfe3E47e6B3C142b3A06F7a6307E7969C9faC261` | 1 billion fixed supply |
| Staking | `0x7e9eaE6710201a9cEe61190038f539Bc0E8cceC5` | Code live on mainnet |
| Forge | `0x228EFe4b1561d0DAbB0C8e4438770026a2844586` | Code live on mainnet |
| Reward | `0x649264Cd31d85F504e9B6FcC2f5732A5e0b0A589` | Code live on mainnet |
| Marketplace | `0x3ac41321971269edc6406b62dacd60b83b0d707d` | Code live on mainnet; 7.5% royalty |
| Presale | `0xd7936741c3cb0389fbf502d748ec009f6f8179f8` | Code live on mainnet; 0.02 BNB/wallet |

**Key finding:** `genesisMint()` requires Agent ID registry `balanceOf() > 0` — Agent ID integration confirmed in code via Sourcify.

**Submission blockers (stated honestly):**

- Only the NFT contract is Sourcify-verified (exact_match, 2 Nov 2026); the other 6 contracts are not yet verified.
- The 30-Agent-ID-address interaction count is unconfirmed — blocked by free-RPC rate limits; a BscScan API key is needed.
- No submission has been made yet; no prize, ranking, or payout is claimed.

## Repo / demo links

- Live site: https://agentpass.fun
- Evidence: `~/workspace/hackathon-agent-id/AGENTPASS-ONCHAIN.md`, `~/workspace/hackathon-agent-id/RESEARCH.md` (local workspace files)

## What this proves

He can audit a live multi-contract mainnet system, verify an integration claim from source code rather than marketing copy, and report blockers honestly instead of submitting a weak entry. For a hiring manager, the signal is: this person checks the chain before he checks the pitch deck.
