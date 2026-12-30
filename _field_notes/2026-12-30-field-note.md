---
layout: field_note
title: "Field Note — December 30, 2026"
date: 2026-12-30
summary: "Bittensor halts block production after a ~$39M TAO drain, with a post-quantum key in the mix and Wrapped TAO depegged; Coinbase eats $87.5M on a Christmas Day Solana deposit exploit."
---

## Today's Field Note
Bittensor stopped producing blocks after roughly $39 million in TAO left five accounts, and the chain remains stalled with native transfers, staking, and bridge redemptions frozen. The uncomfortable detail: on-chain records show one transfer of about 108,000 TAO signed with a post-quantum (quantum-resistant) key, with no indication of how that key got added to the account. Wrapped TAO depegged hard, briefly trading around $13 and roughly 26% under native TAO, with one wallet dumping $6.46 million of bridge-minted wTAO in under an hour. Separately, Coinbase confirmed an $87.5 million loss from a Christmas Day exploit abusing Solana deposit crediting, now patched with an automated safeguard that halts Solana processing. Founder repayment pledges are not restored funds, so treat both situations as still open.

## Today's Move
- If you hold Wrapped TAO on Ethereum, assume you cannot redeem for native TAO while Bittensor is halted; price any trade against that locked bridge, do not treat the peg as real.
- Do not bridge into or out of TAO until block production resumes and the team explains the post-quantum key provenance.
- Watch the five drained Bittensor accounts and the wallet that offloaded $6.46M in wTAO on Uniswap for continued movement or laundering.
- If you deposited to Coinbase via Solana around Dec 25, confirm your balances and flag any mismatched or reversed credits with support.
- Review any protocol you run that credits deposits before finality (Coinbase's flaw pattern); add confirmation delays or circuit breakers today.

## Resources

- https://thedefiant.io/news/security/bittensor-records-show-post-quantum-key-in-tao-transfer
- https://thedefiant.io/news/defi/wrapped-tao-rebounds-but-trails-tao-as-bittensor-stalls
- https://thedefiant.io/news/hacks/wallet-sells-6-46-million-in-wrapped-tao-in-under-an-hour
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Coinbase Lost $86M to Its Own Deposit Bug on Christmas Day](/itsalreadypriced/2026/12/27/issue-026/)
- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)
- [North Korea Cleared $8.6B of a $10B Year, and Audits Didn't Help](/itsalreadypriced/2026/12/20/issue-025/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*