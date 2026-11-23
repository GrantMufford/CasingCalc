# AGENTS.md

## Architecture

CasingCalc is deliberately a **single self-contained HTML file** (`index.html`) with inline CSS and JS. It must keep working offline when opened directly from disk, so:

- Do not add external scripts, stylesheets, web fonts, CDNs, or API calls.
- Do not introduce a framework or build step. `netlify.toml` publishes the repo root as-is.
- Icons/textures are pure CSS gradients or inline SVG data URIs.

## Key parts of `index.html`

- `<style>`: design tokens live in `:root` (warm browns, cream, rust, mustard). Wood-grain background and paper cards are built from gradients.
- Markup order: header → SEO intro card → tool card (two ARIA tabs) → "Where to Buy Supplies" → FAQ (`<details>`) → footer.
- `<script type="application/ld+json">`: FAQPage structured data. Keep it in sync with the visible FAQ text.
- Main `<script>`: the `CASINGS` object is the single source of truth for yields (`kgPerM`). The casing toggle buttons are generated from it for both tabs, and each tab keeps its own selection in `selected`.

## Conventions and decisions

- Yield figures are approximations: sheep 0.30 kg/m, hog 0.55 kg/m, beef 1.10 kg/m (about 27 kg and 50 kg per 91 m hank for sheep and hog). The FAQ table quotes the inverse (m per kg). Update both if you change the figures.
- Tap targets are at least about 56 px tall. Keep the mobile-first sizing.
- Affiliate links are placeholders (`href="#"`, `rel="sponsored nofollow noopener"`, a `data-affiliate` key) and must keep the visible "Affiliate link" label.
