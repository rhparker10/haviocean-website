# Havi Ocean website: working guide (read this first)

This is the living reference for building and updating Hallie's psychic medium website, **Havi Ocean**. Rochelle builds it with Claude. Any new chat that edits the site should read this first and follow it.

## Where everything lives

- **Live code (source of truth):** GitHub repo **`rhparker10/haviocean-website`**, branch `main`.
  - It's a plain static site: `index.html` plus `assets/fonts/` and `assets/img/`. There's no build step.
  - GitHub Pages serves it from `main` / root.
  - The live domain is **https://haviocean.com** (GoDaddy DNS points to GitHub Pages; the `CNAME` file in the repo root sets it). The GitHub default URL is `https://rhparker10.github.io/haviocean-website/`.
- **Design canvas (visual history):** https://claude.ai/artifact/7EVEfVj9HBbHWFQYG5JTJu
  - This is a Claude Design canvas, file `project/DMSans.dc.html`, used to iterate on the look.
  - Version 1 of the repo was generated from it on 2026-11-26. The first live version was pushed and tagged `v1` on 2026-12-02.
  - Going forward, the repo's `index.html` is the source of truth. Edit the repo directly, not the canvas, unless Rochelle asks to mock something up on the canvas first.
- **Older repo:** `rhparker10/hallieparker-website` (private) is an earlier, separate site. Don't touch it unless asked.

## How to update the website (workflow for a new chat)

1. Attach the repo with the add_repo tool: owner `rhparker10`, repo `haviocean-website`, access `push`. Then clone it.
2. Edit `index.html` and/or the files in `assets/`. Keep the design rules below.
3. **Check before pushing.** Serve the folder over a local web server (the distress mask fails over file://), render it in headless Chromium (Playwright) at 1280px and at tablet and phone widths, and look at the screenshots.
   - Confirm there are no broken images and that both fonts load.
   - Confirm the flip cards and testimonial arrows still work.
   - Measure any spacing Rochelle asked for in pixels; don't eyeball it.
4. Commit with a clear message and push to `main`. GitHub Pages redeploys in about 1–2 minutes.
5. Tell Rochelle what changed in a few lines.
6. Never send or post anything on Rochelle's behalf without her explicit OK. Pushing site updates she asked for is fine.

## Page structure (top to bottom)

1. **Header**
   - Layout: a 3-column grid, `1fr auto 1fr`. Each nav group is centered in its side space.
   - Left: OFFERINGS, ABOUT. Middle: "Havi Ocean" in Candy, 86px, rust, lightly distressed. Right: TESTIMONIALS, CONTACT. No arrows.
   - The final letter of "Havi Ocean" is NOT the font's N. It's Rochelle's custom n shape, `assets/img/logo-n.png`, inline after "Havi Ocea". It's exactly as wide as the H (0.7101em), keeps its own proportions (never squeezed or stretched), and sits on the baseline, so it's shorter than the other letters.
   - Spacing: 104px of space above the lettering, and 104px from the bottom of the lettering to the top of the offering cards.
2. **Offerings:** 6 square flip cards in a 3×2 grid.
   - Each card is 397px, with the grid spaced evenly across the page.
   - Card fronts: the image with a 0.36 dark overlay, and the name in DM Sans 800 uppercase, centered, in cream.
   - Card backs: rust `#9E3B2A`, with the title in DM Sans 700, a description, and a price line.
   - Order and images:
     1. soular session: poppy
     2. spiritual tutoring: O'Keeffe horse skull, with the cloth extended to fill the square and all the cloth (not the skull) recolored to indigo #4B4A7C
     3. yin moon + reiki healing: snake illustration
     4. galactic akashic reading: spiral galaxy, original colors (an indigo tint was tried and reverted)
     5. past life regression: petroglyph
     6. plant spirit reading: O'Keeffe tree roots
   - Behavior: only one card is open at a time. Clicking anywhere outside a card, or scrolling the offerings out of view, flips it back.
3. **Divider:** a violet morning glory flower (`assets/img/divider-flower.png`), 72px tall (same size as the flower row). It replaced the pale green cactus, and it links to https://sandspiel.club/ in a new tab.
   - It sits centered between the offerings and About, with equal space above and below.
4. **About:**
   - "Hi, I'm Havi." on one line.
   - Bio: three paragraphs Rochelle wrote (psychic medium "enamored with" interdimensionality; psychotherapist day job; training with Arthur Findlay College, Eileen Davies, Andrej Djordjevitch, Michael Mayo, Dr. Brian Weiss). Use her wording exactly.
   - The label "(PSYCHIC MEDIUM · PSYCHOTHERAPIST · FOLK HERBALIST)" on one line, 12px with 0.06em letter spacing, at the start of its column (no extra shift) so it fits before the photo, raised 80px (position: relative; top: -80px) so it sits well above the heading line. The bio's first paragraph has a 92px top margin.
   - Right column: Havi's portrait (square headshot in glasses and a pale collared shirt, in front of a violet painted flower; fills the 520px-tall box with object-fit: cover, centered 50% 50%, never stretched), then the roses print (larger; Rochelle's own recolored version) and a book photo of an embroidered paisley shawl (smaller, 163px wide; replaced the Bukhara rug) side by side, shown uncropped at their true proportions.
5. **Testimonials:** an endlessly looping horizontal carousel with ← → buttons.
   - The boxes are 384px wide with 32px gaps, so the page opens showing exactly 3 full boxes, 32px from each edge and 32px apart.
   - There are 60px between the heading and the boxes.
   - The five quotes (Christine M., Lisa C., Khan, Renee, Alyssa) all say "Havi".
6. **Contact:**
   - A single centered line, "Send a note to book or say hi.", in regular-weight DM Sans at 22px. There is no heading; "Still have a question?" was removed.
   - Spacing: 110px from the testimonial boxes down to that line, and 20px from the line to the form.
   - Below that, a half-and-half block at 75% size (960px wide × 570px tall, centered; form fields scaled to match: 48px-tall inputs, 15px text): dandelion photo on the left (zoomed and shifted so there's little dark showing), flower-pattern background on the right.
   - Form fields: Name, Email, Phone (optional), and "What would you like to explore?". The Submit button is rust.
7. **Flower row divider:** three of the same morning glory, each 72px tall, in a row 84px apart, centered between the contact block and the email list. It has 90px above it and 90px below it to the heading, and no link.
8. **Newsletter:** heading "join the email list" (all lowercase), top-aligned with the EMAIL ADDRESS label, a short blurb, an email field and a rust SUBSCRIBE button. After a successful signup the whole form is replaced by "Thank you! You are on the list." (22px); errors show under the form. The gap from the bottom of this section to the top of the snake spiral is 90px, the same as the gap from the flower row to the heading.
9. **Footer:** footer nav with "© 2026 Havi Ocean. · Sessions virtually, wherever you are" under it on the left (no "All rights reserved"; the virtual line was removed and then added back at Rochelle's request), the rust snake spiral (links back to the top) in the middle, and the email (OCEANHAVI@GMAIL.COM) and CONTACT on the right. There are no Privacy policy or Terms links. 60px of space below the spiral.

## Design rules Rochelle has set (keep these)

- **Colors:**
  - Background cream `#F2EBDC`.
  - Rust `#9E3B2A` for the header lettering, card backs, buttons and the spirals.
  - All text is black `#111111`, except the header lettering (rust) and the cream text on the offering cards and buttons.
- **Fonts:** use only the licensed files Rochelle uploaded, exactly as-is. Never convert, subset, re-encode or alter them.
  - **Candy** (`assets/fonts/Candy.woff2`) is used ONLY for "Havi Ocean" in the header. It's an all-caps display font.
    - Render it with `-webkit-font-smoothing: antialiased` and no extra letter spacing. Otherwise the thin gaps in letters like E fill in.
  - **DM Sans** (`assets/fonts/DMSans-Variable.ttf` plus the italic) is used for everything else, including all headings.
  - Satoshi was tried and dropped in favor of DM Sans.
- **Images:**
  - Use original colors. No filters, grading or noise.
  - When a picture must fill a square, center the subject and extend the background so it looks natural to the edges. No visible seams or vertical lines, and no mirrored "ghost" copies.
  - Method that worked for the horse skull: synthesize cloth from the painting's own skull-free cloth areas using large, soft patches, Poisson-blend it to match the painting's colors, and cross-fade into the painting along a wavy, soft edge.
  - Don't crop the About photos.
- **Wording:** the name on the site is **Havi** (not Hallie). The contact email is **`oceanhavi@gmail.com`**.
- **Spacing requests:** when Rochelle asks for "X% more/less space", measure the current gap in pixels and change it by exactly that amount.

## Known gaps / next steps

- **Contact form:** connected to Formspree (endpoint `formspree.io/f/mppdvggz`, plain HTML POST, redirects back to `haviocean.com/#contact`). The Formspree account is under therapisthallie@gmail.com, so check with Hallie before changing anything in that account. Submissions must reach oceanhavi@gmail.com.
- **Newsletter signup:** the form posts to a Cloudflare Worker, `haviocean-signup` (https://haviocean-signup.rhparker10.workers.dev, Cloudflare account rhparker10@gmail.com). The Worker creates the subscriber in Kit and adds them to the Kit form. Kit account: oceanhavi@gmail.com. The Worker needs two settings in Cloudflare: `KIT_API_KEY` (secret) and `KIT_FORM_ID` (text). The Worker code lives in Cloudflare, not in this repo. Allowed origins: haviocean.com and www.haviocean.com.
- **Source of truth:** `index.html` in this repo. Do not regenerate it from the design canvas; the canvas is out of date for the form and footer.
- **Card backs:** all six cards now have real copy. Lengths go only in the price line, never in the description; descriptions stay at 17px (trim the words rather than shrink the type); avoid repeating words across cards. Copy: soular session ("$222 · 60 MIN") and spiritual tutoring ("$150 · 60 MIN") in Rochelle's words, yin moon + reiki healing (Claude-drafted option Rochelle picked; "$150 · 60 MIN"), and galactic akashic reading (Rochelle's text, trimmed to 52 words to fit at 17px; "$222 · 60 MIN"). Past life regression has a Claude draft Rochelle picked ("$222 · 90 MIN", based on Dr. Brian Weiss's work). Plant spirit reading ("$166 · 40 MIN") mixes Rochelle's notes with a Claude draft she picked: "Meet your plant allies and receive messages from Earth spirits. With the help of plant spirits and guides, we’ll discover which plants are wanting to work with you. We’ll listen to them as teachers and healers, and learn how to work with their medicine." Do not copy other practitioners' descriptions; reword ideas in Rochelle's voice.
- **Responsive layout:** at 1280px and wider the laptop design is unchanged. Smaller screens are handled by the "Responsive layout" style block at the end of `<head>` (breakpoints 1279, 1099, 899, 699 and 359px). Check at 1280, 1024, 820, 390 and 320px before pushing.

## Custom domain (when Rochelle buys one)

1. Buy the domain (for example at Namecheap, Porkbun, GoDaddy or Squarespace Domains).
2. In the registrar's DNS settings, add:
   - Four **A** records for the root domain (`@`): 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
   - A **CNAME** record for `www` pointing to `rhparker10.github.io`.
3. In GitHub, open the repo → Settings → Pages → Custom domain. Enter the domain, Save, and then check **Enforce HTTPS** once it becomes available (can take up to 24h).
   - This creates a `CNAME` file in the repo; keep it.
4. After that, any push to `main` updates the live domain automatically.
