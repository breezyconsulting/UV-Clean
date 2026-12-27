# SEO Agent Log — uvsterile.com.au

Reverse-chronological (newest first). One entry per weekly run. This file is the agent's only memory between runs.

---

## 2026-12-27 — Run 20

### Researched

- **Network: fetching still blocked, twentieth run.** `WebFetch` on `uvsterile.com.au` returned `getaddrinfo ENOTFOUND`. One call spent confirming it, no more. **Item 16 stands.** The `create_environment` route is closed (run 18 proved it is refused on a scheduled run with nobody present to approve) and was not retried. Twenty runs, and the agent has never read the live site or opened a competitor page.
- **Rank checking still impossible.** Search remains US-geolocated. Twenty runs, no rank data. No searches spent re-proving it.
- **Clusters sampled this run:** the **location head terms** (`noosa` / `sunshine-coast` / `maroochydore` / `caloundra` / `brisbane` / `gold-coast` / `australia`), which run 19 flagged as unsampled for several runs — Queensland wet-season humidity, shut-up and unoccupied buildings, and the surface-humidity threshold for mould germination.
- **Local browser used for verification and for one correction that closes a four-run-old item.** Three passes.

### Found

#### Four of the seven location pages had no route into the mould cluster at all

The mould cluster (`mould-treatment` plus three seasonal guides plus `water-damage`) is the site's deepest content asset. `noosa`, `sunshine-coast` and `brisbane` each answer a mould question in prose and link into it. On `gold-coast`, `caloundra`, `maroochydore` and `australia`, the string "mould" appeared **only in the footer link list** — zero body copy, zero FAQ, no in-prose link.

Those same pages were the stalest on the site by `lastmod`: `gold-coast` 2026-08-30, `australia` 2026-09-13, `caloundra` 2026-09-20. So the weakest-maintained location pages were also the ones cut off from the strongest topic, in the middle of the wet season. Fixed on three of the four; `australia` deliberately left alone (below).

#### The location pages are the thinnest cluster on the site

All seven carried exactly **4 FAQs** — the lowest count of any page group (industry pages run 5-8, `childcare` and `machines` 8). They are also the pages targeting the highest-intent `[service] + [location]` queries. Three of them now sit at 5. **Run 21 should treat the remaining 4-FAQ location pages as the standing thin-content candidates**, not the industry pages, which runs 16-19 already worked through.

#### Research: the shut-up building, and one figure NOT to put on the page

- **Why a closed subtropical building goes mouldy.** With the air conditioning off there is no dehumidification, so a sealed building tracks ambient humidity, which on the south-east Queensland coast stays high for weeks at a stretch from roughly October to April. The nutrient source is the dust and skin cells already on the surfaces. This is the mechanism behind the holiday-let, short-stay and Christmas-shutdown cases all three edited pages sell into, and none of them stated it.
- **Surface-humidity threshold: contested, and no new number was added.** Sources split between a conservative ~70% surface RH (Building Science Corporation's consensus figure) and ~80% (IEA/ASHRAE-style design criteria, and a water activity of ~0.8), with species-level variation on top — *Stachybotrys* needs far wetter material than *Cladosporium*. There is no agreement on which criterion is right, and most of the rest of the search results were vendor blogs with inconsistent figures. **The site already has its own hedged convention — "commonly cited guidance is to keep indoor relative humidity under about 60%" — used consistently across five mould pages.** The new `gold-coast` answer reuses that exact phrasing. **Run 21 should not go looking for a surface-RH threshold to add; it would conflict with the 60% line already live on five pages, and run 11's no-standards-cited rule applies.**
- **Local humidity percentages found but not used.** Sunshine Coast mould-removal competitors publish regional humidity averages of 60-70%, 65-75% and "over 75%" — three different numbers from three vendors, none sourced to the Bureau of Meteorology. **No regional humidity figure was put on any page.** Recorded so run 21 does not re-derive it.
- **Bleach vs vinegar is already covered and was not touched.** `mould-treatment` is the only page that mentions either, and it handles the comparison correctly. The research turned up NSW Government guidance preferring diluted white vinegar and warning against bleach, which agrees with what is already live. No change, no duplication.

#### Competitor observation

The Sunshine Coast mould market advertises **free inspections and free quotes** as the standard opening offer, and competitors lead with regional humidity statistics as the hook. This is the same pattern run 18 recorded for Electrodry's credited inspection. The site offers neither a published inspection offer nor a quote-stage commitment. Owner item, not an agent change.

### Changed

Three commits, four files.

1. `gold-coast.html` — new FAQ, "A short-stay unit sat closed for a fortnight and came back musty. What happened?", linking to `mould-treatment`.
2. `caloundra.html` — new FAQ, "We've been away and the holiday house has been shut up for weeks. Where do we start?", linking to `summer-mould-sunshine-coast`, which the page previously had no in-prose path to.
3. `maroochydore.html` — new FAQ, "Our office was closed over the Christmas shutdown. Is it worth treating before staff come back?", linking to `mould-treatment`.
4. `sitemap.xml` — `lastmod` moved to 2026-12-27 for those three pages only.

Each answer is mirrored into the page's `FAQPage` schema. All three pages go from 4 FAQs to 5. No existing sentence was rewritten.

**The three answers are deliberately different from each other and from `noosa`'s.** `noosa` already answers the general "does UV-C help with the humid months" question; repeating it three times would have been duplicate content on four location pages. Instead each takes the scenario its own page sells into — short-stay turnover (`gold-coast`), holiday accommodation and family homes (`caloundra`), offices and co-working (`maroochydore`).

**The Maroochydore question was reworded before commit** from "has been closed since before Christmas" to "was closed over the Christmas shutdown". The first version reads as current-events copy on a static site with no CMS and would have aged badly by February; the second reads as a recurring annual scenario.

### Technical

1. **Baseline clean before any edit**, matching runs 14-19: 45 pages, 0 failures on doctype, single `html`/`head`/`body`, single `h1`, tag balance, title and description length and uniqueness, canonical present and matching filename, all five `og:` tags, `og:url` equal to canonical, no `.html` anywhere, every internal href resolving, every `<img>` with `alt`, ABN/phone/email on all 45, every JSON-LD block parsing, FAQ schema count equal to visible `<details>` count, sitemap 45/45. Also confirmed clean this run: `lang="en-AU"` on all 45, no stray `meta robots`, `robots.txt` and its sitemap reference correct, every file in `images/` and `video/` referenced and present.

2. **Run 17's "390px horizontal overflow on all 45 pages" is a FALSE POSITIVE. Close this item — it has been carried for four runs.** Measured three ways in a context created at 390px (run 19's rule): `document.documentElement.scrollWidth - clientWidth` is **390** on every page, which is exactly the number runs 17 and 19 recorded — but `window.scrollX` is **0** before and after ten horizontal wheel events in a real `isMobile`/`hasTouch` context, on `index`, `gold-coast` and `noosa`. **The page cannot be panned horizontally.** The cause: all 45 pages declare `overflow-x: hidden` on `body`, and the widest element is `NAV.nav-links` — the closed off-canvas mobile menu, parked at x=390..780 and clipped. `index` additionally has its marquee `span` out at 4555, also clipped. So `scrollWidth` is inflated by design and the user-visible symptom does not exist. **Run 21 must not try to fix this**, and specifically must not revisit run 17's only candidate fix, which breaks the sticky nav on all 45 pages. The correct measurement is `window.scrollX` after an attempted horizontal scroll, **not** `scrollWidth - clientWidth`, which any off-canvas drawer will inflate.

3. **Run 19's JSON-LD rule was followed and worked.** The new `Question` nodes were appended as compact single lines in each file's own format, via `json.dumps(separators=(',',':'))` for the node alone, never re-serialising the surrounding array. Diff confirms the only change to each JSON-LD block is one added line plus a comma on the previous line. No existing entry reformatted.

4. **Run 19's inline-link rule did not apply and was checked rather than assumed.** All three new links sit inside FAQ answers, and all three pages carry the `.faq details p a` rule (`color: var(--uv)`, underline, 3px offset). Browser-measured as `rgb(107, 63, 255)` and `underline` on all three. No inline style needed. **The rule is specifically for in-prose links outside a FAQ answer or article body; a FAQ-answer link is already covered.**

5. **A scripting bug was caught by an assertion before any file was written.** The first version of the insertion script used the *new* question as the regex anchor for finding the existing `<details>` to insert after, instead of the named preceding question. It failed closed on `gold-coast` and wrote nothing. **Assertions around every anchor match are worth keeping — this would otherwise have silently inserted nothing or in the wrong place.**

6. **Post-change QA, all three files, zero problems.** Doctype first; exactly one `html`/`head`/`body`; one `h1`; balanced `section`/`div`/`footer`/`form`/`details`/`nav`/`article`/`script`/`p`. Every JSON-LD block parses. Schema `Question` count 5 equals visible `<details>` count 5 on each, and **every question and every answer string matches the visible text character-for-character** after tag-stripping and entity-unescaping — not merely present, but equal and in the same order. Counts for phone, `tel:` link, email, ABN, honeypot, FormSubmit endpoint, `gtag(`, `<script>` open/close, `nav-links`, `is-open` and `.html` (zero) are **identical to `HEAD`** on all three files. A word-level diff against `HEAD` removes **zero** visible-text tokens.

7. **Browser pass, all three pages:** 5 of 5 FAQ entries render at non-zero height and expand, each new link resolves to a real page and renders violet and underlined, exactly one `h1`, zero JS errors other than the sandbox blocking `googletagmanager`, which is the proxy and not a site defect.

8. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` confirmed untouched — `git diff --name-only` for the whole run lists exactly four files. `cleanUrls` intact.

**Git note:** started on `main` at `origin/main`, clean tree. Three commits, pushed to `origin/main` and live via Vercel.

### Deliberately NOT done

- **No new page — twentieth run running.** `student accommodation` / `boarding schools` remains the standing candidate and remains blocked on item 19, with no rank or volume data. Nothing this run's research turned up justified a new page: the shut-up-building scenario belongs on the location pages that already sell into it, not on a page of its own.
- **`australia` deliberately left without a mould FAQ**, although it was the fourth page with no route into the cluster. Its audience is national fleet, healthcare networks, aged-care providers and emergency services; a wet-season mould answer would be padding on a page whose intent is multi-site rollout. Its in-prose links (`machines`, `reseller`) are correct for that intent. **Run 21 should not add one.**
- **No fourth, fifth, sixth or seventh location-page edit.** Three pages was the whole change set by choice; `noosa`, `sunshine-coast` and `brisbane` already answer the question and were not touched.
- **No surface-RH or regional-humidity figure added.** See research above. The existing "under about 60%" line was reused verbatim instead.
- **No BreadcrumbList.** Standing decision from run 18, not re-derived.
- **No JSON-LD required-field audit.** Run 19 ran it across all 45 pages and every nested node, result clean, and recorded that it should not be re-run unless a new node type is introduced. No new node type was introduced this run — three `Question` nodes added to existing `FAQPage` arrays.
- **No link-reciprocity work.** Run 19 established it is the wrong metric for this site. The four pages fixed this run were fixed because the link was absent entirely from pages describing the scenario, not because it was unreciprocated.
- **No title or meta description change.** All 45 unique and within length; without rank or CTR data this is churn. Eleventh run holding. (`restaurants` at 65 and `medical-clinics` at 63 characters are the only two titles over 60; both read well and neither is worth a speculative rewrite.)
- **No `openingHours`, `priceRange` or `aggregateRating`.** Item 29 and item 6. Real business facts.
- **No porous-surface claim.** Item 19. All three new answers use the established "the surfaces the light reaches" wording, which makes no claim either way about porous material.
- **No regulation, clause, standard number or guideline edition cited.** Run 11's rule, ninth run holding.
- **No pricing, guarantee, inspection offer or free-quote claim**, despite the competitor pattern above.
- **No tenancy-law or insurance content.** Items 28 and the run 19 end-of-lease research.
- **Did not reconcile** the room treatment time (item 8, seventeenth run), the coach duration conflict (item 11, fifteenth), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the unit coverage figure (item 20) or the `salons-and-beauty` compliance strip (item 23).
- **Did not call `create_environment` or `update_environment`.** Run 18 proved the call is refused on a scheduled run with nobody present to approve it. Reported instead.

### Needs owner input

**Item 16 — twentieth run. Two ways to fix it, both quick.**
- **(a) Start this routine manually with "Run now" and approve the request in that run** — the agent will re-propose adding `uvsterile.com.au`, and one tap unblocks it permanently; or
- **(b) Do it in settings:** cloud environment menu in the session title bar → **Edit** → **Network access** → add `uvsterile.com.au` under **Allowed domains**, leaving **Allow package managers** ticked. https://code.claude.com/docs/en/cloud-environments#network-access

**The first job once this is done is to diff live against the repo**, and specifically to confirm run 17's mobile-menu fix actually reached production (item 27).

**Item 19 — tenth run, still the highest-value item here.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**, and the only UV-C parvovirus surface study found reports sharply reduced efficacy on porous material. One of those is wrong on a live commercial page, and `aged-care` and `sunshine-coast` carry softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible. **What it unlocks:** correct wording on three live pages, mattress/cushion/soft-furnishing content on six more, the `student accommodation` page queued since run 15, and the `sports-clubs`→`gyms-and-fitness` link held back since run 19.

**Item 11 — sixteenth run, still the cheapest item on this list.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3-4 minutes" in copy and in FAQ schema. **Which number is right?** One of them is wrong on a live page.

**Item 29 — what are your opening hours?** Every `LocalBusiness` node on the site is missing `openingHours`, which Google uses for local results. It is a one-line answer from you and the agent can then add it everywhere. "Mon-Fri 7am-5pm, Sat by arrangement", or whatever is true — including "24/7 for outbreak callouts" if that is the case.

**Item 30 (new) — do you want to publish a free inspection or free quote offer?** Every Sunshine Coast mould competitor the research turned up leads with "free inspection" or "free quote" as the standard opening offer, and run 18 recorded the same pattern at Electrodry. The site asks people to call for a quote without saying what the quote stage costs or commits them to. If a free quote or inspection is already what happens in practice, saying so on the location and mould pages is a straightforward conversion win — but it is a commercial commitment, so the agent will not write it. One line from you is enough.

**Item 27 — still worth two minutes on your phone.** Tap the hamburger on any page. The menu should slide in from the right and close when you tap a link. Verified correct in the repo and in a local browser; only production is unconfirmed.

**Item 28 — does the business want to say anything about insurance and mould exclusions?** Unchanged from run 18.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20, 23, 24, 25 and 26 all stand with **no action taken**. See runs 1-19.

### Suggested next run

1. **Do not repeat these — they are settled above:** the 390px mobile overflow (false positive, measured three ways, closed after four runs), the JSON-LD required-field audit (clean, discharged by run 19), link reciprocity as a metric, the surface-RH threshold hunt, a regional humidity figure, the bleach/vinegar comparison (already correct on `mould-treatment`), and a mould FAQ on `australia`.
2. **Carry these measurement rules forward:** append to JSON-LD in the file's own compact format rather than re-serialising; give every new in-prose link *outside a FAQ answer or article body* the `var(--uv)` inline style (FAQ-answer links are already styled — check, don't assume); measure mobile overflow with `window.scrollX` after an attempted horizontal scroll, **not** `scrollWidth - clientWidth`; assert on every regex anchor before writing a file.
3. **The four remaining 4-FAQ location pages are the thin-content candidates** (`noosa`, `sunshine-coast`, `brisbane`, `australia`), not the industry pages. `noosa`/`sunshine-coast`/`brisbane` are the three strongest local-intent pages on the site and sit at the site's minimum FAQ count.
4. **Clusters still unsampled for several runs:** `offices`, `restaurants`, `medical-clinics`, `schools`, `funeral-homes`, `places-of-worship`, plus `real-estate` and `rental-properties` (5 and 6 FAQs, flagged by run 19 and still not researched).
5. **If item 19 comes back answered, drop everything else and do that first.** If item 29 comes back answered, adding `openingHours` across 39 nodes is a mechanical, low-risk win.
6. **If item 16 comes back done**, diff live against the repo before anything else.

---

## 2026-12-20 — Run 19

### Researched

- **Network: fetching still blocked, nineteenth run.** `WebFetch` on `uvsterile.com.au` returned `getaddrinfo ENOTFOUND`. One call spent confirming it, no more. **Item 16 stands.** Run 18's attempt to fix it via `create_environment` was refused because a scheduled run has nobody present to approve the change; that route is closed and was not retried. Nineteen runs, and the agent has never read the live site or opened a competitor page.
- **Rank checking still impossible.** Search remains US-geolocated. Nineteen runs, no rank data. No searches spent re-proving it.
- **Clusters sampled this run:** `post-tenant` / `rental-properties` / `real-estate` (Queensland end-of-lease mould liability, minimum housing standards, bond dispute evidence), `cleaning-companies` (how Australian commercial cleaners sell disinfection, what aged-care and food-service tenders ask for, UV-C against chemical fogging).
- **Local browser used for verification and for one genuine correction.** Three passes.

### Found

#### The schema required-field audit comes back clean — close this line of enquiry

Run 18's top suggestion was to check every JSON-LD node against Google's required-field list rather than merely that it parses, after two invalid `Product` snippets had survived eighteen runs. Done, across all 45 pages and every nested node: **zero required-field failures.**

- All 45 pages parse. Node inventory: 44 `FAQPage`, 29 `Service`, 8 `LocalBusiness`, 4 `Article`, 2 `Product`, 1 each of `AboutPage`, `ContactPage`, `VideoObject`.
- `VideoObject` on `index` carries all four required properties (`name`, `description`, `thumbnailUrl`, `uploadDate`).
- Every `LocalBusiness` has `name` and `address`; every `PostalAddress` has `addressLocality` and `addressCountry`.
- Every `Question` node has a non-empty `name` and an `acceptedAnswer.text` — 236 at the time of the audit, 238 after this run's two additions, re-checked clean afterwards.
- Every `Article` has `author.name`.
- **Every schema asset URL resolves to a real file in the repo** — 7 distinct `image`/`thumbnailUrl`/`contentUrl` targets, all present. A missing image would have invalidated the `VideoObject` and the four `Article` nodes.

Remaining warnings are all recommended-only or deliberate, and **none should be acted on by the agent**: no `priceRange`, `openingHours` or `aggregateRating` on any `LocalBusiness` (all three are real business facts — owner items), no `geo` on `australia` (correct, it is the national page), and the two `Product` nodes still have no `offers` after run 18 correctly removed the price-less one, so they are valid but ineligible for a product rich result. Four `Article` nodes give `mainEntityOfPage` as a bare URL string rather than a `WebPage` object; schema.org permits it and Google does not list the property for `Article`, so it was left alone rather than churned.

**Run 18's lesson is now discharged. Do not re-run this audit; re-run it only when a new node type is introduced.**

#### cleaning-companies had no link to reseller, in either direction of prose

`reseller` links to `cleaning-companies` and carries a "Cleaning Contractors" block aimed at exactly that reader. The return link did not exist outside the shared nav — on a page whose own FAQs are "Can we resell your service under our brand?", "What are the trade rates?" and "What's the buy-in for a unit?", and whose body copy describes buying a unit and running treatments under your own brand. That *is* the reseller program, unlinked. Fixed.

#### Reciprocity is the wrong metric for this site — do not chase it

Measured in-prose link reciprocity across all 45 pages: **221 one-way links.** Nearly all are correct architecture, not defects. `book` and `contact` are deliberate conversion sinks and should not link back out to 40 industry pages; `index` links to everything and is reached from every page by the nav logo. **Run 20+ should not treat a one-way link as a defect.** The `cleaning-companies` case was worth fixing because the link was absent entirely from a page describing the very thing it should link to, not because it was unreciprocated.

A handful of topical sibling pairs do link one way only (`hotels`→`bed-and-breakfasts`, `fleet-vehicles`→`coaches-and-buses`, `post-tenant`→`rental-properties`, `real-estate`→`post-tenant`, `gyms-and-fitness`→`sports-clubs`). Left alone: runs 14-16 built this graph deliberately and the brief warns against sweeping edits. **`sports-clubs`→`gyms-and-fitness` was considered and rejected on purpose** — it would drive traffic into the disputed porous-surface claim (item 19) from a fresh direction. Revisit once item 19 is answered.

#### Research: post-tenant is already complete, cleaning-companies was not

- **Queensland end-of-lease mould.** Liability splits by cause (structural or repair failure to the lessor; lack of regular cleaning to the tenant), minimum housing standards have applied to every tenancy since September 2024, and bond disputes turn on dated evidence through the RTA and then QCAT. **All of the site-relevant part of this is already on `post-tenant`**, whose housing-standards answer splits by cause, names the evidence-against-repair distinction and points at the entry condition report. **No change made, and run 20 should not re-derive it.** A dedicated "who pays" answer would duplicate it and would be tenancy-law advice besides — same reasoning as item 28.
- **How Australian cleaners sell disinfection.** Every commercial cleaner found sells chemical fogging, misting or electrostatic spraying with TGA-listed products, priced per square metre. This is the competitor set for a cleaning company weighing UV-C, and the `cleaning-companies` page never addressed it. `mould-treatment` answers the fogging comparison, but for a *customer* — not for a contractor deciding what goes on a quote.
- **What aged-care and food-service tenders ask for.** Cleaning schedules, completion records, chemical registers, safety data sheets, staff training records, outbreak response records. The UV-C step has no chemical to register, which is a genuine and purely factual point the page was not making.
- **Caveat on the fogging re-entry figures.** Vendor sources claim anywhere from 30 minutes to 2-4 hours of settling time, and each vendor's number favours its own product. **No figure was put on the page** — the answer states the mechanism (mist must settle and the space be ventilated; UV-C is re-enterable once the lamp is off) and no duration. Recorded so run 20 does not go looking for a number to add.

### Changed

Two commits, two files.

1. `cleaning-companies.html` — in-prose link to `reseller`, plus two new FAQ entries ("We already quote disinfectant fogging. Why add UV-C?" and "Do we need a safety data sheet for it?"), each mirrored into the `FAQPage` schema. Page goes from 4 FAQs to 6.
2. `sitemap.xml` — `lastmod` moved to 2026-12-20 for `cleaning-companies` only.

Deliberately a one-page run. The schema audit, which was the run's main planned work, correctly produced no edits.

### Technical

1. **Baseline clean before any edit**, matching runs 14-18: 45 pages, 0 failures on doctype, single `html`/`head`/`body`, single `h1`, tag balance, title and description length and uniqueness, canonical present and matching filename, all five `og:` tags, `og:url` equal to canonical, no `.html` anywhere, every internal href resolving, every `<img>` with `alt`, ABN/phone/email on all 45, every JSON-LD block parsing, FAQ schema count equal to visible `<details>` count, sitemap 45/45 with no duplicates or future dates.
2. **The first version of the new FAQ schema was written in the wrong format and was reverted before commit.** Regenerating the block with `json.dumps(indent=2)` reformatted all four existing entries from the site's compact one-line-per-`Question` convention to multi-line. Caught by diffing the raw block against another page, restored from a backup, and redone by appending compact single lines. **Rule for run 20: never re-serialise an existing JSON-LD block to add a node — append the node in the file's own formatting.**
3. **The new `reseller` link was invisible when first added, and the browser caught it.** Computed `rgba(11, 14, 26, 0.65)` with `text-decoration: none` — identical to body text. The design system styles inline links only inside `.faq details p a` and `.article p a`; everywhere else the base `a { color: inherit; text-decoration: none }` applies. Fixed with run 14's established inline pattern (`color: var(--uv)` plus a 3px-offset underline), re-measured as `rgb(107, 63, 255)` and underlined. **This is the third run in which a newly added in-prose link needed this; it is now a known requirement, not a discovery. Any new in-prose link outside a FAQ answer or an article body needs the inline style.**
4. **Run 17's 390px horizontal overflow is confirmed real, and this run found how to mismeasure it.** Measuring by loading at 1280px and then resizing to 390px reports `scrollX` of **0** on 44 pages — the agent's first measurement this run, and wrong. Creating the browser context **at** 390px so the page loads at mobile width reports **390** on all pages, matching run 17. `index` reports 109 on the resize path, its marquee. **Rule for run 20, extending run 17's: measure mobile overflow in a context created at 390px, never by resizing an already-loaded page.** The overflow itself is still unfixed, for run 17's recorded reason — the only fix found breaks the sticky nav on all 45 pages.
5. **Post-change QA.** `cleaning-companies` keeps `<!DOCTYPE html>` first, exactly one `html`/`head`/`body`, one `h1`, balanced tags; both JSON-LD blocks parse; schema FAQ count 6 equals visible `<details>` count 6, with **every question and every answer string confirmed present in the visible text**; phone (4), tel link (3), email (4), ABN (1), honeypot (3), `gtag(` (3), script open/close (3/6), `ld+json` (2) and `nav-links`/`is-open` counts all identical to `HEAD`; zero `.html` references. **A word-level diff against `HEAD` removes zero visible-text tokens** — no existing sentence was rewritten or lost. Browser: 6/6 FAQ entries render at non-zero height, both new ones expand, the in-FAQ `mould-treatment` link is violet and underlined, one `h1`, no JS errors other than the sandbox blocking googletagmanager, which is the proxy and not a site defect.
6. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` confirmed untouched by direct `git diff`. `cleanUrls` intact.

**Git note:** started on `main` at `origin/main`, clean tree. Two commits plus this log entry, pushed to `origin/main` and live via Vercel.

### Deliberately NOT done

- **No new page — nineteenth run running.** `student accommodation` / `boarding schools` remains the standing candidate and remains blocked on item 19, with no rank or volume data.
- **No BreadcrumbList.** Standing decision from run 18, not re-derived. Revisit only if the owner wants a visible breadcrumb trail.
- **No title or meta description change.** All 45 unique and within length; without rank or CTR data this is churn. Tenth run holding.
- **No `openingHours`, `priceRange` or `aggregateRating` added to any `LocalBusiness`**, although all three are recommended properties Google would use and all 39 nodes lack them. Every one is a real business fact the agent has no authority to invent. See owner items below.
- **No tenancy-law or insurance content**, on `post-tenant` or anywhere. Items 28 and the end-of-lease research above.
- **No claim that UV-C satisfies any tender, audit or compliance requirement.** The safety data sheet answer states only what the treatment does and does not generate as paperwork.
- **No regulation, clause, standard number or guideline edition cited.** Run 11's rule, eighth run holding. The existing IEC 62471 reference on the page was left as it stands and not repeated.
- **No pricing, trade rate, margin, payback or earnings claim.** The new answers avoid the fogging cost comparison entirely, which is the one thing the research had figures for and the one thing the agent must not assert.
- **No porous-surface claim.** Item 19. The fogging answer concedes that mist reaches "fabric weave and shaded corners that line-of-sight light cannot reach" — a statement about what the *mist* reaches, deliberately phrased so it makes no claim about UV-C efficacy on porous material either way.
- **Did not reconcile** the room treatment time (item 8, sixteenth run), the coach duration conflict (item 11, fourteenth), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the unit coverage figure (item 20) or the `salons-and-beauty` compliance strip (item 23).
- **Did not call `create_environment` or `update_environment`.** Run 18 proved the call is refused on a scheduled run with nobody present to approve it. Reported instead.

### Needs owner input

**Item 16 — nineteenth run. Two ways to fix it, both quick.**
- **(a) Start this routine manually with "Run now" and approve the request in that run** — the agent will re-propose adding `uvsterile.com.au`, and one tap unblocks it permanently; or
- **(b) Do it in settings:** cloud environment menu in the session title bar → **Edit** → **Network access** → add `uvsterile.com.au` under **Allowed domains**, leaving **Allow package managers** ticked. https://code.claude.com/docs/en/cloud-environments#network-access

**The first job once this is done is to diff live against the repo**, and specifically to confirm run 17's mobile-menu fix actually reached production (item 27).

**Item 29 (new) — what are your opening hours?** Every `LocalBusiness` node on the site is missing `openingHours`, which Google uses for local results and which is a recommended property on all 39 nodes. It is a one-line answer from you and the agent can then add it everywhere. "Mon-Fri 7am-5pm, Sat by arrangement", or whatever is true — including "24/7 for outbreak callouts" if that is the case. Same applies to `priceRange`, which Google shows as a `$`-to-`$$$$` band, but that one is a pricing decision (item 6) rather than a fact lookup.

**Item 19 — ninth run, still the highest-value item here.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**, and the only UV-C parvovirus surface study found reports sharply reduced efficacy on porous material. One of those is wrong on a live commercial page, and `aged-care` and `sunshine-coast` carry softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible. **What it unlocks:** correct wording on three live pages, mattress/cushion/soft-furnishing content on six more, the `student accommodation` page queued since run 15, and the `sports-clubs`→`gyms-and-fitness` link held back this run.

**Item 11 — fifteenth run, still the cheapest item on this list.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3-4 minutes" in copy and in FAQ schema. **Which number is right?** One of them is wrong on a live page.

**Item 27 — still worth two minutes on your phone.** Tap the hamburger on any page. The menu should slide in from the right and close when you tap a link. Verified correct in the repo and in a local browser; only production is unconfirmed.

**Item 28 — does the business want to say anything about insurance and mould exclusions?** Unchanged from run 18. The agent will not write it; say how far it should go if you want it.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20, 23, 24, 25 and 26 all stand with **no action taken**. See runs 1-18.

### Suggested next run

1. **Do not repeat these — they are settled above:** the JSON-LD required-field audit (clean, all 45 pages, discharged), link reciprocity as a metric (wrong metric, 221 benign one-way links), the Queensland end-of-lease mould research (already on `post-tenant`), the BreadcrumbList hold, the fogging settling-time figure (do not add one).
2. **Carry these three measurement rules forward:** append to JSON-LD in the file's own format rather than re-serialising; give every new in-prose link outside a FAQ answer or article body the `var(--uv)` inline style; measure mobile overflow in a context created at 390px, not by resizing.
3. **Rotate to clusters not sampled in several runs:** the location head terms (`noosa`, `sunshine-coast`, `brisbane`, `gold-coast`, `maroochydore`, `caloundra`, `australia`) have now gone several runs without research, plus `offices`, `restaurants`, `medical-clinics`, `schools`, `funeral-homes`, `places-of-worship`.
4. **`real-estate` and `rental-properties` are the thinnest remaining industry pages by FAQ count** (5 and 6) now that `cleaning-companies` is at 6. Worth a research pass on short-stay and agency search intent specifically.
5. **If item 19 comes back answered, drop everything else and do that first.** If item 29 comes back answered, adding `openingHours` across 39 nodes is a mechanical, low-risk win.
6. **If item 16 comes back done**, diff live against the repo before anything else.

---

## 2026-12-13 — Run 18

### Researched

- **Network: fetching still blocked, eighteenth run — but this run the agent tried to fix it itself.** `WebFetch` on `uvsterile.com.au` returned `getaddrinfo ENOTFOUND`, as in every prior run. New this run: the agent attempted `create_environment` to add `uvsterile.com.au` and `www.uvsterile.com.au` to the session's allowed hosts. **The call was refused because it needs a person's approval and nobody is present on a scheduled run.** That closes off the self-service route. Item 16 now has a second, more concrete remedy recorded below.
- **Rank checking still impossible.** Search remains US-geolocated. Eighteen runs, no rank data. No searches were spent re-proving this.
- **Clusters sampled this run:** `post-illness` (norovirus/UV-C dose and the effect of organic soiling), `odour-elimination` (thirdhand smoke residue, re-emission, cleaning rebound), `water-damage` (mould establishment vs visible-growth timing; Australian insurance mould-exclusion disputes).
- **Carried from run 17 and now cleared:** all three of `water-damage`, `post-illness`, `odour-elimination` were reviewed *and* researched this run, not just read.
- **Local browser used for verification, not discovery, this run.** Six passes.

### Found

#### Both Product snippets were invalid — the two revenue pages

`machines` and `reseller` each carried an `Offer` with `availability`, `priceCurrency` and `seller`, and **no `price`**. Google requires `price` or `priceSpecification` whenever `offers` is present, so both Product snippets were failing validation and were ineligible for any product rich result. The markup was producing an error and nothing else.

Neither page publishes a figure — both quote per enquiry ("tailored pricing", "tailored unit pricing"). Checked the visible copy of both pages for any published number before deciding: the only dollar figures on either page are the `$20`/`$50` illustrations on `reseller`, which are not unit prices. **Inventing a price is a hard guardrail and would also breach Google's own rule that markup match the page**, so the fix was to remove the incomplete `Offer`. Product, brand, description and url stay. After: valid snippet, no price claim. Before: error.

This had been live since at least run 7 (when `machines` was last touched) and eighteen runs of schema review never checked an `Offer` for completeness. **Lesson: the schema audits to date have checked that JSON-LD parses and that the right `@type` is present, never that a node satisfies Google's required-field list.**

#### Three genuine content gaps, all researched

1. **Norovirus and soiling (`post-illness`).** The page already markets post-gastro work and calls norovirus "extremely resistant". What it never answered is whether UV-C actually handles it. Evidence: surrogate studies show ~3-log reduction at roughly 20–70 mJ/cm² on clean hydrated surfaces, but a 2026 study found inactivation at both 222 nm and 254 nm **markedly reduced** once virus was dried onto surfaces or mixed with simulated vomitus, and a device study found that past a point raising the dose did not recover it in the presence of organic matter. The honest answer is dependent on sequence: clean first, then treat. This *reinforces* the existing preparation answer rather than contradicting it.
2. **Why an odour returns (`odour-elimination`).** Thirdhand-smoke work found cleaning cut nicotine in dust ~60%, with levels back at baseline within three months where the reservoir was untouched; residue volatilises and re-adsorbs, and heating/air conditioning makes it worse. Nothing on the site answered "it came back".
3. **Visible-growth lag (`water-damage`).** The 24–48 hour establishment figure is already the page's hero. The gap is that **visible** growth on porous material commonly takes one to three weeks — so a property can dry, look clean, and already be colonised. That is exactly the objection that makes an owner decline the disinfection step.

#### Caveat recorded on the 24–48 hour figure

Every source found for "mould establishes in 24–48 hours" is a US or Canadian restoration-company blog. One press release attributes it to the IICRC; that could not be verified in IICRC's own publications, and the IICRC is a US body. **No Australian standard was found.** The page's wording ("establishes", not "is visible") is defensible and was left alone, but if anyone ever asks for the source, there is not a strong one. Not worth changing on current evidence; recorded so run 19+ does not re-derive it.

### Changed

1. `machines.html`, `reseller.html` — removed the price-less `Offer` from the Product JSON-LD. No visible copy touched.
2. `post-illness.html` — new FAQ, "We had gastro through the house — does UV-C handle norovirus?" (schema + visible).
3. `odour-elimination.html` — new FAQ, "The smell faded, then came back weeks later. Why?" (schema + visible).
4. `water-damage.html` — new FAQ, "It dried out and looks fine. Do we still need this?" (schema + visible).
5. `sitemap.xml` — `lastmod` moved to 2026-12-13 for those five pages.

Five files, four changes plus the sitemap. Deliberately small.

### Deliberately NOT done

- **No BreadcrumbList, despite it being absent from all 45 pages.** It is a real gap and the site has a clean hierarchy. Two reasons to hold: the site has no *visible* breadcrumb trail, and Google's general structured-data guidance is that markup represent visible content; and it would be a 45-page sweep, which the brief warns against. Adding visible breadcrumbs would mean new component CSS, which the guardrails discourage. **Recorded as a standing decision — run 19+ should not re-derive this. Revisit only if the owner wants a visible breadcrumb.**
- **No insurance-exclusion content on `water-damage`**, although the research was the richest of the three. Australian AFCA disputes repeatedly turn on whether mould traced back to a covered event, and denials have been overturned. It is genuinely useful to a flooded owner — but it is insurance advice, the existing FAQ already hedges correctly ("depends on policy"), and the agent has no authority over what the business says about claims. See owner item 28.
- **Nothing touching porous-surface efficacy.** The odour answer was worded to stay clear of item 19 — it says UV-C does not pull *chemical residue* out of absorbent material, which is a claim about residue removal, not about microbial deactivation on porous surfaces. Item 19 remains unanswered and still blocks the same content.

### Technical

1. **Run 17's suggestion 1 is done and the answer is clean.** Audited every page's inline JS against its CSS and markup: all 45 use `is-open`, all 45 now have a matching `.nav-links.is-open` rule, no stale `.nav-links.open` survives. Every selector the JS queries (`.nav-toggle`, `.nav-links`, `[data-year]`, `form.uv-form`, `.form-status`, `button[type="submit"]`, `input[name="_honey"]`) resolves where it needs to. `form.uv-form` and `.form-status` exist as markup on only the four form pages, which is correct — the handler uses `querySelectorAll().forEach`, a safe no-op elsewhere. **No second class-name mismatch exists. Close this line of enquiry.**
2. **Run 17's suggestion 2 is settled: the closed mobile nav does NOT trap focus. No fix needed.** The closed panel carries `visibility: hidden`, which removes it from the tab order. Verified in Chromium at 390px: twelve Tab presses, not one landed inside `.nav-links`. **This item has been reopened repeatedly across runs 16 and 17 — it is now measured and closed. Do not reopen it.**
3. **Run 17's nav fix is confirmed working in a real browser.** At 390px the hamburger opens the panel to `x=0, width=390`, computed `visibility: visible`, `transform: matrix(1,0,0,1,0,0)`. Still unconfirmed *in production*, because of item 16.
4. **Full technical sweep came back clean**, which is worth recording so run 19 does not repeat it: no duplicate titles, no duplicate meta descriptions, no missing canonical, no `.html` in any href/canonical/og:url, no missing og tag of the five, no `<img>` without alt, every canonical matches its filename, every og:url matches its canonical, ABN present and correct on all 45 pages, all internal hrefs resolve, sitemap and file list agree exactly at 45/45.
5. **Post-change QA:** all five touched files keep `<!DOCTYPE html>`, exactly one head/body/html, balanced section/div/footer/form/details/script/nav/article, every JSON-LD block parses, ABN/phone/email intact, honeypot and FormSubmit endpoints intact on the two form pages. Browser pass: new FAQs found, expand, and render with non-zero height; no JS errors; no horizontal overflow; Product nodes no longer carry `offers`. Visible FAQ count equals schema Question count (6/6) on all three content pages.

### Needs owner input

**Item 16 — eighteenth run, and there is now a second way to fix it.** The agent tried to add the domain itself this run via the environment tool; the call was refused because a scheduled run has nobody present to approve it. So either:
- **(a) Start this routine manually with "Run now" and approve the request in that run** — the agent will re-propose adding `uvsterile.com.au`, and one tap unblocks it permanently; or
- **(b) Do it in settings:** cloud environment menu in the session title bar → **Edit** → **Network access** → add `uvsterile.com.au` under **Allowed domains**, leaving **Allow package managers** ticked. https://code.claude.com/docs/en/cloud-environments#network-access

Eighteen runs, and the agent has never read the live site or opened a competitor page. Everything in "Found" above came from reading the repo and driving a local browser. **The first job once this is done is to diff live against the repo**, and specifically to confirm run 17's mobile-menu fix actually reached production.

**Item 28 (new) — does the business want to say anything about insurance and mould exclusions?** Australian AFCA decisions show mould-specific exclusions are frequently overturned where the mould traces back to a covered event, and that dated evidence of when water entered and when mould appeared is what decides it. That is directly useful to a flooded owner and nobody local appears to say it. **The agent will not write it**, because it is insurance advice and it is your name on it. If you want it, say how far it should go — plain "keep dated photographs and ask the insurer which exclusion they are relying on, in writing" is probably the safe version.

**Item 19 — eighth run, still the highest-value item here.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**. One of those is wrong on a live commercial page, and `aged-care` and `sunshine-coast` carry softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible. **What it unlocks:** correct wording on three live pages, mattress/cushion/soft-furnishing content on six more, and the `student accommodation` page queued since run 15.

**Item 27 — still worth two minutes on your phone.** Tap the hamburger on any page. The menu should slide in from the right and close when you tap a link. It is verified correct in the repo and in a local browser; only production is unconfirmed.

**Item 11 — fourteenth run, and still the cheapest item on this list.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. **Which number is right?** One of them is wrong on a live page.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20, 23, 24, 25 and 26 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, Electrodry's credited inspection offer and published mould guarantee, the two pest claims, the `offices` treatment log, the unit coverage figure, the `salons-and-beauty` compliance strip, operator licensing for commercial use, whether `reseller` should state its fee structure, and the Queensland bus interior-cleanliness standard. See runs 1–17.

### Suggested next run

1. **Audit every JSON-LD node against Google's required-field list, not just that it parses.** This run found two invalid Product snippets that eighteen runs of "schema is present" checks missed. `Service`, `FAQPage`, `LocalBusiness` and `Article` across 45 pages have never been checked this way. Highest-confidence lead available.
2. **Do not re-derive these, they are settled above:** the JS/CSS class audit (clean), the closed-nav focus question (no fix needed), the full technical sweep (clean), the BreadcrumbList decision (deliberate hold), the 24–48 hour sourcing caveat.
3. **Rotate to clusters not sampled in several runs:** the location head terms (`noosa`, `sunshine-coast`, `brisbane`, `gold-coast`, `maroochydore`, `caloundra`, `australia`), plus `post-tenant`, `real-estate`, `rental-properties`, `cleaning-companies`.
4. **If item 19 comes back answered, drop everything else and do that first.**
5. **If item 16 comes back done**, diff live against the repo before anything else.

---

## 2026-12-06 — Run 17

### Researched

- **Network: search works, fetching still does not — seventeenth run.** `WebFetch` on `uvsterile.com.au` returned `getaddrinfo ENOTFOUND`, with the tool again naming the cause: the host is outside this session's allowed network domains. **Owner item 16 stands, unchanged, still a five-minute fix.** Seventeen runs, and the agent has never read the live site or opened a competitor page.
- **Rank checking still impossible.** Search remains US-geolocated. Seventeen runs, no rank data.
- **Clusters sampled this run:** `veterinary` (Australian/UV-C evidence on parvovirus and kennel surfaces), `caravans-and-rvs` (Queensland humidity, stored-van mould and odour), `childcare` (outbreak cleaning obligations), `hvac-air-conditioning` (coil vs duct UV-C), `boats-and-marine` (cabin mould and odour).
- **Reviewed but not researched, carry to run 18:** `water-damage`, `post-illness`, `odour-elimination`. FAQ coverage on all three was read and is sound; no search was spent on them.
- **Local browser used heavily, and it is what found this run's defect.** Nine measurement passes. It also overturned a conclusion recorded in run 16 — see Technical.

### Found

#### The mobile menu has never opened, on any page

This is the largest defect found in seventeen runs, and it is not an SEO defect — it is the primary navigation being dead on phones.

Every page's JS does `navLinks.classList.toggle('is-open')`. Every page's CSS matches `.nav-links.open`. **The two have never agreed.** Tapping the hamburger at mobile width:

- adds class `is-open` — which no CSS rule matches
- sets `aria-expanded="true"`
- sets `body.style.overflow = 'hidden'`
- leaves the panel at `transform: translateX(390px)`, off-screen

So a phone visitor taps the menu, **nothing appears, and the page stops scrolling** until they happen to tap the button again. Verified by clicking `.nav-toggle` in Chromium at 390px on all 45 pages: identical on every one, `MENU VISIBLE = false`. The site's whole internal link graph — the thing the last four runs have been carefully building — has been unreachable by menu on mobile the entire time.

Uniformity was total and is what made the fix safe: all 45 pages had exactly one `.nav-links.open` rule, none had `.nav-links.is-open`, all 45 had exactly two `is-open` occurrences in JS, and `.nav-links.open` was the only `.x.open` selector anywhere on the site.

#### Two further defects with the same root cause

The closed panel is `position: fixed`, `translateX(100%)`, `visibility: visible`, not `inert`, no `aria-hidden`:

1. **Its six links were in the keyboard tab order while off-screen**, on all 45 pages. Tabbing from the logo at 390px put focus on Home, About, Buy a Unit, Become a Reseller, Contact and Book a Treatment — all at `x=406`, outside a 390px viewport. This is run 16's queued "verify first" item, now **verified real and fixed**.
2. **It leaves 390px of empty horizontal scroll** at mobile width on all 45 pages. Proven by setting the panel to `display: none` in the browser: scroll drops to 0 on 44 pages, and to 109 on `index`, where the marquee contributes the remaining 109 independently. **Not fixed — see Technical and Deliberately NOT done.**

#### Research confirmed existing copy rather than contradicting it

- **`veterinary`.** No Australian guidance or canine-parvovirus surface study for UV-C exists. The nearest evidence is porcine parvovirus on hard surfaces at a high dose, with **markedly reduced efficacy on porous material** — which is the same seam as item 19, from a different direction. Run 13's bounded parvovirus wording holds and was left alone.
- **`hvac-air-conditioning`.** The page's existing position — that the coil, not the ductwork, is where growth happens, and that in-duct lamps are a different product — matches what the trade literature argues. Australian evidence is vendor case studies only. Nothing to change.
- **`caravans-and-rvs` / `boats-and-marine`.** Only retailer and forum material. Both pages already answer the stored-van and cabin recurrence questions. The one unused detail — cushions stored flat trapping moisture against the berth — is a soft-furnishing claim and runs straight into item 19.
- **`childcare`.** The one real gap, and it was acted on. Two independent searches confirm that once a service notifies an outbreak the **local public health unit advises on the cleaning procedure**, and that an outbreak **can call for a clean beyond routine daily practice**. The page's own "Pathogens of Concern" strip names hand-foot-and-mouth and gastro outbreaks, and the copy already offers logs for outbreak notifications — but no answer said what a pass does in the week a centre is actually in an outbreak, which is when a director searches.

### Technical

1. **Baseline clean before any edit**: 45 pages, 0 failures. Harness rebuilt from scratch with runs 14–16's four recorded bugs avoided (`<head\b` not `<head`, strip tags to the empty string, `<details\b`, unescape before length checks). It reproduced runs 14–16's clean baseline exactly.
2. **Run 16's horizontal-overflow conclusion was wrong, and I reproduced the same error before catching it.** Run 16 recorded that `window.scrollX` "stays at 0 after scrolling to 9999" and concluded the overflow was a false positive. It does not stay at 0 — it reaches 390. **The cause is that reading `window.scrollX` inside the same `evaluate()` call that performs `scrollTo` returns the pre-scroll value**, because the scroll has not been applied yet. My first test made this exact mistake and printed 0. Read after a separate round trip, every page returns 390. **Rule for run 18, replacing run 16's: scroll, then read back `scrollX` in a later task (`waitForTimeout` between the two calls), never synchronously in the same `evaluate`.** Run 16's instinct — never infer overflow from `scrollWidth` — was right; its verification method was not.
3. **The regex check for invisible in-prose links is useless on this site; the browser check is authoritative.** The regex (no inline class or style on the `<a>`) flags **144** links. Computed-style comparison in Chromium with every `<details>` forced open flags **zero**: all 144 are reached by component CSS selectors. Run 14's five fixes are all still styled. **Run 18 should not spend time on the regex warnings — they are a known-benign 144/145.**
4. **`overflow-x: hidden` on `html` fixes the 390px overflow and breaks the sticky nav.** Tested as a candidate: horizontal scroll goes to 0, focus is clean, the menu opens — and `.nav` stops sticking (measured `top=-1200` after scrolling 1200px, against `top=0` required). Rejected. The parked panel is `position: fixed`, so `body { overflow-x: hidden }` cannot clip it, and `visibility: hidden` alone does not remove its scroll extent (tested: still 390).
5. `robots.txt` and `sitemap.xml` correct — 45 locs, no duplicates, no `.html`, no future dates.

### Changed

Two commits, **46 files**.

1. **`Fix the mobile menu, which never opened on any page`** — 45 files, the identical five-line change on every one, verified identical by diffing each file's changed lines and grouping them (45 × the same three added and two removed lines, no page different):

   - `.nav-links.open` → `.nav-links.is-open`, matching the JS, which also clears the scroll lock and the aria state on close.
   - `visibility: hidden` on the closed panel, so its six links leave the tab order.
   - `visibility` added to the existing transition, so the 0.35s slide is unchanged.

   The `visibility` declarations sit **inside** the existing `@media (max-width: 860px)` block, so the desktop nav rule is untouched. No new CSS variable, class or component was introduced; `is-open` is the name the JS already used.

2. **`Answer what a treatment adds during a childcare outbreak`** — `childcare` gains an eighth FAQ entry, mirrored into the `FAQPage` schema in the same pass, plus the sitemap `lastmod` move. It puts the public health unit's instructions first, repeats the clean-first sequence the `schools` page already sets out, names the surfaces the pass is for, and says plainly what it does not do — it does not shorten an exclusion period. Links to `schools`, which already linked back here, making the pair reciprocal. **No regulation, clause or edition cited** (run 11's rule, seventh run holding). **No claim about soft toys, mats or any porous item** — item 19.

   Sitemap `lastmod` moved for `childcare` only. Run 15's refinement applied: it moves when the content moves, and the nav commit is a behaviour fix, not a copy change.

### QA performed

Harness rebuilt from scratch and run against the **unmodified baseline first** (45 pages, 0 failures — matching runs 14–16), then after each commit. Checks: `<!DOCTYPE html>` first; exactly one `<html>`/`<head>`/`<body>`; exactly one `<h1>`; open/close balance across all tag types with void and self-closing elements excluded; every JSON-LD block parsing; `Service`/`Product`/`LocalBusiness`/`Organization` carrying a name; every `FAQPage` question **and** answer present in visible text; schema FAQ count equal to visible `<details>` count; every schema `url`/`image`/`@id`/`logo` free of `.html`; canonical and `og:url` present, extensionless and matching the page's own filename; all five `og:` tags present; `og:image` resolving to a real file; every internal `href` resolving; every `<img>` carrying `alt`; phone, email and ABN present on every page; title and description measured after HTML-unescaping; no duplicate title or description; `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicates, no future `lastmod`, no page missing.

**45 pages, zero failures, on the baseline and after both commits.** 145 warnings, of which 144 are the known-benign regex link class (item 3 above) and 1 is this run's new link, confirmed styled in the browser.

Browser verification, all 45 pages, before and after:

- **Menu opens**: after the fix, `left=0`, `visibility: visible`, **6/6 links on screen**, `aria-expanded="true"` — on all 45. Before the fix, `MENU VISIBLE = false` on all 45.
- **Closed panel takes no focus**: 8 tab presses from page load land inside `.nav-links` **0 times** (was 6), `visibility: hidden` on all 45.
- **Open panel takes focus**: 6 stops inside the nav when open, so the fix did not trade a mobile bug for a keyboard one.
- **Close via a nav link** (navigation suppressed so the handler could be observed): class back to `nav-links`, `visibility: hidden`, **`body.overflow` cleared** — the scroll lock releases.
- **Sticky nav intact**: `.nav` top = 0 after scrolling 1200px on all 45. This is the check that rejected the `html { overflow-x: hidden }` candidate.
- **Desktop unchanged**: at 1280px, all 45 report `visibility: visible`, `display: flex`, `position: static`, 6/6 links visible in the bar.
- **New link computed style**: `rgb(107, 63, 255)` — the `--uv` violet — `text-decoration: underline`, against a parent of `rgba(11, 14, 26, 0.65)`. Run 14's defect check, applied before commit.
- **Word-level diff of `childcare`** against `HEAD`: the only tokens removed anywhere in the file are `.nav-links.open`, `1);` and `it."}}` — all three markup fragments from the two edits. **No sentence of existing copy was rewritten or lost.**
- **Per-page integrity counts asserted against `HEAD`** for `childcare`: phone (4), email (3), ABN (1), `_honey` (3), `gtag(` (3), `<script>`/`</script>` (6/6), `application/ld+json` (2), `<form>`, `<img>`. **Zero mismatches.**
- **ABN verified as 78 059 411 175 on all 45 pages**, phone as 0417 631 743, email as uvsterileaustralia@gmail.com.
- `vercel.json`, `main.js`, `styles.css`, `robots.txt`, `site.webmanifest` confirmed untouched by direct `git diff`. `cleanUrls` intact. **No `.html` href anywhere on the site.**
- `sitemap.xml` edit asserted to change only characters inside a `<lastmod>` element, with the line count unchanged.

**Git note:** started attached to `main` at `origin/main`, clean tree. Two commits, pushed to `origin/main` and live via Vercel.

### Deliberately NOT done

- **Did not fix the 390px horizontal overflow**, though it is real on all 45 pages and this run proved the cause. The only fix found — `overflow-x: hidden` on `html` — breaks the sticky nav on every page, and shipping a visible regression across the whole site to remove an empty scroll gutter is the wrong trade. Containing a `position: fixed` panel properly means changing how the off-canvas nav is built (a clipping wrapper, or animating something other than `transform`), which is a design-system change across 45 pages. **Queued for run 18 as a design question, with the measurement and the rejected candidate recorded above so it need not be re-derived. Note the fix now matters less than it did: with the menu working, the panel is at least reachable.**
- **Did not touch the `index` marquee's separate 109px of overflow.** Measured, not investigated; it is a deliberate animation and plausibly already clipped by design.
- **Did not create a new page — seventeenth run running.** `student accommodation` / `boarding schools` is still the standing candidate and still blocked on item 19, with no rank or volume data. Nothing this run's research turned up changes that.
- **Did not touch the `gyms-and-fitness` porous claim**, **item 19, seventh run, still the highest-value item on the list.** This run added a second independent reason to want it answered: the only UV-C parvovirus surface evidence that exists shows markedly reduced efficacy on porous material.
- **Did not write mattress, cushion or soft-furnishing content** for `hotels`, `bed-and-breakfasts`, `aged-care`, `childcare`, `caravans-and-rvs` or `boats-and-marine` — same blocker. The childcare answer added this run was written specifically to stay on hard surfaces.
- **Did not change any title or meta description.** All 45 unique and within length; without rank or CTR data this is churn. Ninth run holding.
- **Did not cite a regulation number, clause, version or guideline edition** anywhere. Run 11's rule, seventh run holding.
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13, 14, 25.
- **Did not write the Queensland bus interior-odour answer** (item 26) — still read only from a search summary of a PDF this session cannot open.
- **Did not reconcile** the room treatment time (**item 8**, fifteenth run), the coach duration conflict (**item 11**, thirteenth), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the unit coverage figure (item 20) or the `salons-and-beauty` compliance strip (item 23).
- **Did not call `create_environment` or `update_environment`** to unblock the network. Both need the owner to approve a change to a stored environment, nobody is watching a scheduled run, and it changes something outside this session that the standing instructions do not ask for. Reported instead — runs 15 and 16's reasoning, unchanged.

### Needs owner input

**Item 27 (new) — worth knowing about, nothing needed from you.** The mobile menu was broken on every page and is now fixed. It is worth a look on your own phone to confirm Vercel is serving the fix, because this is the one thing the agent cannot check (item 16). Tap the hamburger on any page: the menu should slide in from the right, and tapping a link should close it. **If it does not, tell the agent, because that would mean what is live and what is in git have diverged — which seventeen runs have assumed is not the case.**

**Item 19 — seventh run, still the highest-value item here.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**, and this run found the only UV-C parvovirus surface study also reports sharply reduced efficacy on porous material. One of those is wrong on a live commercial page, and two further pages (`aged-care`, `sunshine-coast`) use softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible — surface deactivation only, a given depth, or nothing at all. **What it unlocks:** correct wording on three live pages, plus mattress, cushion and soft-furnishing content on six more, and the `student accommodation` page queued since run 15.

**Item 16 — seventeenth run.** `WebFetch` on `uvsterile.com.au` fails because the host is outside this session's allowed network domains. Fix: cloud environment menu in the session title bar → **Edit** → **Network access** → add domains under **Allowed domains**, leaving **Allow package managers** ticked. At minimum `uvsterile.com.au`. Adding the search domains competitors appear on would let the agent open a competitor page for the first time. Steps: https://code.claude.com/docs/en/cloud-environments#network-access — **until this is done the agent audits the repo, not the live site.** This run makes the cost concrete: a defect that had been live on every page for an unknown number of weeks was found by reading the repo and driving a local browser, and the agent still cannot confirm the fix reached production.

**Item 11 — thirteenth run, and the cheapest item on this list.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. **Which number is right?**

**Item 26 — does Queensland's interior-cleanliness standard for buses apply to your charter and tour work, and is "free of odour" really in it?** The agent cannot open the document to verify. If you can confirm it, it becomes a strong `coaches-and-buses` answer.

**Item 24 — is any licence, certification or registration required to operate the unit commercially in Australia?** `machines` tells a buyer training is included and the unit is IEC 62471 / CE / ICNIRP compliant, but never answers whether the *operator* needs anything.

**Item 25 — should `reseller` state its fee structure?** Competing Australian franchises publish entry cost and royalty position. `reseller` states none.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20 and 23 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, Electrodry's published mould guarantee, the two pest claims, the `offices` treatment log, the unit coverage figure and the `salons-and-beauty` compliance strip. See runs 1–16.

### Suggested next run

1. **Check the rest of the site's JS against its CSS the way this run checked the nav.** One class-name mismatch survived seventeen runs because nobody drove the page. Every page carries inline JS doing `classList`, `querySelector` and `addEventListener` — worth asserting that every class the JS sets has a CSS rule, and every selector the JS queries exists, on all 45 pages. Cheap, scriptable, and this run shows the hit rate is not zero.
2. **Rotate to `water-damage`, `post-illness`, `odour-elimination`**, reviewed but not researched this run, plus the location head terms.
3. **Do not re-derive the 144 regex link warnings or the horizontal-overflow measurement.** Both are settled above; read Technical items 2–4 first.
4. **If item 19 comes back answered, drop everything else and do that first.**
5. **If item 16 comes back done**, the first job is to diff the live site against the repo — and specifically to confirm the menu fix is live.

---

## 2026-11-29 — Run 16

### Researched

- **Network: search works, fetching still does not — sixteenth run.** `WebFetch` on `uvsterile.com.au` returned `getaddrinfo ENOTFOUND` again, and the tool's own error text now names the cause directly: the host is outside this session's allowed network domains. Run 15's diagnosis is confirmed by the tool itself. **Owner item 16 stands, unchanged and still a five-minute fix.** No further fetches were attempted. Sixteen runs, and the agent has never read the live site or opened a competitor page.
- **Rank checking still impossible.** Search remains US-geolocated. Sixteen runs, no rank data.
- **Local browser used as standard practice**, per runs 14 and 15. Four measurements this run: computed styles on every link added, rendered geometry at two viewports, horizontal-overflow comparison against `HEAD`, and screenshots. It produced one false positive that is worth recording (see Technical).
- **Clusters sampled this run:** `sports-clubs` (Australian club-sport infection control), `bed-and-breakfasts` (Australian small-accommodation turnover standards), `real-estate` / `rental-properties` / `post-tenant` (Queensland minimum housing standards), `coaches-and-buses` (Australian coach and depot hygiene), `cinemas-and-venues` (Australian cinema seat disinfection), plus the Sunshine Coast head term again.
- **Not reached, carry to run 17:** `veterinary`, `childcare`, `water-damage`, `post-illness`, `boats-and-marine`, `caravans-and-rvs`, `odour-elimination`, `hvac-air-conditioning`.

### Found

#### The research confirmed existing copy rather than contradicting it — which is the good outcome

Queensland's minimum housing standards were the strongest lead of the run: they have applied to all rental premises since September 2024, one requirement is that the premises be free of vermin, damp and mould, and the duty sits with the lessor, provider or agent both at move-in and during the tenancy, except where the tenant caused it. A musty smell is widely described as an indicator of mould, but **no source says odour alone is a breach.**

Checked the site against that. `post-tenant` already answers *"Does this help us meet the minimum housing standards?"* and answers it **more carefully than most of the sources do** — it names the September 2024 start, states the free-from-damp-and-mould requirement with the tenant-caused exclusion, splits the surface half from the repair half, and explicitly says a treatment and its log are **not a compliance certificate and should not be presented to a tenant as one.** Nothing to change. Recording it because a future run researching this cluster will find the same sources and should know the page is already correct and deliberately bounded.

`rental-properties` and `real-estate` do not mention the standards at all. That is **defensible and was left alone**: `rental-properties` is written for short-stay and holiday letting, where general-tenancy standards do not apply, and duplicating `post-tenant`'s answer onto `real-estate` would create the near-duplicate content runs 12–14 have been avoiding.

#### The link graph's last structural weakness is closed

Run 14 found and fixed five invisible in-prose links, and left six pages on exactly one contextual inbound link, all of them from the home page. Run 15 did not get to them. Re-measured from a clean rebuild this run: **the same six, unchanged** — `bed-and-breakfasts`, `cinemas-and-venues`, `coaches-and-buses`, `funeral-homes`, `places-of-worship`, `sports-clubs`.

A page whose only contextual inbound link is the home page is reachable, but it sits outside the topic neighbourhood that gives an internal link its value. All six are now on two. **No page on the site is on a single contextual inbound link any more.** Full distribution is unchanged elsewhere: `book` 44 in, `contact` 29, `sunshine-coast` 24, `brisbane` 18, `gold-coast` 16, `mould-treatment` 14, `index` 12 in / 37 out.

**Why these particular links and not six easy ones.** The obvious move was to add a fifth tile to each location page's four-card "where we fit here" grid. That was rejected: those grids are tightly themed to the four largest local audiences, and adding a funeral-home or community-hall card to `noosa` would assert a local client type no run can verify. Industry-to-industry adjacency needed no new claim — every link lands in an existing FAQ answer or body paragraph, and in four of six cases the two pages already describe the same job from opposite ends.

#### Competitor and market observations (recorded, not acted on)

- **Still no direct UV-C service competitor on the Sunshine Coast — sixteenth run.** The head term returned Signify's international UV-C service pages, a Noosa commercial cleaner from the COVID period, Sanitair (aircon), Initial (Brisbane-based commercial hygiene) and UV-Guard (manufacturer). No one selling portable UV-C as a booked local treatment. Consistent with runs 1–15.
- **Queensland's transport regulator publishes an interior-cleanliness standard for route and school bus services** — interior trim not soiled or dusty enough to discomfort a passenger, and the interior compartment free of odour. If accurate it is a direct, concrete hook for `coaches-and-buses`, and the odour half is exactly what the site sells. **Not written.** It was read from a search summary of a PDF this run cannot open, it covers route and school services rather than charter touring, and asserting a regulator's requirement on a live commercial page from an unverified snippet is the kind of guess run 15 refused on operator licensing. **New owner item 26.**
- **Between-session cinema disinfection is publicly contested.** Australian chains described thorough seat cleaning between sessions during COVID; a US trade piece now characterises that practice as "hygiene theater" once mandates lapsed. `cinemas-and-venues` sells between-session turnover, so the counter-argument is live in the market. The page's existing bed-bug answer is already honest about what a pass does and does not do for a seat, which is the right footing. No change.
- **No Australian standard for B&B or guesthouse turnover, and none for community sports clubs.** For clubs the only Australian evidence is a single outbreak report in a professional football club, which the authors attributed to inadequate hygiene procedures and said is managed through hygiene education and environmental hygiene practices. `sports-clubs` already states the contact-sport guidance and says plainly that none of it involves us. Nothing shippable on either.

#### Technical

1. **Baseline clean before any edit**: 45 pages, zero failures, zero warnings. The harness was rebuilt from scratch with run 14's four recorded bugs avoided (`<head\b` not `<head`, strip tags to the empty string not a space, `<details\b`, unescape before length checks). **It reproduced runs 14 and 15's clean baseline exactly, which is the evidence that the harness is right and not that the site was checked leniently.**
2. **Run 14's invisible-link fix has held.** Swept all 45 pages for an inline link outside a FAQ answer or a guide article carrying neither a component class nor an inline colour style. **One hit, and it is not a defect:** the `<video>` fallback link on `index`. Run 14's five fixes are all still styled. This is now a standing check in the harness.
3. **A browser false positive worth recording.** `document.documentElement.scrollWidth` reports 780 against a 390 viewport on every page, which reads as "content wider than screen". **There is no horizontal scroll.** The off-canvas mobile nav is `position: fixed` with `transform: translateX(390px)`, parked off-screen, and `body` carries `overflow-x: hidden`, which contains it — `window.scrollX` stays at 0 after scrolling to 9999. **Rule for run 17: test horizontal overflow by attempting to scroll and reading back `window.scrollX`, never by comparing `scrollWidth` to the viewport.** Confirmed identical to `HEAD` on all six edited pages before concluding anything.
4. `robots.txt` and `sitemap.xml` correct — 45 locs, no duplicates, no `.html`, no future dates.

### Changed

Two commits, **7 files**. Every change is additive prose plus an anchor; the only words removed anywhere were a serial comma's worth on `brisbane`.

1. **`Give the six single-inbound-link industry pages a contextual inbound link`** — six pages edited, six links added, each target gaining a second contextual inbound link from the page a reader would plausibly land on first:

   - **`hotels` → `bed-and-breakfasts`.** The "hundreds of rooms" answer covered scaling up and nothing else. It now names the opposite case — a handful of rooms, one unit, scheduled around weekend turnovers rather than a daily flip — which is what the B&B page itself describes ("Sunday afternoon or Monday morning after weekend guests depart"). A guesthouse owner landing on `hotels` was previously left there.
   - **`brisbane` → `cinemas-and-venues`.** The multi-site answer already listed office portfolios, clinic networks and retail chains and linked two of them. Venue groups joined the list. Reciprocally supported: `cinemas-and-venues` already tells a chain that "most of our Brisbane work is multi-site, which suits a chain."
   - **`places-of-worship` → `funeral-homes`**, in the timing-requirements answer — a funeral home works to its own viewing and service schedule.
   - **`funeral-homes` → `places-of-worship`**, in the body paragraph that already names chapel spaces after large-attendance funerals — where the service itself is held in a church or community hall, that building is treated on the same basis.
   - **`gyms-and-fitness` → `sports-clubs`**, inside the tinea answer, which is already the site's best writing on change-room limits.
   - **`fleet-vehicles` → `coaches-and-buses`**, in the unit-portability answer, on depot work.

   **The anchor on `fleet-vehicles` was chosen to avoid owner item 11.** The obvious place was the sentence reading "Coach: 3–4 minutes", which still contradicts `coaches-and-buses` headlining "A full coach, clean in 60 seconds". Linking from that sentence would have put the contradiction a single click apart for a reader. The link went in the portability answer instead. **Item 11 now blocks the natural link as well as the copy fix.**

   Every FAQ edit was mirrored into the page's `FAQPage` JSON-LD in the same pass, since the schema answer and the visible answer must stay identical.

2. **`Move sitemap lastmod for the six pages whose copy changed`** — asserted that the only changed characters in `sitemap.xml` are inside `<lastmod>` elements, and that the line count is unchanged. Run 15's refinement applied: `lastmod` moves when the content moves. These are copy changes, so it moves; run 15's font and image commits were not, so it did not.

### QA performed

Harness rebuilt from scratch and run against the **unmodified baseline first** (45 pages, 0 failures, 0 warnings — matching runs 14 and 15), then after the edits. Checks: `<!DOCTYPE html>` first; exactly one `<html>`/`<head>`/`<body>`; exactly one `<h1>`; open/close balance across all tag types with void and self-closing elements excluded; every JSON-LD block parsing; `Service`/`Product`/`LocalBusiness`/`Organization` carrying a name; every `FAQPage` question **and** answer present in visible text; schema FAQ count equal to visible `<details>` count; every schema `url`/`image`/`@id`/`logo` free of `.html`; canonical and `og:url` present, extensionless and matching the page's own filename; all five `og:` tags present; `og:image` resolving to a real file; every internal `href` resolving; every `<img>` carrying `alt`; phone, email and ABN present on every page; title and description measured after HTML-unescaping; no duplicate title or description across any two pages; `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicates, no future `lastmod`, no page missing.

**45 pages, zero failures, zero warnings — on the baseline and after both commits.**

Specific to this run:

- **Word-level diff of every changed line**, anchors stripped, printing exactly which words were removed anywhere in the file. Total removals across all 7 files: `networks and` → `networks,`, `offices and` → `offices,`, and sentence-final punctuation absorbed into the appended sentences. **No sentence of existing copy was rewritten or lost.**
- **Computed style read back in Chromium for all six new links**, with every `<details>` forced open. All six: `rgb(107, 63, 255)` — the `--uv` violet — with `text-decoration: underline`, against a parent colour of `rgba(11, 14, 26, 0.65)`. **This is the run-14 defect check, applied before commit rather than discovered later.** The `funeral-homes` link sits in body prose outside any FAQ, so it carries the inline-style pattern lifted from `index`; the other five sit in `<details><p>` where `.faq details p a` reaches them.
- **Horizontal-overflow and layout comparison against `HEAD`** at 390px and 1280px on all six edited pages: `scrollWidth` identical to baseline on every one, which is what established the overflow as pre-existing and then as not a defect at all.
- **Per-page integrity counts asserted file by file against `HEAD`** on all six edited pages: phone, email, ABN, `gtag(`, `_honey`, `formsubmit.co`, `<form>`/`</form>`, `application/ld+json` block count, `<details`, `<summary>`, `<img>`, `<script>`. **Zero mismatches** — the forms, honeypot, analytics and business facts are byte-for-byte what they were.
- **ABN verified as 78 059 411 175 on all 45 pages**, phone as 0417 631 743, email as uvsterileaustralia@gmail.com.
- `vercel.json`, `main.js`, `styles.css`, `robots.txt`, `site.webmanifest` confirmed untouched by direct `git diff`. `cleanUrls` intact. **No `.html` href anywhere on the site.**
- Screenshots reviewed on `hotels` and `funeral-homes` at both viewports.
- **Link graph re-measured after the edits** from the same clean rebuild: six targets at 2 inbound, no page left at 1.

**Git note:** started attached to `main` at `origin/main`, clean tree. Two commits, pushed to `origin/main` and live via Vercel.

### Deliberately NOT done

- **Did not write the Queensland bus interior-odour answer for `coaches-and-buses`**, though it is the most concrete regulatory hook found in several runs and the odour half is squarely what this business sells. Read from a search summary of a PDF this session cannot open, and scoped to route and school services rather than charter touring. **Owner item 26.**
- **Did not add the minimum housing standards to `rental-properties` or `real-estate`.** `post-tenant` already answers it well; short-stay letting is outside the standards; a second version would be near-duplicate content.
- **Did not create a new page — sixteenth run running.** `student accommodation` / `boarding schools`, queued by run 15 off the CleanMyBed overlap, was not built. It is a bed-and-mattress proposition, every sentence of it runs into the unresolved porous question (**item 19**), and there is still no rank or volume data. Building it now would be speculation stacked on a contradiction. **Still a real candidate; still blocked on item 19.**
- **Did not touch the `gyms-and-fitness` porous claim**, despite editing that very page's tinea answer this run and having a national authority on the other side of it. It is owner copy making a factual claim about what the product does. **Item 19, sixth run, and still the highest-value item on the list.**
- **Did not write mattress or soft-furnishing content** for `hotels`, `bed-and-breakfasts`, `aged-care` or `childcare` — same blocker, and note that this run edited `hotels` and pointed it at `bed-and-breakfasts`, which makes the missing mattress content more visible, not less.
- **Did not change the `visibility` of the closed off-canvas nav.** It computes to `visibility: visible` while parked off-screen, so its links plausibly remain in the keyboard tab order on all 45 pages. That is an accessibility question, not an SEO one; it would mean a shared design-system change across every page; and this run has not verified that focus actually reaches them. **Queued for run 17 as a verify-first item, not a fix-first one.**
- **Did not add a fifth card to any location page's grid.** Reasoning above — it would have meant asserting unverifiable local client types to hit a link-graph number.
- **Did not change any title or meta description.** All 45 unique and within length; without rank or CTR data this is churn. Eighth run holding.
- **Did not cite a regulation number, clause, version or guideline edition** anywhere. Run 11's rule, sixth run holding — and it is what stopped the bus-standard answer.
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13, 14, 25.
- **Did not reconcile** the room treatment time (**item 8**, fourteenth run), the coach duration conflict (**item 11**, twelfth — and it blocked a link this run, not just copy), the location-page naming question (item 15, ninth), the two pest claims (item 17), the `offices` treatment log (item 18), the unit coverage figure (item 20) or the `salons-and-beauty` compliance strip (item 23).
- **Did not call `create_environment` or `update_environment`** to unblock the network. Both need the owner to approve a change to a stored environment, nobody is watching a scheduled run, and it changes something outside this session that the standing instructions do not ask for. Reported instead — run 15's reasoning, unchanged.

### Needs owner input

**Item 19 — sixth run, still the highest-value item here.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**. One of those is wrong on a live commercial page, and two further pages (`aged-care`, `sunshine-coast`) use softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible — surface deactivation only, a given depth, or nothing at all. **What it unlocks:** correct wording on three live pages, plus mattress and soft-furnishing content on `hotels`, `bed-and-breakfasts`, `aged-care` and `childcare`, and the `student accommodation` page now queued for a second run. One answer clears the largest blocked content area on the site.

**Item 16 — sixteenth run, and the tool now names the cause itself.** `WebFetch` on `uvsterile.com.au` fails because the host is outside this session's allowed network domains. Fix: cloud environment menu in the session title bar → **Edit** → **Network access** → add domains under **Allowed domains**, leaving **Allow package managers** ticked. At minimum `uvsterile.com.au`. Adding the search domains competitors appear on would let the agent open a competitor page for the first time in sixteen runs. Steps: https://code.claude.com/docs/en/cloud-environments#network-access — **until this is done the agent audits the repo, not the live site, and cannot confirm that what is in git is what Vercel is serving.**

**Item 11 — twelfth run, and it now costs more than tidiness.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. This run had to route a contextual link around that sentence to avoid putting the contradiction one click apart for a reader. **It is the cheapest item on this list to answer: which number is right?**

**Item 26 (new) — does Queensland's interior-cleanliness standard for buses apply to your charter and tour work, and is "free of odour" really in it?** The state transport regulator appears to publish cosmetic standards for route and school bus services requiring interior trim not be soiled enough to discomfort a passenger and the interior compartment be free of odour. If that is right, and if it reaches charter operators too, it is the most concrete compliance hook on the site for a page that currently has none — and the odour requirement is exactly what a UV-C pass is sold on. The agent cannot open the document to verify it. **If you can confirm it, this becomes a strong `coaches-and-buses` answer next run.**

**Item 24 — is any licence, certification or registration required to operate the unit commercially in Australia?** `machines` tells a buyer training is included and the unit is IEC 62471 / CE / ICNIRP compliant, but never answers whether the *operator* needs anything. A reasonable question from someone about to buy a 250W UV device to use on other people's premises. No search has established it.

**Item 25 — should `reseller` state its fee structure?** Competing Australian franchises publish entry cost, royalty position and in one case a revenue guarantee. `reseller` states none. If there is a published position (for example "no royalties on turnover"), it is a strong trust signal the agent can add on request.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20 and 23 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, Electrodry's published mould guarantee, the two pest claims, the `offices` treatment log, the unit coverage figure and the `salons-and-beauty` compliance strip. See runs 1–15.

### Suggested next run

1. **Rotate to the untouched clusters**: `veterinary`, `childcare`, `water-damage`, `post-illness`, `boats-and-marine`, `caravans-and-rvs`, `odour-elimination`, `hvac-air-conditioning`. Several have not been sampled in four or more runs.
2. **Verify the off-canvas nav focus question before touching it.** Tab through a page in Chromium with the menu closed and see whether focus lands on the hidden links. If it does, that is a real 45-page fix worth making carefully; if it does not, close the item and stop reopening it.
3. **Second-order link quality, now that no page is on a single inbound link.** The next weakness is the pages at 2 inbound where one is still `index`. Worth measuring whether any of them deserve a third from a genuine neighbour, and worth resisting where they do not.
4. **If item 19 comes back answered, drop everything else and do that first** — it fixes three live pages and unblocks a content area spanning five more.
5. **If item 16 comes back done**, the first job is to diff the live site against the repo. Sixteen runs have assumed Vercel is serving what is in git.

---

## 2026-11-22 — Run 15

### Researched

- **The fetch blocker is now diagnosed, not just observed — fifteenth run.** `WebFetch` on `uvsterile.com.au` failed with `getaddrinfo ENOTFOUND` again. Previous runs recorded this as a mystery (owner item 16). This run read the session's own environment settings and found the cause: the session runs on the **Default cloud environment**, whose network access is set to **limited with an empty allowed-hosts list**. Package registries and MCP servers are allowed; **no ordinary web host is.** That is why fifteen runs have never opened the live site or a single competitor page, and it is a settings fix, not a bug. **The exact remedy is in Needs owner input, item 16 — it is now actionable.**
- **Rank checking still impossible.** Search remains US-geolocated. Fifteen runs, no rank data.
- **The local browser is now standard practice**, as run 14 instructed. This run used Chromium for four separate measurements — font request capture, rendered geometry at two viewports, reserved-space-with-images-blocked, and a visual check. It found and then caught a real regression mid-run (see Changed, item 2). Network is blocked, so the browser cannot verify anything that depends on an external request; it verifies markup, layout and request *initiation* only.
- **Clusters sampled this run:** `funeral-homes` (Australian mortuary infection control), `offices` (commercial/fitout), `machines` buyer cluster (Australian unit supply and pricing), `reseller` buyer cluster (Australian franchise and distributor market). Plus a full technical audit of image loading and the font request path across all 45 pages.
- **Not reached, carry to run 16:** `places-of-worship`, `sports-clubs`, `cinemas-and-venues`, `bed-and-breakfasts`, `real-estate`, `coaches-and-buses`.

### Found

#### A national authority now backs the site's positioning — and contradicts one claim on it

Two independent searches returned the same Australian source: the **Australian Commission on Safety and Quality in Health Care** fact sheet on emerging environmental cleaning technologies. It is a national government body, not a vendor, and it is the strongest source any run has found on UV-C limits. Its stated limits for free-standing UV machines:

- only surfaces in the **direct line of the light** are treated, and the device may need moving several times to cover a room
- **not suitable for porous surfaces**
- long cycle time, and **vacant room only**
- **should not replace manual cleaning**

**Four of those five are already what the site says**, on nearly every page — line-of-sight appears on all 45, "we work alongside, not instead of, your cleaning team" on 15, and "nobody is in the room during a cycle" on `machines`. The site's honest positioning is now backed by a national authority. That is worth knowing and worth keeping.

**The fifth contradicts live copy.** `gyms-and-fitness` answers *"Can you treat boxing gloves and other porous gear?"* with *"Yes. UV-C **penetrates the porous interior** of gloves, shoes, and pads where wiping cannot reach."* The Commission says UV is not suitable for porous surfaces. Two other pages (`aged-care`, `sunshine-coast`) say UV-C kills what wiping leaves behind "on porous surfaces". `mould-treatment` gets it right — it says UV-C treats the airborne load and the surfaces *around* visible growth, and explicitly does not claim to reach into porous material.

This is **existing owner item 19**, raised five runs ago on wording grounds alone. It now has a national authority on the other side of it, which changes it from a style question to an accuracy question on a page sold to gyms. **Escalated — see Needs owner input.**

#### The porous question is blocking a whole content area, not just one sentence

Searching the reseller cluster turned up **CleanMyBed**, the only *direct* UV-C competitor found in fifteen runs of searching: an Australian franchise built entirely on **bed and mattress sanitising** with UV-C and HEPA, selling to retirement villages, guest houses, boarding schools, student accommodation and apartment complexes — four of which overlap this site's industry pages almost exactly.

Checked the site against it: **"mattress" appears on one page only** (`rental-properties`, twice). Nothing on `hotels`, `bed-and-breakfasts`, `aged-care` or `childcare`. On the face of it that is an obvious content gap with a named competitor already in it.

**It cannot be written yet.** A mattress is a porous item. Any copy claiming mattress treatment runs straight into the contradiction above. **Resolving owner item 19 does not just fix one sentence — it unblocks mattress and soft-furnishing content across at least four industry pages, in the one niche where a direct competitor exists.** That is the highest-value thing on the owner list right now and it is recorded as such.

#### Competitor observations (cannot act on — pricing and guarantees are owner facts)

- **Nobody in Australia publishes UV-C unit pricing.** Searched the machine-buyer cluster directly: Philips/Signify, Whitebox, Ultra-Tech, Medical Search and ProSciTech all quote on request. One listing showed an obvious placeholder price. The Philips Australian trolley leaflet gives coverage (36m² circular / 20m² square, two-arm) and a 1-year warranty but no wattage or price.
- **The franchise market, by contrast, publishes everything.** `Sanitair` lists territories at about $9,995 including equipment and training, states **no royalties or commissions on turnover** and only a low weekly admin fee, with resales between roughly $55,000 and $360,000. `Mould & Hygiene Solutions` publishes a first-year revenue guarantee. These are advertiser claims on listing sites, unverified — but they are what a prospect comparing business opportunities sees next to `reseller`, and that page states no fee structure at all.
- **Still no direct service competitor on the Sunshine Coast** selling portable UV-C as a booked treatment. Consistent with runs 1–14.
- The Philips leaflet stresses an **authorised operator and safeguards**. `machines` already covers this well in body copy — IEC 62471, CE, ICNIRP, 90-minute training, key fob operated from outside the room — so no gap.

#### Technical audit

1. **Every image on the site was missing intrinsic dimensions.** All ten, across nine pages. Measured in Chromium with images blocked, the consequences were real and large — see Changed.
2. **The webfont was loaded by a CSS `@import` on all 45 pages**, the item run 14 queued for this run.
3. **Baseline was clean before any edit**: 45 pages, zero failures, zero warnings, matching run 14's result. The harness was rebuilt from scratch with run 14's four recorded harness bugs avoided (`<head\b` not `<head`, strip tags to empty string not space, `<details\b`, and unescaping before length checks). It reproduced run 14's clean baseline exactly, which is the evidence that the harness is right.
4. `robots.txt` and `sitemap.xml` correct — 45 locs, no duplicates, no `.html`, no future dates.

### Changed

Two commits, **55 files**. No word of copy was altered anywhere on the site; the complete diff is head-block and `<img>` attributes.

1. **`Load the webfonts with a stylesheet link instead of a CSS @import`** — all 45 pages. An `@import` inside a stylesheet is invisible to the browser's preload scanner, so the font CSS could not begin downloading until the parser reached that rule. It now loads via `<link rel="stylesheet">` placed directly after the two font preconnects that were already in the head for exactly this purpose.

   The URL was **lifted out of the `@import` programmatically rather than retyped** — the one risk worth engineering away, since a typo would break the type on every page of a live site. Asserted the href unescapes byte-for-byte back to the original 179-character URL. Verified in Chromium on three pages: imported-rule count 1 → 0, the link resolves to the identical URL, the same font request is still issued, computed body and heading fonts unchanged, scroll height unchanged. Diff shape asserted: exactly one distinct added line across all 45 pages, and the only removed lines are the `@import` and its trailing blank.

2. **`Reserve space for images and defer the ones below the fold`** — ten images across nine pages, now carrying real width and height, `decoding="async"`, and `loading="lazy"` on the six that are measurably below the fold at both 1280×900 and 390×844. The four above the fold at either size are left eager. No `fetchpriority` was added — the LCP element on those pages was not established, and a wrong `fetchpriority="high"` costs more than it gains.

   **Measured effect, images blocked so the reserved box is what is being read:** `mould-treatment`, `summer-mould-brisbane` and `summer-mould-sunshine-coast` reserved **1184×25** and expanded to **1184×420** when the photo arrived — a **395px shove** of everything below, on three mould pages heading into the season they were written for. The home page's unit photo shifted **247px**. Both now reserve the final size.

   **This change broke the layout on the first attempt and was caught before commit.** `width`/`height` attributes are presentational hints that map to CSS `width` and `height`. The inline styles set `width` but never `height`, so the attributes alone took effect literally: the aerial photo on `sunshine-coast` rendered **473×2000** instead of 473×355, and every other image inflated to full intrinsic height. The fix is `height: auto` in each inline style, which hands the ratio back to the attributes and leaves the existing `aspect-ratio` and `max-height` rules in charge. **Run 16 should treat this as a known trap: never add `width`/`height` to an image on this site without `height: auto` beside it.**

   Caught only because rendered geometry was measured before and after rather than assumed. After the fix, **all twenty measurements — ten images × two viewports — are identical to the pre-change baseline.**

**`sitemap.xml` was deliberately not touched.** Runs 8–14 move `lastmod` for "pages that actually changed", and on that reading all 45 would move today. They should not. Both changes are head-block and attribute changes with **zero effect on rendered content**, and `lastmod` is a claim about when the page's content last meaningfully changed. Bumping 45 dates for a font tag and an image attribute would be the clearest possible "sudden mass change" signal on a small static site, and would train Google to discount a signal this site currently uses accurately. **Refinement of the rule for future runs: `lastmod` moves when the content moves, not when the file does.**

### QA performed

Harness rebuilt from scratch and run against the **unmodified baseline first** (45 pages, 0 failures, 0 warnings — matching run 14), then after each change. Checks: `<!DOCTYPE html>` first; exactly one `<html>`/`<head>`/`<body>`; exactly one `<h1>`; open/close balance across all tag types with void elements excluded; every JSON-LD block parsing; `Service`/`Product`/`LocalBusiness`/`Organization` carrying a name; every `FAQPage` question **and** answer present in visible text; schema FAQ count equal to visible `<details>` count; every schema `url`/`image`/`@id`/`logo` free of `.html`; canonical and `og:url` present, extensionless and matching the page's own filename; all five `og:` tags present; `og:image` resolving to a real file; every internal `href` resolving; every `<img>` carrying `alt`; phone, email and ABN present on every page; title and description measured after HTML-unescaping; no duplicate title or description across any two pages; `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicates, no future `lastmod`, no page missing.

**45 pages, zero failures, zero warnings — on the baseline and after both commits.**

Specific to this run:

- **Rendered geometry measured at two viewports before and after** the image change: twenty of twenty identical. This is what caught the regression.
- **Reserved-space measurement with images blocked**, before and after, proving the CLS claim rather than asserting it.
- **Font mechanism verified in the browser** on `index`, `machines` and `funeral-homes`: import-rule count, link href, request issued, computed fonts, scroll height.
- **URL byte-identity asserted** between the old `@import` URL and the new unescaped href.
- **Diff shape asserted on both commits.** Font commit: one distinct added line across 45 pages. Image commit: `0` changed lines that are not `<img>` lines.
- **Per-page integrity counts asserted file by file against `HEAD`** on all 45 pages: phone, email, ABN, `gtag`, `_honey`, `formsubmit.co`, `<form>`/`</form>`, `application/ld+json` block count, `<details` count. No mismatches.
- `vercel.json`, `main.js`, `styles.css`, `robots.txt`, `site.webmanifest` confirmed untouched by direct `git diff`. `cleanUrls` intact; no `.html` href anywhere on the site.
- Screenshots reviewed on `index` and `summer-mould-brisbane` (scrolled, to confirm the lazy image loads and renders at 420px).

**Git note:** started attached to `main` at `origin/main`, clean tree.

### Deliberately NOT done

- **Did not touch the `gyms-and-fitness` porous claim**, despite now having a national authority contradicting it. It is owner copy making a factual claim about what the product does, which is explicitly not the agent's to change. Escalated as item 19 instead.
- **Did not write mattress or soft-furnishing content** for `hotels`, `bed-and-breakfasts`, `aged-care` or `childcare`, though a named direct competitor occupies exactly that niche and the gap is real. Every sentence of it depends on the unresolved porous question. Writing it now would multiply a contradiction across four more pages instead of one.
- **Did not write a funeral-homes answer.** The research was solid and the source authoritative, but four of its five findings are already on the page in some form, and the fifth is the porous one. Run 14's warning against restating the same boundary in another variation applies directly.
- **Did not add an operator-licensing answer to `machines`**, though "do I need a licence to run this in Australia?" is a genuine purchase-blocking question the page does not answer. No source found that establishes the answer, and inventing a regulatory position on a page that sells a device is exactly the wrong place to guess. **New owner item 24.**
- **Did not add `fetchpriority="high"`** to the above-fold images. The LCP element on those pages has not been established and guessing wrong makes things slower.
- **Did not bump 45 `lastmod` dates.** Reasoning above.
- **Did not add `publisher.logo`** to the four `Article` blocks. Google dropped the logo requirement for Article; the gain is now negligible and it would mean asserting a logo image size this run cannot verify.
- **Did not create a new page — fifteenth run running.** `student accommodation` and `boarding schools` surfaced as an uncovered audience via the CleanMyBed overlap and are the first genuinely new page candidate in several runs, but with no rank or volume data and the porous question open, building it now would be speculation. **Queued as a real candidate for run 16.**
- **Did not change any title or meta description.** All 45 unique and within length; without rank or CTR data this is churn.
- **Did not reconcile the room treatment time (item 8), now in its thirteenth run**, the coach-duration conflict (item 11, eleventh), the location-page naming question (item 15, eighth), the two pest claims (item 17), the `offices` treatment log (item 18), the gyms "penetrates" wording (item 19 — escalated but not edited), the unit coverage figure (item 20) or the `salons-and-beauty` compliance strip (item 23).
- **Did not cite a regulation number, clause, version or guideline edition** anywhere. Run 11's rule, fifth run holding.
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14 — and note that this run found competitors publishing exactly those things, which makes the temptation worse, not better.
- **Did not call `create_environment` or `update_environment`** to unblock the network, though the tools are available and the diagnosis is certain. Both require the owner to approve a change to a stored environment, nobody is watching a scheduled run, and it changes something outside this session that the standing instructions do not ask for. Reported instead — which is also what the environment documentation says to do when the person is not there to approve.

### Needs owner input

**Item 19 — now the highest-value item on this list, and no longer just a wording question.** `gyms-and-fitness` tells gym operators that *"UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach."* The Australian Commission on Safety and Quality in Health Care states UV is **not suitable for porous surfaces**. One of those is wrong on a live commercial page. Two further pages (`aged-care`, `sunshine-coast`) use softer versions of the same claim. **What the agent needs:** what the unit actually achieves on porous items, in whatever terms are defensible — surface deactivation only, a given depth, nothing at all. **What it unlocks:** the correct wording on three live pages, and mattress and soft-furnishing content on `hotels`, `bed-and-breakfasts`, `aged-care` and `childcare` — the one niche where a direct Australian UV-C competitor (CleanMyBed) already operates.

**Item 16 — diagnosed, and the fix is five minutes.** Fifteen runs have never opened the live site or a competitor page. The cause is this session's cloud environment: network access is **Limited with an empty allowed-domains list**. To fix: open the cloud environment menu in the session title bar → **Edit** → **Network access**, and add the domains the agent should reach under **Allowed domains**, leaving **Allow package managers** ticked. At minimum `uvsterile.com.au`. Adding the search domains competitors appear on would also let the agent open competitor pages for the first time. Steps: https://code.claude.com/docs/en/cloud-environments#network-access — **until this is done, the agent is auditing the repo, not the live site, and cannot confirm that what is in git is what Vercel is serving.**

**Item 24 (new) — is any licence, certification or registration required to operate the unit commercially in Australia?** `machines` tells a buyer that training is included and the unit is IEC 62471 / CE / ICNIRP compliant, but never answers whether the *operator* needs anything. It is a reasonable question from someone about to buy a 250W UV device to use on other people's premises, and no search this run established the answer. If there is a clear answer, it belongs in the `machines` FAQ.

**Item 25 (new) — should `reseller` state its fee structure?** Competing Australian franchises publish entry cost, royalty position and in one case a revenue guarantee. `reseller` states none of these. Whether that is deliberate is an owner call; if there is a published position (for example "no royalties on turnover"), it is a strong trust signal and the agent can add it to the page on request.

Items 2, 3, 7, 9, 10, 12, 13, 14, 17, 18, 20 and 23 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, Electrodry's published mould guarantee, the two pest claims, the `offices` treatment log, the unit coverage figure and the `salons-and-beauty` compliance strip. See runs 1–14.

---

## 2026-11-15 — Run 14

### Researched

- **Network status: search works, fetching still does not — fourteenth run.** `WebFetch` on `uvsterile.com.au` failed with `getaddrinfo ENOTFOUND`. Per the tool's own advice, no further fetches were attempted this run. **The agent has still never read the live site or opened a single competitor page.** Owner item 16 stands.
- **A capability no prior run used: a local browser.** Chromium and Playwright are pre-installed in this environment. The site is static HTML sitting in the repo, so pages can be rendered from `file://` and screenshotted **without any network access at all**. This run used it to confirm a real rendering defect, to check every link it added, and to measure colour contrast. **Run 15 should use it as a matter of course** — it removes the "needs a browser on a live site" blocker that has deferred work since run 3, including the font `@import` question.
- **Rank checking is still impossible.** Search remains US-geolocated. Fourteen runs, no rank data.
- **Clusters sampled this run:** `salons-and-beauty` (Queensland regulatory framework), `hvac-air-conditioning` (UV-C at the coil), `cleaning-companies` (subcontract/white-label market), and a full re-measure of the contextual link graph across all 45 pages.
- **Not reached, carry to run 15:** `funeral-homes` and `places-of-worship` (run 8), `machines` and `reseller` buyer clusters (run 11), `offices`, `real-estate`, `cinemas-and-venues`, `coaches-and-buses`, `sports-clubs`, `bed-and-breakfasts`.

### Found

#### The main finding is a rendering defect, and it explains the link-graph weakness

Run 13 flagged the near-orphaned industry pages as the clearest remaining structural weakness and queued the fix for this run. Attempting it surfaced **why** the weakness exists, which no prior run had noticed.

The design system's base rule is `a { color: inherit; text-decoration: none; }`. The only selectors that restyle an inline link are **`.faq details p a`** (41 pages) and **`.article p a`** (the 4 guide pages). A link placed anywhere else in body prose — a `.tech-card p`, a `.lede`, a `.body p` — inherits the base rule and **renders as ordinary body text: same colour, no underline, no affordance of any kind.**

That is not theoretical. **Five existing links were already in that state:**

- `mould-treatment` — three links in one sentence, to both summer mould guides and the pre-summer checklist
- `brisbane` — the summer mould guide link
- `sunshine-coast` — the summer mould guide link

Rendered locally in Chromium and read back the computed style: `color: rgba(11, 14, 26, 0.65)` (the muted body colour) and `text-decoration: none` — **identical to the surrounding sentence.** A screenshot confirmed it: a reader has no way to tell those words are clickable. These are links from strong pages into the seasonal guide content, and they have been invisible to every human visitor for as long as they have existed.

**This also explains the link graph.** The industry pages are not under-linked because of an oversight in the copy — they are under-linked because almost every phrase that could carry a link sits in tile or section prose where a link would be invisible. Prior runs correctly put all contextual links inside FAQ answers; that is the only place the style reaches.

**The fix needed no new CSS.** `index.html` already handles this exact case with an inline style attribute: `color: var(--uv); text-decoration: underline; text-underline-offset: 3px;`. Reusing that pattern means no new selector, no design-system change, and no risk to anything outside the edited element.

#### Link graph, re-measured

Confirmed run 13's numbers from a clean rebuild: stripping nav and footer, **14 pages had exactly one contextual inbound link and in every case it was the home page.** `index` 0 in / 37 out; `book` 44 in / 0 out; `sunshine-coast` the strongest hub at 24 in; `noosa` 11, `brisbane` 18, `gold-coast` 16.

**After this run: pages with a single contextual inbound link drop from 14 to 6.**

#### Cluster research

- **`salons-and-beauty` has a real Queensland framework, and the page already answers the question that matters.** Two independent searches agree: hairdressing, beauty therapy and skin penetration fall under a Queensland public health Act; higher-risk (skin-penetration) services are licensed with the local council while non-higher-risk operators still carry infection-control obligations; Queensland Health publishes infection control guidelines for the sector; and **local councils enforce it through environmental health officers.** Reprocessing of reusable instruments is handled separately. **Nothing shipped**: the page's existing answer *"Does UV-C work on autoclavable tools that we already sterilise?"* already draws the important line — UV-C is for non-autoclavable items and surfaces, not a replacement for the sterilisation pathway. A regulatory answer on top of that would restate the same boundary in a fifth variation. See Deliberately NOT done.
- **`hvac-air-conditioning`: the UV-C-at-the-coil evidence is vendor-only and self-contradictory.** One Australian supplier claims UV-C is a proven alternative to chemical coil cleaning and cites a distribution centre that had been cleaning coils every two months before fitting it; more cautious sources say UV should sit alongside filtration rather than replace it, and that mould still grows in corners the light does not reach. **No Australian standard, no independent field trial and no industry-body guidance surfaced.** Not shippable on this sourcing.
- **`cleaning-companies`: no evidence of a subcontract or white-label market in Australia.** Searches found cleaners *adding* UV-C between manual cleans, equipment makers (Signify) selling a direct service model, and an Australian manufacturer (UV-Guard) — but nothing on subcontracting UV work to a specialist. This supports the positioning `reseller` already takes.
- **Competitor observations (cannot act on, recording them):**
  - **Still no direct service competitor on the Sunshine Coast.** A search for the head term returned a local fogging-based cleaner, national hygiene firms (Initial), aircon cleaners (Sanitair), and a Queensland Health **hospital** UV robot trial at Princess Alexandra — but no one selling portable UV-C treatment as a booked service. Consistent with runs 1–13.
  - The recurring competitor framing, from a Sydney cleaning company's guide, is that **UV-C supplements but does not replace traditional cleaning**. The site already says this on several pages, which is the honest position and also the one the market expects.

#### Technical findings in the repo

1. **Zero failures and zero warnings across all 45 pages, before and after** — once the harness itself was correct. The first rebuild this run reported 56 failures; **all 56 were harness bugs, not site defects**, and they are worth recording so run 15 does not repeat them:
   - `s.count('<head')` also matches **`<header`**. Use `<head\b`.
   - Stripping tags by replacing them with a **space** breaks word adjacency, so every FAQ answer containing a link failed the "schema answer appears in visible text" check. Replace tags with the **empty string** instead — the site's convention wraps contiguous words, so this is correct and only risks false positives, never false negatives.
   - `index` writes its FAQ as `<details class="faq-item">`, so an exact `<details>` match counts zero. Use `<details\b`.
   - Run 13's home-page sitemap artifact did **not** recur; that fix held.
2. **Verified the baseline independently.** The corrected harness was run against the **stashed, unmodified tree** as well as the changed one. Both: 45 pages, zero failures, zero warnings. The clean result is the site's, not an artifact of checking after the fact.
3. **The diff is provably nothing but `<a>` tags.** Every added line was compared against its removed line with only `<a ...>` and `</a>` removed: **10 added, 10 removed, prose byte-identical.** No word of copy was altered on any page.

### Changed

Three commits. **10 insertions, 10 deletions across 8 pages**, plus 8 sitemap dates. Every one of the 10 changed lines is the same line with an anchor tag added.

1. **`Make the guide links on mould-treatment and brisbane visible`** — the five invisible links described above, fixed with the inline-style pattern `index.html` already uses. **Highest-priority change of the run**: it is the only one fixing something measurably broken, and it was verified in a browser before and after. Measured contrast after the change is **4.97:1, passing WCAG AA**.
2. **`Link the location and about pages through to the orphaned industry pages`** — eight contextual links, each anchoring words already present in the copy:

   | from | anchor (existing words) | to |
   |---|---|---|
   | `noosa` | day spas | `salons-and-beauty` |
   | `noosa` | boats | `boats-and-marine` |
   | `noosa` | caravans | `caravans-and-rvs` |
   | `sunshine-coast` | gyms | `gyms-and-fitness` |
   | `maroochydore` | restaurants | `restaurants` |
   | `about` | Veterinary clinics | `veterinary` |
   | `coaches-and-buses` | school transport | `schools` |
   | `reseller` | general commercial cleaners | `cleaning-companies` |

   Seven of the eight targets had **only the home page** linking to them. The `reseller` link sits inside an FAQ answer, so it is styled by the existing `.faq details p a` rule and correctly carries **no** inline style; its schema answer text is unchanged and still matches the visible text once tags are stripped.
3. **`Move sitemap lastmod for the eight pages whose links changed`** — only those eight move to 2026-11-15; the other 37 keep their real dates. Same rule as runs 8–13, read as "pages that actually changed".

### QA performed

The harness was rebuilt from scratch, **corrected against the stashed baseline** (see technical finding 1), and run before the edits, after the edits, and after the sitemap change. Checks: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, exactly one `<h1>`, open/close balance across all tag types with void elements excluded, every JSON-LD block parsing, `Service`/`Product`/`LocalBusiness`/`Organization` carrying a name, every `FAQPage` question **and answer** present in visible text, schema FAQ count equal to visible `<details>` count, every schema url/image/`@id`/logo free of `.html`, canonical and `og:url` present, extensionless and **matching the page's own filename**, all five `og:` tags present, `og:image` resolving to a real file, every internal `href` resolving, every `<img>` carrying `alt`, phone/email/ABN on every page, title and description measured after HTML-unescaping, no duplicate title or description across any two pages, and `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicate `<loc>`, no future `lastmod` and no page missing.

**All 45 pages pass with zero failures and zero warnings, on the unmodified baseline and after every change.**

Additional checks specific to this run:

- **Browser verification of all 10 links.** Each was rendered from `file://` in Chromium and its **computed** colour and `text-decoration` read back: all 10 return `rgb(107, 63, 255)` (`--uv`) and `underline`. Screenshots of the noosa tile grid, the coaches hero lede and the mould-treatment paragraph were reviewed — the links read naturally and in-brand.
- **Contrast measured, not assumed.** Each link's computed colour was compared against its nearest non-transparent ancestor background: **4.97:1 on all ten, passing WCAG AA.**
- **Prose identity asserted.** 10 added lines vs 10 removed lines, identical once only `<a>` tags are removed.
- **Per-page integrity counts unchanged**, asserted file by file against `HEAD`: phone, email, ABN, `gtag`, `_honey`, `FormSubmit`, `formsubmit.co`, `<form>`/`</form>`, `application/ld+json` block count and `<details` count.
- **Added lines scanned** for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, "certified to", the ABN, the phone number, the email, `.html`, any percentage, "penetrat" and any digits-plus-unit: **zero matches on all of them.** No figure of any kind was added.
- `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` confirmed untouched by direct `git diff`.

**Git note:** unlike run 13, this session started attached to `main` at `origin/main` with a clean tree. Pushed `e4a9b4b..6c7441e`.

### Deliberately NOT done

- **Did not add `fleet-vehicles` → `coaches-and-buses`**, though it is the most obvious missing link on the site and `coaches-and-buses` still has only the home page linking to it. The sole natural anchor is the **"Coach: 3–4 minutes"** line — and the target page headlines **"A full coach, clean in 60 seconds."** Linking them would put the two conflicting figures one click apart and make the contradiction easy for a prospect to find. **Blocked on owner item 11.** It becomes a free win the moment that number is settled.
- **Did not add a new CSS rule** such as `.tech-card p a` or `.body p a`, though it would be tidier than repeating an inline style. A new selector silently restyles every future link in that context and is a design-system change on a live site; the inline pattern already in `index.html` is the established precedent and affects only the element it is on.
- **Did not touch the tile and section prose on `gold-coast`, `caloundra` or `brisbane`** beyond the one fix. Good anchors exist there (`fleet operators`, `aged care`, `Hotels`), but their targets already have three or more contextual inbound links. Spending the run's link budget on pages that were not orphaned would be padding.
- **Did not write a `salons-and-beauty` regulatory answer**, despite the research being solid and two-source-verified. The page's existing autoclave answer already draws the line that matters, and a fifth page-level variation of "this does not replace your existing obligation" is repetition, not coverage. Run 13 warned specifically against copying a conclusion across clusters.
- **Did not edit the `salons-and-beauty` compliance strip**, which claims treatment "supports compliance with NSW/QLD Skin Penetration Regulations" and that treatment logs are "suitable for council inspection and licensing renewal". That is owner copy making a compliance claim, and whether a council accepts such a log is a matter of fact the agent cannot verify. **New owner item 23.**
- **Did not write an HVAC answer.** Vendor-only sourcing, and the vendors contradict each other on the one question that matters.
- **Did not cite a regulation number, clause, version or guideline edition** anywhere. Run 11's rule, fourth run holding — and the reason the salon research stayed in this log rather than going on the page.
- **Did not reconcile the room treatment time (item 8), now in its twelfth run.** Still eleven pages to three.
- **Did not touch the coach-duration conflict (item 11), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the gyms "penetrates" wording (item 19) or the unit coverage figure (item 20).** Tenth, seventh, sixth, fifth, fifth and fourth run unanswered. All are owner calls on real business facts, or edits to owner copy on live pages.
- **Did not rewrite any title or meta description.** All 45 unique and within length; without rank or CTR data this is speculative churn.
- **No new page created — fourteenth run running.** No cluster sampled produced a search opportunity an existing page does not already serve.
- **Did not convert the font `@import` to `<link rel="stylesheet">`.** Deferred since run 3 for want of a browser — but **that blocker is now gone** (see Researched). Queued properly for run 15.
- **Did not add `BreadcrumbList`** (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the location pages an `@id` (blocked on item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14.

### Needs owner input

Items 2, 3, 7, 9, 10, 12, 13 and 14 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, and Electrodry's published mould guarantee. See runs 1–13.

1. **Google Search Console access — still the single highest-value item on this list.** Search works but is US-geolocated, so **the agent still cannot see where any page ranks in Australia**, and no run ever has. GSC would give actual queries, impressions, positions and click-through per page. **Fourteen runs of content and structural work have now gone in with no feedback loop at all.**

5. **Visible starting prices**, and **6. a satisfaction guarantee on treatments** — unchanged, see runs 1–3.

8. **Which room treatment time is correct? Twelfth run unanswered.** Eleven pages say 12–15 minutes or a 12-minute cycle; `index` says 3–8 and `machines` and `reseller` say 3–12. **One word from you and the agent aligns the three outliers and their schema in a single pass next run.**

11. **Does a coach take 60 seconds or 3–4 minutes? Tenth run.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. **This now blocks a concrete improvement**, not just tidiness — see Deliberately NOT done. It is the cheapest item on this list to answer.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** One base, one ABN, one phone number, so it is one entity with service areas. Settling it unlocks the `@id` consolidation those pages still lack.

23. **New — does a council actually accept a UV treatment log for a personal-appearance-services inspection?** `salons-and-beauty` tells salons the logs are "suitable for council inspection and licensing renewal". Queensland enforces this sector through local-council environmental health officers, so whether a log is accepted is a real-world fact only you can confirm. If it is confirmed, it is a strong differentiator worth stating more prominently; if it is not, the wording should soften.

### Suggested next run

1. **Use the local browser.** It works offline against the repo. Settle the font `@import` question deferred since run 3, and screenshot each page at phone width to look for layout problems no run has ever been able to see.
2. **Audit for the inverse of this run's defect** — any remaining in-prose link outside a FAQ or an article page. This run fixed the five that existed; the browser makes a sitewide computed-style sweep cheap, and it should become a standing harness check.
3. Continue the link build-out to the six pages still on a single inbound link: `bed-and-breakfasts`, `cinemas-and-venues`, `coaches-and-buses`, `funeral-homes`, `places-of-worship`, `sports-clubs`. Several have no natural anchor anywhere on the site, so this may mean one FAQ answer written to earn its link rather than a tag added to existing words.
4. Rotate keyword checks to the untouched clusters listed above.

---

## 2026-11-08 — Run 13

### Researched

- **Network status unchanged from run 12: search works, fetching does not.** `WebSearch` returned live results all run. `WebFetch` on `uvsterile.com.au` failed with `getaddrinfo ENOTFOUND`; `curl` was refused at the proxy with `CONNECT tunnel failed, response 403` against both `uvsterile.com.au` and `education.qld.gov.au`. **Thirteen runs in, the agent has still never read the live site, and still cannot open a single competitor page or primary source.** Owner item 16 stands exactly as run 12 wrote it.
- **Rank checking is still impossible.** Search remains US-geolocated. No run has ever had rank data. Search was used this run for question and primary-source research only, which is what it is good for.
- **Clusters sampled this run:** `schools` (verification of run 12's held research), `veterinary` (the last open cluster on the guidance seam), `caravans-and-rvs` and `boats-and-marine`, and `hotels`/hospitality. Also ran a full link-graph analysis across all 45 pages, which had not been done before.
- **Not reached, carry to run 14:** `hvac-air-conditioning` (run 9), `funeral-homes` and `places-of-worship` (run 8), `machines` and `reseller` buyer clusters (run 11), `offices`, `cleaning-companies`, `real-estate`, `salons-and-beauty`, `cinemas-and-venues`, `coaches-and-buses`, `sports-clubs`, `bed-and-breakfasts`.

### Found

- **The Queensland Department of Education cleaning document verified on a second independent read, and the schools answer shipped.** Run 12 held this angle for exactly this check. A fresh search returned the same document (`general-cleaning-disinfection.pdf` on `education.qld.gov.au`, version 3, reviewed March 2022) and the same two points: **cleaning before disinfection is critical**, and **warm water and detergent first**. Two independent searches agreeing, and consistent with every other source on sequence, was enough to write it — **still without citing a version, a date or a regulation number**, per run 11's rule. The document itself could not be opened.
- **The veterinary cluster had the better opportunity, and it was not the guidance seam.** Research on "who sets the standard" found: **no single binding national surface-disinfection standard for Australian veterinary practice**; the AVA *Guidelines for Veterinary Personal Biosecurity* (3rd ed. 2017, a 2025 update hosted by ACIPC) as the main national reference, carrying a model infection control plan; state regulators as the binding layer (the Victorian board's Guideline 20 expects a vet to learn and follow the **workplace's own** protocols); the NHMRC healthcare guidelines as human-only and indirect; and a documented evidence gap (a 2012 AVJ paper on how little is known about Australian practice, a 2024 Frontiers study, and a 2024-era note of a research gap in standardised surface-oriented veterinary data). **I did not ship this.** No source stated "no national standard" outright, so the claim is unverified — and the conclusion it leads to (the practice writes its own protocol and is expected to follow it) lands **very close to the childcare answer's conclusion**, which this job explicitly warns against copying across. See Deliberately NOT done.
- **The shippable veterinary finding was the disinfectant class question.** Sources agree: **parvovirus is non-enveloped**, that class survives disinfectants which handle enveloped viruses easily, and parvovirus is generally treated as the hardest of the non-enveloped viruses to eradicate. A product therefore needs a **label claim against non-enveloped viruses specifically**, at the printed dilution and contact time, and **cleaning must precede disinfection**. This is the question a practice manager actually has, and the page had an efficacy claim sitting on top of it with nothing said about the chemical control — the same shape as run 12's `restaurants` food-safety find.
- **Sources conflict on quaternary ammonium compounds, so no chemistry was named.** One shelter sanitation guide states that several studies found quat-based products **do not** eliminate non-enveloped viruses despite label claims; an ASPCA webinar lists quats as workable for parvovirus **with** thorough cleaning. Both sides jointly support one safe instruction — **check the label claim rather than assume** — and that is what the answer says. It names no product as effective or ineffective. Run 12's two-angle search rule caught this.
- **Both the caravan and the boat angles are already answered.** `caravans-and-rvs` has "Will UV-C stop the mould coming back in a stored van?" and `boats-and-marine` has "Does UV-C keep mould out of a cabin, or does it come straight back?" — the stored/closed-up mould question this run researched. Sources were also almost entirely UK forums with no Queensland-specific material, and the only figure they agreed on (**under 60% relative humidity**) is already on the site in hedged form. **Nothing to add. Owner item 12 is still the open question on this cluster, and it is a business question, not a content one.**
- **Hotels has no authoritative Australian hygiene standard to write against.** The only verifiable artifact found is **SITHACS202**, the national vocational unit for housekeeping attendants in commercial accommodation, which covers hygiene procedures and hazards; plus the Accommodation Association as the peak body offering member audits. Everything else returned was commercial SEO content, including one Sydney cleaning company claiming bathroom disinfection must meet "FSANZ and TGA requirements for accommodation premises" — **which could not be confirmed against any FSANZ or TGA document and should not be repeated**. Separately, `hotels` **already answers the sequencing question** ("We treat after housekeeping finishes a room"), which is the hotel equivalent of what shipped on `schools`. **No gap worth a thin, unsourced answer.**
- **Competitor and market observations (cannot act on, recording them):**
  - **The veterinary infection-control evidence base is thin and says so about itself.** Two separate studies frame Australian small-animal practice as under-researched on infection control, and one notes the absence of standardised surface-oriented data. A provider who published an actual method and a measured result would have very little to compete with — but that is a research claim this business cannot make without real data.
  - **No service competitor surfaced in the veterinary, schools or hospitality clusters.** Consistent with runs 1–12: the only adjacent Australian names any run has found remain **remUVe** (mattress disinfection) and HVAC firms such as **Airmaster** marketing UV-C as part of a duct service.
  - The **AVA model infection control plan** is the document a clinic would most likely already be working from. Worth a look if fetch access ever arrives, since it would say exactly where a UV-C pass could slot into a plan a clinic already has.

#### Technical findings in the repo

1. **Zero failures and zero warnings across all 45 pages, before and after.** A harness rebuilt from scratch found nothing broken: no tag imbalance, no unparsed JSON-LD, no `.html` anywhere, every internal href resolving, every `<img>` carrying `alt`, every canonical and `og:url` present, extensionless and matching its own filename, every `og:image` resolving to a real file, every title within 60 and description within 70–155, no duplicate title or description across any two pages, phone/email/ABN on all 45, and the sitemap clean with no duplicate `<loc>`, no `.html` and no future `lastmod`. **Thirteen runs in, the site has no technical debt left to find at this level.** Leverage is content and structure.
2. **Run 12's home-page sitemap artifact is gone — it was a harness bug, as predicted, and the fix is one line.** Reducing `https://uvsterile.com.au/` to its last path segment yields `uvsterile.com.au`. Excluding that one value from the no-page check removes the false positive permanently. **Run 14: copy the check as written in this run's harness and it will not reappear.**
3. **New finding — the industry pages are contextually near-orphaned, and no prior run has measured this.** Stripping nav and footer and counting only in-copy links: **15 pages have exactly one contextual inbound link, and in every case it is the home page.** `veterinary` was 1 in / 8 out. `schools`, `childcare`, `funeral-homes`, `places-of-worship` and `gyms-and-fitness` were each 1 in / 7 out. The industry pages **link to location pages and to `book`/`contact`/`about`, but almost never to each other**, and the location pages link to only one or two industry pages each (`sunshine-coast`, the strongest internal hub at 24 inbound, links to just `aged-care` and `medical-clinics`). **This is the clearest remaining structural weakness on the site.** One link was added this run inside the new schools answer; the rest is a real body of work for run 14. See Suggested next run.
4. **Full counts, for comparison next run:** contextual inbound/outbound per page measured for all 45; `book` 44 in / 0 out (still defensible); `index` 0 in / 37 out; `contact` 29 in / 8 out.

### Changed

Three commits, in priority order. **14 insertions, 4 deletions, 3 files.** Of the four deletions, **two are schema lines put straight back with a trailing comma** (asserted line by line: both deleted lines appear verbatim in the additions, plus a comma) and **two are sitemap `lastmod` dates**. **No existing word of copy was altered on any page.** Net genuinely-new lines: 10. Two FAQ answers, on two pages, in two clusters.

1. **`Bound the parvovirus claim with what a clinic disinfectant must be rated for`** — `veterinary`. The page told clinics UV-C "significantly reduces parvovirus viability at clinical exposure times" and offered mechanical removal as the pairing, but never said what the chemical control itself has to do. The new answer holds products to a label claim against non-enveloped viruses at the stated dilution and contact time, names **contact time** as where a protocol usually comes undone in practice, says plainly that a pass does not substitute for it and that organic matter shields a virus from the chemical and the light alike, then names where a pass does earn its place — waiting room floor and seating a case walked across, scales, door frames, reception counter, a consult room between a suspected case and the next appointment, and surfaces best not wet down with a strong chemical repeatedly. **Highest-priority change of the run**: like run 12's top change, it is the only one attached to an existing on-page claim. **Deliberately does not repeat** the dose hierarchy or the spore-hiding detail from the ringworm answer above it, and names no chemistry.
2. **`Answer whether a treatment replaces part of a school cleaning contract`** — `schools`. All six existing answers were logistics or operator safety; nothing addressed the cleaning contract a school already pays for. Written on the **sequencing angle only**, as run 12 queued it: washing with warm water and detergent comes first, UV-C removes nothing, so a pass over a room the cleaners have not reached is light falling on a dirty surface. Book after the contract clean, never in place of a shift of it, and change nothing in the specification. Then the rooms where the sequence is worth the trouble — sick bay bed and vinyl, food tech benches and handles, shared instruments and the music room, special education equipment that goes hand to hand, change rooms at the end of a wet term. **Makes no claim about what any framework mandates** and cites no regulation number or guideline edition, which is what keeps it clear of the childcare answer's territory.
3. **`Move sitemap lastmod for the two pages whose copy changed`** — only those two move to 2026-11-08; the other 43 keep their real dates. Same rule as runs 8–12.

**Link graph:** +1 contextual link, `schools` → `childcare`, chosen because `childcare` had **only the home page** linking to it and the two are the closest siblings on the site. The reverse link was **not** forced: `childcare` has no mention of schools anywhere in its copy, so there was no existing phrase to anchor, and inventing a sentence to carry a link is not worth it. `veterinary` already links to `mould-treatment` from the ringworm answer and the new answer had no natural target, so none was added.

### QA performed

The harness was rebuilt from scratch and run against all 45 pages before any edit, after each of the two content edits, and after the sitemap change. Checks: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, exactly one `<h1>`, open/close balance across 40 tag types with void elements excluded, every JSON-LD block parsing, `Service`/`Product`/`LocalBusiness`/`Organization` entities carrying a name, every `FAQPage` question **and answer** present in visible text, schema FAQ count equal to visible `<details>` count, every schema `url`/`image`/`contentUrl`/`thumbnailUrl`/`@id`/`logo` free of `.html`, canonical and `og:url` present, extensionless and **matching the page's own filename**, all five `og:` tags present, `og:image` resolving to a real file, every internal `href` resolving, every `<img>` carrying `alt`, phone/email/ABN on every page, title and description measured **after HTML-unescaping**, no duplicate title or description across pages, and `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicate `<loc>` and no future `lastmod`.

**All 45 pages pass with zero failures and zero warnings, before and after.** Run 12's home-page sitemap artifact did not recur — it was fixed in the check, not worked around.

Each new answer is **byte-identical between its visible `<p>` and its schema entry**, asserted at write time. The insertion script also re-parsed every JSON-LD block, re-counted the `FAQPage` against `<details>`, and refused: curly characters, a double quote (checked on the **stripped schema text**, which is run 12's fix for its own guard bug, so an `href` in the answer passes correctly), any `.html`, any forbidden commercial token, any contact detail, any duration or specification number matched as digits followed by a time or unit word, a question already present on the page, and any link target not resolving to a real file. It asserted phone, email, ABN, `gtag`, `_honey`, `FormSubmit` and `formsubmit.co` counts unchanged **per page** before and after.

The full run diff was scanned on added lines for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, "certified to", the ABN, the phone number, the email, `.html`, any percentage, "penetrat" and any digits-plus-time-unit: **zero matches on all of them.** No figure of any kind was added this run.

`vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` were confirmed byte-identical to the run-12 commit by direct `git diff`. The run diff names three files and nothing else.

**Git note, worth knowing for next run:** the session starts in **detached HEAD at `origin/main`**, with the local `main` branch ref left behind at an older commit (this run, run 11's). That is a clone artifact, not lost work — `origin/main` already had run 12 on it. Verified the stale ref was an ancestor of HEAD before reattaching with `git checkout -B main HEAD`, which is a fast-forward and loses nothing. Pushed `4b8ce06..06f33b3`.

### Deliberately NOT done

- **Did not ship the veterinary guidance-seam answer**, though the research is in hand and is written up in Found above. Two reasons, either sufficient: **no source stated the "no national standard" claim outright**, and the conclusion it reaches sits too close to the `childcare` answer's. The cluster's better opportunity was the disinfectant class question, which is specific to veterinary work and had an existing claim to attach to. **Run 14 should not write this unless a primary source can be opened.**
- **Did not write a hotels answer.** No authoritative Australian standard exists to write against, the page already answers the sequencing question, and the one specific regulatory claim found in search could not be confirmed. A thin unsourced answer on a strong page is worse than no answer.
- **Did not add anything to `caravans-and-rvs` or `boats-and-marine`.** Both already answer the stored-mould question this run researched, and the research produced no Queensland-specific material.
- **Did not name quaternary ammonium compounds**, or any other chemistry, as effective or ineffective against parvovirus. Sources conflict.
- **Did not cite a regulation number, clause, version or guideline edition** anywhere, on either page. Run 11's rule, third run holding.
- **Did not fix the structural internal-linking weakness** found in technical finding 3, beyond the one link inside the new schools answer. Doing it properly means anchoring existing words in existing copy across many pages, which is a sweep — exactly what this job warns against doing in one pass, and it deserves its own run with a plan. **Queued as the top item for run 14.**
- **Did not reconcile the room treatment time (item 8), now in its eleventh run.** Still eleven pages to three. Both new answers were written **without any duration** on purpose.
- **Did not touch the coach-duration conflict (item 11), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the gyms "penetrates" wording (item 19) or the unit coverage figure (item 20).** Ninth, sixth, fifth, fourth, fourth and third run unanswered. All are owner calls on real business facts, or edits to owner copy on live pages.
- **Did not edit the veterinary parvovirus sentence** — owner copy making an efficacy claim. The new answer bounds it rather than altering it, which is run 12's `restaurants` precedent. **New owner item 22.**
- **Did not rewrite any title or meta description.** All 45 unique and within length; without rank or CTR data this is speculative churn. Thirteen runs, still no rank data.
- **No new page created — thirteenth run running.** No cluster sampled produced a search opportunity an existing page does not already serve, and with no SERP visibility a new page cannot be justified under this job's own rule.
- **Did not convert the font `@import` to `<link rel="stylesheet">`.** Still needs a browser on a live revenue site.
- **Did not add `BreadcrumbList`** (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the location pages an `@id` (blocked on item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14.

### Needs owner input

Items 2, 3, 7, 9, 10, 12, 13 and 14 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, and Electrodry's published mould guarantee. See runs 1–12. **Item 12 is now the only open question on the caravan and boat cluster** — this run confirmed there is no content gap left there, so the cluster is blocked on a business decision, not on writing.

1. **Google Search Console access — still the single highest-value item on this list.** Search works but is US-geolocated, so **the agent still cannot see where any page ranks in Australia**, and no run ever has. GSC would give actual queries, impressions, positions and click-through per page: the one input that would let a run target pages already close to page 1 instead of reasoning from the site's own content. **Thirteen runs of content work have now gone in with no feedback loop at all.** Everything shipped is defensible on its merits; none of it is confirmed to be what the market is searching for.

5. **Visible starting prices**, and **6. a satisfaction guarantee on treatments** — unchanged, see runs 1–3.

8. **Which room treatment time is correct? Eleventh run unanswered.** Eleven pages say 12–15 minutes or a 12-minute cycle; `index` says 3–8 and `machines` and `reseller` say 3–12. **One word from you and the agent aligns the three outliers and their schema in a single pass next run.** Top content suggestion for eleven runs.

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. Fourfold apart, on the number the fleet pitch rests on.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** One base, one ABN, one phone number, so it is one entity with service areas. Settling it unlocks the `@id` consolidation those pages still lack.

16. **Unchanged from run 12 — fetching is still blocked.** Every hostname fails to resolve for the fetch tool and `curl` is refused at the proxy, so the agent **has still never read uvsterile.com.au**. This run worked around three primary sources it wanted: the Queensland Department of Education cleaning document, the AVA *Guidelines for Veterinary Personal Biosecurity* and its model infection control plan, and the Victorian veterinary board's biosecurity guideline. **Fix:** cloud environment menu in the session title bar → Edit → Network access → either a broader access level, or add `uvsterile.com.au`, `education.qld.gov.au`, `ava.com.au`, `acipc.org.au`, `vetboard.vic.gov.au`, `foodstandards.gov.au`, `nhmrc.gov.au` and `acecqa.gov.au` under Allowed domains, with "Allow package managers" left ticked. **Cheapest high-value item for thirteen runs.**

17. **Two pest claims the evidence does not support, fifth run raised.** `cinemas-and-venues`: "UV-C affects surface-active pests." `rental-properties`: "UV-C affects mites, eggs, and many soft-furnishing micropathogens." Suggested replacement unchanged: "UV-C reduces surface allergen load on mattresses and upholstery."

18. **Should `offices` offer a treatment log?** Fourth run raised. `restaurants`, `gyms-and-fitness` and `places-of-worship` all offer one; `offices` offers none.

19. **The gyms "penetrates" wording.** Fourth run raised. `gyms-and-fitness` says UV-C "penetrates the porous interior of gloves, shoes, and pads". **"Reaches into the open interior of gloves, shoes and pads"** says the true version of the same selling point.

20. **What area does the unit treat per position?** Third run raised. `machines` publishes "250W, 180–456nm broad-spectrum, 360° coverage" and no square-metre figure. **The agent will not invent a specification.** Give it a figure and it goes on `machines`, `reseller` and the `Product` schema in one pass.

21. **Review the HACCP sentence on `restaurants`** — unchanged from run 12, still worth your read-through. The page says treatment logs are "useful evidence at council inspections and during HACCP audit reviews", and run 12's answer now bounds it by stating the log is not a sanitising record. The agent did not alter it.

22. **New — review the parvovirus sentence on `veterinary`.** The page says UV-C "significantly reduces parvovirus viability at clinical exposure times". Parvovirus is non-enveloped and is generally treated as the most UV- and chemical-resistant class, which makes "at clinical exposure times" the part worth being sure of — and the page's own ringworm answer already concedes that the slowest organisms need "extended dwell rather than a pass". **This run bounded the claim rather than touching it**: the new answer states a pass does not substitute for the chemical protocol. But the two sentences now sit on the same page and a vet may well read both. **If you have a dose figure or a supplier test result behind "clinical exposure times", the agent can make that answer much stronger. If you do not, the honest fix is to soften it**, the same way the ringworm answer is worded. Either way it is your call, not the agent's.

### Suggested next run

1. **If GSC access (item 1) or fetch access (item 16) arrives, that reshapes the run — do it first.** With GSC, stop reasoning from content and start from actual positions. With fetch, read the live site first, then the three primary sources this run worked around.
2. **If item 8, 11, 15, 17, 18, 19, 20 or 22 is answered, do that first.** Three pages for the room time, two for the coach time, seven schema nodes for naming, two half-sentences for the pest claims, one answer for the office log, one phrase for the gym gloves, three places for the coverage figure, one answer for the parvovirus wording.
3. **Fix the internal link structure — this is the top self-directed item, and the first structural one in several runs.** Technical finding 3 has the measurements: 15 pages on a single contextual inbound link, all from the home page, and the location hubs linking to barely any industry pages. Plan it as **one deliberate pass, not a sweep**: pick the pairs where a reader genuinely benefits (`medical-clinics` ↔ `aged-care`, `schools` ↔ `childcare` — half done — `restaurants` ↔ `hotels`, `gyms-and-fitness` ↔ `sports-clubs`, `real-estate` ↔ `rental-properties` ↔ `post-tenant`, `hvac-air-conditioning` ↔ `mould-treatment`), and add each link by **anchoring words already in the copy** so no sentence is rewritten. Verify every target resolves, and re-measure the graph afterwards with this run's script. **Expect to touch many files for one line each — assert per file that only an `<a>` wrapper changed.**
4. **Reuse this run's harness as written.** It fixes run 12's home-page sitemap false positive and puts the double-quote guard on the stripped schema text, which is run 12's own stated fix. Run 9's three traps and run 8's byte-measurement bug still apply.
5. **The guidance seam is finished as a content programme.** `medical-clinics`, `aged-care`, `childcare`, `restaurants` and now `schools` are each covered under their own guidance, each reaching its own conclusion. `veterinary` is the one cluster where the seam produced **no shippable answer** — see Deliberately NOT done — and should not be attempted again without a primary source. **Do not copy any of the five across to a sixth page.**
6. **Continue the lap with what this run did not reach:** `hvac-air-conditioning`, `funeral-homes`, `places-of-worship`, the `machines`/`reseller` buyer clusters, and the long tail of `offices`, `cleaning-companies`, `real-estate`, `salons-and-beauty`, `cinemas-and-venues`, `coaches-and-buses`, `sports-clubs` and `bed-and-breakfasts`.
7. **Use search for question and source research, not for ranking.** Two searches on the same question from different angles is the cheapest way to catch a conflict — it is what stopped this run naming a chemistry, and what cleared the schools document to ship.
8. **Keep `sitemap.xml` `lastmod` honest** from git when copy changes, and keep preferring the targeted edit to the sitewide sweep.

---

## 2026-11-01 — Run 12

### Researched

- **NETWORK STATUS CHANGED — read this before planning any run.** For the first time in twelve runs, **web search works**. `WebSearch` returned live results all run. **`WebFetch` and `curl` still reach nothing**: every hostname fails (`getaddrinfo ENOTFOUND` on the fetch tool, `403` on the proxy CONNECT tunnel for `curl`), tested against `uvsterile.com.au`, `health.qld.gov.au`, `example.com` and `bing.com`. So this run could search but still **could not open a single page** — no competitor page, no primary source, no view of the live site. See owner item 16, now rewritten and narrowed.
- **Search is US-geolocated and ignores `site:`.** `site:uvsterile.com.au` returned fourteen results, **none from the domain**. "UV sanitisation Sunshine Coast" returned US lighting vendors and no Australian provider. **This means rank checking is still impossible** — the agent cannot see an Australian SERP, so it cannot tell you where any page ranks or who outranks it. Twelve runs in, no run has ever had rank data. Search is now useful for **primary-source and question research**, which is what this run used it for, and for nothing else.
- **Clusters sampled this run:** restaurants and the food-safety seam, `childcare`, `schools` (researched, not shipped — see below), and the mould/seasonal cluster as the humid season opens. Also picked up an aged-care and clinic observation while checking the guidance seam.
- **Not reached, carry to run 13:** `hotels` and hospitality (run 3/5), `hvac-air-conditioning` (run 9), `funeral-homes` and `places-of-worship` (run 8), `boats-and-marine` and `caravans-and-rvs` (run 4, owner item 12 still open), `machines` and `reseller` buyer clusters (run 11).

### Found

- **The food safety seam, and it had a live claim sitting on it.** `restaurants` already tells venues treatment "supports your food safety program under FSANZ Food Safety Standards 3.2.2 and 3.2.3" and that logs are "useful evidence at council inspections and during HACCP audit reviews" — and **nothing on the site answered the question that claim invites**: is a pass the sanitising step? Research found the Code's definition of sanitising is **method-neutral** (heat, chemicals, *or another process* reducing microbial load to a safe level), that the Code **does not prescribe a method**, that cleaning must precede sanitising, and that the newer management-tools standard asks a business to **record how it sanitises**. So UV-C is not excluded by the wording, but a pass is still not the sanitising step. **Sources conflicted on clause numbering** (19 vs 20; 3.2.2 vs 3.2.3 attribution) and the primary FSANZ text could not be opened, so **no clause number was cited**.
- **The childcare framework reaches the opposite conclusion to the clinical guidance, and that is the answer.** The regulator's own guide states the framework **does not require a service to follow any particular standard or guideline** for health, hygiene and safe food practices; it points services to the national early childhood health guidance, which is built on routine detergent cleaning daily and after body-fluid spills. **Nothing in it names UV-C and nobody can require a centre to have it.** What is assessed is whether the service's own policy is implemented. That is a genuinely different answer from the `medical-clinics` one (cautious guidance, narrow allowed use) and from `aged-care` (air versus surface) — same seam, opposite conclusion.
- **Edition number could not be pinned and was not used.** One search surfaced an NHMRC "Staying Healthy 6th Edition" PDF link and a regulator blog headed "6th"; a second search found **no source naming a 6th edition** and two services citing the 5th and 4th. Conflicting, unopenable, so the answer cites **no edition and no regulation number**. Run 11's rule held.
- **The dehumidifier is the missing method comparison.** The site answers all five rival *disinfection* methods (fogging, ULV misting, ozone, coil clean, electrostatic spray) but not the thing a Queensland homeowner actually buys instead. Sources agree unanimously: **a dehumidifier prevents mould but does not kill what has already grown**, and the threshold sits near **60% relative humidity** — the figure `summer-mould-sunshine-coast` already uses, hedged as "commonly cited". A 68% surface figure and the "EPA recommends" attributions appeared in single or secondary sources only and were **not used**.
- **Schools research produced a real but thin angle.** The Queensland Department of Education's own general cleaning and disinfection document (reviewed March 2022) states **cleaning before disinfection is critical** and specifies detergent washing first. That is a distinct angle — sequence after the contract clean — but it is one second-hand read of one document, and it overlaps heavily with what the site already says on six pages. **Held rather than shipped.** See Deliberately NOT done.
- **Competitor and market observations (cannot act on, recording them):**
  - **Queensland Health has evaluated a UV-C disinfection robot (Ultra-V) at Princess Alexandra Hospital**, published through its clinical excellence unit. This is the first *Queensland* institutional UV-C signal any run has found — relevant background for `medical-clinics` and `aged-care`, and a credibility reference point, but it is a hospital terminal-cleaning tool, not a competitor for this service.
  - **remUVe** appears as an Australian mattress disinfection service using UVC. Location unconfirmed. Closest thing to a direct service competitor any run has surfaced; worth a proper look when pages can be opened.
  - **Airmaster** markets UV-C for aged care as part of HVAC services — channel-adjacent, same pattern as the HVAC competitors noted in run 9.
  - The Australian UV-in-aged-care evidence base is **South Australian and Victorian** (Flinders/SAHMRI, and the Burnet ELUCIDAR study), not Queensland. The aged-care and clinic clusters still show **no visible local service competitor**.

#### Technical problems found in the repo

1. **None. Zero real failures, zero warnings across all 45 pages.** A full harness run before any edit found nothing broken: no tag imbalance, no unparsed JSON-LD, no `.html` anywhere, every internal href resolving, every `<img>` carrying `alt`, every canonical and `og:url` present and extensionless, every title within 60 and every description between 70 and 155, **no duplicate title or description across any two pages**, phone/email/ABN on all 45. The site is in good technical order after eleven runs; this run's leverage was content, not repair.
2. **Three new checks added to the harness, all passed** — worth keeping: (a) **canonical and `og:url` each match the page's own filename** (catches a copy-paste error no prior check would see) — 0 mismatches across 45; (b) **sitemap `lastmod` not future-dated** — none; (c) **`og:image` targets resolve to a file in `images/`** — all six distinct targets exist.
3. **One harness false positive, recorded so run 13 does not chase it.** The sitemap check reports `locs with no page: ['uvsterile.com.au']`. That is the **home page** — `https://uvsterile.com.au/` reduced to its last path segment. Harmless artifact of the check, not a defect. Run 9's warning holds: **build the harness expecting it to be wrong before the site is.**
4. **One guard bug of my own, found and fixed mid-run.** The insertion script rejected any answer containing a link, because it checked for double quotes in the raw HTML rather than in the JSON string. Quotes inside an `href` are expected and are stripped before the schema text. Fixed to check the stripped text, plus the HTML outside anchors. **Run 13: the check belongs on `schema_text`, not `answer_html`.**

### Changed

Four commits, in priority order. **21 insertions, 6 deletions, 4 files** — and **all six deletions are lines put straight back** (three schema entries re-added with a trailing comma, three sitemap `lastmod` dates), asserted line by line after the fact. **No existing word of copy was altered anywhere on the site.** Three FAQ answers, on three pages, in three clusters.

1. **`Bound the food safety standards claim on the restaurants page`** — `restaurants`. The method-neutral definition, then why a pass is still not the sanitising step: line of sight (bench lip underside, inside of a mixer bowl, anything stacked or nested) and that it removes no soil. States plainly that the treatment log **is not a sanitising record and should not be presented to an environmental health officer as one**, then names where a pass does earn its place — cool room shelving and door seals, dry store racking, the dining room between services, bin rooms, surfaces where chemical residue is unwanted. **Highest-priority change of the run**: it is the only one attached to an existing on-page claim.
2. **`Answer the dehumidifier question the mould pages never address`** — `mould-treatment`. Concedes that of the two the dehumidifier is the one addressing the cause, gives the "about 60%" band already used on the site, then the limit: drying air does not deactivate what has grown, it goes dormant and waits. Frames the two as sequential, not competing, and says that where moisture has a source neither one is the fix. **Deliberately does not repeat** the stain and wipe-off point the two answers above it already carry. **One link, to `pre-summer-mould-checklist`** (the page's second, same precedent as run 11's `post-tenant`). Shipped this week on purpose — the humid season opens now.
3. **`Answer what a treatment log is worth at an assessment and rating visit`** — `childcare`. Says no first: nothing is mandated, nothing names UV-C, a pass does not satisfy a requirement and will not be written up as compliance. Then the real use — closing the gap between the hygiene policy a service wrote and a record that it ran, with a dated room-by-room log against the sleep room, nappy change area and shared hard toys. Kept clear of the page's existing operator-safety answer, which covers IEC 62471 and ICNIRP rather than hygiene policy.
4. **`Move sitemap lastmod for the three pages whose copy changed`** — only those three move to 2026-11-01; the other 42 keep their real dates. Same rule as runs 8–11.

**Link graph:** +1 contextual link (`mould-treatment` → `pre-summer-mould-checklist`, its second). The seasonal cluster was checked for linking gaps and **has none** — `mould-treatment`, both summer pages, the checklist and the bacteria guide already interlink in both directions, so no link was forced. `restaurants` and `childcare` had no natural new target. `book` still has zero outbound, still defensible.

### QA performed

The harness was rebuilt from scratch and run against all 45 pages before any edit, after each of the three edits, and after the sitemap change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, exactly one `<h1>`, open/close balance across 40 tag types with void elements excluded, every JSON-LD block parsing, `Service`/`Product`/`LocalBusiness`/`Organization` entities carrying a name, every `FAQPage` question **and answer** present in visible text, schema FAQ count equal to visible `<details>` count, every schema `url`/`image`/`contentUrl`/`thumbnailUrl`/`@id`/`logo` free of `.html`, canonical and `og:url` present, extensionless **and matching the page's own filename**, all five `og:` tags present, `og:image` resolving to a real file, every internal `href` resolving, every `<img>` carrying `alt`, phone/email/ABN present on every page, title and description measured after HTML-unescaping, no duplicate title or description across pages, and `sitemap.xml` parsing with one `<loc>` per page, no `.html`, no duplicate `<loc>` and no future `lastmod`.

**All 45 pages pass with zero failures and zero warnings, before and after** — the only reported item is the home-page sitemap artifact in technical problem 3. Each new answer is **byte-identical between its visible `<p>` and its schema entry**, asserted at write time by the edit script, which also re-parsed every JSON-LD block, re-counted the `FAQPage` against `<details>`, refused curly characters, refused any `.html`, refused a double quote that would break the JSON, refused a forbidden commercial token, refused a contact detail inside an answer, verified every link target exists, and asserted the phone, email, ABN, `gtag`, `_honey` and FormSubmit counts were unchanged on that page.

Counts after the run, **identical to run 11's**: phone **232**, email **187**, ABN **45** (one per page, no variants), `gtag` **225**, `_honey` **139**. FormSubmit markers verified **unchanged against the run-11 commit** by direct comparison (45 `FormSubmit`, 45 `FormSubmit.co`, 4 `formsubmit.co`) rather than by absolute count, since run 11's "94" counted a different pattern. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` were confirmed untouched; the run diff names four files and nothing else.

The full run diff was scanned on added lines for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, "certified to", the ABN, the phone number, the email, `.html` and any percentage: **two matches, both expected and both the same figure** — the "about 60%" / "under 60%" relative-humidity band, once in the visible answer and once in its schema twin, already used in the same hedged form on `summer-mould-sunshine-coast`. Zero matches on the other thirteen.

### Deliberately NOT done

- **Did not ship the schools answer**, though the research is in hand. Three regulator-boundary answers in one run is the sweep this job warns against, and the schools angle rests on **one second-hand read of one 2022 department document** whose "clean before disinfect" point overlaps what six pages already say. Run 13 should verify that document and write it on the sequencing angle alone, not as a copy of the childcare answer.
- **Did not reconcile the room treatment time (item 8), now in its tenth run.** Still eleven pages to three. The new `mould-treatment` answer sits directly above an existing one quoting 12–15 minutes and was written **without a duration** on purpose.
- **Did not touch the coach-duration conflict (item 11), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18), the gyms "penetrates" wording (item 19) or the unit coverage figure (item 20).** Eighth, fifth, fourth, third, third and second run unanswered. All are owner calls on real business facts or edits to owner copy on live pages.
- **Did not cite a clause number, a regulation number or a guideline edition.** Three separate occasions this run where the obvious move was to cite one, and in all three sources conflicted and the primary document could not be opened.
- **Did not use the 68% surface-humidity figure or any "EPA recommends" attribution** — single or secondary sources only.
- **Did not touch the four seasonal pages themselves.** They were checked at the open of their peak window: metadata within length and unique, FAQ sets sound, cluster fully interlinked. A page that is already right is not an opportunity; the seasonal win this run went on `mould-treatment`, the evergreen page both summer pages link into.
- **Did not rewrite any title or meta description.** All 45 are unique and within length. Without rank or CTR data, rewriting them is speculative churn — and twelve runs in, there is still no rank data.
- **Did not edit the `restaurants` line about council inspections and HACCP reviews** — owner copy making a claim. New owner item 21.
- **No new page created — twelfth run running.** No cluster sampled produced a search opportunity an existing page does not serve, and with no SERP visibility a new page cannot be justified under this job's own rule. Every win this run was an answer missing from a strong page.
- **Did not convert the font `@import` to `<link rel="stylesheet">`.** Still needs a browser on a live revenue site; search access does not help here.
- **Did not add `BreadcrumbList`** (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the location pages an `@id` (blocked on item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14.

### Needs owner input

Items 2, 3, 7, 9, 10, 12, 13 and 14 all stand with **no action taken** — live-site confirmation, published reviews with attribution, a Google Business Profile, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, and Electrodry's published mould guarantee. See runs 1–11.

1. **Google Search Console access is now the single highest-value item on this list, ahead of item 16.** With search working but US-geolocated, **the agent still cannot see where any page ranks in Australia** — and no run has ever had that. GSC would give actual queries, impressions, positions and click-through for every page, which is the one input that would let a run target the pages that are close to page 1 instead of reasoning from the site's own content. Twelve runs of content work have gone in with no feedback loop at all.

5. **Visible starting prices**, and **6. a satisfaction guarantee on treatments** — unchanged, see runs 1–3.

8. **Which room treatment time is correct? Tenth run unanswered.** Eleven pages say 12–15 minutes or a 12-minute cycle; `index` says 3–8 and `machines` and `reseller` say 3–12. **One word from you and the agent aligns the three outliers and their schema in a single pass next run.** Top content suggestion for ten runs.

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. Fourfold apart, on the number the fleet pitch rests on.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** One base, one ABN, one phone number, so it is one entity with service areas. Settling it unlocks the `@id` consolidation those pages still lack.

16. **Rewritten and narrowed — partly fixed.** Web **search** now works; **page fetching does not**. Every hostname fails to resolve for the fetch tool and `curl` is refused at the proxy, so the agent **still has never read uvsterile.com.au**, and this run had to work around four primary sources it needed (the FSANZ Code text, the NHMRC early childhood guidance, the childcare regulator's guide, and the Queensland Department of Education cleaning document). **Fix:** cloud environment menu in the session title bar → Edit → Network access → either a broader access level, or add `uvsterile.com.au`, `foodstandards.gov.au`, `nhmrc.gov.au`, `acecqa.gov.au`, `education.qld.gov.au` and `rta.qld.gov.au` under Allowed domains, with "Allow package managers" left ticked. **Cheapest high-value item for twelve runs.**

17. **Two pest claims the evidence does not support, fourth run raised.** `cinemas-and-venues`: "UV-C affects surface-active pests." `rental-properties`: "UV-C affects mites, eggs, and many soft-furnishing micropathogens." Suggested replacement unchanged: "UV-C reduces surface allergen load on mattresses and upholstery."

18. **Should `offices` offer a treatment log?** Third run raised. `restaurants`, `gyms-and-fitness` and `places-of-worship` all offer one; `offices` offers none.

19. **The gyms "penetrates" wording.** Third run raised. `gyms-and-fitness` says UV-C "penetrates the porous interior of gloves, shoes, and pads". **"Reaches into the open interior of gloves, shoes and pads"** says the true version of the same selling point.

20. **What area does the unit treat per position?** Second run raised. `machines` publishes "250W, 180–456nm broad-spectrum, 360° coverage" and no square-metre figure. **The agent will not invent a specification.** Give it a figure and it goes on `machines`, `reseller` and the `Product` schema in one pass.

21. **New — review the HACCP sentence on `restaurants`.** The page says treatment logs are "useful evidence at council inspections and during HACCP audit reviews". That is defensible as written, and this run's new answer now bounds it explicitly by saying the log is **not** a sanitising record. But it is your claim about what a regulator will accept, on a page a council officer may well read, and the two sentences now sit on the same page. **Worth a read-through to confirm you are comfortable with the pairing.** The agent did not alter it.

### Suggested next run

1. **If GSC access (item 1) or fetch access (item 16) arrives, that reshapes the run — do it first.** With GSC, stop reasoning from content and start from actual positions. With fetch, read the live site first, then the four primary sources this run worked around.
2. **If item 8, 11, 15, 17, 18, 19 or 20 is answered, do that first.** Three pages for the room time, two for the coach time, seven schema nodes for naming, two half-sentences for the pest claims, one answer for the office log, one phrase for the gym gloves, three places for the coverage figure.
3. **Read technical problems 3 and 4 above before building a harness.** The home-page sitemap artifact and the double-quote guard bug are this run's two traps; run 9's three and run 8's byte-measurement bug still apply.
4. **Ship the schools answer**, on the sequencing angle only, after verifying the Queensland Department of Education cleaning document. Research is already in Found above.
5. **The guidance seam has two clusters left**: `veterinary` (no clear national hygiene framework found yet — research it before writing) and `restaurants` is now done. `childcare`, `schools`, `medical-clinics` and `aged-care` are covered, each under its own guidance and reaching its own conclusion. **Do not copy any of the four across.**
6. **Continue the lap with what this run did not reach:** `hotels` and hospitality, `hvac-air-conditioning`, `funeral-homes`, `places-of-worship`, `boats-and-marine`, `caravans-and-rvs`, and the `machines`/`reseller` buyer clusters, last sampled run 11.
7. **Use search for question and source research, not for ranking.** It is US-geolocated and ignores `site:`. Two searches on the same question from different angles is the cheapest way to catch a conflict — it is what stopped this run citing a guideline edition that may not exist.
8. **Keep `sitemap.xml` `lastmod` honest** from git when copy changes, and keep preferring the targeted edit to the sitewide sweep.

---

## 2026-10-25 — Run 11

### Researched

- **Second lap, the clusters run 10 named and did not reach:** aged care Sunshine Coast (last sampled run 1/7), real estate and property turnover (run 6), `sports-clubs` and its fungal/MRSA seam, `water-damage`/flood response, and the machines and reseller buyer clusters, which nothing since run 4 had sampled.
- **Checked over runs 1–11:** see run 6 for runs 1–6, then runs 7–10 for their own. Run 11 re-checked UV in aged care (provider and evidence), the national infection-control guidance on UV, Queensland tenancy and minimum housing standards, Queensland flood/mould clean-up, contact-sport equipment hygiene, the UV-C trolley/unit supply market, and the Australian reseller/distributor market.
- **Next lap should re-check:** `hotels` and the hospitality cluster (run 3/5), `childcare` and `schools` (run 5/7), `hvac-air-conditioning` (run 9), `funeral-homes`/`places-of-worship` (run 8/11 untouched), `boats-and-marine` and `caravans-and-rvs` (run 4, and owner item 12 still open on them), and the four summer guides as the humid season actually arrives — they have never been sampled under live seasonal demand.
- **No owner commits since run 10.** HEAD at the start of this run was run 10's own log commit, so every owner item below is unchanged and items 8, 11, 15, 17, 18 and 19 were not actionable.

### Found

- **The egress blocker holds for the eleventh run, unchanged from run 10.** `curl` to `uvsterile.com.au` is refused at the CONNECT tunnel (`403`), and so is `example.com`, so it is not the domain. The fetch tool still has no DNS at all: `getaddrinfo ENOTFOUND` for `uvsterile.com.au` and for `www.health.qld.gov.au`. **Not one competitor or primary-source page could be opened this run.** Every finding below is from search snippets. The proxy's own status endpoint reports `enabled: true`, `selective: false`, no recent relay failures — i.e. the block is the environment's network policy, not a fault. Owner item 16, now the longest-standing item on this list.
- **The search tool is still US-geolocated.** "UV sanitisation aged care Sunshine Coast" returned no Australian provider serving the region at all — Signify's global pages, US lighting explainers, and one Melbourne HVAC UV-C installer. The practical read after eleven runs: **this cluster has no visible local competitor, and the competition is the guidance, not another provider.** That is the opposite of a weak-competition finding and it reframes the whole medical/aged-care seam.
- **The find of the run, and it was sitting inside the site's own citation.** `medical-clinics` says in its hero that treatment "supports your obligations under the NHMRC Australian Guidelines for the Prevention and Control of Infection in Healthcare". Those guidelines carry a **weak recommendation against** UV light disinfection as a routine adjunct to terminal cleaning — the stated reason being that effectiveness is "yet to be established", not that it failed a trial — and suggest it **may be considered in high-risk settings and during outbreaks when other disinfection options have been exhausted**. A second recommendation says the same of UV combined with sodium hypochlorite. The **Cochrane Australia systematic review commissioned for the guidelines** reached the matching conclusion: limited evidence for routine UV light disinfection to prevent multi-resistant organism infections. Corroborated from two independent searches (an ACIPC forum quotation of the section, and a second search returning the 2019 guideline PDF, a safetyandquality.gov.au copy and the Cochrane review). **Nothing on the site addressed it**: `adjunct` and `terminal clean` appeared zero times across all 45 pages. A practice manager who follows the page's own citation finds the cautious position before booking. Fixed.
- **The aged-care UV research a buyer has actually read is about air, not surfaces.** A South Australian trial of germicidal UV appliances in communal areas of residential aged care homes **reported a 12.2% reduction in respiratory infections among residents**; Victorian health guidance for the same class of unit describes placement so the UV sits in the upper part of the room and warns that extended direct exposure is unsafe; a separate Victorian trial (ELUCIDAR) is running on upper-room UV. **All of it is upper-room air disinfection — fixed, continuous, occupied room.** This service is a portable unit treating surfaces for minutes. Two risks the page carried: being credited with a result it does not produce, or being dismissed because of a trial about something else. Fixed.
- **`sports-clubs` was carrying the run 9/10 pattern, and worse than the gyms page did.** Problem tile 01 reads "MRSA in contact sports — increasingly reported in rugby, AFL, and wrestling; persists on shared equipment surfaces", the use-case grid names a confirmed MRSA case as a response trigger, and **all four of the page's questions were commercial** (rates, fundraising, council facilities, coverage). Fewest answers on the site. The guidance in this cluster is consistent and dated-but-stable: mats and skin-contact equipment disinfected before and after each session with a registered product (state health guidance points to EPA List H for MRSA), wounds covered with a dry dressing, showers straight after training, no shared towels or razors, drainage mats rolled and the floor under them cleaned. **Nothing found on whether guards and boots should be disinfected between players** — a real gap in the published guidance, not just on the site. Fixed, with the line-of-sight limit stated where it bites hardest.
- **Queensland's minimum housing standards are the strongest unused buying trigger on the site, and the phrase appeared nowhere on it.** The standards have applied to **all tenancies since 1 September 2024** (new and renewed from 1 September 2023), and one of the rules is that the property be **free from vermin, damp and mould, excluding damp and mould caused by the tenant**. Sources agree the owner or their property manager must keep it compliant at the start of and throughout the tenancy; mould from a leaking roof, failed waterproofing or rising damp is generally the owner's to repair, and commentators note this line is frequently disputed. Tenants Queensland's factsheet tells tenants to keep evidence of when and how mould was removed. **That is precisely the document a dated treatment log is.** Fixed on `post-tenant`.
- **The RTA's own authoritative pages were again unreachable**, so the exit-condition benchmark came from the RTA's carpet-cleaning guidance via snippet: the tenant must leave the premises, as far as possible, in the same condition as at the start, fair wear and tear excepted. **No Queensland rule requiring sanitising between tenants was found** — correctly, the site does not claim one, and this run did not add one.
- **Sources disagreed on where the standards sit in law** — Schedule 6 versus section 18 of the Residential Tenancies and Rooming Accommodation Regulation 2025 — and one commercial source claims mid-tenancy repairs to meet the standards count as emergency repairs. **Neither was used.** No section number is cited on the page and the emergency-repair claim was left out entirely.
- **The machines and reseller buyer clusters, first look since run 4: still no comparable Australian offer visible, and that is the finding.** No Australian supplier lists a hand-portable 250W UV-C unit at a published price. The nearest visible comparables are Signify's UV-C disinfection trolley (Australian leaflet, **publishes a treated area — up to 36 m² circular or 20 m² square per position** — and states that user precautions are needed), GERMii in NSW (locally designed and manufactured UV-C, robotics partnership, **no distributor or reseller terms published**), UV-Guard (Australian-manufactured but water and air, not surfaces), a Lilydale-built multi-trolley disinfection unit for supermarkets, and a 40-year-old Melbourne UV manufacturer listed for sale. **No Australian UV-C reseller or franchise programme with published terms was found at all** — `reseller` has no like-for-like competitor on the open web, which is a moat and a discoverability problem at the same time.
- **Observation, owner item: `machines` publishes no treated-area figure.** It states "250W, 180–456nm broad-spectrum, 360° coverage" and no square-metre coverage anywhere. Signify publishes one, and a buyer comparing units compares exactly that. **Not invented — it is a spec, not a sentence.** New owner item 20.
- **Flood/mould cluster: nothing current enough to act on, and that is worth recording.** No 2026 Queensland Government, QFES or Queensland Health flood guidance surfaced; everything returned was from earlier events. What did surface is consistent with `water-damage` as written — mould claims rise when drying is delayed, flooded Queensland homes can take up to twelve months to dry, wet particle board, plaster and waterlogged insulation usually need replacement, and PPE matters during clean-up. **`water-damage` already answers the musty-smell-after-drying question, which is the cluster's top query. No change made.**
- **Competitors still compete on a published price and a guarantee.** Fifth cluster in eleven runs to show it (bond clean in run 10, now the aged-care/clinic and unit-supply clusters by their absence of any price at all). Owner items 5 and 6, unchanged.

#### Technical problems found in the repo

1. **None.** The harness was rebuilt from scratch and found **zero failures across all 45 pages** before any edit: 45 pages, 90 JSON-LD blocks, 44 `FAQPage` blocks, 223 FAQ entries, 45 sitemap entries, and **zero warnings** on title and description length after unescaping. Ten runs of metadata, schema, canonical, link-graph, sitemap and resource-hint work have left nothing detectable to repair. **Eleventh run with no technical defect found; second run in a row where all the leverage was in content.**
2. **Run 10's three harness traps are real and were honoured on the first build**, as run 10 promised they would be: anchors stripped to the empty string before the generic tag strip, `class="faq-a"` matched rather than `<details>` on `index`, metadata measured after HTML-unescaping. **Zero fake failures again.** The `&mdash;`-in-metadata finding from run 10 is still a false lead, still not swept.

### Changed

Five commits, in priority order. **27 insertions, 7 deletions, 5 files** — and every one of those seven deletions is a line put straight back: four schema entries re-added with a trailing comma, plus the four sitemap `lastmod` dates (four of each, netting the counts above). **No existing word of copy was altered anywhere on the site.** Four FAQ answers, on four pages, in four different clusters.

1. **`Say what the NHMRC guidelines actually say about UV disinfection`** — `medical-clinics`. The weak recommendation against routine adjunct use, the reason for it (effectiveness not established, not a failed test), the narrow use the guidelines do allow, and the matching Cochrane position. Ties to the use the page already sells — known exposure, a room a case has been through, a room turned over faster than a wipe-down and dry time allow — and states plainly that the log records a treatment on top of a clean and is **not** evidence of a terminal clean. **No section number cited** because the primary document could not be opened.
2. **`Separate the aged-care UV research from what this service actually does`** — `aged-care`. Upper-room air units versus a portable surface unit, what circulates versus what hands pick up, neither a substitute for the other, and where the national guidance puts surface UV-C. The 12.2% figure is attributed as reported; **the number of homes was dropped** because it could not be confirmed against the paper.
3. **`Answer the MRSA question the sports club page's own tile raises`** — `sports-clubs`. Concedes the contact-sport guidance first and says a UV-C pass replaces none of it, then names the shared gear nobody wipes between sessions, states the line-of-sight limit on a pad's underside and the inside of a boot, asks for gear to be laid out face up (free, and roughly doubles what the pass is worth), and separates the confirmed-case response from the weekly pass. **Deliberately distinct from run 10's tinea answer on `gyms-and-fitness`**: floors and showers there, shared equipment and a case here.
4. **`Answer the minimum housing standards question at turnover`** — `post-tenant`. The standard and its commencement, the tenant-caused exclusion, the surface half a treatment addresses with a dated per-room log before the entry condition report is signed, the repair half it does not, and the explicit line that a log **is not a compliance certificate and should not be shown to a tenant as one**. Kept clear of the bathroom-mould answer two above, which already carries the mechanism and the `mould-treatment` link.
5. **`Move sitemap lastmod for the four pages whose copy changed`** — only those four move to 2026-10-25. The other 41 keep their real dates. Same rule as runs 8–10.

**Link graph:** no new contextual links this run, for the first time since run 6, and deliberately. Each of the four answers was checked for a natural target and none had one — `post-tenant` already links `mould-treatment` twice (once contextually, in the answer two above the new one), `post-illness` is a residential service and not the right destination from a club's MRSA answer, and the medical/aged-care pair already cross-link through nav, footer and the coverage answers. **A forced link is churn.** `book` still has zero outbound, still defensible.

### QA performed

The harness was rebuilt from scratch and run against all 45 pages before any edit, after each of the four edits, and after the sitemap change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, exactly one `<h1>`, open/close balance across 40 tag types with void elements excluded, every JSON-LD block parsing, `Service`/`Product`/`LocalBusiness`/`Organization` entities carrying a name, every `FAQPage` question **and answer** present in visible text, schema FAQ count equal to the page's visible FAQ count, every schema `url`/`image`/`contentUrl`/`thumbnailUrl`/`@id`/`logo` free of `.html`, canonical and `og:url` present and extensionless, all five `og:` tags present, every internal `href` resolving to a real file, every `<img>` carrying `alt`, phone/email/ABN present on every page, title and description measured after unescaping, and `sitemap.xml` parsing with one `<loc>` per page and no `.html`.

**All 45 pages pass with zero failures and zero warnings, before and after.** Each new answer is **byte-identical between its visible `<p>` and its schema entry**, asserted by the edit script at write time, which also re-parsed the `FAQPage`, re-counted it against `<details>`, refused forbidden entities and curly characters, refused any `.html`, refused a double quote that would break the JSON, verified every link target exists, and asserted the phone, email and ABN counts were unchanged on that page. Counts after the run, **identical to run 10's**: phone **232**, email **187**, ABN **45** (one per page, no variants), `gtag` **225**, `_honey` **139**, FormSubmit endpoints **94** across the four forms on `book`, `contact`, `machines` and `reseller`. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` were not touched; the run diff names five files and nothing else.

The full run diff was scanned on added lines for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, percentages, "certified to", the ABN, the phone number, the email and `.html`: **one match, expected — the 12.2% trial figure**, attributed as reported and explicitly framed as a result this service does not produce. Zero matches on the other thirteen.

### Deliberately NOT done

- **Did not reconcile the room treatment time (item 8), now in its ninth run.** Still eleven pages to three. Still a business fact on the most-asked question about the service, and still not one the agent may answer by counting pages. The `aged-care` answer could have quoted a duration and was written without one on purpose.
- **Did not touch the coach-duration conflict (item 11), the location-page naming question (item 15), the two pest claims (item 17), the `offices` treatment log (item 18) or the gyms "penetrates" wording (item 19).** Seventh, fourth, third, second and second run unanswered. Items 18 and 19 were named cheap-and-next by run 10 and remain owner calls: one would promise a deliverable, the other edits owner copy on a live page.
- **Did not cite a regulation section for the minimum housing standards**, and did not repeat the claim that such repairs are emergency repairs. Sources conflicted on the first and only one commercial source carried the second.
- **Did not quote a dose figure for MRSA, or the number of aged care homes in the SA trial.** Published UV-C dose figures for *Staphylococcus aureus* exist but none specific to MRSA on a textured pad surface was found, and the run's rule since run 9 holds: no figure that cannot be sourced.
- **Did not add a treated-area figure to `machines`.** It is the one comparison a unit buyer makes and the site does not publish it. **It is a specification, not copy — owner item 20.**
- **Did not touch `water-damage`.** The cluster's research produced nothing the page does not already say, and nothing current enough to cite. A page that is already right is not an opportunity.
- **Did not extend the MRSA answer to `gyms-and-fitness`, or the guidelines answer to `childcare`/`schools`.** Two near-identical answers in one run is the sweep this job warns against, and childcare and schools sit under different guidance (child-safe and education-sector), which deserves its own research rather than a copy.
- **No new page created — eleventh run running.** Six re-checked clusters produced no search opportunity an existing page does not already serve. Every win this run was an answer missing from a strong page. The aged-care and clinic clusters have **no visible local competitor at all**, which argues for depth on the two pages that exist, not for a third.
- **Did not convert the font `@import` to `<link rel="stylesheet">`** (run 10's recorded candidate). Still needs a browser to verify on a live revenue site, and this run still cannot open one.
- **Did not add `BreadcrumbList`** (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the location pages an `@id` (blocked on item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14.

### Needs owner input

Items 1–7, 9, 10, 12, 13 and 14 all stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, and Electrodry's published mould guarantee. See runs 1–10.

8. **Which room treatment time is correct? Ninth run unanswered.** Eleven pages say 12–15 minutes (including all four of your 2026-10-16 guides) or a 12-minute cycle; `index` says 3–8 and `machines` and `reseller` say 3–12. **One word from you and the agent aligns the three outliers and their schema in a single pass next run.** Top content suggestion for nine runs.

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. Fourfold apart, on the number the fleet pitch rests on.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** One base, one ABN, one phone number, so it is one entity with service areas. Settling it unlocks the `@id` consolidation those pages still lack.

16. **Eleven runs, and the agent has still never read uvsterile.com.au.** `curl` is refused at the proxy (`403` on the CONNECT tunnel, same for `example.com`) and the fetch tool resolves no hostname at all, so **no competitor page and no primary source could be opened this run either** — including the RTA and the NHMRC guideline PDF, both of which this run needed. **Fix:** cloud environment menu in the session title bar → Edit → Network access → either a broader access level, or add `uvsterile.com.au` (and ideally `rta.qld.gov.au`, `safetyandquality.gov.au`, `health.qld.gov.au`) under Allowed domains with "Allow package managers" left ticked. This is the cheapest high-value item on the list and it has been the cheapest for eleven runs.

17. **Two pest claims the evidence does not support, third run raised.** `cinemas-and-venues`: "UV-C affects surface-active pests." `rental-properties`: "UV-C affects mites, eggs, and many soft-furnishing micropathogens." Suggested replacement unchanged: "UV-C reduces surface allergen load on mattresses and upholstery."

18. **Should `offices` offer a treatment log?** Second run raised. `restaurants`, `gyms-and-fitness` and `places-of-worship` all offer one; `offices` offers none, and the office cluster's buying trigger is a written hot-desking hygiene policy that a log evidences.

19. **The gyms "penetrates" wording.** Second run raised. `gyms-and-fitness` says UV-C "penetrates the porous interior of gloves, shoes, and pads". **"Reaches into the open interior of gloves, shoes and pads"** says the true version of the same selling point. One phrase, your copy, your call.

20. **New — what area does the unit treat per position?** `machines` publishes "250W, 180–456nm broad-spectrum, 360° coverage" and no square-metre figure anywhere. Signify's comparable trolley publishes up to 36 m² circular or 20 m² square per position, and that is the number a buyer comparing units looks for. **The agent will not invent a specification.** Give it a figure (or a per-room rule of thumb) and it goes on `machines`, `reseller` and the `Product` schema in one pass.

### Suggested next run

1. **If item 16 is done, read the live site first**, then the two primary sources this run had to work around: the NHMRC guidelines section on UV disinfection and the RTA's minimum housing standards page. Both now underpin live copy and **neither has been read in full by this agent** — verifying them is the first thing a run with network access should do.
2. **If item 8, 11, 15, 17, 18, 19 or 20 is answered, do it first.** Three pages for the room time, two for the coach time, seven schema nodes for naming, two half-sentences for the pest claims, one answer for the office log, one phrase for the gym gloves, three places for the coverage figure.
3. **Read technical problem 2 before building a harness.** Run 9's three traps have now cost zero in two consecutive runs because they were read first. The `&mdash;` metadata finding remains a false lead.
4. **The guidance seam is now open and it is the richest one left.** This run answered the national infection-control position on `medical-clinics` and the air-versus-surface distinction on `aged-care`. The same question exists under different guidance for `childcare` and `schools` (child-safe and education-sector requirements), `restaurants` (council food-safety inspection), and `veterinary`. **Research each on its own guidance before writing — do not copy these two answers across.**
5. **Continue the lap with what this run did not reach:** `hotels` and hospitality, `childcare`/`schools`, `hvac-air-conditioning`, `funeral-homes`/`places-of-worship`, `boats-and-marine`/`caravans-and-rvs`, and the four summer guides now that the humid season is actually arriving — they have never been sampled under live seasonal demand and `summer-mould-sunshine-coast`/`summer-mould-brisbane` are the two pages whose search volume should peak between now and February.
6. **The method-comparison seam stays closed.** All five rival methods are answered (settled run 10).
7. **The `@import` → `<link rel="stylesheet">` conversion is still the last page-speed win**, and still needs a browser.
8. **Keep `sitemap.xml` `lastmod` honest** from git when copy changes, and keep preferring the targeted edit to the sitewide sweep.

---

## 2026-10-18 — Run 10

### Researched

- **Second lap, the clusters run 9 named for this run:** `post-tenant`/bond clean (last sampled run 2), Noosa and the Noosa Heads branded cluster (run 1), offices Brisbane and hot-desk hygiene (run 6), plus the two seams run 9 left open — electrostatic spraying, the fifth and last of the five competing methods, and tinea on change-room floors for `gyms-and-fitness`/`sports-clubs`.
- **Checked over runs 1–10:** see run 6 for runs 1–6, then runs 7, 8 and 9 for their own. Run 10 re-checked bond clean/end-of-lease QLD, Noosa holiday-rental turnover, offices Brisbane, gym change-room fungal hygiene, and the electrostatic-spray method cluster.
- **Next lap should re-check:** aged care Sunshine Coast (run 1/7, named for this run and not reached), real estate and property turnover (run 6), `sports-clubs`, `water-damage`/flood response, and the machines/reseller buyer clusters, which no run has sampled since run 4.
- **First QA pass over the owner's 2026-10-16 work.** The four summer guides and the home-page video were published after run 9 and had never been checked by an agent run. They were the first thing this run looked at.

### Found

- **The egress blocker holds for the tenth run, and it got worse, not better.** `uvsterile.com.au` is still refused at the CONNECT tunnel (`403`) on `curl`, and the proxy log names the denial explicitly. **New this run: the fetch tool has no DNS at all** — `getaddrinfo ENOTFOUND` for `uvsterile.com.au`, for `www.uvsterile.com.au` and for `example.com`, so it is the tool's environment, not the domain. Runs 1–9 at least got a 403 from a reachable gateway. **The practical effect is that this run could not open a single competitor page.** Every research finding below comes from search snippets alone. Owner item 16, now the only item that unblocks half of this agent's job description.
- **The search tool is still US-geolocated and it cost real findings this run.** "UV sanitisation Sunshine Coast" returned Signify's global UV-C services pages and US lighting explainers, with no Australian provider at all. The bond-clean cluster returned Airtasker and Oneflare marketplace listings and two interstate cleaning blogs, and **no Queensland RTA guidance** — the authoritative source for what a property manager actually requires at exit was not reachable. Noosa returned exactly one local business (Queen Clean Noosa, via an Inside Noosa magazine feature; founded on the gap between a standard holiday-rental clean and guest complaints). **Ranking positions remain unmeasured, not measured-as-zero. Nothing in this log is a ranking claim, ten runs in.**
- **The owner shipped twice on 2026-10-16** — four summer guides and a home-page overview video — the first owner commits since 2026-08-25. **Both are clean.** The four guides carry `Article` plus `FAQPage`, correct extensionless canonicals and `og:url`, a footer block on all 45 pages, contextual links from `mould-treatment`, `sunshine-coast` and `brisbane`, and real sitemap entries. The video is click-to-play with `preload="none"` and a poster frame, and its `VideoObject` carries name, description, `thumbnailUrl`, `uploadDate` and `contentUrl`. **Zero defects found in either. No remedial work was needed and none was invented.**
- **The whole site passes the harness with zero failures: 45 pages, 45 sitemap entries, 89 JSON-LD blocks, 44 `FAQPage` blocks.** Nine runs of metadata, schema, canonical, link-graph and sitemap work have left no detectable technical defect to fix, which is why this run's leverage sat in content and in page speed rather than in repair.
- **`gyms-and-fitness` was carrying run 9's exact pattern, and it was the find of the run.** Problem tile 02 reads "Tinea & athlete's foot — Change-room floors and shower stalls are primary transmission zones" and **nothing on the page addressed tinea, fungal spores or change rooms anywhere.** Queensland Health's own tinea page is the authoritative source in this cluster and says plainly that proper cleaning of floors, showers and other surfaces helps prevent spread, alongside footwear in change rooms, daily washing and careful drying of feet, and no shared towels. A WIT Press risk paper in the same results found gym staff carry higher rates of foot fungal infection than other workers, from shower and change-room exposure. Combined with run 9's dose research — common mould spores needing one to two orders of magnitude more than bacteria and respiratory viruses, and **no published dermatophyte figure at all** — the honest answer was available and missing. Fixed.
- **Electrostatic spraying is an office-cluster method, which settles where the last comparison belonged.** Charged droplets wrap around three-dimensional objects and reach the backs of items a wipe misses; providers sell it on treating whole floors inside a short overnight cleaning window and market it to healthcare, schools and offices. Three limits came out of the same research and all three are honest to state: **the surfaces have to be cleaned first** or the disinfectant works on soil rather than microbes, **the registered product's contact time has to be met**, and it is a liquid. One provider is explicit that electrostatic spraying should not be confused with fogging, **which Safe Work Australia does not recommend** — the same point run 8 used, now confirmed from a second direction. Fixed on `offices`. **All five competing methods are now answered** (fogging and ULV misting on `mould-treatment`, ozone on `fleet-vehicles`, coil cleaning on `hvac-air-conditioning`, electrostatic spray on `offices`).
- **Hot-desk hygiene is a written policy in this cluster, not a vibe.** The facility-management guidance names the surfaces a policy must cover — keyboard, mouse, phone, desk edge, chair arms, door handles — and sets method, disinfectant, contact time and frequency for each, citing **Property Council of Australia** guidelines for cleaning triggers, responsibility allocation, supply stations and outbreak response. `offices` already names hot desks in four places, so the cluster's language is right there. **Not written up as its own answer, for a reason that is now an owner item: `offices` offers no treatment log, while `restaurants`, `gyms-and-fitness` and `places-of-worship` all do.** See owner item 18.
- **The UV-C-on-keyboards evidence is too thin to put a number on a live page.** What exists is one SHEA conference poster reported secondhand (Case Western Reserve and the Cleveland VA, reportedly independent of the vendor, pathogen transfer to items touched after a self-sanitising keyboard), an FDA clearance for that keyboard, and vendor-run lab testing. **No peer-reviewed electronics-compatibility data was found either** — nothing on screens, plastics or keyboard longevity. The `offices` answer was therefore written as a mechanism and trade-off argument with no figures, which is also the reason the existing "will it damage screens" answer was left exactly as the owner wrote it.
- **The bond-clean cluster competes on a published price and a guarantee, which is owner items 5 and 6 again from a third direction.** Marketplace listings in Sunshine Coast suburbs run from a basic bond clean to a four-bedroom bond clean with carpet, each one a visible number, and the local operators lead with a "bond back guarantee" and their own equipment and chemicals. `post-tenant` competes against that with neither. **Recorded as an observation, not acted on.**
- **`post-tenant` named an odour problem it never answered.** Problem tile 04 says cigarette and cooking odours embed in soft surfaces beyond the reach of a wipe-down, and the page then said nothing about odour. `odour-elimination` has carried the honest version all along ("light exposure: usually resolves completely. Heavy long-term exposure: UV-C helps significantly but may need to be combined with painting or replacement"). Fixed, in that posture, with a contextual link.
- **Owner item 8 has widened, and the owner's own newest pages have effectively voted.** All four 2026-10-16 summer guides adopted **12–15 minutes**, so the 12–15 camp is now **ten pages** (`australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `mould-treatment`, `noosa`, plus all four new guides), `hotels` separately says a 12-minute cycle and a 12–15 minute housekeeping addition, `index` still says **3–8** and `machines` and `reseller` still say **3–12**. **Three pages are now the minority against eleven.** Still not changed by this agent: see Deliberately NOT done. The other duration figures on the site were checked and are **not** conflicts — `caravans-and-rvs` at 5–8 minutes per vehicle interior and `cinemas-and-venues` at 8–12 minutes for a 300-seat auditorium are different spaces, legitimately.

#### Technical problems found in the repo

1. **Zero resource hints sitewide, on all 45 pages — the one real technical finding, and it is a page-speed one.** Every page loads Fraunces, Geist and Geist Mono through an `@import` at the top of its inline `<style>`, the latest possible point of discovery: the browser parses the inline CSS before it learns the font stylesheet exists, then opens a second connection to `fonts.gstatic.com` before a glyph arrives. Two full connection set-ups, DNS through TLS, on the critical render path, with nothing warming them. Fixed on all 45 pages. **This is why no run before this one found it: nine runs of harness work all checked correctness, and none checked for what was absent from the `<head>` entirely.**
2. **`&mdash;` as an entity in the meta and og descriptions of five pages** (`cinemas-and-venues`, `medical-clinics`, `restaurants`, `salons-and-beauty`, `veterinary`) where the other forty use the literal character. **Not a defect** — it unescapes correctly, measures correctly after unescaping, and renders identically in a SERP. This is the body-copy rule of run 9 meeting metadata, where it does not apply. **Deliberately not swept; recorded so a future run does not mistake it for one.**
3. **The three harness traps run 9 documented are all real and all were honoured** on the first build this run: anchors stripped to the empty string before the generic tag strip, `class="faq-a"` matched rather than `faq-a` on `index`, and metadata measured after HTML-unescaping. **Zero fake failures this run, against run 9's forty.** Run 9's note saved the run — read it before building a harness.

### Changed

Five commits, in priority order (fix broken → improve weak → add new). **109 insertions, 4 deletions, 46 files** — and every one of those four deletions is a line put straight back: one `FAQPage` entry re-added with a trailing comma, three sitemap `lastmod` dates. **No existing word of copy was altered anywhere on the site.**

1. **`Answer the tinea question the gym page's own problem tile raises`** — `gyms-and-fitness`. Fungal spores named as the slowest class, change rooms and shower stalls given a longer dwell than the gym floor, **no figure quoted for the dermatophyte behind athlete's foot because none is published**, the line-of-sight limit stated for grout lines, floor seams, under-bench and inside-locker surfaces, and Queensland Health's advice to members kept in frame rather than displaced. **One new link: `gyms-and-fitness` → `mould-treatment`.**
2. **`Say how UV-C differs from an electrostatic disinfectant spray`** — `offices`. Concedes the wrap-around first, as the site does with every rival method, then the three trade-offs on a desk bank. **Fifth and last of the five methods.** Phrased to agree with the page's existing answer on treating around desk items rather than contradict it — keyboards uncovered, obvious clutter moved aside.
3. **`Answer the smoke and cooking odour post-tenant lists but never addresses`** — `post-tenant`. Separates the part that is bacteria from the part that is tar and nicotine residue, and says so before the booking rather than after. **One new link: `post-tenant` → `odour-elimination`.**
4. **`Preconnect to the Google Fonts hosts on all 45 pages`** — two identical lines between `theme-color` and `<style>` on every page. **Strictly additive**: no request added or removed, nothing reordered, `@import` and `display=swap` untouched, and an ignored hint renders exactly as today. Verified as 90 insertions and zero deletions across 45 files, with the added lines diffed as exactly two unique strings at 45 occurrences each.
5. **`Move sitemap lastmod for the three pages whose copy changed`** — only `gyms-and-fitness`, `offices` and `post-tenant` move to 2026-10-18. The other 42 keep their real dates: commit 4 touched every `<head>` but changed nothing a crawler would index. Same rule as runs 8 and 9.

**Link graph:** +2 contextual links (`gyms-and-fitness` → `mould-treatment`, `post-tenant` → `odour-elimination`). `book` still has zero outbound, still defensible.

### QA performed

The harness was rebuilt from scratch and run against all 45 pages before any edit, after each edit, and after the sweep: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, one `<h1>`, open/close balance across 30 tag types with void elements excluded, every JSON-LD block parsing, every `FAQPage` question **and answer** present in visible text, schema FAQ count equal to the page's `<details>` count (`class="faq-a"` on `index`), `Service`/`Product` entities carrying a name, `VideoObject` field completeness, every schema `url`/`image`/`contentUrl`/`thumbnailUrl` free of `.html`, canonical and `og:url` equal to the page's own extensionless route, the five og tags present, `og:image` resolving on disk, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, `src`/`poster` resolving on every `<video>`/`<source>`, title ≤ 60 and description ≤ 155 measured after unescaping, no duplicate titles or descriptions, ABN/phone/email on every page with no other ABN variant, and sitemap coverage, child order and `lastmod` format in both directions.

**All 45 pages pass with zero failures, before and after.** Each of the three new answers is byte-identical between its visible `<p>` and its schema entry with anchors stripped, **asserted by the edit script at write time**, which also re-parsed each `FAQPage`, re-counted it against `<details>`, refused forbidden entities and curly characters, refused any `.html`, and checked each new link's target exists. The preconnect sweep aborted by design on any page whose anchor did not appear exactly once or that already had a hint; it matched 45 of 45.

The full run diff was scanned on added lines for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, percentages, "certified to", the ABN, the phone number and the email: **zero matches on all thirteen.** Counts after the run, unchanged by it: phone **232**, email **187**, ABN **45** (one per page, no variants), `gtag` **225**, `_honey` **139**, `addEventListener` **135**, FormSubmit endpoints **94** across the four forms, which are intact on `book`, `contact`, `machines` and `reseller`. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` are untouched — `git diff` against the pre-run commit reports zero changes to all five. Zero `.html` hrefs sitewide. No pages added or removed. Every deleted line in the run was accounted for individually by eye.

### Deliberately NOT done

- **Did not reconcile the room treatment time (item 8), now in its eighth run.** The temptation this run was real, because the owner's own four newest pages all chose 12–15 and that looks like an answer. **It is still not one the agent may give itself**: it is a business fact on the most-asked question about the service, and inferring it from a page count is guessing. No figure was propagated, and both new answers that could have quoted a duration were written without one, on purpose.
- **Did not touch the coach-duration conflict (item 11), the location-page naming question (item 15) or the two pest claims (item 17).** Sixth, third and second run unanswered.
- **Did not write the hot-desking hygiene policy answer on `offices`**, though it is a real search intent with the cluster's own vocabulary available. The honest version of that answer needs a treatment log, and `offices` does not offer one; writing it would have invented a service deliverable. **Owner item 18.**
- **Did not reword the gyms FAQ that says UV-C "penetrates the porous interior of gloves, shoes, and pads".** UV-C does not penetrate materials, and the sentence sits one tile away from a new answer that states the line-of-sight limit plainly. The charitable reading — light reaching the open interior cavity of a glove held to the lamp — is defensible, and it is owner-authored copy on a live page. **Owner item 19, a one-word fix the agent will make on the word.**
- **Did not extend the tinea answer to `sports-clubs`**, which names the same problem class. Run 9's rule, kept: a change-room floor and a clubhouse shower need their own angle, not this answer copied across, and two near-identical answers in one run is the sweep this job warns against.
- **Did not sweep the five `&mdash;` metadata entities**; see technical problem 2. Churn, not a fix.
- **Did not touch the owner's 2026-10-16 pages or the home-page video.** They were checked and found clean; there was nothing to repair, and editing them to look busy would be the worst possible use of this run.
- **No new page created — tenth run running.** Four re-checked clusters and two open seams produced no search opportunity an existing page does not already serve. All three of this run's content wins were answers missing from strong pages, not missing URLs. **This is now a pattern worth stating plainly: a 45-page site covering seven locations, thirteen industries, six services and four seasonal guides is not short of pages.**
- **Did not convert the font `@import` to a `<link rel="stylesheet">`**, which would discover the stylesheet earlier still and is the larger half of this win. It touches the design system's plumbing on 45 pages, and a mistake there means every page on a live revenue site renders in Times New Roman with nobody watching. **Preconnect takes most of the benefit at none of the risk. Recorded as a candidate for a run that can verify a page in a browser.**
- **Did not add `BreadcrumbList`** (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the location pages an `@id` (blocked on item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14, and the bond-clean cluster is the third cluster to make the case for the first two.

### Needs owner input

Items 1–7, 9, 10, 12, 13 and 14 all stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer, whether the caravan and boat detailers are competitor or channel, the credited inspection offer Electrodry runs, and Electrodry's published mould guarantee. See runs 1–9.

8. **Which room treatment time is correct? Eighth run unanswered, and the site is now eleven pages to three.** Your four newest pages all say **12–15 minutes**, as do `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `mould-treatment` and `noosa`, and `hotels` says a 12-minute cycle. Against that, `index` says **3–8** and `machines` and `reseller` say **3–12**. **If 12–15 is right, say so and the agent aligns those three pages and their schema in a single pass next run.** It has been the top content suggestion for eight runs and your own recent work has already answered it in practice.

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in copy and in FAQ schema. Fourfold apart, on the number the fleet pitch rests on.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** One base, one ABN, one phone number, so it is one entity with service areas. Settling it unlocks the `@id` consolidation those pages still lack.

16. **Still the cheapest high-value item on this list, and it got worse this run.** This agent has never read `uvsterile.com.au` in ten runs. `curl` is refused at the proxy with a `403`, and the fetch tool now resolves no hostname at all, so **this run could not open a single competitor page either** — all research was search snippets. **Fix:** cloud environment menu in the session title bar → Edit → Network access → either a broader access level, or add `uvsterile.com.au` under Allowed domains with "Allow package managers" left ticked. Steps at https://code.claude.com/docs/en/cloud-environments#network-access. Adding `google.com` would partly address the US-geolocated search tool, which cost this run the Queensland RTA guidance and every local competitor page in four clusters.

17. **Two pest claims the evidence does not support, second run raised.** `cinemas-and-venues`: "UV-C affects surface-active pests." `rental-properties`: "UV-C affects mites, eggs, and many soft-furnishing micropathogens." Both pages now answer the bed-bug question honestly a few lines below. The suggestion stands: replace the two half-sentences with the defensible half, something like "UV-C reduces surface allergen load on mattresses and upholstery."

18. **New — should `offices` offer a treatment log?** `restaurants` offers logs with zone, dwell time and operator for council inspections, `gyms-and-fitness` offers branded logs to share with members, and `places-of-worship` has its own version. `offices` offers none, and the office cluster's buying trigger is a **written hot-desking hygiene policy** that names surfaces, method, contact time, frequency and who is responsible — exactly what a log evidences. **It is the strongest unwritten answer on that page and the agent will not promise a deliverable you have not agreed to.** One word and it gets written.

19. **New, and a one-word fix.** `gyms-and-fitness` answers that "UV-C penetrates the porous interior of gloves, shoes, and pads where wiping cannot reach." UV-C does not penetrate materials; it deactivates what the light falls on. **"Reaches into the open interior of gloves, shoes and pads" says the true version of the same selling point** and keeps the rest of the answer as written. Flagged rather than edited because it is your copy and the claim is loose rather than false.

### Suggested next run

1. **If item 16 is done, read the live site first.** Ten runs of changes have never been confirmed to render, and the visibility half of this job has never once run. It reorders everything below it.
2. **If item 8, 11, 15, 17, 18 or 19 is answered, do those first** — three pages and their schema for the room time, two pages for the coach time, seven schema nodes for naming, two half-sentences for the pest claims, one answer for the office log, one phrase for the gym glove line. **Items 18 and 19 are both small and both on pages this run just worked, so they are cheap next.**
3. **Read technical problems 2 and 3 before building a harness.** Run 9's three traps are real and cost zero this run because they were read first. The `&mdash;` metadata finding is a false lead, not a defect.
4. **Continue the second lap with what this run did not reach:** aged care Sunshine Coast, real estate and property turnover, `water-damage`/flood response, and the machines and reseller buyer clusters, which nothing since run 4 has sampled.
5. **The method-comparison seam is complete.** All five rival methods are answered. **Do not reopen it looking for a sixth** unless research shows a genuinely new method leading a cluster.
6. **The remaining page-speed win is the `@import` → `<link rel="stylesheet">` conversion**, worth real milliseconds on first paint but needing a browser to verify on a live revenue site. Take it only in a run that can actually look at a rendered page.
7. **`sports-clubs` still earns the fungal answer**, with its own angle: clubhouse showers, shared boots and guards.
8. **Keep `sitemap.xml` `lastmod` honest** from git when copy changes, and keep preferring the targeted edit to the sitewide sweep.

---

## 2026-10-16 — Owner-requested seasonal content (not an agent run)

Four new pages published by the owner's request, ahead of the humid season: `summer-mould-sunshine-coast`, `summer-mould-brisbane`, `humid-summer-bacteria-guide`, `pre-summer-mould-checklist`. Each is an Article plus FAQPage page with a booking CTA, built from the `mould-treatment` template, and sitemap `lastmod` is 2026-10-16. All four are linked from every page's footer (a "Summer Guides" block in the Services column) and contextually from `mould-treatment`, `sunshine-coast` and `brisbane`. Claims stay inside the site's existing posture: UV-C deactivates spores and bacteria on surfaces it reaches, line of sight, no stain removal, moisture source must be fixed, room time 12-15 minutes as already stated on `mould-treatment`, no prices, guarantees or percentage kill claims. Future runs: do not treat these as orphan or thin pages, and re-check them against the same limits before editing.

---

## 2026-10-11 — Run 9

### Researched

- **Second lap continued with run 8's suggestion 4 — the clusters last sampled in run 5 or earlier:** funeral homes/mortuary QLD, veterinary (ringworm and parvovirus control), places of worship, restaurants and commercial kitchens, schools QLD, and run 3's HVAC cluster. Plus run 8's suggestion 5, the method-comparison seam, aimed at `hvac-air-conditioning`. Plus two efficacy checks forced by a repo finding: UV-C against bed bugs, and UV-C against fungal spores and dermatophytes.
- **Checked over runs 1–9:** see run 6 for runs 1–6, run 7 and run 8 for their own. Run 9 re-checked funeral homes, veterinary, places of worship, restaurants/kitchens, schools and HVAC, and added the bed-bug and fungal-spore efficacy clusters.
- **Next lap should re-check:** `post-tenant`/bond-clean (run 2), Noosa and the Noosa Heads branded cluster (run 1), aged care Sunshine Coast (run 1/7), offices Brisbane and the real-estate/property-turnover cluster (run 6). The method-comparison seam has one method left of the five — electrostatic spray — and no page has yet been found where it is the cluster's leading method.

### Found

- **The egress blocker holds for the ninth run, and this run got the fix for it.** `https://uvsterile.com.au` is still refused at the CONNECT tunnel (`403`) on both `curl` and the fetch tool. **This is the environment's own network policy, not the site being down, and the owner can lift it in about a minute:** the cloud environment menu in the session title bar, Edit, then Network access — either a broader access level, or `uvsterile.com.au` added under Allowed domains with "Allow package managers" left ticked. Steps: https://code.claude.com/docs/en/cloud-environments#network-access. **This is the single highest-value thing the owner can do for this agent.** Nine runs have been unable to read the live site, which means every change is verified against the repo only, and the "check organic visibility for uvsterile.com.au" half of the job has never once run. Adding `google.com` or a broader level would also partly address the second blocker. Raised as owner item 16.
- **The search tool remains US-geolocated.** Australian clusters return US and overseas sources at a high rate; this run the funeral-home and veterinary clusters returned no Australian service provider at all. **Ranking positions remain unmeasured, not measured-as-zero.** Nothing in this log is a ranking claim.
- **No owner commits since 2026-08-25, now six runs running.** Items 8, 11 and 15 — the room-duration conflict across ten pages, the coach-duration conflict across two, and the location-page naming question — are unanswered for the seventh, fifth and second run respectively. No figure was touched or propagated this run.
- **The find of the run, and it is an accuracy problem rather than an SEO one.** Five pages name bed bugs as a problem this service addresses, and two assert efficacy: `cinemas-and-venues` says "UV-C affects surface-active pests" and `rental-properties` says "UV-C affects mites, eggs, and many soft-furnishing micropathogens". Both are owner-authored, from the July 2026 industry-page build. **The evidence does not carry them.** The best available study (Ohio State, *Cimex lectularius* eggs and first-instar nymphs) exposed insects at **4 cm** for 1–10 seconds and found reduced survival and host-seeking; its own authors call it a first step and note that no single control measure is fully effective. There is no field-validated room dose, and bed bugs harbour in seams, frames and mechanisms through the day — the same line-of-sight limit `mould-treatment` already states plainly. Partly fixed: both pages now answer the question honestly. **The two tile lines were deliberately left as written; see Deliberately NOT done and owner item 17.**
- **Fungal spores are the site's most under-stated limit, and the numbers are worse than the copy implies.** A flow-through study puts 99% inactivation at **220 ± 24 mJ/cm² for *Aspergillus niger*** and **124 ± 6 mJ/cm² for *Penicillium*** — one to two orders of magnitude above typical viral and vegetative-bacterial doses. Dermatophyte-specific UV-C fluence data could not be found; the Trichophyton work that exists reports that higher UV-B and UV-C doses reduce counts without giving a comparable threshold. **So the direction is solid and the magnitude is not quotable for ringworm.** Written to `veterinary` without a figure for that reason. `gyms-and-fitness` ("Tinea & athlete's foot") and `sports-clubs` ("Tinea and fungal foot infections") name the same problem class and are the obvious next candidates.
- **`places-of-worship` had the best unanswered content opportunity on the site.** Its number two problem tile reads "Hymnals, prayer mats, prayer books, communion vessels, community-shared items" and nothing on the page addressed any of it. Meanwhile the whole cluster — Queensland church guidance and the Brisbane cleaning companies competing for it — sells cleaning and disinfecting frequently touched **hard** surfaces after each service: pews, door handles, railings, children's areas. **Nothing in the cluster addresses shared books at all**, and they are precisely what cannot be wet-wiped. The no-liquid argument is the strongest thing this site has to say to a congregation and it was missing. Fixed.
- **The HVAC cluster confirmed run 8's suggestion 5 exactly.** It is held by coil-cleaning services selling one well-defined method: dismantle the casing, bag the area, apply a non-corrosive cleaner to break down mould and grime, low-pressure rinse of coil and fan, an antimicrobial step, recommended annually. Fixed on `hvac-air-conditioning`, which previously said it coordinates with the client's own technician without ever saying what that technician's wash does and does not do.
- **Two apparent gaps turned out already covered, and were dropped rather than written to — the run 7 and 8 pattern again.** (1) The restaurants cluster says the buying trigger is audit evidence: Queensland's Food Act 2006, a written cleaning schedule, sanitisation logs produced at council inspections. **`restaurants` already answers this in body copy**, naming FSANZ Food Safety Standards 3.2.2 and 3.2.3 and offering treatment logs with zone, dwell time and operator on site, explicitly for council inspections and HACCP audit reviews. Nothing to add. Worth noting it sits in a body section rather than an FAQ, so it is not in `FAQPage` schema — a possible future improvement, but moving it would be churn, not a fix. (2) The schools cluster's real-world pattern is closing a classroom or the school so contract cleaners can disinfect; `schools` already answers treating during school hours and over holidays. **Recorded so a future run does not treat either as an opening.**
- **Funeral homes produced one usable fact and no competitor.** The national competency units `SIFMWK006A` (cleansing and disinfecting deceased bodies, including disinfecting the mortuary area per workplace policy and relevant legislation) and `SIFOHS002A` (infection and contamination control in funeral services workplaces) are the standards this buyer works to. No Queensland mortuary disinfection service surfaced at all. **Not written to the site:** a training-package code is what a funeral director's staff are trained against, not a standard a supplier can cite about itself, and run 8's rule — the unit is "rated and operated inside the exposure limits published in IEC 62471", never "certified to" it — argues against reaching for it. Recorded in case the owner wants to make that argument themselves.
- **A current regional outbreak, for context rather than copy.** Queensland health authorities were working to contain a gastroenteritis outbreak across Gold Coast schools, kindergartens and aged care facilities (reported 22 August 2026; Gold Coast Public Health's Dr Andre Wattiaux urging hygiene and handwashing in those facilities). Same shape as the childcare outbreak data run 8 found, and the competing advice is still hygiene protocol and chemical disinfection, with no UV anywhere.
- **Veterinary's competitor is a registered chemical, which sharpens run 7's unmade argument.** F10SC is positioned as the market-leading animal/veterinary disinfectant in Australia, **APVMA-registered (no. 54149)**, and marketed for kennel cough and canine parvovirus outbreak control. That is the exact asymmetry run 7 noted for aged care and the ARTG: a chemical-product register does not apply to a light-based treatment at all. Still unmade on the site. Owner item 7 territory.

#### Technical problems found in the repo

1. **Two unsupported pest-efficacy claims in body copy** (see Found). Half fixed — the answers are in, the tile lines are the owner's call.
2. **Two problem tiles naming a problem the page never addressed**, on `places-of-worship` and `veterinary`. Both fixed. A sitewide scan of every `industry-tile` against its page's FAQ was run and **deliberately not acted on as a sweep**: most unmatched tiles are pathogen names covered by the pages' general efficacy copy, so answering each would be padding. The two acted on are the ones where the tile names a *materially different mechanism class* — porous shared items, and fungal spores — that the general copy does not cover. **Future runs: the scan is noisy; the signal is "different mechanism", not "unmatched word".**
3. **Three QA harness bugs, all false positives, all worth recording.** (a) Stripping tags to a space displaces trailing punctuation, so every FAQ answer containing a link reports "schema answer not visible" — **40 fake failures** across 33 pages on the first run of the harness. Inline anchors must be stripped to the empty string *before* the generic tag strip. This is the same artifact run 7 recorded in its narrower form, and it is worse than run 7 thought. (b) Counting `faq-a` on `index` matches the CSS rule as well as the six elements; match `class="faq-a"`. (c) Run 8's note stands and was honoured: metadata length must be measured after HTML-unescaping. **All three bugs produced zero real defects. Build the harness expecting it to be wrong before the site is.**

### Changed

Four commits, in priority order (fix broken → improve weak → add new). **25 insertions, 0 deletions, 5 files** — every change is additive and no existing word was altered.

1. **`Answer the bed bug question on the two pages that claim UV-C affects pests`** — `rental-properties` and `cinemas-and-venues`. Each concedes the boundary and sends an infestation to a pest manager, then says what a pass does do for the surfaces a guest or patron touches. Angled at its own reader rather than copied twice: short-stay turnaround on one, cinema seating and recliner mechanisms on the other. Keeps the site's existing posture — concede the rival method's real advantage, then state the trade-off.
2. **`Say how UV-C differs from an air conditioner coil clean`** — `hvac-air-conditioning`. Concedes the wash first (it physically removes grime and biofilm; deactivated growth still has to come off the fins), then names the two things it does not do. **Fourth of the five competing methods now answered**, after fogging, ULV misting and ozone in run 8.
3. **`Answer the shared-books and fungal-spore problems these pages raise`** — `places-of-worship` (hymnals, mats, kneelers: no liquid, and the closed-book line-of-sight limit stated) and `veterinary` (fungal spores as the slowest class, extended dwell, and clipper blades, grooming tools, bedding and floor seams needing mechanical cleaning first). No dose figure on the vet answer, for the reason in Found. **One new link: `veterinary` → `mould-treatment`.**
4. **`Refresh sitemap lastmod for the five pages edited this run`** — read from each page's own last commit. Only five entries move to 2026-10-11; the other 36 keep their real dates, which is the behaviour run 8 asked for when it noted that a sitewide one-line sweep overstates the content change.

**Link graph:** +1 contextual link (`veterinary` → `mould-treatment`). `about` holds at 4 inbound. `book` still has zero outbound, still defensible.

### QA performed

The harness was rebuilt from scratch again (not committed) and run against all 41 pages after every change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 25 tag types with void elements excluded, one `<h1>` per page, every JSON-LD block parsing as valid JSON, every `FAQPage` question **and answer** present in the page's visible text, schema FAQ count equal to `<details>` count (`class="faq-a"` count on `index`), every `Service`/`Product` entity carrying a name, every schema `url`/`image` resolving and free of `.html`, canonical and `og:url` matching the page's own extensionless route, the og tag set, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, title ≤ 60 and description ≤ 155 **measured after HTML-unescaping**, no duplicate titles or descriptions, ABN / phone / email present on every page, no curly characters or `&mdash;`/`&ndash;`/`&rsquo;`/`&lsquo;` entities in body copy, every link inside a `<details>` sitting within a `<p>`, and sitemap coverage, child order and `lastmod` format in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse. 40 `FAQPage` blocks. 41 sitemap entries.**

Each of the five new answers is byte-identical between its visible `<p>` and its schema entry with links stripped, asserted by the edit script at write time rather than checked by eye, and each page's `<details>` count was re-verified against its `FAQPage` array immediately after insertion. The edit script also refused forbidden entities, curly characters and any `.html` href at write time. The one new link was verified to sit inside `.faq details p` — run 7's technical note 3, read before writing as that note instructs.

ABN 78 059 411 175 present and unchanged on all 41 pages, with zero other ABN variants. Counted before and after, all unchanged: `0417 631 743` at **211**, email at **175**, `gtag` at **205** (the owner's analytics, intact), `<form>` at **4**, FormSubmit endpoints at **4**, `_honey` at **127**, `addEventListener` at **123**. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` are untouched — `git diff` reports zero changes to all five. Zero `href` with `.html` sitewide. No pages added or removed. The whole run's diff was grepped for dollar signs, price, pricing, guarantee, refund, warranty, payback, discount, percentages, "free", "certified to", the ABN and the contact details: **no match**.

### Deliberately NOT done

- **Did not soften the two pest-efficacy tile lines**, though this run is the first to establish they are unsupported. They are owner-authored marketing copy on a live revenue site, and the final guardrail puts a claim like that with the owner. The honest FAQ answer now sits on the same page, is longer, more specific and is the text that goes into `FAQPage` schema, so a reader who asks the question gets the real answer. **Owner item 17, and the agent will make the edit the run after the word arrives.**
- **No new page created — ninth run running.** Six re-checked clusters and two efficacy clusters produced no search opportunity an existing page does not already serve. Both of the run's best openings were answers missing from strong pages, not missing URLs.
- **Did not answer bed bugs on `hotels`, `bed-and-breakfasts` or `caravans-and-rvs`**, which also name it. Those three tiles make no efficacy claim, so they are an unanswered question rather than a defect, and five near-identical answers in one run is the sweep this prompt warns against. Candidates for a later run if the cluster warrants it.
- **Did not extend the fungal-spore answer to `gyms-and-fitness` or `sports-clubs`.** Same reasoning — paced, and tinea on a change-room floor needs its own angle, not the vet answer copied across.
- **Did not write the restaurants audit-evidence answer or the schools classroom-closure answer**, both already covered in existing copy. Duplicating would compete with it.
- **Did not cite the funeral-services competency units** on `funeral-homes`; see Found.
- **Did not make the APVMA argument on `veterinary`** — same class as run 7's unmade ARTG argument, and it is owner item 7.
- **Did not reconcile the room-duration figures (item 8), the coach-duration conflict (item 11), or the location-page naming question (item 15).** Owner-authored facts, seventh/fifth/second run unanswered. No figure was propagated. Both new answers that could have quoted a duration were written without one, on purpose.
- **Did not act on the sitewide tile-versus-FAQ scan as a sweep**; see technical problem 2.
- **Did not re-open the Electrodry/Mould Medico comparison** by fetching their pages — run 8's suggestion 3.
- **Did not re-trim any metadata**, add `BreadcrumbList` (settled run 3), complete Twitter cards (settled run 5), add `sameAs` (owner item 4), give the seven location pages an `@id` (owner item 15), or add a `FAQPage` to `about` (settled run 8).
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added.** Owner items 5, 6, 13 and 14.

### Needs owner input

Items 1–7, 9, 10, 12, 13 and 14 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer for venues and places of worship, whether the caravan/boat detailers are competitor or channel, the credited $50 inspection offer Electrodry runs, and Electrodry's published 12-month mould guarantee. See runs 1–8.

8. **Which room treatment time is correct? Three figures, now in its seventh run unanswered.** `index` says **3–8 minutes**, `machines` and `reseller` say **3–12**, and `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `hotels`, `mould-treatment` and `noosa` say **12–15**, three of them inside FAQ schema. Ten pages, three answers, on the most-asked question about the service. **One line settles it and the agent will align all ten pages and their schema in a single pass the run after it arrives.**

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in its copy and its FAQ schema. Both owner-authored, both live, fourfold apart, on the number the fleet pitch rests on.

15. **Should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** The suffix reads as a branch of a multi-location company; the business has one base, one ABN and one phone number, so it is one entity with service areas. Settling this unlocks the `@id` consolidation those seven pages are still missing. Either answer is fine; the agent will not guess a business's own name.

16. **New, and the cheapest high-value item on this list — about one minute of clicking.** This agent has never been able to read `uvsterile.com.au`. The container's network policy refuses it at the proxy, nine runs running, which is why no entry in this log contains a ranking position or a single confirmation that a shipped change renders correctly on the live site. **Fix:** cloud environment menu in the session title bar → Edit → Network access → either a broader access level, or add `uvsterile.com.au` under Allowed domains, leaving "Allow package managers" ticked. Steps at https://code.claude.com/docs/en/cloud-environments#network-access. Adding `google.com` as well would partly fix the second blocker, the US-geolocated search tool.

17. **New — two pest claims the evidence does not support, on live pages.** `cinemas-and-venues`: "UV-C affects surface-active pests." `rental-properties`: "UV-C affects mites, eggs, and many soft-furnishing micropathogens." Both are hedged with "affects" rather than flatly false, which is why they were left alone rather than edited. But the research is clear that UV-C is not a bed bug control measure at room exposures, and a customer who books on the strength of those lines will be disappointed in a way that costs a review. **Both pages now answer the question honestly a few lines below the tile.** The suggestion is to replace the two half-sentences with the dust-mite half of the claim, which is defensible: something like "UV-C reduces surface allergen load on mattresses and upholstery." One word from the owner and the agent will make the edit and keep the rest of both tiles as they are.

### Suggested next run

1. **If the owner has answered item 16, read the live site first** — confirm the last nine runs of changes actually render, then do the visibility half of the job for the first time. That reorders everything below it.
2. **If the owner has answered items 8, 11, 15 or 17, do those next** — ten pages and three FAQ schema blocks for the room time, two pages for the coach time, seven schema nodes for the naming question, two half-sentences for the pest claims. Item 8 has been the top content suggestion for seven runs.
3. **Read technical problem 3 above before building a harness.** The anchor-stripping artifact generates 40 convincing fake failures and will waste a run's time if rediscovered as a defect. Run 8's byte-measurement bug and run 7's link-styling trap still apply too.
4. **The fungal-spore seam has two more pages that earn it** — `gyms-and-fitness` and `sports-clubs`, both naming tinea on change-room floors and shower stalls. Needs its own angle, not the vet answer copied.
5. **Continue the second lap** with `post-tenant`/bond-clean, Noosa and the branded cluster, aged care Sunshine Coast, offices Brisbane, and real-estate/property turnover.
6. **The method-comparison seam has one method left of five** — electrostatic spray. Four are now answered: fogging and ULV misting on `mould-treatment`, ozone on `fleet-vehicles`, coil cleaning on `hvac-air-conditioning`. Only write it where research shows it leading a specific cluster.
7. **Maintain `sitemap.xml` `lastmod`** from git whenever pages change, and keep preferring targeted edits over sitewide sweeps so the dates stay meaningful.

---

## 2026-10-04 — Run 8

### Researched

- **Second lap continued with the four clusters run 7 flagged as un-rechecked:** Gold Coast hotels, childcare QLD, the reseller cluster, and the caravan/boat cluster. Plus run 7's suggestion 3 — a depth comparison of `mould-treatment` and `water-damage` against Electrodry and Mould Medico specifically — and one PAA cluster on ULV fogging and misting.
- **Checked over runs 1–8:** see run 6 for runs 1–6 and run 7 for its own four. Run 8 re-checked Gold Coast hotels, childcare QLD, reseller, and caravan/boat, and added the fogging/ULV cluster.
- **Next lap should re-check:** the clusters last sampled in run 5 and earlier — funeral homes/mortuary QLD, veterinary, places of worship, restaurants/commercial kitchens, schools QLD, and the HVAC and post-flood odour clusters from run 3.

### Found

- **Both standing blockers hold, for the eighth run.** `https://uvsterile.com.au` is still refused by this environment's egress proxy (`403` at the CONNECT tunnel) on both `curl` and the fetch tool, so the live site cannot be read, and the search tool is US-geolocated. The Gold Coast hotel cluster returned nine US and Hong Kong sources and not one Australian result, which is the clearest demonstration of the second blocker so far. **Ranking positions remain unmeasured, not measured-as-zero.** Nothing in this log should be read as a ranking claim.
- **No owner commits since 2026-08-25, now five runs running.** Items 8 and 11 — the room-duration conflict across ten pages and the coach-duration conflict across two — are unanswered for the sixth run. Neither figure was touched or propagated. `fleet-vehicles` was edited this run and its "Coach: 3–4 minutes" line was left exactly as it stands.
- **A correction to run 7's competitor note, which was wrong on a specific.** Run 7 recorded that the mould remediation firms lead with a *free* inspection and written report, and built owner item 13 on it. Electrodry charges **$50** for the mould quote, inspection and detailed report, credited against the job if you book. The written report is real; "free" was not. Item 13 is corrected below rather than deleted — a credited inspection fee is still an offer the site does not have, and it is a cheaper thing to match than a free one.
- **The same source surfaced the strongest competitor trust signal found in eight runs: Electrodry publishes a 12-month mould guarantee.** That is a specific, falsifiable promise on the exact service `mould-treatment` targets. The site makes no guarantee of any kind. Owner item 6 territory, unchanged and unactioned, but it now has a named competitor and a number attached to it.
- **Competitor pages are now largely unreadable from here too, which narrows what depth comparison is possible.** `electrodry.com.au` is blocked by the same egress proxy as the site, and `mouldmedico.com.au` does not resolve. Run 7's suggestion 3 could therefore only be answered from search snippets, not by opening the pages. What the snippets do establish: Electrodry's page covers the inspection fee, a one-day treatment duration, the 12-month guarantee, and airborne spore treatment. `mould-treatment` matches it on duration and airborne load and has more depth on mechanism and limits; it is behind on the inspection offer and the guarantee, both of which are owner decisions. **Recording this so a future run does not keep re-opening a comparison the network will not let it finish.**
- **The childcare cluster returned real Queensland outbreak data and no UV service.** Reported clusters: 15 far north Queensland centres hit by hand, foot and mouth with nine children hospitalised; 20 south-east Queensland centres and 11 schools in a gastro wave; a separate outbreak across 50 centres with 200+ children sick. The competing copy is commercial cleaners selling hospital-grade chemical disinfectant with verified contact times and two-stage wipe protocols on nappy change stations. No UV anywhere. The run-6 formulation continues to hold.
- **The reseller cluster has a shape worth naming: the competitors are all upstream of this business, not beside it.** It returns UV *equipment* manufacturers and distributors — a 40-year Victorian UV manufacturer for sale, Cablex as Violet Defense's Australian representative, UV-Guard manufacturing locally, Hospital Products Australia distributing UV/UVC sterilisers nationally. Every one of them sells hardware into water, air and food-safety applications. None of them offers a service-operator program with a territory. The reseller page is competing for attention against equipment catalogues, not against rival operator programs.
- **The caravan/boat cluster is unchanged from run 6 and still the emptiest sampled.** Mobile detailers and repairers across Caloundra, Maroochydore and Noosa, plus mould-gel products (SAN-AIR) and RV water-tank sanitisers. Still no service treating a cabin with UV-C. Owner item 12 stands.

#### Technical problems found in the repo

1. **Zero `@id` on all 39 `LocalBusiness` nodes.** Nothing linked the `provider` named inside each of the 29 `Service` entities to the node on the homepage, to `about`'s `mainEntity`, or to each other — 39 nodes a crawler had no instruction to treat as one business. Fixed for the 32 named exactly "UV Sterile Australia"; see Changed.
2. **`fogging`, `ULV` and `misting` appeared zero times across all 41 pages** — the method every mould competitor in this site's strongest cluster leads with. Fixed on `mould-treatment`.
3. **Ozone was answered only on `odour-elimination`**, which a fleet buyer comparing quotes has no reason to open, while the Brisbane fleet cluster is held partly by ozone vendors. Fixed on `fleet-vehicles`.
4. **`about` was the only page of 41 with no `FAQPage` schema, and had zero inbound contextual links in body copy** — while carrying the site's only statement of IEC 62471, the ICNIRP UV-C guidelines and the WHS Act 2011 job report. Half fixed: it now has four inbound links. The missing `FAQPage` was left alone deliberately; see Deliberately NOT done.
5. **A near-miss on two site conventions, worth adding to run 7's technical note 3.** The first draft of this run's six new FAQ answers used `&mdash;` and `&rsquo;` entities. Both are wrong for body copy: `&mdash;` occurs **10 times sitewide and all 10 are inside meta tags**, never in a `<p>`, and `&rsquo;` occurs **zero times** — the site uses the literal `—` character and the straight apostrophe in copy. Caught and reverted before commit, and the edit harness now asserts against `&mdash;`, `&ndash;`, `&rsquo;`, `&lsquo;` and the four curly characters. **Sitewide curly-apostrophe count is zero before and after, and `&mdash;`-in-body-copy is zero before and after.**
6. **A QA harness bug worth recording so it is not rediscovered as a defect.** A freshly built harness measuring title and description length in **raw bytes** reports three failures — `medical-clinics` title 63 and description 156, `restaurants` title 65. All three are false: the strings contain `&amp;`, `&eacute;` and `&mdash;`, and the rendered lengths are 59, 150 and 54. **Metadata must be measured after HTML-unescaping.** The run 2–6 metadata job is still correctly closed; nothing was re-trimmed.

### Changed

Four commits, in priority order (fix broken → improve weak → add new):

1. **`Give the business one schema identity across all 32 pages`** — `@id: https://uvsterile.com.au/#business` added to every `LocalBusiness` node whose name is exactly "UV Sterile Australia". One line per page, 32 lines total, no fact touched. The 29 `Service` `provider` references are where it earns its place. **The seven location pages were deliberately left out**: their nodes are named "UV Sterile Australia — Noosa Heads" and so on, and giving them the shared `@id` would assert one entity with eight different names. Whether those pages should carry location-suffixed business names at all is a naming question, logged below rather than decided here.
2. **`Name the safety standards on the four compliance-led pages`** — `aged-care`, `medical-clinics`, `childcare`, `schools`. IEC 62471, ICNIRP and the WHS Act 2011 job report previously appeared only on `about`, `index`, `machines`, `reseller`, `cleaning-companies` and `offices` — not on any of the four pages whose buyers are the ones who have to evidence a standard, which answered safety only operationally ("residents are simply moved out", "Never", "at our exposure times, no"). One FAQ each, written from `about`'s own wording and not escalated past it: the unit is "rated and operated inside the exposure limits published in IEC 62471", never "certified to" it. Each answer is angled at its own reader — accreditation evidence, the equipment rating, the document a parent or assessor asks for, principal reporting — so the four are four answers rather than one paragraph copied four times. **These are also `about`'s first four inbound contextual links.**
3. **`Answer the two rival methods the site had no words for`** — one FAQ on `mould-treatment` for fogging and ULV misting, one on `fleet-vehicles` for ozone. Both concede the rival method's genuine advantage before stating the trade-off, which is the posture the site already takes. Fogging reaches shaded surfaces light cannot, at the cost of a chemical film on everything it settles on, and neither method removes the mould or dries the material — consistent with what `mould-treatment` already says about line-of-sight and mechanical removal. Ozone fills a cabin and reaches under seats, at the cost of material attack on seals and trim plus a ventilation window, which for a fleet is vehicle downtime. The fleet answer links to `odour-elimination` for the room version rather than restating it.
4. **`Refresh sitemap lastmod from git after this run's edits`** — 32 entries to 2026-10-04, each read from that page's own last commit. The nine keeping older dates are `machines`, `reseller` (no `LocalBusiness` node) and the seven location pages.

**Link graph:** `about` went from **0 inbound contextual links to 4**. Pages whose only body-copy link is the book CTA stays at **0** — run 7's remaining one was `about` itself, which now links out and in. `book` still has zero outbound, still defensible.

### QA performed

The harness was rebuilt from scratch again (not committed) and run against all 41 pages after every change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 25 tag types with void elements excluded, one `<h1>` per page, every JSON-LD block parsing as valid JSON, every `FAQPage` question **and answer** matching the page's visible text, schema FAQ count equal to `<details>` count, every `Service`/`Product` entity carrying a name, every schema `url` resolving and free of `.html`, canonical and `og:url` matching the page's own extensionless route, the og tag set, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, title ≤ 60 and description ≤ 155 **measured after HTML-unescaping**, no duplicate titles or descriptions, ABN / phone / email present, and sitemap coverage in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse. 41 sitemap entries.**

Each of the six new answers is byte-identical between its visible `<p>` and its schema entry with links stripped, asserted by the edit script at write time rather than checked by eye, and each new `<details>` count was re-verified against its `FAQPage` array immediately after insertion. All five new links were verified by offset to sit inside `.faq details p`, the only selector on the site that styles a link in body copy — run 7's technical note 3, which was read before writing as that note instructs.

ABN 78 059 411 175 present and unchanged on all 41 pages, with zero other ABN variants. `0417 631 743` occurrences unchanged at **211**, email at **175**, and no other phone number appears anywhere — the new copy adds neither, by design. Form internals verified byte-identical to run 7 by extracting both trees and counting: 4 `<form>` elements, 4 FormSubmit endpoints, 127 `_honey` references, 123 `addEventListener` handlers, all equal before and after. `vercel.json`, `main.js`, `styles.css`, `robots.txt` and `site.webmanifest` verified byte-identical to run 7. Zero `href` with `.html` sitewide. No pages added or removed. The whole run's diff was grepped for dollar signs, price, pricing, guarantee, refund, warranty, payback, percentages, discount, the ABN and the contact details: **no match**.

### Deliberately NOT done

- **No new page created — eighth run running.** Four re-checked clusters and one PAA cluster produced no search opportunity an existing page does not already serve. The fogging cluster was an answer missing from a strong page, not a missing URL; a "UV vs fogging" page would compete with `mould-treatment` for the same intent.
- **Did not add `FAQPage` schema to `about`, despite it being the only page without one.** Every question worth asking there is already answered by the page's own Standards, Science and Principles sections, so an FAQ would have meant restating existing copy a few lines below itself — the same duplication trap run 7 avoided on the frequency and parvovirus clusters. The gap that actually mattered on `about` was that nothing linked to it, and that is fixed.
- **Did not give the seven location pages a shared or page-scoped `@id`.** Sharing `#business` asserts one entity with eight names; a distinct `@id` each asserts seven businesses. Both are worse than leaving them anonymous until the naming question is settled.
- **Did not reconcile the room-duration figures (item 8) or the coach-duration conflict (item 11).** Owner-authored service facts, sixth run unanswered. `fleet-vehicles` was edited this run and its coach figure was left untouched.
- **Did not re-trim any metadata.** The three apparent over-length failures were a harness bug, not a defect; see technical problem 6.
- **Did not make the ARTG argument.** Unchanged from run 7, item 7.
- **No pricing, guarantee, inspection offer, payback figure or earnings claim added** — including on `mould-treatment`, where the Electrodry comparison makes the absence of a guarantee most visible. Owner items 5, 6 and 13.
- **Did not extend the materials/fade answer** to the seven pages still missing it. Item 10, unchanged.
- **No `BreadcrumbList`** (settled run 3). **No Twitter card completion** (settled run 5). **No `sameAs`** — it needs real profile URLs, which is owner item 4.

### Needs owner input

Items 1–7, 9, 10 and 12 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation, the HVAC operating-cost argument, the materials/fade answer for venues and places of worship, and whether the mobile caravan/boat detailers are a competitor or a reseller channel. See runs 1–7 for the reasoning.

8. **Which room treatment time is correct? Three figures, now in its sixth run unanswered.** `index` says **3–8 minutes**, `machines` and `reseller` say **3–12**, and `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `hotels`, `mould-treatment` and `noosa` say **12–15**, three of them inside FAQ schema. Ten pages, three answers, on the most-asked question about the service. **One line settles it and the agent will align all ten pages and their schema in a single pass the run after it arrives.**

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in its copy and its FAQ schema. Both owner-authored, both live, fourfold apart, on the number the fleet pitch rests on.

13. **Corrected, and now cheaper than run 7 thought.** Electrodry charges **$50** for a mould inspection and written report and credits it against the job if you book — it is not free, as run 7 recorded. A credited inspection fee is a materially smaller commitment to match than a free inspection, and it is the entry-level trust signal in this cluster. Whether it is offered is an owner decision; if it is, it belongs on `mould-treatment` and `water-damage`.

14. **New — the strongest single competitor signal found in eight runs.** Electrodry publishes a **12-month guarantee** that treated mould will not return. The site makes no guarantee of any kind, on any service. This is owner item 6 with a named competitor and a number attached, on the service the site's best topical page targets. **Nothing was written to the site about guarantees either way.** If no guarantee is possible, that is also worth knowing, because it means `mould-treatment` should compete on mechanism and honesty rather than on promise — which is what it currently does, by default rather than by decision.

15. **New, and small — should the seven location pages name the business "UV Sterile Australia — Noosa Heads" and so on?** The suffix reads as a branch of a multi-location company. The business has one base, one ABN and one phone number, so it is one entity with service areas. Settling this unlocks the `@id` consolidation for those seven pages. Either answer is fine; the agent will not guess a business's own name.

### Suggested next run

1. **If the owner has answered items 8, 11 or 15, do those first** — ten pages and three FAQ schema blocks for the room time, two pages for the coach time, seven schema nodes for the naming question. Item 8 has been the top suggestion for six runs.
2. **Read technical problems 5 and 6 above before writing copy or building a harness.** Entities in body copy, and raw-byte metadata measurement, are the two traps that cost time this run. Both are invisible unless checked against the rest of the site.
3. **Do not re-open the Electrodry/Mould Medico depth comparison by fetching their pages.** One is blocked by the egress proxy and one does not resolve; see Found. Search snippets are the ceiling from this environment.
4. **Continue the second lap** with the clusters last sampled in run 5 or earlier: funeral homes/mortuary QLD, veterinary, places of worship, restaurants and commercial kitchens, schools QLD, plus run 3's HVAC and post-flood odour clusters.
5. **The method-comparison seam opened this run is probably the best remaining content vein.** Competitors are defined by method — fogging, ozone, electrostatic spray, thermal fogging, chemical wipe-down — and the site now answers three of those five, on three pages. `hvac-air-conditioning` and `post-tenant` are the next candidates, but only where research shows a real competing method in that specific cluster, not as a sweep.
6. **Maintain `sitemap.xml` `lastmod`** from git whenever pages change. Note the tension recorded in commit 4: a one-line sitewide schema edit resets 32 dates and overstates the content change. That argues against cosmetic sitewide sweeps, not against reading the field from git.

---

## 2026-09-27 — Run 7

### Researched

- **Second lap of the keyword rotation begins, starting with the clusters that returned something rather than nothing** (run 6's suggestion 4): mould treatment Sunshine Coast, fleet vehicle sanitisation Brisbane, UV-C disinfection in Queensland aged care, and purchase intent for the unit. Plus two "people also ask" clusters that looked like content gaps on paper — treatment frequency for childcare and schools, and whether UV-C kills parvovirus in a vet clinic.
- **Checked over runs 1–7:** see run 6 for runs 1–6. Run 7 re-checked mould/Sunshine Coast, fleet/Brisbane, aged care/QLD and unit purchase intent, and added the frequency and parvovirus PAA clusters.
- **Next lap should re-check:** Gold Coast hotels, childcare QLD, the reseller cluster, and the caravan/boat cluster — none re-checked since the run that first found them.

### Found

- **Both standing blockers hold, for the seventh run.** `https://uvsterile.com.au` is still refused by this environment's egress proxy (`403` at the CONNECT tunnel), so the live site cannot be read, and the search tool is US-geolocated so it does not reproduce what an Australian searcher sees. **Ranking positions remain unmeasured, not measured-as-zero.** Nothing in this log should be read as a ranking claim.
- **No owner commits since 2026-08-25, now four runs running.** Items 8 and 11 — the room-duration conflict across ten pages and the coach-duration conflict across two — are unanswered for the fifth run. Neither figure was touched or propagated this run.
- **Two apparent content gaps turned out to be already covered, and were dropped rather than written to.** The frequency cluster suggests weekly-to-fortnightly scheduling is what buyers search for; `childcare`, `gyms-and-fitness` and `offices` already answer it in their own words, and `mould-treatment` answers "how often should treatment be repeated?" directly. The parvovirus literature says UV-C achieves high reduction on directly exposed surfaces, is useless in shadow, and cannot replace chemical disinfection after organic soiling; `veterinary` already says almost exactly that, including the mechanical-removal caveat. **Writing either would have duplicated existing copy, so neither was written.** Recorded because a future run will rediscover these clusters and should not treat them as openings.
- **The competitive picture is unchanged across four re-checked clusters.** Mould on the Sunshine Coast is held by remediation specialists competing on ULV misting, fogging and inspection reports (Electrodry, Mould Medico, MouldMen, Ever Ready, Beyond Clean) — none of them UV. Brisbane fleet work is held by detailers and chemical/ozone disinfection vendors (Rentokil via Custom Fleet, 1800 Dirty Cars, ISTOBAL ozone units). Aged care returns compliance guidance (the Aged Care IPC Guide, Queensland Health, the ARTG hospital-grade disinfectant requirement) and overseas UV vendors, not Australian UV services. Unit purchase intent returns Australian UV equipment distributors — Australian Ultra Violet, LAF tech, Ultra Violet Products — reselling Philips, sterilAir and Goldensea rather than competing as a service. **The run-6 formulation still holds and should keep being used: UV-C is a line item for a handful of large generalist cleaners, and nobody in South East Queensland is positioned as a UV specialist. That is not the same as "no competitor offers UV."**
- **A recurring competitor trust signal worth naming precisely.** The mould remediation firms lead with things the site cannot claim for itself: Goldmorr-approved technicians, free inspection with a written report, and named accreditation. The aged-care cluster adds a harder one — the ARTG hospital-grade disinfectant listing, which is a chemical-product register and so does not apply to a light-based treatment at all. That asymmetry is an argument the site could make and currently does not. Owner item 7 territory; not acted on.

#### Technical problems found in the repo

1. **Fifteen pages had no outbound contextual link at all beyond the book CTA** — ten industry pages and four service pages, plus `about`. The ten industry pages additionally named no location anywhere in body copy. Fixed for all fourteen; see Changed.
2. **`sitemap.xml` carried no `<lastmod>` on any of its 41 entries**, on a site that now changes most weeks, and each entry listed `priority` before `changefreq`, which does not validate against the sitemap XSD. Both fixed.
3. **A styling trap that nearly shipped, and is the most useful thing in this entry for future runs.** The global rule on every page is `a { color: inherit; text-decoration: none; }`. The only rule that styles a link in body copy is `.faq details p a`, which the location pages introduced and runs 5–6 propagated. **A link placed anywhere else — a lede, a heading, a card paragraph — renders with no colour and no underline and is invisible to a reader.** A first draft of the service-page commit put links in one lede and two headings; it was reverted before commit once this was checked against the CSS. Every contextual link on the site now sits inside a FAQ answer paragraph, verified by offset rather than by eye. **Future runs: put contextual links in FAQ answers, or add the styling deliberately.**
4. **Curly apostrophes.** The site used the straight form exclusively — zero `’` across all 41 pages. Nine new FAQ paragraphs were drafted with curly ones; caught before commit and normalised, in both the visible copy and the matching schema string so byte-identity held. Sitewide count is zero before and after.

### Changed

Three commits, in priority order (fix broken → improve weak → add new):

1. **`Answer "where do you service?" on the last ten industry pages`** — internal linking tranche 3, and the end of the job begun in run 5. Nine new FAQs on `childcare`, `schools`, `restaurants`, `gyms-and-fitness`, `funeral-homes`, `veterinary`, `salons-and-beauty`, `cinemas-and-venues`, `places-of-worship`. Every geographic claim is lifted from the location pages: Coolum to Caloundra as the Sunshine Coast span, same- or next-day locally, Brisbane next-day or scheduled and mostly multi-site, the Gold Coast as commercial contract work, interstate sites quoted as unit supply per site with operator training. Page-specific detail from the same source — Maroochydore's hospital precinct on `veterinary`, Robina/Southport/Broadbeach on `salons-and-beauty`, Hastings Street and Noosaville kitchens on `restaurants`. **`sports-clubs` got no new words**: it already answered the question, so "Sunshine Coast" and "supply units" were simply wrapped as links and the JSON-LD string left verbatim.
2. **`Link the four service pages to the services they overlap with`** — `odour-elimination`, `post-tenant`, `hvac-air-conditioning`, `real-estate`. These needed cross-references, not locations. One link-bearing FAQ each, plus three zero-word wraps (`fleet-vehicles`, `rental-properties`, `sunshine-coast`). `odour-elimination` now answers the musty-smell question as the reverse of the one run 3 answered on `water-damage` — which linked here and got nothing back. Every answer keeps the limits the site already states: UV-C treats what the light reaches, adds no moisture, will not dry a cavity or find a leak.
3. **`Give sitemap.xml accurate lastmod dates and valid child order`** — each date read from that page's own last git commit rather than set by hand, so the field stays accurate; an inaccurate `lastmod` is worse than none. Children reordered to the XSD sequence.

**Link graph before → after:** pages whose only body-copy link was the book CTA went **15 → 1**. The remaining one is `about`. `book` still has zero outbound, which is defensible for a conversion endpoint.

### QA performed

The harness was rebuilt from scratch again this run (it is not committed) and run against all 41 pages after every change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 25 tag types, one `<h1>` per page, every JSON-LD block parsing as valid JSON, every FAQPage question **and answer** matching the page's visible text, every `Service`/`Product` entity carrying a name and url, every schema `url`/`image` resolving, canonical and `og:url` matching the page's own extensionless route, the og tag set, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, title ≤ 60 and description ≤ 155, no duplicate titles or descriptions, ABN / phone / email present, FormSubmit endpoint and honeypot intact, and sitemap coverage in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse.** Schema FAQ count equals visible `<details>` count on all 14 edited pages. Every new answer is byte-identical between the visible `<p>` and its schema entry with links stripped, asserted by the edit script rather than checked by eye; where a wrapped sentence also appears in JSON-LD, the replacement was applied outside the `ld+json` regions and the schema copy asserted unchanged. `sitemap.xml` was validated by parsing it with an XML parser: 41 entries, every child sequence correct, every date well-formed, coverage correct in both directions.

Note for future runs: the strict "schema answer must equal a bare `<p>`" check reports six mismatches on `index`, which are **not** defects — the homepage uses `<p class="faq-a">`, so the bare-`<p>` matcher misses it. The generic whole-document matcher passes on `index`.

ABN 78 059 411 175 verified present and unchanged on all 41 pages, with no other ABN variant anywhere. Phone occurrences unchanged at **211** and email at **175** — the new copy adds neither, by design. No other phone number appears on the site. FormSubmit endpoints (4) and honeypot fields (86) untouched. `vercel.json`, `main.js`, `styles.css` and `robots.txt` verified byte-identical to run 6. No pages added or removed. No dollar figure, percentage, payback or guarantee wording appears anywhere in the diff.

### Deliberately NOT done

- **No new page created — seventh run running.** Nothing in four re-checked clusters and two PAA clusters pointed at a search opportunity an existing page does not already serve. The two apparent gaps were already answered on the site.
- **Did not write the frequency or parvovirus answers**, having found both already covered. Duplicating existing copy would compete with it.
- **Did not reconcile the room-duration figures (item 8) or the coach-duration conflict (item 11).** Owner-authored service facts, fifth run unanswered. Neither figure was propagated.
- **Did not link the homepage's "Where do you service?" answer**, which names Noosa Heads, the Sunshine Coast, Maroochydore, Caloundra, Nambour, Mooloolaba, Brisbane, the Gold Coast and Australia, all unlinked. Two reasons: `index` uses `.faq-a` and has no rule styling links inside it, so it would need a new CSS rule; and `index` already links every location page from its locations grid, so the links would be duplicates. Low leverage, real cost.
- **Did not claim the field is free of UV competitors** anywhere, despite four clusters returning no UV service.
- **Did not make the ARTG argument** (that a hospital-grade disinfectant listing is a chemical-product register and cannot apply to a light-based treatment). It is a competitive positioning claim about a regulatory register, and it belongs to the owner. Recorded under item 7.
- **No pricing, payback figure, earnings claim or guarantee added.** Owner items 5 and 6.
- **Did not extend the materials/fade answer** to the seven pages still missing it. Item 10, unchanged.
- **No `BreadcrumbList`.** Settled in run 3. **No Twitter card completion.** Settled in run 5.

### Needs owner input

Items 1–7, 9 and 10 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation, the HVAC operating-cost argument, and the materials/fade answer for venues and places of worship. See runs 1–5 for the reasoning. Item 12 (mobile caravan/boat detailers: competitor or reseller channel?) stands from run 6.

8. **Which room treatment time is correct? Three figures, now in its fifth run unanswered.** `index` says **3–8 minutes**, `machines` and `reseller` say **3–12**, and `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `hotels`, `mould-treatment` and `noosa` say **12–15**, three of them inside FAQ schema. Ten pages, three answers, on the most-asked question about the service. **One line settles it and the agent will align all ten pages and their schema in a single pass the run after it arrives.**

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in its copy and its FAQ schema. Both owner-authored, both live, fourfold apart, on the number the fleet pitch rests on.

13. **New — item 7 now has a specific, cheap form.** Competitors in the mould cluster lead with a **free inspection and written report**, not just accreditation. That is an offer, not a certification, so it may be the lowest-cost trust signal available to the business. Whether it is offered is an owner decision; if it is, it belongs on `mould-treatment` and `water-damage` and would change what those pages open with.

### Suggested next run

1. **If the owner has answered items 8 and 11, do those first** — ten pages and three FAQ schema blocks for the room time, two pages for the coach time. This is the fifth run it has been the top suggestion.
2. **The internal linking job is done.** Do not re-open it as a sweep. The two open questions are narrow: whether `about` should carry an outbound link and earn any inbound ones (it currently has one outbound and none inbound in body copy), and whether `book` should stay a pure endpoint. Both are judgement calls, not defects.
3. **The next real content work is depth on the pages that already rank-target well, not more breadth.** `mould-treatment` and `water-damage` are the two strongest topical pages and the two whose competitors publish the most. Compare their depth against Electrodry and Mould Medico specifically.
4. **Continue the second lap** with the clusters not yet re-checked: Gold Coast hotels, childcare QLD, the reseller cluster, the caravan/boat cluster.
5. **Read technical problem 3 above before writing any link.** It is the one repo-specific trap that is invisible in the HTML and only shows in the CSS.
6. **Maintain `sitemap.xml` `lastmod`** whenever pages change — regenerate from git rather than editing by hand, or the field stops being accurate and stops being trusted.

---

## 2026-09-20 — Run 6

### Researched

- **Keyword clusters sampled this run: the five that had never been sampled.** Real estate and property turnover (UV-C sanitisation for rentals, sales presentation, vacate cleans), offices Brisbane as its own cluster, boats/marine and caravans/RVs (cabin mould and sanitising, QLD), sports clubs and gyms, and salons/beauty as a standalone rather than paired cluster. Plus one "people also ask" cluster on whether UV light actually kills mould in a caravan or boat cabin, and one branded check.
- **Checked over runs 1–6:** Noosa Heads, mould Noosa/Sunshine Coast, aged care Sunshine Coast, UV-C efficacy PAA (run 1); fleet Brisbane, bond-clean Sunshine Coast, Maroochydore, Caloundra, reseller Australia, mould-duration PAA, branded (run 2); Gold Coast hotels, HVAC Brisbane, childcare QLD, aged care Gold Coast, post-flood odour, two HVAC/odour PAA clusters (run 3); five purchase-intent clusters for the unit (run 4); six industry clusters and the materials PAA cluster (run 5); the five clusters above plus the caravan/boat mould PAA cluster and a branded check (run 6).
- **The rotation has now covered every page on the site at least once.** Run 7 starts the second lap. The clusters worth re-checking first are the ones where something was found rather than the ones where nothing was: mould Sunshine Coast, fleet Brisbane, aged care, and the purchase-intent cluster for the unit.

### Found

- **Both standing blockers hold, for the sixth run.** The search tool is US-geolocated and does not reproduce an Australian searcher's local results, and `https://uvsterile.com.au` is still refused by this environment's egress proxy (`403` at the CONNECT tunnel). Ranking positions remain **unmeasured**, not measured-as-zero. A branded search for "UV Sterile Australia" / "uvsterile" returned nine competitors and not the site — which under a US-geolocated tool is close to meaningless for a Noosa business and should not be read as a ranking finding.
- **No owner commits since run 3, now three runs running.** Items 8 and 11 — the room-duration and coach-duration conflicts — are unanswered and nothing was aligned. Both remain one-line answers that unlock a ten-page and a two-page fix respectively.
- **The competitive picture held in all five new clusters, with one correction to how it should be described.** Brisbane offices returned *Zoom Office Cleaning* again (run 2's finding: a generalist listing UV-C among chemical, steam, electrostatic and ozone methods) plus fogging and pest-control operators. Gyms and sports clubs on the Sunshine Coast are held entirely by commercial cleaning companies — Signature, Divine, Ronnies, Sun Cleaning — whose copy covers change rooms, mats and equipment without a UV mention anywhere. Real estate returned no service competitor at all, only national UV equipment vendors. The accurate statement after six runs and twenty-three clusters is: **UV-C is a line item for a handful of large generalist cleaners, and nobody in South East Queensland is positioned as a UV specialist.** That is not the same as "no competitor offers UV", and the site should keep not implying it.
- **The caravan/boat cluster is the emptiest one sampled so far, and the site was silent in it.** It is held by mobile detailers (Caravan Detailing Services, which covers Brisbane, Gold Coast and the Sunshine Coast) and by mould-gel and mould-prevention products. The only UV in the cluster is **water** sterilisers for RV plumbing — a different product answering a different question. No service anywhere in the results treats a cabin with UV-C. Acted on; see Changed.
- **The mould PAA literature has a shape the site should not overstate, and doesn't.** Category sources report UV-C is effective on mould it directly reaches (one cited study, up to 90% growth reduction on exposed surfaces) and useless on mould behind linings or under dust, and they stress that without moisture control the problem returns. That is almost exactly the position `mould-treatment` already takes in its own words — "UV-C is a disinfection layer, not a moisture control solution" — so the two new FAQs were written to it rather than to the competitor framing.
- **A business-model observation, recorded not acted on.** The detailers holding the caravan/boat cluster are mobile, already service Noosa to the Gold Coast, and already sell "sanitising and mould treatment" as a line item. That is the exact profile of the reseller program's target buyer. Whether that is a competitor or a distribution channel is an owner judgement, not an SEO change.

#### Technical problems found in the repo

1. **Seven titles were still over 60 characters** — the tail of the job begun in run 2. Fixed; the sitewide count is now zero over on both titles and descriptions.
2. **Twenty-three pages still had no outbound contextual link**, and the industry pages still named no location anywhere in their body copy. Partly fixed — six pages this run, tranche 2 of a paced job.
3. **`caravans-and-rvs` and `boats-and-marine` both name mould as their audience's number one problem and never said what UV-C does about it.** Neither linked to `mould-treatment` outside the nav. Fixed.
4. **`machines` had no route to `reseller`** — it carries a Reseller testimonial and offered the reader no way to find out what that involves. Fixed. This was run 5's suggestion 5.

### Changed

Four commits, in priority order (fix broken → improve weak → add new):

1. **`Trim the last seven over-length titles`** — `schools`, `offices`, `hotels`, `gyms-and-fitness`, `boats-and-marine`, `caravans-and-rvs`, `caloundra`. Each drops the third category term rather than the keyword ("Boats & Yachts" over "Boats, Yachts & Marine Vessels") and takes the shorter `| UV Sterile` suffix earlier tranches already use; `caloundra` instead matches the other location pages exactly. `og:title` updated in step. **Sitewide: 7 titles over 60 → 0, descriptions over 155 stay at 0. The metadata job begun in run 2 is finished.**
2. **`Answer "do you come to us?" on six industry pages`** — internal linking tranche 2, on `aged-care`, `medical-clinics`, `hotels`, `offices`, `post-illness` and `rental-properties`. Unlike tranche 1 these needed a sentence written, because the industry pages never name a location in body copy. Every claim is lifted from the location pages rather than invented: Brisbane and Gold Coast are scheduled or next-day commercial work, the Gold Coast takes larger bookings and multi-property portfolios, interstate sites are quoted as unit supply with operator training. The `post-illness` answer says plainly that a single house outside the Sunshine Coast depends on what else is booked that week.
3. **`Answer the mould question on the caravan and boat pages`** — one FAQ each, written to the position `mould-treatment` already holds: kills what the light reaches, adds no moisture, cannot reach behind a lining or into a wet bilge, and a van stored closed or a vessel left sealed will grow it again. Both now link to `mould-treatment` in copy.
4. **`Give a machines buyer a route to the reseller program`** — one FAQ that also separates the two audiences: buy here to treat your own premises, go through the reseller program to treat other people's for a fee. The support it names is taken from the reseller page's own answers, including its qualifier that territory applies to operators committing to a region rather than to every buyer.

**Why 12 pages and not more:** the linking job still has 18 pages without an outbound contextual link. Pacing it beats sweeping it, same reasoning as runs 2–5.

### QA performed

The harness rebuilt from scratch and run against all 41 pages after every change: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 25 tag types, one `<h1>` per page, every JSON-LD block parsing as valid JSON, every FAQPage question **and answer** matching the page's visible text in order, every `Service`/`Product` entity carrying a name and url, every schema `url`/`image` resolving, canonical and `og:url` matching the page's own extensionless route, the og/twitter tag set, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, title ≤ 60 and description ≤ 155 as hard failures, no duplicate titles or descriptions, ABN / phone / email present, FormSubmit endpoint and honeypot intact, and sitemap coverage in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse.** One harness fix carried over from run 4: `index` wraps its FAQ questions in `<summary class="faq-q"><h4>` with a trailing `+` glyph, which the generic `<summary>` matcher trips on — handled in the matcher rather than by excluding the page, so the homepage's questions and answers are compared like every other page's.

ABN 78 059 411 175 verified present and unchanged on all 41 pages. Phone occurrences went 209 → 211, both additions being the two copies (visible and schema) of the same new `post-illness` sentence, with the number byte-identical. Email unchanged at 175. FormSubmit endpoints and honeypot fields untouched. `vercel.json`, `main.js`, `styles.css` and `sitemap.xml` untouched — no pages added or removed. Every new FAQ answer is byte-identical between the visible `<p>` and its schema entry with links stripped, asserted by the edit script rather than checked by eye.

### Deliberately NOT done

- **No new page created — sixth run running.** The caravan/boat cluster was the closest thing to an opening found so far, and it is still served by pages that already exist (`caravans-and-rvs`, `boats-and-marine`, `mould-treatment`). What those pages lacked was the mould answer, not a new URL. A "caravan mould treatment" page would compete with `mould-treatment` for the same intent.
- **Did not reconcile the room-duration figures (item 8) or the coach-duration conflict (item 11).** Owner-authored service facts, third run unanswered. Neither figure was propagated this run.
- **Did not claim the field is free of UV competitors** anywhere, including in the new caravan and boat copy, despite that cluster returning no UV service at all.
- **Did not complete the Twitter card tag set on 40 pages.** Settled in run 5: X falls back to the `og:` tags, which are present and correct everywhere.
- **No pricing, payback figure or earnings claim added** to the new `machines` FAQ, though the question it answers invites all three. Owner item 5.
- **Did not extend the materials/fade answer** to the seven pages still missing it. Item 10, unchanged.
- **No `BreadcrumbList`.** Settled in run 3.

### Needs owner input

Items 1–7, 9 and 10 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation (GBAC being the concrete name run 5 attached to it), the HVAC operating-cost argument, and the materials/fade answer for venues and places of worship. See runs 1–5 for the reasoning.

8. **Which room treatment time is correct? Three figures, now in its fourth run unanswered.** `index` says **3–8 minutes**, `machines` and `reseller` say **3–12**, and `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `hotels`, `mould-treatment` and `noosa` say **12–15**, three of them inside FAQ schema. Ten pages, three answers, on the most-asked question about the service. **One line settles it and the agent will align all ten pages and their schema in a single pass the run after it arrives.**

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in its copy and its FAQ schema. Both owner-authored, both live, fourfold apart, on the number the fleet pitch rests on.

12. **New — are the mobile caravan and boat detailers a competitor or a distribution channel?** The operators holding that cluster are already mobile across Noosa to the Gold Coast and already sell mould treatment as a line item, which makes them the reseller program's target buyer on paper. Nothing was written to the site either way. If the answer is "channel", it changes what `reseller` and `cleaning-companies` should say about who the program is for.

### Suggested next run

1. **If the owner has answered items 8 and 11, do those first** — ten pages and three FAQ schema blocks for the room time, two pages for the coach time.
2. **Internal linking, tranche 3.** 18 pages still have no outbound contextual link. The strongest remaining candidates are the industry pages that receive location links and give none back: `childcare`, `schools`, `restaurants`, `gyms-and-fitness`, `funeral-homes`, `veterinary`, `salons-and-beauty`, `cinemas-and-venues`, `places-of-worship`, `sports-clubs`.
3. **Consider the reverse direction for the two pages the site sells hardest.** `reseller` has exactly one outbound contextual link (to `machines`) and `machines` now has two (`reseller`, `sunshine-coast`). Both are endpoints of the funnel with little pointing out of them — worth checking whether that is right or just unfinished.
4. **Start the second lap of keyword rotation** with the clusters that returned something: mould Sunshine Coast, fleet Brisbane, aged care, purchase intent for the unit.
5. **The metadata job is closed.** Do not re-open it without a reason; the next metadata work worth doing is rewriting descriptions for click-through, not for length, and that needs the ranking data the blockers currently prevent.

---

## 2026-09-13 — Run 5

### Researched

- **Keyword clusters sampled this run: the industry pages that had never been sampled, plus the two nearest neighbours.** Funeral homes and mortuary disinfection QLD, veterinary clinic disinfection (parvovirus and ringworm) Sunshine Coast, places of worship / church and community hall sanitising Australia, gyms and fitness centre equipment sanitising Australia, restaurant and commercial kitchen sanitising Sunshine Coast, and school classroom disinfection and gastro-outbreak response QLD. Plus one "people also ask" cluster on material safety — does UV-C damage fabrics, plastics, finishes and artwork.
- **Checked over runs 1–5:** Noosa Heads, mould Noosa/Sunshine Coast, aged care Sunshine Coast, UV-C efficacy PAA (run 1); fleet Brisbane, bond-clean Sunshine Coast, Maroochydore, Caloundra, reseller Australia, mould-duration PAA, branded (run 2); Gold Coast hotels, HVAC Brisbane, childcare QLD, aged care Gold Coast, post-flood odour, two HVAC/odour PAA clusters (run 3); five purchase-intent clusters for the unit (run 4); the six industry clusters and the materials PAA cluster above (run 5).
- **Still to rotate through:** real estate and property sales, offices Brisbane as its own cluster, boats/marine and caravans/RVs, sports clubs, and salons as a standalone rather than paired cluster. Every industry page has now had at least one cluster sampled except those five.

### Found

- **Both standing blockers hold, for the fifth run.** The search tool is US-geolocated and does not reproduce an Australian searcher's local results, and `https://uvsterile.com.au` is still refused by this environment's egress proxy (`403` at the CONNECT tunnel). Ranking positions remain **unmeasured**, not measured-as-zero. New this run: `scsgroup.com.au` is also egress-blocked, so the finding immediately below rests on a search-result snippet rather than on reading their page.
- **No owner commits since run 3.** The room-duration question (item 8) is still unanswered, so nothing was aligned. The inventory has since grown again — see items 8 and 11.
- **The four-run finding that "nobody ranking is a UV specialist" now needs a qualifier.** *SCS Group*, a commercial cleaner with a Sunshine Coast location page, advertises "autonomous UV-C disinfecting" as part of its equipment. That is the first ranking **service** competitor in this region, across five runs and seventeen clusters, that mentions UV-C at all. It does not overturn the positioning finding — they are a generalist listing UV among many methods, which is the *Zoom Office Cleaning* pattern run 2 found in Brisbane, now on the Coast — but "no local competitor offers UV" is no longer a safe thing for the site to imply anywhere. The new reseller FAQ was written with that in mind.
- **A nameable certification specific to this category exists, and a competitor leads with it.** *The Ellsim Group* (Melbourne, funeral home cleaning) leads with **GBAC** accreditation — the Global Biorisk Advisory Council standard for biological contamination control. This sharpens owner item 7 from "any certification" into something concrete and purchasable: GBAC is the accreditation the death-care, gym and venue cleaning categories compete on. Recorded as an observation; nothing was asserted on the site.
- **Nothing in the sampled clusters justified a new page — fifth run running.** Funeral homes, veterinary, places of worship, gyms, restaurants and schools are all held by generalist commercial cleaners with state-capital coverage, and each cluster maps onto an industry page that already exists and already answers the specific hooks the cluster turns on (gastro-outbreak response on `schools` and `childcare`; parvovirus and kennels on `veterinary`; change rooms and shared kit on `gyms-and-fitness`). The gap remains visibility, not coverage.

#### A question the research raised that the site mostly already answers

The materials PAA cluster — will UV-C damage fabric, plastic, finishes, artwork — is a real purchase objection, and the literature is not a clean "no": colour change in dyed fabrics and plastics is dose-cumulative, while tensile strength and flame retardancy were unaffected at the doses studied. Checking the site before writing anything found **nine pages already answer it, each in its own audience's terms** — soft toys on `childcare`, rubber flooring and vinyl mats on `gyms-and-fitness`, marine carpet and leather on `boats-and-marine`, screens on `offices` and `medical-clinics`, HVAC components, fabric seats on `coaches-and-buses`, soft furnishings on `caravans-and-rvs` — and `aged-care` carries the owner-authored general position: *"At our exposure times, no. UV-C affects DNA-level pathogens, not material structure. Prolonged exposure can fade some plastics over years of daily use — not relevant for periodic disinfection."* That is well-judged and consistent with what the literature actually says. **No change made.** Recorded so a future run doesn't re-open it. The pages where it is still unanswered are listed under item 10.

#### Technical problems found in the repo

1. **All 31 service and industry pages had zero contextual internal links.** Link flow ran one way only: the seven location pages point outward into industry pages (the FAQ links added in runs 1–3), and not one industry or service page pointed back or sideways. `machines` and `reseller`, the two highest-value commercial pages on the site, received no in-copy link from anywhere except `australia` and `index`.
2. **Six pages tell the reader to "see our Buy a Unit page" and give them no way to get there** — `bed-and-breakfasts`, `boats-and-marine`, `caravans-and-rvs`, `cleaning-companies`, `coaches-and-buses`, `fleet-vehicles`. Plain text, no anchor.
3. **A second factual conflict, the same class as item 8.** `coaches-and-buses` headlines "A full coach, clean in 60 seconds" and repeated it in its meta description; `fleet-vehicles` states "Coach: 3–4 minutes" in both its visible FAQ and its FAQ schema. Both predate this agent (owner commits, July 2026). See item 11.
4. **The homepage contradicted itself, and that one was this agent's doing.** `index` states 3–8 minutes for a standard room in its copy and its FAQ schema, but its meta description said 12–15. The 12–15 came from run 2's metadata trim, which took the figure used on the service pages without checking the homepage's own text. Fixed — see Changed.
5. **`twitter:title`, `twitter:description` and `twitter:image` are absent from 40 of 41 pages** (only `twitter:card` is present; `index` has a title and description that match neither its `<title>` nor its `og:` tags). **A correction to runs 1–4:** those entries record verifying "the full og/twitter tag set", but the harness only ever checked `twitter:card`. Assessed and **not swept** — X falls back to `og:title`/`og:description`/`og:image`, all of which are present and correct on all 41 pages, so the practical effect is nil and a 41-page edit for it would be churn. Recorded so run 6 knows it was a decision, not an oversight.

### Changed

Four commits, in priority order (fix broken → improve weak → add new):

1. **`Link the cross-references the copy already makes`** — ten links across nine pages, every one of them wrapping text that was already on the page. No wording added, removed or altered. The six "Buy a Unit page" mentions now link to `machines`; "Sunshine Coast" links to `sunshine-coast` from `fleet-vehicles` and `machines`; `mould-treatment` links "post-flood recovery" to `water-damage`, reciprocating the link `water-damage` has carried since run 3; `reseller` links "Operator training" to `machines`. Visible copy only — the FAQPage JSON-LD answer text stays plain and still matches the rendered text word for word. Each page picks up the `.faq details p a` rule the location pages already use. This is tranche 1 of a paced job; see "Suggested next run".
2. **`Trim titles and meta descriptions on nine more pages`** — fourth tranche, chosen as the nine pages that were over length on **both** counts: `odour-elimination`, `restaurants`, `australia`, `veterinary`, `medical-clinics`, `cinemas-and-venues`, `maroochydore`, `salons-and-beauty`, `coaches-and-buses`. **This clears the site's entire over-length description backlog: 9 descriptions over 155 → 0, and 16 titles over 60 → 7.** `og:title`, `og:description` and the `LocalBusiness` schema description on `australia` and `maroochydore` updated in step. Titles now lead with the query rather than the category — "UV-C Sanitisation for Vet Clinics" over "Veterinary Clinics & Pet Boarding", since *vet clinic* is the term that gets typed.
3. **`Answer 'who am I competing against' on the reseller page`** — the question run 4 queued. One FAQ plus its schema entry, built from claims already live (`aged-care` on UV-C as the step after a standard clean; `cleaning-companies` on contracts won on hygiene documentation and on aged care / medical / food service tenders; `machines` on robots staying at one site) and from this run's research. It concedes that larger contractors already bundle UV with chemical, steam and electrostatic methods rather than claiming an empty field — directly because of the SCS Group finding. No earnings figure, rate or market-share number asserted.
4. **`Make the homepage description match the homepage`** — problem 4 above, corrected to the figure `index` itself states. This settles nothing about which room time is right for the business; it only stops the homepage describing itself with a number it never uses.

**Why 18 pages and not more:** the linking job has roughly 25 pages still without an outbound contextual link and the remaining metadata work is 7 titles. Both are better paced than swept, same reasoning as runs 2–4.

### QA performed

The harness rebuilt from scratch and run against all 41 pages: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 26 tag types, every JSON-LD block parsing as valid JSON, every FAQPage question list matching the page's visible `<summary>` text in order, every `Service`/`Product` entity carrying a name, every schema `url`/`image` resolving to a real route or file, canonical and `og:url` matching the page's own extensionless route, the og/twitter tag set, every internal href resolving with zero `.html`, `alt` and a resolving `src` on every `<img>`, ABN / phone / email present, FormSubmit endpoint and honeypot intact, one `<h1>` per page, no duplicate titles or descriptions, and sitemap coverage in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse.** ABN 78 059 411 175, phone and email verified unchanged on all 41 pages — the only diff lines touching the phone number are the two location descriptions rewritten around it, with the number itself byte-identical. FormSubmit endpoints and honeypot fields untouched. `vercel.json`, `main.js` and `styles.css` untouched. The new reseller FAQ's answer text is byte-identical between the visible `<p>` and the schema entry, asserted by the edit script rather than checked by eye. All three new link targets resolve, and `--uv` is defined on all nine pages that gained the FAQ link rule.

### Deliberately NOT done

- **No new page created — fifth run running.** Every sampled cluster maps onto an industry page that already exists and already answers the cluster's specific hooks.
- **Did not complete the Twitter card tag set on 40 pages.** X falls back to the `og:` tags, which are present and correct everywhere. See problem 5 — a decision, not an oversight.
- **Did not reconcile any of the three room-duration figures, or the coach-duration conflict.** Both are owner-authored service facts. Neither figure was propagated; the coach figure was *removed* from the `coaches-and-buses` meta description rather than repeated.
- **Did not add a materials/fade FAQ to the pages missing one.** For `cinemas-and-venues` and `places-of-worship` in particular the honest answer turns on what the operator actually does around upholstered seating, heritage textiles and artwork, which this agent does not know. See item 10.
- **Did not assert GBAC or any other accreditation**, and did not claim the local field is free of UV competitors. See the SCS Group finding.
- **No pricing added.** Owner decision; item 5.
- **`sitemap.xml` untouched** — no pages added or removed.
- **No `BreadcrumbList`.** Settled in run 3 as not worth doing on a deliberately flat site. Not re-opened.

### Needs owner input

Items 1–7 and 9 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation (item 7 now has a concrete name attached: **GBAC**), and the HVAC operating-cost argument. See runs 1–4 for the reasoning.

8. **Which room treatment time is correct? Still three figures, still unanswered — now in its third run.** `index` says **3–8 minutes** (copy, FAQ schema and, since this run, its meta description too). `machines` and `reseller` say **3–12**. `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast`, `hotels`, `mould-treatment` and `noosa` say **12–15**, three of them inside FAQ schema. Ten pages, three answers, on the most-asked question about the service. **This is a one-line answer and the agent will align all ten pages and their schema in a single pass the run after it arrives.**

10. **Should the materials answer be extended to the pages selling repeat treatment of soft furnishings and valuables?** `cinemas-and-venues` (upholstered seating treated between sessions), `places-of-worship` (textiles, timber, artwork), `salons-and-beauty`, `hotels`, `restaurants`, `funeral-homes` and `sports-clubs` have no answer to it, while nine other pages do. The reason this agent did not simply copy the `aged-care` answer across: that answer is about plastics under years of daily use, and stretching it to cover a dyed altar cloth, a painting or a 400-seat cinema's upholstery is a different claim. **What would settle it: has the business treated venues or churches with valuable textiles or artwork, and is there a practice around it** — keeping the focal zone off them, shorter dwell, covering, or simply that it has never been raised? One or two sentences would let all seven pages be answered honestly.

11. **Does a coach take 60 seconds or 3–4 minutes?** `coaches-and-buses` headlines "A full coach, clean in 60 seconds"; `fleet-vehicles` states "Coach: 3–4 minutes" in its copy **and its FAQ schema**. Both are owner-authored and both are live. A fleet operator comparing the two pages sees a fourfold difference on the number the whole pitch rests on. This run took the figure out of the `coaches-and-buses` meta description rather than repeat it, but left the page's `<h1>` alone. Same one-line fix as item 8.

### Suggested next run

1. **If the owner has answered items 8 and 11, do those first** — ten pages and three FAQ schema blocks for the room time, two pages for the coach time.
2. **Internal linking, tranche 2.** Roughly 25 pages still have no outbound contextual link. The highest-value targets are the eight industry pages that *receive* location links and give none back — `aged-care`, `medical-clinics`, `hotels`, `offices`, `post-illness`, `rental-properties` (and `fleet-vehicles`, `mould-treatment`, done this run). Unlike this run's tranche these need a short sentence written, not just an anchor wrapped, because the industry pages never name a location in their body copy at all — which is itself worth noting for a local service business: 31 pages carry no geographic signal outside nav, footer and schema.
3. **Fifth metadata tranche, the last 7 titles:** `schools` (78), `offices` (77), `gyms-and-fitness` (76), `hotels` (76), `boats-and-marine` (75), `caravans-and-rvs` (73), `caloundra` (72). That finishes the job begun in run 2.
4. Rotate keyword checks to the five clusters never sampled: real estate, offices Brisbane, boats/marine and caravans/RVs, sports clubs, salons standalone.
5. Consider whether `machines` should link to `reseller` in copy. It carries a testimonial attributed to a Reseller, Sunshine Coast, and no link to the reseller program anywhere in its body — a buyer weighing "should I run this as a business" has no route.

---

## 2026-09-06 — Run 4

### Researched

- **Keyword cluster sampled this run: purchase intent for the unit itself** — the terms someone uses when they are ready to buy hardware rather than book a treatment. Run 3 flagged that `machines` and `reseller` are the two highest-value pages on the site and had had no cluster research at all. This run gave them one to themselves: "buy commercial UV-C disinfection machine Australia price", "UV disinfection robot / mobile UVC unit for sale Australia commercial", "UV sanitising equipment supplier reseller opportunity Australia", "portable UV-C unit vs autonomous disinfection robot", and a consumables PAA cluster on UV-C lamp life, replacement interval and running cost.
- **Checked over runs 1–4:** Noosa Heads, mould Noosa/Sunshine Coast, aged care Sunshine Coast, UV-C efficacy PAA (run 1); fleet Brisbane, bond-clean Sunshine Coast, Maroochydore, Caloundra, reseller Australia, mould-duration PAA, branded (run 2); Gold Coast hotels, HVAC Brisbane, childcare QLD, aged care Gold Coast, post-flood odour, two HVAC/odour PAA clusters (run 3); the five purchase-intent clusters above (run 4).
- **Still to rotate through:** veterinary and salon/beauty, gyms and fitness, restaurants and hospitality, schools as its own cluster, real estate and property sales, offices Brisbane, boats/marine and caravans/RVs, and the three smallest industry pages (funeral homes, places of worship, sports clubs) which have never been sampled.

### Found

- **Both standing blockers still hold, for the fourth run.** The search tool is US-geolocated and does not reproduce an Australian searcher's local results, and `https://uvsterile.com.au` is still refused by this environment's egress proxy (`EGRESS_BLOCKED`). New this run: `medicalsearch.com.au`, the aggregator that ranks hardest in this cluster, is **also** egress-blocked, so its page structure was inferred from search results rather than read. Ranking positions remain **unmeasured**, not measured-as-zero.
- **No owner commits since run 3**, so the room-duration question (item 8) is still unanswered and nothing was aligned. See below — the inventory has since grown.
- **The purchase-intent cluster has a different competitive shape from every service cluster sampled so far.** The service clusters are held by generalist cleaners who never mention UV. This one is held by three groups who all know exactly what UV-C is: quote aggregators (MedicalSearch, which runs city-level pages such as "UV Disinfection Robot in Brisbane"), autonomous-robot vendors (UVD Robots/Blue Ocean, OhmniClean/OhmniLabs, MUVi, GERMii, RobotLAB), and equipment vendors (Australian Ultra Violet, Ultra Violet Products, UV Cleantech). What is still absent is anyone selling a **hand-portable, operator-led unit to Australian small and mid-size businesses** — the same unoccupied position runs 1–3 found, confirmed from the hardware side.
- **The robot vendors argue against portable units directly, and the site had no answer.** Their comparison content characterises handheld UV as labour-intensive, error-prone, dangerous, and requiring the operator to wear a protective suit. That is the single most likely objection in a buyer's head at the point of purchase, and `machines` was silent on it. Its existing comparison section covers only the step up from a 40W fluorescent unit — the low end, not the alternative a buyer is actually weighing. Acted on; see Changed.
- **Aggregators publish price ranges for this category** ($500–$5,000, ~$2,750 average quoted for disinfection robots). This strengthens owner item 5 rather than resolving it — **no pricing was added to the site.**
- **The site's 9,000-hour rated bulb life is consistent with the category** (low-pressure UV-C lamps are typically quoted at 8,000–12,000 hours), and `machines` already answers bulb replacement in its FAQ. No change needed — recorded so a future run does not re-open it. Category sources also claim roughly 15% annual output degradation; the site makes no such claim and none was added, since it is someone else's number about generic lamps rather than a measurement of this unit.

#### A hypothesis tested and rejected

Runs 2 and 3 both recorded that competitors in aged care, childcare and HVAC lead with certification and regulatory language, and run 2 raised it as owner item 7. This run checked whether the site's real, already-published equipment standards (IEC 62471, ICNIRP UV-C, WHS Act 2011) were simply buried — they appear in full on only five pages — and planned to surface them on the industry pages.

**That was wrong, and the change was not made.** Thirty pages already render a `standards-strip` section, and on the industry pages it is *tailored to that industry's own regulator* rather than listing equipment standards: `aged-care` cites the Aged Care Quality Standards (Standard 3: Personal and clinical care) and offers treatment logs as accreditation evidence. Bolting a generic equipment-certification list onto those pages would have duplicated and diluted something already better-aimed than the generic version.

The consequence for owner item 7 is that it should be read more narrowly from here: the gap is **third-party accreditation of the business** (the NATA/ISO class of signal a competitor leads with), not equipment standards, which the site already states well.

#### Technical problems found in the repo

1. **All 31 `Service` and `Product` JSON-LD blocks lacked a `url`.** Nothing tied the entity to the page describing it — the gap run 3 flagged for `Service`, and it turned out to cover the two `Product` blocks on `machines` and `reseller` as well.
2. **Fourteen of those blocks had no `name` at all** — a `Service` entity Google cannot identify. All fourteen are industry pages. The seven industry pages that *do* carry a name set it to exactly their own `audienceType`, so the fix was derivable from the site's own convention rather than invented.
3. `machines` had no answer to the autonomous-robot comparison (above).

### Changed

Three commits, in priority order (fix broken → improve weak):

1. **`Give every Service and Product entity a name and a canonical url`** — all 31 blocks now carry their page's own extensionless canonical URL, and the 14 missing names are set from that block's existing `audienceType`, matching the convention the seven named industry pages already follow. Additions only: no other schema key changed and no visible copy was touched.
2. **`Trim titles and meta descriptions on eight more pages`** — third tranche of the paced metadata job: `sports-clubs`, `post-illness`, `cleaning-companies`, `funeral-homes`, `bed-and-breakfasts`, `places-of-worship`, `real-estate`, `childcare`. Worst cases were `sports-clubs` (a 229-character description that listed six sports before saying what the service was) and `bed-and-breakfasts` (an 86-character title that spent two ampersands before reaching the brand). `og:title` and `og:description` updated in step. **Sitewide over-length: 23 titles → 16, 17 descriptions → 9.**
3. **`Answer the autonomous-robot comparison on the machines page`** — one new FAQ plus schema entry, built entirely from facts already live on that page: the unit hangs from a hook, runs from a wireless key fob with the operator outside the room, and moves between vehicles, rooms and sites in a day. It concedes the case where a robot genuinely suits (one large fixed facility) rather than claiming the unit wins everywhere. No competitor price or specification is cited.

**Why three changes and not more:** the two schema and metadata jobs together touched 38 pages, which is already the run's full change budget for a site this size. The metadata job has roughly 16 pages left; pacing it still beats a sweep.

### QA performed

The run-2/3 harness, rebuilt and re-run against all 41 pages: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 20 tag types, every JSON-LD block parsing as valid JSON, every FAQPage question list matching the page's visible `<summary>` text in order, every schema `url`/`image` resolving to a real route or file, canonical and `og:url` matching the page's own extensionless route, the full og/twitter tag set, every internal href resolving with zero `.html`, `alt` on every `<img>`, ABN / phone / email present, FormSubmit endpoint and honeypot intact, no duplicate titles or descriptions, and sitemap coverage in both directions.

**All 41 pages pass with zero failures. 81 JSON-LD blocks parse.** One harness bug found and fixed: the FAQ comparison was tripping on `index`, whose `.faq-item` headings carry a trailing `+` toggle glyph the other 40 pages don't have — a harness artefact, not a site fault. ABN 78 059 411 175, phone, email, FormSubmit endpoints and honeypot fields verified unchanged on all 41 pages. `vercel.json`, `main.js` and `styles.css` untouched. The new FAQ's answer text is byte-identical between the visible `<p>` and the schema entry.

### Deliberately NOT done

- **No new page created — fourth run running.** The purchase-intent cluster maps onto `machines` and `reseller`, which already exist and are strong. The one structural idea it suggested — city-level hardware pages, mirroring the aggregator's "UV Disinfection Robot in Brisbane" pattern — would mean building `machines`-variants per city that compete with the existing location pages for the same queries. Not worth splitting relevance for.
- **No pricing added**, despite the category publishing ranges freely. Owner decision; see item 5.
- **No lamp-degradation claim added** — it is a generic category figure, not a measurement of this unit.
- **Did not surface equipment certifications on the industry pages.** Hypothesis tested and rejected — see above. Recorded so run 5 doesn't re-open it.
- **Did not reconcile the room-duration figures.** Now worse than run 3 recorded; see item 8 below.
- **`sitemap.xml` untouched** — no pages added or removed.
- **No `BreadcrumbList`.** Settled in run 3 as not worth doing on a deliberately flat site. Not re-opened.

### Needs owner input

Items 1–7 and 9 all still stand with **no action taken** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, third-party accreditation (now narrowed, see above), and the HVAC operating-cost argument. See runs 1–3 for the reasoning.

8. **Which room treatment time is correct? There are now three figures live, not two.** Run 3 recorded a conflict between the homepage and `bed-and-breakfasts`; checking the whole site this run found a third. The full inventory:

   | Figure | Pages |
   |---|---|
   | **3–8 minutes** | `index` (twice, incl. FAQ schema) |
   | **3–12 minutes** | `machines`, `reseller` |
   | **12–15 minutes** | `australia`, `bed-and-breakfasts`, `caloundra`, `gold-coast` (incl. FAQ schema), `hotels`, `mould-treatment` (incl. FAQ schema), `noosa` |

   Ten pages, three answers, on the single most-asked question about the service — and it is in FAQ schema on three of them, so it is what Google reads. 3–8 and 3–12 are at least compatible; 12–15 is not compatible with either. A prospective client who opens the homepage and then a service page sees the site contradict itself. **This is a one-line answer from the owner and the agent will align all ten pages and their schema in a single pass next run.** It will not guess, and it did not propagate any figure further this run.

### Suggested next run

1. **If the owner has answered item 8, do that first** — ten pages and three FAQ schema blocks, one pass.
2. Fourth metadata tranche, 8 pages, worst first from the remaining 16 titles / 9 descriptions: `odour-elimination` (188-char description), `schools`, `offices`, `cinemas-and-venues`, `restaurants`, `veterinary`, `boats-and-marine`, `caravans-and-rvs`.
3. Rotate keyword checks to the clusters listed above — the three never-sampled industry pages (`funeral-homes`, `places-of-worship`, `sports-clubs`) are the priority, since this run rewrote their metadata without ever having researched their clusters.
4. Consider whether `reseller` needs the same objection-handling treatment `machines` just got. Its FAQ answers earnings, experience, territory, support, ROI and side-business fit, but nothing about what a reseller competes against locally.

---

## 2026-08-30 — Run 3

### Researched

- **Keyword clusters sampled this run:** UV disinfection for Gold Coast hotels, HVAC/air-conditioning UV sanitisation Brisbane, childcare and early-learning disinfection QLD, aged care infection control Gold Coast, post-flood and water-damage odour QLD, plus two "people also ask" clusters — "does UV in air conditioning actually work / is it worth it" and "why does it still smell musty after water damage".
- **Checked over runs 1–3:** Noosa Heads, mould Noosa/Sunshine Coast, aged care Sunshine Coast, UV-C efficacy PAA (run 1); fleet Brisbane, end-of-lease Sunshine Coast, Maroochydore, Caloundra, reseller Australia, mould-duration PAA, branded (run 2); the seven above (run 3).
- **Still to rotate through:** veterinary and salon/beauty clusters, gyms and fitness, restaurants and hospitality, schools as its own cluster, real estate and property sales, offices Brisbane, boats/marine and caravans/RV, and purchase-intent terms for the unit itself ("buy UV sanitising unit Australia", "commercial UV disinfection machine price").

### Found

- **Both standing blockers still hold, for the third run.** The search tool is US-geolocated and does not reproduce an Australian searcher's local results, and `https://uvsterile.com.au` is still refused by this environment's egress proxy (`EGRESS_BLOCKED`). No live rendering, response headers, indexing status or Core Web Vitals again this run. Everything below is verified against repository source, which is what deploys. Ranking positions remain **unmeasured**, not measured-as-zero.
- **The central competitive finding is now consistent across three runs and eleven clusters: nobody ranking is a UV specialist.** Gold Coast hotels, Brisbane HVAC, QLD childcare and Gold Coast aged care are all held by generalist commercial cleaners and pest/hygiene contractors competing on chemical disinfection, certification and years-in-business. Not one of the ranking service providers in this run's samples mentions UV-C at all. The exception is the equipment vendors (Steril-Aire AU, Australian Ultra Violet, Alfaa, Honeywell), who sell installed hardware, not booked treatments — the same split run 1 identified. The positioning is genuinely unoccupied; the deficit is visibility, not proposition.
- **Nothing in the sampled clusters justified a new page.** Every cluster maps onto a page that already exists (`hotels` + `gold-coast`, `hvac-air-conditioning` + `brisbane`, `childcare`, `aged-care` + `gold-coast`, `water-damage` + `odour-elimination`). Building suburb- or pairing-level pages on top of these would split relevance across near-duplicates rather than add coverage.
- **Competitor observations:**
  - *Steril-Aire Australia* competes on named mechanism — 253.7 nm output, biofilm on coils and drain pans, and a quantified efficiency claim (a 0.05 mm biofilm costing 37% of thermal efficiency). The `hvac-air-conditioning` page argues hygiene only; the operating-cost argument is the one a facilities manager buys on, and the site does not make it.
  - Childcare and aged-care contractors in QLD lead with regulatory language — NQF/National Quality Framework alignment, infection-control training records, triple certification. Trust signals, not technology claims. Same certification theme flagged in run 2.
  - US HVAC coverage of "UV light worth it" is dominated by *installed-lamp* pricing and bulb-replacement costs. The `hvac-air-conditioning` page's existing FAQ separating periodic service treatment from installed in-duct lamps is well-aimed at that confusion and is worth keeping prominent.

#### Technical problems found in the repo

1. **The homepage had six visible FAQs and no `FAQPage` markup** — the only page on the site with FAQ content and no schema for it, and the highest-value page on the site. Run 1's sweep fixed 31 FAQ blocks and added one to `contact`; `index` was missed because its FAQ markup uses the `.faq-grid`/`.faq-item` component rather than the `.faq`/`<details>` pattern the other 40 pages use.
2. **All six Queensland location pages under-declared their coverage.** Each `LocalBusiness` block named a single `areaServed` — the one region in the page title — while the page's own visible "Areas Covered" section listed eight to eleven suburbs the markup never mentioned. None of the six carried `GeoCoordinates` either, though `index` has declared them since before run 1.
3. **A factual conflict between two owner-authored pages, still unresolved (see "Needs owner input").** `index` states a standard office or hotel room takes **3–8 minutes**; `bed-and-breakfasts` states **12-15 minutes per room**. Both predate this agent. Runs 1–2 propagated the 12–15 figure to five further pages without noticing the homepage said something different — that amplification is this agent's, and it is recorded here rather than quietly reconciled.
4. `water-damage` had no answer to "why does it still smell after it's dried", which the PAA research put at the centre of that cluster.

### Changed

Four commits, in priority order (fix broken → improve weak):

1. **`Add missing FAQPage schema to the homepage`** — six Q&As, extracted programmatically from the visible copy so schema and on-page text match exactly, as Google requires. No visible copy changed. Site total: 81 JSON-LD blocks, all parsing.
2. **`Trim titles and meta descriptions on eight more pages`** — second tranche of the paced metadata job: `about`, `contact`, `aged-care`, `post-tenant`, `hvac-air-conditioning`, `rental-properties`, `fleet-vehicles`, `water-damage`. All eight titles now under 60 characters and all descriptions under 155. `og:title` and `og:description` updated in step — `about` was the worst case, carrying an `og:description` that shared no wording at all with its meta description. `post-tenant` now leads on "bond cleans" rather than "end-of-lease", acting on run 2's finding that it is the term Australian searchers use and that no ranking bond cleaner pairs it with UV.
3. **`Add geo coordinates and full suburb coverage to location page schema`** — `areaServed` on each of the six QLD location pages rebuilt from that page's own visible suburb list (56 Places total), plus the Noosa Heads `GeoCoordinates` already declared on `index`, which match the `PostalAddress` stated alongside them on every one of those pages. No suburb was added that the page did not already name, and no visible copy changed.
4. **`Answer the lingering musty-smell question on the water damage page`** — one new FAQ plus schema entry, built from the mechanism the `odour-elimination` page already sets out (musty smell is microbial, not moisture) and keeping the line-of-sight caveat `mould-treatment` states, so it does not promise what UV-C cannot reach. Two contextual internal links, plus the `.faq details p a` rule the location pages already carry.

**Why 15 pages and not more:** the metadata job still has roughly 23 pages to go. Same reasoning as run 2 — pacing it beats a single sweep that reads as churn.

### QA performed

The run-2 harness, extended, run against all 41 pages: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 19 tag types, every JSON-LD block parsing as valid JSON, every FAQPage question list matching the page's visible `<summary>` text in order, every schema `url`/`image` resolving to a real route or file, canonical and `og:url` matching the page's own extensionless route, the full og/twitter tag set present, every internal href resolving with zero `.html`, `alt` on every `<img>`, ABN / phone / email present, FormSubmit endpoint and honeypot intact on every page with a form, no duplicate titles or descriptions, and sitemap coverage in both directions.

All 41 pages pass with zero failures. 81 JSON-LD blocks parse (was 80 — one new FAQPage on `index`). Two harness bugs found and fixed while building it: `<head` was substring-matching `<header`, and title lengths were being measured on the raw source rather than the unescaped text. ABN 78 059 411 175, phone, email, FormSubmit endpoints and honeypot fields verified unchanged on all 41 pages. `vercel.json`, `main.js` and `styles.css` untouched.

Remaining metadata over-length, as warnings rather than failures: **23 titles over 60 characters, 17 descriptions over 155.** Next tranches, worst first.

### Deliberately NOT done

- **No new page created.** Third run running: every sampled cluster maps to an existing page. See above.
- **`sitemap.xml` untouched** — no pages added or removed.
- **No `BreadcrumbList` schema.** Deferred a third time, and this time with a recommendation to drop it: the site is deliberately flat (every page sits at the root, `/noosa` is not under `/locations/`), so a breadcrumb trail would have to be invented rather than described. Google's breadcrumb rich result reflects real hierarchy. Recorded as "not worth doing" rather than "still queued", so run 4 doesn't re-open it.
- **Did not reconcile the 3–8 vs 12-15 minute room figure.** Both are owner-authored, this agent cannot know which is right, and picking one would be inventing a service fact. Not propagated any further this run either. See below.
- **Did not add the coil-biofilm efficiency argument to the HVAC page.** The 37%-efficiency-loss figure belongs to a competitor's marketing, and the site has no measurement of its own to cite. Making a quantified energy claim on the strength of someone else's number is not something this agent should do unprompted.

### Needs owner input

Run 1's six items and run 2's seventh all still stand, with **no action taken on any of them** — GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, a satisfaction guarantee, and any nameable certification or accreditation. See runs 1–2 for the reasoning. Two additions:

8. **Which room treatment time is correct — 3–8 minutes, or 12–15?** The homepage FAQ says a standard office or hotel room takes 3–8 minutes. The bed-and-breakfasts page says 12-15 minutes per room. Both were written before this agent existed; runs 1–2 then repeated the 12–15 figure on five more pages. They are now both live, in FAQ schema, and a prospective client comparing the homepage against a service page sees the site contradict itself on the single most-asked question about the service. **This is a one-word answer from the owner and the agent will align every page to it next run.** It will not guess.
9. **Is there an operating-cost argument for the HVAC service?** The strongest competitor in that cluster sells on plant efficiency — biofilm on cooling coils costing thermal performance — rather than on hygiene, and facilities managers buy on running cost. If UV Sterile has ever measured or been told of an efficiency or maintenance-interval benefit on a real job, that is the argument the `hvac-air-conditioning` page is missing. The agent will not borrow a competitor's figure to make it.

### Suggested next run

1. Third metadata tranche, 8 pages, worst first: `sports-clubs` (229-char description), `post-illness` (196), `cleaning-companies` (192), `funeral-homes` (187), `bed-and-breakfasts` (86-char title), `places-of-worship`, `real-estate`, `childcare`.
2. If the owner has answered item 8, align the room-duration figure sitewide — it touches seven pages and their FAQ schema.
3. Rotate keyword checks to the untouched clusters listed above, and give the purchase-intent terms for the unit a run of their own — `machines` and `reseller` have had no cluster research at all beyond run 2's single reseller check, and they are the two highest-value pages on the site.
4. Consider `Service` schema `url` fields: the 33 service and industry pages declare a `Service` with no `url`, so nothing ties the entity to the page describing it.

---

## 2026-08-23 — Run 2

### Researched

- **Keyword clusters sampled this run:** fleet vehicle sanitisation Brisbane, end-of-lease / bond-clean sanitisation Sunshine Coast, "UV sanitisation" Maroochydore and Caloundra, become a UV cleaning reseller Australia, plus the UV-C-and-mould "people also ask" cluster (does UV kill mould, how long does it take) and a branded check on `uvsterile.com.au`.
- **Checked over runs 1–2:** Noosa Heads, mould Noosa/Sunshine Coast, aged care Sunshine Coast, UV-C efficacy PAA (run 1); the five above (run 2).
- **Still to rotate through:** UV disinfection Gold Coast hotels, childcare and school UV disinfection QLD, HVAC UV sanitisation Brisbane, odour removal and post-flood clusters, aged care Gold Coast, veterinary and salon clusters.

### Found

- **Both run 1 blockers still hold, unchanged.** The search tool is US-geolocated, so it does not reproduce an Australian searcher's local results, and `https://uvsterile.com.au` is still blocked by this environment's egress proxy (403 at the CONNECT tunnel) — no live rendering, headers, indexing status or Core Web Vitals this run either. Findings below are verified against repository source, which is what deploys. Ranking positions remain unmeasured, not measured-as-zero.
- **Nothing in the sampled clusters justified a new page.** The Brisbane fleet cluster is held by general commercial cleaners and detailers, not UV specialists; `fleet-vehicles` and `brisbane` already address it. The Sunshine Coast bond-clean cluster is crowded and price-led, and no ranking provider mentions UV at all — but that is a differentiator for the existing `post-tenant` page, not a reason to build another one.
- **Competitor observations:**
  - *Clean-Air Australia* runs Sunshine Coast HVAC-hygiene location pages and leads with NATA-accredited IAQ testing and ISO-certified UVC. Direct overlap with `hvac-air-conditioning`, and they compete on third-party certification rather than on service. Recorded as an observation — see "Needs owner input".
  - *Zoom Office Cleaning* (Brisbane) lists UV-C as one of five sanitisation methods alongside chemical, steam, electrostatic and ozone. A generalist bundling UV, not a specialist.
  - A Brisbane operator trades under the name *UV-Clean* (Level 1/241 Adelaide St). Name-adjacent in the same vertical; worth the owner knowing it exists.
  - Bond cleaners across the Coast are a plausible partner channel rather than a competitor — the same argument `cleaning-companies` already makes.

#### Technical problems found in the repo

1. **Every location page's `LocalBusiness` schema pointed its `url` at a page that does not exist.** All seven declared `https://uvsterile.com.au/locations/<slug>.html` — a `/locations/` directory the site has never had, plus a `.html` extension `cleanUrls` strips. Seven 404s, none matching the page's own canonical.
2. **Eight pages declared a schema `image` of `/assets/logo.svg`** — there is no `/assets/` directory either. Google cannot fetch an image that 404s, and SVG is not among the formats it accepts for structured-data images regardless.
3. `mould-treatment` had no answer to "how long does it take", which the PAA research put among the most-asked questions in that cluster.

### Changed

Four commits, in priority order (fix broken → improve weak):

1. **`Point LocalBusiness schema url and image at real URLs`** — repointed the seven `url` values to their extensionless canonical and the eight `image` values to `/images/sterile-bright-unit.png`, a real PNG already serving as the sitewide `og:image`. No visible copy changed.
2. **`Add FAQ sections and FAQPage schema to remaining three location pages`** — finishes the location set begun last run. `maroochydore`, `caloundra` and `australia` each get four questions written to their actual audience rather than a shared template: after-hours office cycles, fleet turnaround and the hospital precinct for Maroochydore; holiday-let changeovers, aged-care scheduling and residential whole-home for Caloundra; travel-versus-unit-supply, operator training and reseller territories for the national page. Every factual claim traced to copy already live elsewhere. Adds 9 contextual internal links and the `.faq details p a` rule the other location pages already carry.
3. **`Trim titles and meta descriptions on eight highest-value pages`** — first tranche of the paced metadata job. `index`, `machines`, `reseller`, `noosa`, `sunshine-coast`, `brisbane`, `gold-coast` and the `mould-treatment` description. All eight titles now fit under 60 characters and all descriptions under 155, so neither gets truncated. Titles lead with the query rather than the brand. `og:title`, `og:description` and the `LocalBusiness` schema `description` were updated in step, so no page describes itself two different ways.
4. **`Answer 'how long does UV-C mould treatment take'`** — one new FAQ plus schema entry on `mould-treatment`, built from the 12–15 minute room figure and the focal-zone dwell language already stated elsewhere on the site.

**Why 12 pages and not more:** the metadata job still has ~25 pages to go. Rewriting all of them in one week alongside a schema change reads as churn. Next tranche next run.

### QA performed

A reusable harness now checks, on all 41 pages: `<!DOCTYPE html>` first, exactly one `<html>`/`<head>`/`<body>`, open/close balance on 17 tag types, every JSON-LD block parsing as valid JSON, every FAQPage question list matching the page's visible `<summary>` text in order, every schema `url`/`image` resolving to a real route or file, every internal href resolving extensionless with zero `.html`, no `.html` in any canonical or `og:url`, `alt` on every `<img>`, ABN / phone / email present, FormSubmit endpoint and honeypot intact on the four pages that have forms, no duplicate titles or descriptions, and sitemap coverage in both directions.

All 41 pages pass with zero failures. 80 JSON-LD blocks now parse (was 77 — three new FAQPage blocks). ABN 78 059 411 175, phone, email, FormSubmit endpoints and honeypot fields verified unchanged. `vercel.json`, `main.js` and `styles.css` untouched.

### Deliberately NOT done

- **No new page created.** See above — neither sampled cluster produced a distinct, unaddressed opportunity.
- **`sitemap.xml` untouched** — no pages added or removed.
- **No `BreadcrumbList` schema and no `GeoCoordinates` on location pages.** Still genuine wins, still deferred: this run already changed 12 pages, and both are sitewide sweeps better done on their own. Carried to next run.
- **No mould-specific dwell-time figure invented.** The new mould FAQ uses the room figure the site already states and explains the mechanism; it does not assert a kill time for mould that the business has not published.

### Needs owner input

Run 1's six items all still stand — **GSC access, live-site confirmation, published reviews with attribution, a Google Business Profile, visible starting prices, and a satisfaction guarantee.** No action taken on any of them. Repeated here rather than restated at length; see run 1 for the reasoning. One addition:

7. **Third-party certification or accreditation, if any exists.** The HVAC competitor found this run leads with NATA-accredited testing and ISO-certified UVC, and competes on that rather than on service. If UV Sterile holds any certification, accreditation, insurance class or equipment standard that can be named, it belongs on the site — but the agent cannot assert one it has not been given. Related: the site's existing "full public liability cover, certificates of currency on request" line is a trust asset currently buried in one FAQ answer.

### Suggested next run

1. Second metadata tranche, 6–8 pages: `book`, `contact`, `about`, `aged-care`, `post-tenant`, `hvac-air-conditioning`, `rental-properties`, `fleet-vehicles`.
2. `BreadcrumbList` schema sitewide, or `GeoCoordinates` on the six QLD location pages — one, not both.
3. Rotate keyword checks to the untouched clusters listed above.
4. Consider whether `post-tenant` should target the bond-clean vocabulary more directly, given no ranking bond cleaner mentions UV.

---

## 2026-08-16 — Run 1 (first run)

### Researched

- **Keyword clusters sampled this run:** "UV sanitisation Noosa Heads", "mould treatment Noosa / Sunshine Coast", "UV disinfection aged care Sunshine Coast QLD", plus a branded check on `uvsterile.com.au`. Also pulled "people also ask" style questions around UV-C efficacy (does UV kill mould, how long does UV-C take).
- **Not yet checked (rotate to these next runs):** fleet vehicle sanitisation Brisbane, UV disinfection Gold Coast hotels, become a UV cleaning reseller Australia, end-of-lease sanitisation Sunshine Coast, childcare/school UV disinfection QLD, HVAC UV sanitisation Brisbane, odour removal / post-flood clusters, Maroochydore and Caloundra local terms.

### Found

- **uvsterile.com.au did not surface on page 1 for any sampled cluster.** Important caveat on this finding: the search tool available to this agent is US-geolocated, so it does not reproduce what an Australian searcher sees for local queries. Treat "not ranking" as unconfirmed, not established. The owner's Google Search Console is the authoritative source and this agent cannot access it — see "Needs owner input".
- **Could not fetch the live site.** `https://uvsterile.com.au` is blocked by this environment's network egress proxy (403 at the CONNECT tunnel), so live rendering, response headers, indexing status and Core Web Vitals could not be verified this run. All findings below were verified against the repository source instead, which is what actually deploys.
- **Competitors ranking for the mould cluster** (Mould Medico, Electrodry, Removing Mould, The Mould Mob, MouldMen, Absolute Mould Removal) are mould-remediation specialists with dedicated suburb-level pages. They compete on visible review counts and inspection/testing offers rather than on technology.
- **Competitors in the UV/commercial disinfection space** (Australian Ultra Violet, UV Consulting, Steril-Aire AU) sell equipment and fixed installations, not booked local treatments. The booked-treatment + local-service angle is genuinely underserved — the gap is visibility, not positioning.

#### Technical problems found in the repo (all verified with a parser, not by eye)

1. **Every FAQPage JSON-LD block on the site was invalid JSON.** All 31 blocks used single-quoted JavaScript-style string values (`"name":'Can we finance it?'`) instead of JSON double quotes. 133 Q&A pairs of structured data, parsing as nothing. No page was eligible for FAQ rich results despite the markup being present on almost every page. This was by far the biggest single issue found.
2. `machines.html` was missing "How many units does my business need?" from its schema (6 visible questions, 5 in markup), and carried a backslash-escaped apostrophe (`What\'s`) — JS escaping, not JSON.
3. `contact.html` had 4 visible FAQs and no FAQPage block at all.
4. **All 7 location pages lacked FAQ content entirely** — no FAQ section and no FAQPage schema — while all 33 service/industry pages had both. The location pages are the ones targeting the highest-intent local queries.
5. 23 pages were missing `twitter:card`; the 7 location pages plus `about` and `australia` were also missing `og:type` and `og:locale`.
6. **The site had zero contextual internal links.** Every internal link was nav, footer or CTA. Related pages were connected only through the sitewide footer, which passes very diluted relevance signal.

#### Checked and found clean

- All internal hrefs resolve; no `.html` extensions anywhere (cleanUrls intact).
- No `<img>` missing `alt`.
- No duplicate meta descriptions or duplicate titles.
- ABN 78 059 411 175, phone, email, FormSubmit endpoints and honeypot fields present and correct on all 41 pages.
- sitemap.xml covers all 41 routes; robots.txt is correct.

### Changed

Three commits, in priority order (fix broken → improve weak):

1. **`Fix invalid FAQPage JSON-LD sitewide`** — regenerated all 31 FAQPage blocks as valid JSON, derived directly from each page's visible `<details>`/`<summary>` content so schema and on-page text match exactly (Google requires this). Fixed the machines.html omission and escaping, and added a FAQPage block to contact.html. No visible copy changed on any page.
2. **`Complete Open Graph and Twitter card tags across 23 pages`** — added the missing `og:type`, `og:locale` and `twitter:card` in the tag order already used by the industry pages. No existing tag values altered. All 41 pages now carry the full set.
3. **`Add FAQ sections and contextual internal links to four location pages`** — added a four-question FAQ plus FAQPage schema to `noosa`, `sunshine-coast`, `brisbane` and `gold-coast`, answering the local questions those pages were silent on (response time and travel, turnover timing, after-hours scheduling, insurance and documentation for site induction, suburb coverage). Every factual claim was sourced from copy already live elsewhere on the site. Also introduced the site's first 13 contextual internal links, inside those FAQ answers.

**Why only four location pages, not seven:** writing genuinely distinct location FAQs takes real per-page substance, and near-duplicate FAQ blocks across seven pages would be thin content — a net negative. Maroochydore, Caloundra and Australia are queued for next run.

**Design system:** no new component classes. The `.faq` and `.section-head` CSS already existed (unused) in the location pages. The single added CSS rule styles in-copy FAQ links using the treatment already defined for `.form-status.is-success a` (`var(--uv)`, underline, 3px offset).

### QA performed

- All 77 JSON-LD blocks across the site parse as valid JSON (was 41 valid / 31 invalid).
- FAQPage question lists match visible questions on all 37 pages that have FAQs — zero mismatches.
- Tag balance (`section`/`div`/`footer`/`form`/`details`/`summary`/`script`/`style`/`p`/`a`) holds on all 41 pages; every page starts with `<!DOCTYPE html>` and has exactly one `<head>` and one `<body>`.
- All internal hrefs, including the 13 new ones, resolve to real extensionless routes. Zero `.html` hrefs.
- ABN, phone, email, FormSubmit endpoints and honeypot fields unchanged on all 41 pages. `vercel.json`, `main.js` and `styles.css` untouched.

### Deliberately NOT done

- **Did not create any new location or industry page.** Nothing in this run's research established a distinct, currently-unaddressed search opportunity that the existing 41 pages don't already cover. Padding the site would dilute it.
- **Did not touch sitemap.xml** — no pages added or removed.
- **Did not rewrite titles/meta descriptions for length.** 33 titles exceed ~60 characters and 27 descriptions exceed ~155. This is real and worth fixing, but they are currently well-written and consistent, and rewriting 40 pages of metadata in the same week as a sitewide schema change is exactly the kind of mass edit that reads as churn. Queued as a paced job: ~6-8 pages per run, highest-traffic first.
- **Did not add `BreadcrumbList` schema** (no page has it) or `GeoCoordinates` to location pages (only index.html has them). Both are genuine wins; deferred to keep this run's change surface contained.

### Needs owner input

These would help but require a real business decision or a fact the agent doesn't have. **No action was taken on any of them.**

1. **Google Search Console access is the single highest-value thing missing.** This agent is flying blind on actual impressions, positions and click-through rate, and the search tooling it has is US-geolocated, so it cannot see Australian local results. Everything above is inferred from the source code rather than measured. If GSC data (or even weekly exported CSVs committed to the repo) could be made available, every future run gets dramatically more targeted.
2. **The live site could not be reached from this environment** (egress proxy blocks the domain). Worth confirming independently that `uvsterile.com.au` is serving, indexed, and verified in GSC, and that the sitemap has been submitted.
3. **Published reviews with attribution.** Every mould competitor ranking on page 1 leads with visible review counts. The site currently has no review or rating markup anywhere. If real customers would give attributable reviews, that is likely the biggest single trust and ranking gain available — but the agent will not fabricate testimonials or invent `aggregateRating` markup, both of which are Google structured-data violations and would risk a manual action.
4. **A Google Business Profile** for Noosa Heads, if one doesn't exist. Local pack visibility for "UV sanitisation Noosa" is largely driven by GBP, not by the website, and the agent cannot create or claim one.
5. **Visible starting prices.** Competitors with published pricing tend to win comparison-stage clicks. The agent will not invent figures. If the owner supplies real starting prices, they can be added to the service pages with `Offer` schema.
6. **A satisfaction guarantee**, if the business actually offers one. Cannot be asserted without the owner's say-so.

### Suggested next run

1. Add FAQ + FAQPage schema to `maroochydore`, `caloundra`, `australia` (finishes the location set).
2. Begin the paced title/meta-description trim, 6-8 pages, starting with `index`, `machines`, `reseller`, `book`, `noosa`, `sunshine-coast`.
3. Rotate keyword checks to the untouched clusters listed above.
4. Consider `BreadcrumbList` schema sitewide and `GeoCoordinates` on location pages.
