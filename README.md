# icfor.org

A modern, static site for the **Inland Communities Chapter of the Fellowship of Reconciliation** (IC FOR) — an interfaith peace and justice community in California's Inland Empire.

## Structure

```
/
├── index.html                  # Home
├── mission/index.html          # /mission
├── programs/index.html         # /programs
├── events/index.html           # /events
├── publications/index.html     # /publications
├── get-involved/index.html     # /get-involved
├── contact/index.html          # /contact
├── 404.html
├── css/style.css               # Design tokens + all page styles
├── js/main.js                  # Nav toggle, scroll header, reveal-on-scroll
├── assets/logo.svg             # IC FOR mark (dove + olive branch)
└── robots.txt
```

Pages use directory-based URLs (`/mission/index.html` serves `/mission`) so they work cleanly on any static host: GitHub Pages, Netlify, Cloudflare Pages, S3+CloudFront, nginx, Apache.

## Run locally

No build step. Open `index.html` in a browser, or serve the directory so the clean URLs resolve:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Editing content

- **Copy lives directly in the HTML** of each page. Edit the file for the section you want to change.
- **Events:** sample events are in `events/index.html` and a 3-up teaser in `index.html`. Replace with real dates before launch.
- **Contact info:** the mailing address is intentionally generic — fill in once you've decided what to publish.
- **Images:** Unsplash hotlinks; swap the `src` attributes with whatever you prefer.
- **Footer year:** the copyright year auto-updates via `js/main.js`.

## Design notes

- **Fonts:** Fraunces (display serif) + Inter (sans), via Google Fonts.
- **Palette:** warm off-white background, sage green primary, muted clay accent, deep ink text. Tokens in `:root` at the top of `css/style.css`.
- **Accessibility:** WCAG AA contrast, semantic HTML, visible focus rings, skip link, keyboard-operable mobile menu, `prefers-reduced-motion` respected.
- **No tracking / no JS framework / no build.** One small `main.js` (~50 lines) handles the nav, scroll header, and scroll-reveal.
