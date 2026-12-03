# Hallie Psychic — Havi Ocean website

The one-page website for **Havi Ocean**, a psychic medium practice. It's a plain static site: one `index.html` plus an `assets/` folder. There's no build step and nothing to install. GitHub Pages serves the files exactly as they are.

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole page: header, offerings, about, testimonials, contact form, newsletter and footer. Styles are inline, and the small script at the bottom runs the flip cards and the testimonial carousel. |
| `assets/fonts/` | Candy (used only for "Havi Ocean" in the header) and DM Sans (everything else). These are the licensed font files exactly as uploaded. Never convert, subset or modify them. |
| `assets/img/` | Every image on the site, named by where it appears (`offering-*`, `about-*`, `contact-*`, `divider-cactus.png`, `footer-snake-spiral.png`, `distress-mask.png`). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## Design rules

- **Colors:**
  - cream background `#F2EBDC`
  - rust `#9E3B2A` (header lettering, card backs, buttons)
  - text black `#111111`
  - cream text on the offering cards and on buttons
- **Fonts:**
  - Candy appears only on the header "Havi Ocean", with a light distressed mask (`distress-mask.png`).
  - All other text is DM Sans.
- **Images:** offering pictures keep their original colors, with no filters. Where a picture had to be widened to fill a square, the background was extended so it looks natural to the edges.
- **Layout:** the laptop design is 1280px wide, and the page adapts to tablets and phones below that.

## Updating the site

Edit `index.html` (and add images to `assets/img/`), commit and push to `main`. GitHub Pages republishes automatically within a minute or two.
