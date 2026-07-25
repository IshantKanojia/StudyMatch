# 03 · Spacing, Layout & Grid

> Consistent spacing is the quiet thing that makes a product feel professionally built.
> StudyMatch uses **one spacing scale, everywhere.** No arbitrary pixel values.

---

## 1. The spacing scale (base-4, 8-aligned)

Built on a 4px base with an 8px rhythm. Every margin, padding, and gap comes from here.

| Token | px | rem | Primary use |
|-------|----|-----|-------------|
| `--sm-space-0` | 0 | 0 | Reset |
| `--sm-space-4` | 4 | 0.25 | Icon-to-label gap, tight inline gaps |
| `--sm-space-8` | 8 | 0.5 | Compact padding, chip padding, small gaps |
| `--sm-space-12` | 12 | 0.75 | Input padding (vertical), list-row gaps |
| `--sm-space-16` | 16 | 1.0 | **Base unit.** Default component padding, gaps |
| `--sm-space-20` | 20 | 1.25 | Comfortable padding, card inner padding |
| `--sm-space-24` | 24 | 1.5 | Card padding, gap between related blocks |
| `--sm-space-32` | 32 | 2.0 | Section inner spacing, gap between groups |
| `--sm-space-40` | 40 | 2.5 | Large section padding |
| `--sm-space-48` | 48 | 3.0 | Section separation |
| `--sm-space-56` | 56 | 3.5 | Major section separation |
| `--sm-space-64` | 64 | 4.0 | Page section rhythm (desktop) |
| `--sm-space-80` | 80 | 5.0 | Large vertical section breaks |
| `--sm-space-96` | 96 | 6.0 | Hero / landmark spacing (desktop) |

### The 8-point rule
Prefer steps that are multiples of 8 (`8, 16, 24, 32, 48, 64, 80, 96`). The 4px and 12px and
20px steps exist for **fine control inside components** (icon gaps, input padding), not for
laying out sections. If you reach for a value not on this scale, stop — pick the nearest token.

### Density modes
Some surfaces (the whiteboard toolbar, tables, the match list) benefit from a **compact**
mode. Do not invent new numbers — shift *down one step*:
- Comfortable (default): row padding `16`, gap `12`.
- Compact: row padding `12`, gap `8`.

---

## 2. Applied spacing patterns

| Pattern | Value |
|---------|-------|
| Icon ↔ text label | `space-8` |
| Label ↔ input | `space-8` |
| Input ↔ helper/error text | `space-4`–`space-8` |
| Between stacked form fields | `space-20` |
| Card padding (default) | `space-24` |
| Card padding (compact) | `space-16` |
| Gap between cards in a grid | `space-24` |
| Related paragraph block gap | `space-16` |
| Heading ↔ its body | `space-12` |
| Between page sections (mobile) | `space-40`–`space-48` |
| Between page sections (desktop) | `space-64`–`space-96` |
| Button internal padding | see [05 · Buttons](./05-buttons.md) |

---

## 3. Breakpoints

Mobile-first. Min-width breakpoints; design at the smallest first, enhance upward.

| Name | Token | Range | Notes |
|------|-------|-------|-------|
| `xs` | — | 0–479 | Small phones |
| `sm` | `--sm-bp-sm: 480px` | 480–767 | Large phones |
| `md` | `--sm-bp-md: 768px` | 768–1023 | Tablet / small laptop |
| `lg` | `--sm-bp-lg: 1024px` | 1024–1279 | Laptop |
| `xl` | `--sm-bp-xl: 1280px` | 1280–1535 | Desktop |
| `2xl` | `--sm-bp-2xl: 1536px` | 1536+ | Large desktop |

---

## 4. Grid system

A **12-column** grid on desktop that collapses gracefully. Columns are fluid; gutters and
margins come from the spacing scale.

| Context | Columns | Gutter | Outer margin | Max container |
|---------|---------|--------|--------------|---------------|
| **Mobile** (0–767) | 4 | `space-16` | `space-16` | 100% |
| **Tablet** (768–1023) | 8 | `space-24` | `space-24` | 100% |
| **Desktop** (1024–1279) | 12 | `space-24` | `space-32` | 1120px |
| **Large desktop** (1280+) | 12 | `space-32` | `space-40` | 1200px |

### Container tokens
| Token | Width | Use |
|-------|-------|-----|
| `--sm-container-sm` | 640px | Focused single-column flows (auth, onboarding, "find a partner") |
| `--sm-container-md` | 960px | Standard content pages |
| `--sm-container-lg` | 1120px | Default app shell content |
| `--sm-container-xl` | 1200px | Wide dashboards / two-pane layouts |
| `--sm-container-full` | 100% | App shell chrome, whiteboard canvas |
| `--sm-measure` | 68ch | **Max readable width** for prose (see typography) |

**Reading width vs. layout width:** containers cap *layout* width; `--sm-measure` caps
*text-line* width. A wide page can still hold narrow, readable paragraph columns.

### Grid behavior
- Content is centered within its container with equal outer margins.
- Cards/items reflow by **column span**, not by fixed pixel widths (e.g. a card spans 4/12 on
  desktop → 4/8 on tablet → 4/4 on mobile).
- Never let content touch the viewport edge — the outer margin is a hard rule.
- The whiteboard and app shell are the only full-bleed (`--sm-container-full`) surfaces.

---

## 5. Border radius

Restrained and consistent. **No pill-shaped cards, no 24px+ radii on containers.** Rounding
communicates interactivity and softness in small doses.

| Token | px | Use |
|-------|----|-----|
| `--sm-radius-none` | 0 | Full-bleed edges, table cells |
| `--sm-radius-sm` | 6 | Inputs, small buttons, chips, badges, checkboxes |
| `--sm-radius-md` | 8 | **Default.** Buttons, cards, dropdowns, inputs |
| `--sm-radius-lg` | 12 | Modals, large cards, popovers, media |
| `--sm-radius-xl` | 16 | Marketing surfaces, the match-success card, sheets |
| `--sm-radius-pill` | 999 | Pills, toggles, avatars, live-presence dot **only** |
| `--sm-radius-circle` | 50% | Avatars, icon buttons, status dots |

Rules:
- One radius per component; **don't** mix `md` and `lg` corners on the same element.
- Nested radius: inner element radius ≤ outer (e.g. an input inside a `lg` card uses `md`).
- Radius is fixed in px — it does **not** scale with the spacing system.

---

## 6. Z-index scale

A single, documented stacking scale prevents z-index wars.

| Token | Value | Layer |
|-------|-------|-------|
| `--sm-z-base` | 0 | Page content |
| `--sm-z-sticky` | 100 | Sticky headers, table headers |
| `--sm-z-nav` | 200 | App navbar / sidebar |
| `--sm-z-dropdown` | 300 | Dropdowns, popovers, tooltips |
| `--sm-z-overlay` | 400 | Modal/drawer scrim |
| `--sm-z-modal` | 500 | Modals, drawers, dialogs |
| `--sm-z-toast` | 600 | Toasts (above modals so they're always seen) |
| `--sm-z-max` | 9999 | Debug / dev overlays only |
