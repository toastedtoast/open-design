---
name: ozo-afternoon-club
description: Daytime Social Club design system — deep peacock #1C3D48, Playfair Display + DM Sans, warm cream surfaces, golden citrine #F5D030 accent for social events apps targeting 25-40 urban professionals.
user-invocable: true
---

# Daytime Social Club Design System

This is a reusable Claude Design skill package that equips agents to generate artifacts with a warm, vintage-modern social club aesthetic. Every token and rule in this system is grounded in source evidence from the product brief documented in `context/source-context.md`. The system targets the Daytime Social Club — a social events mobile app for urban professionals aged 25–40.

## What is inside

This skill package provides everything needed to generate design-system-compliant artifacts without additional research. The core design truth lives in `DESIGN.md` (9 comprehensive sections covering every design decision from color science to voice guidelines), implemented as importable CSS tokens in `colors_and_type.css` (30+ custom properties with Google Fonts loading), and demonstrated across 10 focused preview cards in `preview/` and a fully-composed 7-component React application in `ui_kits/app/`.

The preview cards each isolate one design concern for focused review: primary palette and accent colors (`preview/colors-primary.html`), light theme surfaces and text hierarchy (`preview/colors-theme-light.html`), teal-toned dark mode (`preview/colors-theme-dark.html`), the complete type scale from display-xl to label (`preview/typography-specimens.html`), the 4px spacing system (`preview/spacing-tokens.html`), border radii and shadow elevations (`preview/spacing-radius.html`), button variants in all sizes and states (`preview/components-buttons.html`), form inputs with focus/error/disabled states (`preview/components-inputs.html`), event and member card patterns (`preview/components-cards.html`), and brand identity marks (`preview/brand-assets.html`).

The applied UI kit (`ui_kits/app/`) composes the design system into a realistic product shell: `App.jsx` manages 5-tab routing, `Sidebar.jsx` renders brand navigation, `EventsList.jsx` shows a card feed, `EventDetail.jsx` demonstrates RSVP flows, `ChatArea.jsx` renders message threads, `InputBar.jsx` handles text composition, and `MemberCard.jsx` shows directory items. The kit's `index.html` loads React 18 + Babel + tokens and mounts the composed app.

Source provenance is in `context/source-context.md`. This is a brief-authored system — no `assets/`, `build/`, `fonts/`, or `source_examples/` directories exist because no external repository or binary assets were linked.

## Source context

The design system's evidence basis is the product brief collected at project creation and documented in `context/source-context.md`. No external source code, GitHub repository, Figma file, local code folder, or binary brand assets were available during creation. This means every design decision was authored from the brief's creative direction rather than extracted from existing implementation.

The product brief states: "Vintage social club meets modern mobile app. Warm, cheerful, inviting — deep peacock green-blue primary, serif + sans pairing (Playfair Display + DM Sans), illustrated accents. Built for a 25–40 professional audience who take their Saturdays as seriously as their careers."

From this brief, the following token derivations were made (each grounded in specific phrase evidence):

The phrase "deep peacock green-blue primary" led to `--color-peacock: #1C3D48` — a deep dark teal-blue that reads as sophisticated and grounded like a members' club interior. The phrase "warm, cheerful, inviting" produced the warm neutral system: `--color-bg: #F7F3EE` at oklch(97% 0.008 80) carrying hue 80 warmth instead of the clinical grey that hue 240+ produces. The explicit phrase "serif + sans pairing (Playfair Display + DM Sans)" directly determined the typography: `--font-display` (Playfair Display for display headlines ≥18px) and `--font-body` (DM Sans for all body, UI, and button text). The phrase "modern mobile app" informed the interaction model: 4px spacing grid, 44px minimum touch targets, generous 12–16px card radii, bottom tab navigation. The phrase "illustrated accents" established the brand mark direction: organic SVG illustrations with 1.5–2px stroke weight using only peacock and citrine palette colors.

No linked sources exist: no GitHub repos, no local code folders, no Figma files, no uploaded assets, no font files, no build/runtime assets, no source examples. The `context/source-context.md` file confirms this inventory.

## When to use

Load this skill when the project calls for a social club, community, membership, or events application aesthetic. It works for mobile-first responsive web products targeting 25–40 urban professionals who value curated experiences. The peacock (#1C3D48) + citrine (#F5D030) + warm-cream palette and Playfair Display + DM Sans typography pairing define its visual identity. Use it for any project where this system is set as the active design system.

Do not use this skill for enterprise dashboards, developer tools, brutalist/experimental designs, cool-toned or monochrome products, or any project with its own established brand identity system that conflicts with the warm vintage-modern direction.

## How to use

Before generating any artifact, agents must read the package files in this order: first `README.md` for product context and package layout, then `DESIGN.md` for all 9 sections of authoritative design rules (paying special attention to §6 Components and §9 Anti-patterns), then `colors_and_type.css` to understand the token implementation that every artifact must import. After that, review `preview/*.html` for visual specimens and `ui_kits/app/` for a composed usage example. Finally check `context/source-context.md` for provenance, and verify whether `assets/`, `build/`, `fonts/`, or `source_examples/` contain preserved files (they don't in this brief-based system, but future systems may).

Every generated artifact must include: `<link rel="stylesheet" href="colors_and_type.css">`. This single import provides Google Fonts (Playfair Display 400–900, DM Sans 100–1000), 30+ CSS custom properties, the `.dark-theme` class, utility classes, and base resets.

The essential tokens are: `var(--color-peacock)` #1C3D48 for actions and brand, `var(--color-citrine)` #F5D030 golden citrine for highlights/badges/featured items (with `--on` #0e1418, `--hover` #FAE060, `--active` #D4B520, `--muted` rgba(245,208,48,0.15) states), `var(--color-bg)` #F7F3EE for backgrounds, `var(--font-display)` Playfair Display serif for headlines ≥18px only, `var(--font-body)` DM Sans sans-serif for all body and UI text, `var(--space-1)` through `var(--space-20)` for the 4px spacing grid, `var(--radius-lg)` 16px for cards, and `var(--shadow-glow)` for focus rings.

Anti-patterns from DESIGN.md §9 are non-negotiable: never use cool/blue-grey neutrals (always warm hue 80), never set Playfair Display below 18px, never use DM Sans for hero headlines (use Playfair), never set card border-radius below 12px, never use more than 2 accent colors on one screen, and never make dark mode grey/black (must be teal-toned at hue 195).

## Design system highlights

The following characteristics distinguish this system. Each is grounded in source evidence from `context/source-context.md` and implemented in `DESIGN.md` + `colors_and_type.css`:

The primary color `--color-peacock: #1C3D48` delivers a deep dark teal-blue that feels sophisticated and club-like — grounded in the brief's instruction for "deep peacock green-blue primary." The warm cream background `--color-bg: #F7F3EE` at oklch(97% 0.008 80) with its hue-80 warmth creates the "cheerful, inviting" atmosphere the brief requests while avoiding the clinical feel of neutral grey foundations. The golden citrine accent `--color-citrine: #F5D030` provides vibrant warm contrast to the cool peacock for badges, featured markers, and highlights — with a full interaction state set (hover #FAE060, active #D4B520, muted at 15% alpha, and dark-on-color #0e1418 for text legibility). Semantic status colors use desaturated tones that harmonize with the warm palette: success #5aaa7a, warning #d4a84a, error #cc4444, info #6a8aaa.

The serif + sans typography pairing (Playfair Display for display, DM Sans for body) creates the "vintage meets modern" tension the brief describes: serif headlines carry editorial gravitas while the geometric sans body maintains contemporary readability. The strict rule — Playfair never below 18px, DM Sans never for hero headlines — prevents the pairing from blurring.

The 4px spacing grid, generous 16px card radii, 44px touch targets, and 5-tab bottom navigation (Home, Events, Chat, Members, Profile) implement the "modern mobile app" portion of the brief. The teal-toned dark mode at hue 195 (not grey/black) extends the vintage-club atmosphere into evening use. Organic SVG brand marks at 1.5–2px stroke weight using only primary + accent palette colors provide the "illustrated accents" the brief specifies.
