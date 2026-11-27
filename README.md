# Jack's Clock Repair

A responsive, static business website matching Jack's approved navy-and-gold business card.

**Website:** https://demo.itnow.com/jacks-clock-repair/

## Business details

- Phone: **519 562 0485** (links use `tel:+15195620485`)
- Email: **jackyavno@gmail.com**
- Clock restoration and repair, antique and modern
- Grandfather, wall, mantel, and cuckoo clocks
- Free estimates
- Buy, sell, and trade clocks

No address, hours, service area, customer reviews, or experience claims have been invented.

## Run locally

No installation or build is required:

```sh
python3 -m http.server 4173
```

Open http://localhost:4173 in your browser.

## Publish

GitHub Pages publishes the repository's `main` branch, from the root directory. Changes pushed to `main` are automatically published. The `.nojekyll` file ensures the files are served as a static site. The URL inherits the account's existing `demo.itnow.com` domain; HTTPS is enabled for this project.

## Edit

- `index.html`: content, contact links, metadata, and structured data
- `styles.css`: responsive layout and navy-and-gold theme
- `script.js`: mobile navigation and footer year; the content and contact links work without JavaScript
- `assets/grandfather-clock.png`: transparent clock illustration generated with Imagegen from the approved business card
- `assets/business-card.png`: approved business card used for link previews
- `assets/phone-qr.svg`: vector QR code for `tel:+15195620485`

The website has no third-party scripts, font services, analytics, cookies, forms, or backend. Call and email links open the visitor's configured phone or email app.
