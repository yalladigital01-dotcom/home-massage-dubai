# Aura Bliss Spa — Home Massage in Dubai

Static SEO website (plain HTML/CSS, no build step). General home massage service for men and women in Dubai, with choice of male or female therapist.

- WhatsApp: +971545001576 (https://wa.me/971545001576)
- Booking form: https://forms.gle/Eru4A7gUZe2GW7ep6
- Placeholder production URL: https://home-massage-dubai.vercel.app/ (update canonicals, sitemap.xml and robots.txt when a custom domain is connected)

## How to edit

- **Prices:** No fixed prices are published on purpose. The prices page (`prices/index.html`) tells visitors to confirm today's price on WhatsApp. To publish fixed prices later, edit the table in that file and the related FAQ answers.
- **WhatsApp number:** Search and replace `971545001576` and `+971 54 500 1576` across all HTML files.
- **Domain:** Search and replace `https://home-massage-dubai.vercel.app` with the final domain in all HTML files, `sitemap.xml` and `robots.txt`.
- **Copy/design:** Each page is `folder/index.html`; shared styles are in `styles.css`. Header, hero badges and footer are repeated in each file, so edit them in every page (or regenerate).

## Page / keyword map

| URL | Target |
|---|---|
| / | Home Massage Dubai |
| /male-therapist-massage-dubai/ | Male Therapist Massage Dubai |
| /lymphatic-drainage-massage-dubai/ | Lymphatic Drainage Massage Dubai |
| /massage-jlt/ | Massage JLT Dubai |
| /massage-dubai-marina/ | Massage Dubai Marina |
| /massage-business-bay/ | Massage Business Bay Dubai |
| /spa-marina-dubai/ | Spa Marina Dubai |
| /massage-jbr/ | Massage JBR Dubai |
| /massage-al-barsha/ | Massage Al Barsha Dubai |
| /ladies-massage-dubai/ | Ladies Massage Dubai |
| /pregnancy-massage-dubai/ | Pregnancy Massage Dubai |
| /prices/ | Massage Prices Dubai |
| /book/ | Book Home Massage Dubai |
| /faq/ | Home Massage Dubai FAQ |

## Deploy

Push this folder to GitHub and import it in Vercel (framework preset: Other / static). `vercel.json` sets clean URLs, trailing slashes and security headers.

## Ultra-luxury redesign (22 Dec 2026)
- Design: cream/sage/gold kept, elevated — Cormorant Garamond display + Jost body, photographic heroes on all 14 pages (photos reused from owner's luxury-massage-dubai.vercel.app/images/), glass sticky header, Christmas 30% offer bar (until 31 Dec 2026), functional 4-step WhatsApp booking widget (home + book page), 8 service photo cards, gallery, areas chips, trust bar, reveal-on-scroll (reduced-motion safe), sticky WhatsApp float, luxury 404.html, favicon.svg.
- WhatsApp everywhere: +971545001576. Booking form linked sitewide.
- Content length: homepage ~1,600 words; area/service pages ~1,000–1,150; prices/book/faq ~960–1,010.
- Semantic/intent SEO: each page mapped to one primary keyword + intent (transactional booking for home/area/service; informational+transactional for lymphatic/pregnancy/prices/faq), synonyms in H2s (massage at home in Dubai, in-home massage service Dubai), entities woven in (deep tissue, Swedish, aromatherapy, hot stone, lymphatic drainage, draping, consent, hygiene, circulation, landmarks per area, WhatsApp, home/hotel/centre, 60/90/120 min, 24/7), subtopic coverage (benefits, who it's for, what to expect, preparation, safety, aftercare, pricing factors, coverage, PAA-style FAQs), topical-cluster internal links with descriptive anchors.
- On-page SEO per page: unique keyword-first title (≤53 chars), 147–154 char meta description with CTA, canonical, robots (index,follow,max-image-preview:large), hreflang en-ae + x-default, Open Graph + Twitter large image (page hero), geo AE-DU/Dubai, theme-color, favicon + apple-touch-icon, semantic HTML5, single H1, keyword in first paragraph/alts/anchors, visible breadcrumbs + BreadcrumbList, HealthAndBeautyBusiness schema (24/7 hours, areaServed, no fake rating/address), Service schema (inner pages), FAQPage schema matching visible FAQs, WebSite schema (home). Image alt/width/height/lazy + hero fetchpriority/preload. sitemap.xml (14 URLs, lastmod, image entries), robots.txt, vercel.json (cleanUrls, trailingSlash, cache + security headers).
- No invented prices/reviews/licence claims. To add prices: edit prices/index.html table + homepage/prices copy. To change number/domain: search-replace 971545001576 / home-massage-dubai.vercel.app.
