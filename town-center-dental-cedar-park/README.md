# Town Center Dental — Cedar Park, TX — "USE IT OR LOSE IT" landing page

Year-end dental benefits page for Google Ads (Demand Gen & Display). Robots: `noindex, follow`. Meta title and description as supplied by the client.

- **Page:** `use-it-or-lose-it.html` (+ `assets/`)
- **Single downloadable file:** `Town-Center-Dental-Cedar-Park-Use-It-Or-Lose-It.html` (rebuild with `python3 bundle.py use-it-or-lose-it.html Town-Center-Dental-Cedar-Park-Use-It-Or-Lose-It.html`)
- **Phone on the page (only):** (512) 273-4551 → `tel:+15122734551`
- **Book buttons:** https://book.modento.io/towncenterdental
- **Google profile (Read Reviews / Get Directions):** https://maps.app.goo.gl/bBH4nSn1bKkRWsQt7

## Brand (taken from mytowncenterdental.com, Dec 2026)
Fraunces (headings, light/normal with italic accents) + Manrope (body). Ember #bb3c16 pill buttons (hover #9c3214), logo "C" #e15225, ink #121417 dark bands, ivory #faf7f2 page, sand #f6f1ea alternate sections, 1.5rem rounded cards. The logo is rebuilt from the site's own header markup (text + "C" mark). Photos (Dr. Momin, lobby, reception, operatory) are from the main website.

## Sections
Desktop-only top bar with countdown → sticky header → hero (countdown, Book + Call, Google rating) → trust strip → insurance (practice quote, what resets, typical coverage, plans + payment options) → Dr. Samir Momin (short) → Google reviews → location, hours and map → final CTA → centered footer → mobile Call/Book bar. Scroll animations throughout; hero centered on phones.

## Verified facts and sources
- **Address:** 905 E Whitestone Blvd, Suite D, Cedar Park, TX 78613 (site, Google, NPI 1508270166).
- **Hours:** Mon–Thu 8am–5pm, Fri 8am–3pm, Sat–Sun closed (site and Google match).
- **Rating:** 4.9 from 606 Google reviews on Dec 10, 2026 → shown as "4.9 · 600+ · Dec 2026".
- **Dr. Samir Momin, DDS:** DDS from USC (Texas State Board of Dental Examiners record, license 27233, active, licensed 2011); founder (NPI-2 lists him as President of the practice's company); 15+ years (licensed July 2011). The ADA/TDA/AGD memberships and the "advanced courses" are printed as the site states them.
- **Insurance:** "We accept all PPO plans … in-network with Delta Dental" (insurance page). Aetna, Cigna, MetLife, Guardian, BCBS and United Concordia are listed on the site as "PPO plans accepted", not as in-network, so the page doesn't call them in-network. Financing: CareCredit and LendingClub.
- **Quote and year-end tips** (split treatment across Dec/Jan, FSA/HSA, deductible/maximum reset, two cleanings a year) come from the practice's own blog post "use-dental-benefits-before-year-end-cedar-park".
- **Reviews:** 3 verbatim Google reviews shown on the practice's homepage (Bandar A., Rafique A., Farah I.).
- **$99 new patient special:** site wording and restrictions included ("new patients only; not valid with insurance or any other offer").

## Deliberately left out
- Other numbers: (512) 670-8880 (website), (512) 866-4574 (Google listing), 1-817-984-5419 (old LP leftover).
- Old LP lines that are stale or unverified: "255+ reviews", "42% of patients…", "No Medicaid/HMO", "most PPO", "paid in full" terms.
- "Implant-focused/implant expert" wording, superlatives, a founding year and staff names.

## Please confirm with the client
1. (512) 273-4551 rings the Cedar Park front desk (it isn't on the website or Google listing).
2. Holiday hours: none are published. On Dec 24, 25, 31 and Jan 1 the hours line says "Holiday week — call to confirm" instead of "Open now". Edit `HOLIDAY_DATES` / `CLOSED_DATES` in `assets/js/lp.js` once known.
3. The $99 special is still running through December.

## Tracking
- **Google Tag Manager GTM-MK3GR9W** is at the top of `<head>`, exactly as the client supplied it. Tested Dec 10, 2026 with all tag hits blocked: the container loads and fires the same tags as with Google's standard snippet, and its own link-click triggers see the call and book clicks.
- `assets/js/lp.js` pushes `click_to_call`, `click_book_online` (modento.io links) and `click_directions` to the dataLayer **once per click**. GTM also treats `gtag('event', …)` calls as events, so the page no longer calls `gtag('event')`; that would count every click twice. `gtag` is used only if an Ads conversion ID and labels are added to `CONFIG` (leave empty when conversions are set up in GTM).
- The container includes Google's call-tracking loader (wcm), which may swap (512) 273-4551 for a Google forwarding number for ad visitors. That is expected.
- Optional live Google rating: add a Places API key in `assets/js/gmb-widget.js`. The page works without it.
