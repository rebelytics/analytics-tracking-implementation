# analytics-tracking-implementation

Open-source skill that **designs, audits and repairs how analytics and advertising data is collected, not what the numbers mean**: what is sent, when, under which consent, and whether the receiving system recorded it. It covers GA4 Measurement Protocol backfills and event replay, dataLayer specs for multi-step forms, tracking design patterns (internal promotions, 404 monitoring, source tagging with URL fragments), one CMS field checked across dataLayer, structured data and visible text, joining analytics exports to server or edge logs, Consent Mode v2 signal verification, scripts loaded by both the tag manager and the page template, and conversions stopped in one destination while its siblings still record — including whether a shortfall after the fix is measurement or bidding lag — repairing a referrer loss per page group, and the measurement changes to rule out before a movement in sessions, revenue or conversions is read as real. Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

For a GA4 backfill, a tracking spec or dataLayer design, a consent or tag-delivery audit, "our Ads conversions dropped to zero", search counted as Direct, or why sessions, revenue or conversions moved. Not for attributing a traffic movement (update-impact-measurement), GA4 bot traffic (ga4-bot-traffic-audit) or order reconciliation (analytics-shop-transaction-reconciliation).

## What this repo contains

- `SKILL.md` — the question boundary that routes to the companions, the eight rules that fire on every invocation (spec first, read the receiving system's state, collection never escapes consent, tracking never creates URLs, designs labelled until run once, join key first, no current-state claims about tools, browser diagnostics read the dataLayer not cookies), the pointer list and the delivery check.
- `references/measurement-protocol.md` — the GA4 Measurement Protocol timestamp window and its fallback, refunds and other backdated events.
- `references/tracking-specs.md` — dataLayer design for multi-step forms, internal promotion attribution in GA4, 404 monitoring from analytics, source tagging with fragments.
- `references/cross-source-checks.md` — one CMS field across the dataLayer, structured data and the visible page; joining an analytics export to server or edge logs.
- `references/consent-and-tag-delivery.md` — Consent Mode v2 signal verification through a CMP and Google's tag consent state, tested per category from a fresh page load and with any consent set by page code accounted for; a Consent Initialization update that must land before the Initialization trigger; duplicate third-party scripts from the tag manager and the template; identifying the container version before a post-publish check; verifying a conversion that fires just before a navigation; dating a past consent or tag-loading setup from archived captures.
- `references/conversions-stopped.md` — reading the stopped destination first, verifying its recovery on the same attribution basis, and the bidding-lag read when volume stays below baseline.
- `references/referrer-loss-repair.md` — diagnosing a referrer loss by browser version first, and repairing the moved visits per page group: allocation from the losing channel's shape, orders at the same-month conversion rate, a range, and validation against an independent measure of the same traffic.
- `references/series-movements.md` — the measurement changes to rule out and the control to run before a movement in sessions, revenue, orders or conversions is attributed to a cause.
- `references/ceilings.txt` — line ceilings for the reference files, read by the skill-bundle validator.
- `LICENSE` — CC BY 4.0.

Published companions named in the skill: [update-impact-measurement](https://github.com/rebelytics/update-impact-measurement), [ga4-bot-traffic-audit](https://github.com/rebelytics/ga4-bot-traffic-audit), [analytics-shop-transaction-reconciliation](https://github.com/rebelytics/analytics-shop-transaction-reconciliation) and [site-migration-planning](https://github.com/rebelytics/site-migration-planning).

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/analytics-tracking-implementation](https://github.com/rebelytics/analytics-tracking-implementation).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
