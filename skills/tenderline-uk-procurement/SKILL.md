---
name: tenderline-uk-procurement
description: Find UK public tenders a supplier can bid on right now, from trade words to a shortlist with deadlines.
---

# Find relevant tenders

Use when the supplier describes their work ("we clean offices", "we build cycle lanes") or asks what they could bid on.

1. cpv_lookup with their trade words. Pick the 4-digit classes that truly match; note the open-tender counts.
2. search_opportunities with the chosen cpv_prefix (plus query words if the class is broad). Add region when they name an area. Keep open_only true and sort by deadline.
3. If nothing is open, repeat with open_only false to show recently closed or awarded notices, and say plainly that they are not biddable.
4. For anything promising, get_tender (the short id works) and check: deadline (enough time to prepare?), value band, reserved participation (SME or VCSE fit), framework or DPS status (call-off terms differ from one-off contracts), lots (bid one lot or all).
5. Deliver a shortlist: title, buyer, deadline with days remaining, published value, the one or two decision-relevant flags, and the tender page URL.

Honesty rules: published value is the buyer's estimate, not a contract sum; never promise an award outcome; deadlines can move, so always point at the official page.
