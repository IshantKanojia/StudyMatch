# 01 · Color

> Color in StudyMatch is **90% neutral, 10% intent.** The interface is a calm, near-neutral
> canvas; color appears only to signal action, status, or identity. Our one saturated moment
> — the accent — is reserved for *the match.*

All contrast ratios below are measured (WCAG 2.1 relative luminance). Every text/background
pairing marked ✅ AA meets **4.5:1** for body text or **3:1** for large text (≥24px, or ≥19px
bold) and UI components.

---

## 1. Philosophy

- **Neutral-dominant.** Backgrounds, surfaces, borders, and most text are drawn from a single
  cool-neutral "Ink" ramp. This is what makes the product feel calm and premium.
- **Indigo as primary, not "startup blue."** Our primary is a slightly violet, confident
  indigo — academic and modern, distinct from the default Tailwind/Material blues.
- **Accent = the match.** A teal-green is used almost exclusively for the moment a partner is
  found and for live "connected" presence. Because it appears rarely, it *means* something.
- **Status colors are muted, not neon.** Success, warning, danger, and info are desaturated to
  sit calmly on the neutral canvas while staying unmistakable.
- **No gradients as decoration.** A single, subtle 2-stop indigo gradient is permitted *only*
  on the match-success celebration surface. Nowhere else.

---

## 2. Primitive ramps (private)

Screens should **not** reference these directly — they exist so semantic tokens have a source.
Each ramp is a perceptually even 50→900 scale.

### Ink (cool neutral) — the backbone
| Step | Hex | Typical role |
|------|-----|--------------|
| ink-0 | `#FFFFFF` | Pure white, base background |
| ink-25 | `#FBFCFD` | App background (off-white) |
| ink-50 | `#F5F7FA` | Subtle fills, hover on white |
| ink-100 | `#ECEFF3` | Elevated hover, skeleton base |
| ink-150 | `#E1E6ED` | Divider (strong), track |
| ink-200 | `#D3DAE3` | Default border |
| ink-300 | `#B7C0CD` | Strong border, disabled border |
| ink-400 | `#94A0B0` | Disabled text, placeholder (2.65:1 — decorative/large only) |
| ink-500 | `#6B7789` | Secondary text (4.54:1 ✅ AA) |
| ink-600 | `#4E5968` | Muted headings, icon default (7.11:1 ✅) |
| ink-700 | `#39424E` | Strong body |
| ink-800 | `#242B34` | Headings |
| ink-900 | `#161B22` | Primary text (17.3:1 ✅ AAA) |
| ink-950 | `#0D1117` | Dark-mode background |

### Indigo (primary)
| Step | Hex | Note |
|------|-----|------|
| indigo-50 | `#EEF0FE` | Tint background |
| indigo-100 | `#E0E6FF` | Selection, subtle fill |
| indigo-200 | `#C4CDFC` | |
| indigo-300 | `#9AAAF8` | |
| indigo-400 | `#7B8DFB` | Dark-mode primary text (6.35:1 on ink-950 ✅) |
| indigo-500 | `#5B6BF0` | Focus ring, hover accents |
| indigo-600 | `#3D4ED8` | **Primary** (white text 6.4:1 ✅) |
| indigo-700 | `#3138B8` | Primary hover/pressed (white 8.79:1 ✅) |
| indigo-800 | `#282E93` | |
| indigo-900 | `#20256E` | |

### Teal (accent — "the match")
| Step | Hex | Note |
|------|-----|------|
| teal-50 | `#E6F7F1` | Match surface tint |
| teal-100 | `#C4EEDF` | |
| teal-200 | `#8FDCC2` | |
| teal-300 | `#4FC7A1` | Live-presence dot |
| teal-500 | `#12B886` | Accent (fills, large use) |
| teal-600 | `#0E9E76` | Accent solid |
| teal-700 | `#0A7D5C` | **Accent text/solid w/ white** (5.12:1 ✅) |

### Emerald (success), Amber (warning), Red (danger), Sky (info)
| Ramp | 50 tint | 500 | 600 solid | 700 text-on-white |
|------|---------|-----|-----------|-------------------|
| Emerald (success) | `#E7F6EE` | `#1BA85F` | `#0F9E5A` (white 3.47 — icons/fills) | `#0F7A45` (5.4:1 ✅ text) |
| Amber (warning) | `#FDF3E7` | `#F59E0B` | `#D97706` | `#B45309` (5.02:1 ✅ text) |
| Red (danger) | `#FDECEC` | `#EF4444` | `#DC2B32` (white 4.74 ✅) | `#C41E24` |
| Sky (info) | `#E8F3FD` | `#2E9BEA` | `#1877D6` (white 4.52 ✅) | `#0B6FC7` (5.11:1 ✅ text) |

---

## 3. Semantic tokens — Light mode (default)

These are the tokens screens actually use.

### Brand / action
| Token | Value | Contrast | Use |
|-------|-------|----------|-----|
| `--sm-color-primary` | indigo-600 `#3D4ED8` | white text 6.4:1 ✅ | Primary buttons, active nav, key links |
| `--sm-color-primary-hover` | indigo-700 `#3138B8` | 8.79:1 ✅ | Hover on primary |
| `--sm-color-primary-active` | indigo-800 `#282E93` | — | Pressed |
| `--sm-color-primary-subtle` | indigo-50 `#EEF0FE` | — | Tinted backgrounds behind primary content |
| `--sm-color-primary-on` | white `#FFFFFF` | — | Text/icons on primary fill |
| `--sm-color-secondary` | ink-800 `#242B34` | — | Secondary emphasis, dark chips |
| `--sm-color-secondary-subtle` | ink-100 `#ECEFF3` | — | Secondary/neutral button fill |
| `--sm-color-accent` | teal-700 `#0A7D5C` | white 5.12:1 ✅ | The match moment, live-connected state |
| `--sm-color-accent-subtle` | teal-50 `#E6F7F1` | — | Match celebration surface |
| `--sm-color-accent-on` | white `#FFFFFF` | — | Text on accent |

### Status
| Token | Value | Use |
|-------|-------|-----|
| `--sm-color-success` | emerald-700 `#0F7A45` | Success text/icon on light |
| `--sm-color-success-solid` | emerald-600 `#0F9E5A` | Success fill/badges |
| `--sm-color-success-subtle` | emerald-50 `#E7F6EE` | Success banners |
| `--sm-color-warning` | amber-700 `#B45309` | Warning text/icon |
| `--sm-color-warning-solid` | amber-600 `#D97706` | Warning fill |
| `--sm-color-warning-subtle` | amber-50 `#FDF3E7` | Warning banners |
| `--sm-color-danger` | red-600 `#DC2B32` | Destructive text/icon/fill |
| `--sm-color-danger-hover` | red-700 `#C41E24` | Destructive hover |
| `--sm-color-danger-subtle` | red-50 `#FDECEC` | Danger banners |
| `--sm-color-info` | sky-700 `#0B6FC7` | Info text/icon |
| `--sm-color-info-solid` | sky-600 `#1877D6` | Info fill |
| `--sm-color-info-subtle` | sky-50 `#E8F3FD` | Info banners |

### Surfaces & structure
| Token | Value | Use |
|-------|-------|-----|
| `--sm-color-background` | ink-25 `#FBFCFD` | The app canvas |
| `--sm-color-surface` | ink-0 `#FFFFFF` | Cards, inputs, default panels |
| `--sm-color-surface-elevated` | ink-0 `#FFFFFF` + shadow | Modals, dropdowns, popovers |
| `--sm-color-surface-sunken` | ink-50 `#F5F7FA` | Wells, code blocks, inset areas |
| `--sm-color-border` | ink-200 `#D3DAE3` | Default component borders |
| `--sm-color-border-strong` | ink-300 `#B7C0CD` | Emphasis borders, hovered inputs |
| `--sm-color-divider` | ink-150 `#E1E6ED` | Hairline separators between rows/sections |

### Text
| Token | Value | Contrast | Use |
|-------|-------|----------|-----|
| `--sm-color-text-primary` | ink-900 `#161B22` | 17.3:1 ✅ AAA | Headings, primary copy |
| `--sm-color-text-secondary` | ink-500 `#6B7789` | 4.54:1 ✅ AA | Supporting copy, captions |
| `--sm-color-text-tertiary` | ink-400 `#94A0B0` | large/decorative | Timestamps, hints (never body) |
| `--sm-color-text-on-color` | white `#FFFFFF` | — | Text on primary/accent/danger fills |
| `--sm-color-text-link` | indigo-600 `#3D4ED8` | 6.4:1 ✅ | Inline links |

### Interaction & state
| Token | Value | Use |
|-------|-------|-----|
| `--sm-color-hover` | ink-50 `#F5F7FA` | Hover wash on neutral surfaces |
| `--sm-color-active` | ink-100 `#ECEFF3` | Pressed wash on neutral surfaces |
| `--sm-color-selection` | indigo-100 `#E0E6FF` | Selected rows, text highlight, calendar select |
| `--sm-color-focus-ring` | indigo-500 `#5B6BF0` | Focus outline (always paired w/ offset) |
| `--sm-color-disabled-bg` | ink-100 `#ECEFF3` | Disabled control fill |
| `--sm-color-disabled-text` | ink-400 `#94A0B0` | Disabled control text |
| `--sm-color-overlay` | `rgba(13,17,23,0.48)` | Scrim behind modals/drawers |

---

## 4. Semantic tokens — Dark mode (planned)

Dark mode is a first-class future target; tokens are defined now so components are theme-safe.
We build dark mode by **remapping the same semantic tokens** — no component changes required.

Principles:
- Base is **not pure black.** Background is `ink-950 #0D1117`; surfaces step *up* in lightness.
- **Elevation via lightness, not shadow.** Higher surfaces are lighter; shadows are near-useless
  on dark, so borders + surface lightness carry elevation.
- **Desaturate & lift brand color.** Primary shifts to `indigo-400 #7B8DFB` (6.35:1 on bg ✅) for
  text/links; primary *fills* stay indigo-600 with white text.

| Token | Dark value | Note |
|-------|-----------|------|
| `--sm-color-background` | `#0D1117` | ink-950 |
| `--sm-color-surface` | `#161B22` | +1 elevation |
| `--sm-color-surface-elevated` | `#1C232C` | +2 (modals/menus) |
| `--sm-color-surface-sunken` | `#0A0E13` | wells |
| `--sm-color-border` | `#2A313B` | |
| `--sm-color-border-strong` | `#3A424E` | |
| `--sm-color-divider` | `#20262E` | |
| `--sm-color-text-primary` | `#ECEFF3` | ink-50, 16.4:1 ✅ AAA |
| `--sm-color-text-secondary` | `#94A0B0` | ink-400, 7.13:1 ✅ |
| `--sm-color-text-tertiary` | `#6B7789` | ink-500 |
| `--sm-color-primary` | `#3D4ED8` fill / `#7B8DFB` text | fills keep white text |
| `--sm-color-focus-ring` | `#7B8DFB` | brighter for dark bg |
| `--sm-color-overlay` | `rgba(0,0,0,0.64)` | |

---

## 5. Usage rules

- **60 / 30 / 10.** Roughly 60% background+surface neutrals, 30% text/border neutrals, 10%
  color. If color exceeds ~10% of a screen, remove some.
- **Accent is precious.** `--sm-color-accent` (teal) is for the *match found* moment and the
  *live-connected* presence indicator. Do not use it for generic buttons or links.
- **Never rely on color alone.** Pair every status color with an icon and/or text label
  (see [10 · Accessibility](./10-accessibility.md)).
- **Text on tints:** on `*-subtle` backgrounds, use the matching `*-700`/text token, never the
  solid fill color, to keep 4.5:1.
- **Disabled text** (`ink-400`) is intentionally below 4.5:1 — this is permitted by WCAG for
  *disabled* controls only. Never use `ink-400` for active/enabled body text.
- **One gradient, one place.** The only sanctioned gradient is a subtle
  `linear-gradient(160deg, #EEF0FE 0%, #E6F7F1 100%)` behind the match-success card.

---

## 6. Contrast reference (measured)

| Foreground | Background | Ratio | Verdict |
|------------|-----------|-------|---------|
| text-primary `#161B22` | surface white | 17.3 | AAA |
| text-secondary `#6B7789` | surface white | 4.54 | AA (body) |
| primary white text | `#3D4ED8` | 6.4 | AA (all) |
| white on primary-hover `#3138B8` | — | 8.79 | AAA |
| accent white text | `#0A7D5C` | 5.12 | AA |
| success text `#0F7A45` | white | 5.40 | AA |
| warning text `#B45309` | white | 5.02 | AA |
| danger white text | `#DC2B32` | 4.74 | AA |
| info text `#0B6FC7` | white | 5.11 | AA |
| focus ring `#5B6BF0` | white | 4.37 | AA (UI ≥3:1) |
| dark text `#ECEFF3` | `#0D1117` | 16.4 | AAA |
| dark primary text `#7B8DFB` | `#0D1117` | 6.35 | AA |
