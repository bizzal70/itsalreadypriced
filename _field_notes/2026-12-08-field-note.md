---
layout: field_note
title: "Field Note — December 08, 2026"
date: 2026-12-08
summary: "AI-found elliptic-curve weakness that needs no quantum computer is the real story behind this week's post-quantum scramble."
---

## Today's Field Note
The NYT reports Anthropic and OpenAI found a "serious" weakness in elliptic-curve cryptography that, per some sources, does not require a quantum computer to exploit. Severity and affected curves are undisclosed, which is exactly why the panic is rational: secp256k1 underpins every Bitcoin and Ethereum signature. The "quantum" framing dominating headlines (Bitcoin dev SHRINCS proposals, Tempo's readiness group, Chainlink 2027 targets) is partly cover for a nearer threat. Meanwhile a Bitcoin OG miner moved $879M from legacy addresses to fresh ones and paused, and BTC sits near $47K. Separately, the Ethereum Foundation told Tornado Cash users to withdraw over a BN254 curve warning; $400M still sits in those pools.

## Today's Move
- If you hold funds in Tornado Cash (ETH), withdraw now. The EF flagged BN254; $51M has already exited and $400M remains exposed.
- Do not reuse addresses. Follow the OG miner's logic: move funds to fresh addresses that have never exposed a public key onchain, and never spend from an address twice.
- Treat the ECC story as unconfirmed but material. Watch for curve-specific disclosures before rebalancing large cold storage; do not panic-move everything into a single hot wallet.
- Builders: inventory where you depend on BN254 and secp256k1 (bridges, zk verifiers, signature schemes) and identify migration paths now, not in 2027.
- HashiCorp users: pause automated Terraform and Vault upgrades after the CI credential-theft attack until releases are cleared.

## Resources

- https://decrypt.co/384794/anthropic-openai-found-flaw-in-weaker-version-of-elliptic-curve-cryptography-report
- https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185
- https://thedefiant.io/news/security/tornado-cash-sees-51-million-net-outflow-after-bn254-warning
- https://www.theblock.co/news/web3/2026-12-08-bitcoin-og-miner-pauses-transfers-after-moving-879-million-451216
- https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)
- [BN254 Is Broken, and Tornado Cash Users Are Told to Leave Calmly](/itsalreadypriced/2026/12/06/issue-023/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*