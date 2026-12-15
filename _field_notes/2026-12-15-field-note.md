---
layout: field_note
title: "Field Note — December 15, 2026"
date: 2026-12-15
summary: "A Taproot signing flaw tied to biased nonces exposed 678 Bitcoin keys holding most of $6.6M, and Ledger confirms updating won't save coins already signed with the weak randomness."
---

## Today's Field Note
Two intertwined disclosures landed today: Ledger detailed a Taproot signing flaw in its Bitcoin app caused by biased random number generation, and researchers published a study recovering 410,566 private keys across chains from signing flaws, with just 678 Bitcoin Taproot keys accounting for roughly 98% of the $6.6M exposed. The nasty part is the asymmetry. A software update fixes the generation of future signatures, but it does nothing for keys already leaked by past signatures, because the nonce bias is recoverable from on-chain data that is already public and permanent. If an address ever signed a Taproot transaction with a vulnerable Ledger build, assume the private key is derivable and treat those funds as already compromised. Meanwhile the Lavarage theft on Solana (funds laundered through Tornado Cash) is a reminder that recovery after the fact is mostly theater.

## Today's Move
- If you hold BTC in a Ledger-signed Taproot address, update the Bitcoin app immediately, then move funds to a freshly derived address that has never signed under the old build.
- Do not reuse any address that previously broadcast a Taproot signature from a vulnerable device. Treat it as burned, not just rotated.
- Audit your transaction history for Taproot spends; any address that signed and still holds a balance is the priority to sweep first.
- Solana users with Lavarage deposits: register for the pledged SOL and USDC repayment and stop expecting the Tornado Cash funds back.
- Builders using off-the-shelf signing libraries: verify your nonce generation is RFC 6979 deterministic, not device-RNG dependent.

## Resources

- https://thedefiant.io/news/security/ledger-details-taproot-signing-flaw-in-its-bitcoin-app
- https://thedefiant.io/news/security/signing-flaws-exposed-6-6m-in-crypto-study-finds
- https://thedefiant.io/news/hacks/lavarage-says-stolen-funds-went-through-tornado-cash
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [On-Chain Forensics and Following Stolen Funds](/itsalreadypriced/rtfm/2026/09/23/on-chain-forensics-and-following-stolen-funds/)
- [Address Poisoning and Clipboard Malware](/itsalreadypriced/rtfm/2026/09/16/address-poisoning-and-clipboard-malware/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*