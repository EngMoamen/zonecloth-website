# ZoneCloth website — rules for Claude

This is the public website for **ZoneCloth.com**, a brand of AFB AllTerra LLC. The owner is Moamen (Product Owner). He updates the site by asking Claude Code in plain words, often from his phone.

## The product
- A set of **10 color-coded Swedish dishcloths + 10 hanging cords**, in a kraft paper box. Kitchen only.
- Selling on **Amazon US** (launch planned early 2027). Until the listing is live, the site says **"Coming soon to Amazon"**. When Moamen gives the Amazon link, replace those with a "Buy on Amazon" button.
- Material: 80% viscose, 20% cotton. Made in China.
- Guiding principle: **benefit people first**. Keep the site honest, simple and useful.

## The 10 zones (name, color, use) — artwork v14.0
| # | Zone | Color | Use |
|---|------|-------|-----|
| 01 | Dish | #2C4C63 | Plates, pots, cups and drinking glasses |
| 02 | Counter | #3E5236 | Countertops and kitchen island |
| 03 | Glass | #4A4642 | Kitchen windows, glass and stainless steel |
| 04 | Mess | #9C4527 | Spills and sticky messes |
| 05 | Appliance | #4B2E43 | Fridge, microwave and dishwasher fronts |
| 06 | Prep | #7E4F12 | Cutting boards and raw meat, fish and eggs |
| 07 | Floor | #403078 | Kitchen floor spills |
| 08 | Stove | #8060A8 | Stovetop, oven and grease |
| 09 | Table | #706850 | Dining table, chairs and high chair |
| 10 | Sink | #1D6E68 | Kitchen sink, taps and drain |

Safety rule (approved wording): **"Keep clean and dirty apart: the Floor, Sink and Prep cloths stay away from your dishes and glasses."**

## Wording rules (important)
- Customer-facing text comes from the approved **"ZoneCloth - Band and Listing Copy"** Google Doc. Don't invent new product claims. If new wording is needed, show it to Moamen and wait for his OK.
- **Never claim:** antibacterial, kills germs or bacteria, odor-free, eco-friendly, green, sustainable, compostable, biodegradable, plastic-free, FSC, "replaces X paper towel rolls", "hides stains", or that it was made in Sweden ("Swedish" is only the category name).
- **Not yet proven (wait for Sample 2 test results):** "softens in seconds", absorbs X times its weight, size after washing, colors stay clear / bleach-safe, no streaks, clean white side. Don't add these until Moamen confirms the test passed.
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
- Zone cards: `assets/img/zones/01-dish.svg` … `10-sink.svg` (from artwork v14.0, white border cropped).
- Mobile first: always check the page at phone width (390 px) with no sideways scroll.

## How the site is built
- Asset links in `index.html` carry a version (`?v=2`). When you change an image, icon or the CSS, raise that number everywhere so visitors don't see a cached old copy.
- Plain static site: `index.html` + `assets/css/style.css`. No build step, no framework, no tracking, no forms.
- Hosted free on **GitHub Pages** from the `main` branch. A push to `main` updates the live site in about a minute.
- Live at **https://zonecloth.com**. Domain registered at GoDaddy: four A records for @ (185.199.108–111.153) and www CNAME to engmoamen.github.io. The `CNAME` file in the repo root holds the domain — never delete it.

## Working with Moamen
- Explain changes in short, plain English. Ask one question at a time.
- Show the change (a screenshot) before publishing to `main` when it changes what customers read.
- Keep a short entry in `CHANGELOG.md` for each change.
