---
layout: field_note
title: "Field Note — December 26, 2026"
date: 2026-12-26
summary: "Coinbase loses $80M to a deposit-processing bug while a Lido operator quietly sits on a breach affecting $289M in staked ETH."
---

## Today's Field Note
Two items worth your attention. Coinbase got exploited on Christmas morning through a deposit-processing bug, draining more than $80 million of its own corporate cash before the fix went in. The company insists customer funds and accounts were untouched, which is plausible but take it as a claim, not a conclusion, until onchain accounting confirms the loss was isolated to treasury. Separately, Lido node operator Launchnodes is winding down its Ethereum validators after a security breach, and onchain analysis shows validators holding roughly $289 million in ETH stopped performing duties two days before Lido disclosed anything. That gap between "validators went dark" and "we told you" is the real signal here.

## Today's Move
- If you stake via Lido, check whether your stake routes through Launchnodes operators and monitor for missed attestations or penalties on your validator set.
- Treat the Launchnodes exit as a reminder to review operator diversity in any Lido or liquid-staking exposure, not a single point of failure.
- Watch the Coinbase incident for follow-up disclosures on the exact attacker addresses and total drained, and don't assume "corporate funds only" is final.
- Builders running deposit-crediting logic: audit for race conditions and double-credit paths in your own deposit processing today, this is the exact class of bug that just cost Coinbase $80M.
- If you run Adminer, patch to 6.3.4 immediately (the official Docker image still ships the vulnerable, pre-auth RCE version rated 9.8).

## Resources

- https://www.coindesk.com/business/2026/12/25/coinbase-exploited-for-usd80-million
- https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Trezors With Cellular Implants and a $400M DPRK Takedown](/itsalreadypriced/2026/11/15/issue-020/)
- [North Korea Slips Into Consensys While macOS Malware Reads Your Telegram](/itsalreadypriced/2026/07/19/issue-003/)
- [One Laptop, EIP-7702, and a $6.3B Hole at Binance](/itsalreadypriced/2026/11/01/issue-018/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*