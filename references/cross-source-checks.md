# Cross-source checks — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: auditing one CMS field (a date, a title, an author) across the dataLayer, structured data and the visible page; joining an analytics export to server or edge (CDN, WAF) logs, for bot detection or any other cross-reference

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

---

## One field across three outputs

When auditing whether a CMS field is output consistently (dates, titles or
any other field), compare the same data point across three independent
sources:

1. **The dataLayer** (`window.dataLayer` or equivalent).
2. **Structured data** (JSON-LD `<script>` elements).
3. **The visible page** (the rendered text the user sees).

### Why three sources

Discrepancies between sources reveal CMS field-mapping issues that a
single-source audit misses entirely. A date that matches between the
dataLayer and the structured data but differs from the visible text points
to a display template. A date that differs across all three points to the
CMS pulling from different source fields.

### Extraction pattern

For a browser-based audit across sample URLs:

1. Extract the dataLayer content object's keys and values.
2. Parse the JSON-LD structured-data scripts.
3. Regex-scan the body text for date patterns (or the other target values).
4. Compare the three sources for each URL.

Sample across page types, since templates can map fields differently. Five
to ten URLs per page type usually show the pattern.

### What it changes in the recommendation

A discrepancy turns a routine ticket ("please add field X") into a quality
issue with evidence ("your existing field Y may be misconfigured; here it is
across N pages"). The recommendation is stronger, and the development team
gets a clear debugging target.

## Joining an analytics export to server or edge logs

When a site wants to identify and block bot traffic by cross-referencing a
GA4 export with server or edge (CDN, WAF) logs, **lead with the join-key
analysis**: what uniquely identifies a row in each dataset, and which
dimensions exist on both sides. Five constraints shape the advice:

1. **GA4 exposes no IP address**, so there is no clean join key between the
   export and the logs. Rows cannot be matched one to one.
2. **The strongest client-side bot tell, screen resolution, is absent from
   the logs.** It never travels in an HTTP header, so it cannot be joined
   even though GA4 has it.
3. **The only shared, joinable fields are derived from the user agent**:
   browser, version, operating system, plus country. The join is at the
   pattern level (user agent and geography), not the session level.
4. **Anything that appears in GA4 executed JavaScript**, so it is headless
   or full-browser automation, not a simple HTML scraper. That steers edge
   blocking toward TLS fingerprints (JA3/JA4), ASN and bot-score signals,
   not plain user-agent blocklists, which such automation defeats.
5. **Separate the two goals.** Cleaning up the *reporting* needs only GA4
   filters and segments, no logs. *Blocking* the traffic happens at the
   edge, where the logs and the edge tool's own fingerprints matter.

**Framing:** the GA4 export is a *pointer* to which user-agent and geography
patterns to investigate in the logs, not the identification itself. The edge
tool's own fingerprints and bot score do the confident identification. Offer
a re-export with a date or hour dimension, so the time-window matching
against the logs is tighter.

Finding and dating the bot cluster in GA4 in the first place, and what GA4
can and cannot filter, belong to the published companion
`ga4-bot-traffic-audit` (https://github.com/rebelytics/ga4-bot-traffic-audit);
load it for the audit itself.

**Principle:** when advising on joining two datasets, start with the
join-key analysis — the unique row key in each and the dimensions present
on both sides — before proposing any cross-reference workflow.
