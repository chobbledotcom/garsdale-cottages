---
permalink: false
layout: null
eleventyExcludeFromCollections: true
---

# CLAUDE.md

This is the Garsdale Cottages website - a static site for three holiday
cottages in Garsdale, in the Yorkshire Dales. Content lives in markdown
(`properties/`, `pages/`, `guide-pages/`, `locations/`) and is built with
Eleventy via the Chobble Template (see README.md).

## Writing or editing site copy

**Read `AGENTS.md` before touching any page copy.** It contains the site's
voice and tone guide, and - more importantly - the SEO hard rules: a rewrite
must never reduce a page's keyword coverage or word count, and headings,
meta fields, link text and first paragraphs keep their keywords no matter
what the voice would prefer. Those rules override everything else in the
guide.

## SEO playbook for 2027 (added 2026-12-30)

From Kevin's "Local SEO strategy for 2027" report, adapted for three holiday
cottages. AGENTS.md still wins on copy; this covers everything else.

**What is already right on this site (keep it that way)**
- robots.txt lets every crawler in, including the AI search bots
  (OAI-SearchBot, PerplexityBot, Claude-SearchBot). Never block search bots.
  If the site ever moves behind Cloudflare, use "Disallow AI Training", never
  "Block", which also blocks Google and Bing.
- Unknown addresses return a real 404, not a redirect to the homepage. When a
  page moves, redirect it to its closest real match (see redirect_from in
  pages/places.md), never to the homepage.
- Schema lives in _includes/head-schema.html: Organization, WebSite, WebPage,
  VacationRental on cottage pages, a place type on place pages. There is no
  star markup for our own reviews (Google treats that as self-serving) and no
  FAQPage. FAQ rich results ended in May 2026 and schema gives no measured
  lift in AI answers, so don't add FAQPage or AggregateRating.
- Reviews: every review with written comments is published, low scores
  included, with name, rating, date and a link to the original. The policy is
  at /how-we-show-guest-reviews/ (UK consumer law expects one). Keep the page
  accurate if the import scripts change.

**Rules for new work**
- One main search per page; check which page owns it first (the dog friendly
  cottages page owns "dog friendly cottages", /dog-friendly-walks-.../ owns
  dog walks, /things-to-do/ owns the general term, and so on).
- Facts only from the owners, the live site or a checked source. Every
  AI-drafted fact, title, meta description and alt text is checked at source
  before saving (Google's own guidance).
- Titles: aim for 50-60 characters, warn above 60, never fail a page on
  length alone. Google sets no word count; completeness beats padding, but
  AGENTS.md's no-shrinking rule still applies.
- Freshness means facts that are true now (prices, dates, review counts,
  timetables). Never change a date or year without changing the content.
  Seasonal pages: one per occasion, updated in place each year (Christmas
  and New Year, Easter, winter). Easter 2027 is 26-29 March.
- Visible text is what every engine reads: put prices, rules and answers in
  plain text, not only in widgets or images.

**Google updates**
- November 2026 core update 10-24 Nov; December core update 2-18 Dec (spam
  update 8-9 Dec inside it). Treat 10 Nov-18 Dec 2026 as one event.
- January 2027 core update pre-announced 16 Dec, about freshness on longer,
  more complex questions. Under the CMA notice rules the earliest UK rollout
  is about 11 January 2027.
- Judge changes year on year, a week after an update is marked complete on
  the Search Status Dashboard, and annotate every batch of edits in Search
  Console. Compare 4-10 January 2027 with the same weekdays in 2026.

**Outside the repo**
- Business Profiles, Apple Business, Bing, analytics and prices need the
  owners. The list is in OWNER-TODO.md.

## Work log

- 2026-12-30: Added the 2027 playbook above, /how-we-show-guest-reviews/
  (review policy) and /easter-cottage-breaks/ (Easter 2027 and the May bank
  holidays), linked from the footer, home page, leave-a-review pages,
  Christmas page and dog walks page. Audit found robots.txt, 404s, og:image
  and schema already sound. Owner tasks recorded in OWNER-TODO.md.
- 2026-12-30 (later): External jobs done from Kevin's Google/Microsoft logins.
  Search Console: annotations added for 19 Nov, 4 Dec and 30 Dec edit
  batches. Bing Webmaster Tools: site added and verified by the
  msvalidate.01 meta tag in _includes/head-scripts.html (don't remove it);
  Bing already had the sitemap (221 URLs). Old 404 addresses from Search
  Console now redirect via redirect_from (Green Dragon, Voujon, two
  before-you-leave guide pages, old Roger Pot team page); the /wordsworth/
  leftovers have no real match and stay 404. GoatCounter now also counts
  clicks out to Booking.com/Airbnb ("booking-site-click", review links
  excluded). The Old Cart House Business Profile (the only cottage profile
  in Kevin's account): new description, website link tagged
  utm_campaign=gbp, Facebook added; parking attributes were already set and
  the category has no pets attribute. Roger Pot and Farrier's Cottage
  profiles and Apple Business still need their owners (OWNER-TODO.md).
