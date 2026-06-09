# Applied UI Kit — Filip Oborník

A runnable React composition of the real product surfaces from
**filipobornik.cz**, built entirely on the design-system tokens. Open
`index.html` in a browser (it needs a network connection to fetch React + Babel
from unpkg, and to load the SUSE/Inter web fonts) to see the composed landing
page render and behave.

This kit is the **applied** half of the package: where `DESIGN.md` and the
`preview/*` cards document the system in isolation, this kit shows the tokens
assembled into a believable product screen with working interactions.

## Structure

```
ui_kits/app/
├── index.html              # runnable entry — mounts <App/> into #root
├── kit.css                 # component styles (layer 2), all token-driven
├── README.md               # this file
└── components/
    ├── App.jsx             # shell — composes every role into one surface
    ├── Header.jsx          # fixed nav, transparent→frosted on scroll
    ├── Hero.jsx            # navy canvas, blob portrait, badges, stat count-up, wave
    ├── ServicesGrid.jsx    # asymmetric service bento (feature + standard cards)
    ├── ProjectRail.jsx     # portfolio of navy project cards
    ├── NewsletterCard.jsx  # interactive form: idle→submitting→success/error
    └── Footer.jsx          # navy footer: mini newsletter, socials, IČO
```

## The three layers

1. **`../../colors_and_type.css`** — design tokens (color, type, spacing, radius,
   shadow, motion) + the Google-fonts binding for SUSE + Inter. **Required first.**
2. **`kit.css`** — component visual rules. Every value references a `var(--…)`
   token from layer 1; nothing is hard-coded.
3. **`components/*.jsx`** — markup + behavior only. Each file declares its
   component and assigns it to a browser global (`window.Header`, `window.Hero`,
   …); `App.jsx` sets `window.App = App`.

## How it boots (entry contract)

`index.html` follows the Claude Design UI-kit entry contract:

1. Loads **React 18.3.1**, **ReactDOM 18.3.1**, and **Babel standalone 7.29.0**.
2. Loads `../../colors_and_type.css` then `kit.css`.
3. Creates `<div id="root">`.
4. Loads each `components/*.jsx` as `type="text/babel"` — **children before
   `App.jsx`**, so `App.jsx`'s `const { Header, … } = window;` resolves.
5. Renders: `ReactDOM.createRoot(document.getElementById('root')).render(<App/>)`.

Because every component exposes a `window.*` global, you can also drop any single
file into another Babel page and use it standalone.

## Usage workflow

- **Reuse a pattern:** copy the component file you need plus the relevant
  `kit.css` block; keep `colors_and_type.css` as the token source so it stays
  on-brand.
- **Restyle:** change a token in `colors_and_type.css` (e.g. `--color-primary`)
  and the whole kit re-skins — buttons, badges, focus rings, glows all follow.
- **Extend:** add a new `components/Foo.jsx` that sets `window.Foo`, add its
  `<script type="text/babel" src="components/Foo.jsx">` **before** `App.jsx`,
  and render it inside `App`.

## Design notes (decisions worth keeping)

- **Two-world contrast.** Hero / feature cards / footer are navy; content
  sections are white & slate-50. Cards flip palette to signal hierarchy.
- **The accent period.** Every section heading and the logo end in an orange
  `.dot` — the brand's smallest recurring signature.
- **One accent, used sparingly.** Orange appears as the CTA + the accent
  period/eyebrow, never as a section wash.
- **Real interaction, not a screenshot.** `Header` reacts to scroll;
  `NewsletterCard` runs a full validate → submit → success/error state machine;
  `Hero` counts its stats up on mount; cards lift and nudge their arrows on hover.
- **Reduced motion** is respected via the rule baked into `colors_and_type.css`.

## Source basis

Each component mirrors a real file from the production codebase (preserved under
`../../source_examples/` and `../../context/local-code/personal-web-app/files/`):

| Kit component | Source component |
|---|---|
| `Header.jsx` | `layout/Header.tsx` |
| `Hero.jsx` | `sections/Hero.tsx` + `ui/AnimatedCounter.tsx` + `ui/WaveSeparator.tsx` |
| `ServicesGrid.jsx` | `sections/Services.tsx` + `lib/data.ts` (`services`) |
| `ProjectRail.jsx` | `projects/ProjectCard.tsx` + `lib/data.ts` (`projectItems`) |
| `NewsletterCard.jsx` | `ui/NewsletterForm.tsx` (section variant) |
| `Footer.jsx` | `layout/Footer.tsx` |

The original site is Next.js 16 + React 19 + Tailwind v4 + Framer Motion. This
kit uses plain React 18 + CSS so it runs standalone in a browser without a build
step; the Framer entrance choreography is simplified to CSS transitions and a
lightweight count-up, while the visual system stays 1:1 with the tokens.
