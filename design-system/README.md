# StudyMatch — Design System

**Version 1.0 · "Foundation"**
Owner: Product Design · Status: Source of Truth · Last updated: 2026-07-25

---

## What this is

This is the complete visual and interaction foundation for **StudyMatch** — the single
source of truth that every future screen, component, and interaction must follow.

It is intentionally **specification-first**. It does not contain application pages, React
components, routing, or business logic. It defines *how the product should look, feel, and
behave* so that anyone building a screen makes the same decisions we would.

> **StudyMatch exists to solve one problem extremely well:**
> *"I have a doubt right now. Find me another student studying this topic."*
>
> Every token, component, and motion rule in this system is chosen to reinforce that
> mission — fast matching, focused problem-solving, and calm confidence.

---

## The product in one paragraph

StudyMatch is a peer-to-peer academic collaboration platform. A student with a live doubt
is matched, in seconds, with another student studying the same topic, and the two solve the
problem together on a shared whiteboard. It is **not** a chat app, a meeting tool, a social
network, or a place to hang out. It is a purpose-built tool for one high-intent moment. The
design system exists to keep that moment fast, trustworthy, and free of clutter.

---

## How to read this system

| # | Document | What it defines |
|---|----------|-----------------|
| 00 | [Brand & Design Principles](./00-brand-and-principles.md) | Personality, voice, the 10 principles, anti-patterns |
| 01 | [Color](./01-color.md) | Full semantic color system, light + dark, contrast data |
| 02 | [Typography](./02-typography.md) | Type families, the full type scale, usage rules |
| 03 | [Spacing, Layout & Grid](./03-spacing-layout-grid.md) | Spacing scale, grids, containers, radius |
| 04 | [Elevation & Shadows](./04-elevation-shadows.md) | The elevation model and shadow tokens |
| 05 | [Buttons](./05-buttons.md) | Every variant, size, and state |
| 06 | [Forms & Inputs](./06-forms.md) | Inputs, selection controls, validation |
| 07 | [Components](./07-components.md) | Cards, modals, nav, toasts, tables, and more |
| 08 | [Iconography](./08-iconography.md) | Icon style, grid, sizing, usage |
| 09 | [Motion](./09-motion.md) | Timing, easing, choreography, reduced motion |
| 10 | [Accessibility](./10-accessibility.md) | WCAG AA baseline and requirements |
| 11 | [Responsive Philosophy](./11-responsive.md) | Mobile-first behavior and breakpoints |
| — | [`tokens/tokens.css`](./tokens/tokens.css) | Copy-paste CSS custom properties (light + dark) |
| — | [`tokens/tokens.json`](./tokens/tokens.json) | Platform-agnostic token export |

---

## Naming & token conventions

Tokens follow a **semantic-first** naming model. We reference *roles*, not raw values.

```
--sm-<category>-<role>-<variant?>-<state?>

--sm-color-primary            /* role */
--sm-color-primary-hover      /* role + state */
--sm-color-text-secondary     /* role + variant */
--sm-space-16                 /* scale step, value in px */
--sm-radius-md
--sm-shadow-card
--sm-font-size-body
```

- `sm` = StudyMatch namespace. It prevents collisions in any host environment.
- **Never** hard-code a hex, px shadow, or magic number in a screen. If a value you need
  does not exist as a token, that is a signal to extend the system deliberately — not to
  improvise locally.
- Primitive values (e.g. `--sm-indigo-600`) exist but are **private**. Screens consume
  semantic tokens (`--sm-color-primary`) so that rethemeing and dark mode "just work."

---

## Design tenets (the short version)

1. **One job, done fast.** Reduce every screen to the shortest path to a match.
2. **Calm by default, energetic at the match.** Restraint everywhere, one moment of delight.
3. **Clarity beats cleverness.** If a user has to think about the UI, we failed.
4. **Consistency is a feature.** Same spacing, same motion, same words, everywhere.
5. **Accessible is non-negotiable.** WCAG AA is the floor, not the goal.

The full articulation lives in [00 — Brand & Design Principles](./00-brand-and-principles.md).

---

## Governance

- This system is **versioned**. Breaking changes to tokens or component contracts require a
  minor/major version bump and a changelog entry.
- Proposals to add or change a token, component, or pattern should include: the problem, why
  existing tokens don't solve it, and the accessibility implications.
- When in doubt, prefer **removing** something over adding. The system stays small on purpose.
