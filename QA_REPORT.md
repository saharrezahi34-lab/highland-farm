# Source QA record

Date: 2026-12-09

## Checks completed in the available environment

- JavaScript syntax: `node --check` passed for `main.js` and all four data files.
- Page inventory: all 9 required content pages plus `404.html` are present.
- HTML structure: each page has one H1, one shared site header and one shared site footer.
- SEO metadata: all ten page titles are unique and no longer than 60 characters; all ten meta descriptions are unique and between 140 and 160 characters.
- Internal navigation: local file targets resolve; no `href="#"` links were found.
- Footer: the exact required concept attribution appears on every page.
- Placeholder scan: no visible `[Confirm with client]`, email, family-story, budget-range, photo-slot or review-placeholder strings remain in the public HTML.
- Photography: 15 image elements are embedded across the Home and eight relevant content pages; all have non-empty descriptive alt text. All 15 photographs are stored locally as optimized WebP files in `assets/images/`; HTML image sources use relative local paths. Hero images use eager loading; below-the-fold images use lazy loading. Intrinsic width and height attributes are provided, and CSS retains responsive `object-fit: cover` cropping.
- Image optimization: source AVIF photographs were resized and converted to WebP; each delivered photograph is at or below 200 KiB.
- Image source verification: each selected image URL was retrieved through web image inspection and the matching real photograph was returned. Photographer names and original Pexels photo-page URLs are recorded in `CREDITS.md`.
- Type scale: authored CSS contains no `font-size` declarations below 12px.
- Calculator arithmetic: a 10 ft × 10 ft rectangle at 3 inches deep computes to approximately 0.93 yd³ and rounds upward to 1.0 yd³.
- ZIP archive integrity: checked after packaging.

## Not verified / not supplied as evidence

- Real browser rendering and interactions at desktop/tablet/mobile widths could not be completed because local browser navigation is blocked in this environment.
- Rendered pages have not been screenshot-verified in a browser after the local WebP image conversion.
- No W3C validator result is claimed.
- No Lighthouse scores or screenshots are claimed. Lighthouse must be run against the deployed URL on desktop and mobile.
- No before/after screenshots or screen recording are claimed.
- Photographs are stored locally as optimized WebP assets; original Pexels photo-page URLs and photographer credits remain documented in `CREDITS.md`.
- No canonical URL, final sitemap host or production robots host is claimed because the site has not been deployed to its final domain.
- Undated Holiday Extravaganza and Winter Workshop entries do not expose Add to Calendar controls because the brief does not provide a confirmed event year/date and valid ICS events must not be fabricated.
