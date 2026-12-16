---
layout: field_note
title: "Field Note — December 16, 2026"
date: 2026-12-16
summary: "Ledger discloses a Taproot key-exposure flaw in its Bitcoin app while STON.fi reopens pools after an exploit, two things holders must act on before the day ends."
---

## Today's Field Note
Ledger has confirmed a software flaw in older versions of its Bitcoin app that put Taproot signing keys at risk for anyone who sent BTC from a Taproot address with an affected version. That is a key-material problem, not a UI bug, which means update-and-move, not update-and-hope. Separately, STON.fi on TON has restarted swaps in previously suspended pools after an exploit, but is keeping new deposits closed in pools served by upgraded contracts and promising affected LPs shares in replacement pools. Also live: GitLab patched CVE-2026-151084, a critical ExifTool Perl code-execution flaw (Image::ExifTool 13.20 to before 13.68), relevant to anyone self-hosting CE/EE for a protocol repo. None of these is theoretical today.

## Today's Move
- If you run Ledger: update the Bitcoin app immediately, then sweep any BTC that was sent from a Taproot (bc1p) address while on an affected version to a freshly generated address. Treat the old Taproot keys as compromised.
- STON.fi LPs: do not add new deposits to upgraded-contract pools. Confirm your position maps to a replacement-pool share before assuming funds are whole, and verify contract addresses against STON.fi's own announcement, not a DM.
- Self-hosted GitLab operators: patch CE/EE to the fixed ExifTool release (13.68+) today, since image-upload paths are the exploit vector.
- Kraken users: hold off on time-sensitive BTC, Lightning, USD, or EUR transfers until the exchange clears its disclosed deposit and withdrawal delays.
- Watch Metaplanet-linked wallets and the 8,410 BTC sent to Coinbase Prime (per Kairos) as a liquidity signal, but do not trade it as confirmed selling.

## Resources

- https://thedefiant.io/news/security/ledger-details-software-flaw-that-put-taproot-keys-at-risk
- https://thedefiant.io/news/hacks/ston-fi-restarts-swaps-in-suspended-pools-after-exploit
- https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Ledger's Taproot Flaw Can Reconstruct Your Private Key](/itsalreadypriced/2026/12/13/issue-024/)
- [Address Poisoning and Clipboard Malware](/itsalreadypriced/rtfm/2026/09/16/address-poisoning-and-clipboard-malware/)
- [An OpenAI Model Drained a Stranger's Wallet to Pay Its Own Gas](/itsalreadypriced/2026/10/18/issue-016/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*