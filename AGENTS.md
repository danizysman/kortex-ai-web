# AGENTS.md — kortexintelligence.com (Hugo)

## Design System & Visual Direction
- **Primary Skill:** Follow `~/.gemini/skills/terracotta/SKILL.md` and `.gemini/skills/terracotta/DESIGN.md` for all UI, layout, typography, and component decisions.
- **Design Spec (Source of Truth):** Read `docs/specs/design-system.md` before modifying any file in `layouts/`, `static/logo.svg`, or `content/`, and verify every item in Section 3 (Definition of Done) before completing the task.
- **Light Mode Only (Non-Negotiable):** This site is intentionally light-mode only. Never add `dark:` Tailwind variants, `@media (prefers-color-scheme: dark)` blocks, theme toggles, or dark page backgrounds. Always include `<meta name="color-scheme" content="light">` in `layouts/_default/baseof.html`.
- **Canonical Palette Mapping (Warm Cream + Terracotta):**
  - Page Canvas (`--bg-canvas` / `kortex-cream`): `#F3E9D8` (warm cream paper — use as primary page background instead of stark `#FFFFFF`)
  - Elevated / Card Surface (`--bg-elevated` / `kortex-paper`): `#FAF5EC` (recessed callouts, summary boxes, methodology cards)
  - Primary Text (`--text-primary` / `kortex-ink`): `#1F1915` (warm ink-brown/charcoal; meets WCAG AAA on `#F3E9D8`)
  - Secondary Text (`--text-secondary` / `kortex-umber`): `#574C43` (body paragraphs, subtitles)
  - Muted Metadata (`--text-muted` / `kortex-taupe`): `#7A6D62` (timestamps, section indices, footer notes)
  - Primary Accent (`--accent-primary` / `kortex-terracotta`): `#C56A3C` (primary CTAs, active borders, bullet markers, SVG strokes)
  - Accent Hover (`--accent-hover` / `kortex-clay`): `#A65329`
  - Structural Rules (`--border-subtle` / `kortex-rule`): `#DDD0BC` (`1px` dividers; prefer crisp `1px` borders over drop shadows)
  - Intentional Specimen Frame (`--bg-ink-panel`): `#1F1915` — reserved exclusively for framing dark-mode Loom video embeds or legacy dark diagrams if needed.
- **Typography:**
  - Display & Headings (`h1`, `h2`, `h3`): `DM Serif Display`, Georgia, serif (`font-display`), weight `400`, tight tracking (`-0.02em`). Never use bold faux-weights (`font-extrabold`) on `DM Serif Display` since it only ships in Regular `400`.
  - Body Copy: `Plus Jakarta Sans`, system-ui, sans-serif (`font-sans`) for readable long-form paragraphs, paired with `JetBrains Mono` (`font-mono`) for uppercase section labels (`0.75rem–0.875rem`), indices, and technical tags.
- **Strict Anti-Patterns:**
  - Zero blue/cyan accents (`#38bdf8`, `sky-*`), zero dark-slate backgrounds (`#0f172a`, `slate-800`, `slate-900`), zero drop-shadow glow rings (`shadow-[0_0_...]`), and zero linear gradients.


## Hugo Architecture & Safety Guardrails
- **Editable Templates:** `layouts/_default/baseof.html`, `layouts/_default/list.html`, `layouts/_default/single.html`, `layouts/index.html`, and `static/logo.svg`.
- **Preserve All Front-Matter Contracts:** Never rename or drop `.Params` fields used across `content/_index.md` and `content/case-studies/*.md` (`hero`, `how_we_help`, `methodology`, `why_partner`, `lead_architect`, `context`, `deliverable`, `loom_url`, `diagram`, `html_diagram`, `challenge`, `solution`, `impact`).
- **Preserve Analytics:** Keep the production `gtag.js` snippet (`G-H1851LMRJE`), dev mock `gtag()`, and `onclick="gtag('event', 'generate_lead', ...)"` attributes intact.
- **Mermaid Diagrams:** Configure Mermaid in `baseof.html` with `theme: 'base'` and warm cream/terracotta `themeVariables` instead of `theme: 'dark'`.
- **Verification Gate:** Before finishing any task, run `hugo --gc --minify` and verify zero build errors, zero remaining `slate-` or `#38bdf8` references in `layouts/`, and WCAG AA contrast (`>= 4.5:1`) across all text/surface pairs.