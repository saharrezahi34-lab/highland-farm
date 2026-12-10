# Highland Farm — Website Concept

A modern, responsive, multi-page website concept for Highland Farm, a family-owned garden center and farm market in Scarborough, Maine.

The project is built with semantic HTML5, CSS3, and vanilla JavaScript. It is a front-end-only implementation and does not use a JavaScript framework, backend, payment system, AI service, or third-party API.

External resources include Google Fonts, Google Maps, and illustrative stock photographs hosted by Pexels.

---

## 1. Project Pages

The website includes the following pages:

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Seasonal homepage, services, highlights, events, and opening information. |
| Garden Center | `garden-center.html` | Annuals, perennials, shrubs, trees, native plants, gardening supplies, and growing practices. |
| Farm Market | `farm-market.html` | Seasonal market information, Maine-grown produce, and Farmshare details. |
| Landscape Design & Coaching | `landscape-design-coaching.html` | Landscape design services, coaching information, and consultation request form. |
| Bulk Materials & Delivery | `bulk-materials-delivery.html` | Mulch, loam, compost, and interactive cubic-yard calculator. |
| Events & Workshops | `events-workshops.html` | Event listings, workshop filters, seasonal information, and gift-card details. |
| Our Story | `our-story.html` | Highland Farm history, growing philosophy, and verified awards. |
| FAQ | `faq.html` | Frequently asked questions with an accessible accordion. |
| Visit & Contact | `visit-contact.html` | Address, telephone, hours, map, contact form, newsletter form, and careers information. |
| 404 | `404.html` | Custom page-not-found experience. |

---

## 2. Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Google Maps embed
- Pexels stock photography
- iCalendar file generation for dated events

No frameworks or build tools are required.

---

## 3. Project Structure

```text
Highland-Farm/
│
├── index.html
├── garden-center.html
├── farm-market.html
├── landscape-design-coaching.html
├── bulk-materials-delivery.html
├── events-workshops.html
├── our-story.html
├── faq.html
├── visit-contact.html
├── 404.html
│
├── css/
│   ├── style.css
│   └── polish.css
│
├── js/
│   └── main.js
│
├── data/
│   ├── business.js
│   ├── seasons.js
│   ├── events.js
│   └── faq.js
│
├── assets/
│   └── images/
│
├── screenshots/
├── recording/
│
├── README.md
├── CREDITS.md
├── robots.txt
└── sitemap.xml
```

*The structure above describes the intended project organization. Optional files and folders should only be included when they actually exist in the delivered project.*

---

## 4. Run Locally

No installation or dependency setup is required.

### Option 1: Open Directly

Open `index.html` in a modern web browser.

### Option 2: Use a Local HTTP Server

Open a terminal in the project directory and run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

---

## 5. Main Features

### Seasonal Homepage

- Four seasonal content variations.
- Seasonal preview using a URL date parameter.
- Maine-local-time seasonal and opening status.
- Responsive homepage sections.

Example preview URL:

```text
?date=2026-07-15
```

The preview date is used for seasonal content testing. Normal opening status and seasonal behavior use the `America/New_York` time zone.

### Garden Center

- Annuals and perennials.
- Shrubs and trees.
- Native and pollinator-friendly plants.
- Gardening supplies.
- Beneficial-insect growing approach.

### Farm Market

- June–October seasonal market information.
- Highland Farm fields and other Maine farms.
- Farmshare information.

### Landscape Design & Coaching

- Landscape design and coaching information.
- Preparation guidance.
- Four-step consultation form.
- Support for up to five image uploads.
- JPG, PNG, and WebP file validation.
- Maximum upload size of 8 MB per image.

### Bulk Materials Calculator

- Mulch, loam, and compost information.
- Rectangle and circle bed calculations.
- Support for up to three garden beds.
- Cubic-yard calculation.
- Quote form prefill.

### Events & Workshops

- Event and workshop filtering.
- Seasonal event information.
- Holiday Extravaganza information.
- iCalendar downloads for events with confirmed dates.

Undated events are not assigned invented dates.

### Visit & Contact

- Business address and telephone information.
- Maine-time opening status.
- Google Maps embed.
- Contact form demonstration.
- Newsletter form demonstration.
- Careers information.

### FAQ

- Keyboard-accessible accordion.
- Links to relevant website pages.

---

## 6. Forms and Data Handling

All forms are front-end demonstrations only.

They do not send information to Highland Farm, store submissions on a server, or subscribe visitors to an actual mailing list.

The consultation form validates uploaded images locally and displays previews in the browser.

No backend, payment processing, or external API integration is included.

---

## 7. Design and Accessibility

The design uses:

- Fraunces and Nunito Sans typography.
- Forest, soil, and harvest-inspired colors.
- Page-specific hero sections.
- Responsive layouts.
- Shared navigation and footer components.
- Keyboard focus states.
- Accessible mobile navigation.
- Escape-key support for closing the mobile menu.
- Reduced-motion support.
- Descriptive image alternative text.
- Responsive image cropping.
- Subtle reveal animations.

The website is designed to support desktop, tablet, and mobile screen sizes.

---

## 8. The 15 Source-Brief Improvements

The following improvements were implemented as part of the website development:

1. Replaced the raw website-address treatment with a Highland Farm text identity in the header and footer.
2. Removed stray menu and social text and retained labelled navigation and social links.
3. Replaced the dead About destination with a working Our Story page link.
4. Added unique page titles and meta descriptions.
5. Centralized business hours and Farm Market season data.
6. Organized seasonal event data and avoided inventing unconfirmed event dates.
7. Added relevant internal links throughout the FAQ.
8. Added a contact form, map embed, and encoded directions URL.
9. Standardized telephone links using `tel:+12078832861`.
10. Added illustrative stock photography with descriptive alt text and responsive image treatment.
11. Presented verified award names as text instead of generic award badges.
12. Kept Garden Center content within the Highland Farm website.
13. Kept gift-card and workshop information within the Highland Farm website.
14. Revised and standardized website copy for natural American English.
15. Updated social links to HTTPS and created a local share-card asset.

---

## 9. Photography and Credits

The website uses illustrative stock photographs hosted by Pexels.

These photographs are intended to support the visual design and are not represented as actual photographs of Highland Farm, its employees, customers, greenhouses, or property.

Photographer information and original source-page links are documented in:

`CREDITS.md`

Some image resources are externally hosted. Their availability depends on an active internet connection and the external image host.

---

## 10. Verification and Testing

The following source-level checks have been performed:

- JavaScript syntax checks.
- Page count checks.
- One H1 per page checks.
- Unique title and meta description checks.
- Local link target checks.
- Shared footer attribution checks.
- Minimum authored font-size checks.

These checks do not replace full browser testing.

### Remaining Final Verification

The following tasks must be completed against the final deployed website:

- Lighthouse Desktop audit.
- Lighthouse Mobile audit.
- W3C HTML validation.
- Browser testing of all pages and interactive features.
- Verification of externally hosted photographs.
- Final screenshot review.
- Final recording review.

No Lighthouse scores or W3C validation results are claimed in this document until the actual reports have been generated.

---

## 11. Project Limitations

- This is a front-end-only website concept.
- Forms do not submit to a real business server.
- Newsletter subscriptions are demonstrations only.
- No payment processing is provided.
- No third-party API integration is included.
- Stock photographs are illustrative rather than actual Highland Farm photography.
- Externally hosted images, fonts, and map resources require internet access.

---

## 12. Final Deliverables

The final project handover should include:

1. Live website link.
2. GitHub repository link.
3. Before-and-after screenshots for the required pages and screen sizes.
4. Lighthouse Desktop report screenshot.
5. Lighthouse Mobile report screenshot.
6. W3C Validator screenshot.
7. A 2–3 minute screen recording demonstrating the website and its features.
8. Completed `README.md`.
9. Completed `CREDITS.md`.
10. A final ZIP containing the project source files and required evidence.

The final ZIP should not contain unnecessary development folders such as `node_modules`, `.next`, or `dist`.

---

**Project:** Highland Farm Website Concept  
**Location:** Scarborough, Maine, USA  
**Technology:** HTML, CSS, Vanilla JavaScript  
**Project Type:** Responsive Multi-Page Front-End Website