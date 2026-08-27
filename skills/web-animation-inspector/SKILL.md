---
name: web-animation-inspector
description: Analyze web animations on any live website — detect which animation libraries are loaded (GSAP, Framer Motion, Three.js, Lenis), record what happens on scroll, and extract full technical details: timelines, easing functions, durations, ScrollTrigger configs, Lenis options, Three.js scene setup. Produces a structured Markdown report AND a ready-to-use superprompt for replicating the animations. Use this skill whenever the user visits a website and wants to understand its animations, record scroll behavior, audit motion design, reverse-engineer a scroll experience, or capture animation details for inspiration and reference.
argument-hint: "<url> --site <site-key>"
user-invocable: true
---

# Web Animation Inspector

Visits a live website, detects animation libraries, and analyzes animations **per-section** — one section at a time, in order. Each section gets its own analysis block with exact HTML class selectors, GSAP/Lenis parameters, scroll trigger positions, and a ready-to-use React code snippet.

**Output structure:**
```
docs/animation-audits/<site-key>/
  LIBRARY_STACK.md      # global: which libraries, versions, init code
  SCROLL_BEHAVIOR.md    # global: Lenis config, scroll direction, resize handling
  sections/
    nav.md              # animation spec for nav section
    hero.md             # animation spec for hero section
    about.md            # animation spec for about section
    work.md             # animation spec for work section
    [section-name].md   # one file per section
  REPLICATION_SETUP.md  # global init code (Lenis + GSAP setup)
```

**Why per-section?** A global superprompt loses the mapping between animation and element. Per-section output feeds directly into `web-to-react` — each section file becomes the animation spec for its corresponding React component.

Produces:
1. **Per-section animation files** — exact selectors, GSAP params, scroll triggers, React code snippet
2. **Global setup files** — library stack, Lenis config, GSAP init pattern

---

## Environment check — do this first

Before starting, identify which tools are available. This determines which analysis path to follow:

| Tool available | Analysis mode | Coverage |
|---|---|---|
| Pencil browser (`mcp__pencil__browser`) | **Full** — live JS injection + screenshots | Best: runtime values, scroll recording, visual states |
| `WebFetch` tool | **Partial** — HTML source only | Good: script sources, inline code, DOM structure |
| PowerShell / Bash only | **Static** — fetch HTML via HTTP | Good: script sources, inline code, DOM structure |
| None of the above | **Manual** — ask user to paste HTML | Limited |

**Try in order:** Pencil browser → WebFetch → PowerShell fetch. Use the first one that works. Document which mode was used at the top of the report.

**What each mode can and cannot do:**

- **Full (browser):** Can inject JS, read `window` globals, scroll the page, take screenshots at each stage, capture runtime ScrollTrigger configs. Most accurate.
- **Static (HTML fetch):** Can read `<script src>` tags to detect libraries, read inline `<script>` blocks for GSAP/Lenis setup code, read Webflow IX2 CSS initial states, read DOM structure and classes. Cannot run JS or see runtime state. Values from inline scripts are exact; values from non-inline animations are estimated.
- When using static mode, note in the report: `Analysis mode: static (HTML source only) — runtime values estimated`.

---

## Step 1 — Load the page and discover sections

### If browser tool is available (full mode):

```
mcp__pencil__browser(action: "load-page", url: "<url>")
mcp__pencil__browser(action: "return-screenshot", target: "full-page")
```

### If browser tool is unavailable (static mode):

Fetch the HTML source via `WebFetch` or PowerShell:

```powershell
$html = (Invoke-WebRequest -Uri "<url>" -UseBasicParsing -TimeoutSec 30).Content
```

**Discover all sections** — extract section IDs and classes before proceeding:

```powershell
$html | Select-String -Pattern '<section[^>]+(id|class)="([^"]+)"' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Value.Substring(0, 150) }
```

Build a section map from the output. Example:
```
nav         → .header-section.var-1
hero        → #hero .main-section.hero
about       → #about .main-section.about
work        → #work .main-section.work
why-us      → #why-us .main-section.why-us
testimonial → #testimonial .main-section.testimonial
cta         → #cta .main-section
footer      → .main-section.footer
```

Create output folders — one per section (replace `<site-key>` with your chosen key, e.g. `linear`):
```powershell
$siteKey = "<site-key>"
$sections = @("nav","hero","about","work","why-us","testimonial","cta","footer")
$base = "docs/animation-audits/$siteKey/sections"
$sections | ForEach-Object { New-Item -ItemType Directory -Force -Path "$base/$_" | Out-Null }
New-Item -ItemType Directory -Force -Path "docs/animation-audits/$siteKey" | Out-Null
```

This section map drives Steps 3–5. Do not proceed without it.

---

## Step 2 — Detect animation libraries

Inject the detection script into the page via the browser. Run this in the browser console (via browser tool execute or return-element on `<script>`):

```js
(() => {
  const found = {};

  // GSAP
  if (window.gsap) {
    found.gsap = {
      version: window.gsap.version,
      plugins: Object.keys(window.gsap.plugins || {}),
      scrollTrigger: !!window.ScrollTrigger,
      scrollSmoother: !!window.ScrollSmoother,
    };
  }

  // Framer Motion (React)
  const framerEl = document.querySelector('[data-framer-component-type], [style*="--framer"]');
  if (framerEl || window.__framer_importFromPackage) {
    found.framerMotion = {
      detected: true,
      source: framerEl ? 'DOM attributes' : 'window.__framer_importFromPackage',
    };
  }

  // Three.js
  if (window.THREE) {
    found.threejs = {
      version: window.THREE.REVISION,
      renderers: document.querySelectorAll('canvas').length + ' canvas elements',
    };
  }

  // Lenis
  if (window.Lenis || window.__lenis) {
    const lenis = window.Lenis || window.__lenis;
    found.lenis = {
      detected: true,
      options: lenis?.options || lenis?._options || 'not accessible',
    };
  }

  // Also check script tags for library URLs
  const scripts = [...document.querySelectorAll('script[src]')].map(s => s.src);
  found._scriptSources = scripts.filter(s =>
    /gsap|framer|three|lenis|motion|anime|popmotion|velocity/i.test(s)
  );

  return JSON.stringify(found, null, 2);
})()
```

Record everything returned. If a library isn't on `window`, check `_scriptSources` — it may be bundled under a different name.

---

## Step 2b — Detect CSS animations

Extract all CSS animations and transitions from the site's stylesheets. Run this on the fetched CSS content (static mode) or via browser injection (full mode):

### Static mode (PowerShell):
```powershell
$css = (Invoke-WebRequest -Uri "<stylesheet-url>" -UseBasicParsing).Content

# @keyframes definitions
$css | Select-String -Pattern '(?s)@keyframes\s+[\w-]+\s*\{[^}]+(?:\{[^}]*\}[^}]*)*\}' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Select-Object -First 20

# animation properties
$css | Select-String -Pattern 'animation:\s*[^;]+' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique

# transition properties
$css | Select-String -Pattern 'transition:\s*[^;]+' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique

# animation-name, animation-duration, animation-timing-function individually
$css | Select-String -Pattern 'animation-(?:name|duration|delay|timing-function|iteration-count|fill-mode):\s*[^;]+' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
```

### Browser mode (full):
```js
(() => {
  const cssAnimations = { keyframes: [], animations: [], transitions: [] }

  // Extract @keyframes from all stylesheets
  for (const sheet of document.styleSheets) {
    try {
      for (const rule of sheet.cssRules) {
        if (rule instanceof CSSKeyframesRule) {
          cssAnimations.keyframes.push({
            name: rule.name,
            keyframes: [...rule.cssRules].map(k => ({ key: k.keyText, css: k.cssText }))
          })
        }
        if (rule instanceof CSSStyleRule) {
          const style = rule.style
          if (style.animation) cssAnimations.animations.push({ selector: rule.selectorText, animation: style.animation })
          if (style.transition) cssAnimations.transitions.push({ selector: rule.selectorText, transition: style.transition })
        }
      }
    } catch(e) {} // cross-origin sheets
  }

  // Also scan computed styles on key elements
  const elements = document.querySelectorAll('[class*="animate"],[class*="transition"],[class*="fade"],[class*="slide"],[class*="reveal"]')
  cssAnimations.computedOnElements = [...elements].slice(0, 20).map(el => ({
    selector: el.className,
    animation: getComputedStyle(el).animation,
    transition: getComputedStyle(el).transition,
  })).filter(e => e.animation !== 'none 0s ease 0s 1 normal none running' || e.transition !== 'all 0s ease 0s')

  return JSON.stringify(cssAnimations, null, 2)
})()
```

Document per section:
- All `@keyframes` names and their from/to states
- Which selectors have `animation:` or `transition:` applied
- Duration, easing, delay, iteration count
- Whether CSS animations are used standalone or as companions to JS animations (e.g. GSAP triggers a class that starts a CSS animation)

### CSS animation in section file
Add this block to each section's `.md` file when CSS animations are present:

```markdown
## CSS Animations
| Selector | Property | Value | Notes |
|---|---|---|---|
| `.btn:hover` | `transition` | `background 0.3s ease` | hover state only |
| `.fade-in` | `animation` | `fadeUp 0.6s ease forwards` | triggered by JS class add |

### @keyframes used
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

### React implementation
- Pure CSS: keep the `@keyframes` in a `.css` file, apply the class via `className`
- JS-triggered: add/remove class via `useState` or `useEffect`, keyframes stay in CSS
- Never rewrite CSS animations as GSAP unless the timing needs JS control
```

---

## Step 3 — Analyze animations per-section

Work through each section one at a time. For each section:

1. Extract the section's HTML block
2. Find GSAP tweens, IX2 `data-w-id` attributes, inline style transforms
3. Extract scroll trigger positions and animation parameters
4. Write a section file at `docs/animation-audits/<site-key>/sections/<name>.md`

### Section file format

```markdown
# Animation — [Section Name]
**Selector:** `#hero .main-section.hero`
**Platform:** Webflow IX2 / GSAP ScrollTrigger / CSS transition

## Elements animated
| Element | Selector | Initial state | Final state | Trigger |
|---|---|---|---|---|
| H1 "Design" | `h1.default-title` | `translateY(100%)` | `translateY(0)` | page load |
| H1 "that" | `h1:nth-child(3)` | `translateY(100%)` | `translateY(0)` | page load, 150ms delay |

## GSAP parameters
```js
gsap.from(".hero h1", {
  yPercent: 100,
  duration: 0.9,
  ease: "power3.out",
  stagger: 0.1,
  delay: 0.3,
});
```

## ScrollTrigger config (if applicable)
- trigger: `[selector]`
- start: `"top 80%"`
- end: `"bottom top"`
- scrub: `false`
- pin: `false`

## Webflow IX2 data-w-ids (if applicable)
- `[data-w-id="xxx"]` — initial: `translateY(100%)`, animates to `translateY(0)`

## React implementation notes
- Use `useEffect` + `gsap.from()` after fonts load
- Wrap each word in `overflow: hidden` container for masked reveal
- Fire on `GSAPReady` custom event
```

Process each section before moving to the next. Do not batch.

---

## Step 4 — Scroll and record

Scroll the page in stages (25%, 50%, 75%, 100%) and take a screenshot at each point. For each stage:

1. Scroll to position
2. `browser.return-screenshot(target: "full-page")`
3. Note what changed: which elements animated, direction, speed impression

Also look for:
- **Pinned sections** — elements that stay fixed while content scrolls past
- **Scrub animations** — progress tied directly to scroll position
- **Snap points** — scroll jumps to a section
- **Parallax** — background moves at different speed than foreground
- **Text reveals** — words/lines animate in as they enter viewport
- **Canvas/WebGL changes** — 3D scene transforms on scroll

---

## Step 5 — Build the report

Structure the output as follows:

---

### REPORT FORMAT

```markdown
# Animation Audit — [Website Name]
URL: [url]
Date: [today]

## Library Stack
| Library       | Version | Notes                          |
|---------------|---------|--------------------------------|
| GSAP          | 3.x.x   | + ScrollTrigger, ScrollSmoother |
| Lenis         | 1.x.x   | smooth scroll wrapper          |
| Three.js      | r1xx    | hero canvas                    |
| Framer Motion | -       | not detected                   |

## Scroll Behavior
- **Smooth scroll:** [Lenis / native / CSS scroll-behavior]
- **Lenis lerp/duration:** [value]
- **Scroll direction:** vertical / horizontal

## Section Breakdown

### [Section Name — e.g., Hero]
- **Trigger:** `[selector]`, start: `top 80%`, end: `bottom top`
- **Animation:** [description — e.g., "headline fades in with y: 40px → 0, duration 0.8s"]
- **Easing:** `power3.out`
- **Scrub:** [yes/no — if yes, scrub value]
- **Pin:** [yes/no]
- **Code equivalent:**
  ```js
  gsap.from(".hero-title", {
    scrollTrigger: { trigger: ".hero", start: "top 80%" },
    y: 40,
    autoAlpha: 0,
    duration: 0.8,
    ease: "power3.out",
  });
  ```

[Repeat for each section]

## Motion Tokens
| Token         | Value            |
|---------------|------------------|
| Default ease  | power2.out       |
| Entrance dur. | 0.6–0.9s         |
| Stagger       | 0.05–0.08s       |
| Lenis lerp    | 0.1              |
| Scroll start  | "top 80%"        |

## Observations
- [Notable patterns, unusual techniques, craft details]

---

## Replication Superprompt

[See below]
```

---

## Step 6 — Write the replication superprompt

After the report, append a self-contained prompt the user can paste into a new project:

```markdown
---

## Replication Superprompt

Use this prompt to recreate the animation system:

---

Build a scroll animation system that matches the following spec:

**Libraries:**
- GSAP [version] with ScrollTrigger + [other plugins]
- Lenis [version] for smooth scrolling
- [Three.js if applicable]

**Setup:**
```js
// Lenis init
const lenis = new Lenis({
  duration: [value],
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
});
function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
requestAnimationFrame(raf);

// Connect to GSAP
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
```

**Motion tokens:**
```js
const motion = {
  ease: "[detected ease]",
  duration: { fast: 0.4, default: 0.7, slow: 1.2 },
  stagger: 0.06,
  yOffset: 40,
};
```

**Section animations to implement:**

1. **[Section name]**
   - Animate: [elements]
   - Effect: [description]
   - Code: [extracted snippet]

2. [Repeat for each section]

**Scroll config:**
- All triggers use `start: "top [x]%"` unless specified
- Scrubbed sections: [list with scrub values]
- Pinned sections: [list]
```

---

## What to look for (checklist)

Run through this before finalizing the report:

- [ ] Hero entrance — how does the first screen animate in?
- [ ] Nav behavior — does it change on scroll (hide, shrink, change color)?
- [ ] Section reveals — fade+rise, slide, scale, or clip?
- [ ] Text treatment — word-by-word, line-by-line, or block?
- [ ] Images/media — parallax, scale on scroll, lazy reveal?
- [ ] Pinned storytelling — any sections that pin while content scrolls?
- [ ] WebGL/canvas — any 3D elements that respond to scroll?
- [ ] Footer — is there a scroll-into-view reveal or parallax?
- [ ] Page transitions — any route change animation?
- [ ] Reduced motion — does the site respect `prefers-reduced-motion`?

---

## Tips

- If library detection returns empty, the site likely uses bundled/minified code. In this case, look at `_scriptSources` and check network requests for `gsap`, `three`, `lenis` in filenames.
- For Framer-built sites (framer.com hosted), animations are Framer Motion under the hood — inspect DOM for `data-framer-*` attributes and `transform` inline styles.
- For Three.js scenes, check `<canvas>` elements and look for `requestAnimationFrame` loops in performance tab.
- Lenis `lerp` values between 0.05–0.1 feel luxurious; 0.1–0.2 feel snappy. Note this in observations.
- GSAP `scrub: true` = instant, `scrub: 1` = 1s lag (smooth), `scrub: 2` = 2s lag (very fluid).

---

## Platform-specific notes

### Plain HTML / Vanilla JS
Best coverage. GSAP, Lenis, and Three.js almost always expose themselves to `window` — detection scripts work fully. All 6 steps apply as written.

### React / Next.js
GSAP and Lenis: fully detectable via `window`. Framer Motion: not on `window` — detect via DOM (`data-framer-*` attributes, `style="--framer-..."` inline variables) and `_scriptSources`. For animation details, read computed `transform` and `opacity` values from animated elements directly:
```js
const el = document.querySelector('.hero-title');
getComputedStyle(el).transform; // matrix(...) → extract values
```

### Webflow
Excellent coverage. Webflow IX2 (Interactions 2.0) runs on GSAP internally and often exposes `window.gsap`. ScrollTrigger is frequently present. Additional hint: check `window.Webflow` for the interaction config object, which sometimes contains readable animation specs.

### Framer (framer.com hosted)
Partial coverage. Framer Motion is bundled and not accessible via `window`. What works:
- DOM attribute scan for `data-framer-component-type`, `data-framer-name`
- Screenshot comparison across scroll positions to document what animates and when
- `getComputedStyle()` on animated elements to capture transform/opacity values at different scroll points
- Check `_scriptSources` for `framer-motion` or `motion` bundle filenames

For Framer sites, skip the JS extraction steps and rely on visual observation + computed styles. Note in the report that exact easing/duration values are estimated rather than extracted.

### Bundled/minified sites (all platforms)
When `window.gsap` etc. are undefined despite animations being present:
1. Check `_scriptSources` for library filenames
2. Open network tab and filter by JS — look for `gsap`, `three`, `lenis`, `motion` in bundle names
3. Use screenshot-based analysis: scroll in steps, compare what changed, estimate values from timing
4. Note in the report which values are estimated vs. extracted
