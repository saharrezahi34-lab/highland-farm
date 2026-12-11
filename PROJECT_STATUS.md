# Project status

The site uses 15 genuine Pexels photographs stored locally in `assets/images/` as optimized WebP files. The oversized source AVIF files have been replaced with resized WebP versions; every delivered photograph is at or below 200 KiB. All image references in the Home page and eight content pages point to the local assets using relative paths. Image elements include descriptive alt text and intrinsic width/height attributes; hero images load eagerly and below-the-fold images load lazily. CSS continues to control responsive cropping with `object-fit: cover`.

Photographer credits and original Pexels photo-page URLs are recorded in `CREDITS.md`. HTML structural checks and JavaScript syntax checks should be rerun after deployment. Lighthouse and the W3C Nu HTML Checker must be run against the updated live site; no new browser scores or validator results are claimed in this package.
