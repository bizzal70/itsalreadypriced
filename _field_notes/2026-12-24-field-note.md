---
layout: field_note
title: "Field Note — December 24, 2026"
date: 2026-12-24
summary: "A $2.8M Butter Network exploit demands cross-chain approval revocations, while two more hacks (Paribu, Evernode) round out an ugly day."
---

## Today's Field Note
Blockaid flagged a $2.8 million exploit of Butter Network's Router V3, and the operational detail that matters is this: the drained permission is a token spend approval, live on every chain where you granted it. That means the risk does not end when the contract is paused on one network, it follows your wallet wherever Butter was used. Separately, Turkey's Paribu reopened withdrawals after a $13.6M hack across 39 unauthorized transfers (the exchange is eating the loss), and Evernode is shutting down and relaunching because its contracts shipped with no emergency pause function, warning holders not to buy EVR. Three incidents, one lesson: open approvals and missing circuit breakers are still how value leaves.

## Today's Move
- Revoke Butter Network Router V3 token approvals on every chain you ever used it (Revoke.cash or the chain's native approval checker), not just the one you remember.
- If you held EVR, stop. Do not buy the live token. Evernode will base the replacement on pre-attack balances, so chasing the current token is burning money.
- Paribu users: confirm your balance reconciled after withdrawals reopened, and rotate API keys and passwords tied to the account regardless.
- Audit your own deployed contracts for a working pause function today. Evernode's failure was architectural, not just operational.
- Sweep for any stale unlimited approvals across routers and bridges while you are already in the revoke tooling.

## Resources

- https://thedefiant.io/news/hacks/blockaid-reports-2-8-million-butter-network-exploit
- https://thedefiant.io/news/hacks/paribu-reopens-withdrawals-after-13-6-million-hack
- https://thedefiant.io/news/hacks/evernode-plans-shutdown-and-relaunch-after-hack
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [On-Chain Forensics and Following Stolen Funds](/itsalreadypriced/rtfm/2026/09/23/on-chain-forensics-and-following-stolen-funds/)
- [Smart Contract Security Best Practices for Builders](/itsalreadypriced/rtfm/2026/10/14/smart-contract-security-best-practices-for-builders/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*