# Daytime Social Club — Design System Package

> Reusable Claude Design package · Category: Custom · Surface: mobile-first responsive web app

## Product Context

**Product:** Daytime Social Club — a mobile-first social events application for urban professionals aged 25–40. The app enables members to discover curated social events, RSVP, message other members, browse a community directory, and manage their membership profile.

**Design stance:** Modern functionality with vintage character. The vintage layer lives in typography (serif display headings), warm color temperature, and organic illustrated accents — not in skeuomorphism or retro UI chrome. The interface itself is contemporary: clean grids, generous touch targets, fluid motion.

**Primary UI surfaces:** Home dashboard, event feed, event detail/RSVP, member directory, 1:1 chat messaging, user profile.

**Target audience:** Urban professionals aged 25–40 who value curated social experiences — people who take their Saturdays as seriously as their careers.

**Visual identity:** Deep peacock blue-green primary (#1C3D48), warm cream surfaces (#F7F3EE), golden citrine accent (#F5D030) with full interaction states, Playfair Display serif for display headlines, DM Sans for body/UI. Warm, cheerful, inviting, confident, refined-casual.

## Source References

**Source type:** Brief-authored design system (no linked external source code)

**Evidence provenance file:** `context/source-context.md`

This design system was created from a product brief collected at project setup. No GitHub repository, Figma file, local code folder, or binary brand assets were linked. All tokens, rules, and components are original creative work derived from the brief.

**Product brief (from `context/source-context.md`):**

> "Vintage social club meets modern mobile app. Warm, cheerful, inviting — deep peacock green-blue primary, serif + sans pairing (Playfair Display + DM Sans), illustrated accents. Built for a 25–40 professional audience who take their Saturdays as seriously as their careers."

**Linked sources inventory (all absent):**

| Source type | Status | Location |
|-------------|--------|----------|
| GitHub Repositories | None linked | — |
| Local Code Folders | None linked | — |
| Figma Files | None selected | — |
| Brand Assets | None uploaded | — |
| Font Files | None provided | Google Fonts CDN |
| Build/Runtime Assets | None captured | — |
| Source Examples | None captured | — |

## Package Contents

```
vintage-social-club-design-system/
├── README.md                          ← This package guide
├── SKILL.md                           ← Agent skill entry (YAML frontmatter + reuse sections)
├── DESIGN.md                          ← Canonical design rules (9 sections, ~400 lines)
├── colors_and_type.css                ← CSS tokens + Google Fonts + dark theme + utilities
├── context/
│   └── source-context.md              ← Setup provenance, review contract
├── preview/
│   ├── colors-primary.html
│   ├── colors-theme-light.html
│   ├── colors-theme-dark.html
│   ├── typography-specimens.html
│   ├── spacing-tokens.html
│   ├── spacing-radius.html
│   ├── components-buttons.html
│   ├── components-inputs.html
│   ├── components-cards.html
│   └── brand-assets.html
└── ui_kits/
    └── app/
        ├── index.html                 ← Runnable React entry point
        ├── README.md                  ← Kit documentation
        └── components/
            ├── App.jsx
            ├── Sidebar.jsx
            ├── EventsList.jsx
            ├── EventDetail.jsx
            ├── ChatArea.jsx
            ├── InputBar.jsx
            └── MemberCard.jsx
```

**Directories absent in this brief-based system:**

- `assets/` — No binary brand assets were uploaded during setup
- `build/` — No runtime/installer icons captured (no source repository linked)
- `fonts/` — No local font files (Playfair Display + DM Sans served via Google Fonts CDN)
- `source_examples/` — No source codebase linked (components are original in `ui_kits/app/components/`)

## Preview Manifest

Each preview card is a self-contained HTML file that loads `../../colors_and_type.css` and renders one focused token or component category. These appear in the Design System review tab.

| Path | What reviewers should inspect | Source-backed tokens/components demonstrated |
|------|-------------------------------|---------------------------------------------|
| `preview/colors-primary.html` | Deep peacock at 4 lightness levels; golden citrine accent with light/dark/subtle states; 4 semantic status colors (success/warning/error/info) | `--color-peacock`, `--color-peacock-light`, `--color-peacock-dark`, `--color-peacock-subtle`, `--color-citrine`, `--color-citrine-light`, `--color-citrine-dark`, `--color-citrine-subtle`, `--color-success`, `--color-warning`, `--color-error`, `--color-info` |
| `preview/colors-theme-light.html` | Warm cream background, card/modal surfaces, 3-level text hierarchy (fg/secondary/tertiary), border and divider tokens, elevated surface | `--color-bg`, `--color-surface`, `--color-surface-elevated`, `--color-fg`, `--color-fg-secondary`, `--color-fg-tertiary`, `--color-border`, `--color-border-subtle` |
| `preview/colors-theme-dark.html` | Teal-toned dark surfaces (hue 195, not grey/black); text readability; component rendering with `.dark-theme` class | `--color-bg-dark`, `--color-surface-dark`, `--color-fg-dark`, `--color-fg-secondary-dark`, `--color-border-dark` |
| `preview/typography-specimens.html` | Full type scale from display-xl (56px) to label (12px); Playfair Display for display headings; DM Sans for body; overline/kicker uppercase style; line-height and spacing | `--type-display-xl` through `--type-mono`, `--font-display`, `--font-body`, `--font-mono` |
| `preview/spacing-tokens.html` | 4px-base spacing scale showing all 11 values (4px to 80px); visual proportions; labeled usage contexts | `--space-1` through `--space-20` |
| `preview/spacing-radius.html` | 5 border-radius variants (sm 6px through full 9999px); 4 shadow elevations (sm/md/lg/glow); focus ring demo | `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-xl`, `--radius-full`, `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-glow` |
| `preview/components-buttons.html` | 5 button variants (primary/secondary/ghost/warm-accent/disabled) × 3 sizes (large 48px/default 40px/small 32px); icon-only buttons; hover, active, focus, disabled states | Button component from DESIGN.md §6 |
| `preview/components-inputs.html` | Text fields, select dropdowns, textareas, toggle switches; default, focus (glow ring), error (red border), disabled states; label + placeholder styling | Input/Form component from DESIGN.md §6 |
| `preview/components-cards.html` | Event cards with full-bleed image + content; member cards with avatar + info; compact list items; hover translateY lift + shadow elevation; badge variants | Card, Avatar, Badge components from DESIGN.md §6 |
| `preview/brand-assets.html` | Wordmark in light/dark/reversed variants; circular monogram app icon; repeating brand pattern tile; illustration style guide (organic lines, 1.5–2px stroke, primary+accent palette) | CSS/SVG brand identity from DESIGN.md §1 + color tokens |

## Preserved Assets, Fonts, and Build Artifacts

**Fonts:**
- Playfair Display (weights 400–900): loaded via `@import` in `colors_and_type.css` from Google Fonts CDN
- DM Sans (weights 100–1000): loaded via `@import` in `colors_and_type.css` from Google Fonts CDN
- No local font files preserved — both typefaces are open-source Google Fonts

**Brand assets:**
- No binary source assets were provided during setup (no files uploaded)
- Brand identity (wordmarks, monogram, pattern) is implemented as CSS/SVG in `preview/brand-assets.html`
- Wordmark: Playfair Display 700 in `--color-peacock`; Monogram: circular `--color-peacock` bg + white initial

**Build/runtime artifacts:**
- No `build/` directory exists — no source repository or installer/runtime icons were captured
- If a source repo is linked in the future, preserve runtime icons under `build/` per Claude Design conventions

**Source examples:**
- No `source_examples/` directory exists — no external codebase was linked
- Component implementation patterns live in `ui_kits/app/components/` as original work

## UI Kit: `ui_kits/app/`

A runnable applied interface kit with 7 React components composed into a social events app shell. Demonstrates all tokens, component patterns, and interaction states from DESIGN.md.

**Entry:** `ui_kits/app/index.html` loads React 18 + Babel standalone from CDN, imports `../../colors_and_type.css`, loads each `.jsx` component from `components/`, and renders `<App />` into `#root`.

**Components (7):**

| File | Component | Role |
|------|-----------|------|
| `App.jsx` | `App` | Root shell — 5-tab routing, state management, view composition |
| `Sidebar.jsx` | `Sidebar` | Navigation — brand wordmark, tab items, user avatar |
| `EventsList.jsx` | `EventsList` | Event feed — card grid with Featured/Almost Full badges |
| `EventDetail.jsx` | `EventDetail` | Event detail — RSVP button, attendees, hero image |
| `ChatArea.jsx` | `ChatArea` | Message thread — sent/received bubbles, timestamps |
| `InputBar.jsx` | `InputBar` | Chat composer — input field, send action, typing state |
| `MemberCard.jsx` | `MemberCard` | Member item — avatar, name, role, badge variant |

**Documentation:** See `ui_kits/app/README.md` for component roles, states, usage workflow, design notes, and source basis.

## Reuse Workflow

### For agents generating artifacts with this design system

**Step 1 — Read the package (mandatory):**

1. `README.md` — Product context, file layout, preview locations
2. `DESIGN.md` — All 9 design rule sections (color §2, type §3, spacing §4, layout §5, components §6, motion §7, voice §8, anti-patterns §9)
3. `colors_and_type.css` — Token implementation to import
4. `preview/*.html` — Visual specimens for reference
5. `ui_kits/app/` — Composed usage example
6. `context/source-context.md` — Provenance and evidence basis

**Step 2 — Import tokens into your artifact:**

```html
<link rel="stylesheet" href="colors_and_type.css">
```

**Step 3 — Apply design rules:**

- Use `var(--color-peacock)` (#1C3D48) for actions and brand moments
- Use Playfair Display (`var(--font-display)`) for display headlines ≥18px
- Use DM Sans (`var(--font-body)`) for body, buttons, labels, nav
- Use 4px-base spacing (`var(--space-1)` through `var(--space-20)`)
- Use `var(--radius-lg)` (16px) for cards, `var(--radius-md)` (12px) for buttons/inputs
- Apply `var(--shadow-glow)` for focus rings on interactive elements

**Step 4 — Respect anti-patterns (DESIGN.md §9):**

- ❌ Cool/blue-grey neutrals — always warm hue 80
- ❌ Playfair Display below 18px
- ❌ DM Sans for hero headlines
- ❌ 0px card radius
- ❌ More than 2 accent colors per screen
- ❌ Grey/black dark mode — teal-toned only

### For human reviewers

1. Open `preview/*.html` cards in the Design System tab to audit individual token categories
2. Open `ui_kits/app/index.html` to verify composed interface
3. Cross-reference `DESIGN.md` §9 anti-patterns for compliance
4. Verify dark mode in `preview/colors-theme-dark.html` (teal-toned, not grey)
5. Check type pairing in `preview/typography-specimens.html` (Playfair ≥18px, DM Sans body)

### Review checklist

| Step | What to check | Pass criteria |
|------|--------------|---------------|
| 1 | `preview/colors-primary.html` | Peacock reads deep+saturated; citrine is distinct warm accent; status colors clear |
| 2 | `preview/colors-theme-dark.html` | Surfaces are teal-toned hue 195 (not grey/black); text readable |
| 3 | `preview/typography-specimens.html` | Playfair Display loads for ≥18px headlines; DM Sans for body; scale correct |
| 4 | `preview/components-buttons.html` | 5 variants render with correct color/radius/height; states visible |
| 5 | `ui_kits/app/index.html` | App shell mounts; sidebar, events, chat render; tokens applied |
| 6 | `DESIGN.md` cross-check | Token values in CSS match specs; no anti-pattern violations |
