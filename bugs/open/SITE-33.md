<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 3 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://ipropertymanagement.com/research/landlord-statistics: its name no longer resolves: the site is gone; linked from /resources/rental-property-bookkeeping-accounting-statistics, /resources/rental-property-roi-statistics
- https://www.tn.gov/commerce.html: nothing takes the connection; linked from /resources/banks-landlords-tennessee
- https://help.www.baselane.com/en/articles/5005968-how-do-i-add-a-payment-method-to-baselane: its name no longer resolves: the site is gone; linked from /product-updates

## Items expected open

- `SITE-33-b80a97a9` https://help.www.baselane.com/en/articles/5005968-how-do-i-add-a-payment-method-to-baselane: gave no answer (linked from /product-updates) (since 2026-12-11)
- `SITE-33-ca680549` https://ipropertymanagement.com/research/landlord-statistics: gave no answer (linked from /resources/rental-property-bookkeeping-accounting-statistics, /resources/rental-property-roi-statistics) (since 2026-12-11)
- `SITE-33-d7fbe4a1` https://www.tn.gov/commerce.html: gave no answer (linked from /resources/banks-landlords-tennessee) (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
