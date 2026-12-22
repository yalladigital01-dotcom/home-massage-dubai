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
