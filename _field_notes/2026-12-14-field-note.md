---
layout: field_note
title: "Field Note — December 14, 2026"
date: 2026-12-14
summary: "Etherscan got popped through two fresh Microsoft IIS/ASP.NET bugs, and two crypto apps froze withdrawals on the same day."
---

## Today's Field Note
Etherscan disclosed that attackers breached some of its servers by exploiting two recently disclosed Microsoft flaws, NemesIIS (CVE-2026-142748) and IIS2Bleed (CVE-2026-145705). The explorer is patching and rotating credentials but has not confirmed whether customer API keys leaked, which matters because a huge chunk of tooling and dashboards hardcode Etherscan keys and trust its responses. Separately, two custodial apps went dark on the same day: Australia's Bamboo entered voluntary administration with $18.4 million in user funds frozen, and BitMart's Cayman parent had its board stripped by court order with withdrawals still frozen. The through-line is boring and operational: your counterparty risk is in unpatched Windows servers and thin custodians, not in exotic contract bugs.

## Today's Move
- Rotate any Etherscan API keys in your bots, dashboards, or backend services today, and do not assume cached responses from the breach window are trustworthy.
- If you self-host anything on Windows/IIS or ASP.NET, patch CVE-2026-142748 and CVE-2026-145705 now, these are being actively exploited in the wild.
- Get funds off Bamboo and BitMart if you still have balances there, assume withdrawals stay frozen and treat deposits as locked claims, not spendable.
- Audit where your stack blindly trusts a single explorer for balances or tx confirmation, add a second data source so one compromised provider cannot feed you bad state.
- Check the Vite advisory (CVE-2026-140097) if you build with it, the active campaign is stealing Claude Code, Codex, and Gemini CLI tokens from dev machines.

## Resources

- https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html
- https://thedefiant.io/news/security/etherscan-discloses-server-breach-after-security-review
- https://www.theblock.co/news/business/2026-12-14-bamboo-halts-withdrawals-455095
- https://www.coindesk.com/policy/2026/12/14/cayman-islands-court-strips-bitmart-board-of-power-and-hands-control-to-provisional-liquidators
- https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Smart Contract Security Best Practices for Builders](/itsalreadypriced/rtfm/2026/10/14/smart-contract-security-best-practices-for-builders/)
- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)
- [Exchange Custody, Counterparty Risk, and Proof of Reserves](/itsalreadypriced/rtfm/2026/09/09/exchange-custody-counterparty-risk-and-proof-of-reserves/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*