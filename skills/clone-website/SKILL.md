---
name: clone-website
description: Clone a website end-to-end into a pixel-perfect React/Next.js implementation. Orchestrates the full chain — optional screen recording analysis, DOM/CSS extraction, asset grabbing, animation inspection, and React component generation — one section at a time with review gates between phases. Use when the user wants to clone or replicate a website, or asks to run the full clone workflow.
argument-hint: "<url> --site <site-key> [--recording <video-path>]"
user-invocable: true
---

# Clone Website

Orchestrates the full website cloning chain, one section at a time. Each phase feeds into the next — output from earlier skills becomes input for later ones. Review gates prevent bad data from propagating forward.

**Full chain:**
```
[screen recording]          ← optional, if user has a video
       ↓
video-to-clone-spec         ← extract animation spec from video (skip if no recording)
       ↓
chrome-inspect              ← computed CSS, pseudo-elements, JS state, exact values
       ↓
web-asset-grabber           ← HTML structure, fonts, images, design tokens
       ↓
web-animation-inspector     ← animation library stack, scroll triggers, GSAP/Lenis params
       ↓
web-to-react                ← TypeScript React component per section
```

**Output locations (all under `docs/` and `src/`):**
```
docs/
  chrome-inspect/<site-key>/         ← computed CSS, css-variables.json, full-page.png
  asset-grabs/<site-key>/            ← HTML.md, notes.md, images, design tokens
  animation-audits/<site-key>/       ← LIBRARY_STACK.md, sections/*.md
src/
  components/sites/<site-key>/       ← final React components
    <section>/
      <Section>.tsx
      <Section>.css
```

---

## Step 0 — Parse arguments and confirm

Extract from the user's message:
- **URL** — the target website (required)
- **site-key** — short folder name, e.g. `linear` for `linear.app` (required — ask if not given)
- **recording** — path to screen recording video (optional)

Confirm with the user:
```
Target:    <url>
Site key:  <site-key>
Recording: <path> or none
Sections:  all (or list if user specified)

Ready to start? I'll run one section at a time and pause for review between phases.
```

Do not proceed until the user confirms.

---

## Step 1 — Analyze screen recording (skip if no recording)

If the user provided a screen recording, run `video-to-clone-spec` first:

```
Invoke skill: video-to-clone-spec
Input: <recording-path>
Site key: <site-key>
```

This produces a per-section animation spec at:
```
docs/animation-audits/<site-key>/sections/<section>-video-spec.md
```

These files will be used in Step 4 to enrich `web-animation-inspector` output — they capture timing, sequence, and interaction feel that cannot be extracted programmatically.

---

## Step 2 — Extract DOM & computed CSS

Run `chrome-inspect` on the target URL:

```
Invoke skill: chrome-inspect
URL: <url>
Site key: <site-key>
```

This writes to `docs/chrome-inspect/<site-key>/`. After it completes:

1. Open `docs/chrome-inspect/<site-key>/css-variables.json` — check that design tokens are present
2. Open the first section JSON in `docs/chrome-inspect/<site-key>/sections/` — verify computed values look correct
3. Check `full-page.png` — confirm the page rendered correctly

**Review gate — before continuing:**
> Section map discovered. Confirm which sections to clone, or say "all" to proceed with everything found.

List the sections found and wait for user confirmation.

---

## Step 3 — Extract assets and HTML structure (per section)

For the first confirmed section, run `web-asset-grabber`:

```
Invoke skill: web-asset-grabber
URL: <url>
Site key: <site-key>
Section: <section-name>
```

After completion, review:
- `docs/asset-grabs/<site-key>/sections/<section>/HTML.md` — structure correct?
- `docs/asset-grabs/<site-key>/sections/<section>/notes.md` — computed color values present (not just class names)?
- `docs/asset-grabs/<site-key>/sections/<section>/images/` — all images downloaded?

**Review gate:**
> Does `HTML.md` and `notes.md` accurately describe the section? Confirm before moving to animation analysis.

---

## Step 4 — Analyze animations (per section)

Run `web-animation-inspector` for the current section:

```
Invoke skill: web-animation-inspector
URL: <url>
Site key: <site-key>
Section: <section-name>
```

If a video spec exists from Step 1, merge it into the animation report:
- Cross-reference timing values from video against extracted GSAP/CSS values
- Note discrepancies — video timing beats estimated values, extracted values beat video guesses
- Write merged spec to `docs/animation-audits/<site-key>/sections/<section>.md`

Review the output:
- Library detected correctly?
- Scroll triggers documented with start/end positions?
- Easing functions captured?

**Review gate:**
> Is the animation spec detailed enough to replicate? Identify any values that need manual confirmation before implementation.

---

## Step 5 — Implement React component (per section)

Run `web-to-react` for the current section:

```
Invoke skill: web-to-react <section-name> --site <site-key>
```

After generation:
- Compare rendered component against `docs/chrome-inspect/<site-key>/full-page.png`
- Run `npm run typecheck` — fix all errors before reporting done
- Check animations run correctly in browser

**Review gate:**
> Does the component visually match the reference? If there's a gap, identify which phase has the missing data (chrome-inspect? notes.md? animation spec?) before moving to the next section.

---

## Step 6 — Repeat for remaining sections

Return to Step 3 for the next section. The cycle is:

```
web-asset-grabber → web-animation-inspector → web-to-react → review → next section
```

`chrome-inspect` only runs once (Step 2) — its output is reused for all sections.

---

## Special handling: Webflow and Framer sites

### Webflow
- Increase Playwright wait time to 4000ms in `chrome-inspect` — Webflow IX2 needs extra init time
- `interaction-states.json` is critical for Webflow — hover states and transforms are invisible in static HTML
- Do not translate Webflow class names to Tailwind — keep original class names and load `webflow.css` globally

### Framer
- Most styles are runtime-injected — `chrome-inspect` Mode A (Playwright) is the only reliable path
- `--framer-*` CSS variables on `:root` hold the design tokens — check `css-variables.json` for them
- Screenshot-based analysis fills gaps where CDP cannot extract values — document estimated vs. exact values clearly

---

## Tips

- Run `chrome-inspect` before `web-asset-grabber` — it gives you the real section map and class names
- If a section has complex animations, provide a screen recording focused on that section for best results
- For sites with 10+ sections, clone the above-the-fold sections first to validate the workflow before committing to the full page
- `interaction-states.json` from `chrome-inspect` is the source of truth for hover/focus styles — always reference it in `web-to-react`
