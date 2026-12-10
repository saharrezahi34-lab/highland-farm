# Project Status

The Highland Farm multi-page website source has been updated with genuine Pexels photography hosted directly on the Pexels image CDN.

## Website Updates

- The Home page includes a photographic hero, a greenhouse photograph, and five distinct photographic service cards.
- Garden Center, Farm Market, Landscape Design, Bulk Materials, Events, Our Story, FAQ, and Visit & Contact each include a photographic hero.
- Images include descriptive alt text.
- Hero images load eagerly, while below-the-fold images use lazy loading.
- Responsive image cropping is controlled with `object-fit: cover` and mobile-specific dimensions.

## Photography Credits

Photographer credits and original Pexels photo-page URLs are documented in `CREDITS.md`.

The image URLs were checked through web image retrieval. However, the local build environment could not resolve `images.pexels.com` because of a DNS lookup failure. Image loading must therefore be verified in a normal browser after deployment.

## Submission Checklist

- [x] Website source updated.
- [x] Pexels photography added.
- [x] Photographer credits documented.
- [x] Before/After screenshots completed.
- [x] Screen recording completed.
- [x] README.md prepared.
- [x] CREDITS.md prepared.
- [x] robots.txt checked.
- [x] sitemap.xml created (page URLs still need the confirmed live website address).
- [ ] GitHub deployment and live website verification.
- [ ] Lighthouse Desktop report.
- [ ] Lighthouse Mobile report.
- [ ] W3C HTML validation evidence.
- [ ] Final ZIP package.

## Important Notes

No Lighthouse scores or W3C validation results are claimed until the tests have actually been performed.

The website uses HTML, CSS, and vanilla JavaScript. Forms that require a server or backend must not be described as fully operational backend services.