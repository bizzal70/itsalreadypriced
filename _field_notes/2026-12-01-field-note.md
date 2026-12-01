---
layout: field_note
title: "Field Note — December 01, 2026"
date: 2026-12-01
summary: "Unlock Protocol's DAO was governance-captured on Base, and a live WordPress RCE bug is being mass-exploited."
---

## Today's Field Note
The Unlock DAO on Base approved a proposal dressed up as an "AI initiative" that quietly handed upgrade control over key contracts to the proposal's own author, who then started draining the treasury within minutes of execution. This is the oldest trick in the governance book: malicious intent buried in a benign-sounding vote, with upgradeability as the loaded gun. Separately, CVE-2026-125812, an unauthenticated RCE (CVSS 9.8) in the WP Rocket WordPress caching plugin (all versions below 3.24.2), is under active exploitation, which matters because a huge slice of crypto project blogs, docs sites, and airdrop landing pages run WordPress and are prime phishing-injection targets. Also tracking: 288.5 BTC from September's Liquid hack just entered Wasabi-style coinjoins, with 290.03 BTC still sitting unspent and directly traceable on-chain.

## Today's Move
- If you hold or LP any Unlock Protocol (UDT) positions on Base, exit and revoke all approvals to Unlock contracts now via revoke.cash; treat upgradeable contracts there as attacker-controlled.
- Audit any DAO you hold voting power in for live proposals that grant upgrade, admin, or treasury keys to a single wallet, and vote those down today.
- If you run a project site on WordPress, patch WP Rocket to 3.24.2 immediately or disable the plugin; check for injected scripts in page templates (common vector for wallet-drainer swaps).
- Flag the Liquid hacker's 290.03 BTC unspent cluster in your Chainalysis/Arkham watchlists; coinjoin activity signals the operator is actively laundering.
- Patch unpatched Linux hosts against USB2Shell (kernel fix landed September) if you have any physically accessible signing or node machines.

## Resources

- https://thedefiant.io/news/hacks/unlock-dao-vote-hands-over-upgrade-control-on-base
- https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html
- https://thedefiant.io/news/hacks/liquid-hack-funds-enter-mixers-290-btc-remains-unspent
- https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Upgradeable Contracts and the Admin Key Problem](/itsalreadypriced/rtfm/2026/08/12/upgradeable-contracts-and-the-admin-key-problem/)
- [Governance Attacks and Flash-Loan Voting](/itsalreadypriced/rtfm/2026/10/07/governance-attacks-and-flash-loan-voting/)
- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*