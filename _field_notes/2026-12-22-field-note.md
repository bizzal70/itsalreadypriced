---
layout: field_note
title: "Field Note — December 22, 2026"
date: 2026-12-22
summary: "Casa customer data leaks into phishing kits while Milvus ships a credential stealer to PyPI and OpenWrt patches a 13-year root bug."
---

## Today's Field Note
Three unglamorous supply-chain and data problems landed today, and all three have your keys in scope. Casa, the Bitcoin self-custody and inheritance provider, confirmed a breach exposing customer emails and subscription details, which is exactly the fuel targeted phishing runs against high-net-worth holders. Separately, pymilvus 3.0.6 shipped with an embedded credential stealer before Milvus pulled it from PyPI (Snyk notes a bug stopped exfiltration, but you do not want to bet your seed on a bug in someone else's malware). And OpenWrt 25.12.7 fixes a 13-year-old uhttpd flaw giving unauthenticated root to anyone who can reach LuCI, which matters if your node or signing box sits behind one of these routers.

## Today's Move
- If you are a Casa customer, assume every email claiming to be Casa support or inheritance recovery is hostile today. Verify through known channels only, never inbound links.
- Builders: pin pymilvus to 3.0.5, audit any CI or dev box that pulled 3.0.6, and rotate credentials that touched those machines.
- Patch OpenWrt routers to 25.12.7 now, and confirm LuCI/uhttpd is not reachable from your LAN segments that hold signing hardware.
- Treat this as a key-rotation trigger if a dev or node machine was exposed to the pymilvus package. Move funds to a fresh seed if a hot wallet was in reach.
- Watch for Casa-themed lookalike domains registered in the next 72 hours.

## Resources

- https://thedefiant.io/frontier/ai/milvus-pulls-compromised-python-sdk-release-from-pypi
- https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [Seed Phrases and Where Keys Actually Leak](/itsalreadypriced/rtfm/2026/07/15/seed-phrases-and-where-keys-actually-leak/)
- [Cold Storage and Operational Security for Custody](/itsalreadypriced/rtfm/2026/09/02/cold-storage-and-operational-security-for-custody/)
- [Token Approvals and the Infinite Allowance](/itsalreadypriced/rtfm/2026/07/08/token-approvals-and-the-infinite-allowance/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*