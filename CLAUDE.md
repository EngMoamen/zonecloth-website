# ZoneCloth website — rules for Claude

This is the public website for **ZoneCloth.com**, a brand of AFB AllTerra LLC. The owner is Moamen (Product Owner). He updates the site by asking Claude Code in plain words, often from his phone.

## The product
- A set of **10 color-coded Swedish dishcloths, each with a sewn-on hanging loop** (no loose cords since 10 Dec 2026), in a kraft paper box. Kitchen only. Small clear stick-on hooks may be added later — don't mention hooks until Moamen confirms.
- Selling on **Amazon US** (launch planned early 2027). Until the listing is live, the site says **"Coming soon to Amazon"**. When Moamen gives the Amazon link, replace those with a "Buy on Amazon" button.
- Material: 80% viscose, 20% cotton. Made in China.
- Guiding principle: **benefit people first**. Keep the site honest, simple and useful.

## The 10 zones (name, color, use) — artwork v14.5 (approved 22 Dec 2026; same colours as v14.4)
| # | Zone | Color | Use |
|---|------|-------|-----|
| 01 | Dish | #2F6FD6 | Plates, pots, cups and drinking glasses |
| 02 | Counter | #A33574 | Countertops and kitchen island |
| 03 | Glass | #C2501A | Kitchen windows, glass and stainless steel |
| 04 | Mess | #8E0E25 | Spills and sticky messes |
| 05 | Appliance | #2F5E10 | Fridge, microwave and dishwasher fronts |
| 06 | Prep | #552288 | Cutting boards and raw meat, fish and eggs |
| 07 | Floor | #2E3135 | Kitchen floor spills |
| 08 | Stove | #5A321A | Stovetop, oven and grease |
| 09 | Table | #86680A | Dining table, chairs and high chair |
| 10 | Sink | #0A5C53 | Kitchen sink, taps and drain |

Safety rule (approved wording): **"Keep clean and dirty apart: the Floor, Sink and Prep cloths stay away from your dishes and glasses."**

## Wording rules (important)
- Customer-facing text comes from the approved **"ZoneCloth - Band and Listing Copy"** Google Doc. Don't invent new product claims. If new wording is needed, show it to Moamen and wait for his OK.
- **Never claim:** antibacterial, kills germs or bacteria, odor-free, eco-friendly, green, sustainable, compostable, biodegradable, plastic-free, FSC, "replaces X paper towel rolls", "hides stains", or that it was made in Sweden ("Swedish" is only the category name).
- **Approved and on the site:** size "about 6.5 x 7.3 in (16.5 x 18.6 cm) after the first wash" (17 Dec 2026); materials line "Reusable cloth made from 80% viscose and 20% cotton, printed with water-based inks. Rinse it, hang it, and use it again." (21 Dec); the care system (Rinse, Wash on your zone's schedule, Tough stain with the full bleach warnings, wash schedule by zone; 23 Dec). Never shorten the bleach warnings.
- **Not yet proven / not approved:** "softens in seconds", absorbs X times its weight, weight in grams, wash counts, "very durable", "sanitizes", stain removal, no streaks, clean white side, hooks wording, any eco claim. Don't add these until Moamen approves.
- **Keep off the site:** price and launch date (both can still change). Use US spelling ("color").
- Never put private business details on the site: costs, prices paid, supplier names, Alibaba, order numbers, addresses of people.
- No photos copied from suppliers or other brands. Use only ZoneCloth's own artwork and photos.

## Social media
- Same handle everywhere: **zonecloth_official** (Pinterest doesn't allow dots). Use it for any new platform.
- Instagram: https://www.instagram.com/zonecloth_official/ (business account, category Household supplies)
- Pinterest: https://www.pinterest.com/zonecloth_official/ (zonecloth.com claimed via the `p:domain_verify` meta tag in `index.html`)
- Never show personal phone, email or address on any profile.

## Brand look
- Fonts: Outfit (Google Fonts). Colors in `assets/css/style.css` `:root`: ink #2A2420, cream #FAF6EF, kraft #D8BC93, brand blue #2C4C63.
- Logo: `assets/img/logo.svg` (dark) and `logo-white.svg`. Icon: `favicon.svg`. Approved 9 Dec 2026 ("A+"): the loop on the "o" sits on the LEFT, never the right.
- Zone cards: `assets/img/zones/01-dish.svg` … `10-sink.svg` (from artwork v14.5, white border cropped: viewBox "5 5 160 180", c2pa metadata removed).
- Share picture: `assets/img/share.png` (1200×630, logo + the 10 cards), linked by `og:image`. Rebuild it when the cards change.
- Mobile first: always check the page at phone width (390 px) with no sideways scroll.

## How the site is built
- Asset links in `index.html` carry a version (now `?v=6`). When you change an image, icon or the CSS, raise that number everywhere so visitors don't see a cached old copy.
- Plain static site: `index.html` + the blog pages + `assets/css/style.css`. No build step, no framework, no tracking, no forms.
- Hosted free on **GitHub Pages** from the `main` branch. A push to `main` updates the live site in about a minute.
- Live at **https://zonecloth.com**. Domain registered at GoDaddy: four A records for @ (185.199.108–111.153) and www CNAME to engmoamen.github.io. The `CNAME` file in the repo root holds the domain — never delete it.

## Blog
- Pages: `blog/index.html` and `blog/<slug>/index.html`. Also `feed.xml` (RSS), `sitemap.xml`, `robots.txt` and the free chart `blog/kitchen-cloth-chart.pdf`.
- The article text and the generator live in the project folder `marketing/blog/` (`articles.py`, `build_blog.py`, `shots.js`). The pages here are plain HTML, so small fixes can be made by hand, but make the same change in `articles.py`.
- New article: add the page, a card on `blog/index.html`, an item in `feed.xml` with its 1000x1500 pin picture (Pinterest reads it), and a line in `sitemap.xml`.
- The wording rules above apply to articles too. Back health and food safety advice with a linked source (USDA, CDC, a university), and never suggest our cloth sanitizes. Put helping the reader first, and mention ZoneCloth briefly.

## Working with Moamen
- Explain changes in short, plain English. Ask one question at a time.
- Show the change (a screenshot) before publishing to `main` when it changes what customers read.
- Keep a short entry in `CHANGELOG.md` for each change.
