# GA4 Measurement Protocol backfills and replay — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: planning or running a GA4 Measurement Protocol backfill, historical import or event replay; sending refunds or other backdated events server-side

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

---

## The timestamp window

GA4 accepts a custom event time through `timestamp_micros` only a short way
into the past. The window is 72 hours in Google's Measurement Protocol
documentation at last verification; re-check the documentation before
planning a backfill, because the whole schedule depends on it.

- **Sent within the window:** GA4 records the event at the requested time.
  Session attribution works normally when the timestamp falls inside the
  session's window.
- **Sent after the window:** GA4 does not reject the event. It discards the
  requested time and records the event at `current_time - 72 hours`.

At last verification, a test batch sent across both sides of the window
landed exactly as described. Re-test: send a few events with timestamps
just inside and just outside the window to a test property, and read
where they land, before trusting either side for a real backfill.

**Rule: plan every backfill and replay schedule around the window.** An
event older than the window at the moment it is sent does not land at its
intended time. A historical import therefore either ships inside the window,
in batches timed to it, or is reported as landing on the fallback date. Say
which before the import runs; the failure shape is a year of replayed events
stacked on one day three days before the send.

## Refunds and other backdated events

**Rule: a backdated event never lands before the event it depends on.** When
the fallback time (`current_time - 72 hours`) would fall before the
transaction's original `purchase` event, GA4 places the refund on the
purchase date instead, so a refund cannot precede its purchase.

So a refund for an older order lands either on the fallback date or on the
purchase date, never on the date the refund happened. Say so in any report
that reads refunds by date. For what this does to a comparison of analytics
transactions with shop orders (refund-only rows below the shop's window),
load the published companion `analytics-shop-transaction-reconciliation`
(https://github.com/rebelytics/analytics-shop-transaction-reconciliation)
when such a comparison is the task.
