# Daytime Social Club — Applied Interface Kit

This is a Claude Design applied interface kit that demonstrates the complete Daytime Social Club design system tokens, components, and interaction patterns composed into an interactive React application. It serves as a living reference for reviewers inspecting how the system works in practice, and as a reusable starting point for agents generating new product artifacts.

## Applied kit structure

The kit is organized as a runnable browser application following the Claude Design UI-kit contract. The entry point `index.html` loads the design system's CSS tokens from `../../colors_and_type.css`, loads React 18.3.1 + ReactDOM + Babel standalone from CDN, creates a mount point, loads each component `.jsx` file via Babel transpilation, and renders the composed application. Each component file exposes itself as a `window` global for cross-file access.

The file structure is: `index.html` (browser entry), `README.md` (this documentation), and `components/` containing seven modular React components: `App.jsx` (root shell with 5-tab routing and state management), `Sidebar.jsx` (navigation panel with brand wordmark, tab items, and user avatar), `EventsList.jsx` (event feed with responsive card grid and badge variants), `EventDetail.jsx` (expanded event view with hero image, RSVP action, and attendee list), `ChatArea.jsx` (message thread with sent/received bubbles and timestamps), `InputBar.jsx` (chat composer with text input, send button, and empty/typing/sent states), and `MemberCard.jsx` (member directory item with avatar, name, role, and badge variant).

All visual values throughout the kit come from CSS custom properties — `var(--color-*)` for colors, `var(--font-*)` for typography, `var(--space-*)` for spacing, `var(--radius-*)` for corners, and `var(--shadow-*)` for elevation. This means updating `../../colors_and_type.css` changes the entire kit's appearance without any component code modifications.

## Component files

Each component is a self-contained React function component that assigns itself to `window` for cross-file composition in the Babel standalone environment.

`App.jsx` (exported as `window.App`) is the root application shell that composes all other components into one product-like surface. It manages active tab state across five views (home, events, chat, members, profile), renders the Sidebar at 280px on the left with a fluid content panel on the right, and handles 200ms opacity transitions between views.

`Sidebar.jsx` (exported as `window.Sidebar`) renders the left navigation panel with the "Daytime Club" brand wordmark in Playfair Display 700 at `--color-peacock`, five navigation tabs with icons (Home grid, Events calendar, Chat message, Members people, Profile user), active tab state shown with a 3px `--color-peacock` left border and `--color-peacock-subtle` background, and a user avatar at the bottom. It receives `activeTab` and `onTabChange` props.

`EventsList.jsx` (exported as `window.EventsList`) renders a responsive event card grid using CSS Grid (2 columns desktop, 1 column mobile, 16px gap). Each card displays a 16:9 hero image, title in DM Sans 600/17px, date and location metadata, and attendee count. Badge variants appear in the top-right: "Featured" with `--color-citrine-subtle` background and "Almost Full" with citrine accent. Cards lift on hover with translateY(-1px) and shadow-md elevation. It receives an `onEventSelect` prop.

`EventDetail.jsx` (exported as `window.EventDetail`) shows an expanded single event with full-width hero image, title in Playfair Display 600/28px, date/time/location metadata, body description at max-width 65ch, an attendee avatar row (overlapping 32px circles), and a primary RSVP button at 48px height. Back navigation appears top-left. It receives `event` and `onBack` props.

`ChatArea.jsx` (exported as `window.ChatArea`) renders a message conversation thread. Sent messages appear right-aligned with `--color-peacock` background and white text; received messages left-aligned with `--color-bg` background and `--color-fg` text. Timestamps appear centered between message groups in 13px `--color-fg-tertiary`. The area auto-scrolls to the latest message. It receives a `messages` prop.

`InputBar.jsx` (exported as `window.InputBar`) is the chat composer with a 48px text input (radius-md, 1.5px border, shadow-glow focus ring) and a 40px circular send button (primary background, white arrow). States: empty (placeholder visible, send disabled at 0.4 opacity), typing (text entered, send active), sent (input clears). It receives an `onSend` prop.

`MemberCard.jsx` (exported as `window.MemberCard`) renders a member directory item at 72px row height: 48px circular avatar, display name in DM Sans 600/15px, role subtitle in 13px `--color-fg-secondary`, and a badge pill variant (Host with peacock-subtle background, New with citrine-subtle, You with border background and muted text). It receives a `member` prop.

## Usage workflow

To review the kit, open `index.html` in the Open Design preview pane or any browser. The composed app shell renders automatically with the sidebar on the left and the active content view on the right. Click sidebar tabs to navigate between Events, Chat, and Members views and inspect how tokens, components, and interactions work together in context.

To reuse components in a new artifact, import the design tokens with `<link rel="stylesheet" href="../../colors_and_type.css">`, load React 18 + ReactDOM + Babel standalone, load the needed `.jsx` files via `<script type="text/babel" src="components/X.jsx">`, access components from `window.ComponentName`, and render them into a mount point.

To add a new component, create a file in `components/`, use CSS custom properties for all visual values, export to window at the end, add a script tag in `index.html` before App.jsx, and reference the new component from the App shell.

To rebrand the kit, override CSS custom properties in a style block: `:root { --color-peacock: #brand; --font-display: 'Font', serif; }` — all components respond immediately without code changes.

## Design notes

Typography in the kit applies Playfair Display 700 at 20px for the sidebar brand wordmark (the strongest brand expression), Playfair Display 600 at 22–28px for screen headings, DM Sans 600 at 17px for card titles, DM Sans 400 at 15px for body text with 65ch max-width, DM Sans 500 at 12px uppercase with +0.04em letter-spacing for labels and badges, and DM Sans 400 at 13px in `--color-fg-tertiary` for timestamps and metadata.

Color is applied as: `--color-surface` for sidebar and card backgrounds with `--color-border-subtle` separation, `--color-peacock` for active tab indicators and sent message bubbles, `--color-bg` for received messages and page backgrounds, `--color-citrine-subtle` with `--color-citrine` text for Featured badges, and `--color-peacock-subtle` with `--color-peacock` text for Host role badges.

Interactions use translateY(-1px) + shadow-md elevation for card hover (200ms ease), scale(0.97) for button press (150ms ease-out), `--shadow-glow` ring for focus states, 150ms ease-out for tab color transitions, and 200ms opacity for view switching.

Layout uses a desktop-first approach: 280px fixed sidebar + fluid content at ≥768px, collapsing to a 56px bottom tab bar on mobile. The event grid is CSS Grid with 2-column desktop and 1-column mobile at 16px gap. Chat is a flex column with scrollable messages and sticky bottom InputBar. Member list uses single-column 72px rows with ≥44px touch targets.

## Source basis

This kit is original implementation created to demonstrate the design system — it was not extracted from any existing codebase. No GitHub repository, Figma file, or local source folder was linked during system creation, as documented in `../../context/source-context.md`.

The kit implements DESIGN.md sections: §2 Color (all primary, accent, neutral, and semantic token applications), §3 Typography (Playfair Display + DM Sans at every scale level), §4 Spacing (4px grid for padding and gaps), §5 Layout (app shell structure, navigation pattern, grid), §6 Components (buttons, cards, inputs, avatars, badges, tabs), §7 Motion (transition timing and easing), and §8 Voice (warm/confident copy tone in all content).

The product surfaces demonstrated — event feed, event detail with RSVP, chat messaging, member directory, and app navigation — come from the brief's described social events app surfaces. Token binding happens through the direct import of `../../colors_and_type.css`, making every component fully responsive to token changes. The kit complements the `../../preview/*.html` cards (which show tokens individually) by demonstrating how they compose into a unified product experience.
