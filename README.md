# CasingCalc: Sausage Casing Length Calculator

A mobile-first, rustic-kitchen-styled calculator for home sausage makers. It answers two questions:

1. **How much casing?** Choose a meat weight (1–20 kg) and a casing type (Sheep 22–26 mm, Hog 32–35 mm, Beef 38 mm+) to get the meters of casing you need.
2. **What can I make?** Enter a length of casing and a casing type to see roughly how many kg of meat it will fill.

The page also includes an SEO intro, a "Where to Buy Supplies" section with placeholder affiliate links, and an FAQ marked up with FAQPage structured data.

## Technology

- One self-contained `index.html` with inline CSS and vanilla JavaScript
- No external libraries, fonts, APIs, or backend, so it works fully offline
- Hosted on Netlify as a static site (`netlify.toml` publishes the repo root with no build step)

## Running locally

Open `index.html` directly in any browser. Or serve it with the Netlify CLI:

```bash
netlify dev
```

## Customizing

- **Yield figures:** edit the `CASINGS` object near the bottom of `index.html` (`kgPerM` = kg of meat per meter of casing).
- **Affiliate links:** replace the `href="#"` on the three links in the "Where to Buy Supplies" section with your real affiliate URLs.
