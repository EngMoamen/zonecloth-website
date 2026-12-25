# ZoneCloth website: notes for Claude

This is the public website for ZoneCloth.com.

**This repository is public.** Never put internal details in its files, branches or commit messages. The full working rules (wording, claims, brand and care text) are kept in the ZoneCloth project files at `marketing/website/site-rules.md`. Read them before changing anything customers read. If you can't open them, ask the owner first.

## How the site is built
- Plain static site: `index.html`, the blog pages and `assets/css/style.css`. No build step, no framework, no tracking.
- Hosted on GitHub Pages from `main`. A push to `main` updates the live site in about a minute.
- Never delete the `CNAME` file or the verification tags in `index.html`.
- Asset links carry a version (`?v=6`). When an image, an icon or the CSS changes, raise the number everywhere.
- A new article needs its page, a card on `blog/index.html`, an item in `feed.xml` with its pin picture, and a line in `sitemap.xml`.

## Working rules
- Use US spelling and plain words. Use only approved wording and our own pictures.
- Check every page at 390 px wide with no sideways scroll.
- Show the owner a screenshot and get a yes before publishing a change customers will read.
- Add a short, neutral line to `CHANGELOG.md` for each change. Put details in the project files.
