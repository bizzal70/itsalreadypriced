---
layout: field_note
title: "Field Note — December 31, 2026"
date: 2026-12-31
summary: "The NSA pulled P-256 and Ed25519 deprecation forward eight years while Bittensor's thief gets traced across 12 chains and 19 hits."
---

## Today's Field Note
Two things cut through the year-end noise. First, NIST has deprecated P-256 and Ed25519 and will disallow them for new signatures and key establishment after December 31, 2027, eight years ahead of the October schedule, after AI-assisted math advances weakened ECC, DSA, and Diffie-Hellman. That is the curve family under most of your wallet signing and TLS, and the clock just got shorter. Second, Chainalysis and Arisk tied the Bittensor theft (roughly 7,871 ETH, about $12.4 million from TAO sales) to a cross-chain wallet network spanning at least 12 blockchains and 19 incidents since September, with earlier loot financing later hits. This is one operator compounding, not a scattering of unrelated events.

## Today's Move
- Inventory where you rely on P-256 (secp256r1) and Ed25519 for signing and key exchange, and start mapping a migration path to ML-KEM and ML-DSA before the 2027-12-31 cutoff bites.
- If you build Bitcoin tooling, treat secp256k1 as a single point of failure. Follow the Waystone Pay to Merkle Root draft but do not ship new wallets relying solely on it (Corallo's point).
- Watch the two Chainalysis-flagged Bittensor cashout addresses and the broader 12-chain network, and screen incoming TAO and ETH deposits against them.
- If you run GitHub Actions on self-hosted runners, confirm you are covered by yesterday's fix and audit any workflow runs from the disclosure window.
- FlashMall users on BNB Smart Chain: the trading vault was drained ($143.7K, no MUSD or MAI left for withdrawals). Stop depositing and exit if you can.

## Resources

- https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html
- https://thedefiant.io/news/hacks/chainalysis-links-bittensor-theft-to-synfutures-attack
- https://thedefiant.io/news/hacks/arisk-links-bittensor-hack-funds-to-cross-chain-wallet-network
- https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [The Week AI Agents Learned to Sign Away Your Whole Balance](/itsalreadypriced/2026/10/25/issue-017/)
- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [A French Bank Lost $133M Through Its Own Vendor's Account](/itsalreadypriced/2026/11/08/issue-019/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*