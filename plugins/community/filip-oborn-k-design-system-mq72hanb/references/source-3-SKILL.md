---
name: filip-obornik-design-system
description: >-
  Design system for Filip Oborník's personal freelancing brand (filipobornik.cz),
  an AI & Vibe Coding consultant. Use when generating Czech-language marketing
  pages, landing pages, decks, or product UI that must match this brand: a deep
  navy "studio" canvas, a single electric-orange accent (#E88F31), SUSE headings
  + Inter body, pill buttons, large soft rounded cards, wave section dividers,
  and restrained Framer-style motion. Read this skill's files before generating.
user-invocable: true
---

# Filip Oborník — Design System Skill

An agent-usable design system extracted from the production site at
**https://filipobornik.cz**. It encodes the brand's color, type, spacing,
component, motion, and voice rules so future artifacts come out on-brand without
re-deriving the system.

## What's inside

| Path | Purpose |
|---|---|
| `DESIGN.md` | **Canonical rules.** Product context + visual foundations, color, type, spacing, layout, components, motion, voice, anti-patterns. |
| `colors_and_type.css` | Reusable tokens (paste/`<link>` first). Color, type scale, spacing, radius, shadow, motion + SUSE/Inter Google-fonts binding (latin-ext) + signature utilities. |
| `preview/` | Focused review cards (colors, type, spacing, radius, shadows, buttons, inputs, brand assets) for the Design System tab. |
| `assets/` | Brand portrait (`Frame-1.jpeg` / `portrait.jpeg`), `wordmark.svg`, `icon.svg`, `favicon.ico`. |
| `build/` | Original runtime icons preserved byte-for-byte: `icon.svg`, `favicon.ico`. |
| `source_examples/` | Real source components (Hero, Services, Header, Footer, NewsletterForm, ProjectCard, WaveSeparator, AnimatedCounter) + `globals.css`. |
| `ui_kits/app/` | Runnable React kit composing the real product surfaces from the tokens. |
| `context/` | Source evidence: `source-context.md`, `local-code/personal-web-app.md` + organized snapshots. |
| `provenance.md` | Extraction method + evidence→token mapping + asset checksums. |

There is no `fonts/` directory — SUSE + Inter come from Google Fonts (bound in
`colors_and_type.css`). There is no GitHub evidence — none was linked.

## Source context

- **Product:** personal brand / marketing site for an AI & Vibe Coding consultant.
- **Primary surfaces:** landing page (hero → services → portfolio → education →
  references → newsletter/contact), service detail pages, blog, glossary + quiz.
- **Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind v4
  (`@import "tailwindcss"` + `@theme inline`), Framer Motion, lucide-react.
- **Language/voice:** Czech (`cs_CZ`), warm, plain-spoken, practical; positioning
  is *teaches AI/vibe coding* (workshops, mentoring, consulting), not done-for-you
  automation delivery.
- **Evidence:** browser-copied local snapshots (no clone / connector needed).

## When to use this skill

Use it when the task is **on-brand for Filip Oborník / AI s rozumem**, e.g.:
- A new Czech landing page, service page, or offer/`nabídka` page.
- A deck or one-pager that should look like the site.
- Product UI or a component that must reuse the navy + orange system.

Do **not** use it for a different brand, or when the user supplies a new brand
spec/reference (follow that instead). The palette is orange + deep navy +
white/slate only — don't graft on other accent hues.

## How to use

1. **Read `DESIGN.md` fully** — it is the source of truth for every rule.
2. **Bind tokens:** `<link rel="stylesheet" href="colors_and_type.css">` (or
   paste its `:root` block into your first `<style>`), then style with the
   `var(--…)` tokens. Keep the SUSE/Inter `@import` and the `latin-ext` subset.
3. **Match component shapes** from `source_examples/` and the
   `preview/components-*.html` cards (buttons, cards, inputs, badges).
4. **Reuse real surfaces** from `ui_kits/app/` — copy a `components/*.jsx` file +
   its `kit.css` block, or model your markup on them.
5. **Use real assets** from `assets/` and `build/` (portrait, FO monogram,
   wordmark, favicon) — don't redraw brand marks.
6. **Honour `provenance.md` and the anti-patterns** in `DESIGN.md §9`.

Before generating, skim: `README.md` → `DESIGN.md` → `colors_and_type.css` →
`preview/` → `assets/` + `build/` → `source_examples/` → `ui_kits/app/`.

## Design system highlights

- **Palette:** primary orange `#E88F31` (dark `#D17A1C`, light `#F5A54D`);
  secondary deep navy `#05121F` (dark `#020A10`, light `#0A1F33`); white bg,
  slate-50 alt `#F8FAFC`, muted `#64748B`. One accent, ≤ twice per view.
- **Type:** **SUSE** headings (400–800), **Inter** body — never swap their roles;
  `latin-ext` for Czech diacritics.
- **Shape:** pill buttons/badges/tags; cards `rounded-2xl/3xl` with soft
  navy-tinted shadows; decorative concentric arc rings; SVG wave separators.
- **Signature:** the orange **accent period** after headings and the logo; the
  navy↔white section alternation; the blob-masked hero portrait with floating
  badges; one orange glow for featured media.
- **Motion:** calm fade-ups + hover `card-lift`, one orchestrated hero entrance;
  respect `prefers-reduced-motion`.
- **Primary buttons use navy text on orange** (not white-on-orange).
