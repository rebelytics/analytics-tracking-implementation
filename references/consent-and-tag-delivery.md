# Consent and tag-delivery audits — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: verifying that a consent management platform (CMP) passes Consent Mode v2 signals to Google tags and onward to third-party tools; a site that loads third-party scripts through both a tag manager and its CMS templates; checking a tag or conversion live after a tag-manager publish; dating when a past consent or tag-loading setup changed, or explaining why a tag escaped a CMP's blocking

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

## Contents

- Consent Mode v2 signal verification
  - Workflow
  - Ground truth: the tag's consent state, not the dataLayer
  - A consent update that lands after the Initialization trigger
- Duplicate third-party script loading (tag manager and CMS template)
- Live checks after a tag-manager publish
  - Identify the container version before reading a hit
  - A conversion that fires just before a navigation
- Dating a past consent or tag-loading setup
  - Why a tag escaped blocking: observed loading, not strings

---

## Consent Mode v2 signal verification

A reusable diagnostic for whether a CMP (Usercentrics, OneTrust, Cookiebot
and similar) passes Consent Mode v2 signals through to Google's tags and
onward to third-party tools such as a marketing-automation or CRM tracker.
The audit is not a reading of the CMP's settings: it verifies the whole
signal chain, from the banner interaction to the third-party tool's actual
behaviour. It applies to any site using a CMP with a Consent Mode v2
integration.

### Workflow

1. **Read the dataLayer consent entries.** Look for `consent` update events
   in `window.dataLayer` to see the Consent Mode signals pushed
   (`analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`,
   `functionality_storage`, `personalization_storage`, `security_storage`).
2. **Read the `consent_status` events.** They carry the CMP's per-service
   state (which individual services are granted or denied).
3. **Compare the two.** Verify that the per-service state maps to the
   Consent Mode signal groups: the analytics services granted actually
   produce `analytics_storage: granted`.
4. **Toggle the consent categories and re-run.** Accept only analytics, only
   marketing, all, none, and confirm the signals match each new state.
   Updates on the same page view matter; "it works on the second page view"
   is not a pass. Test each category from a fresh page load as well: set it,
   then reload, so the tags initialise from the stored consent. A case the
   tag manager's preview mode cannot reproduce is tested live right after
   the publish, before any client message states its effect.
5. **Account for consent set outside the tag manager.** Where the page's own
   code (an inline script, a theme or plugin setting) also sets or updates
   consent, a case passes through whichever path granted first, and a broken
   tag-manager path looks correct. Test each case with that code's effect
   accounted for, or name which path granted the consent.
6. **Verify that the downstream tool received the signal.** For a
   third-party tracker, read its command queue (HubSpot's is the `_hsq`
   array) or its visible behaviour. For GA4, read `google_tag_data` and the
   network requests.

### Ground truth: the tag's consent state, not the dataLayer

**DataLayer pushes are the communication channel, not the state.** Many
CMPs update the consent state through the `gtag` API directly and never push
a `consent` event to the dataLayer. An audit that reads only the dataLayer
then reports "no consent signal" while Google's tags hold the signal: a
false negative.

- **Read `google_tag_data.ics.entries`.** Keyed by consent type, each entry
  carries its `default` and `update` values. It is populated by every
  `gtag('consent', …)` call, surfaced on the dataLayer or not, and it is the
  state that governs tag firing.
- **Two phases for a CMP that blocks the tag manager until consent.**
  Before consent, an empty or missing `google_tag_data` with the banner
  showing is expected: the tags are held back on purpose. Grant consent and
  read `ics.entries` again; it must now show the granted types as updates.
  Still empty after consent is the real failure: the tags loaded but the
  consent wiring does not reach them. A pre-consent check alone gives a
  false negative every time.

Check the object's shape against a page you know works before reading an
empty result as a finding: it is an internal structure, not a documented
interface, and can change.

### A consent update that lands after the Initialization trigger

A consent update made in the Consent Initialization phase governs the tags
on the Initialization trigger only if it is applied before that trigger is
evaluated. Make it with a template that calls the consent-state API
(`updateConsentState`, or the CMP's gallery template), never with `gtag()`
from a Custom HTML tag: that call is a dataLayer push, processed after
`gtm.js`, so the Initialization tags see the default state (observed on one
container at last verification). The failure shape: the consent state reads
correct afterwards, and the page-view tag never fired.

**Structure browser diagnostics around `window.dataLayer`,
`google_tag_data` and the CMP's own API** (for Usercentrics,
`UC_UI.getServicesBaseInfo()`), never around reading cookies. Some
browser-automation tools refuse to run code that reads `document.cookie` or
names tracking cookies, and the state these objects hold is the one the
tags act on.

## Duplicate third-party script loading (tag manager and CMS template)

When two teams manage scripts — marketing through the tag manager,
developers through the CMS templates — duplicates are almost inevitable. Add
this check as a standard audit step on any site running both.

**Diagnostic fingerprint:** the same third-party script URL appears twice in
the DOM. Once in `<head>` with no `id` attribute, directly after the tag
manager's own script (injected by the tag manager); once in `<body>` with
the vendor's standard loader `id` (HubSpot's is `hs-script-loader`),
hardcoded in the template. The tag-manager copy may be consent-gated; the
hardcoded copy bypasses consent entirely and defeats the CMP.

**Check:** for each third-party tool (a CRM tracker, a session recorder, an
advertising pixel), search the page source for its script URL. If it appears
more than once, flag the duplicate as a consent-compliance risk, even when
both sources look intentional.

## Live checks after a tag-manager publish

### Identify the container version before reading a hit

A check read through the browser's HTTP cache tests the cache. The
tag-manager script was served, at last verification, with a private cache
lifetime of several minutes, so the first page view after a publish can
run the previous container. The failure shape: the new parameter is
missing from the first hit, and a correct publish is reported broken.

1. Before reading any post-publish hit, identify the container version
   that produced it: a version parameter on the hit, where the container
   sends one, or the tag manager's own in-page state for the container.
2. If that version is older than the published one, bypass the cache:
   fetch the container script with `fetch(url, {cache: 'reload'})` and
   then reload the page, or test in a clean browser profile. Only then
   read the hit.

### A conversion that fires just before a navigation

When a form redirects right after its success event, in-page instruments
(a wrapper on the vendor's global function, a dataLayer slice, performance
entries) die with the page, and a network log started on the form page may
not show the request. A test submission read that way proves nothing and
costs another test lead.

1. Ask the user up front for a test email address the form accepts: form
   validators often reject reserved example domains.
2. Before submitting, hook `dataLayer.push` and the vendor's global
   function and append each call to `sessionStorage`, which survives a
   same-origin navigation.
3. Read the log on the landing page: the success event, then the vendor
   call.
4. Read the vendor library's transport: a request sent with `keepalive`
   or `navigator.sendBeacon` can outlive the unload; a plain one may not.
5. The log shows the call was made, not received. The destination's own
   event view is the receiving-end proof.

## Dating a past consent or tag-loading setup

"Did tags fire before consent, and since when" has three layers: the
page's tag-manager snippet, the container's tag conditions and the CMP's
blocking list. The page snippet alone cannot answer it. Date a change from
archived copies of the artefacts before reconstructing it from metric
ratios.

1. **List and fetch captures.** Query the web archive's CDX API with
   `collapse=digest`, so only changed versions return, and fetch raw
   captures (`/web/<timestamp>id_/<url>`) from a tab on the archive site,
   so the requests are same-origin. Classify in the page and return one
   compact line per capture.
2. **Classify by locating, not by matching.** Find the container-ID
   string and report the opening tag of its enclosing script and any call
   wrapping the ID (a site's own banner code may start the container
   through a function call, with no inline snippet). Never test for one
   expected gating pattern; "ID found, gating not recognised" is its own
   bucket, read by hand.
3. **Run a positive control.** Before calling any era ungated, confirm
   the classifier flags a capture known to be gated, from the user's
   records or a documented change.
4. **Sample densely where the setup moves.** Take every capture around
   any month where the CMP script first appears or the snippet's position
   or shape changes; a gating shape that lived a few weeks falls between
   monthly samples.
5. **Read the CMP's blocking history.** The CMP's auto-blocking file is
   archived at its own URL; its vendor-domain list per capture shows which
   vendors the CMP held back, and when.
6. **Check with the people who were there.** Before telling the user a
   past statement of theirs was wrong, search their own correspondence for
   the period: contemporaneous observations outrank an archive classifier.

The failure shape: a classifier that looks for one shape of "blocked"
reports every other shape as not blocked, and an absence verdict without
a positive control overturns a correct record.

### Why a tag escaped blocking: observed loading, not strings

A string found in a vendor library shows that the file contains it, not
that the code path runs for this container, or since when. Before
attributing a tag's escape from a CMP's auto-blocking to how the vendor
library loads:

1. Read the vendor's documentation for the loading model and the dates it
   changed.
2. Observe the request: which script URL was requested, before or after
   consent.
3. State the current and the historical state separately: vendors change
   loading models, so today's file does not date a past behaviour.
