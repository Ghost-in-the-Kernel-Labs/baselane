<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 7 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://www.baselane.com/baselane-rent-collection-referral-program-terms-conditions: 301 to /legal/referral-program/baselane-rent-collection-referral-program-terms-conditions
- https://www.baselane.com/terms-of-use/: 301, 301 to /legal/general-agreements/terms-of-use
- https://www.baselane.com/airbnb-hosts/: 301 to /airbnb-hosts
- https://www.baselane.com/electronic-signature-disclosure-and-consent/: 301, 301 to /legal/banking-agreements/electronic-signature-disclosure-and-consent
- https://www.baselane.com/privacy-policy/: 301, 301 to /legal/general-agreements/privacy-policy
- https://www.baselane.com/baselane-rent-collection-referral-program-terms-condition/: 301 to /baselane-rent-collection-referral-program-terms-condition
- https://www.baselane.com/how-it-works/: 301 to /how-it-works

## Items expected open

- `SITE-03-0bb091fb` /electronic-signature-disclosure-and-consent/: redirects (301) to https://www.baselane.com/legal/banking-agreements/electronic-signature-disclosure-and-consent (since 2026-12-11)
- `SITE-03-105507b8` /airbnb-hosts/: redirects (301) to https://www.baselane.com/airbnb-hosts (since 2026-12-11)
- `SITE-03-1c0e6238` /how-it-works/: redirects (301) to https://www.baselane.com/how-it-works (since 2026-12-11)
- `SITE-03-29dbab72` /baselane-rent-collection-referral-program-terms-conditions: redirects (301) to https://www.baselane.com/legal/referral-program/baselane-rent-collection-referral-program-terms-conditions (since 2026-12-11)
- `SITE-03-9bbf95d1` /baselane-rent-collection-referral-program-terms-condition/: redirects (301) to https://www.baselane.com/baselane-rent-collection-referral-program-terms-condition (since 2026-12-11)
- `SITE-03-b5f8f99d` /privacy-policy/: redirects (301) to https://www.baselane.com/legal/general-agreements/privacy-policy (since 2026-12-11)
- `SITE-03-cd26672b` /terms-of-use/: redirects (301) to https://www.baselane.com/legal/general-agreements/terms-of-use (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
