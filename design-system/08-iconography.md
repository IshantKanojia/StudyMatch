# 08 · Iconography

> Icons in StudyMatch are functional wayfinding, not decoration. They share one visual voice:
> **light, geometric, outline** — calm and precise, matching the type.

---

## 1. Recommended icon set

**Primary: [Lucide](https://lucide.dev)** (the community-maintained successor to Feather).

Why Lucide:
- Consistent **outline** style with a uniform, adjustable stroke — exactly our aesthetic.
- Large, actively-maintained, MIT-licensed set (900+ icons) covering academic, communication,
  and UI needs.
- Clean 24×24 grid, pixel-aligned, tree-shakeable, framework-agnostic.
- Reads as premium and neutral — the same family Vercel/Linear-adjacent tools favor, without
  the Material "filled" heaviness.

**Fallback / supplement:** [Phosphor Icons](https://phosphoricons.com) (regular weight only) for
the rare glyph Lucide lacks — its regular weight matches Lucide's stroke feel closely. Do **not**
mix multiple weights or a second style.

> One set, one style. Never combine outline and filled icon families, and never drop in a
> random SVG that doesn't match the grid/stroke.

---

## 2. Style rules

| Property | Value |
|----------|-------|
| Style | Outline / line (not filled, not duotone) |
| Grid | 24×24 source, drawn on a 20px live area with 2px padding |
| Stroke width | **1.75px** at 24px (our signature — slightly lighter than default 2px) |
| Stroke caps/joins | Round cap, round join |
| Corner radius | Matches Lucide's geometric rounding |
| Color | Inherits `currentColor` (defaults to `--sm-color-text-secondary`) |

Setting stroke to 1.75px across the set makes icons feel refined and consistent with Inter's
weight. Apply globally:

```css
.sm-icon { width: 1.25em; height: 1.25em; stroke-width: 1.75; stroke: currentColor;
           fill: none; flex: none; }
```

---

## 3. Sizing

Icons align to the type and touch-target system. Use `em`-based sizing so icons scale with
their text context.

| Token | px | Use |
|-------|----|-----|
| `--sm-icon-xs` | 12 | Inline meta, caption rows, chevrons in breadcrumbs |
| `--sm-icon-sm` | 16 | **Default.** Buttons (sm/md), inputs, menu items, list rows |
| `--sm-icon-md` | 18 | Large buttons, navbar/sidebar items |
| `--sm-icon-lg` | 24 | Section headers, feature points, empty-state (small) |
| `--sm-icon-xl` | 32–48 | Empty states, illustrations, onboarding |

- **Optical sizing:** don't scale a 24px icon down to 12px — it looks heavy. Pick the size
  drawn for that scale (Lucide holds up well from 16–32).
- **Alignment:** vertically center icons with their label using flexbox + the `space-8` gap;
  never rely on baseline alignment for icons.

---

## 4. Color & state

- Default icon color: `--sm-color-text-secondary`. In active/selected contexts, `--sm-color-primary`
  or `--sm-color-text-primary`.
- Status icons take their status color (success/warning/danger/info) and **always** pair with
  text — never a lone colored icon to convey meaning (see [10 · Accessibility](./10-accessibility.md)).
- On colored fills (buttons), icons use `--sm-color-text-on-color` (white).
- Disabled: `--sm-color-disabled-text`.

---

## 5. Usage & accessibility

- **Decorative icons** (next to a text label): `aria-hidden="true"`, no label needed.
- **Meaningful icons** (icon-only buttons): require an `aria-label` describing the action
  ("Close", "Search", "Leave session").
- Keep an icon's meaning **stable** across the product — one icon = one concept. Maintain a
  small canonical map so "search," "notifications," "leave," etc. never drift.
- Don't overload a screen with icons; if every item has one, none guide the eye. Use icons where
  they speed scanning (nav, actions, status), not on every label.

### Canonical icon map (starter)
| Concept | Lucide icon |
|---------|-------------|
| Find / search a topic | `search` |
| Match / partner found | `users` / `user-check` |
| Live / connected | `radio` / dot (teal) |
| Whiteboard | `pen-tool` / `square-pen` |
| Subject / topic | `book-open` |
| Notifications | `bell` |
| Available toggle | `circle` (filled dot) |
| Leave / end session | `log-out` |
| Settings | `settings` |
| Success | `check-circle` |
| Warning | `alert-triangle` |
| Error | `alert-circle` |
| Info | `info` |
| Close | `x` |
| More actions | `more-horizontal` |

---

## 6. Logo & brand mark (guidance)

Not a full logo spec, but the mark should follow the same voice: geometric, single-weight,
built from the idea of **two elements meeting** (two nodes/students connecting, or a matched
pair). Use `--sm-color-primary` on light, `--sm-color-text-primary`/white on dark. Provide a
mark-only version for the collapsed sidebar and favicons. No gradients in the logo.
