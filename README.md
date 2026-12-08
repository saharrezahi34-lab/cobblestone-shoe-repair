
# Cobblestone Shoe Repair — Website Concept Redesign

A responsive, multi-page website concept for Cobblestone Shoe Repair in the St. Louis area. Built with semantic HTML, CSS and vanilla JavaScript.

The project is front-end only. It does not process payments, transmit repair requests, or connect to a backend.

## Pages

- Home (`index.html`)
- Services (`services.html`)
- Repair Request (`repair-request.html`)
- Products (`products.html`)
- Locations (`locations.html`)
- About (`about.html`)
- Shoe Care Guide (`shoe-care-guide.html`)
- FAQ (`faq.html`)
- Custom 404 (`404.html`)

## Run locally

Open the project folder in VS Code and run a local static server from this directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Serving over HTTP allows the browser to load the JSON data files.

## Technology

- HTML5, CSS3 and vanilla JavaScript
- JSON data files for services, products, stores and FAQs
- Browser Geolocation API
- `Intl.DateTimeFormat` using `America/Chicago` for store-hour status
- Google Fonts and Google Maps embeds

## Audit corrections

1. **Agency credit:** page footers use the following credit:

   `Concept design prepared by Pooya Ai Agency. Not the official Cobblestone Shoe Repair website.`

2. **Before/after images:** fabricated comparison artwork has been removed. The interactive slider uses clearly labelled Before and After placeholders instead of presenting unverified customer results.

3. **Photography:** photo assets still require a final audit. At least one page, `shoe-care-guide.html`, contains a remote Unsplash image. All pages must be checked before claiming that every image has been downloaded and optimized locally. Approved images should be saved as WebP files under 200 KB, with their source details recorded in `CREDITS.md`.

4. **Sitemap and robots:** the sitemap and robots files use the GitHub Pages base URL:

   `https://saharrezahi34-lab.github.io/Cobblestone/`

5. **Store finder:** the location button requests browser permission, calculates approximate straight-line distances and sorts the four store cards. Store coordinates are approximate and should be checked against the exact storefront entrances before public launch.

6. **Favicon and social image:** local SVG favicon, ICO fallback and PNG social card are included.

7. **Products:** the project README records 26 products in `assets/js/products.json` and on the Products page.

8. **Accessibility and performance:** text contrast and image usage have been addressed as part of the audit. Final Lighthouse results must be measured on the deployed website; no score is claimed here.

## Data accuracy notes

- Store addresses, published phone numbers and opening hours follow the supplied project brief.
- Sundays and Mondays are treated as closed where hours are supplied.
- Phone numbers and opening hours for Ladue and Town & Country require confirmation.
- The 1938 founding date requires client confirmation because the source material contains conflicting historical accounts.
- Prices, turnaround times, warranties and payment methods are not invented.
- The repair request form is a browser-only demonstration. It displays a summary and success state; it does not send customer data.

## Submission checklist

- [x] Before and after website screenshots captured.
- [x] Screen recording captured.
- [ ] Check all page images and replace unapproved remote images with optimized local WebP files under 200 KB.
- [ ] Add exact image source-page URLs, creator names and licence details to `CREDITS.md`.
- [ ] Verify the four store map pins against Google Maps, especially Chesterfield, Ladue and Town & Country.
- [ ] Run Lighthouse on the deployed Home page in Mobile and Desktop modes. Target: 90+ in all four categories.
- [ ] Validate the deployed Home page with the W3C validator.
- [ ] Create and check the final ZIP package.
- [ ] Confirm that the GitHub repository, live website and ZIP contain the same final version.

## Photography

Photographs are illustrative editorial images and must not be presented as verified customer repair results. Before final submission, check every page for remote image links and replace images with approved, locally stored WebP files where required.

See `CREDITS.md` for image sources and licensing information. Do not list an image as locally stored or licence-verified until it has actually been checked.
