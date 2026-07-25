# 02 · Typography

> Type is the primary interface material in StudyMatch. Because the product is calm and
> nearly monochrome, **hierarchy is carried by type**, not by color or decoration. Get the
> scale right and everything else feels designed.

---

## 1. Type families

We pair a **geometric-humanist sans** for UI and text with a **clear monospace** for math,
code, and problem notation (a genuinely academic need for this product).

| Role | Family | Fallback stack | Why |
|------|--------|----------------|-----|
| **Primary (UI + text)** | **Inter** | `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif` | Exceptional legibility at small sizes, disciplined metrics, superb hinting, variable weights, tabular figures. The workhorse of premium product UIs. |
| **Display (optional)** | **Inter Display / Inter (opsz)** | same as above | For very large headings (≥40px) we use Inter's optical-size axis (or Inter Display) for tighter, more elegant letterforms. Never a different personality — same family. |
| **Monospace (code/math)** | **JetBrains Mono** | `"JetBrains Mono", "SFMono-Regular", "SF Mono", Menlo, Consolas, "Liberation Mono", monospace` | Distinct `0/O`, `1/l/I`, generous spacing — critical for reading equations and code without ambiguity. |

**Why not two contrasting families?** A serif/sans pairing reads editorial, not tool-like.
A single, well-tuned sans + a purposeful mono is what tools like Linear, Vercel, and GitHub
do — it feels precise and coherent, never decorative.

### Font settings (baseline)
```css
:root {
  font-synthesis: none;               /* never fake bold/italic */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  font-feature-settings: "cv05" 1,    /* single-story a-related refinements */
                         "ss01" 1;    /* stylistic set for cleaner geometry */
  font-variant-numeric: proportional-nums;
}
/* Use tabular figures wherever numbers align: timers, counts, tables */
.sm-tabular { font-variant-numeric: tabular-nums; }
```

Load only the weights we use — **400, 500, 600, 700** for Inter; **400, 500** for JetBrains
Mono — via `font-display: swap` and self-hosted `woff2` to avoid layout shift and third-party
dependency.

---

## 2. The type scale

A modular scale tuned for interfaces (not a strict ratio — sizes are hand-corrected for
optical evenness). Sizes are given in **rem** (root = 16px) with px equivalents.

| Token | Style | Font | Size (rem / px) | Weight | Line height | Tracking | Usage |
|-------|-------|------|-----------------|--------|-------------|----------|-------|
| `display` | **Display** | Inter Display | 3.5 / 56 | 700 | 1.05 (59px) | −0.02em | Marketing hero, single big statement. Sparingly. |
| `h1` | **Heading 1** | Inter | 2.5 / 40 | 700 | 1.15 (46px) | −0.02em | Page title, one per screen |
| `h2` | **Heading 2** | Inter | 2.0 / 32 | 700 | 1.2 (38px) | −0.015em | Major section |
| `h3` | **Heading 3** | Inter | 1.5 / 24 | 600 | 1.3 (31px) | −0.01em | Sub-section, card group title |
| `h4` | **Heading 4** | Inter | 1.25 / 20 | 600 | 1.4 (28px) | −0.005em | Card title, dialog title |
| `body-lg` | **Body Large** | Inter | 1.125 / 18 | 400 | 1.6 (29px) | 0 | Lead paragraph, empty-state copy |
| `body` | **Body** | Inter | 1.0 / 16 | 400 | 1.6 (26px) | 0 | Default paragraph & UI text |
| `body-sm` | **Body Small** | Inter | 0.875 / 14 | 400 | 1.55 (22px) | 0 | Dense UI, secondary descriptions |
| `caption` | **Caption** | Inter | 0.75 / 12 | 400 | 1.45 (17px) | +0.005em | Timestamps, helper text, meta |
| `label` | **Label** | Inter | 0.8125 / 13 | 500 | 1.35 (18px) | +0.02em | Form labels, field headers |
| `overline` | **Overline** | Inter | 0.6875 / 11 | 600 | 1.4 (15px) | +0.08em, UPPERCASE | Eyebrows, section kickers, table headers |
| `button` | **Button Text** | Inter | 0.875 / 14 (md) | 600 | 1 | +0.01em | All buttons (size varies, see below) |
| `code` | **Code** | JetBrains Mono | 0.875 / 14 | 400 | 1.55 (22px) | 0 | Inline code, equations, problem notation |
| `code-block` | **Code Block** | JetBrains Mono | 0.8125 / 13 | 400 | 1.6 (21px) | 0 | Multi-line code/math blocks |

### Button text per size
| Button size | Font size | Weight | Tracking |
|-------------|-----------|--------|----------|
| Small | 13px | 600 | +0.01em |
| Medium | 14px | 600 | +0.01em |
| Large | 15px | 600 | +0.005em |

---

## 3. Responsive type (fluid headings)

Only the three largest steps scale fluidly; body sizes stay fixed for readability and to keep
line-length under control. Use `clamp()` so it's smooth without breakpoints.

| Token | Mobile (min) | Desktop (max) | `clamp()` |
|-------|--------------|----------------|-----------|
| `display` | 36px | 56px | `clamp(2.25rem, 1.2rem + 4.5vw, 3.5rem)` |
| `h1` | 30px | 40px | `clamp(1.875rem, 1.4rem + 2vw, 2.5rem)` |
| `h2` | 24px | 32px | `clamp(1.5rem, 1.2rem + 1.3vw, 2rem)` |
| `h3`–`code` | fixed | fixed | (no fluid scaling) |

Never let body text shrink below **16px** on mobile — it is the single biggest driver of a
"cheap" feel and it harms accessibility.

---

## 4. Hierarchy & rhythm rules

- **One `h1` per screen.** It names the screen. Everything else nests beneath it.
- **Don't skip levels** for styling reasons (no `h2` → `h4`); use the size token you need but
  keep the semantic heading order correct for screen readers.
- **Pair a heading with breathing room, not a rule line.** Space (see [03](./03-spacing-layout-grid.md))
  creates hierarchy; hairlines are used sparingly.
- **Measure (line length):** body copy caps at **~68 characters** (`--sm-measure: 68ch`).
  Beyond that, reading fatigues. Headings may run wider.
- **Weight, not size, for subtle emphasis.** Prefer 500/600 over italics or all-caps within
  body text. Reserve UPPERCASE for `overline` only.
- **Color for emphasis is a last resort.** Bold + hierarchy first; a colored word only when it
  is an actual link or status.
- **Numbers that change** (timers, match counts, table figures) use **tabular figures** so the
  layout doesn't jitter.

---

## 5. Do / Don't

✅ **Do**
- Use `text-secondary` for supporting lines beneath a heading to create depth without a new size.
- Set paragraphs to `body`/`body-lg` with 1.6 line-height for comfortable reading.
- Use `label` (13/500, slight tracking) consistently above every form field.

❌ **Don't**
- Mix more than **3 sizes** in a single component.
- Use `caption` (12px) for anything a user must read to act — it's meta only.
- Center long paragraphs; center only short display/heading lines.
- Introduce a third typeface, decorative fonts, or letter-spacing on body text.
