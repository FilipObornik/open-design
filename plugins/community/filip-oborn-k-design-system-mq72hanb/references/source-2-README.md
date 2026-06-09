# Filip Oborník — Design System

A reusable Open Design design-system package extracted from the production
codebase behind **https://filipobornik.cz**. It lets future projects generate
on-brand Czech marketing pages, decks, and product UI without re-deriving the
visual language: a deep-navy "studio" canvas, a single electric-orange accent,
SUSE + Inter type, pill buttons, large soft cards, wave dividers, and restrained
motion.

- **Canonical rules:** [`DESIGN.md`](DESIGN.md)
- **Tokens:** [`colors_and_type.css`](colors_and_type.css)
- **Agent skill entry:** [`SKILL.md`](SKILL.md)
- **Provenance & checksums:** [`provenance.md`](provenance.md)

---

## Product Overview

**What it is.** The personal-brand and marketing **product** (a Next.js web
application) of **Filip Oborník**, an **AI & Vibe Coding consultant** in the
Czech market (sister brand: *AI s rozumem*). The site **offers** and **provides**
**teaching** as a service — workshops/seminars, 1:1 & group mentoring, and
consulting — plus partner-delivered software/AI projects. Building is positioned
as proof of credibility, not a done-for-you automation offer.
*(Source: `src/lib/data.ts` — `siteConfig`, `services`, `whatIDo`,
`careerHistory`; `src/app/layout.tsx` metadata.)*

**Primary UI surfaces.** *(Source: `context/local-code/personal-web-app/files/` +
the flattened `context_local-code_*` snapshots.)*
- **Landing page** — a single scroll of full-width sections: Hero → "Co dělám" →
  Services bento → Portfolio → Education (free resources) → Testimonials
  (marquee) → Newsletter/Contact, joined by SVG wave separators.
- **Service detail pages** (`/sluzby/[slug]`) via `ServicePageHeader` + `OtherServices`.
- **Blog** (`/blog`, MDX) with custom blocks (`CodeBlock`, `ClaimBlock`,
  `VideoEmbed`, `VideoTranscript`, …).
- **Glossary + Quiz** (`/slovnicek`, `/slovnicek/kviz`) — searchable terms,
  category filter, interactive quiz.
- **Offer/`nabídka` landing pages** — per-client unindexed pages.

**Core capabilities evidenced by the source.**
- Data-driven content centralized in `src/lib/data.ts` (services, testimonials,
  navigation, workshop agendas, career history).
- Newsletter signup (`/api/newsletter`, Resend) with full async UI states.
- Live community stats (`/api/community-stats`), Instagram feed
  (`/api/instagram-feed`), GTM analytics.
- Framer Motion entrance/hover/marquee animation throughout; lucide-react icons.

**Stack.** Next.js 16 (App Router) · React 19 · TypeScript (strict) · Tailwind
CSS v4 (`@import "tailwindcss"` + `@theme inline`) · Framer Motion ·
lucide-react. *(Source: `package.json`, `CLAUDE.md`.)*

### Source references
- **Source folder:** `personal-web-app/` (the filipobornik.cz codebase).
- **GitHub repositories:** none linked (`context/source-context.md`).
- **Evidence note:** [`context/local-code/personal-web-app.md`](context/local-code/personal-web-app.md)
- **Organized snapshots:** `context/local-code/personal-web-app/files/…`
- **Real components preserved:** [`source_examples/`](source_examples/)

---

## Visual system at a glance

| | |
|---|---|
| **Primary (orange)** | `#E88F31` · dark `#D17A1C` · light `#F5A54D` |
| **Secondary (navy)** | `#05121F` · dark `#020A10` · light `#0A1F33` |
| **Surfaces / text** | bg `#ffffff` · alt `#F8FAFC` · ink `#05121F` · muted `#64748B` · border `#E2E8F0` |
| **Type** | **SUSE** headings (400–800) · **Inter** body (400–700) · latin-ext |
| **Shape** | pills · cards `rounded-2xl/3xl` · soft navy-tinted shadows · wave dividers |
| **Signature** | orange **accent period** · navy↔white alternation · blob hero portrait · `card-lift` hover |

Full rules in [`DESIGN.md`](DESIGN.md).

---

## Package contents

```
.
├── DESIGN.md                 # canonical design rules (source of truth)
├── README.md                 # this guide
├── SKILL.md                  # agent-usable skill entry (YAML frontmatter)
├── colors_and_type.css       # reusable tokens + SUSE/Inter binding + utilities
├── provenance.md             # extraction method, evidence→token map, checksums
├── assets/                   # brand portrait, wordmark, FO icon, favicon (+ aliases)
│   ├── Frame-1.jpeg          # studio portrait (orange light-wall — palette origin)
│   ├── portrait.jpeg         # alias of the portrait
│   ├── wordmark.svg          # "Filip Oborník." lockup (orange accent period)
│   ├── icon.svg              # FO monogram
│   └── favicon.ico
├── build/                    # original runtime icons, preserved byte-for-byte
│   ├── icon.svg
│   └── favicon.ico
├── preview/                  # focused review cards (see Preview Manifest)
├── source_examples/          # real source components + globals.css
│   ├── Hero.tsx  Services.tsx  Header.tsx  Footer.tsx
│   ├── NewsletterForm.tsx  ProjectCard.tsx  WaveSeparator.tsx
│   ├── AnimatedCounter.tsx  globals.css
├── ui_kits/app/              # runnable applied React kit
│   ├── index.html  kit.css  README.md
│   └── components/  App · Header · Hero · ServicesGrid · ProjectRail · NewsletterCard · Footer (.jsx)
└── context/                  # source evidence
    ├── source-context.md
    └── local-code/personal-web-app.md  +  personal-web-app/files/…
```

There is intentionally **no `fonts/`** directory — SUSE & Inter load from Google
Fonts (bound in `colors_and_type.css`).

---

## Preview Manifest

Small, focused review cards rendered in the **Design System** tab. Each loads
`../colors_and_type.css` so it reflects the live tokens. Paths are exact.

| Card | What to inspect | Demonstrates (source-backed) |
|---|---|---|
| [`preview/colors-primary.html`](preview/colors-primary.html) | The single orange accent + its tints; gradient-text; the accent period | `--color-primary/-dark/-light`, `--gradient-text` from `globals.css` |
| [`preview/colors-theme-light.html`](preview/colors-theme-light.html) | Light surfaces & text; eyebrow→h2→lead on white vs slate-50 | `--background`, `--section-alt`, `--foreground`, `--text-muted`, `--border`, status colors |
| [`preview/colors-theme-dark.html`](preview/colors-theme-dark.html) | Navy canvas; white opacity ladder (100/70/50/40); badge vs frosted chip | `--color-secondary/-dark/-light`, `--border-on-dark`; navy-text-on-orange rule |
| [`preview/typography-specimens.html`](preview/typography-specimens.html) | SUSE vs Inter, the full scale, **Czech diacritics** check | `--font-heading`/`--font-body`, `--text-*`, latin-ext (`layout.tsx`) |
| [`preview/spacing-tokens.html`](preview/spacing-tokens.html) | 4px spacing scale + container width | `--space-1…32`, `--container` (Tailwind utilities used in source) |
| [`preview/spacing-radius.html`](preview/spacing-radius.html) | Radius ramp; pills + chips in use | `--radius-sm…2xl`, `--radius-full` |
| [`preview/spacing-shadows.html`](preview/spacing-shadows.html) | Soft navy-tinted elevation + orange glow; live `card-lift` hover | `--shadow-sm/md/lg/glow`, `.card-lift` from `globals.css` |
| [`preview/components-buttons.html`](preview/components-buttons.html) | Primary/ghost/secondary pills on navy & light; standard + feature cards with arc rings | `Hero.tsx`, `Services.tsx` button & card patterns |
| [`preview/components-inputs.html`](preview/components-inputs.html) | Section vs footer input variants; idle/submitting/success/error states | `NewsletterForm.tsx` |
| [`preview/brand-assets.html`](preview/brand-assets.html) | **Loads the real preserved files** via `img`/`object`/CSS `url()`: portrait, FO icon, favicon, wordmark | `assets/Frame-1.jpeg`, `assets/portrait.jpeg`, `build/icon.svg`, `assets/icon.svg`, `build/favicon.ico`, `assets/wordmark.svg` |

---

## Reuse workflow

1. **Read [`DESIGN.md`](DESIGN.md)** — the rules and anti-patterns are the source
   of truth.
2. **Bind tokens.** `<link rel="stylesheet" href="colors_and_type.css">` (or
   paste its `:root` into your first `<style>`). Keep the SUSE/Inter `@import`
   and the `latin-ext` subset for Czech.
3. **Match shapes.** Model buttons/cards/inputs on
   `preview/components-*.html` and `source_examples/`.
4. **Assemble fast.** Reuse `ui_kits/app/` — open `ui_kits/app/index.html` to see
   the composed landing page, or copy a `components/*.jsx` file + its `kit.css`
   block.
5. **Use real assets.** Pull the portrait, FO monogram, wordmark, and favicon
   from `assets/` / `build/` — don't redraw brand marks.
6. **Stay on-brand.** Orange + deep navy + white/slate only; one accent ≤ twice
   per view; SUSE headings / Inter body; navy text on the orange button; the
   accent period; respect reduced motion.

---

## Notes for maintainers

- `DESIGN.md`, `SKILL.md`, this `README.md`, and `ui_kits/app/README.md` describe
  the **current** focused structure. If you add/rename a `preview/*` card or a
  kit component, update the Preview Manifest above and the kit README in lockstep.
- All color values are copied verbatim from `globals.css`; don't introduce tokens
  outside that palette without new source evidence.
- Before publishing, run the package audit (see `context/source-context.md`):
  `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings`.
