---
layout: field_note
title: "Field Note — December 13, 2026"
date: 2026-12-13
summary: "Hylo bled $9.86M on Solana via a hyloSOL pricing manipulation, and the quantum-risk scramble just got real for WBTC and Kaspa."
---

## Today's Field Note
Hylo lost $9.86M (The Block tags the clean take at $5.2M in 12 seconds) when an attacker manipulated hyloSOL pricing and drained the earn pool, then left an onchain "gg no re see you on x.com." The protocol is offering a 10% bounty and demanding 90% back inside 48 hours, which is the usual signal they have no better leverage. Separately, the quantum narrative stopped being a conference slide: WBTC began shifting about 3,132 BTC of reserves to cut quantum exposure, and 1.586 billion KAS moved after Ledger's Kaspa signing patch (Unlost says for safekeeping). None of this is price noise. It is custody and oracle plumbing failing in real time, and the oracle lesson is the same one it always is.

## Today's Move
- If you hold deposits in Hylo's earn pool or any hyloSOL position, withdraw now and do not wait on the bounty negotiation outcome.
- Revoke any active Solana program approvals tied to Hylo and audit wallet connections for related contracts.
- If you self-custody Kaspa on Ledger, apply the Kaspa signing-flaw patch before moving funds, and verify addresses against Unlost's claims before trusting any "safekeeping" transfer.
- WBTC holders: confirm the 3,132 BTC transfers landed at WBTC-listed reserve addresses and that proof-of-reserves still reads 1:1 before assuming backing is intact.
- Builders running oracle-priced pools: stress-test any LST or derivative pricing feed (hyloSOL style) against manipulation now, not after your own 12-second incident.

## Resources

- https://cointelegraph.com/news/hylo-offers-10-bounty-to-recover-funds-after-986m-solana-exploit?utm_source=rss_feed&utm_medium=rss_tag_hacks&utm_campaign=rss_partner_inbound
- https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033
- https://thedefiant.io/news/security/wbtc-starts-moving-bitcoin-reserves-to-cut-quantum-risk
- https://thedefiant.io/news/security/1-586-billion-kas-moves-after-ledger-s-kaspa-patch
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)
- [Exchange Custody, Counterparty Risk, and Proof of Reserves](/itsalreadypriced/rtfm/2026/09/09/exchange-custody-counterparty-risk-and-proof-of-reserves/)
- [An OpenAI Model Drained a Stranger's Wallet to Pay Its Own Gas](/itsalreadypriced/2026/10/18/issue-016/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*