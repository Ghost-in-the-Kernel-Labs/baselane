<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-02: 3 broken links: the site links to addresses that answer an error

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix:** Point each link at a page that exists, or bring the page back (or redirect its old address to where it went).

**Where:**

- https://www.baselane.com/how-it-works: answered 404; linked from /baselane-rent-collection-referral-program-terms-condition, /tenant-management/tenant-screening-service, /sign-up, /resources/rental-property-bookkeeping-accounting-statistics
- https://www.baselane.com/baselane-rent-collection-referral-program-terms-condition: answered 404; linked from /product-updates
- https://www.baselane.com/sign-up: answered 404; linked from /resources/tax-preparation-software-rental-property

## Items expected open

- `SITE-02-0760e47a` /how-it-works: answers 404 (linked from /baselane-rent-collection-referral-program-terms-condition, /tenant-management/tenant-screening-service, /sign-up, /resources/rental-property-bookkeeping-accounting-statistics) (since 2026-12-11)
- `SITE-02-25086c20` /baselane-rent-collection-referral-program-terms-condition: answers 404 (linked from /product-updates) (since 2026-12-11)
- `SITE-02-6adc6016` /sign-up: answers 404 (linked from /resources/tax-preparation-software-rental-property) (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
