# 06 · Forms & Inputs

> Forms in StudyMatch are short by design — the fastest path to a match. Every control shares
> the same height, radius, focus behavior, and validation language so a form never surprises.

---

## 1. Shared field foundations

All text-like controls (input, textarea, select, search) share these:

| Property | Value |
|----------|-------|
| Height (md) | 40px (matches medium button) |
| Height (sm / lg) | 32px / 48px |
| Radius | `--sm-radius-md` (8px) |
| Border | 1px `--sm-color-border` |
| Background | `--sm-color-surface` (white) |
| Text | `body` (16px) — **never below 16px** (prevents iOS zoom, aids a11y) |
| Placeholder | `--sm-color-text-tertiary` (ink-400) |
| Padding X | `--sm-space-12` |
| Label | `label` token (13/500), `--sm-space-8` above field |
| Helper/error | `caption` (12px), `--sm-space-4` below field |

### Field states (universal)
| State | Border | Background | Ring | Notes |
|-------|--------|-----------|------|-------|
| Rest | `--sm-color-border` | surface | — | |
| Hover | `--sm-color-border-strong` | surface | — | subtle |
| Focus | `--sm-color-focus-ring` | surface | `--sm-shadow-focus` | outline replaced by ring |
| Filled | `--sm-color-border` | surface | — | value present |
| Error | `--sm-color-danger` | surface | red ring on focus | + icon + message |
| Success | `--sm-color-success` | surface | — | + check icon, used sparingly |
| Disabled | `--sm-color-border` (ink-150) | `--sm-color-disabled-bg` | — | `cursor: not-allowed`, text ink-400 |
| Read-only | `--sm-color-divider` | `--sm-color-surface-sunken` | — | selectable text, no editing |

**Focus is always visible** and uses the standard indigo ring. Never remove it.

---

## 2. Controls

### Text input
Single-line. Optional leading icon (e.g. 🔍 handled by Search, or a subject icon) and trailing
affordance (clear ✕, unit, or validation icon). Icon padding: leading icon reserves
`space-8 + 16px`, so text never overlaps.

### Textarea
Multi-line, `--sm-radius-md`, min-height 88px (≈3 lines), vertical resize only. Same padding
as input; padding-top `space-12`. Auto-grow is allowed up to a max height, then scrolls.

### Select / Dropdown (native + custom)
- Trigger looks exactly like a text input with a trailing chevron (16px, ink-500).
- Custom menu: `--sm-color-surface-elevated`, `--sm-radius-md`, `--sm-shadow-md`, item padding
  `space-8 space-12`, hover `--sm-color-hover`, selected `--sm-color-selection` + check icon.
- Opens/closes with the dropdown motion (see [09 · Motion](./09-motion.md)).
- Keyboard: ↑/↓ to move, Enter to select, Esc to close, type-ahead supported.

### Search (a first-class control in StudyMatch)
The search input is central — students search topics/subjects to find a partner.
- Leading search icon (16px, ink-500), rounded `--sm-radius-md`.
- Trailing: clear ✕ when text present; optional `⌘K`/`Ctrl K` hint chip when used as launcher.
- Debounced live results in a popover (250ms) with keyboard navigation.
- Empty query shows recent/suggested topics; no results shows a helpful empty state
  ("No topic called '…' yet — search anyway to find anyone studying it").

### Checkbox
- 18×18px box, `--sm-radius-sm` (4–6px), 1.5px border `--sm-color-border-strong`.
- Checked: `--sm-color-primary` fill, white check (2px stroke), pops in over `--sm-duration-fast`.
- Indeterminate: primary fill with a horizontal bar.
- Label to the right, `body-sm`/`body`, whole row is clickable (label + box).
- Focus ring wraps the box.

### Radio
- 18×18px circle, same border. Selected: primary ring + primary dot (10px).
- Grouped with `role="radiogroup"`; arrow keys move selection.
- Prefer radios for ≤5 mutually exclusive options; use Select above that.

### Toggle (switch)
- Track 36×20px, `--sm-radius-pill`. Off: ink-200 track, white knob. On: `--sm-color-primary`
  track, white knob slides right over `--sm-duration-fast` with standard easing.
- For **immediate** on/off settings (e.g. "Available to match"), not for form submission.
- Always paired with a text label; the state is also conveyed by knob position + label, not
  color alone. `role="switch"`, `aria-checked`.

### Slider
- Track 4px, `--sm-radius-pill`, ink-200; filled portion `--sm-color-primary`.
- Thumb 18px circle, white, `--sm-shadow-sm`, `--sm-color-border`; grows to 20px on active.
- Focus ring on thumb; ←/→ step, Home/End to ends; shows current value in a tooltip on drag.
- Use for ranges (e.g. session length preference), not for precise numeric entry.

### OTP / verification code
- 4–6 separate boxes, each 44×48px, `body-lg`, center-aligned, `--sm-radius-md`, `space-8` gap.
- Auto-advance on entry, backspace moves back, **paste fills all boxes**.
- Active box shows focus ring; on error all boxes turn danger border + shake (reduced-motion:
  no shake, just color). One `<input>` semantics with proper `autocomplete="one-time-code"`.

---

## 3. Validation

### Timing
- **Validate on blur**, not on every keystroke (no red errors while the user is still typing).
- Once a field has errored, re-validate **on input** so the error clears the instant it's fixed.
- Validate the whole form on submit; move focus to the **first** invalid field.

### Presentation
- Error: danger border + a **12px danger icon** inside/near the field + a `caption` message
  below in `--sm-color-danger`. Message says *what* and *how to fix*: "Enter a valid email like
  name@school.edu" — never just "Invalid."
- Success: reserved for meaningful confirmation (e.g. "Handle is available"), shown with a
  success check + caption. Don't green-check every field — it's noise.
- Errors are tied to the field via `aria-describedby`; the field gets `aria-invalid="true"`.
- Form-level errors (e.g. server failure) appear as an inline `Alert` above the form, not a toast.

### Required vs optional
- Mark **optional** fields with a muted "(optional)" in the label, rather than starring every
  required field — most fields are required, so flag the exceptions.

---

## 4. Layout & behavior

- **One column** for forms. Multi-column only for genuinely paired fields (city/zip, first/last)
  on ≥ `md`, collapsing to one column on mobile.
- Field vertical gap: `--sm-space-20`. Group label ↔ related fields: `--sm-space-12`.
- Group related fields with a small `overline` section header, not boxes.
- Buttons: primary submit on the right (LTR), cancel/secondary to its left; on mobile stack
  full-width with primary on top.
- **Preserve input** on error; never clear a form. Keep the user's work.
- Autosave-capable forms show a subtle "Saved" caption; explicit-submit forms show the button
  loading state.

---

## 5. Do / Don't

✅ Do
- Keep labels **always visible** above the field (no placeholder-as-label — it fails a11y).
- Use the right input type/`inputmode` (email, tel, numeric) for correct mobile keyboards.
- Autofocus the primary field on focused single-purpose screens (search, OTP, login).

❌ Don't
- Use placeholder text as the only label.
- Show errors before the user has interacted with a field.
- Disable submit without explanation, or make required-field discovery a guessing game.
- Set input font-size below 16px on mobile.
