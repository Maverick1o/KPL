# Kirkland Product Lab Website

Static marketing site for Kevin Kirkland's one-on-one AI build coaching (app building, website building, student coaching). No framework, no bundler.

- Repo: `Maverick1o/KPL` (GitHub), branch `main`
- Live: https://maverick1o.github.io/KPL/ (GitHub Pages)
- Full details (pages, analytics, forms, visual direction): see `README.md`

## How the pages are built

Page content lives in `site-content.mjs` (`renderSite(page)`), not in the HTML files. `build-pages.mjs` renders it into each page's `<div id="site">…</div>` so crawlers see the content without JavaScript.

- Change page content or markup in `site-content.mjs`, then run `node build-pages.mjs`.
- Don't hand-edit anything inside `<div id="site">` in the `.html` files: the next build overwrites it. The `<head>` of each HTML file (meta tags, analytics, pixel) is edited directly.
- A new page needs an entry in `build-pages.mjs`'s `pages` map, in `sharePagePaths` in `site-content.mjs`, and in `sitemap.xml`.
- Styles: `styles.css`. Client behavior (consent banner, forms, events): `site.js`.

## Preview

`.claude/launch.json` serves the folder on http://localhost:4187 (`python3 -m http.server`).

## Things to keep stable

- Page URLs: hyphenated, with canonical URLs, unique titles and descriptions, and structured data. Don't rename them.
- Tracking: GA4 `G-Y8Q414E2YG` and Meta Pixel `1450840233862221` load on every page; the privacy page offers the opt-out. Never send form contents (names, emails, phones, messages) to analytics.
- Booking goes through Cal.com (`cal.com/kirklandproductlab/intro-call`); contact and gift forms go through FormSubmit.
- Prices and offer terms on `pricing.html` need Kevin's confirmation before they change.

## Visual direction

Cream, black, olive, ochre, red-orange and slate blue. Fonts: Manrope (body), Space Grotesk (headings), DM Mono (labels), Georgia italic (hero accent). The KPL logo tile stays black.
