<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-17: 20 pages have no description for search results

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix:** Give each page a <meta name="description"> of a sentence or two saying what it offers.

**Where:**

- https://www.baselane.com/webinars/zachary-kepes-1m-dollar-self-management-masterclass: no meta description
- https://www.baselane.com/webinars/ets-making-every-dollar-count: no meta description
- https://www.baselane.com/webinar/real-estate-investing: no meta description
- https://www.baselane.com/webinars/anderson-tax-webinar: no meta description
- https://www.baselane.com/product-updates: no meta description
- https://www.baselane.com/webinar/rental-payments: no meta description
- https://www.baselane.com/rental-form/templates-and-other-resources: no meta description
- https://www.baselane.com/rental-form/legal-notices: no meta description
- https://www.baselane.com/legal-agreements: no meta description
- https://www.baselane.com/legal/banking-agreements/electronic-signature-disclosure-and-consent: no meta description
- https://www.baselane.com/legal/banking-agreements/baselane-business-visa-debit-cardholder-agreement: no meta description
- https://www.baselane.com/legal/banking-agreements/baselane-business-deposit-account-agreement: no meta description
- https://www.baselane.com/webinar/tax-preparation: no meta description
- https://www.baselane.com/rental-form/rental-forms: no meta description
- https://www.baselane.com/legal/banking-agreements/baselane-cash-back-agreement: no meta description
- https://www.baselane.com/legal/referral-program/baselane-rent-collection-referral-program-terms-conditions: no meta description
- https://www.baselane.com/rental-property-loans-quiz: no meta description
- https://www.baselane.com/legal/banking-agreements/baselane-business-savings-account-agreement: no meta description
- https://www.baselane.com/webinar/bookkeeping: no meta description
- https://www.baselane.com/legal/general-agreements/payment-policy: no meta description

## Items expected open

- `SITE-17-130a4f97` /webinar/bookkeeping: has no description for search results (since 2026-12-11)
- `SITE-17-2eb01993` /legal/banking-agreements/baselane-business-deposit-account-agreement: has no description for search results (since 2026-12-11)
- `SITE-17-3e6bff9c` /rental-form/rental-forms: has no description for search results (since 2026-12-11)
- `SITE-17-3fe68547` /rental-form/legal-notices: has no description for search results (since 2026-12-11)
- `SITE-17-42497e73` /legal/referral-program/baselane-rent-collection-referral-program-terms-conditions: has no description for search results (since 2026-12-11)
- `SITE-17-48f0f1d7` /rental-property-loans-quiz: has no description for search results (since 2026-12-11)
- `SITE-17-52c5974c` /webinars/zachary-kepes-1m-dollar-self-management-masterclass: has no description for search results (since 2026-12-11)
- `SITE-17-5f9e0ad5` /webinar/rental-payments: has no description for search results (since 2026-12-11)
- `SITE-17-720bcf7b` /legal/banking-agreements/baselane-cash-back-agreement: has no description for search results (since 2026-12-11)
- `SITE-17-7acdab37` /webinars/anderson-tax-webinar: has no description for search results (since 2026-12-11)
- `SITE-17-8511ad0d` /legal/banking-agreements/baselane-business-visa-debit-cardholder-agreement: has no description for search results (since 2026-12-11)
- `SITE-17-89d3fa36` /legal/banking-agreements/electronic-signature-disclosure-and-consent: has no description for search results (since 2026-12-11)
- `SITE-17-8b993bc4` /legal/general-agreements/payment-policy: has no description for search results (since 2026-12-11)
- `SITE-17-99f898cb` /legal-agreements: has no description for search results (since 2026-12-11)
- `SITE-17-a0cc28fa` /rental-form/templates-and-other-resources: has no description for search results (since 2026-12-11)
- `SITE-17-ac44fb03` /legal/banking-agreements/baselane-business-savings-account-agreement: has no description for search results (since 2026-12-11)
- `SITE-17-adfcd24d` /webinars/ets-making-every-dollar-count: has no description for search results (since 2026-12-11)
- `SITE-17-c8805bb3` /webinar/tax-preparation: has no description for search results (since 2026-12-11)
- `SITE-17-e653a319` /webinar/real-estate-investing: has no description for search results (since 2026-12-11)
- `SITE-17-f0edd473` /product-updates: has no description for search results (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
