# Gymnis Landing Page

A responsive gym landing page built with vanilla HTML, CSS and JavaScript. The layout was implemented from a Figma design and adapted for desktop, tablet and mobile.

GitHub Pages: <https://skypills.github.io/gym-landing-page/>

## Features

- Responsive layout for desktop, tablet and mobile
- Mobile burger navigation with keyboard and outside-click handling
- Hero section with layered athlete images
- Accessible services tabs
- Membership package selection with live billing updates
- Payment method, voucher and billing UI
- Terms checkbox that enables the submit button
- SEO meta tags, Open Graph, Twitter Card and JSON-LD
- Optimized WebP images in 1x and 2x resolutions
- SVG icons and a dedicated Open Graph JPEG image

## Tech Stack

- HTML5
- CSS3: custom properties, Flexbox, Grid, `clamp()`, masks and radial gradients
- Vanilla JavaScript ES modules
- No frameworks, dependencies or build step

## Project Structure

```text
gym-landing-page/
├── index.html
├── robots.txt
├── sitemap.xml
├── .htmlvalidate.json
└── src/
    ├── assets/
    │   ├── fonts/
    │   ├── icons/
    │   └── images/
    ├── js/
    │   ├── main.js
    │   ├── nav.js
    │   ├── tabs.js
    │   ├── packages.js
    │   └── checkout.js
    └── styles/
        ├── main.css
        ├── tokens.css
        ├── base.css
        ├── layout.css
        ├── components/
        └── sections/
```

Styles are split by responsibility. `src/styles/main.css` imports the token, base, layout, component and section styles. Responsive rules live next to the component or section they modify.

## Run Locally

The project uses ES modules, so it must be served over HTTP. Opening `index.html` directly with `file://` will not work.

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Responsive Breakpoints

| Version | Width |
| --- | --- |
| Mobile | `<= 768px` |
| Tablet | `769px - 1024px` |
| Desktop | `> 1024px` |

The mobile navigation is shown up to `768px`. Tablets keep the full navigation with reduced sizing.

## Images

Photos are stored as WebP in 1x and 2x sizes:

- `about-us-925.webp` / `about-us-1850.webp`
- `back-hero-840.webp` / `back-hero-1334.webp`
- `main-hero-840.webp` / `main-hero-1332.webp`
- `testimonial-384.webp` / `testimonial-770.webp`

Other image formats:

- SVG for icons and small graphics
- JPEG for `og-image.jpg` (`1200x630`)

When replacing a photo, keep the same aspect ratio and provide both 1x and 2x versions. Keep the intrinsic `width` and `height` attributes in `index.html` in sync with the 1x image.

## JavaScript Behavior

- `nav.js` handles the mobile menu, Escape key, outside clicks and resize.
- `tabs.js` handles accessible services tabs with arrow-key navigation.
- `packages.js` updates selected package styling, button labels and billing totals.
- `checkout.js` enables the submit button after accepting the terms.

The form does not send data to a backend. Submit is currently prevented in `checkout.js`.

## Validation

HTML validation uses `html-validate` with single-quoted attributes enforced by `.htmlvalidate.json`:

```bash
npx html-validate@8 index.html
```

JavaScript syntax check:

```bash
for f in src/js/*.js; do
  node --input-type=module --check < "$f"
done
```

## Before Deployment

Update the placeholder domain in:

- `robots.txt`
- `sitemap.xml`

Also review the canonical URL and Open Graph image paths in `index.html` if the site is hosted under a subpath.

The site is static and can be deployed with GitHub Pages, Netlify, Vercel or any static hosting provider.

## Fonts

- Clash Display
- DM Sans

Font files and their license files are included in `src/assets/fonts/`.

## Notes

- The form is a front-end demo and has no backend integration.
- Membership prices and package contents are static markup.
- The site targets modern browsers with WebP support.
