# Source QA Record

Date: 2026-12-09

## Checks Completed in the Available Environment

- JavaScript syntax: `node --check` passed for `main.js` and all four data files.
- Page inventory: all 9 required content pages plus `404.html` are present.
- HTML structure: each page has one H1, one shared site header, and one shared site footer.
- SEO metadata: all ten page titles are unique and no longer than 60 characters; all ten meta descriptions are unique and between 140 and 160 characters.
- Internal navigation: local file targets resolve; no `href="#"` links were found.
- Footer: the exact required concept attribution appears on every page.
- Placeholder scan: no visible `[Confirm with client]`, email, family-story, budget-range, photo-slot, or review-placeholder strings remain in the public HTML.
- Photography: 15 image elements are embedded across the Home and eight relevant content pages; all have non-empty descriptive alt text. There are 15 distinct direct Pexels CDN image URLs. Hero images use eager loading; service-card and philosophy images use lazy loading. All photos use responsive CSS sizing and `object-fit: cover`.
- Image source verification: each selected image URL was retrieved through web image inspection and the matching photograph was returned. Photographer names and original Pexels photo-page URLs are recorded in `CREDITS.md`.
- Type scale: authored CSS contains no `font-size` declarations below 12px.
- Calculator arithmetic: a 10 ft × 10 ft rectangle at 3 inches deep computes to approximately 0.93 yd³ and rounds upward to 1.0 yd³.

## Not Verified / Not Supplied as Evidence

- Real browser rendering and interactions at desktop, tablet, and mobile widths have not been independently verified in the available local environment.
- The build container cannot resolve `images.pexels.com` because of a DNS lookup failure. The CDN images were individually sourced and inspected through web image retrieval, but their rendering on the deployed website still needs browser verification.
- No W3C validator result is claimed. HTML validation evidence is still required.
- No Lighthouse scores or screenshots are claimed. Lighthouse must be run against the deployed website on desktop and mobile.
- Before/After screenshots and the screen recording have been completed and prepared for submission. Their contents have not been independently inspected in this environment.
- Photographs are intentionally embedded as direct Pexels CDN URLs, following the user's instruction to use online image URLs instead of local downloads. They are not stored as local WebP assets.
- No canonical URL, final sitemap host, or production robots host is claimed because the final deployment URL has not yet been confirmed.
- Undated Holiday Extravaganza and Winter Workshop entries do not expose Add to Calendar controls because the brief does not provide a confirmed event year or date, and valid ICS events must not be fabricated.

## Final Packaging

- Final submission ZIP: pending final packaging and verification.
- GitHub deployment and live website verification: pending.
- Lighthouse Desktop and Mobile evidence: pending.
- W3C HTML validation evidence: pending.

## Summary

The source-level checks listed above have been recorded. Remaining work includes live website verification, Lighthouse testing, W3C validation, and final packaging for submission.