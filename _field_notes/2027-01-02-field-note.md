---
layout: field_note
title: "Field Note — January 02, 2027"
date: 2027-01-02
summary: "Alby Cloud drained and Relay bridge down $12M, while a live iOS 27 Safari exploit chain puts unpatched iPhones in drainer range."
---

## Today's Field Note
Two custody stories and one device story today, all operational. Alby confirmed attackers breached its systems and drained bitcoin from some Alby Cloud hosting customers, and it is telling anyone running self-hosted Alby Hub linked to an Alby account to shut the wallet down until further notice. Separately, Relay Bridge paused transfers across all chains Friday and now puts losses near $12 million, mostly from funds used to fill swaps, with Binance Wallet suspending its Relay route. And the d0wnp0ur exploit chain (CVE-2026-132519) is live on hacked websites, hitting iOS 27 via Safari with no user interaction, which Binance is now warning about. None of these are price noise. They are access problems, and access is where coins leave.

## Today's Move
- If you use Alby Cloud or run Alby Hub linked to an Alby account, shut the wallet down now and move funds to a fresh seed you generated offline. Assume the old keys are burned.
- Update every iPhone to the latest iOS 27 patch today. Apple fixed the main flaw, but unpatched Safari is an unattended drive-by, so do not open links on a stale device.
- Stop using Relay routes until they publish a full post-mortem, and check Binance Wallet for the suspended Relay path before assuming a bridge leg completed.
- Revoke any lingering Relay or bridge contract approvals via Revoke.cash, especially on chains where service is still down.
- Watch Relay's incident disclosures for the attacker address and confirm none of your pending cross-chain fills are stuck mid-route.

## Resources

- https://thehackernews.com/2027/01/alby-confirms-bitcoin-theft-from-cloud.html
- https://thedefiant.io/news/security/alby-says-it-shut-down-systems-after-a-security-breach
- https://thedefiant.io/news/hacks/relay-puts-losses-at-about-12-million-after-bridge-incident
- https://thedefiant.io/news/hacks/relay-bridge-estimates-12-million-loss-in-security-incident
- https://thehackernews.com/2027/01/new-d0wnp0ur-exploit-kit-targets-ios-27.html
- https://thedefiant.io/news/security/binance-warns-of-safari-attacks-on-unpatched-iphones
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [On-Chain Forensics and Following Stolen Funds](/itsalreadypriced/rtfm/2026/09/23/on-chain-forensics-and-following-stolen-funds/)
- [Bridge Risk and Why Cross-Chain Is the Weakest Link](/itsalreadypriced/rtfm/2026/08/05/bridge-risk-and-why-cross-chain-is-the-weakest-link/)
- [Seed Phrases and Where Keys Actually Leak](/itsalreadypriced/rtfm/2026/07/15/seed-phrases-and-where-keys-actually-leak/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*