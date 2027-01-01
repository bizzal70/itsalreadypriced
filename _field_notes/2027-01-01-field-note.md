---
layout: field_note
title: "Field Note — January 01, 2027"
date: 2027-01-01
summary: "Justin Drake tells RAILGUN and Privacy Pools users to exit over a suspected BN254 weakness, while Relay halts crosschain service after an ~$11M exploit."
---

## Today's Field Note
Two things worth your attention, both pointing at the same lesson: when a credible researcher says "get out" before publishing proof, you get out and argue later. Justin Drake is now urging RAILGUN and Privacy Pools users to withdraw, escalating his Dec. 6 advisory and warning roughly $500M sitting in pools that lean on the BN254 pairing curve could be drained within days or weeks. No public proof of a break, which is the uncomfortable part, but the asymmetry favors exiting a privacy pool you can re-enter later. Separately, Relay paused its crosschain service after a suspected exploit ZachXBT pegs near $10.9M. Relay claims no user funds at risk, but "working on a fix" with no restore timeline means assume the bridge is closed.

## Today's Move
- If you hold funds in RAILGUN or Privacy Pools, withdraw now. You can re-shield later once a post-mortem exists.
- Builders with contracts calling the BN254 pairing precompile (0x08): audit your dependency on it now. An Ethereum sample found only 35 distinct contracts hitting it directly, so check if you are one.
- Stop routing through Relay. Cancel pending crosschain orders and do not bridge via Relay until they publish a root cause and restore timeline.
- Watch the Relay exploiter flow and ZachXBT's thread for the attacker address before moving related funds.
- Revoke any standing token approvals you granted to Relay contracts as a precaution.

## Resources

- https://thedefiant.io/news/security/justin-drake-urges-railgun-and-privacy-pools-users-to-exit
- https://thedefiant.io/news/hacks/relay-pauses-crosschain-service-amid-suspected-exploit
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [On-Chain Forensics and Following Stolen Funds](/itsalreadypriced/rtfm/2026/09/23/on-chain-forensics-and-following-stolen-funds/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [North Korea Cleared $8.6B of a $10B Year, and Audits Didn't Help](/itsalreadypriced/2026/12/20/issue-025/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*