# Daytime Social Club Design System

> Category: Custom
> Surface: mobile-first responsive web app

Vintage social club meets modern mobile app. Warm, cheerful, inviting — deep peacock blue-green primary, golden citrine accent, serif + sans pairing (Playfair Display + DM Sans), illustrated accents. Built for a 25–40 professional audience who take their Saturdays as seriously as their careers.

## Source Context

**Origin:** This design system was authored from a product brief describing a social events app for urban professionals. No linked GitHub repository, Figma file, or existing codebase was provided. The system is original, derived entirely from the creative direction described above.

**Evidence basis:**
- Product brief defining the visual mood (vintage social club meets modern mobile app)
- Typography direction (Playfair Display serif + DM Sans sans-serif)
- Color direction (deep peacock blue-green primary #1C3D48, golden citrine accent #F5D030)
- Audience profile (25–40 urban professionals)
- Interaction pattern requirements (events, chat, member profiles, RSVP)

**Token provenance:** Colors were authored in OKLch color space for perceptual uniformity, then converted to hex for broad tool compatibility. The peacock primary (`#1C3D48`) is a deep, dark teal-blue that reads as both sophisticated and grounded — darker than typical teal to evoke the richness of a members' club interior. The golden citrine accent (`#F5D030`) provides warm, vibrant contrast. Neutral surfaces carry hue 80 (warm undertone) to prevent the cool-clinical feel common in default system greys.

**Typography source:** Playfair Display and DM Sans are both available as open-source Google Fonts. The pairing balances editorial gravitas (serif display) with contemporary readability (geometric sans body).

## 1. Visual Theme & Atmosphere

**Mood:** The intersection of a well-appointed members' club and a polished digital product. Think brass fixtures and velvet upholstery translated into interface language — rich jewel-tone primary, warm cream surfaces, and the confident typography of a printed membership card.

**Product context:** Daytime Social Club — a social/events mobile app for urban professionals. Primary surfaces include event listings, member profiles, RSVP flows, chat/messaging, and discovery feeds. The app should feel like an invitation — warm, personal, exclusive without being exclusionary.

**Atmosphere keywords:** Warm · Cheerful · Inviting · Confident · Refined-casual · Collegial

**Design stance:** Modern functionality with vintage character. The vintage layer lives in typography choices (serif display), warm color temperature, and decorative accents — not in skeuomorphism or retro UI chrome. The interface itself is contemporary: clean grids, generous touch targets, fluid motion.

## 2. Color

### Peacock Palette

| Token | Hex | Role |
|-------|-----|------|
| `--color-peacock` | #1C3D48 | Deep peacock blue-green — brand identity, primary actions |
| `--color-peacock-light` | #2A5A68 | Hover/focus state for peacock |
| `--color-peacock-dark` | #112830 | Active/pressed state |
| `--color-peacock-subtle` | #E4EEF1 | Peacock tint backgrounds |

### Citrine Accent

| Token | Hex | Role |
|-------|-----|------|
| `--color-citrine` | #F5D030 | Golden citrine — highlights, badges, featured items |
| `--color-citrine-on` | #0e1418 | Text on citrine backgrounds |
| `--color-citrine-light` | #FAE060 | Light variant for hover/highlight states |
| `--color-citrine-dark` | #D4B520 | Dark variant for pressed/active states |
| `--color-citrine-subtle` | #FDF5D8 | Subtle tint backgrounds (matches peacock-subtle lightness) |

### Neutral Surfaces

| Token | OKLch | Hex (approx.) | Role |
|-------|-------|----------------|------|
| `--color-bg` | `oklch(97% 0.008 80)` | #F7F3EE | Warm cream background |
| `--color-surface` | `oklch(99% 0.004 80)` | #FDFBF8 | Card/modal surface |
| `--color-surface-elevated` | `oklch(100% 0.002 80)` | #FFFFFF | Elevated surface (sheets, popovers) |
| `--color-fg` | `oklch(22% 0.02 60)` | #2C2520 | Primary text — warm near-black |
| `--color-fg-secondary` | `oklch(45% 0.015 60)` | #6B5E54 | Secondary text |
| `--color-fg-tertiary` | `oklch(60% 0.01 60)` | #9A8F86 | Tertiary/placeholder text |
| `--color-border` | `oklch(88% 0.01 80)` | #E2DCD5 | Default borders |
| `--color-border-subtle` | `oklch(92% 0.006 80)` | #EDE9E3 | Subtle dividers |

### Semantic / Status

| Token | Hex | Role |
|-------|-----|------|
| `--color-success` | #5aaa7a | Confirmed, available |
| `--color-warning` | #d4a84a | Warnings, limited spots |
| `--color-error` | #cc4444 | Errors, cancellations |
| `--color-info` | #6a8aaa | Informational |

### Dark Theme Tokens

| Token | OKLch | Role |
|-------|-------|------|
| `--color-bg-dark` | `oklch(18% 0.015 195)` | Dark mode background |
| `--color-surface-dark` | `oklch(22% 0.02 195)` | Dark mode card surface |
| `--color-fg-dark` | `oklch(92% 0.008 80)` | Dark mode primary text |
| `--color-fg-secondary-dark` | `oklch(70% 0.01 80)` | Dark mode secondary text |
| `--color-border-dark` | `oklch(30% 0.02 195)` | Dark mode borders |

## 3. Typography

### Font Stacks

| Role | Family | Fallback Stack |
|------|--------|----------------|
| Display / Headlines | Playfair Display | `'Playfair Display', 'Iowan Old Style', Georgia, serif` |
| Body / UI | DM Sans | `'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif` |
| Mono / Data | JetBrains Mono | `'JetBrains Mono', ui-monospace, Menlo, monospace` |

### Type Scale

| Token | Size | Weight | Line-height | Use |
|-------|------|--------|-------------|-----|
| `--type-display-xl` | clamp(36px, 5vw, 56px) | 700 | 1.1 | Hero/splash headlines |
| `--type-display-lg` | clamp(28px, 4vw, 40px) | 700 | 1.15 | Section headings |
| `--type-display-md` | clamp(22px, 3vw, 28px) | 600 | 1.2 | Card titles, screen headers |
| `--type-heading` | 20px | 600 | 1.3 | Subsection heads |
| `--type-body-lg` | 17px | 400 | 1.5 | Lead paragraphs |
| `--type-body` | 15px | 400 | 1.5 | Default body text |
| `--type-body-sm` | 13px | 400 | 1.4 | Captions, metadata |
| `--type-label` | 12px | 500 | 1.3 | Badges, overlines, tabs |
| `--type-mono` | 13px | 400 | 1.5 | Codes, timestamps |

### Typography Rules

- Display text uses Playfair Display (serif) — never DM Sans for headlines larger than 20px
- Body, buttons, labels, navigation all use DM Sans (sans-serif)
- Letter-spacing: display -0.02em; body normal; labels +0.04em (uppercase)
- Overlines/kickers: DM Sans, uppercase, 500 weight, `--color-peacock`, letter-spacing +0.06em
- Maximum body line width: 65ch
- Paragraph spacing: 1em between paragraphs

## 4. Spacing

### Scale (base: 4px)

| Token | Value | Use |
|-------|-------|-----|
| `--space-1` | 4px | Tight gaps (icon-to-label) |
| `--space-2` | 8px | Inline padding, small gaps |
| `--space-3` | 12px | Default component internal padding |
| `--space-4` | 16px | Standard gap between elements |
| `--space-5` | 20px | Card internal padding |
| `--space-6` | 24px | Section padding on mobile |
| `--space-8` | 32px | Generous section spacing |
| `--space-10` | 40px | Large section breaks |
| `--space-12` | 48px | Page-level vertical rhythm |
| `--space-16` | 64px | Hero/breathing room |
| `--space-20` | 80px | Major section separation |

### Border Radius

| Token | Value | Use |
|-------|-------|-----|
| `--radius-sm` | 6px | Badges, small pills |
| `--radius-md` | 12px | Buttons, inputs |
| `--radius-lg` | 16px | Cards, panels |
| `--radius-xl` | 24px | Bottom sheets, modals |
| `--radius-full` | 9999px | Avatars, circular buttons |

### Shadows

| Token | Value | Use |
|-------|-------|-----|
| `--shadow-sm` | `0 1px 3px oklch(22% 0.02 60 / 0.06)` | Subtle lift |
| `--shadow-md` | `0 4px 12px oklch(22% 0.02 60 / 0.08)` | Cards, elevated |
| `--shadow-lg` | `0 12px 32px oklch(22% 0.02 60 / 0.12)` | Modals, popovers |
| `--shadow-glow` | `0 0 0 4px rgba(28, 61, 72, 0.15)` | Focus ring |

## 5. Layout & Composition

### Grid System

- **Mobile (< 640px):** Single column, 16px side padding, 12px gaps
- **Tablet (640–1024px):** 2-column grid, 24px side padding, 16px gaps
- **Desktop (> 1024px):** Max-width 1200px, centered, 3–4 columns, 24px gaps

### App Shell Structure

```
┌─────────────────────────────┐
│  Status Bar                 │
├─────────────────────────────┤
│  Navigation Header          │
│  (back, title, actions)     │
├─────────────────────────────┤
│                             │
│  Content Area               │
│  (scrollable)               │
│                             │
│                             │
├─────────────────────────────┤
│  Tab Bar / Bottom Nav       │
│  (Home, Events, Chat,      │
│   Members, Profile)         │
└─────────────────────────────┘
```

### Information Density

- **Mobile:** Comfortable density, generous touch targets (min 44px), clear hierarchy
- **Tablet/Desktop:** Medium density, tighter grids but same generous whitespace within cards
- **Lists:** 64–72px row height for member/event items; 48px for compact lists

### Navigation Pattern

- Bottom tab bar with 5 items: Home, Events, Chat, Members, Profile
- Top bar: contextual back, screen title (Playfair Display), action icons
- Sheets/modals slide up from bottom on mobile; centered modal on desktop
- Pull-to-refresh on feeds

## 6. Components

### Buttons

| Variant | Background | Text | Border | Radius |
|---------|-----------|------|--------|--------|
| Primary | `--color-peacock` | white | none | `--radius-md` |
| Primary hover | `--color-peacock-light` | white | none | `--radius-md` |
| Secondary | transparent | `--color-peacock` | 1.5px `--color-peacock` | `--radius-md` |
| Ghost | transparent | `--color-fg` | none | `--radius-md` |
| Citrine accent | `--color-citrine` | `--color-citrine-on` | none | `--radius-md` |
| Disabled | `--color-border` | `--color-fg-tertiary` | none | `--radius-md` |

- Height: 48px (large), 40px (default), 32px (small)
- Padding: 0 24px (large), 0 20px (default), 0 16px (small)
- Font: DM Sans, 500 weight, 15px (default)
- Minimum width: 120px for text buttons, 40px for icon-only

### Cards

- Background: `--color-surface`
- Border: 1px `--color-border-subtle`
- Radius: `--radius-lg`
- Shadow: `--shadow-sm` at rest, `--shadow-md` on hover
- Padding: `--space-5` (20px)
- Event cards: full-bleed image top (aspect 16:9), content below
- Event card image gradient: `peacock-light` → `peacock` (subtle dark-range shift); never gradient from `peacock-subtle` or white into `peacock`
- Event card date/metadata text: `--color-peacock` (not citrine — yellow on light surfaces is illegible)
- Member cards: avatar left (48px circle), name/role right

### Forms / Inputs

- Height: 48px
- Background: `--color-surface`
- Border: 1.5px `--color-border`
- Radius: `--radius-md`
- Padding: 0 16px
- Focus: border `--color-peacock`, shadow `--shadow-glow`
- Label: DM Sans 13px/500, positioned above, 4px gap
- Error: border and label `--color-error`
- Placeholder: `--color-fg-tertiary`

### Navigation

- **Tab bar:** 56px height, `--color-surface-elevated` background, shadow-sm top border. Active icon: `--color-peacock`. Inactive: `--color-fg-tertiary`.
- **Top header:** 56px height, transparent or `--color-surface`. Title: Playfair Display 20px/600.
- **Segment control:** Pill-shaped, `--color-bg` background, active segment `--color-surface` with shadow-sm.

### Avatars

- Sizes: 32px (compact), 40px (default), 48px (list), 64px (profile), 96px (hero)
- Shape: circular (`--radius-full`)
- Border: 2px `--color-surface` (when overlapping)
- Fallback: initials on `--color-peacock-subtle` in DM Sans 500

### Badges / Tags

- Background: `--color-peacock-subtle` or `--color-citrine-subtle`
- Text: `--color-peacock` or `--color-citrine-dark` (never raw citrine as text on light surfaces)
- Radius: `--radius-sm`
- Padding: 4px 8px
- Font: `--type-label`, uppercase

### Illustrated Accents

- Decorative elements use organic, hand-drawn-feeling SVG illustrations
- Line weight: 1.5–2px stroke
- Colors: primary palette + warm accents only
- Usage: empty states, onboarding, section dividers (sparingly)
- Never as functional icons — keep those simple and geometric

## 7. Motion & Interaction

### Transitions

| Property | Duration | Easing | Use |
|----------|----------|--------|-----|
| Color, opacity | 150ms | ease-out | Hover/focus states |
| Transform (small) | 200ms | cubic-bezier(0.2, 0, 0, 1) | Button press, card lift |
| Layout (sheet) | 350ms | cubic-bezier(0.32, 0.72, 0, 1) | Bottom sheets, modals |
| Page transition | 300ms | cubic-bezier(0.2, 0, 0, 1) | Screen navigation |

### Interaction States

- **Hover:** Subtle lift (`translateY(-1px)`) + shadow-md on cards; color shift on buttons
- **Active/Pressed:** Scale(0.97) on buttons; darken background 10%
- **Focus:** `--shadow-glow` ring (4px spread, primary at 15% alpha)
- **Loading:** Skeleton screens with shimmer animation (1.5s, infinite, `--color-border-subtle` → `--color-bg` → `--color-border-subtle`)
- **Pull-to-refresh:** Spring-like overscroll indicator in primary color

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
}
```

## 8. Voice & Brand

### Tone

- **Warm and welcoming** — like a great host introducing you to the room
- **Confident but not exclusive** — club-worthy, never elitist
- **Crisp and direct** — professionals don't need filler
- **Lightly playful** — a Saturday afternoon spirit, not a Monday morning

### Copy Guidelines

- Headlines: short, specific, active voice ("This Saturday, sunset cocktails on the rooftop")
- Body: 2 sentences max per block on mobile
- CTAs: action-first ("RSVP Now", "Join the Table", "See Who's Going")
- Empty states: encouraging + specific about what to do next
- Error states: honest, warm, solution-oriented
- Capitalization: Title Case for navigation/tabs, Sentence case for body/descriptions
- Never: corporate jargon, passive voice in CTAs, exclamation marks in error messages

### Brand Voice Examples

- ✓ "Your next great Saturday starts here"
- ✓ "12 members are already going — save your spot"
- ✗ "Welcome to our exclusive community platform experience!"
- ✗ "No events found. Please try again later."
- ✓ "Nothing on the calendar yet. Why not host something?"

## 9. Anti-patterns

### Visual

- ❌ Cool/blue-grey neutrals — always use warm-toned neutrals
- ❌ Sharp 0px border-radius on cards — minimum 12px
- ❌ Gradient backgrounds (except subtle, purposeful use on hero moments)
- ❌ Card image gradients that start from white/subtle and fade to dark — keep gradients within a narrow tonal range (e.g. peacock-light → peacock)
- ❌ Citrine (#F5D030) as text color on light backgrounds — fails WCAG contrast; use `--color-citrine-dark` for text, reserve raw citrine for backgrounds and badges only
- ❌ Neon or high-chroma accent pairings — keep accents grounded and warm
- ❌ Thin 1px borders everywhere — use subtle backgrounds or generous spacing to separate
- ❌ Dark mode as just "invert colors" — dark mode should feel like an evening club (deep teal tones, not pure black)
- ❌ Stock photography that feels corporate — prefer illustrated accents or real community photography
- ❌ More than 2 color roles on one screen (peacock + citrine is the budget)

### Interaction

- ❌ Infinite scroll without clear section breaks
- ❌ Modals for simple confirmations — use inline states
- ❌ Auto-playing anything without user consent
- ❌ Hiding primary navigation behind hamburger menus on mobile
- ❌ Toast notifications that disappear before reading (min 4s)

### Typography

- ❌ Playfair Display below 18px — it's a display face, not body
- ❌ More than 3 type sizes on one screen
- ❌ Centered body text longer than 2 lines
- ❌ All-caps for anything longer than 3 words
- ❌ DM Sans as a display face for hero headlines — use Playfair there

## Package Navigation

This design system is part of a reusable Claude Design skill package. Related files:

- `SKILL.md` — Agent skill entry with YAML frontmatter, usage guidance, and design system highlights grounded in source evidence
- `README.md` — Package guide with product context, source references, package contents, preview manifest, and reuse workflow
- `colors_and_type.css` — CSS token implementation (import this in every artifact)
- `preview/*.html` — 10 focused review cards demonstrating individual token/component categories
- `ui_kits/app/` — Applied interface kit with 7 React components composing a social events app
- `ui_kits/app/README.md` — Kit documentation: applied kit structure, component files, usage workflow, design notes, and source basis
- `context/source-context.md` — Setup provenance and evidence inventory

## Provenance

Formalized by Open Design from candidate 40f09c46-f088-4280-b2b5-2a31c88015e7.
