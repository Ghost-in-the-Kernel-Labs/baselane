<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-15: 41 pages have several main headings (h1)

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://www.baselane.com/resources/str-idle-cash-strategies: 3 h1: `Idle Cash Strategies for Co-Hosts with 11+ Units`, `Join thousands of real estate investors on Baselane`, `Related articles`
- https://www.baselane.com/resources/banks-landlords-tennessee: 4 h1: `Best banks for landlords in Tennessee (2026)`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/common-airbnb-expenses: 4 h1: `Common Airbnb expenses & how to track them`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources: 4 h1: `Featured articles`, `Rental market trends`, `Real estate banking`
- https://www.baselane.com/webinars: 2 h1: `Featured masterclasses`, `Latest masterclasses`
- https://www.baselane.com/webinars/zachary-kepes-1m-dollar-self-management-masterclass: 2 h1: `Zachary Keeps | 1 Million Dollar Self-Management Masterclass`, `4,000 deals. $1M in profits. 0 property managers.`
- https://www.baselane.com/webinars/ets-making-every-dollar-count: 2 h1: `ETS | Making Every Dollar Count`, `Is your tax strategy helping your portfolio grow — or quietly costing you thousa`
- https://www.baselane.com/webinars/anderson-tax-webinar: 2 h1: `Real estate tax strategies to win your year-end`, `Are You Overpaying on Rental Taxes?`
- https://www.baselane.com/product-updates: 6 h1: `Product updates`, `Join thousands of real estate investors on Baselane`, `Summer 2026 Updates: A new look, same day ACH payments, and improved mobile app`
- https://www.baselane.com/how-much-should-i-charge-for-rent: 2 h1: `How much should I charge for rent?`, `Join thousands of real estate investors on Baselane`
- https://www.baselane.com/free-rental-forms-and-templates-for-landlords: 5 h1: `Free rental forms and templates for landlords`, `Rental forms`, `Legal notices`
- https://www.baselane.com/rental-form/templates-and-other-resources: 2 h1: `Free rental forms and templates for landlords`, `Templates and Other Resources`
- https://www.baselane.com/rental-form/legal-notices: 2 h1: `Free rental forms and templates for landlords`, `Legal Notices`
- https://www.baselane.com/rental-form/rental-forms: 2 h1: `Free rental forms and templates for landlords`, `Rental Forms`
- https://www.baselane.com/rental-property-roi-calculator: 2 h1: `Rental property calculator`, `Join thousands of real estate investors on Baselane`
- https://www.baselane.com/resources/tax-preparation-software-rental-property: 4 h1: `Best tax preparation software for rental property in 2027`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/how-to-quickly-find-tenants-for-your-rental-property: 4 h1: `How to Quickly Find Tenants for Your Rental Property`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/operating-accounts-property-management-companies: 4 h1: `7 Best operating accounts for property management companies`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/landlords-ultimate-guide-to-taxes-how-to-deduct-taxes: 4 h1: `Landlord's Ultimate Guide to Taxes: How to Deduct Taxes`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/best-banks-for-profit-first-real-estate-investors: 4 h1: `5 Best Banks for Profit-First Real Estate Investors`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/high-yield-savings-accounts-rental-property-owners: 4 h1: `High-Yield Online Savings Account Benefits for Rental Property Owners`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/banks-built-in-bookkeeping-property-managers: 4 h1: `7 Best banks with built-in bookkeeping for property managers`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/rental-property-bookkeeping-accounting-statistics: 4 h1: `28 rental property bookkeeping and accounting statistics`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/setting-up-bank-account-for-sole-proprietorship: 4 h1: `How to Set Up a Bank Account as a Sole Proprietorship Landlord in 2026`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/rental-property-roi-statistics: 4 h1: `28 Rental Property ROI Statistics That Shape Investment Strategy in 2026`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/real-estate-income-statement: 4 h1: `Real Estate Income Statement 2026: Free Template & Examples`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/sofi-bank-alternatives: 4 h1: `7 SoFi Bank alternatives for landlords and real estate investors`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/how-to-open-sub-bank-account: 4 h1: `How to Open a Sub Bank Account for Rentals`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/separate-bank-account-for-llcs: 4 h1: `Separate bank accounts for LLCs: rules & best options for 2027`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/landlord-studio-reviews: 4 h1: `Landlord Studio reviews 2026`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/tax-guide-for-buying-selling-real-estate-in-2022: 4 h1: `Tax Guide for Buying & Selling Real Estate`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/1031-exchange-rules-real-estate-investors: 4 h1: `1031 Exchange Rules for Real Estate Investors`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/banks-landlords-ohio: 4 h1: `Best banks for landlords in Ohio (2026)`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/cost-segregation-bonus-depreciation: 4 h1: `Cost segregation and bonus depreciation (2026 guide)`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/security-deposit-for-rent-payments: 4 h1: `Security deposit for rent: What it is, how much, and when it's due`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/what-is-ach-direct-deposit-landlord-guide: 4 h1: `A Complete Investor's Guide to ACH Direct Deposit (2026)`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/property-management-industry-statistics: 4 h1: `32 Property management industry statistics (2026)`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/chart-of-accounts-real-estate: 4 h1: `Chart of Accounts for Real Estate Investors in 2026`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/business-bank-accounts-property-managers: 5 h1: `10 best business bank accounts for property managers`, `Join thousands of real estate investors on Baselane`, `10 best business banking accounts for property managers`
- https://www.baselane.com/resources/best-online-hoa-bank-account: 4 h1: `Best Online HOA Bank Account & Financial Services for 2026`, `Join thousands of real estate investors on Baselane`, `FAQs`
- https://www.baselane.com/resources/return-on-investment-rental-property: 4 h1: `How to calculate return on investment for a rental property in 2027`, `Join thousands of real estate investors on Baselane`, `FAQs`

## Items expected open

- `SITE-15-0952464f` /resources/landlords-ultimate-guide-to-taxes-how-to-deduct-taxes: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-0c5d9f77` /rental-form/templates-and-other-resources: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-15910178` /resources/landlord-studio-reviews: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-212549d8` /resources/separate-bank-account-for-llcs: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-22c54df2` /resources/return-on-investment-rental-property: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-237a3f09` /resources/best-online-hoa-bank-account: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-2933925f` /free-rental-forms-and-templates-for-landlords: has 5 main headings (h1) (since 2026-12-11)
- `SITE-15-2dd9abfd` /resources/operating-accounts-property-management-companies: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-33f78297` /resources/sofi-bank-alternatives: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-35fd6886` /resources/tax-preparation-software-rental-property: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-424baabb` /resources/business-bank-accounts-property-managers: has 5 main headings (h1) (since 2026-12-11)
- `SITE-15-43a35934` /resources/chart-of-accounts-real-estate: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-5e3f3833` /how-much-should-i-charge-for-rent: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-6676a547` /resources/security-deposit-for-rent-payments: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-6bcdcbcb` /resources/real-estate-income-statement: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-774ae8da` /resources/tax-guide-for-buying-selling-real-estate-in-2022: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-78c977ce` /resources/rental-property-bookkeeping-accounting-statistics: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-7c781f50` /resources/common-airbnb-expenses: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-7e25ebe5` /rental-form/legal-notices: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-81fa04f8` /product-updates: has 6 main headings (h1) (since 2026-12-11)
- `SITE-15-88d8f2fc` /resources/str-idle-cash-strategies: has 3 main headings (h1) (since 2026-12-11)
- `SITE-15-8a37499e` /resources/best-banks-for-profit-first-real-estate-investors: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-8cd31491` /webinars/ets-making-every-dollar-count: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-93216fde` /rental-form/rental-forms: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-9723653b` /resources/setting-up-bank-account-for-sole-proprietorship: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-9e36bdf9` /resources/how-to-quickly-find-tenants-for-your-rental-property: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-a6313024` /webinars/anderson-tax-webinar: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-a78bb6b7` /resources/property-management-industry-statistics: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-b1e854f2` /resources/rental-property-roi-statistics: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-bc1c42df` /rental-property-roi-calculator: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-c7493341` /resources/high-yield-savings-accounts-rental-property-owners: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-cb6dc2ca` /resources/banks-built-in-bookkeeping-property-managers: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-cc8b8fd7` /resources/banks-landlords-tennessee: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-d29588f7` /resources/what-is-ach-direct-deposit-landlord-guide: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-d90b3e58` /resources: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-e354796c` /resources/1031-exchange-rules-real-estate-investors: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-e8d81129` /resources/how-to-open-sub-bank-account: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-ea6e28dc` /webinars: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-ead24991` /webinars/zachary-kepes-1m-dollar-self-management-masterclass: has 2 main headings (h1) (since 2026-12-11)
- `SITE-15-f3b22fd1` /resources/cost-segregation-bonus-depreciation: has 4 main headings (h1) (since 2026-12-11)
- `SITE-15-fac0d281` /resources/banks-landlords-ohio: has 4 main headings (h1) (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
