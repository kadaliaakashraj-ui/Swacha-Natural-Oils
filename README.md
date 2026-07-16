# Swecha Natural Oils — Website

Static site (HTML5 / CSS3 / vanilla JS), built for GitHub Pages. No build step, no dependencies.

## Phase 1 — Done ✅
- **Design system** (`assets/css/design-system.css`): color tokens, type scale, spacing scale, buttons, cards, grid, scroll-reveal utility, accessible focus states.
- **Site layout** (`assets/css/main.css`): sticky/shrinking header, mobile drawer nav, hero, trust badge band, about, "why us" cards, product preview cards, process strip, testimonials, CTA band, footer, floating WhatsApp/call buttons.
- **Interactivity** (`assets/js/main.js`): nav shrink on scroll, mobile menu, IntersectionObserver scroll-reveal, animated counters, FAQ accordion (ready for the FAQ page).
- **Icon system** (`assets/icons/sprite.svg`): hand-built SVG icon set including the signature "ghani wheel" mark — a radial groove motif drawn from the traditional wooden press, used as the logo mark, hero background, and section dividers.
- **Homepage** (`index.html`): fully built per the brief — header, hero, trust badges, about, why-us, product preview grid, process teaser, testimonials, CTA, footer. Includes meta tags, Open Graph/Twitter cards, and Organization schema.org JSON-LD.

### Note on images
No external photography could be sourced in this environment (the sandbox has no access to stock-photo CDNs), so the hero/about visuals are hand-built SVG illustrations in brand colors rather than placeholder/broken photos. Swap in real product and factory photography under `assets/images/` when available — the CSS is already set up to drop real photos into the `.frame` and `.hero-decor` containers.

## Design tokens
| Token | Value |
|---|---|
| `--forest` | `#1E4D2B` |
| `--gold` | `#C89B3C` |
| `--olive` | `#6B8E23` |
| `--cream` | `#FDFBF5` |
| Display font | Fraunces (serif) |
| Body font | Work Sans (sans) |

## Next phases (per the brief's own recommendation)
2. Products listing page + reusable product card include
3. Individual product detail pages (groundnut, sesame, sunflower, mustard, coconut, castor)
4. About, Manufacturing Process, Health Benefits, Certifications pages
5. Gallery + Contact (Google Maps embed, WhatsApp, contact form — note: GitHub Pages is static, so the form will need a service like Formspree or a `mailto:` fallback)
6. FAQ page (accordion JS is already built and ready)
7. SEO polish, Lighthouse pass, accessibility audit
8. GitHub Pages deployment (`gh-pages` branch or `/docs` folder + custom domain CNAME)

## Local preview
No build tools needed — just open `index.html` in a browser, or run a tiny local server:
```
python3 -m http.server 8000
```
