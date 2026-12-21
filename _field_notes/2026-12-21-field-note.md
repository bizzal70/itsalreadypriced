---
layout: field_note
title: "Field Note — December 21, 2026"
date: 2026-12-21
summary: "FBI names the fake firm behind the $6.3B Binance TraderTraitor heist, Keycloak is being actively exploited for passwordless admin takeover, and a Dogecoin bridge gets drained via 2 septillion fake DOGE."
---

## Today's Field Note
Three live threads today. The FBI has named "CITA" as the fictitious blockchain firm North Korea's TraderTraitor (Jade Sleet, UNC4899) used to social-engineer DevOps staff, the same crew tied to the $6.3B Binance heist. In parallel, a critical Keycloak authentication bypass is reportedly being exploited in the wild to hijack accounts, including admins, with no password and no MFA, which matters to anyone running Keycloak as their identity layer. And a wrapped-DOGE bridge (doge.gay) was drained after an attacker minted roughly 100 billion tokens (nominally "2 septillion" fake DOGE), netting about 1,353 ETH (~$5M) in a single sale, prompting Bitget to disable GALA and GALA-adjacent flows. None of these are novel, which is the point: the same DevOps targeting and bridge mint bugs keep working.

## Today's Move
- If you run Keycloak, patch to the fixed release now, then force-rotate admin credentials and audit session and service-account logins for unauthorized access.
- DevOps and crypto-firm engineers: treat unsolicited recruiter or "collaboration" contacts as hostile. Verify any "CITA"-style firm out of band, and never run code or "coding tests" from strangers on a machine with key access.
- Exit any doge.gay wrapped-DOGE bridge positions and revoke token approvals tied to that bridge contract. This is wrapped DOGE, not native Dogecoin, so check what you actually hold.
- Hold off on moving GALA on Solana until Gala Games confirms; Bitget and Kraken have disabled or flagged deposits and withdrawals.
- Watch the attacker's cash-out address and assume any minted-token bridge you use could have the same unchecked mint path.

## Resources

- https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html
- https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/
- https://www.coindesk.com/tech/2026/12/21/dogecoin-bridge-loses-usd5-million-after-attacker-mints-2-septillion-fake-doge
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [Upgradeable Contracts and the Admin Key Problem](/itsalreadypriced/rtfm/2026/08/12/upgradeable-contracts-and-the-admin-key-problem/)
- [Bridge Risk and Why Cross-Chain Is the Weakest Link](/itsalreadypriced/rtfm/2026/08/05/bridge-risk-and-why-cross-chain-is-the-weakest-link/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*