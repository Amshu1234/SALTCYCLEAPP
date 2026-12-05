# SALT Cycle — Give Materials a Second Story

A mobile-first web app built for the **DECA Hospitality Sustainability Innovation
Challenge**, designed around **SALT of Palmar** (Mauritius) and its
Waste‑to‑Wealth initiative. This app replaces the in-room QR code: guests
tap a link and land straight in the experience below.

## Running it locally

This is a static site — no build step required.

```
npx http-server -c-1
```

Then open the printed `localhost` URL on your phone or in a mobile-sized
browser window. `index.html` is the entry point.

## What it does

On load, a short entrance animation assembles a patchwork tote bag from
pieces that fly in from the edges of the screen, holds for a moment, then
the pieces leave the same way they came — revealing the app underneath.
This mirrors the brand idea: materials that seem spent are reassembled
into something new.

The app itself is a single, focused four-step guest journey, matching the
SALT Cycle concept:

1. **Discover** — a one-line introduction to the Waste‑to‑Wealth story.
2. **Design** — guests pick a reused fabric and trim colour for a tote bag
   and can add initials; the bag preview updates live, tying back to the
   entrance animation's patchwork motif.
3. **Create** — guests choose a workshop time with a local artisan.
4. **Remember** — a Material Passport summarising the original material,
   its new purpose, the artisan who helped make it, and how much material
   was reused.

## Design notes

- Palette: cream/sand background, terracotta, deep teal, and mustard —
  pulled from SALT of Palmar's colourful, artisan-led identity.
- Typography: Fraunces (serif) for headings, Inter for body text.
- No emoji or stock icon packs — every icon is a small custom inline SVG.
- Only one primary action is visible per screen to keep things calm and
  uncluttered, with a 4-dot progress indicator and a back button instead
  of a dense navigation bar.

## File structure

```
Deca Corporate Challenge/
├── index.html      Markup for the intro animation + 4 app screens
├── css/styles.css   All styling, design tokens, and animations
├── js/script.js     Intro sequencing, navigation, and customisation logic
└── assets/          (reserved for any additional images/icons)
```
