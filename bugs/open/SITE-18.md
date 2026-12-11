<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-18: 3 addresses go through a chain of redirects

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix:** Redirect each old address straight to the final one, and link to the final address.

**Where:**

- https://www.baselane.com/legal/general-agreements/terms-of-use: /terms-of-use/ → /terms-of-use → /legal/general-agreements/terms-of-use (301, 301)
- https://www.baselane.com/legal/banking-agreements/electronic-signature-disclosure-and-consent: /electronic-signature-disclosure-and-consent/ → /electronic-signature-disclosure-and-consent → /legal/banking-agreements/electronic-signature-disclosure-and-consent (301, 301)
- https://www.baselane.com/legal/general-agreements/privacy-policy: /privacy-policy/ → /privacy-policy → /legal/general-agreements/privacy-policy (301, 301)

## Items expected open

- `SITE-18-1f975c6a` /terms-of-use/: goes through 2 redirects (since 2026-12-11)
- `SITE-18-50777772` /electronic-signature-disclosure-and-consent/: goes through 2 redirects (since 2026-12-11)
- `SITE-18-ab4bebfb` /privacy-policy/: goes through 2 redirects (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
