# Design

Ordo's design system, derived from the shipped app (`src/index.css`, `src/components/ui`). Tokens follow Doxa's **"White Paper on a Butter Desk"**. Narrative detail lives in `docs/DESIGN_SYSTEM.md`; a live reference is the **Design system** page in development builds (`/app/design-system`).

## Concept

Work happens on white paper. The chrome around it (sidebar, drawers, dialog headers, page wash) is a pale butter desk. A single amber voice marks the one thing to do next. The tone is calm and editorial: a planning tool that feels like a well-made notebook, not a dashboard.

## Colour

Light or dark, chosen by the user; there is no system option. Dark values are warm near-black, never pure black.

| Role | Token | Light | Dark | Use |
| --- | --- | --- | --- | --- |
| Paper | `--background`, `--card`, `--popover` | `#ffffff` | `#141312` / `#1c1b19` | Work surfaces |
| Desk | `--surface` | `#fcfaf3` | `#181716` | Sidebar, drawer and dialog chrome, page wash |
| Sand | `--secondary`, `--muted` | `#f8f4e4` | `#262420` | Hover, disabled, skeletons |
| Ink | `--ink` | `#4d4a4d` | `#e6e2da` | Body text |
| Ink strong | `--foreground` | `#353335` | `#faf8f2` | Headings, labels |
| Muted | `--muted-foreground` | `#6b6b6b` | `#a8a399` | Meta, column headers |
| Hairline | `--border` | `#ece5cc` | `#2e2b26` | Every divider |
| Border strong | `--border-strong` | `#dccfa6` | `#433e35` | Outline buttons, menus |
| Field | `--input` | `#8a7f6e` | `#7d7569` | Field outlines (3:1 contrast) |
| Amber | `--primary` | `#e8b923` | `#e8b923` | The one filled action |
| Ochre | `--primary-text`, `--ring` | `#826400` | `#f0c94a` | Accent text and focus |
| Amber soft | `--primary-soft` | `#faf4df` | `#2a2410` | Selected row, current nav, selection |

Status: `success` `#146c43`, `warning` `#8a5a00`, `info` `#1f5f9e`, `destructive` `#b3261e`, each with a `-soft` ground (dark variants lighten the foreground). Users may pick from six tones only (grey, gold, blue, green, orange, red) for statuses and roadmaps; each has a soft and solid form so contrast holds in both themes.

Rules:

- Amber is a fill, never small text. Accent text is ochre.
- Text on amber is charcoal (`--primary-foreground`), never white.
- One accent. No second brand colour, no gradients.
- Colour is never the only signal: priority has an arrow, confidence an icon, every status shows its name.

## Typography

- **Display:** Newsreader 500 for every `h1`/`h2` and `.font-display`, letter-spacing `-0.02em`, balanced wrapping. Enforced by one unlayered rule.
- **UI:** DM Sans Variable. Bold resolves to 600; there is no heavier voice.
- **Scale (fixed, no fluid type):** label 12/16, caption 13/18, body 14/20 (base), title 15/20.6, headline 28/35.
- Tabular numerals on tables and `.tabular` for data.

## Shape and depth

- Radii: pill buttons (`9999px`), inputs 8px, menus 12px, cards/dialogs/drawers 20px.
- Flat at rest. Shadows belong only to what leaves the page plane: drawer, raised dialog, menu, and the device mockup on the marketing page.
- Hairline borders carry structure; avoid nested cards.

## Layout

- Desktop-first. Sidebar 15rem, header 3.5rem.
- Create and edit in a right-hand **drawer**; destructive confirmation in a centred **dialog**.
- Density (comfortable, compact) sets `--card-pad`, `--card-gap`, `--row-pad`; persisted so the first paint is right.
- Print is always white with dark ink, regardless of theme.

## Components

`src/components/ui`: Button, Input, Textarea, Select (native, styled with `appearance: base-select` where supported), Label, Field, Badge, Card, Tabs, Tooltip, DropdownMenu, Dialog, ConfirmDialog, Drawer, EmptyState, Alert, Toast (custom, so Escape closes the drawer, not the toast), Progress, Skeleton. Domain indicators (`components/domain/indicators.tsx`) are the single drawing of priority, confidence, impact/effort and dependency state.

Button rules:

- One filled `primary` per view; repeated actions are `outline`.
- Destructive = outline with red text, never a solid red block.
- Sizes: xs 28px, sm 36px, default 40px, lg 48px.

A roadmap card is one focusable element named by exactly the words it shows.

## Motion

Feedback only. 140–220ms with `cubic-bezier(0.16, 1, 0.3, 1)` (exponential ease-out): drawer slide 220ms, dialog scale 180ms, menu 140ms, toast 220ms. Buttons press to 0.98. Reduced motion keeps state changes and drops travel.

## Focus and accessibility

- 3px ochre ring at 40% opacity, 2px offset; field focus turns the border ochre.
- WCAG AA contrast; field outlines 3:1.
- Skip link, keyboard-reachable tooltips for badges, focus restored when drawers and dialogs close.

## Brand

Ring-and-amber-swoosh mark (`public/ordo-logo.svg`) rendered inline so the ring follows the theme foreground while the swoosh keeps `--logo-accent` (`#e8b560`). Tagline: "Plan better. Build smarter".

## Don't

- No gradients, glows, second accents or solid red buttons.
- No amber body text, no white text on amber.
- No hardcoded demo data or controls that don't work.
- No decorative motion.
