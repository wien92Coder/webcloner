---
name: web-asset-grabber
description: Extract all design assets from any live website — fonts, colors, spacing tokens, icons, images, SVGs, component patterns, navigation structure, cards, and more. Downloads assets locally and produces a structured design token file ready to use in a new project. Use this skill whenever the user wants to grab assets from a website, extract design tokens, download images or fonts, reverse-engineer a design system, or prepare asset files before cloning a website. Pairs with web-animation-inspector to produce a complete site clone package.
argument-hint: "<url> --site <site-key>"
user-invocable: true
---

# Web Asset Grabber

Extracts every reusable design asset from a target website, organized **per-section** for accuracy. Each section gets its own folder — assets, HTML structure, and notes are scoped to the section that uses them. Pairs with `web-animation-inspector` and `web-to-react` to build a complete clone package.

**Output structure:**
```
docs/asset-grabs/<site-key>/
  assets/
    tokens/
      colors.json         # global color tokens
      typography.json     # global font stack + size scale
      spacing.json        # global spacing scale
      shadows.json        # global box-shadow values
      radii.json          # global border-radius values
    fonts/
      fonts.css           # Google Fonts import or @font-face rules
      *.woff2             # downloaded self-hosted font files
    icons/
      *.svg               # all custom SVG icons
  sections/
    nav/
      HTML.md             # exact HTML structure of this section
      images/             # images used in this section only
      notes.md            # CSS classes, variants, behavior notes
    hero/
      HTML.md
      images/
      notes.md
    [section-name]/       # one folder per section found
      HTML.md
      images/
      notes.md
  DESIGN_SYSTEM.md        # full summary + section index
```

**Why per-section?** Each section uses a different subset of assets and has unique HTML patterns. Bundling everything together loses the mapping — you end up guessing which image belongs where. Per-section output feeds directly into `web-to-react` which converts one section at a time into a React component.

---

## Environment check — do this first

Before starting, identify which tools are available and pick the right mode:

| Tool available | Mode | Coverage |
|---|---|---|
| Pencil browser (`mcp__pencil__browser`) | **Full** | CSS computed values, downloaded assets, rendered screenshots, dynamically injected styles |
| `WebFetch` tool | **Partial** | HTML + linked CSS source, URL harvesting, static structure |
| PowerShell / Bash only | **Static** | Same as WebFetch — fetch HTML + CSS via HTTP, download files |
| None of the above | **Manual** | Ask user to paste HTML source |

**Try in this order:** Pencil browser → WebFetch → PowerShell/Bash. Use the first that works.

**What each mode can and cannot do:**

- **Full (Pencil browser):** Captures computed styles (including CSS-in-JS and runtime-injected tokens), can screenshot rendered components, reads actual resolved values. Best for React/Next.js + Tailwind sites where tokens live in JS config rather than CSS files.
- **Static (WebFetch / PowerShell):** Reads declared CSS values from `<link>` stylesheets and inline `<style>` blocks. Cannot see runtime-computed values. Sufficient for Webflow, plain HTML, and sites that declare tokens in CSS custom properties. All file downloads work the same as full mode.
- **Document which mode was used** at the top of `DESIGN_SYSTEM.md`: `Analysis mode: full / static (HTML+CSS source only)`.
- In static mode, note which token values are declared (exact) vs. inferred from usage (estimated).

---

## Step 1 — Fetch HTML and CSS, then discover sections

### Static mode (PowerShell):
```powershell
$html = (Invoke-WebRequest -Uri "<url>" -UseBasicParsing -TimeoutSec 30).Content

# Extract all stylesheet URLs
$html | Select-String -Pattern 'href="([^"]+\.css[^"]*)"' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Groups[1].Value }
```

Fetch each stylesheet and save locally. Then **discover sections**:

```powershell
$html | Select-String -Pattern '<(?:section|header|footer|div)[^>]+(id|class)="([^"]+)"' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Value.Substring(0, 150) } | Select-Object -First 20
```

Build a section map before proceeding. Example:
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

Create per-section output folders (replace `<site-key>` with your chosen key, e.g. `linear`):
```powershell
$siteKey = "<site-key>"
$sections = @("nav","hero","about","work","why-us","testimonial","cta","footer")
$base = "docs/asset-grabs/$siteKey/sections"
$sections | ForEach-Object {
  New-Item -ItemType Directory -Force -Path "$base/$_/images" | Out-Null
}
New-Item -ItemType Directory -Force -Path "docs/asset-grabs/$siteKey/assets/tokens" | Out-Null
New-Item -ItemType Directory -Force -Path "docs/asset-grabs/$siteKey/assets/fonts" | Out-Null
New-Item -ItemType Directory -Force -Path "docs/asset-grabs/$siteKey/assets/icons" | Out-Null
```

### Browser mode:
```
mcp__pencil__browser(action: "load-page", url: "<url>")
mcp__pencil__browser(action: "return-screenshot", target: "full-page")
```

---

## Step 2 — Extract design tokens from CSS

Parse the CSS for custom properties and recurring values. Run this on the fetched CSS content:

```powershell
# Extract CSS custom properties (design tokens)
$css | Select-String -Pattern '--[\w-]+:\s*[^;]+' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
```

Also scan for:
```powershell
# Colors (hex, rgb, hsl, oklch)
$css | Select-String -Pattern '#[0-9a-fA-F]{3,8}|rgb\([^)]+\)|hsl\([^)]+\)|oklch\([^)]+\)' -AllMatches

# Font families
$css | Select-String -Pattern "font-family:\s*([^;]+)" -AllMatches

# Font sizes
$css | Select-String -Pattern "font-size:\s*([^;]+)" -AllMatches

# Border radius
$css | Select-String -Pattern "border-radius:\s*([^;]+)" -AllMatches

# Box shadows
$css | Select-String -Pattern "box-shadow:\s*([^;]+)" -AllMatches

# Spacing (padding/margin values — extract the scale)
$css | Select-String -Pattern "(?:padding|margin|gap):\s*([\d.]+(?:px|rem|em))" -AllMatches
```

Deduplicate and organize into `tokens/` JSON files.

---

## Step 3 — Extract and download fonts

```powershell
# Find Google Fonts imports
$css | Select-String -Pattern 'https://fonts\.googleapis\.com[^")\s]+' -AllMatches

# Find self-hosted font files
$css | Select-String -Pattern 'url\(["\x27]?([^")\x27]+\.(?:woff2?|ttf|otf)[^")\x27]*)["\x27]?\)' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Groups[1].Value }
```

Download each font file:
```powershell
Invoke-WebRequest -Uri "<font-url>" -OutFile "docs/asset-grabs/$siteKey/assets/fonts/<filename>"
```

For Google Fonts: save the `@import` URL in `docs/asset-grabs/$siteKey/assets/fonts/fonts.css` — do not re-host Google fonts, just preserve the import.

---

## Step 4 — Harvest all images

```powershell
# From HTML: src attributes
$html | Select-String -Pattern 'src="([^"]+\.(?:jpg|jpeg|png|webp|gif|avif|svg)[^"]*)"' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Groups[1].Value }

# From CSS: background-image urls
$css | Select-String -Pattern 'url\(["\x27]?([^")\x27]+\.(?:jpg|jpeg|png|webp|gif|svg)[^")\x27]*)["\x27]?\)' -AllMatches |
  ForEach-Object { $_.Matches } | ForEach-Object { $_.Groups[1].Value }
```

Resolve relative URLs to absolute, then download each:
```powershell
$baseUrl = "https://example.com"
$imageUrl = if ($src -match "^https?://") { $src } else { "$baseUrl/$($src.TrimStart('/'))" }
Invoke-WebRequest -Uri $imageUrl -OutFile "assets/images/<filename>"
```

---

## Step 5 — Extract SVG icons

```powershell
# Inline SVGs in HTML
$html | Select-String -Pattern '(?s)<svg[^>]*>.*?</svg>' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Select-Object -First 50

# Check for icon library
$html | Select-String -Pattern 'lucide|heroicons|fontawesome|phosphor|radix|tabler' -AllMatches
$html | Select-String -Pattern 'src="([^"]+icons[^"]*\.js[^"]*)"' -AllMatches
```

If an icon library is detected (Lucide, Heroicons, FontAwesome, etc.) — record the library name and version in `DESIGN_SYSTEM.md` rather than downloading every icon. Only extract custom/unique SVGs.

Save each unique inline SVG to `assets/icons/<name>.svg`.

---

## Step 6 — Document component patterns

Scan the HTML for recurring structural patterns:

```powershell
# Cards
$html | Select-String -Pattern '<[^>]+class="[^"]*card[^"]*"' -AllMatches

# Navigation
$html | Select-String -Pattern '<nav[^>]*>[\s\S]*?</nav>' -AllMatches

# Buttons
$html | Select-String -Pattern '<(?:button|a)[^>]+class="[^"]*btn[^"]*"[^>]*>[^<]+<' -AllMatches

# Section headings
$html | Select-String -Pattern '<h[1-6][^>]*class="[^"]*"' -AllMatches | Select-Object -First 20
```

For each component type found, record in `components/INVENTORY.md`:
- Component name
- HTML structure (simplified)
- CSS classes used
- Variants observed (size, color, state)

---

## Step 7 — Detect external services and embeds

```powershell
# Video embeds
$html | Select-String -Pattern 'youtube|vimeo|loom|wistia' -AllMatches

# Maps
$html | Select-String -Pattern 'maps\.google|mapbox|leaflet' -AllMatches

# Forms
$html | Select-String -Pattern 'typeform|jotform|hubspot|mailchimp' -AllMatches

# Analytics / tracking
$html | Select-String -Pattern 'gtag|_ga|segment|hotjar|clarity' -AllMatches
```

Record each in `DESIGN_SYSTEM.md` under "Third-party integrations".

---

## Step 8 — Build DESIGN_SYSTEM.md

Compile everything into one reference file:

```markdown
# Design System — [Site Name]
URL: [url]
Date: [today]
Analysis mode: [full / static]

## Typography
- Primary font: [name] — weights: [list]
- Secondary font: [name or "none"]
- Font source: [Google Fonts / self-hosted / system]
- Base size: [value]
- Scale: [list of sizes found]

## Colors
| Token | Value | Usage |
|---|---|---|
| Primary | #... | CTAs, links |
| Background | #... | page bg |
| Surface | #... | cards, panels |
| Text primary | #... | body copy |
| Text muted | #... | captions, labels |
| Border | #... | dividers |
| Accent | #... | highlights |

## Spacing scale
[list of padding/margin/gap values found, deduplicated and sorted]

## Border radius
[list of values]

## Shadows
[list of box-shadow values]

## Icons
- Library: [Lucide / Heroicons / FontAwesome / custom SVGs]
- Version: [if detected]
- Custom icons: [count] saved to assets/icons/

## Images
- [count] images downloaded to assets/images/
- Format: [dominant format — webp/jpg/png]
- CDN: [detected CDN if any]

## Components found
[list from INVENTORY.md]

## Third-party integrations
[list from Step 7]

## Asset inventory
- fonts/: [count] files
- images/: [count] files
- icons/: [count] files
- tokens/: colors.json, typography.json, spacing.json, shadows.json, radii.json
```

---

## Combining with web-animation-inspector

After running both skills, you have:
- `assets/DESIGN_SYSTEM.md` — all visual tokens, fonts, images, components
- `docs/animation-audits/<site>-animation-audit.md` — animation library stack, scroll behavior, replication superprompt

To build a clone:
1. Use `DESIGN_SYSTEM.md` to set up CSS custom properties and Tailwind config
2. Use `components/INVENTORY.md` to scaffold HTML structure
3. Use the animation audit's replication superprompt to wire up GSAP + Lenis
4. Replace placeholder images with files from `assets/images/`
5. Apply fonts from `assets/fonts/`

---

## Platform notes

### Webflow
CSS custom properties are often in a shared stylesheet at `cdn.prod.website-files.com`. Fetch that URL directly — it contains all design tokens. Also check for `webflow.css` which holds base styles.

### Framer
Colors and typography are often in `--framer-*` CSS variables on `:root`. Check inline `<style>` blocks in the HTML head.

### React/Next.js with Tailwind
Look for a `tailwind.config` reference or scan class names for the spacing/color scale being used. Colors are often in CSS variables set by shadcn/ui (`--background`, `--foreground`, `--primary`, etc.).

### Plain HTML
All tokens are in `<link rel="stylesheet">` files — fetch each one and parse directly.

---

## Tips

- Always resolve relative URLs to absolute before downloading. Base URL = origin + pathname up to last `/`.
- Skip tracking pixels, ad scripts, and analytics images (1×1 px, `pixel.`, `beacon.`).
- For large image sets (100+), prioritize hero images, feature section images, and avatar/logo assets first.
- If `--color-*` or `--clr-*` CSS variables are present, these are the design tokens — extract them before scanning raw hex values.
- Webflow sites often use `object-fit: cover` images via `srcset` — grab the largest `srcset` URL for best quality.
