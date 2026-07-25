# 04 · Elevation & Shadows

> Shadows in StudyMatch are **whispers, not statements.** They exist to communicate that
> something floats above the page — never for decoration, never for drama. No neumorphism,
> no long/dark drop shadows, no glow.

---

## 1. The elevation model

We think in **6 discrete levels**, from flat page content to transient overlays. Each level
maps to exactly one shadow token so elevation stays consistent across the product.

| Level | Name | Shadow token | What lives here |
|-------|------|--------------|-----------------|
| 0 | Flat | `--sm-shadow-none` | Page background, sunken wells, table rows |
| 1 | Raised | `--sm-shadow-xs` | Resting cards, list items, input on focus-within |
| 2 | Card | `--sm-shadow-sm` | Interactive/hovered cards, the match list |
| 3 | Overlay-low | `--sm-shadow-md` | Dropdowns, popovers, tooltips, comboboxes |
| 4 | Overlay-high | `--sm-shadow-lg` | Modals, dialogs, drawers, command palette |
| 5 | Floating | `--sm-shadow-xl` | Floating action button, toasts |

**Elevation is relative.** A dropdown (level 3) opened from a card (level 2) still reads as
"above" because its shadow is one step stronger. Don't assign level 4/5 to resting content.

---

## 2. Shadow tokens

Shadows use the **Ink** hue (cool, slightly blue) at low opacity — never pure black — so they
feel like real, soft light on a neutral surface. Each token layers a tight "contact" shadow
with a softer "ambient" shadow, the technique that makes elevation read as physical rather
than as a gray blur.

```css
:root {
  --sm-shadow-none: none;

  /* Level 1 — Raised: barely there, defines an edge */
  --sm-shadow-xs:
    0 1px 2px rgba(22, 27, 34, 0.06),
    0 1px 1px rgba(22, 27, 34, 0.04);

  /* Level 2 — Card: gentle lift for interactive surfaces */
  --sm-shadow-sm:
    0 1px 2px rgba(22, 27, 34, 0.06),
    0 2px 6px rgba(22, 27, 34, 0.06);

  /* Level 3 — Overlay-low: dropdowns & popovers */
  --sm-shadow-md:
    0 2px 4px rgba(22, 27, 34, 0.06),
    0 6px 16px rgba(22, 27, 34, 0.08);

  /* Level 4 — Overlay-high: modals & drawers */
  --sm-shadow-lg:
    0 4px 8px rgba(22, 27, 34, 0.06),
    0 12px 32px rgba(22, 27, 34, 0.12);

  /* Level 5 — Floating: FAB & toasts */
  --sm-shadow-xl:
    0 8px 16px rgba(22, 27, 34, 0.08),
    0 20px 48px rgba(22, 27, 34, 0.16);

  /* Focus ring — not a shadow, but implemented as one (see below) */
  --sm-shadow-focus: 0 0 0 2px var(--sm-color-surface),
                     0 0 0 4px var(--sm-color-focus-ring);

  /* Inset — for sunken wells / pressed states, used sparingly */
  --sm-shadow-inset: inset 0 1px 2px rgba(22, 27, 34, 0.06);
}
```

### Component → token map
| Component | Resting | Hover | Active/Open |
|-----------|---------|-------|-------------|
| Card (static) | `xs` | — | — |
| Card (interactive) | `xs` | `sm` | `xs` (press settles) |
| Dropdown / Select menu | `md` | — | — |
| Tooltip | `md` | — | — |
| Popover | `md` | — | — |
| Modal / Dialog | `lg` | — | — |
| Drawer / Sheet | `lg` | — | — |
| Command palette | `lg` | — | — |
| Navbar (on scroll) | `xs` | — | — |
| Sidebar | `none` (uses border) | — | — |
| Floating action button | `xl` | `xl` + slight scale | `lg` |
| Toast | `xl` | — | — |

---

## 3. Rules

- **Borders + shadow, together, sparingly.** Most surfaces get *either* a `--sm-color-border`
  hairline *or* a small shadow. Use both only for true overlays (modals, dropdowns) where the
  border sharpens the edge and the shadow lifts it.
- **Never darken/lengthen for drama.** No `0 20px 40px rgba(0,0,0,0.4)` hero-card shadows. If a
  card needs to stand out more, raise it one level — don't crank opacity.
- **No colored shadows / glows.** Brand-tinted or neon glows are banned (except the focus ring,
  which is a deliberate indigo outline, not a blur).
- **No neumorphism.** No dual light/dark inset+outset "extruded" effects. Ever.
- **Dark mode elevates with lightness.** Shadows nearly disappear on dark backgrounds, so in
  dark mode elevation is carried by *surface lightness* + border (see [01 · Color §4](./01-color.md)).
  Keep only a faint `--sm-shadow-md`/`lg` on true overlays for depth.
- **Motion pairs with elevation.** When something rises (hover on a card), the shadow grows
  over the same `--sm-duration-fast` as the transform (see [09 · Motion](./09-motion.md)).

---

## 4. Focus ring (special case)

The focus indicator is implemented as a **two-layer box-shadow**, not a browser outline, so it
follows the element's border-radius and never gets clipped:

```css
:focus-visible {
  outline: none;
  box-shadow: var(--sm-shadow-focus); /* 2px surface gap + 2px indigo ring */
}
```

- Always a **2px offset gap** (in the surface color) plus a **2px indigo ring** — a clear,
  high-contrast halo that works on any background.
- On colored fills (primary/danger buttons), the offset gap uses the button color and the ring
  stays indigo/white for contrast — see [05 · Buttons](./05-buttons.md).
- The focus ring is **never** removed for aesthetics. See [10 · Accessibility](./10-accessibility.md).
