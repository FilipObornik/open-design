# Filip Oborník — Design System

> Category: Personal brand / marketing site
> Surface: Responsive web (Next.js 16 · React 19 · Tailwind v4)
> Source of truth extracted from the production codebase behind **https://filipobornik.cz**

The visual system for **Filip Oborník**, an AI & Vibe Coding consultant in the
Czech market. It powers a Czech-language (`cs_CZ`) marketing site: landing
page, service pages, project portfolio, blog, and a glossary/quiz. The mood is
**confident, warm, and technical** — a dark-navy "studio" canvas lit by a single
electric-orange accent, soft oversized cards, and restrained Framer Motion.

Evidence: `context/local-code/personal-web-app.md` and the snapshots under
`context/local-code/personal-web-app/files/`. Original components are preserved
in `source_examples/`. Tokens are codified in `colors_and_type.css`.

---

## 0. Product Context

**Product:** the personal-brand & marketing site for **Filip Oborník**, an
AI & Vibe Coding consultant in the Czech market (sister brand *AI s rozumem*).
**Source folder:** `personal-web-app/` (the filipobornik.cz codebase); no GitHub
repo or Figma was linked. **Stack:** Next.js 16 · React 19 · TypeScript ·
Tailwind v4 · Framer Motion · lucide-react. **Language:** Czech (`cs_CZ`).

**Primary surfaces** (source: `context/local-code/personal-web-app/files/`):
landing page (hero → services → portfolio → education → references → newsletter),
service detail pages (`/sluzby/[slug]`), MDX blog, glossary + quiz
(`/slovnicek`), and per-client offer pages (`/nabidka/*`).

**What the product does:** sells *teaching* — workshops/seminars, 1:1 & group
mentoring, consulting — plus partner-delivered software/AI projects; building is
shown as proof, not a done-for-you offer. Capabilities evidenced in source:
data-driven content (`src/lib/data.ts`), newsletter signup (`/api/newsletter`),
live community stats, Instagram feed, Framer-Motion animation throughout.

Every rule below is backed by this source; see `provenance.md` for the
evidence→token mapping.

---

## 1. Visual Theme & Atmosphere

**The feeling:** stepping into a dark photo studio where one warm light is on.
Deep navy backgrounds (`#05121F`) carry the brand's serious, technical weight;
a single orange (`#E88F31`) — pulled straight from the hexagonal light wall in
Filip's studio portrait — is the only hue that gets to shout. Light sections
breathe on white and slate-50 with soft, navy-tinted shadows.

Defining moves, all present in the source:
- **Two-world contrast.** Dark navy "hero/feature" surfaces alternate with light
  white/slate content surfaces. Cards flip between the two: large feature cards
  are navy with white text; standard cards are white with navy text.
- **The accent period.** Headings and the name end with a single orange full
  stop — `Filip Oborník<span class="accent-dot">.</span>`, `Služby na míru.`
  It is the brand's smallest, most repeated signature.
- **Soft, oversized geometry.** Pill buttons, `rounded-2xl`/`3xl` cards,
  blob-masked portrait, decorative concentric arc rings in card corners, and
  SVG **wave separators** between sections.
- **One orchestrated entrance.** The hero portrait "tears open" (spring scale +
  expanding rings + flash) while tech badges burst outward and stat counters
  spring up. Elsewhere motion is quiet: fade-up on scroll, hover lift.
- **Atmosphere, not clipart.** Blurred orange gradient blobs, a faint grid, a
  3%-opacity noise overlay, and an orange glow behind featured media create
  depth — never stock illustration or emoji.

Anti-mood: this is **not** a generic SaaS gradient deck, not beige/cream, not
purple. Orange + near-black navy + white is the whole story.

---

## 2. Color

All values verbatim from `src/app/globals.css`. Tokens live in `colors_and_type.css`.

### Brand — Primary (Orange)
| Token | Hex | Role |
|---|---|---|
| `--color-primary` | `#E88F31` | CTAs, links on hover, accent period, eyebrows, glow, badges |
| `--color-primary-dark` | `#D17A1C` | hover / pressed state on primary buttons |
| `--color-primary-light` | `#F5A54D` | gradient end (`--gradient-text`), soft highlights |

### Brand — Secondary (Deep Navy)
| Token | Hex | Role |
|---|---|---|
| `--color-secondary` | `#05121F` | hero canvas, dark cards, footer, ink/body text |
| `--color-secondary-dark` | `#020A10` | deepest navy, gradient toward black |
| `--color-secondary-light` | `#0A1F33` | raised navy surface, secondary-button hover |

### Surfaces & text
| Token | Hex | Role |
|---|---|---|
| `--background` | `#ffffff` | page background |
| `--foreground` | `#05121F` | body text on light |
| `--text-muted` | `#64748B` | secondary text, captions (slate-500) |
| `--section-alt` | `#F8FAFC` | alternating sections, input fills (slate-50) |
| `--border` | `#E2E8F0` | hairline borders on light (slate-200) |
| `--border-on-dark` | `rgba(255,255,255,.10)` | hairlines & frosted chips on navy |

### Status
`--success #16A34A` (`#4ADE80` on dark) · `--danger #DC2626` (`#F87171` on dark).
Used only for form feedback (newsletter success / error).

### Usage rules
- **One accent.** Orange appears at most twice per viewport — a CTA and an accent
  period/eyebrow. Never tint whole sections orange.
- **Text on navy:** white at full / 70% / 50% / 40% opacity for primary /
  secondary / muted / faint. Don't introduce grey text on navy.
- **Primary buttons on navy** use **navy text on orange** (`text-secondary`), not
  white-on-orange — preserves the warm/dark contrast.
- **Gradients** are reserved: orange→orange-light for `.gradient-text`, and the
  animated orange↔navy↔orange `.gradient-border`. No rainbow or purple gradients.

---

## 3. Typography

Two Google families, loaded with the `latin-ext` subset for Czech diacritics.

| Role | Family | Tokens |
|---|---|---|
| Display / headings | **SUSE** (400–800) | `--font-heading` |
| Body / UI | **Inter** (400–700) | `--font-body` |
| Numerics / IDs | system mono | `--font-mono` (mono index badges, e.g. `01`) |

`h1–h6` always use SUSE; body uses Inter (set globally in `globals.css`).
Never use SUSE for long body copy, and never set Inter as the display face.

### Scale (fluid, mirrors the site's responsive jumps)
| Token | Size | Use |
|---|---|---|
| `--text-hero` | clamp 44→72px | hero `h1` (the name) |
| `--text-5xl` | clamp 40→60px | large display |
| `--text-4xl` | clamp 32→48px | section `h2` |
| `--text-2xl` | 24px | large card titles |
| `--text-xl` | 20px | card titles |
| `--text-lg` | 18px | lead paragraph |
| `--text-base` | 16px | body |
| `--text-sm` | 14px | nav, captions, meta, tags |
| `--text-xs` | 12px | mono index, micro labels |

### Type rules
- **Headlines:** bold/extrabold SUSE, `line-height 1.1`, end with the orange
  accent period or place an orange gradient span on the key word.
- **Eyebrow / kicker:** orange, `--text-sm`, `font-semibold`, `uppercase`,
  `letter-spacing: 0.05em` (e.g. "Jak vám mohu pomoci").
- **Body:** Inter, `--text-lg` for leads / `--text-base` default, `1.5`–`1.65`
  line-height, `--text-muted` on light.
- **Stats:** SUSE bold, `--text-3xl`, animated count-up (`AnimatedCounter`).

---

## 4. Spacing

4px base scale (Tailwind). Density is **generous** — this is marketing, not a
dashboard.

- **Gutters:** `px-4` (16px) mobile → `md:px-8` (32px) desktop.
- **Section rhythm:** `.section-padding` = `py-20` (80px) → `md:py-32` (128px),
  with `px` gutters. Section headers sit in a `max-w-2xl` block with `mb-16`.
- **Container:** `.container-narrow` = `max-w-6xl` (72rem), centered.
- **Card padding:** `p-6` (24px) → `md:p-8` (32px). **Card grid gap:** `gap-4`
  → `md:gap-6`.
- **Stat / CTA groups:** `gap-8` (32px); button rows `gap-4` (16px).

Tokens: `--space-1…--space-32`, `--container` in `colors_and_type.css`.

### Radius
Pills and big soft cards define the system.
| Token | px | Use |
|---|---|---|
| `--radius-full` | pill | nav CTA, hero CTAs, tags, badges, "Nevíte, co vybrat?" tray |
| `--radius-2xl` | 30 | large feature cards (`md:rounded-3xl`) |
| `--radius-xl` | 24 | standard cards (`rounded-2xl`) |
| `--radius-lg` | 16 | section-variant inputs |
| `--radius-md` | 12 | section-variant buttons, mobile menu items |
| `--radius-sm` | 8 | footer-variant inputs, small chips |

### Shadows (soft, navy-tinted — never harsh black)
`--shadow-sm 0 8px 30px /.06` (white cards) · `--shadow-md /.08` (portfolio) ·
`--shadow-lg 0 20px 50px rgba(5,18,31,.12)` (card-lift hover) ·
`--shadow-glow 0 0 60px rgba(232,143,49,.30)` (orange halo) ·
`--shadow-cta` (primary buttons / badges).

---

## 5. Layout & Composition

- **Page model:** single-column scroll of full-width sections, each capped by
  `.container-narrow`. Sections alternate navy ↔ white/slate and are joined by
  **wave separators** (`WaveSeparator`, 4 SVG variants, flippable).
- **Hero:** two-column on `lg` (copy left, blob portrait right); stacked on
  mobile with the portrait on top. Navy canvas with blurred orange blobs +
  faint grid; bottom wave transitions into white.
- **Section header:** left-aligned, `max-w-2xl` — orange uppercase eyebrow →
  SUSE `h2` with accent period → muted lead paragraph.
- **Bento grids:** services use a 1/2/3-col responsive grid where index 0 & 3
  span 2 cols (large navy cards) and index 4 spans full width — deliberate
  asymmetry, not a uniform card wall.
- **Header:** `fixed`, transparent over the hero, switches to
  `bg-white/95 backdrop-blur-md shadow-sm` after 50px scroll; logo fades in on
  scroll. Pill nav links + pill "Kontakt" CTA; Framer-animated mobile drawer.
- **Footer:** navy, compact — newsletter lockup, centered social row, copyright
  + IČO.

### Responsive
Mobile-first. Breakpoints follow Tailwind (`sm 640 · md 768 · lg 1024 · xl 1280`).
Layouts **re-flow**, they don't shrink: hero swaps column order and reveals a
mobile portrait; nav collapses to a drawer; bento spans collapse to one column.
Verify no horizontal scroll at 360 / 390 / 768 / 1024 / 1440.

---

## 6. Components

Documented from `source_examples/`. The applied kit lives in `ui_kits/app/`.

### Buttons
- **Primary (pill):** `bg-primary` → `hover:bg-primary-dark`, **navy text**,
  `rounded-full`, `px-8 py-4` (hero) / `px-5 py-2.5` (nav). Often leads with a
  lucide icon and an `ArrowRight` that slides right on hover (`group-hover:gap-4`).
- **Ghost on navy:** `bg-white/10 hover:bg-white/20 backdrop-blur-sm` + white
  text + `border-white/10`, pill.
- **Secondary (navy):** `bg-secondary hover:bg-secondary-light`, white text, pill.
- Hit targets ≥ 44px. Transition `all var(--dur-base)`.

### Cards
- **Standard (light):** white, `rounded-2xl/3xl`, `--shadow-sm`, `border` hairline,
  `card-lift` on hover. Decorative concentric **arc rings** top-right corner.
- **Feature (navy):** `bg-secondary` white text, optional orange gradient overlay
  on hover; icon tile flips from `bg-white/10` to `bg-primary` on hover.
- **Project card:** navy, tag pills (`bg-white/10`), title → orange on hover,
  hover border `border-primary/30`, mono index badge, image with navy top-fade.
- Icon tile: `w-14 h-14 rounded-2xl`, `bg-primary/10` (light) or `bg-white/10`
  (navy), lucide icon in orange.

### Forms / inputs
- **Section variant:** `bg-section-alt`, `border-gray-200`, `rounded-xl`,
  `py-4`, leading mail icon, `focus:ring-2 ring-primary`. Orange pill submit.
- **Footer variant (on navy):** `bg-white/10`, `border-white/10`, `rounded-lg`,
  white text, white/40 placeholder. Compact orange submit with spinner.
- States: idle → submitting (`Loader2` spin, disabled 50%) → success (green
  check + message) / error (red helper text). Always give async actions a state.

### Tags / chips / badges
Pill, `--text-xs/sm` medium. Light: `bg-primary/10 text-primary` or
`bg-section-alt`. Navy: `bg-white/10 text-white/80`. Floating hero badges:
solid orange (navy text) or frosted white with subtle float animation.

### Navigation
Fixed header (see §5). Eyebrow-style section anchors. Mobile drawer slides/fades
with Framer `AnimatePresence`; items are `rounded-xl` with hover fill.

### Section dividers
`WaveSeparator` — 4 SVG paths, `fillColor` matches the next section, `flip` for
top edges. The hero ships its own taller bottom wave.

### Stats
`AnimatedCounter` — spring count-up when scrolled into view, `suffix` ("+"),
SUSE bold over a faint label.

---

## 7. Motion & Interaction

Powered by Framer Motion; calm by default, one orchestrated hero moment.

- **Entrances:** `opacity/translateY(20–30px)` fade-up, `whileInView` with
  `viewport once`, staggered `delay: index * 0.1`. Eyebrows slide in from `x:-20`.
- **Hero choreography:** portrait spring-scales from 0 with a `-10°` rotate,
  expanding ring "tear" + white flash on image load; tech badges burst from
  center then idle-float; counters spring up. This is the single big flourish.
- **Hover:** `card-lift` (translateY(-4px) + `--shadow-lg`); CTA gap widens and
  `ArrowRight` nudges +1; nav/links shift toward orange; project title → orange.
- **Header:** 300ms cross-fade between transparent and frosted-white on scroll.
- **Looping:** testimonial marquees (40s linear, pause on hover); gradient-border
  sweep (3s); terminal cursor blink / thinking dots on AI-flavoured surfaces.
- **Durations:** `--dur-fast .15s` (color), `--dur-base .3s` (hover/header),
  `--dur-slow .5s` (entrances). Easing `cubic-bezier(.16,1,.3,1)`.
- **Reduced motion:** honour `prefers-reduced-motion` — collapse entrances and
  loops to near-instant (baked into `colors_and_type.css`).

---

## 8. Voice & Brand

- **Language:** Czech (`cs_CZ`), informal-professional, second person ("pomohu
  **vám**"). Localize all UI copy; keep proper tech nouns (AI, vibe coding,
  Claude Code, Next.js) in English.
- **Positioning:** "programátor, který sám staví — ale hlavně **učí**." Building
  is proof; the offer is **školení / mentoring / konzultace**. Copy points to
  workshops, mentoring and consulting — not done-for-you automation delivery.
- **Tone:** warm, plain-spoken, confident, a little playful ("s rozumem").
  Concrete and practical over hype. Honest about AI's limits.
- **Capitalization:** sentence case for UI and most headings; the orange accent
  period is the recurring flourish. Czech sentence case (lowercase after a
  leading capital), as in the source copy.
- **Numbers:** real, sourced stats only (e.g. "23+ klientů", "310+ proškolených
  lidí", "8+ let"). Animate them. Never invent metrics.
- **Identity:** name lockup "Filip Oborník." (orange period); FO monogram
  favicon (navy "FO" + orange dot); sister brand "AI s rozumem".

---

## 9. Anti-patterns

Do **not**:
- ❌ Use purple/violet or beige/cream/peach gradients. The palette is orange +
  deep navy + white/slate only.
- ❌ Flood sections or multiple cards with orange. One accent, ≤ twice per view.
- ❌ Put **white** text on the orange button — primary buttons use **navy** text
  on orange.
- ❌ Use emoji as feature icons in product UI. Use **lucide-react** stroke icons.
  (Emoji appear only inside long-form workshop *content* data, not chrome.)
- ❌ Set Inter as a display face or SUSE as long body copy.
- ❌ Ship square, hard-cornered cards or harsh pure-black shadows — cards are
  `rounded-2xl/3xl` with soft navy-tinted shadows; buttons/tags are pills.
- ❌ Drop the `latin-ext` font subset (Czech diacritics will break).
- ❌ Over-animate. One orchestrated hero moment; everything else is a quiet
  fade-up or hover lift. Always respect `prefers-reduced-motion`.
- ❌ Leave async actions stateless — newsletter/contact flows must show
  loading / success / error.
- ❌ Forget the brand details: the accent period, the wave separators, the navy↔
  white section alternation. Dropping them makes it generic.

## Provenance

Formalized by Open Design from candidate 5c2cd05f-e889-496a-ae45-4dbf6ff6e19f.
