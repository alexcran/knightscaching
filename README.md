# Knightscaching

A one-page static site for the Knightscaching geocaching crew, built with [Astro](https://astro.build) and hosted on Vercel.

## Quick start

```bash
npm install       # install dependencies (first time only)
npm run dev       # local dev server at http://localhost:4321
npm run build     # build the static site into dist/
npm run preview   # preview the built site locally
```

Pushing to `main` deploys to production on Vercel. Other branches get preview URLs.

## File structure

```
knightscaching/
├── public/
│   ├── favicon.svg
│   ├── logo.svg                     # Logo, white (original)
│   ├── logo-green.svg               # Logo in #23412F, used on the page
│   └── assets/
│       ├── caches/                  # Files for cache listings: /assets/caches/<GC code>/…
│       └── images/
│           └── knights-tower.webp   # Tower cutout on the virtual cache card
├── src/
│   ├── components/
│   │   └── PhoneScene.astro         # The drawn iPhone and its animation loop
│   ├── layouts/
│   │   └── BaseLayout.astro         # <head>, fonts, <main>
│   ├── pages/
│   │   └── index.astro              # The only page  →  /
│   └── styles/
│       └── global.css               # All styles
├── vercel.json                      # Old profile URLs redirect to Geocaching.com profiles
└── astro.config.mjs
```

## How to edit

### Cache names on the phone

`src/components/PhoneScene.astro`: edit the `NAMES` list. One name shows per loop (about 14 seconds), in order, then it starts over. About 28 characters fit on one line of the phone screen. Keep the plain-text name in the `data-name` line of the markup matching the first entry.

### The log entry on the phone

Same file: edit `LINES`. Each entry is one line in the log box.

### Crew handles and links

`src/pages/index.astro`: the `crew` list at the top. Each handle links to `https://www.geocaching.com/p/?u=<handle>`.

### Virtual cache card

`src/pages/index.astro`: the `<article class="home-cache">` block.

### Colors

The page uses a small fixed palette, set in the `HOME HERO` section of `src/styles/global.css`:

| Color | Use |
|---|---|
| `#E4E6D6` | Field-paper background behind the phone |
| `#FBFAF5` | Right column background |
| `#23412F` | Line work, labels, logo |
| `#14201A` | Headings and rules |
| `#2E6B47` | Cache marker and "Found it" |

## Motion

The phone animation stops and shows the finished log entry when a visitor has reduced motion turned on, and pauses while the tab is hidden.
