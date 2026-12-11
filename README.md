# Highland Farm — website concept

A multi-page, front-end-only website concept for Highland Farm in Scarborough, Maine. The project uses semantic HTML, CSS and vanilla JavaScript; it does not use a framework, backend, AI service, payment flow or third-party API. Google Fonts and Google Maps are the only external website resources used by the pages; Pexels stock photographs are stored locally as optimized WebP assets.

## Run locally

Open `index.html` in a modern browser, or serve the folder with any static HTTP server. For example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Pages

- `index.html` — seasonal home page, trust strip, service navigation, growing approach, events and hours.
- `garden-center.html` — annuals, perennials, shrubs, trees, native and pollinator-friendly plants, supplies and beneficial insects.
- `farm-market.html` — June–October market season, Highland Farm fields and other Maine farms, Farmshare information.
- `landscape-design-coaching.html` — design/coaching paths, preparation guidance and four-step consultation request.
- `bulk-materials-delivery.html` — mulch, loam and compost calculator with up to three beds and quote prefill.
- `events-workshops.html` — event/workshop filters, seasonal listings, Holiday Extravaganza and gift-card information.
- `our-story.html` — since-1949 history, growing approach and verified awards.
- `faq.html` — keyboard-operable accordion with links to relevant pages.
- `visit-contact.html` — address, phone, Maine-time hours, map, local-only contact and newsletter forms, careers information.
- `404.html` — friendly not-found page.

## Data and behavior

- `data/business.js` — business address, phone, opening hours and Farm Market season.
- `data/seasons.js` — four season definitions and seasonal home-page content.
- `data/events.js` — event/workshop data. Undated entries remain undated and are not offered as downloadable calendar files.
- `data/faq.js` — FAQ content.
- `js/main.js` — navigation, Maine-time status, seasonal preview, calculator, form steps, event filtering, iCalendar generation for dated events, FAQ and subtle reveal motion.

The seasonal preview can be tested with `?date=2026-07-15` or any valid `YYYY-MM-DD` date. The date shown in preview mode is a preview date; normal season and opening status are derived with `America/New_York`.

All forms are demonstrations in the browser only. They do not send, store or subscribe information with Highland Farm. The consultation upload validates up to five JPG, PNG or WebP files, each no larger than 8 MB, and displays local previews.

## Design and accessibility

The design uses Fraunces and Nunito Sans from Google Fonts, a forest/soil/harvest palette, page-specific hero treatments, keyboard focus states, reduced-motion support, a keyboard-accessible mobile menu that closes with Escape, and responsive layouts. `css/polish.css` contains the current art direction and responsive refinements; `css/style.css` contains shared component foundations.

## The 15 source-brief problems addressed

1. Replaced the raw website-address treatment with a Highland Farm text identity in the header and footer.
2. Removed stray menu/social text and retained labelled navigation and social links.
3. Replaced the dead About destination with a working Our Story page link.
4. Added unique page titles and meta descriptions, including Our Story, FAQ and Visit & Contact.
5. Centralized opening hours and Farm Market months in `data/business.js`; displayed open-now and market-season states in Maine time.
6. Moved seasonal event data into `data/events.js`; dates without a confirmed year are not presented as dated calendar entries.
7. Added relevant internal links from FAQ answers to the pages they describe.
8. Added a contact form, map embed and encoded directions URL.
9. Standardized telephone links as `tel:+12078832861`.
10. Replaced empty photographic placeholders with genuine Pexels photographs, using descriptive alt text, responsive object-fit cropping and lazy loading for below-the-fold images. Stock photos are illustrative and are not represented as photographs of Highland Farm itself.
11. Presented the two verified award names as text rather than reusing a generic award badge.
12. Kept Garden Center content on the Highland Farm site.
13. Kept gift-card and workshop information within the Highland Farm site rather than linking to a separate shop.
14. Rewrote and normalized copy for natural American English and consistent formatting.
15. Updated social links to HTTPS and created a new local share-card asset.

## Current verification status

Source-level checks have been run for JavaScript syntax, page count, one H1 per page, unique title/description metadata, local link targets, shared footer attribution, and the minimum 12px authored font-size floor. These checks do not replace browser testing or a W3C validation run.

Genuine Pexels photographs are stored in `assets/images/` as optimized WebP files, and all HTML pages reference these local assets. Photographer names and original Pexels photo-page URLs are listed in `CREDITS.md`. The evidence directories remain empty rather than containing fabricated screenshots, Lighthouse results, validator captures or a screen recording. A live deployment is required before canonical URLs, sitemap and robots directives can be finalized against the production domain.
