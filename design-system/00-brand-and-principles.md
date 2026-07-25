# 00 · Brand & Design Principles

> The foundation beneath the foundation. Everything downstream — color, type, motion —
> exists to express what is written here.

---

## 1. Brand positioning

**StudyMatch** is the fastest way to stop being stuck. A student hits a wall on a problem,
opens StudyMatch, and within seconds is working the problem out with a peer who is studying
the exact same thing, on a shared whiteboard.

We are a **precision instrument for one high-intent moment**, not a destination to browse.

| We are | We are not |
|--------|------------|
| A tool you open with a purpose | A place you hang out |
| Instant, focused, momentary | Persistent, feed-based, endless |
| Peer-to-peer and equal | Broadcast, teacher-to-many, or audience-based |
| Academic and calm | Playful, gamey, or attention-seeking |
| Private and safe | Public and performative |

**Explicitly not:** Discord, Zoom, Teams, Google Meet, Slack, Omegle, or social media.
When a design decision starts to resemble any of those, it is wrong.

---

## 2. Brand personality

The identity should feel:

**Professional · Modern · Clean · Focused · Calm · Academic · Minimal · Premium**

Held in tension, deliberately:

- **Friendly, without being childish.** Warm micro-copy and one moment of celebration —
  never mascots, confetti storms, or emoji soup.
- **Confident, without being corporate.** Direct and self-assured — never stiff, jargon-y,
  or enterprise-gray.
- **Elegant, without being luxurious.** Refined restraint — never ornamental, gold-trimmed,
  or precious.
- **Simple, without being empty.** Generous space with clear intent — never barren or lazy.

### Brand mood in three words per axis
- **Feels like:** a well-lit library desk, a clean notebook, a quiet study room at 11pm.
- **Sounds like:** a sharp classmate who explains things clearly and never wastes your time.
- **Moves like:** a page turning — deliberate, quiet, physical, never bouncy.

---

## 3. Voice & tone

We write like a smart, generous peer — not a brand, not a bot, not a professor.

**Principles**
- **Short.** Prefer 1 sentence over 2. Prefer 5 words over 9.
- **Human.** "Find a study partner," not "Initiate a matchmaking session."
- **Active & present.** "We're finding your match…" not "A match is being located."
- **Reassuring under pressure.** The user is often stressed and stuck. Never add friction or
  guilt. Never blame the user in error states.
- **No hype.** No "amazing," "revolutionary," "10x." The product's speed is the proof.

**Micro-copy examples**

| Context | ✅ Say this | ❌ Not this |
|--------|-----------|-----------|
| Primary CTA | Find a study partner | Get Started Now! |
| Searching state | Finding someone studying **Calculus II**… | Please wait, matchmaking in progress |
| Match found | Matched. Say hi 👋 | SUCCESS! Connection established |
| No match yet | No one's on this topic right now. We'll ping you the moment someone is. | Error: no results found |
| Leaving a session | Leave this study session? | Are you sure you want to terminate? |
| Empty inbox | Nothing here yet — your solved doubts will show up here. | No data available |

Emoji: allowed, **rarely**, and only to add human warmth (a single 👋 at a match). Never as
decoration, never in error states, never more than one at a time.

---

## 4. The ten design principles

These are the tie-breakers. When two solutions seem equal, the one that better serves a
higher-numbered-priority principle wins.

**1. One job, done fast.**
Every screen has a single primary action. The path from "I'm stuck" to "I'm matched" should
be the shortest thing on screen. Cut steps before adding them.

**2. Calm by default, energetic at the match.**
The interface is quiet, spacious, and low-contrast in its chrome — so the *content* (the
problem, the partner, the whiteboard) is the loud thing. We spend our one burst of energy,
color, and motion on **the moment a match is found**. Nowhere else.

**3. Clarity beats cleverness.**
Obvious over impressive. A boring, instantly-understood layout beats a novel one that needs
a tutorial. No mystery-meat icons, no hidden gestures for primary actions.

**4. Content first, chrome last.**
UI should recede. Toolbars, borders, and backgrounds are near-invisible until needed. The
whiteboard and the two students are the product; everything else is scaffolding.

**5. Consistency is a feature.**
Same spacing rhythm, same motion curves, same words for the same concepts, on every screen.
Predictability is what makes a product feel "designed by a team."

**6. Show state honestly.**
Searching, matched, waiting, disconnected, ended — the user always knows exactly what is
happening and what happens next. Never fake progress; never leave a dead-end.

**7. Trust is designed, not claimed.**
Legible type, real contrast, honest empty states, respectful permissions, clear presence and
identity. Safety cues (who you're matched with, how to leave) are always one glance away.

**8. Respect attention and time.**
No pop-ups begging for engagement. No red-dot addiction loops. No infinite feeds. We are
proud when a user closes the app quickly *because they got unstuck.*

**9. Motion with intention.**
Animation exists to explain change (where did this come from, where did it go), never to
entertain. If an animation doesn't aid understanding, delete it.

**10. Accessible by construction.**
Contrast, focus, keyboard, and screen-reader support are designed in from the token level up
— not bolted on. If it isn't accessible, it isn't done.

---

## 5. Anti-patterns — the "AI-generated look" we reject

This system was built specifically to **not** look machine-generated or template-derived.
The following are banned unless there is an extraordinary, documented reason.

- ❌ **Purple-to-pink hero gradients** and rainbow gradient text.
- ❌ **Random colorful "blobs,"** floating orbs, aurora backgrounds, mesh gradients.
- ❌ **Oversized rounded corners everywhere** (pill-shaped cards, 24px+ radius on containers).
- ❌ **Heavy glassmorphism** — frosted blur panels stacked on busy backgrounds.
- ❌ **Neumorphism** — soft extruded "puffy" shadows.
- ❌ **Dashboard clutter** — walls of widgets, sparkline noise, vanity metrics.
- ❌ **Inconsistent spacing** — arbitrary pixel values instead of the scale.
- ❌ **Generic startup-template layouts** — three-icon feature rows, "As seen on" logo walls.
- ❌ **Material Design defaults** — the ripple, the raised FAB, the exact MUI blue/elevation.
- ❌ **Bootstrap look** — default `.btn-primary`, jumbotrons, that specific card shadow.
- ❌ **Tailwind demo aesthetic** — `indigo-500` + `slate` + Inter + the default shadow-xl card.
- ❌ **Drop-shadow overload** — heavy, dark, or long shadows; shadows used for decoration.
- ❌ **Over-animation** — bouncing, spinning, parallax, scroll-jacking, springy overshoot.
- ❌ **Emoji as UI**, stock "diverse team" photography, and 3D claymorphic illustrations.

> **The tell of premium design is restraint.** Linear, Notion, Arc, Stripe, Apple, GitHub,
> Raycast, and Vercel feel expensive because of what they leave out. We study *why* they
> feel premium — spacing discipline, tight hierarchy, quiet color, purposeful motion,
> obsessive consistency — and we apply the reasoning, never the copy.

---

## 6. What "done well" looks like

A screen is on-brand when:

- A stressed student understands the primary action in **under one second**.
- You could remove one more thing and it would feel worse — but not before.
- The spacing forms a clear, even rhythm you could measure with a ruler.
- Color is 90% neutral; the brand color appears only where action or identity lives.
- Nothing moves unless something changed.
- It reads perfectly at 200% zoom and passes AA contrast without special-casing.
- It looks like it belongs to the same product as every other screen.
