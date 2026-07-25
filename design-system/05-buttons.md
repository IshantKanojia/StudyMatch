# 05 · Buttons

> Buttons are the product's verbs. StudyMatch has a **strict** button hierarchy: at most one
> primary button per view, so "Find a study partner" is always the loudest thing on screen.

---

## 1. Anatomy

```
┌─────────────────────────────┐
│  [icon?]  Label  [icon?]     │   height, horizontal padding, gap, radius,
└─────────────────────────────┘   label = Button Text token, optional leading/trailing icon
```

- **Radius:** `--sm-radius-md` (8px) for all standard buttons. Pill radius only for a
  dedicated "match" CTA if ever needed — default is 8px.
- **Label:** Button Text token (see [02 · Typography §2](./02-typography.md)), weight 600.
- **Icon:** 16px (sm/md) or 18px (lg), `1.75px` stroke, gap `--sm-space-8` from label.
- **Min touch target:** 44×44px effective (add invisible padding on small/icon buttons on
  touch — see [10 · Accessibility](./10-accessibility.md)).
- **Never** full-width by default; full-width is a per-context choice (mobile forms, modals).

---

## 2. Sizes

| Size | Height | Padding X | Font | Icon | Radius | Use |
|------|--------|-----------|------|------|--------|-----|
| **Small** | 32px | `space-12` (12) | 13/600 | 16px | `md` | Dense UI, table row actions, toolbars |
| **Medium** (default) | 40px | `space-16` (16) | 14/600 | 16px | `md` | Standard forms, cards, most UI |
| **Large** | 48px | `space-24` (24) | 15/600 | 18px | `md` | Primary CTAs, hero, mobile primary |

Icon-only buttons are square: **32 / 40 / 48px** matching the height.

---

## 3. Variants

Each variant is defined by resting → hover → pressed → focus → disabled.

### Primary — the main action
The single most important action. Solid indigo, white label.
| State | Spec |
|-------|------|
| Rest | bg `--sm-color-primary` (#3D4ED8), text white, shadow `xs` |
| Hover | bg `--sm-color-primary-hover` (#3138B8) |
| Pressed | bg `--sm-color-primary-active` (#282E93), transform `translateY(1px)`, shadow none |
| Focus | `--sm-shadow-focus` (2px white gap + 2px indigo-500 ring) |
| Disabled | bg `--sm-color-disabled-bg`, text `--sm-color-disabled-text`, no shadow, `cursor: not-allowed` |
| Loading | see §5 |

### Secondary — the common neutral action
Neutral filled button for "the other thing you might do."
| State | Spec |
|-------|------|
| Rest | bg `--sm-color-secondary-subtle` (ink-100), text `--sm-color-text-primary`, no border |
| Hover | bg ink-150 (#E1E6ED) |
| Pressed | bg ink-200, `translateY(1px)` |
| Focus | focus ring |
| Disabled | bg ink-50, text disabled |

### Outline — quieter alternative
Bordered, transparent fill. Good for "Cancel" beside a primary, or secondary CTAs on marketing.
| State | Spec |
|-------|------|
| Rest | bg transparent, border `--sm-color-border`, text `--sm-color-text-primary` |
| Hover | bg `--sm-color-hover` (ink-50), border `--sm-color-border-strong` |
| Pressed | bg `--sm-color-active` (ink-100), `translateY(1px)` |
| Focus | focus ring |
| Disabled | border ink-150, text disabled |

### Ghost — low-emphasis, chrome actions
No fill, no border at rest. For toolbar icons, nav actions, tertiary controls.
| State | Spec |
|-------|------|
| Rest | transparent, text `--sm-color-text-secondary` (or icon) |
| Hover | bg `--sm-color-hover`, text `--sm-color-text-primary` |
| Pressed | bg `--sm-color-active` |
| Focus | focus ring |
| Disabled | text disabled, no bg |

### Destructive — irreversible/dangerous actions
Only for delete/leave/end actions. Solid red.
| State | Spec |
|-------|------|
| Rest | bg `--sm-color-danger` (#DC2B32), text white |
| Hover | bg `--sm-color-danger-hover` (#C41E24) |
| Pressed | darker + `translateY(1px)` |
| Focus | focus ring (indigo ring is fine; or red-700 ring on white gap) |
| Disabled | bg red-100, text red-300 |

> **Destructive-outline variant:** for lower-stakes destructive actions (e.g. "Leave session"
> in a menu), use an outline button with `--sm-color-danger` text and border. Reserve the
> solid destructive fill for the final confirm step.

### Text button — inline, minimal
Looks like a link but behaves like a button. For "Skip," "Learn more," "Resend code."
| State | Spec |
|-------|------|
| Rest | text `--sm-color-text-link`, no bg/padding-x beyond `space-4` |
| Hover | underline, text `--sm-color-primary-hover` |
| Pressed | text primary-active |
| Focus | focus ring (rounded `sm`) |
| Disabled | text disabled, no underline |

### Icon button
Square ghost/outline button containing a single icon. Requires an `aria-label`.
Sizes match §2. Default style = ghost; can be outline in toolbars.

---

## 4. Variant hierarchy (when to use what)

```
Primary        → the ONE key action ("Find a study partner", "Match now", "Save")
Secondary      → the common alternative next to primary ("Skip for now")
Outline        → cancel / dismiss / secondary CTA
Ghost          → chrome & toolbar actions, icon buttons
Text           → inline tertiary ("Resend code", "Learn more")
Destructive    → delete / leave / end (with confirmation)
```

**Rule:** one Primary per view. If two things feel primary, one of them isn't — demote it.

---

## 5. Loading state

- The button keeps its **exact width** (no layout shift) and swaps its label for a **16px
  spinner** (or spinner + shortened label like "Finding…").
- Button becomes `aria-busy="true"` and non-interactive (`pointer-events: none`), but is **not**
  set to `disabled` (so it stays announced/focusable).
- Spinner uses `--sm-color-text-on-color` on filled buttons, `--sm-color-primary` on quiet ones.
- Spin duration `--sm-duration-slower` (see [09 · Motion](./09-motion.md)), linear, respects
  reduced-motion (switches to a subtle pulsing dot).
- For the *match search* specifically, the CTA transitions into a **searching** affordance with
  live copy ("Finding someone on Calculus II…") rather than a bare spinner.

---

## 6. States summary matrix

| | Rest | Hover | Pressed | Focus | Disabled | Loading |
|-|------|-------|---------|-------|----------|---------|
| Cursor | pointer | pointer | pointer | — | not-allowed | progress |
| Transform | — | — | `translateY(1px)` | — | — | — |
| Transition | — | bg `--sm-duration-fast` | `--sm-duration-instant` | ring `fast` | — | — |
| Shadow | per variant | + one step (filled) | none | + focus ring | none | per rest |

- Transitions animate **color/background/box-shadow/transform** only, never `width`/`height`.
- Press uses the fastest duration for a crisp, tactile feel.
- Hover elevation change applies only to filled buttons that rest with a shadow.

---

## 7. Do / Don't

✅ Do
- Lead with an icon only when it aids scanning; keep icon + label meaning aligned.
- Use sentence case ("Find a study partner"), not Title Case or ALL CAPS.
- Keep labels to 1–3 words; verbs first.

❌ Don't
- Stack two primary buttons together.
- Use color alone to signal a destructive action — the red button also reads "Delete/Leave".
- Animate buttons on load, bounce them, or add hover scale > 1.0 (except the FAB's subtle lift).
- Disable the primary button silently — if disabled, show why (inline helper).
