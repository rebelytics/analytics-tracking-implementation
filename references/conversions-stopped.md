# Conversions stopped in one destination — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: one destination stops recording conversions while its siblings on the same trigger still record; verifying that destination's recovery after a fix; volume stays below baseline after the fix (measurement or bidding lag)

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

---

## Read the stopped destination first

When one destination stops recording while its siblings on the same trigger
still do (Google Ads conversions at zero while GA4 purchases continue),
start at the stopped destination, before reasoning from the tag-manager
configuration:

1. **Read its per-action delivery diagnostics.** Google Ads: the conversion
   action's status, last tag ping and last recorded conversion. Microsoft
   Advertising: the UET tag status. GA4: Realtime or DebugView. Line the
   last-ping time up against site changes (a consent-tool swap, a container
   publish).
2. **Read its change history for the window.** No account-side change
   beside a ping that stopped puts the cause on the site.
3. **Only then read the tag manager.** A shared trigger shows that the tags
   were scheduled together, not that each request was sent and accepted.
4. **Verify recovery on the same basis** (next section).

**Without access to the destination, say that the trigger-level evidence is
indirect, and give no direction.** The failure shape: the shared-trigger
read points at the ad account, while the destination's last ping, minutes
after a consent-tool change, puts the break on the site.

## Verify recovery on the same basis

An ad platform credits conversions to the click date, so a fresh day holds
only the converters seen so far, while a baseline week is matured. The first
full day after a fix can show well under half its baseline and still be
healthy.

- **Compare like with like.** Compare the restored action with a sibling
  action on the same attribution basis (for example the analytics-import
  action, both by click date) for the same fresh day: their ratio against
  the baseline ratio, not the fresh count against the matured baseline.
- **Re-read that day again after a few days**, once it has matured.
- **Read per-action daily figures where the platform gives them per day.**
  In Google Ads at last verification, that was the all-conversions view
  under Goals with a single-day date range, because the campaigns table
  may not combine the day segment with a conversion action; check the
  current location in Google Ads Help. Confirm a scripted read of that
  table by screenshot after each date change: it can return stale rows.

## When volume stays below baseline after the fix: measurement or bidding lag

**When the same-basis check passes and volume stays below baseline, read
whether the shortfall is measurement or traffic.** When the stopped action
is primary for automated bidding and the outage ran more than a few days,
volume after the fix can lag through traffic rather than through
measurement: the bidder bid down while it saw zero conversions.

1. **Read matched-weekday totals for the baseline and the post-fix days:**
   impressions, clicks, cost, conversions and conversion rate, plus the
   analytics tool's own purchases for the same days.
2. **Decompose.** An equal per-click rate with a proportional traffic drop
   means tracking recovered and the shortfall is a bidding lag, not
   measurement. A per-click rate below baseline is not explained by a
   bidding lag: return to the tracking check above.
3. **Check the bid strategy's data exclusions** for one covering the outage
   (Google Ads at last verification: Tools → Budgets and bidding →
   Adjustments → Exclusions; check the current location in Google Ads
   Help). Report its absence as a decision for the account owner.
4. **State the per-click rate in the recovery verdict**, not only the
   sibling ratio.

The failure shape: a week after the fix, conversions sit at around half the
baseline and are reported as broken tracking, while traffic fell by the
same share and the per-click rate and the shop's purchases sit at baseline.
One series (conversions) cannot separate the two causes; the second metric
(clicks) can.
