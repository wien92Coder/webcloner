---
name: web-to-react
description: Convert a cloned website section into a pixel-perfect React component. Takes per-section output from web-asset-grabber (HTML.md, images/, notes.md) and web-animation-inspector (section animation spec) and produces a single production-ready React/Next.js component. Use this skill whenever you need to convert one section of a cloned website into a React component, build a component from a spec file, or translate HTML+CSS+animation into TypeScript React code.
argument-hint: "<section-name> [--site <site-key>]"
user-invocable: true
---

# Web to React

Converts one website section at a time into a pixel-perfect React component. Reads the spec files produced by `web-asset-grabber` and `web-animation-inspector` for the named section, then writes a production-ready TypeScript React component.

**Input (per section):**
```
docs/asset-grabs/<site-key>/sections/<section>/
  HTML.md           # exact HTML structure from web-asset-grabber
  images/           # downloaded images
  notes.md          # CSS classes, variants, behavior notes

docs/animation-audits/<site-key>/sections/<section>.md   # from web-animation-inspector
docs/asset-grabs/<site-key>/assets/tokens/               # global design tokens
docs/asset-grabs/<site-key>/assets/fonts/fonts.css       # font imports
```

**Output (per section):**
```
src/components/sites/<site-key>/<section>/
  <SectionName>.tsx     # the React component
  <SectionName>.css     # scoped CSS (only if needed beyond Tailwind)
```

**Why per-section?** Building the whole page at once produces a monolithic component that's hard to debug and impossible to iterate. One section = one component = one clear goal. Each component is complete and testable before moving to the next.

---

## Step 0 — Locate spec files

Before writing any code, confirm these files exist for the target section:

1. `docs/asset-grabs/<site-key>/sections/<section>/HTML.md` — required
2. `docs/asset-grabs/<site-key>/sections/<section>/notes.md` — required
3. `docs/animation-audits/<site-key>/sections/<section>.md` — required if animations present, optional otherwise
4. `docs/asset-grabs/<site-key>/assets/tokens/` — read global tokens

If `HTML.md` or `notes.md` are missing, stop and tell the user to run `web-asset-grabber` for this section first.
If the animation spec is missing but notes.md mentions animations, tell the user to run `web-animation-inspector` first.

---

## Step 1 — Read all spec files

Read every input file before writing a single line of code. Extract:

**From HTML.md:**
- Exact tag structure and nesting
- All class names (preserve them exactly — they map to original CSS)
- Data attributes, aria labels, roles
- Image src paths (map to local `public/` equivalents)
- Text content (copy verbatim, no placeholders)

**From notes.md:**
- CSS class variants and what they control
- Responsive behavior per breakpoint
- Interactive states (hover, active, open/closed)
- Any JS behavior noted (toggles, accordions, sticky behavior)
- Webflow-specific patterns (e.g. `w-nav`, `w-dropdown`, IX2 states)

**From the animation spec:**
- Library used (GSAP / Framer Motion / CSS / none)
- Per-element animation: selector → trigger → from state → to state → duration/easing
- ScrollTrigger config: start/end/scrub/pin values
- Lenis scroll setup (if present)
- Initial CSS states (elements hidden before animation fires)

**From design tokens:**
- Color variables instead of hardcoded hex
- Font family and size scale
- Spacing scale

---

## Step 2 — Plan the component structure

Before writing code, decide:

1. **Component name** — PascalCase, matches section name (e.g. `NavSection`, `HeroSection`)
2. **Props** — only what varies between instances; most sections have no props
3. **Sub-components** — extract only if a repeated pattern appears 3+ times
4. **Animation approach:**
   - GSAP: use `useGSAP` hook with `gsap.context()` for cleanup
   - Framer Motion: `motion.*` elements with `useScroll` / `useInView`
   - CSS only: Tailwind transition utilities or a scoped CSS file
5. **Image strategy** — Next.js `<Image>` for all images in `public/`
6. **CSS strategy:**
   - Prefer Tailwind utility classes for custom CSS
   - Keep original class names as `className` when source CSS is loaded globally (Webflow sites)
   - Write a scoped `.css` file only for styles that can't be expressed in Tailwind

---

## Step 3 — Write the component

### Structure

```tsx
'use client'  // only if component uses hooks, animations, or browser APIs

import React, { useRef } from 'react'
import Image from 'next/image'
// animation imports last

export function NavSection() {
  // refs first
  // state second
  // animation hooks third
  // event handlers fourth
  return (...)
}
```

### Class name rules

- Webflow CSS loaded globally via CDN in `layout.tsx`: keep original class names exactly. Don't translate to Tailwind.
- Downloaded custom CSS file: keep original class names and import the CSS file.
- Site uses utility classes (Tailwind, Bootstrap): translate to Tailwind v4 equivalents.
- Never mix strategies in one component.

### Image rules

- All images reference `public/sites/<site-key>/` paths
- Use `<Image src="/sites/<site-key>/..." alt="..." width={} height={} />` — never `<img>`
- Background images: inline `style={{ backgroundImage: 'url(...)' }}` or a CSS class

### Animation rules

**GSAP:**
```tsx
import { useGSAP } from '@gsap/react'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

export function HeroSection() {
  const containerRef = useRef<HTMLDivElement>(null)

  useGSAP(() => {
    gsap.from('.hero-heading', {
      y: 60,
      opacity: 0,
      duration: 1,
      ease: 'power3.out',
    })
  }, { scope: containerRef })

  return <div ref={containerRef}>...</div>
}
```

**Framer Motion:**
```tsx
import { motion, useInView } from 'framer-motion'

export function AboutSection() {
  const ref = useRef(null)
  const inView = useInView(ref, { once: true, margin: '-100px' })

  return (
    <section ref={ref}>
      <motion.h2
        initial={{ opacity: 0, y: 40 }}
        animate={inView ? { opacity: 1, y: 0 } : {}}
        transition={{ duration: 0.8, ease: [0.16, 1, 0.3, 1] }}
      >
        ...
      </motion.h2>
    </section>
  )
}
```

**Initial CSS states (GSAP):** set elements to invisible in CSS to prevent flash before GSAP fires:
```css
.hero-heading { opacity: 0; }
```

### Responsive rules

- Mobile-first: base styles are mobile, `md:` / `lg:` override upward
- Match breakpoints from the original site (check notes.md)
- Mentally test 390px, 768px, 1440px before finishing

---

## Step 4 — Write the CSS file (if needed)

Only create `<SectionName>.css` if:
- Component uses original class names not in a globally loaded stylesheet
- Complex selectors Tailwind can't express (`:nth-child`, multi-level `:hover`, custom `@keyframes`)

Keep it minimal — one rule per selector, no nesting beyond one level.

---

## Step 5 — Wire into the page

1. Read `src/app/page.tsx`
2. Import the new component
3. Add it in the correct position (matching original page order)
4. Don't touch other sections already on the page

---

## Step 6 — Verify

1. TypeScript — no `any`, all props typed, all refs typed
2. Images — every `<Image>` has correct `src`, `alt`, `width`, `height`
3. Animations — `useGSAP` has a scope ref, `ScrollTrigger` is registered, cleanup handled
4. Class names — if using original classes, they must match the source exactly
5. Run `npm run typecheck` — fix all errors before reporting done

Report: component path, lines of code, which spec files were used, any gaps where the spec was ambiguous.

---

## Pitfalls

- **Don't rebuild what's already there.** Read `src/app/page.tsx` first — the section may already exist.
- **Don't translate Webflow classes to Tailwind.** If the original CSS is loaded globally, keep class names exactly.
- **Don't use placeholder text.** Copy exact text from HTML.md verbatim.
- **Don't invent image paths.** Only reference images that exist in `public/sites/<site-key>/`.
- **Don't skip the animation spec.** A component without its animations is 70% done at best.
- **Don't put Lenis init in the component.** Lenis belongs in `layout.tsx` or a root provider.
- **Don't add `'use client'` by default.** Only add it if the component actually uses hooks or browser APIs.
