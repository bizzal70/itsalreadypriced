---
layout: field_note
title: "Field Note — December 17, 2026"
date: 2026-12-17
summary: "A live PoolTogether approval exploit, a Tornado Cash exit warning tied to an undisclosed crypto flaw, and a Binance custodian fighting for $1.17B in frozen USDC."
---

## Today's Field Note
Three things worth your attention. First, PoolTogether is bleeding: Revoke.cash pegs roughly $165,000 drained on Ethereum through stale Pod approvals, and the ugly part is that wallets holding zero USDC or DAI are still exposed if an old approval is live. Second, Ethereum Foundation's Justin Drake is telling Tornado Cash users to exit "over the coming days," and he dropped that a seven-person EF team found a "much more devastating attack" on elliptic curve cryptography that remains undisclosed. That is not a drill you want to be slow on; when the people who build the thing start quietly telling you to leave, you leave. Third, the Binance custodian case grinds on, with the custodian claiming $342M of the $1.17B frozen USDC never left its addresses, next status conference Jan. 29.

## Today's Move
- Open Revoke.cash and kill any PoolTogether Pod approvals on Ethereum now, even on wallets you think are empty.
- Audit all ERC-20 approvals while you are in there; stale unlimited approvals are the attack surface here.
- If you have funds in Tornado Cash, begin withdrawing this week per Drake's warning, do not wait for the ECC disclosure.
- Treat any hot wallet with old Ethereum approvals as compromised-until-proven-clean and migrate funds to a fresh address.
- If you are exposed to the frozen USDC forfeiture (Binance custodian), note the Jan. 29 status conference and track filings.

## Resources

- https://thedefiant.io/news/hacks/pooltogether-users-urged-to-revoke-old-pod-approvals
- https://thedefiant.io/news/hacks/binance-custodian-seeks-return-of-1-17b-in-frozen-usdc
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [Address Poisoning and Clipboard Malware](/itsalreadypriced/rtfm/2026/09/16/address-poisoning-and-clipboard-malware/)
- [Lazarus Laundered $600M of Binance's Hack Through THORChain](/itsalreadypriced/2026/11/29/issue-022/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*