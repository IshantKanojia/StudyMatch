# 09 · Motion

> Motion in StudyMatch **explains change** — where something came from, where it went, what
> just happened. It is quiet and physical, never flashy. If an animation doesn't aid
> understanding, it doesn't ship.

---

## 1. Principles

1. **Purposeful.** Every animation answers a question: what appeared/disappeared, what's
   loading, what succeeded. No motion for entertainment.
2. **Fast & unobtrusive.** UI feedback lives in the 120–260ms range. If a user notices the
   *duration*, it's too slow.
3. **Physical, not bouncy.** We use gentle ease curves, **no springy overshoot**, no bounce.
   Things settle, they don't wobble.
4. **Consistent.** The same interaction uses the same duration + curve everywhere.
5. **One loud moment.** We spend our expressive motion budget on **the match** — everything
   else is understated so that moment lands.
6. **Respect the user.** `prefers-reduced-motion` is honored everywhere (§6).

---

## 2. Duration tokens

| Token | ms | Use |
|-------|----|-----|
| `--sm-duration-instant` | 80 | Button press, tiny state flips (checkbox), taps |
| `--sm-duration-fast` | 140 | Hover, focus ring, small color/opacity changes |
| `--sm-duration-base` | 200 | Dropdowns, tabs indicator, accordions, tooltips |
| `--sm-duration-slow` | 280 | Modals, popovers, drawer (desktop) |
| `--sm-duration-slower` | 400 | Bottom sheets, page/section transitions, spinner cycle |
| `--sm-duration-celebrate` | 600 | The match-found moment (the one exception) |

**Rule of thumb:** the larger the moving element / the distance it travels, the longer the
duration. A 16px checkbox flips in 80ms; a full bottom sheet slides in ~400ms.

---

## 3. Easing tokens

| Token | Curve | Feel | Use |
|-------|-------|------|-----|
| `--sm-ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Decisive ease-out | **Default.** Enters, moves, most transitions |
| `--sm-ease-in` | `cubic-bezier(0.4, 0, 1, 1)` | Accelerate | Exits (things leaving toward an edge) |
| `--sm-ease-in-out` | `cubic-bezier(0.4, 0, 0.2, 1)` | Smooth both ends | Elements moving within view (tab indicator) |
| `--sm-ease-out-soft` | `cubic-bezier(0.16, 1, 0.3, 1)` | Gentle, expressive settle | Modals, the match moment |
| `--sm-ease-linear` | `linear` | Constant | Spinners, shimmer, progress bars |

**No spring/back curves.** We deliberately avoid `cubic-bezier` values that overshoot (>1) — no
bounce anywhere in the product.

---

## 4. Choreography (the standard recipes)

| Interaction | Property | Duration | Easing | Notes |
|-------------|----------|----------|--------|-------|
| **Hover (button/card)** | background, box-shadow | `fast` | standard | color fades; interactive cards also `translateY(-1px)` |
| **Button press** | transform `translateY(1px)`, bg | `instant` | standard | crisp, tactile |
| **Focus ring** | box-shadow | `fast` | standard | appears immediately, no delay |
| **Checkbox/toggle** | knob transform, fill | `instant`–`fast` | standard | check pops in |
| **Dropdown / menu** | opacity 0→1, `translateY(-4px)→0` + scale 0.98→1 | `base` | standard | origin at trigger |
| **Tooltip** | opacity, `translateY(2px)→0` | `fast` (400ms delay in) | standard | out is instant |
| **Tabs indicator** | `translateX` + width | `base` | in-out | slides between tabs |
| **Accordion** | height, opacity | `base` | standard | chevron rotates 0→180° |
| **Modal — scrim** | opacity 0→1 | `base` | standard | |
| **Modal — panel** | opacity + scale 0.98→1 | `slow` | out-soft | subtle rise, no bounce |
| **Modal — exit** | opacity + scale 1→0.98 | `base` | ease-in | faster than enter |
| **Drawer (desktop)** | `translateX` from edge | `slow` | out-soft | |
| **Bottom sheet (mobile)** | `translateY` from bottom | `slower` | out-soft | swipe-to-dismiss follows finger |
| **Toast in** | `translateY(8px)→0` + opacity | `base` | out-soft | |
| **Toast out** | opacity + `translateX`/`translateY` | `fast` | ease-in | |
| **Page/route transition** | opacity 0→1 (+ 4px rise) | `slower` | standard | subtle; no slide-across-screen |
| **Skeleton shimmer** | background-position | ~1200 | linear | loops; disabled in reduced motion |
| **Spinner** | rotate 360° | 400 (cycle) | linear | continuous |

### Enter vs. exit
Enters are slightly slower and use ease-**out** (welcoming); exits are faster and use ease-**in**
(get out of the way). This asymmetry is what makes transitions feel natural.

---

## 5. Signature moments

### Success animation — "the match" (our one indulgence)
When a partner is found, this is the emotional peak of the product. Keep it **elegant**, not a
confetti explosion.
- The searching indicator (pulsing dot + topic text) resolves into the partner's avatar:
  avatar scales `0.9→1` + fades over `--sm-duration-celebrate` with `--sm-ease-out-soft`.
- A single teal **presence ring** draws around the avatar (stroke-dashoffset sweep, ~500ms).
- A soft one-shot: the match card rises with `--sm-shadow-lg` and the accent-subtle background.
- Optional: a **single**, gentle haptic tick on mobile. No sound by default. No confetti.
- Copy appears: "Matched. Say hi 👋". Then a clear primary → "Open whiteboard".

### Error animation
Restrained and non-punishing.
- Inline field error: border transitions to danger over `fast`; message fades+rises 2px.
- Form/connection error: alert slides down `base`. No red flashing, no aggressive shake for
  general errors. (OTP is the one place a *subtle* 2px, 3-cycle shake is allowed — and it's
  disabled under reduced motion.)

### Loading (match search)
A calm "actively looking" state, not a frozen spinner: a single dot pulses (scale 1→1.15,
opacity 0.6→1, ~1000ms ease-in-out loop) beside live topic copy. Communicates *working*, stays
calm under stress. Reduced motion → static dot + text, optional determinate hint.

---

## 6. Reduced motion

`prefers-reduced-motion: reduce` is a hard requirement, not an afterthought.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Under reduced motion:
- Replace **movement** (slides, scales, rises) with simple **opacity** fades (≤ instant/fast).
- Spinners → a static or minimally-animated progress indicator; shimmer → static skeleton.
- The match moment still *changes state clearly* (avatar + copy appear) but without the scale/
  ring sweep — a clean fade instead.
- Never remove *feedback*; only remove *motion*. Focus rings, state colors, and content changes
  always remain.

---

## 7. Do / Don't

✅ Do
- Animate `transform` and `opacity` (GPU-friendly, no layout thrash).
- Keep enter/exit durations short and consistent with the tokens.
- Give exits a slightly faster, ease-in feel.

❌ Don't
- Animate `width`/`height`/`top`/`left` for movement (use `transform`).
- Use bounce/overshoot/elastic curves.
- Add parallax, scroll-jacking, autoplaying looping decorative motion, or hover-scale on text.
- Stagger-animate long lists on load (it just delays the content).
