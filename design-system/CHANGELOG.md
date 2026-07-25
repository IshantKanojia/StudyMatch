# Changelog — StudyMatch Design System

All notable changes to the design system are recorded here. The system is versioned;
breaking changes to tokens or component contracts require a version bump.

Format: [Keep a Changelog](https://keepachangelog.com) · Versioning: SemVer.

## [1.0.0] — 2026-07-25 · "Foundation"

Initial release. Establishes the complete visual and interaction foundation.

### Added
- **Brand & principles** — positioning, personality, voice & tone, ten design principles,
  and the explicit anti-pattern ("AI-generated look") list.
- **Color system** — semantic tokens for brand, accent, status, surfaces, text, and state,
  with private Ink/Indigo/Teal/status primitive ramps. Light mode complete; dark mode planned
  and token-mapped. All key pairings contrast-checked (WCAG AA/AAA).
- **Typography** — Inter + JetBrains Mono pairing; full 14-step type scale with weights, line
  heights, tracking, usage, and fluid heading `clamp()` values.
- **Spacing, layout & grid** — 13-step base-4 spacing scale; 12/8/4-column responsive grids;
  containers; z-index scale; border-radius scale.
- **Elevation & shadows** — 6-level elevation model with 5 layered, Ink-hued shadow tokens
  and a component→level map.
- **Buttons** — 8 variants × 3 sizes × 6 states, hierarchy rules, loading/match behavior.
- **Forms** — shared field foundations, all control types, validation timing & presentation.
- **Components** — contracts for cards, modals, drawers, tooltips, menus, navigation, tabs,
  accordions, badges, avatars, empty/loading states, toasts, alerts, tables, lists, chips/pills.
- **Iconography** — Lucide (1.75px stroke) with sizing, color, a11y, and a canonical icon map.
- **Motion** — duration/easing tokens, choreography recipes, signature "match" moment,
  reduced-motion strategy.
- **Accessibility** — WCAG 2.1 AA baseline, keyboard model, SR semantics, targets, a11y DoD.
- **Responsive philosophy** — mobile-first behavior, breakpoint adaptations, testing matrix.
- **Tokens** — `tokens/tokens.css` (CSS custom properties, light + dark) and
  `tokens/tokens.json` (platform-agnostic export).
- **`reference.html`** — a living specimen sheet that renders the tokens.

### Notes
- No application pages, React, backend, or database — by design. This is the specification and
  token foundation only.
