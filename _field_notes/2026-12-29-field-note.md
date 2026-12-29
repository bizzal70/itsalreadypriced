---
layout: field_note
title: "Field Note — December 29, 2026"
date: 2026-12-29
summary: "A wallet-level breach at eCash's Cashtab and a live Swerve Finance exploit tied to a serial attacker headline a day of small but sharp incidents."
---

## Today's Field Note


## Today's Field Note
Two things on the chain demand attention before the market noise. eCash is telling anyone who opened the Cashtab web wallet during a roughly five hour window on Dec. 27 to treat their recovery phrase as compromised, which means any seed that touched that site is burnt and must be abandoned, not just emptied. Separately, CertiK linked the wallet behind Monday's Swerve Finance exploit to about a dozen prior hacks, two of them over $1 million, so this is a repeat operator working a playbook, not a one-off. Add the quieter cleanup items: Pareto is warning users to revoke two 2020-era Idle Finance approval contracts on Ethereum, and Save paused deposits and borrowing on Solana after a ~$10K exploit while leaving withdrawals open. None of these are catastrophic in isolation, but they share a theme: old approvals and compromised frontends are still the cheapest way in.

## Today's Move
- If you opened Cashtab (eCash) on Dec. 27, generate a brand new seed on a clean device and move funds there now. Do not reuse the old phrase anywhere.
- Revoke the two 2020 Idle Finance approval contracts on Ethereum flagged by Pareto using Revoke.cash or Etherscan's token approval tool.
- If you hold positions on Save (Solana), use the still-open withdrawal and loan-repayment paths to exit while deposits and borrowing stay paused.
- Watch the Swerve Finance exploiter wallet (per CertiK/GoPlus) and treat any contract it has interacted with as suspect; pull liquidity from Swerve-related pools.
- Audit your full approval list this week, not just today's named contracts. Old, forgotten grants are the recurring entry point.

## Resources

- https://thedefiant.io/news/hacks/ecash-urges-users-to-move-funds-after-cashtab-breach
- https://thedefiant.io/news/hacks/certik-links-swerve-exploit-wallet-to-about-a-dozen-hacks
- https://thedefiant.io/news/security/pareto-urges-users-to-revoke-old-idle-finance-approvals
- https://thedefiant.io/news/hacks/save-pauses-deposits-and-borrowing-after-reported-exploit
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [Field Note — December 28, 2026](/itsalreadypriced/field-notes/2026/12/28/field-note/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*