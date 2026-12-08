# Cobblestone Shoe Repair — Performance work

## Changes in this update

- Replaced remote Unsplash image requests and malformed image URLs with the optimized WebP images already included in `assets/images/`.
- Updated CSS hero backgrounds to use local WebP assets and added a high-priority preload for the home-page hero image so the browser can discover the LCP resource earlier.
- Added intrinsic image dimensions and asynchronous decoding where missing; retained lazy loading for below-the-fold photography and map embeds.
- Corrected the favicon and social-card references to point to files that exist in the project.
- Removed the duplicated hard-coded service fallback dataset from the JavaScript bundle; the existing local JSON data files remain the source of truth.
- Debounced service search rendering, reused the Central-time formatter, avoided repeated store-status calculations, and skipped the store-data request on pages that do not display store cards/status.
- Added off-screen section rendering containment where supported, without removing content or changing the page structure.
- Kept all nine HTML pages and the existing CSS visual identity.

## Hosting limitation: cache lifetimes

This project is deployed on GitHub Pages. A static repository cannot set arbitrary HTTP `Cache-Control` response headers for its files. Cache lifetime recommendations that require custom response headers must be configured at a host/CDN that supports those headers. Adding `.htaccess` or server configuration files to this repository would not change GitHub Pages response headers, so none were added as a misleading workaround.

## Verification status

- All nine HTML pages were requested from a local HTTP server and returned HTTP 200.
- Local HTML asset references were checked; no missing local references were found.
- JavaScript syntax was checked with `node --check`.
- Image and JSON assets were checked for presence and valid formats.
- A full Lighthouse rerun and interactive browser/responsive audit could not be completed in this execution environment because headless Chromium did not finish launching. No new Lighthouse scores are claimed.
