# Consent and tag-delivery audits — reference for the analytics-tracking-implementation skill (Eoghan Henn and contributors)

Load triggers: verifying that a consent management platform (CMP) passes Consent Mode v2 signals to Google tags and onward to third-party tools; a site that loads third-party scripts through both a tag manager and its CMS templates

Reference file for the `analytics-tracking-implementation` skill. The core `SKILL.md` (the question boundary, the rules that fire on every invocation and the delivery check) applies alongside this file.

## Contents

- Consent Mode v2 signal verification
  - Workflow
  - Ground truth: the tag's consent state, not the dataLayer
- Duplicate third-party script loading (tag manager and CMS template)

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
   is not a pass.
5. **Verify that the downstream tool received the signal.** For a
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
