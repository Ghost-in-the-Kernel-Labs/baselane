# Automated site review: `www.baselane.com`

94 pages of `https://www.baselane.com` (and 3 addresses that answered an error), read on 2026-12-11 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (6)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `/how-it-works` answered 404; linked from /baselane-rent-collection-referral-program-terms-condition, /tenant-management/tenant-screening-service, /sign-up, /resources/rental-property-bookkeeping-accounting-statistics; broken (SITE-02)
- `/baselane-rent-collection-referral-program-terms-condition` answered 404; linked from /product-updates; broken (SITE-02)
- `/sign-up` answered 404; linked from /resources/tax-preparation-software-rental-property; broken (SITE-02)
- `https://ipropertymanagement.com/research/landlord-statistics` its name no longer resolves: the site is gone; linked from /resources/rental-property-bookkeeping-accounting-statistics, /resources/rental-property-roi-statistics; broken (SITE-33)
- `https://www.tn.gov/commerce.html` nothing takes the connection; linked from /resources/banks-landlords-tennessee; broken (SITE-33)
- `https://help.www.baselane.com/en/articles/5005968-how-do-i-add-a-payment-method-to-baselane` its name no longer resolves: the site is gone; linked from /product-updates; broken (SITE-33)

**5 major, 6 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 39 ran on this crawl; 2 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 722 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 187 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 187 addresses seen were asked, the most linked first
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (6 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 746 addresses. 334 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/resources/*` 592 listed, 29 read, 257 linked but not read, 306 not seen; e.g. `/resources/10-things-private-landlords-should-know-before-leasing-a-property`, `/resources/15-best-landlord-software-platforms`, `/resources/2022-year-in-review-a-note-from-our-founders`, `/resources/2023-in-review-a-note-from-our-founders`, `/resources/5-best-loan-types-when-buying-a-rental-property`
- `/compare/*` 14 listed, 0 read, 0 linked but not read, 14 not seen; e.g. `/compare/baselane-vs-appfolio`, `/compare/baselane-vs-avail`, `/compare/baselane-vs-azibo`, `/compare/baselane-vs-buildium`, `/compare/baselane-vs-doorloop`
- `/*` 46 listed, 33 read, 2 linked but not read, 11 not seen; e.g. `/tenant-management`, `/marketplace`, `/renters-insurance-sure-form`, `/search`, `/prorated-rent-calculator`
- `/author/*` 4 listed, 1 read, 0 linked but not read, 3 not seen; e.g. `/author/clint-coons`, `/author/katelyn-huras`, `/author/nupur-mittal`
- `/security-deposit-account/*` 50 listed, 5 read, 45 linked but not read, 0 not seen
- `/category/*` 11 listed, 3 read, 8 linked but not read, 0 not seen
- `/webinars/*` 9 listed, 3 read, 6 linked but not read, 0 not seen
- `/rental-form/*` 4 listed, 3 read, 1 linked but not read, 0 not seen
- `/legal/banking-agreements/*` 5 listed, 5 read, 0 linked but not read, 0 not seen
- `/webinar/*` 4 listed, 4 read, 0 linked but not read, 0 not seen
- `/legal/general-agreements/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen
- `/legal/referral-program/*` 1 listed, 1 read, 0 linked but not read, 0 not seen
- `/rental-property-loans/*` 1 listed, 1 read, 0 linked but not read, 0 not seen
- `/tenant-management/*` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-02 3 broken links: the site links to addresses that answer an error

**Why it matters.** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix.** Point each link at a page that exists, or bring the page back \(or redirect its old address to where it went\).

<details open>
<summary>3 links</summary>

- `/how-it-works` answered 404; linked from /baselane-rent-collection-referral-program-terms-condition, /tenant-management/tenant-screening-service, /sign-up, /resources/rental-property-bookkeeping-accounting-statistics
- `/baselane-rent-collection-referral-program-terms-condition` answered 404; linked from /product-updates
- `/sign-up` answered 404; linked from /resources/tax-preparation-software-rental-property

</details>

## major SITE-07 At least 7 links and buttons on 94 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>7 links and buttons listed</summary>

- `/` \`\<a `` href="https://www.facebook.com/baselanehq">` ``, on every page
- `/` \`\<a `` href="https://www.instagram.com/baselanehq/">` ``, on every page
- `/` \`\<a `` href="https://www.linkedin.com/company/baselane">` ``, on every page
- `/` \`\<a `` href="https://www.youtube.com/@baselane">` ``, on every page
- `/resources/str-idle-cash-strategies` \`\<a href="\#"\>\`, on 44 pages: /resources/str-idle-cash-strategies, /resources/banks-landlords-tennessee, /resources/common-airbnb-expenses and 41 more
- `/legal/general-agreements/privacy-policy` \`\<a `` href="https://plaid.com/legal/">` ``
- `/partner-with-us` \`\<a `` href="https://www.youtube.com/watch?v=VOvzn3fYUas">` ``

Up to 69 more may not be listed: the crawl notes the first 5 different ones on each page \(/our-customers showed 18, 5 listed; /resources showed 12, 5 listed; /free-rental-forms-and-templates-for-landlords showed 12, 5 listed; and 40 more pages\).

</details>

## major SITE-33 3 links to other sites lead nowhere: the pages are gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>3 links</summary>

- `https://ipropertymanagement.com/research/landlord-statistics` its name no longer resolves: the site is gone; linked from /resources/rental-property-bookkeeping-accounting-statistics, /resources/rental-property-roi-statistics
- `https://www.tn.gov/commerce.html` nothing takes the connection; linked from /resources/banks-landlords-tennessee
- `https://help.www.baselane.com/en/articles/5005968-how-do-i-add-a-payment-method-to-baselane` its name no longer resolves: the site is gone; linked from /product-updates

</details>

## major SITE-08 1 form field on 1 page has no label

**Why it matters.** A screen reader announces a field with no label as "edit text", so a blind visitor cannot tell what to type. Accessibility audits fail it.

**Likely fix.** Give each field a \<label for="its id"\> \(each id used once on the page\), or an aria-label.

<details open>
<summary>1 form field</summary>

- `/tenant-management/tenant-screening-service` \`\<input name="enhanced-report"\>\`

Each line stands for every one alike on a page: /tenant-management/tenant-screening-service has 3 like the one listed.

</details>

## major SITE-21 The site's own scripts throw 1 error on 3 pages

**Why it matters.** An error nothing catches stops the script that threw it: whatever it was doing \(a form's checks, a cart, tracking\) is left undone. Visitors never report it; it is seen only in the browser's console.

**Likely fix.** Open the page with the browser's developer tools, read the console, and fix each error where its stack points.

<details open>
<summary>1 error</summary>

- `/rental-form/templates-and-other-resources` Failed to execute 'getComputedStyle' on 'Window': parameter 1 is not of type 'Element'., on 3 pages: /rental-form/templates-and-other-resources, /rental-form/legal-notices, /rental-form/rental-forms

</details>

## minor SITE-15 41 pages have several main headings \(h1\)

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details>
<summary>41 pages</summary>

- `/resources/str-idle-cash-strategies` 3 h1: \`Idle Cash Strategies for Co-Hosts with 11+ Units\`, \`Join thousands of real estate investors on Baselane\`, \`Related articles\`
- `/resources/banks-landlords-tennessee` 4 h1: \`Best banks for landlords in Tennessee \(2026\)\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/common-airbnb-expenses` 4 h1: \`Common Airbnb expenses \& how to track them\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources` 4 h1: \`Featured articles\`, \`Rental market trends\`, \`Real estate banking\`
- `/webinars` 2 h1: \`Featured masterclasses\`, \`Latest masterclasses\`
- `/webinars/zachary-kepes-1m-dollar-self-management-masterclass` 2 h1: \`Zachary Keeps \| 1 Million Dollar Self-Management Masterclass\`, \`4,000 deals. \$1M in profits. 0 property managers.\`
- `/webinars/ets-making-every-dollar-count` 2 h1: \`ETS \| Making Every Dollar Count\`, \`Is your tax strategy helping your portfolio grow — or quietly costing you thousa\`
- `/webinars/anderson-tax-webinar` 2 h1: \`Real estate tax strategies to win your year-end\`, \`Are You Overpaying on Rental Taxes?\`
- `/product-updates` 6 h1: \`Product updates\`, \`Join thousands of real estate investors on Baselane\`, \`Summer 2026 Updates: A new look, same day ACH payments, and improved mobile app\`
- `/how-much-should-i-charge-for-rent` 2 h1: \`How much should I charge for rent?\`, \`Join thousands of real estate investors on Baselane\`
- `/free-rental-forms-and-templates-for-landlords` 5 h1: \`Free rental forms and templates for landlords\`, \`Rental forms\`, \`Legal notices\`
- `/rental-form/templates-and-other-resources` 2 h1: \`Free rental forms and templates for landlords\`, \`Templates and Other Resources\`
- `/rental-form/legal-notices` 2 h1: \`Free rental forms and templates for landlords\`, \`Legal Notices\`
- `/rental-form/rental-forms` 2 h1: \`Free rental forms and templates for landlords\`, \`Rental Forms\`
- `/rental-property-roi-calculator` 2 h1: \`Rental property calculator\`, \`Join thousands of real estate investors on Baselane\`
- `/resources/tax-preparation-software-rental-property` 4 h1: \`Best tax preparation software for rental property in 2027\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/how-to-quickly-find-tenants-for-your-rental-property` 4 h1: \`How to Quickly Find Tenants for Your Rental Property\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/operating-accounts-property-management-companies` 4 h1: \`7 Best operating accounts for property management companies\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/landlords-ultimate-guide-to-taxes-how-to-deduct-taxes` 4 h1: \`Landlord's Ultimate Guide to Taxes: How to Deduct Taxes\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/best-banks-for-profit-first-real-estate-investors` 4 h1: \`5 Best Banks for Profit-First Real Estate Investors\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/high-yield-savings-accounts-rental-property-owners` 4 h1: \`High-Yield Online Savings Account Benefits for Rental Property Owners\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/banks-built-in-bookkeeping-property-managers` 4 h1: \`7 Best banks with built-in bookkeeping for property managers\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/rental-property-bookkeeping-accounting-statistics` 4 h1: \`28 rental property bookkeeping and accounting statistics\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/setting-up-bank-account-for-sole-proprietorship` 4 h1: \`How to Set Up a Bank Account as a Sole Proprietorship Landlord in 2026\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/rental-property-roi-statistics` 4 h1: \`28 Rental Property ROI Statistics That Shape Investment Strategy in 2026\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/real-estate-income-statement` 4 h1: \`Real Estate Income Statement 2026: Free Template \& Examples\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/sofi-bank-alternatives` 4 h1: \`7 SoFi Bank alternatives for landlords and real estate investors\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/how-to-open-sub-bank-account` 4 h1: \`How to Open a Sub Bank Account for Rentals\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/separate-bank-account-for-llcs` 4 h1: \`Separate bank accounts for LLCs: rules \& best options for 2027\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/landlord-studio-reviews` 4 h1: \`Landlord Studio reviews 2026\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/tax-guide-for-buying-selling-real-estate-in-2022` 4 h1: \`Tax Guide for Buying \& Selling Real Estate\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/1031-exchange-rules-real-estate-investors` 4 h1: \`1031 Exchange Rules for Real Estate Investors\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/banks-landlords-ohio` 4 h1: \`Best banks for landlords in Ohio \(2026\)\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/cost-segregation-bonus-depreciation` 4 h1: \`Cost segregation and bonus depreciation \(2026 guide\)\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/security-deposit-for-rent-payments` 4 h1: \`Security deposit for rent: What it is, how much, and when it's due\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/what-is-ach-direct-deposit-landlord-guide` 4 h1: \`A Complete Investor's Guide to ACH Direct Deposit \(2026\)\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/property-management-industry-statistics` 4 h1: \`32 Property management industry statistics \(2026\)\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/chart-of-accounts-real-estate` 4 h1: \`Chart of Accounts for Real Estate Investors in 2026\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/business-bank-accounts-property-managers` 5 h1: \`10 best business bank accounts for property managers\`, \`Join thousands of real estate investors on Baselane\`, \`10 best business banking accounts for property managers\`
- `/resources/best-online-hoa-bank-account` 4 h1: \`Best Online HOA Bank Account \& Financial Services for 2026\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`
- `/resources/return-on-investment-rental-property` 4 h1: \`How to calculate return on investment for a rental property in 2027\`, \`Join thousands of real estate investors on Baselane\`, \`FAQs\`

</details>

## minor SITE-17 20 pages have no description for search results

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details>
<summary>20 pages</summary>

- `/webinars/zachary-kepes-1m-dollar-self-management-masterclass` no meta description
- `/webinars/ets-making-every-dollar-count` no meta description
- `/webinar/real-estate-investing` no meta description
- `/webinars/anderson-tax-webinar` no meta description
- `/product-updates` no meta description
- `/webinar/rental-payments` no meta description
- `/rental-form/templates-and-other-resources` no meta description
- `/rental-form/legal-notices` no meta description
- `/legal-agreements` no meta description
- `/legal/banking-agreements/electronic-signature-disclosure-and-consent` no meta description
- `/legal/banking-agreements/baselane-business-visa-debit-cardholder-agreement` no meta description
- `/legal/banking-agreements/baselane-business-deposit-account-agreement` no meta description
- `/webinar/tax-preparation` no meta description
- `/rental-form/rental-forms` no meta description
- `/legal/banking-agreements/baselane-cash-back-agreement` no meta description
- `/legal/referral-program/baselane-rent-collection-referral-program-terms-conditions` no meta description
- `/rental-property-loans-quiz` no meta description
- `/legal/banking-agreements/baselane-business-savings-account-agreement` no meta description
- `/webinar/bookkeeping` no meta description
- `/legal/general-agreements/payment-policy` no meta description

</details>

## minor SITE-04 10 different pages share one title

**Why it matters.** Search results, bookmarks and browser tabs show the title: pages that share one can't be told apart, and a page without one shows its address.

**Likely fix.** Give each page a title of its own that names what it shows \(in a single-page app, set it on each route\).

<details open>
<summary>10 pages</summary>

- `/webinars/zachary-kepes-1m-dollar-self-management-masterclass` titled \`Baselane — Main Website\`, shows \`Zachary Keeps \| 1 Million Dollar Self-Management Masterclass\`
- `/webinars/ets-making-every-dollar-count` titled \`Baselane — Main Website\`, shows \`ETS \| Making Every Dollar Count\`
- `/webinar/real-estate-investing` titled \`Baselane — Main Website\`, shows \`Real Estate Investing\`
- `/webinars/anderson-tax-webinar` titled \`Baselane — Main Website\`, shows \`Real estate tax strategies to win your year-end\`
- `/webinar/rental-payments` titled \`Baselane — Main Website\`, shows \`Rental Payments\`
- `/rental-form/templates-and-other-resources` titled \`Baselane — Main Website\`, shows \`Free rental forms and templates for landlords\`
- `/rental-form/legal-notices` titled \`Baselane — Main Website\`, shows \`Free rental forms and templates for landlords\`
- `/webinar/tax-preparation` titled \`Baselane — Main Website\`, shows \`Tax Preparation\`
- `/rental-form/rental-forms` titled \`Baselane — Main Website\`, shows \`Free rental forms and templates for landlords\`
- `/webinar/bookkeeping` titled \`Baselane — Main Website\`, shows \`Bookkeeping\`

</details>

## minor SITE-03 7 of the site's own links redirect before they arrive

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details open>
<summary>7 links</summary>

- `/baselane-rent-collection-referral-program-terms-conditions` 301 to /legal/referral-program/baselane-rent-collection-referral-program-terms-conditions
- `/terms-of-use/` 301, 301 to /legal/general-agreements/terms-of-use
- `/airbnb-hosts/` 301 to /airbnb-hosts
- `/electronic-signature-disclosure-and-consent/` 301, 301 to /legal/banking-agreements/electronic-signature-disclosure-and-consent
- `/privacy-policy/` 301, 301 to /legal/general-agreements/privacy-policy
- `/baselane-rent-collection-referral-program-terms-condition/` 301 to /baselane-rent-collection-referral-program-terms-condition
- `/how-it-works/` 301 to /how-it-works

</details>

## minor SITE-18 3 addresses go through a chain of redirects

**Why it matters.** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix.** Redirect each old address straight to the final one, and link to the final address.

<details open>
<summary>3 addresses</summary>

- `/legal/general-agreements/terms-of-use` /terms-of-use/ → /terms-of-use → /legal/general-agreements/terms-of-use \(301, 301\)
- `/legal/banking-agreements/electronic-signature-disclosure-and-consent` /electronic-signature-disclosure-and-consent/ → /electronic-signature-disclosure-and-consent → /legal/banking-agreements/electronic-signature-disclosure-and-consent \(301, 301\)
- `/legal/general-agreements/privacy-policy` /privacy-policy/ → /privacy-policy → /legal/general-agreements/privacy-policy \(301, 301\)

</details>

## minor SITE-41 2 form fields on 8 pages have no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>2 form fields</summary>

- `/category/real-estate-investing` \`\<input name="query"\>\`, on 6 pages: /category/real-estate-investing, /category/taxes, /category/insurance and 3 more
- `/lease-agreement` \`\<input name="email"\>\`, on 2 pages: /lease-agreement, /tenant-management/tenant-screening-service

Each line stands for every one alike on a page: /lease-agreement has 2 like the one listed; /tenant-management/tenant-screening-service has 2 like the one listed.

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 1 link to another site did not answer the crawler: unconfirmed \(many sites block automated visitors\); open it in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>1 link</summary>

- `https://www.businesswire.com/news/home/20250630037317/en/BiggerPockets-Taps-Baselane-to-Deliver-Automated-Banking-and-Financial-Management-to-Over-3-Million-Real-Estate-Investors` no answer in time, asked twice; linked from /product-updates

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
