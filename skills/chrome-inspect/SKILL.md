---
name: chrome-inspect
description: Extract exact DOM structure, computed CSS, CSS variables, pseudo-elements, and JS runtime state from any live website using Playwright CDP. Fills the gap left by web-asset-grabber and web-animation-inspector — captures dynamic styles, Shadow DOM, :before/:after content, inherited values, and JS-driven state changes that WebFetch and screenshots cannot see. Use before web-asset-grabber or web-to-react when the target site uses heavy JS frameworks (React, Vue, Framer, Webflow, GSAP) or when a previous clone attempt missed styles or animations.
argument-hint: "<url> --site <site-key>"
user-invocable: true
---

# Chrome Inspect

Extracts the ground truth of a live website — computed CSS, pseudo-elements, CSS variables, Shadow DOM, and JS runtime state — organized per-section. Output feeds directly into `web-asset-grabber` (enriches or replaces its notes.md) and `web-to-react` (provides exact style values instead of guesses).

**Why this skill exists:** `web-asset-grabber` reads raw HTML source and linked stylesheets. `web-animation-inspector` injects JS into the Pencil browser. Neither can see:
- Computed/inherited values (what the browser *actually applied*)
- CSS custom properties resolved at runtime (`--clr-primary` → `#1a1a2e`)
- `::before` / `::after` pseudo-element content and styles
- Styles injected by JS frameworks after hydration
- Shadow DOM internals (web components, browser built-ins)
- Element states: `:hover`, `:focus`, `:active` (triggered programmatically)

---

## Environment check — do this first

Check which tools are available and pick a mode:

| Available | Mode | Coverage |
|---|---|---|
| Playwright installed (`npx playwright --version` succeeds) | **CDP Auto** | Full: computed styles, pseudo-elements, Shadow DOM, JS state |
| Pencil browser (`mcp__pencil__browser`) only | **Browser Inject** | Good: computed styles via injected JS, no pseudo-elements |
| Neither | **Manual DevTools** | Limited: guided paste workflow |

Run this check first:
```bash
npx playwright --version 2>/dev/null && echo "PLAYWRIGHT_OK" || echo "PLAYWRIGHT_MISSING"
```

---

## Mode A — CDP Auto (Playwright)

### Step 1 — Install if missing

If Playwright is not installed:
```bash
npm install -D playwright
npx playwright install chromium
```

### Step 2 — Run the extractor script

Write this script to a temp file and run it. It visits the target URL, waits for full render, then extracts everything per section.

```js
// chrome-inspect-run.mjs
import { chromium } from 'playwright';
import fs from 'fs';
import path from 'path';

const TARGET_URL = process.argv[2];
const SITE_KEY = process.argv[3];
if (!TARGET_URL || !SITE_KEY) {
  console.error('Usage: node chrome-inspect-run.mjs <url> <site-key>');
  process.exit(1);
}
const OUT_DIR = `docs/chrome-inspect/${SITE_KEY}`;

fs.mkdirSync(OUT_DIR, { recursive: true });

const browser = await chromium.launch({ headless: true });
const context = await browser.newContext({
  viewport: { width: 1440, height: 900 },
  userAgent: 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36'
});
const page = await context.newPage();

// Capture console errors for debugging
const consoleErrors = [];
page.on('console', msg => { if (msg.type() === 'error') consoleErrors.push(msg.text()); });

await page.goto(TARGET_URL, { waitUntil: 'networkidle', timeout: 30000 });
// Extra wait for JS-driven renders (React hydration, GSAP init, etc.)
await page.waitForTimeout(2000);

// --- 1. Global CSS variables ---
const cssVars = await page.evaluate(() => {
  const root = document.documentElement;
  const computed = getComputedStyle(root);
  const vars = {};
  for (const prop of computed) {
    if (prop.startsWith('--')) vars[prop] = computed.getPropertyValue(prop).trim();
  }
  return vars;
});
fs.writeFileSync(path.join(OUT_DIR, 'css-variables.json'), JSON.stringify(cssVars, null, 2));

// --- 2. Font stack ---
const fonts = await page.evaluate(() => {
  const seen = new Set();
  document.querySelectorAll('*').forEach(el => {
    const ff = getComputedStyle(el).fontFamily;
    if (ff) seen.add(ff);
  });
  return [...seen];
});
fs.writeFileSync(path.join(OUT_DIR, 'fonts.json'), JSON.stringify(fonts, null, 2));

// --- 3. Per-section extraction ---
const sections = await page.evaluate(() => {
  // Identify top-level sections
  const candidates = [
    ...document.querySelectorAll('header, nav, main, footer, section, [class*="hero"], [class*="section"], [id]')
  ];

  // Deduplicate by keeping only meaningful top-level containers
  const sectionEls = candidates.filter(el => {
    const parent = el.parentElement;
    if (!parent) return false;
    // Skip if parent is also a candidate (keep outermost)
    return !candidates.some(c => c !== el && c.contains(el) && el.contains(c) === false);
  }).slice(0, 20); // cap at 20 sections

  return sectionEls.map(el => {
    const computed = getComputedStyle(el);
    const rect = el.getBoundingClientRect();
    const tag = el.tagName.toLowerCase();
    const id = el.id || '';
    const classes = [...el.classList].join(' ');

    // Key layout properties
    const layoutProps = [
      'display', 'position', 'flexDirection', 'justifyContent', 'alignItems',
      'gridTemplateColumns', 'gridTemplateRows', 'gap', 'padding', 'margin',
      'width', 'height', 'maxWidth', 'minHeight', 'overflow'
    ];
    const layout = {};
    layoutProps.forEach(p => { layout[p] = computed[p]; });

    // Key visual properties
    const visualProps = [
      'backgroundColor', 'background', 'backgroundImage', 'color',
      'borderRadius', 'border', 'boxShadow', 'opacity',
      'transform', 'filter', 'backdropFilter', 'zIndex'
    ];
    const visual = {};
    visualProps.forEach(p => { visual[p] = computed[p]; });

    // Typography
    const textProps = ['fontFamily', 'fontSize', 'fontWeight', 'lineHeight', 'letterSpacing', 'textTransform'];
    const typography = {};
    textProps.forEach(p => { typography[p] = computed[p]; });

    // Pseudo-elements
    const beforeStyle = getComputedStyle(el, '::before');
    const afterStyle = getComputedStyle(el, '::after');
    const pseudo = {
      before: beforeStyle.content !== 'none' ? {
        content: beforeStyle.content,
        display: beforeStyle.display,
        position: beforeStyle.position,
        background: beforeStyle.background,
        width: beforeStyle.width,
        height: beforeStyle.height,
      } : null,
      after: afterStyle.content !== 'none' ? {
        content: afterStyle.content,
        display: afterStyle.display,
        position: afterStyle.position,
        background: afterStyle.background,
        width: afterStyle.width,
        height: afterStyle.height,
      } : null,
    };

    // Children summary (first 2 levels)
    const childrenSummary = [...el.children].slice(0, 10).map(child => ({
      tag: child.tagName.toLowerCase(),
      id: child.id || null,
      classes: [...child.classList].join(' ') || null,
      text: child.textContent?.trim().slice(0, 80) || null,
    }));

    // Animation hints: look for transition/animation CSS
    const animProps = ['transition', 'animation', 'willChange'];
    const animations = {};
    animProps.forEach(p => { const v = computed[p]; if (v && v !== 'none' && v !== 'auto') animations[p] = v; });

    return {
      tag, id, classes,
      bounds: { top: Math.round(rect.top), width: Math.round(rect.width), height: Math.round(rect.height) },
      layout, visual, typography, pseudo,
      childrenSummary, animations,
      innerHTML: el.innerHTML.slice(0, 5000), // truncated for size
    };
  });
});

// Write per-section files
const sectionsDir = path.join(OUT_DIR, 'sections');
fs.mkdirSync(sectionsDir, { recursive: true });

sections.forEach((section, i) => {
  const name = section.id || section.classes.split(' ')[0] || `${section.tag}-${i}`;
  const safeName = name.replace(/[^a-z0-9-_]/gi, '-').toLowerCase().slice(0, 40);
  fs.writeFileSync(
    path.join(sectionsDir, `${String(i).padStart(2, '0')}-${safeName}.json`),
    JSON.stringify(section, null, 2)
  );
});

// --- 4. Global: loaded scripts and libraries ---
const scripts = await page.evaluate(() => {
  return [...document.querySelectorAll('script[src]')].map(s => s.src);
});
const inlineScriptHints = await page.evaluate(() => {
  const inline = [...document.querySelectorAll('script:not([src])')];
  return inline.map(s => s.textContent?.slice(0, 200)).filter(Boolean);
});

// Detect libraries from window globals
const libs = await page.evaluate(() => {
  const checks = {
    gsap: typeof window.gsap !== 'undefined',
    ScrollTrigger: typeof window.ScrollTrigger !== 'undefined',
    lenis: typeof window.Lenis !== 'undefined' || typeof window.lenis !== 'undefined',
    three: typeof window.THREE !== 'undefined',
    framerMotion: typeof window.FramerMotion !== 'undefined',
    react: typeof window.React !== 'undefined' || !!document.querySelector('[data-reactroot]'),
    vue: typeof window.Vue !== 'undefined' || !!document.querySelector('[data-v-app]'),
    alpine: typeof window.Alpine !== 'undefined',
    swiper: typeof window.Swiper !== 'undefined',
    gsapVersion: typeof window.gsap !== 'undefined' ? window.gsap.version : null,
  };
  return checks;
});

fs.writeFileSync(path.join(OUT_DIR, 'libraries.json'), JSON.stringify({ detected: libs, scriptSrcs: scripts, inlineHints: inlineScriptHints }, null, 2));

// --- 5. Interaction states (hover on key elements) ---
const interactiveEls = await page.locator('a, button, [role="button"], [class*="btn"], [class*="cta"]').all();
const stateCaptures = [];
for (const el of interactiveEls.slice(0, 10)) {
  try {
    const before = await el.evaluate(node => {
      const s = getComputedStyle(node);
      return { color: s.color, background: s.background, transform: s.transform, transition: s.transition };
    });
    await el.hover();
    await page.waitForTimeout(200);
    const after = await el.evaluate(node => {
      const s = getComputedStyle(node);
      return { color: s.color, background: s.background, transform: s.transform };
    });
    const text = await el.textContent();
    stateCaptures.push({ element: text?.trim().slice(0, 30), before, after, changed: JSON.stringify(before) !== JSON.stringify(after) });
  } catch (_) { /* skip inaccessible elements */ }
}
fs.writeFileSync(path.join(OUT_DIR, 'interaction-states.json'), JSON.stringify(stateCaptures, null, 2));

// --- 6. Screenshot for visual reference ---
await page.screenshot({ path: path.join(OUT_DIR, 'full-page.png'), fullPage: true });

await browser.close();

console.log(`Done. Output written to: ${OUT_DIR}`);
console.log(`Sections found: ${sections.length}`);
console.log(`CSS variables: ${Object.keys(cssVars).length}`);
console.log(`Libraries detected: ${JSON.stringify(libs)}`);
if (consoleErrors.length) console.log(`Console errors: ${consoleErrors.join(', ')}`);
```

Run it:
```bash
node chrome-inspect-run.mjs https://target-site.com linear
```

---

## Mode B — Browser Inject (Pencil browser, no Playwright)

Use `mcp__pencil__browser` to load the page, then inject extraction JS via `execute`.

### Step 1 — Load the page
```
browser.load-page(url)
```

### Step 2 — Inject extraction script

In the Pencil browser `execute` tool, run:
```js
// Extract computed styles for each top-level section
const results = [];
const sections = document.querySelectorAll('header, nav, main, footer, section, [class*="hero"], [class*="section"]');
sections.forEach((el, i) => {
  const s = getComputedStyle(el);
  results.push({
    tag: el.tagName,
    classes: el.className,
    background: s.background,
    backgroundColor: s.backgroundColor,
    color: s.color,
    fontFamily: s.fontFamily,
    display: s.display,
    padding: s.padding,
    cssVars: Object.fromEntries(
      [...s].filter(p => p.startsWith('--')).map(p => [p, s.getPropertyValue(p).trim()])
    )
  });
});
JSON.stringify(results, null, 2);
```

Capture the output and write it to `docs/chrome-inspect/<site-key>/sections-computed.json`.

---

## Mode C — Manual DevTools (fallback)

When neither Playwright nor Pencil browser is available, guide the user:

1. Open the target website in Chrome
2. Press `F12` to open DevTools
3. For each section, ask user to:
   - Right-click the section container → Inspect
   - In the **Computed** tab: screenshot or copy the full computed styles panel
   - In the **Elements** tab: right-click the element → Copy → Copy outerHTML
4. Paste the copied HTML and computed styles into the chat
5. Process each paste into the section JSON format manually

---

## Output format

After running any mode, produce these files:

```
docs/chrome-inspect/<site-key>/
  css-variables.json          # all CSS custom properties (--var-name: value)
  fonts.json                  # all font-family values found
  libraries.json              # detected JS libraries and versions
  interaction-states.json     # hover/focus before+after styles for CTAs
  full-page.png               # visual reference screenshot (Mode A only)
  sections/
    00-header.json            # computed styles + pseudo-elements per section
    01-hero.json
    02-features.json
    [NN-section-name].json
```

Each section JSON has this shape:
```json
{
  "tag": "section",
  "id": "hero",
  "classes": "hero hero--dark",
  "bounds": { "top": 0, "width": 1440, "height": 800 },
  "layout": { "display": "flex", "flexDirection": "column", ... },
  "visual": { "backgroundColor": "#0a0a0f", "backgroundImage": "linear-gradient(...)", ... },
  "typography": { "fontFamily": "\"Inter\", sans-serif", "fontSize": "16px", ... },
  "pseudo": {
    "before": { "content": "\"\"", "position": "absolute", "background": "radial-gradient(...)", ... },
    "after": null
  },
  "childrenSummary": [{ "tag": "div", "classes": "hero__content", "text": "Build faster..." }],
  "animations": { "transition": "opacity 0.3s ease", "willChange": "transform" },
  "innerHTML": "..."
}
```

---

## Feeding output into other skills

### → web-asset-grabber enrichment

After running `chrome-inspect`, update each section's `notes.md` with the ground-truth computed values:

```
docs/asset-grabs/<site-key>/sections/<section>/notes.md
→ Append: "Computed CSS (from chrome-inspect)" block with visual + layout values
→ Append: "CSS Variables used" block with resolved values
→ Append: "Pseudo-elements" block if ::before/::after found
```

### → web-to-react accuracy improvement

In `web-to-react`, when a section has a corresponding `docs/chrome-inspect/<site-key>/sections/` file:
1. Read the JSON file first — these values override anything inferred from HTML source
2. Use `visual.backgroundColor` instead of guessing from class names
3. Use `pseudo.before/after` to add `::before`/`::after` CSS rules that would otherwise be missed
4. Use `animations.transition` to add exact transition values instead of estimating
5. Use `typography.fontFamily` for exact font stacks

### → web-animation-inspector enrichment

After `chrome-inspect`, update `LIBRARY_STACK.md` with the `libraries.json` detected versions — more reliable than scraping script src attributes.

---

## Common issues

### Site blocks headless browsers
Symptoms: blank page, 403, Cloudflare challenge.
Fix: Add `--headed` flag to Playwright launch, or use Mode B/C instead.
```js
// Change headless: true → false in the script
const browser = await chromium.launch({ headless: false });
```

### Dynamic content not captured (React/Next.js hydration delay)
Symptoms: sections show server-rendered HTML, missing client-injected classes/styles.
Fix: Increase the `waitForTimeout` from 2000ms to 4000ms, or add:
```js
await page.waitForFunction(() => document.readyState === 'complete');
await page.waitForTimeout(4000);
```

### Too many sections (component-heavy SPAs)
Symptoms: 50+ section files, mostly tiny components.
Fix: Filter by minimum height — add `rect.height > 100` to the `sectionEls` filter in the script.

### CSS variables not resolving
Symptoms: `css-variables.json` is empty despite visible custom properties.
Fix: Some frameworks scope variables to `:root` in shadow DOM. Add:
```js
document.querySelectorAll('[style]').forEach(el => {
  const inline = el.getAttribute('style');
  if (inline?.includes('--')) { /* extract inline vars */ }
});
```

---

## Tips

- Run `chrome-inspect` **before** `web-asset-grabber` on JS-heavy sites — it tells you exactly what sections exist and their real class names, so `web-asset-grabber` can be more targeted.
- The `interaction-states.json` file is gold for buttons and CTAs — it captures the exact hover colors and transforms that are invisible in static HTML.
- If `css-variables.json` has 50+ variables, look for a pattern: `--clr-*` = colors, `--sp-*` = spacing, `--fs-*` = font sizes. That's the design token system.
- For sites using Tailwind, computed styles beat class names every time — `background-color: rgb(99, 102, 241)` is more reliable than guessing which `bg-indigo-*` class maps to what.
- Pseudo-elements (`::before`, `::after`) are heavily used for decorative lines, gradients, and overlays. Missing them causes visible gaps in clones.
