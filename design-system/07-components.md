# 07 · Components

> A catalog of shared components with consistent structure, spacing, elevation, and behavior.
> These define *contracts* — anatomy, states, and rules — not code. Every screen composes from
> this set; if you need something not here, propose an addition rather than improvising.

Cross-references: color → [01](./01-color.md), spacing/radius → [03](./03-spacing-layout-grid.md),
elevation → [04](./04-elevation-shadows.md), motion → [09](./09-motion.md).

---

## Cards
The default container for grouped content (a match candidate, a solved-doubt summary, a stat).

- **Anatomy:** surface `--sm-color-surface`, `--sm-radius-lg` (12px), padding `--sm-space-24`
  (16 compact), border `--sm-color-border` **or** `--sm-shadow-xs` (not both, unless interactive).
- **Interactive card** (clickable match candidate): rest `xs` → hover `sm` + border-strong,
  lifts `translateY(-1px)` over `--sm-duration-fast`; whole card is one hit target with a
  visible focus ring; contains **one** primary action.
- **Structure:** optional media/avatar → title (`h4`) → supporting (`body-sm` secondary) →
  meta/actions row. Keep to one idea per card.
- **Don't:** nest cards more than one level; put multiple competing CTAs in one card; use `xl`
  radius (that's reserved for marketing/match-success surfaces).

## Modals & Dialogs
Focused interruptions requiring a decision. Used sparingly — StudyMatch prefers inline flows.

- **Modal:** centered, `--sm-container-sm` max-width (≤ 480px typical), `--sm-color-surface-elevated`,
  `--sm-radius-lg`, `--sm-shadow-lg`, padding `--sm-space-24`. Scrim `--sm-color-overlay`.
- **Anatomy:** title (`h4`) + optional description (`body-sm` secondary) → content → action
  row (right-aligned; primary + cancel). Optional close ✕ (ghost icon button) top-right.
- **Dialog (confirmation):** smaller, message + two buttons. Destructive confirms use the
  destructive button and name the consequence ("End this study session? Your whiteboard will
  be saved to your history.").
- **Behavior:** focus trap; focus moves to the modal (title or first field) on open and returns
  to the trigger on close; `Esc` closes (unless a destructive/in-progress action); scrim click
  closes non-destructive modals; background scroll locked; `role="dialog"` + `aria-modal`.
- **Motion:** scrim fades, panel scales 0.98→1 + fades over `--sm-duration-base` (see motion).

## Drawers / Sheets
Side (desktop) or bottom (mobile) panels for secondary flows (filters, session details, settings).

- Desktop: right side, width 360–480px, `--sm-shadow-lg`, slides in from edge.
- Mobile: **bottom sheet**, full-width, `--sm-radius-xl` top corners, drag-handle affordance,
  swipe-down to dismiss. Snaps to content height or a defined snap point.
- Same focus-trap/Esc/scrim rules as modals. Prefer drawers over modals for browsing/adjusting
  (they keep context visible).

## Tooltips
Tiny, transient labels for icons and truncated text — **not** for essential information.

- `--sm-color-secondary` (ink-800) surface, white text `caption`, `--sm-radius-sm`, padding
  `space-8 space-8`, `--sm-shadow-md`, max-width 240px, 8px offset with a small arrow.
- Appears after ~400ms hover / on focus; dismisses instantly on blur/leave/Esc.
- Keyboard/screen-reader accessible (`aria-describedby`); never put interactive content inside.

## Dropdowns / Menus
Action or option lists triggered by a button/icon.

- `--sm-color-surface-elevated`, `--sm-radius-md`, `--sm-shadow-md`, min-width 180px, item
  padding `space-8 space-12`, `body-sm`. Optional leading icons (16px) + trailing shortcut/meta.
- Sections separated by a `--sm-color-divider` hairline + optional `overline` group label.
- Destructive items use `--sm-color-danger` text and sit in their own section at the bottom.
- Full keyboard support (↑/↓/Enter/Esc/type-ahead), roving focus, `role="menu"`.

## Navigation

### Navbar (app top bar)
- Height 56px (mobile) / 64px (desktop), `--sm-color-surface`, hairline bottom border; gains
  `--sm-shadow-xs` only when the page is scrolled.
- Left: logo/home. Center or left: primary search / "Find a partner" entry. Right: presence
  toggle ("Available to match"), notifications, avatar menu.
- Sticky (`--sm-z-nav`). One clear primary action visible at all times.

### Sidebar (app shell)
- Width 240px (expanded) / 64px (collapsed icon-rail), `--sm-color-surface`, right hairline
  border (no shadow). Nav items: 40px tall, `--sm-radius-md`, icon + label, hover
  `--sm-color-hover`, **active** item = `--sm-color-selection` bg + `--sm-color-primary` text +
  2px left accent bar.
- Collapses to icon-rail on `md`; becomes an off-canvas drawer on mobile.
- Groups labeled with `overline`; keep total top-level items ≤ 6 (focus).

### Breadcrumbs
- `body-sm`, `--sm-color-text-secondary`, chevron separators (12px ink-300), current page in
  `--sm-color-text-primary` (not a link). Collapses middle items to "…" on mobile. Use only in
  genuinely nested areas (history, settings) — most of the product is flat.

## Tabs
- Underline style: label `body-sm`/`label`, `--sm-space-12` padding, 2px indicator under the
  active tab in `--sm-color-primary` that **slides** between tabs over `--sm-duration-base`.
- Inactive `--sm-color-text-secondary` → hover primary text; active `--sm-color-text-primary`.
- `role="tablist"`, arrow-key navigation, `aria-selected`. On mobile, tabs scroll horizontally
  with edge fade; never wrap to two rows.

## Accordion
- Row: title (`body`/`label`) + chevron (rotates 0→180° over `--sm-duration-base`), padding
  `space-16`, `--sm-color-divider` between rows. Content expands with height+fade.
- One or multiple open (declared per use). `button` header, `aria-expanded`, content region
  linked via `aria-controls`. Use for FAQ / progressive disclosure, not primary content.

## Badges
Small status/count markers. `caption` (11–12px, 500), `--sm-radius-sm`, padding `2px space-8`.
- **Tonal** (default): `*-subtle` bg + `*-700`/text token (e.g. success, warning, info, neutral).
- **Solid** (counts/notifications): `--sm-color-primary`/`danger` fill + white, `--sm-radius-pill`.
- **Dot**: 8px status dot (live = teal accent, away = amber, offline = ink-300).
- Always include a text label or `aria-label`; never color-only.

## Avatars
- Sizes: 24 / 32 / 40 / 48 / 64px, `--sm-radius-circle`. Image, or initials on a
  deterministic muted tint (from a fixed palette of soft ink/indigo/teal tints — never neon).
- **Presence ring:** an optional 2px ring + status dot (teal = available/connected).
- **Group/stack:** overlap −8px with a 2px surface-colored border between; "+N" chip for overflow.

## Empty states
Critical for a matching product ("no one on this topic yet"). Never a dead end.
- Centered: small line-art icon (48px, ink-300) → title (`h4`) → one line of `body` secondary
  copy → one primary action. Optional: alternative suggestion.
- Tone is reassuring and forward-looking: "No one's studying **Organic Chemistry** right now.
  We'll ping you the second someone starts — or invite a classmate." + [Notify me] [Invite].
- Distinct from **error** states (which explain a failure) and **loading** states (skeletons).

## Progress indicators
- **Spinner:** 16/20/24px, 2px stroke, `--sm-color-primary`, rotates over `--sm-duration-slower`
  linear. For button loading & short waits.
- **Linear/determinate bar:** 4px track ink-100, fill `--sm-color-primary`, `--sm-radius-pill`;
  for uploads/multi-step onboarding with known progress.
- **Match search:** a bespoke calm indicator (pulsing dot + live topic text), not a spinner —
  it should feel like *actively looking*, not *frozen*. Respects reduced motion.

## Loading skeletons
- Preferred over spinners for content areas. Shapes mirror final layout: ink-100 blocks,
  `--sm-radius-sm`/`md`, with a slow left-to-right shimmer over ink-50→ink-100 (~1.2s).
- Show only after ~200ms delay (avoid flash on fast loads). Reduced motion → static blocks.
- Never mix skeleton + spinner in the same region.

## Toasts
Transient, non-blocking feedback (bottom-center mobile / bottom-right desktop).
- `--sm-color-surface-elevated`, `--sm-radius-md`, `--sm-shadow-xl`, padding `space-12 space-16`,
  max-width 400px. Leading status icon + message (`body-sm`) + optional single action + close.
- Types: neutral, success, warning, danger, info (icon + subtle left color, not full-color fill).
- Auto-dismiss 4–6s (longer if it has an action); pauses on hover/focus; stack max 3, newest on
  top. `role="status"` (polite) / `role="alert"` (assertive for errors). **Never** use a toast
  for information the user must act on to proceed — use an inline alert or dialog.

## Alerts (inline)
Persistent, in-context messages that stay until resolved/dismissed.
- Full-width within its container, `*-subtle` bg, 1px `*-`/border tint, `--sm-radius-md`,
  leading icon, `body-sm` text, optional action/close. Four intents: info/success/warning/danger.
- Use for form-level errors, connectivity warnings ("You're offline — reconnecting…"), and
  important context. Not transient.

## Tables
For structured data (history of solved doubts, admin/analytics later).
- Header row: `--sm-color-surface-sunken`, `overline` labels, sticky on scroll. Rows 48px,
  `--sm-color-divider` between, hover `--sm-color-hover`, selected `--sm-color-selection`.
- Numeric columns right-aligned with **tabular figures**; text left-aligned. Cell padding
  `space-12 space-16`. Row actions appear on hover (ghost icon buttons) / always visible on touch.
- Sortable headers show a direction caret; supports empty, loading (skeleton rows), and
  error states. On mobile, collapse to a **stacked list of cards** rather than horizontal scroll
  where possible.

## Lists
- Row: `--sm-space-12`/`16` padding, optional leading avatar/icon, title + secondary, trailing
  meta/action, `--sm-color-divider` between rows, hover `--sm-color-hover`.
- Used for match candidates, notifications, history. Whole row clickable when it navigates;
  keep actions to a single trailing control (or a "…" menu).

## Chips & Pills
- **Chip (input/filter):** `--sm-radius-sm`, `space-4 space-8`, `body-sm`; removable chips get a
  trailing ✕ (12px). Filter chips toggle selected (`--sm-color-selection` + primary text).
  Used for chosen subjects/topics.
- **Pill (status/tag):** `--sm-radius-pill`, tonal color, read-only label (e.g. "Live", "Calc II").
- Distinction: **chips are interactive** (add/remove/toggle), **pills are display-only**.

---

## Component elevation cheat-sheet
| Static | Shadow |
|--------|--------|
| Card (resting) | `xs` |
| Card (interactive hover) | `sm` |
| Dropdown / Tooltip / Popover | `md` |
| Modal / Drawer | `lg` |
| Toast / FAB | `xl` |
| Sidebar / Navbar | border (xs on scroll) |
