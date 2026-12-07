---
layout: field_note
title: "Field Note — December 07, 2026"
date: 2026-12-07
summary: "Chainflip restarts after a $12.6M vault hack, Bebop froze $5.24M post-exploit, and the EF now says BN254-based cryptography (Tornado Cash, many zk systems) can no longer be trusted."
---

## Today's Field Note
Two live DeFi incidents and one cryptographic shoe dropping. Chainflip lost $12.6M from its vaults, has patched its validator software, and plans to restart swaps with Boost, Stablecoin Strategies, and Lending disabled, so anything you had parked there is still frozen or at risk on restart. Bebop reported a Dec. 5 exploit, froze $5.24M, and says user wallets and token approvals were untouched, but verify that yourself rather than trust the statement. Separately, the Ethereum Foundation now says the cryptography behind Tornado Cash and the BN254 curve can "no longer be trusted," which quietly implicates dozens of zk protocols, bridges, and proving systems (Aztec still leans on BN254 proofs). This is the kind of thing that does not blow up today but rots the foundation under anything using those pairings.

## Today's Move
- If you used Chainflip, do not re-add liquidity on restart until the full post-mortem is public; treat Boost, Stablecoin Strategies, and Lending positions as impaired.
- Bebop users: independently check and revoke your Bebop router and market-maker approvals via Revoke.cash rather than relying on their "no approvals affected" claim.
- Inventory your exposure to BN254-dependent systems (Aztec, zk bridges, proving tools) and avoid depositing fresh funds into anything whose security rests on those pairings.
- Patch now if you run on-prem Exchange (CVE-2026-145693, actively exploited, no patch, apply the OWA mitigation), TeamViewer, or Azure APIM (CVE-2026-139934).
- Watch the Chainflip and Bebop exploiter addresses and any laundering through mixers before you decide the incidents are contained.

## Resources

- https://thedefiant.io/news/hacks/chainflip-lays-out-restart-plan-after-12-6m-vault-hack
- https://thedefiant.io/news/hacks/bebop-says-5-24-million-frozen-after-dec-5-exploit
- https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Bridge Risk and Why Cross-Chain Is the Weakest Link](/itsalreadypriced/rtfm/2026/08/05/bridge-risk-and-why-cross-chain-is-the-weakest-link/)
- [BN254 Is Broken, and Tornado Cash Users Are Told to Leave Calmly](/itsalreadypriced/2026/12/06/issue-023/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*