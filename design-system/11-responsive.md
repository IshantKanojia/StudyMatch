# 11 · Responsive Philosophy

> Design **mobile-first**, then tablet, then desktop. A student's doubt strikes anywhere — in a
> library, on a bus, at a desk — so the core flow ("find me a partner right now") must be
> flawless on the smallest screen first and *enhanced* upward, never crammed downward.

---

## 1. Principles

1. **Content parity.** The same capabilities exist on every screen size. We never hide the
   primary action (find a partner) behind a smaller viewport.
2. **Progressive enhancement.** Start with a single-column, thumb-reachable mobile layout;
   add columns, panes, and hover affordances as space allows.
3. **Reflow, don't shrink.** Layouts change *structure* at breakpoints (stack → columns), rather
   than proportionally scaling a desktop design down.
4. **Touch-first ergonomics.** Assume touch by default: 44px targets, bottom-reachable primary
   actions, sheets over hover-menus. Treat hover as an enhancement, never a requirement.
5. **One breakpoint system.** Use the shared breakpoints ([03 §3](./03-spacing-layout-grid.md));
   don't invent per-component widths.

---

## 2. Breakpoint behavior at a glance

| Aspect | Mobile (0–767) | Tablet (768–1023) | Desktop (1024+) |
|--------|----------------|-------------------|------------------|
| Grid | 4 col | 8 col | 12 col |
| Margins | `space-16` | `space-24` | `space-32`–`40` |
| Gutters | `space-16` | `space-24` | `space-24`–`32` |
| Navigation | bottom bar / hamburger drawer | icon-rail sidebar | full sidebar (240px) |
| Primary CTA | full-width, bottom-anchored | inline, prominent | inline in content/navbar |
| Modals | bottom sheet | centered modal | centered modal |
| Drawers | bottom sheet | side drawer | side drawer |
| Tables | stacked cards | condensed table | full table |
| Section rhythm | `space-40`–`48` | `space-56` | `space-64`–`96` |
| Type (display/h1/h2) | fluid min | fluid mid | fluid max |

---

## 3. Layout patterns

### App shell
- **Mobile:** single column. Top bar (56px) with logo + search entry + avatar; primary
  navigation as a **bottom tab bar** (or hamburger → drawer for secondary items). Primary
  action ("Find a partner") is a full-width button or a bottom-anchored FAB within thumb reach.
- **Tablet:** collapsible **icon-rail sidebar** (64px) + content; top bar persists.
- **Desktop:** full **240px sidebar** + content area capped at `--sm-container-lg` (1120px);
  two-pane layouts (list + detail) become available.

### The core "find a partner" flow
- Kept in a **narrow, centered `--sm-container-sm` (640px)** column at all sizes — it's a
  focused, single-task flow, so it never sprawls to full desktop width. On mobile it's simply
  full-width with `space-16` margins. This consistency reinforces "one job, done fast."

### The whiteboard session
- Full-bleed (`--sm-container-full`) at every size. On mobile: canvas + a compact bottom tool
  strip + a collapsible partner presence chip. On desktop: canvas + side tool panel + partner
  video/presence in a corner. Tools reflow but **all tools remain available**.

### Content grids (match candidates, history)
- Card grids reflow by column span: 1-up (mobile) → 2-up (tablet) → 3-up (desktop), using the
  shared gutter tokens. Cards never drop below a comfortable min-width; they wrap instead.

---

## 4. Interaction adaptations

| Desktop pattern | Mobile equivalent |
|-----------------|-------------------|
| Hover tooltip | tap-and-hold / info affordance, or omit if non-essential |
| Hover-revealed row actions | always-visible action or a "…" menu / swipe action |
| Right-side drawer | bottom sheet (swipe-to-dismiss) |
| Centered modal | bottom sheet |
| Multi-column form | single column |
| Sidebar nav | bottom tab bar + drawer |
| `⌘K` palette | full-screen search overlay |
| Dense table | stacked card list |

- **Never** rely on hover to reveal a *primary* action anywhere — it's inaccessible on touch and
  to keyboard-only users.
- Respect safe areas (notches, home indicators) with `env(safe-area-inset-*)` padding on
  bottom-anchored bars and sheets.

---

## 5. Testing matrix

Design and verify against these reference widths (the layout should be correct at any width in
between, not just at breakpoints):

| Width | Represents |
|-------|-----------|
| 320px | Smallest supported phone (a11y floor) |
| 375px | Common phone |
| 768px | Tablet portrait |
| 1024px | Small laptop / tablet landscape |
| 1280px | Standard desktop |
| 1440px+ | Large desktop |

Plus: **200% browser zoom** on desktop (treated like a narrower viewport — must reflow, not
clip), landscape phone, and OS large-text settings.

---

## 6. Do / Don't

✅ Do
- Build the mobile layout first, then add complexity for larger screens.
- Keep the primary action reachable by thumb on mobile and always visible.
- Use `min-width` media queries and `clamp()` for smooth scaling.
- Test real reflow at 320px and at 200% zoom.

❌ Don't
- Hide core features on small screens.
- Design desktop-first and squeeze it down.
- Require hover for essential actions.
- Introduce breakpoints outside the shared scale, or fixed-pixel component widths.
