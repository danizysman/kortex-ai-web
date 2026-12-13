# Spec: Terracotta Light-Only Design System (`kortexintelligence.com`)

**Status:** Active  
**Owner:** Daniel Zysman (`Kortex AI LLC`)  
**Scope:** `layouts/**/*.html`, `static/logo.svg`, and inline `html_diagram` / `diagram` blocks in `content/**/*.md`

---

## 1. Objective
Maintain a cohesive, light-mode-only editorial design across `kortexintelligence.com` using the Terracotta skill (`.gemini/skills/terracotta/SKILL.md`), eliminating generic dark-mode SaaS styling while keeping content and layout changes decoupled.

## 2. Non-Negotiable Constraints
1. **Light Mode Only:**
   - `layouts/_default/baseof.html` must include `<meta name="color-scheme" content="light">`.
   - `tailwind.config` must set `darkMode: 'class'`, and the `dark` class must never be applied to `<html>` or `<body>`.
   - No `dark:` utility classes, `@media (prefers-color-scheme: dark)` rules, or theme-switcher UI may be added.
2. **Canonical Color Tokens:**
   All templates and diagrams must reference Tailwind `kortex-*` tokens (or CSS custom properties mapped to them) rather than raw hex values:
   - `kortex-cream` (`#F3E9D8`): Primary page canvas
   - `kortex-paper` (`#FAF5EC`): Recessed callouts, cards, summary panels
   - `kortex-ink` (`#1F1915`): Primary text, serif headings, and framed video containers
   - `kortex-umber` (`#574C43`): Secondary body text and subtitles
   - `kortex-taupe` (`#7A6D62`): Metadata, timestamps, section prefixes
   - `kortex-terracotta` (`#C56A3C`): Primary CTAs, active borders, list markers, icon strokes
   - `kortex-clay` (`#A65329`): Hover state for primary terracotta actions
   - `kortex-rule` (`#DDD0BC`): `1px` structural section dividers and card borders
3. **Typography Discipline:**
   - `font-display` (`DM Serif Display`): `h1`, `h2`, `h3`, and wordmark only. Always use `font-normal` (`400`)—never apply `font-bold` or `font-extrabold` to `DM Serif Display`.
   - `font-sans` (`Plus Jakarta Sans`): Body paragraphs, lists, and descriptions.
   - `font-mono` (`JetBrains Mono`): Uppercase kickers (`01 // ...`), buttons, dates, and technical metadata.
4. **Diagram & Embedded Media Parity:**
   - Mermaid diagrams must initialize with `theme: 'base'` using `#FAF5EC` fills, `#C56A3C` borders, and `#1F1915` text.
   - Any new `html_diagram` or SVG embedded in `content/case-studies/*.md` must use the light `kortex-*` tokens—never `#0f172a`, `#1e293b`, or `#38bdf8`.
   - All `html_diagram` blocks must stack vertically below `lg` (`1024px`) with directional connectors (`flex-col lg:flex-row`) so mobile viewports (`375px`) never require horizontal scrolling.
   - External dark-mode video embeds (`loom_url`) must sit inside a framed `bg-kortex-ink border border-kortex-rule rounded-md` wrapper.
5. **Front-Matter & Analytics Stability:**
   - Do not rename or remove existing `.Params` keys (`hero`, `how_we_help`, `methodology`, `why_partner`, `lead_architect`, `context`, `deliverable`, `loom_url`, `diagram`, `html_diagram`, `challenge`, `solution`, `impact`).
   - Preserve `gtag.js` (`G-H1851LMRJE`) and `generate_lead` event handlers.

## 3. Definition of Done (Pre-Merge Gate)
Before merging any PR touching `layouts/`, `static/logo.svg`, or `content/`:
- [ ] `hugo --gc --minify` exits with status `0`.
- [ ] Zero occurrences of `slate-`, `sky-`, `#0f172a`, `#1e293b`, `#38bdf8`, or `dark:` exist in `layouts/` or `static/logo.svg`.
- [ ] All text pairs meet WCAG 2.2 AA contrast (`>= 4.5:1` for normal text, `>= 3.0:1` for large text `>= 24px`).
- [ ] Verified on desktop (`1280px`) and mobile (`375px`) viewports via `hugo server -D` with no horizontal overflow.