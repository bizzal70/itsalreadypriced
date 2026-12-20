---
layout: field_note
title: "Field Note — December 20, 2026"
date: 2026-12-20
summary: "Four separate exploits in one day (Gala, EVAA, Panoptic, Velo), plus a Hylo post-mortem showing an auditor downgraded the exact flaw that later drained $9.9M."
---

## Today's Field Note
A grim day for "audited" DeFi. The Gala Games bridge got drained for $4.5 million after Gala paused the Ethereum bridge and the attacker simply flipped it back on, a control plane with no real access control, and the same actor is tied to the recent Fusionist attack. TON lending protocol EVAA froze all pools after a ~$1.21 million exploit (watch for inaccurate tsTON balances), while Panoptic took a separate hit the same day. Velo Labs halted its Stellar bridge after 829.2 million VELO moved from a partner's account. The sharpest lesson is Hylo: an auditor downgraded a pricing flaw five months before it cost depositors $9.9 million, so "audited" means someone saw the bug and shrugged.

## Today's Move
- If you have funds in EVAA or Panoptic, do not trust displayed balances (EVAA warns tsTON is inaccurate) and stay out until a public post-mortem lands.
- Revoke any active approvals to the Gala Ethereum bridge and related Gala contracts now, given the attacker reactivated a paused bridge.
- If you hold VELO or used Velo's cross-chain bridge, stop bridging and wait for Velo Labs to confirm whether reserves cover already-bridged tokens.
- For Tornado Cash users: $369 million sits in unpatchable Ethereum pools per the EF warning, so withdraw if you still have deposits there.
- Builders: stop treating audits as a pass/fail stamp. Re-review any findings your auditor "downgraded" (the Hylo pricing flaw was exactly that) and assume pause mechanisms need their own access-control test.

## Resources

- https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215
- https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225
- https://thedefiant.io/news/hacks/evaa-freezes-all-lending-pools-after-roughly-1-21-million-exploit
- https://thedefiant.io/news/hacks/velo-halts-bridge-with-partner-after-unauthorized-transfers
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)
- [The Week AI Agents Learned to Sign Away Your Whole Balance](/itsalreadypriced/2026/10/25/issue-017/)
- [A French Bank Lost $133M Through Its Own Vendor's Account](/itsalreadypriced/2026/11/08/issue-019/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*