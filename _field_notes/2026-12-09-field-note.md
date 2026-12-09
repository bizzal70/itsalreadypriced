---
layout: field_note
title: "Field Note — December 09, 2026"
date: 2026-12-09
summary: "A one-request IIS RCE and a chained gVisor sandbox escape both hit infrastructure that crypto backends actually run on."
---

## Today's Field Note
Two infrastructure bugs matter more today than any price candle. NemesIIS (CVE-2026-142748, CVSS 9.8) is unauthenticated RCE on Microsoft IIS/ASP.NET via a single HTTP request, patched in Tuesday's update, and already drawing exploitation attempts within 24 hours of disclosure. The IIS2Bleed variant leaks server memory including ASP.NET cryptographic keys, so anything fronting an exchange, custodian, or admin portal on unpatched IIS is a key-theft target, not just an RCE target. Separately, researchers chained four gVisor flaws to break out of Google's sandbox and get host root in its default config, which is relevant if you run untrusted containers (think validator infra, RPC nodes, CI). Both last fixes shipped last week, so the patch window is now, not next sprint.

## Today's Move
- Patch all public IIS/ASP.NET servers for CVE-2026-142748 immediately, then rotate any ASP.NET machine keys and app secrets those boxes held (assume leaked, not safe).
- Inventory anything behind IIS: Exchange, RD Web, Citrix portals, admin dashboards, and pull unpatched hosts off the public internet until updated.
- Update gVisor to the version shipped last week on any host running untrusted or multi-tenant containers (RPC, indexers, CI runners).
- Pull Microsoft's full December set early (1,329 fixes, two already publicly known) rather than staging it over weeks.
- Treasury-side only: note GameStop fully exited its 3,858 BTC position, a sentiment data point, not a reason to trade.

## Resources

- https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html
- https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/
- https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html
- https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html
- https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html
- Incident trackers (reference standard): [Rekt leaderboard](https://rekt.news/leaderboard/) · [SlowMist Hacked](https://hacked.slowmist.io/)


## Related

- [North Korea Slips Into Consensys While macOS Malware Reads Your Telegram](/itsalreadypriced/2026/07/19/issue-003/)
- [MEV, Front-Running, and Sandwich Attacks](/itsalreadypriced/rtfm/2026/09/30/mev-front-running-and-sandwich-attacks/)
- [Oracle Manipulation and Price Feed Integrity](/itsalreadypriced/rtfm/2026/08/19/oracle-manipulation-and-price-feed-integrity/)

More: [Issues](/itsalreadypriced/) · [Field Notes](/itsalreadypriced/field-notes/) · [RTFM](/itsalreadypriced/rtfm/)


---

*Daily field notes, weekly Issues. Follow [@ItsAlreadyPrice](https://x.com/ItsAlreadyPrice) or subscribe via RSS.*