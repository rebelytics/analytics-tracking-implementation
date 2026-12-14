# Referrer-loss misattribution — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: visits from one channel recorded as another after a referrer loss (search counted as Direct), from diagnosis to corrected figures per page group

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

---

## Diagnose: split by browser version first

A gradual attribution drift that ends in a one-day step usually has two
causes: a client-side rollout on the way in (a browser version that strips
the referrer to a third-party tracker, adopted over months) and a site-side
change on the way out (the tracker moved to a first-party host). Split the
channel share by browser and browser version before looking for a site
change: the affected version shows the loss, the others do not. Date the
step against the analytics tool's annotations and the tracker's host in
archived page snapshots. Where a fix moved only the loader, and tracking
requests still go to a third-party endpoint, record that as residual risk.

## Repair per page group

A site-level model gives the moved visits per month. Splitting them across
page groups is the hard part.

1. **Allocate from the losing channel's shape, never from the receiving
   channel's excess.** Direct traffic has its own seasonality, so "direct
   above the post-fix baseline" piles the moved visits onto the groups
   whose direct traffic is seasonal. Allocate each month's moved visits by
   each group's recorded search entries × its share of the affected device
   class. Where no saved segment reads the affected browser per group, the
   device class (from a device segment) is the proxy.
2. **Orders follow at the group's same-month search conversion rate,**
   capped at the group's recorded direct orders.
3. **Give a range,** not a point: the site model's low and high estimates
   crossed with the allocation variants.
4. **Validate each group against an independent measure of the same
   traffic,** such as Search Console clicks: the ratio of analytics search
   entries to search-console clicks per group before the fix, after the fix
   and corrected. A group whose ratio shifts after the fix for other reasons
   (a section relaunch, deleted pages) is reported as untestable, not as
   corrected.

Example (invented): a tax-software site's filing-deadline pages draw
heavy direct traffic every April. Excess-direct allocation puts most of
April's moved visits there, and corrected search on those pages exceeds
their search-console clicks; allocation by search entries × smartphone
share keeps every group under its clicks.
