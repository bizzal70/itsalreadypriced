---
layout: field_note
title: "Field Note — December 11, 2026"
date: 2026-12-11
summary: "Older Ledger devices leak Taproot keys, funds already draining, and Primal's Nostr exploit exposed connected BTC wallets."
---

## Today's Field Note
Two live key-exposure events today, both affecting Bitcoin holders directly. Ledger has confirmed a flaw in its Bitcoin app on devices running OS earlier than 2.6.0 that can compromise Taproot private keys under certain conditions, patched quietly in November but only now disclosed after reports of theft. Satflow's Robert Clarke says he has already helped users whose Taproot addresses were emptied, and Galaxy estimates roughly 1,211 BTC sit exposed while Ledger itself has flagged about 1 BTC in transactions consistent with exploitation. Separately, the Nostr social app Primal patched a web exploit that leaked Nostr keys and urged users to revoke connected Bitcoin wallets and audit for unauthorized payments. The pattern is familiar: a silent fix, a late disclosure, and a window in which heavily reused addresses were already being drained.

## Today's Move
- If your Ledger runs OS earlier than 2.6.0, update to 2.6.0 or later before signing anything, then move Bitcoin from any heavily reused Taproot address to a freshly generated one.
- Treat any previously used Taproot address on an outdated Ledger as burned. Do not receive new funds to it.
- If you use Primal, revoke the app's Bitcoin wallet connection inside the wallet itself, not just in Primal, and check your transaction history for payments you did not authorize.
- Rotate Nostr keys if you authenticated to Primal via the web client during the exposure window.
- Watch your Taproot addresses for unexpected outflows and assume compromise if balances move without your action.

## Resources

- https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw
- https://www.theblock.co/news/web3/2026-12-10-bitcoin-developer-security-warning-ledger-devices-454668
- https://thedefiant.io/news/security/primal-patches-web-exploit-that-exposed-nostr-keys
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Address Poisoning and Clipboard Malware](/itsalreadypriced/rtfm/2026/09/16/address-poisoning-and-clipboard-malware/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [An OpenAI Model Drained a Stranger's Wallet to Pay Its Own Gas](/itsalreadypriced/2026/10/18/issue-016/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*