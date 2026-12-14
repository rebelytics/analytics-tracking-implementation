# Movements in analytics series — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: before attributing a movement in an analytics series (sessions, users, revenue, orders, conversions, a channel's share) to a cause; when a dashboard, report or client asks why such a number moved

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` applies alongside this file. Movements in search performance (visibility, rankings, clicks, organic traffic after an update or a migration) are read with the companion `update-impact-measurement`.

---

## A movement is not a finding until its control has run

An analytics series records the world and every change to how the world was
measured, and it cannot tell the two apart. Before a movement in sessions,
revenue, orders, conversions or a channel's share is attributed to a cause,
three steps, in this order:

1. **Name the measurement changes that could have produced it on their
   own, and say which were checked.** A tag, container or loader change; a
   property, stream or view change; consent mode or a banner change; a
   referrer change in a browser; a channel grouping or filter edit; a
   change in what an event or a revenue value counts (a recurring payment
   counted once or annualised); seasonality; a population change (a market,
   a domain or a page group added or removed). Annotations, release notes
   and the container's version history are where these are found. An
   unchecked candidate makes the sentence a hypothesis, written as one.
2. **Run the cheap control in the same turn.** The control shares the
   measurement but not the suspected cause: the other markets or domains,
   a sibling channel, the same metric in an independent source (shop
   orders, search-console clicks, server logs), or the combined series
   across a move. Run it before the movement is written up; a finding
   reported ahead of its control is acted on before the retraction lands.
3. **Put the control in the same message as the claim**, with what it
   showed. Where the change sits in the collection itself (the cause is a
   tag, consent or referrer change), repair the series before reading it
   (`references/referrer-loss-repair.md`, `references/conversions-stopped.md`).

The failure shape: a revenue step in one market on the date of a known
technical event, read as the event's effect, when every other market moved
by the same amount over the same windows — seasonality, not the event.
