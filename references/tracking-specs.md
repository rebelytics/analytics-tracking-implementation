# Tracking specifications and design patterns — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: designing dataLayer tracking for a multi-step form, checkout or onboarding flow; attributing internal promotions (banners, teasers, navigation promotions) in GA4; monitoring 404s from analytics; tagging owned links (banners, cross-domain links, a redirect that flags its visitors) with a source value

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

## Contents

- DataLayer design for multi-step form tracking
  - Inspect the form before designing
  - Event design principles
  - Value type by input type
  - Tool-specific wiring
- Tracking design patterns
  - Internal promotion attribution in GA4
  - 404 monitoring from analytics
  - Source tagging: fragments, not parameters

---

## DataLayer design for multi-step form tracking

For subscription forms, checkout flows and onboarding wizards, design the
dataLayer events independently of the analytics tool. The method works for
any tag manager and analytics tool (GA4 through Google Tag Manager, Matomo,
Piwik PRO and others); the tool-specific wiring is a thin layer on top.

### Inspect the form before designing

Before writing the spec, establish the form's mechanics:

- Single-page scroll, or wizard with separate steps?
- Which front-end framework renders it?
- Which dataLayer pushes exist already?
- Class naming conventions and validation patterns?

### Event design principles

1. **One event name per step**, not one generic event with a step
   attribute. Triggers stay simple, the names document themselves, and a
   new step needs no retrofit. Example for a travel newsletter sign-up:
   `subscription_destinations_selected`, `subscription_personal_details`,
   `subscription_frequency_selected`.
2. **Push each value at the step where it is confirmed**, not bundled at the
   end. Each push fires after that step's validation passes.
3. **A dataLayer push, not a CSS selector trigger.** A click trigger fires
   whether or not validation passed; a push lets the developers fire only
   after it has.

### Value type by input type

| Input type | DataLayer value type | Rationale |
|------------|---------------------|-----------|
| Checkboxes (small set, up to 10) | One boolean per option | Direct filtering without string matching |
| Checkboxes (large set, over 10) | `selections_count` integer | Avoids event noise from high-cardinality options |
| Dropdowns / radio buttons | String value | Direct value capture |
| Free text | String value | Direct value capture |
| Multi-select (small set) | One boolean per option | Same as checkboxes |

### Tool-specific wiring

Once the tool-agnostic spec is designed, add the wiring layer:

- **GA4:** event parameters.
- **Matomo:** custom dimensions.
- **Piwik PRO:** custom dimensions with their index numbers.

## Tracking design patterns

Three reusable designs. Each is a spec to adapt and wire in the site's own
tag manager.

### Internal promotion attribution in GA4

GA4's native promotion events require item data, so a banner, teaser or
navigation promotion with no item loses its attribution. Rebuild it:

- **Definitions:** an event-scoped custom dimension `internal_promo_name`,
  and custom metrics for promotion views and promotion clicks.
- **Events:** `internal_promo_view` when a promotion is shown and
  `internal_promo_click` when it is clicked, both carrying
  `internal_promo_name`.
- **Cookie:** on click, write the promotion name to a first-party cookie
  that lives 30 minutes. It is analytics storage, so it is written only
  under the consent the GA4 tags fire under.
- **Carry-over:** attach the cookie's value as `internal_promo_name` to
  every following ecommerce event, `purchase` included.
- **Report:** an Exploration with `internal_promo_name` against views,
  clicks, purchases and revenue.

A promotion that is an item (a promoted product tile) uses GA4's standard
promotion events instead. Coupons can sit at item or transaction level.

### 404 monitoring from analytics

**Prerequisite — check it before building any report.** The error page
renders on the requested URL with a 404 status (no redirect to a `/404/`
URL, no 200), and its page title identifies it as the error page. Request a
made-up URL on the site and confirm all three; without them analytics
cannot tell which URL failed.

**The two reports are a design, untested in GA4: build and test them once
before using them as a recipe.**

- **Internal-link 404s:** error-page views (by page title) whose
  `page_referrer` is on the site's own host. Fix the linking page, and
  also redirect the broken URL.
- **External-link 404s:** error-page views that start a session (landing
  page = the failed URL) with a `page_referrer` on another host. Redirect
  the URL to its closest live equivalent.

During a relaunch, the error-page requirements and the launch-week
monitoring list belong to the published companion `site-migration-planning`
(https://github.com/rebelytics/site-migration-planning); load it when the
404 monitoring is part of a migration.

### Source tagging: fragments, not parameters

**Tagged links must not create crawlable parameter URLs.** Tag owned links
(on-site banners, cross-domain links, a redirect that flags its visitors)
with a URL fragment (`#src=<value>`), read it in the tag manager, and send
it on as the tool's source field or an event parameter. A query parameter
creates a new crawlable URL per tag value; a fragment never reaches the
server and is not a separate URL to a search engine. The failure shape: a
migration banner keyed on a parameter appended to every redirect target
turns each redirected page into a second, parameterised URL; a fragment
does the same job without one.
