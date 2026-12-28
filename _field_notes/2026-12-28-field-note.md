---
layout: field_note
title: "Field Note — December 28, 2026"
date: 2026-12-28
summary: "eCash's Cashtab web wallet was compromised, possibly leaking seed phrases, while Velo's token approvals got drained across 733 wallets."
---

## Today's Field Note
Two live custody problems to clear today. eCash's Cashtab web wallet served malicious code during a roughly five-hour window Sunday, and the team now says seed phrases may have been exposed for anyone who opened the site in that window. A web wallet that can leak your seed is not a leak, it is a total compromise, so those keys are burned permanently. Separately, Velo Finance saw unauthorized transfers of about 220 million VELO hit 733 wallets, with the protocol urging users to revoke old token approvals even after unstaking, which points to a stale-approval drain rather than a one-off key theft. And on the AI-agent front, Austin Griffith reported his Clawd wallet drained via his AI agent setup, a reminder that machine-held keys are now a standing attack surface.

## Today's Move
- If you opened Cashtab (eCash web wallet) during Sunday's window, treat that seed as burned: generate a fresh wallet and move all XEC and anything derived from that seed now.
- Velo Finance users: revoke every outstanding VELO token approval via Revoke.cash or Etherscan, even if you already unstaked. Do not re-stake until the post-mortem lands.
- Audit any wallet keys held by an AI agent or dev tool (Clawd, Claude Code, Cursor). Move funds off agent-controlled keys to cold storage given the China-reported malware stealing AI coding-tool credentials.
- Stop using any browser-based hot wallet for balances you cannot afford to lose. Move to hardware or a dedicated signer.
- Watch for impersonation: ignore any token launch claiming to come from Austin Griffith.

## Resources

- https://thedefiant.io/news/hacks/ecash-warns-of-possible-seed-phrase-leak-in-cashtab-breach
- https://thedefiant.io/news/hacks/velo-says-unauthorized-transfers-hit-733-wallets
- https://thedefiant.io/news/hacks/austin-griffith-reports-clawd-wallet-drain-flags-github-risk
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [Seed Phrases and Where Keys Actually Leak](/itsalreadypriced/rtfm/2026/07/15/seed-phrases-and-where-keys-actually-leak/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*