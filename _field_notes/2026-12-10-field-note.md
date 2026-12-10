---
layout: field_note
title: "Field Note — December 10, 2026"
date: 2026-12-10
summary: "ClickFix campaign weaponizes OpenCode to drain crypto wallets, HashiCorp Terraform Cloud is breached, and Dolomite's USD1 pool is drained to a cent of liquidity."
---

## Today's Field Note
Microsoft disclosed a live ClickFix campaign aimed at crypto users: a fake CAPTCHA tells you to paste a PowerShell command into the Windows Run dialog, which installs a malicious browser extension and hijacks the OpenCode AI coding agent to do the attacker's bidding. Same day, HashiCorp confirmed a breach of HCP Terraform Cloud and suspended services, meaning anyone with secrets, state files, or cloud credentials stored there should assume exposure. On the DeFi side, Dolomite's USD1 pool has less than a cent available for withdrawals after World Liberty Financial repaid 88% of its debt and lenders yanked funds within seconds of each repayment, per Bitquery. No bad debt claimed, but the exit door is effectively nailed shut if you are still supplying.

## Today's Move
- Never paste a command into Windows Run from any CAPTCHA or "verification" prompt. Audit browser extensions and remove anything you did not install deliberately.
- If you use HCP Terraform Cloud, rotate every credential in state (cloud API keys, provider tokens, signing keys) and treat stored state files as compromised.
- If you supply to Dolomite's USD1 pool, stop expecting withdrawals to clear and plan around a repayment queue, not instant exit.
- Revoke approvals on any hot wallet that touched a machine where OpenCode or a sketchy extension ran.
- Patch Cisco Secure Email Gateway (CVE-2026-131530) and Apache HTTP Server 2.4.72 now if you run either; both are under active exploitation or trivially exploitable.

## Resources

- https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
- https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/
- https://cointelegraph.com/news/dolomite-no-bad-debt-usd1-withdrawal-crunch?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [Multisig and Threshold Signing, Beyond Buying a Safe](/itsalreadypriced/rtfm/2026/07/29/multisig-and-threshold-signing-beyond-buying-a-safe/)
- [Seed Phrases and Where Keys Actually Leak](/itsalreadypriced/rtfm/2026/07/15/seed-phrases-and-where-keys-actually-leak/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*