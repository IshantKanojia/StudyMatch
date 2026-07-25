# 10 · Accessibility

> Accessibility is designed in from the token level up — not audited in at the end. **WCAG 2.1
> AA is the floor.** A screen that isn't accessible isn't done.

---

## 1. Baseline commitments

- **Conformance target:** WCAG 2.1 **Level AA** across the product (many text pairings reach AAA).
- **Keyboard-complete:** every interactive element is reachable and operable with a keyboard
  alone, in a logical order, with no traps.
- **Visible focus** on every interactive element, always (the indigo focus ring — never removed).
- **Screen-reader coherent:** correct roles, names, states, and reading order; live regions for
  async events (searching → matched).
- **Robust at zoom:** usable and legible at **200% zoom** and at 320px CSS width without loss of
  content or horizontal scrolling of body text.
- **Respects user settings:** `prefers-reduced-motion`, `prefers-color-scheme`, `prefers-contrast`,
  and OS font-size scaling (we use `rem`, so text scales).

---

## 2. Color & contrast

- Body text ≥ **4.5:1**; large text (≥24px, or ≥19px bold) and UI components/graphics ≥ **3:1**.
  Measured values live in [01 · Color §6](./01-color.md).
- **Never convey meaning with color alone.** Every status uses **color + icon + text**:
  - Error → red + `alert-circle` + message
  - Success → green + `check-circle` + label
  - Live/available → teal dot + "Live"/"Available" label
- Focus ring (`--sm-color-focus-ring`, 4.37:1 on white) meets the 3:1 non-text requirement and is
  distinguishable from hover.
- Disabled controls are exempt from contrast minimums (WCAG), but we still keep them perceivable
  and never use disabled styling to hide required-but-blocked actions without explanation.
- Don't rely on placeholder text for contrast-critical information (placeholders are tertiary).

---

## 3. Keyboard interaction

| Key | Behavior |
|-----|----------|
| `Tab` / `Shift+Tab` | Move focus forward/back in DOM order (which must match visual order) |
| `Enter` / `Space` | Activate buttons/links (Space also toggles checkboxes/switches) |
| `Esc` | Close modal/drawer/menu/tooltip; cancel current transient UI |
| `Arrow keys` | Move within composite widgets (menus, tabs, radios, sliders, listbox) |
| `Home` / `End` | Jump to first/last (menus, sliders, lists) |
| `⌘K` / `Ctrl K` | Open command/search palette (primary "find a topic" entry) |

- **Focus management:** opening a modal/drawer moves focus in and **traps** it; closing returns
  focus to the trigger. New async content (match found) moves focus appropriately or announces
  via live region without stealing focus mid-task.
- **Skip link:** a "Skip to main content" link is the first focusable element on every page.
- **Roving tabindex** for composite widgets (toolbars, menus, tabs) so `Tab` exits the group and
  arrows move within it.
- No keyboard trap anywhere; the whiteboard tools are all keyboard-reachable with documented
  shortcuts.

---

## 4. Screen readers & semantics

- Use **native elements first** (`<button>`, `<a>`, `<input>`, `<nav>`, `<main>`, `<dialog>`).
  ARIA is a supplement, not a replacement ("No ARIA is better than bad ARIA").
- **Landmarks:** `header`/`nav`/`main`/`aside`/`footer` on every screen; one `<h1>` per screen;
  headings nest without skipping levels.
- **Accessible names:** icon-only buttons need `aria-label`; images need `alt` (empty `alt=""`
  for decorative); form fields have programmatic `<label>`s.
- **State:** `aria-expanded`, `aria-selected`, `aria-checked`, `aria-current`, `aria-invalid`,
  `aria-busy` reflect real state. Errors linked with `aria-describedby`.
- **Live regions:**
  - Searching for a match / status updates → `aria-live="polite"` ("Searching for someone
    studying Calculus II…" → "Match found").
  - Errors and urgent alerts → `role="alert"` / `aria-live="assertive"`.
  - Toasts → `role="status"` (polite) or `role="alert"` (errors).
- **Dialogs:** `role="dialog"` + `aria-modal="true"` + labelled by the title.

---

## 5. Touch, targets & input

- **Minimum touch target 44×44px** (WCAG 2.5.5 / Apple HIG). Small and icon buttons add
  invisible padding to reach it on touch, even if the visual is 32px.
- Adequate spacing between adjacent targets (≥ `space-8`) to prevent mis-taps.
- Support both pointer and touch; don't require hover to reveal essential actions — on touch,
  row/table actions are visible or reachable via an explicit menu.
- Correct `inputmode`/`type` for on-screen keyboards; `autocomplete` on identity fields;
  `autocomplete="one-time-code"` on OTP.

---

## 6. Typography & readability

- Base body **16px minimum**; never below 16px on mobile inputs (also prevents iOS auto-zoom).
- Line-height ≥ 1.5 for body copy; measure capped at ~68ch for readability.
- Text is real text (not images of text) so it scales, translates, and is selectable.
- Layout reflows at 200% zoom / 320px width without horizontal scroll of content.
- Support OS/browser text resizing up to 200% without breakage (rem-based sizing).

---

## 7. Motion & sensory

- Honor `prefers-reduced-motion` everywhere (see [09 · Motion §6](./09-motion.md)); no essential
  info conveyed only through motion.
- No content flashes more than **3 times per second** (seizure safety).
- No auto-playing audio; the match moment is silent by default (optional, user-controlled haptic
  only).

---

## 8. Forms (a11y specifics)

- Every field has a persistent visible label (no placeholder-as-label).
- Errors: `aria-invalid`, message linked via `aria-describedby`, focus moves to the first error
  on submit, error text explains the fix.
- Required/optional state is communicated in text, not color alone.
- Grouped controls use `<fieldset>` + `<legend>` (radio groups, address blocks).

---

## 9. Definition of done (a11y checklist)

A component/screen is **not** done until:

- [ ] Fully operable by keyboard, logical order, no traps.
- [ ] Visible focus on every interactive element.
- [ ] All text/UI meets AA contrast (checked against [01 §6](./01-color.md)).
- [ ] No meaning conveyed by color alone.
- [ ] Correct semantics: landmarks, one h1, heading order, roles, names, states.
- [ ] Icon-only controls have `aria-label`; images have appropriate `alt`.
- [ ] Async status announced via live regions (esp. match search).
- [ ] Touch targets ≥ 44px; adequate spacing.
- [ ] Works at 200% zoom / 320px width; text scales.
- [ ] Reduced-motion path implemented; no >3Hz flashing.
- [ ] Tested with a screen reader (VoiceOver/NVDA) for the primary flow.
