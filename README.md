# webcloner

A skill chain for cloning websites into pixel-perfect React/Next.js components — one section at a time.

## What it does

webcloner is a set of five Claude skills that work together to clone any website into production-ready TypeScript React components. It handles JS-heavy frameworks like React, Vue, Webflow, and Framer that static scrapers cannot capture accurately.

```
[screen recording]       ← optional
       ↓
video-to-clone-spec      ← extract animation spec from recording
       ↓
chrome-inspect           ← computed CSS, pseudo-elements, JS state (runs once)
       ↓
web-asset-grabber        ← HTML structure, fonts, images, tokens (per section)
       ↓
web-animation-inspector  ← GSAP/Lenis params, scroll triggers (per section)
       ↓
web-to-react             ← TypeScript React component (per section)
```

## Requirements

- [Claude Code](https://claude.ai/code) (the assistant CLI or desktop app)
- Node.js 18+
- Playwright (for best results): `npx playwright install chromium`

## Installation

### Install all skills at once

```bash
npx skills add wien92Coder/webcloner@clone-website
npx skills add wien92Coder/webcloner@chrome-inspect
npx skills add wien92Coder/webcloner@web-asset-grabber
npx skills add wien92Coder/webcloner@web-animation-inspector
npx skills add wien92Coder/webcloner@web-to-react
```

### Or install individually

```bash
# Core orchestrator — start here
npx skills add wien92Coder/webcloner@clone-website

# Individual skills (if you want to use them separately)
npx skills add wien92Coder/webcloner@chrome-inspect
npx skills add wien92Coder/webcloner@web-asset-grabber
npx skills add wien92Coder/webcloner@web-animation-inspector
npx skills add wien92Coder/webcloner@web-to-react
```

## Usage

### Full chain (recommended)

```
clone-website https://linear.app --site linear
```

With a screen recording for better animation capture:

```
clone-website https://linear.app --site linear --recording screen.mp4
```

### Individual skills

```
# Extract computed CSS and DOM structure
chrome-inspect https://linear.app --site linear

# Extract assets for one section
web-asset-grabber https://linear.app --site linear

# Analyze animations for one section
web-animation-inspector https://linear.app --site linear

# Convert one section to React
web-to-react header --site linear
```

## Output structure

```
docs/
  chrome-inspect/<site-key>/
    css-variables.json       # all CSS custom properties resolved
    fonts.json
    libraries.json
    interaction-states.json  # hover/focus exact values
    full-page.png            # visual reference
    sections/
      00-header.json
      01-hero.json
      ...
  asset-grabs/<site-key>/
    sections/<name>/
      HTML.md                # exact HTML structure
      notes.md               # computed values, variants
      images/
  animation-audits/<site-key>/
    LIBRARY_STACK.md
    sections/
      <section>.md           # GSAP params, scroll triggers
src/
  components/sites/<site-key>/<section>/
    <Section>.tsx
    <Section>.css
```

## Tips

- `chrome-inspect` runs once for the whole page — its output is reused for all sections
- For Webflow sites, Claude automatically increases the Playwright wait time to 4000ms for IX2 animations
- For Framer sites, a screen recording is strongly recommended — most styles are runtime-injected
- Claude pauses for review after each phase and each section before continuing

## Documentation

See [`docs/guide.html`](docs/guide.html) for the full visual guide including phase-by-phase instructions, output structure, and troubleshooting.

## License

MIT
