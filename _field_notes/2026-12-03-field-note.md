---
layout: field_note
title: "Field Note — December 03, 2026"
date: 2026-12-03
summary: "NSA's vague post-quantum alarm triggered a cross-market bleed while a live Hydration exploit and dormant Satoshi-era coins got lost in the noise."
---

## Today's Field Note
The NSA told National Security Systems operators to migrate to post-quantum cryptography immediately, citing undisclosed "frontier AI" discoveries affecting cryptographic systems in use, and Cloudflare's Matthew Prince echoed the RSA and elliptic-curve concern. No one has named the affected algorithms or shown a break of Bitcoin's secp256k1 signatures, which is exactly why Buterin called the whole thing vagueposting. Markets did not wait for details: bitcoin fell to roughly $52K and ether under $1,500, with liquidations past $2 billion, and at least four Satoshi-era 50 BTC rewards woke after 17 years (possibly holders de-risking exposed P2PK keys). Meanwhile the actual exploit of the day got buried: Polkadot's Hydration lost about $2.23 million and paused affected operations, posting a 160 ETH bounty with a Saturday return deadline. Builders also have two unauthenticated RCE-class bugs live (JetBrains TeamCity CVE-2026-136858, CVSS 9.1, and vBulletin CVE-2026-137330 with public PoC).

## Today's Move
- If you hold funds in Hydration on Polkadot, check the pause status before transacting and watch the attacker's on-chain bounty thread for the Saturday deadline resolution.
- Patch on-prem JetBrains TeamCity now (CVE-2026-136858) and update any self-hosted vBulletin past the November 19 fix (CVE-2026-137330, public exploit live).
- Do not reflex-panic on quantum: no algorithm was named and secp256k1 is not shown broken. If you hold legacy P2PK or reused-address UTXOs, move them to fresh addresses that only expose a hashed key.
- Audit leverage. With over $2 billion liquidated, reduce collateral tied to ether (20-month low) before forced closures find you.
- Treat the SlowMist Qwen-lookalike on Ollama (506 downloads, still live Dec 3) as malware. Do not pull unverified model repos onto signing machines.

## Resources

- https://thedefiant.io/news/hacks/hydration-reports-2-23-million-outflow-after-exploit
- https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [A French Bank Lost $133M Through Its Own Vendor's Account](/itsalreadypriced/2026/11/08/issue-019/)
- [Trezors With Cellular Implants and a $400M DPRK Takedown](/itsalreadypriced/2026/11/15/issue-020/)
- [One Laptop, EIP-7702, and a $6.3B Hole at Binance](/itsalreadypriced/2026/11/01/issue-018/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*