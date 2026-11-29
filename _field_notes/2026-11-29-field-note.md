---
layout: field_note
title: "Field Note — November 29, 2026"
date: 2026-11-29
summary: "A privileged-mint rug drains $5.71M from Pots Money on BNB Chain, and WLFI's record-low spiral exposes a circular loan on a protocol its own CTO co-founded."
---

## Today's Field Note
Pots Money's IBS lost 5.71M USDT in two PancakeSwap trades on BNB Chain, with Blockaid tracing the initial mint to a privileged governance account and the pool left holding about 76 USDT. This is the usual shape: not a clever exploit, just an admin key doing what admin keys do. Separately, WLFI hit a record low after World Liberty quietly repaid debt on Dolomite (a protocol co-founded by WLFI's own CTO) to drop its liquidation price from above $0.02 to roughly $0.0063, while USD1 briefly depegged and Justin Sun called for delistings. Both items point at the same lesson, which is that governance keys and insider-adjacent lending venues are the real attack surface, not the smart contract math.

## Today's Move
- If you hold IBS or have LP in the Pots Money PancakeSwap pool, treat it as a total loss and revoke any approvals to its contracts now.
- Watch the identified drainer wallet flagged by PeckShield for bridge or CEX deposits, and file alerts so you can see where the 5.71M USDT moves.
- Audit any BNB Chain position you hold for privileged mint or owner functions, and exit anything where a single governance account can mint supply.
- If exposed to WLFI or USD1, reduce or exit, and do not treat USD1 as a reliable stable leg after its depeg.
- Builders and lenders: flag circular insider loans (like WLFI's Dolomite position) in your risk models, since the liquidation price can be moved by the borrower.

## Resources

- https://cointelegraph.com/news/pots-money-ibs-exploit-drains-571m-in-usdt-on-bnb-chain?utm_source=rss_feed&utm_medium=rss_tag_hacks&utm_campaign=rss_partner_inbound
- https://thedefiant.io/news/hacks/pots-money-pool-loses-5-72-million-usdt-in-two-trades
- https://www.theblock.co/news/defi/2026-11-28-wlfi-plunges-to-record-low-as-trump-backed-project-props-up-loan-on-protocol-co-founded-by-its-cto-447602
- https://thedefiant.io/news/defi/world-liberty-says-it-lowered-wlfi-liquidation-price
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)
- [Multisig and Threshold Signing, Beyond Buying a Safe](/itsalreadypriced/rtfm/2026/07/29/multisig-and-threshold-signing-beyond-buying-a-safe/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*