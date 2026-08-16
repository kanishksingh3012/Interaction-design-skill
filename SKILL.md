---
name: interaction-design
description: Design and implement microinteractions, motion design, transitions, loading states, toasts/notifications, drag-and-drop, and gesture-based interactions in either React+Framer Motion or vanilla HTML/CSS/JS. Use this whenever adding polish to UI interactions, implementing loading or empty states, building a toggle/toast/drag interaction, or creating hover/focus feedback — even if the user just says "make this feel nicer" or "add some animation," and regardless of whether the project uses React or plain HTML/CSS/JS.
---

# Interaction Design

Motion, feedback, and state transitions that communicate — not decorate. This skill covers the theory once, then hands off to a framework-specific reference for implementation.

## Step 1: Pick your stack

Check the project before writing any code — don't default to React.

| Signals in the codebase | Use |
|---|---|
| `package.json` has `react`, `framer-motion`; `.tsx`/`.jsx` files | `references/react-framer.md` |
| Plain `.html`/`.css`/`.js`, no build step, or the user says "vanilla" | `references/vanilla-css.md` |
| Unclear / greenfield | Ask, or default to vanilla — it's dependency-free and the patterns port to React later if needed |

Read only the one reference file you need. Both cover the same set of patterns (button feedback, loading states, toggles, page transitions, ripple, toast/notification, drag-and-drop, swipe gestures) so the choice doesn't limit what you can build — only how it's implemented.

## Core Principles (apply to both stacks)

### Purposeful motion

Every animation should do one of these jobs. If it doesn't, cut it:

- **Feedback** — confirm a user action occurred
- **Orientation** — show where an element came from or is going
- **Focus** — direct attention to a change that matters
- **Continuity** — preserve context across a transition

### Timing

| Duration | Use case |
|---|---|
| 100–150ms | Micro-feedback (hovers, clicks) |
| 200–300ms | Small transitions (toggles, dropdowns) |
| 300–500ms | Medium transitions (modals, page changes) |
| 500ms+ | Complex, choreographed sequences — use sparingly |

### Easing

```css
--ease-out: cubic-bezier(0.16, 1, 0.3, 1);   /* Decelerate — entering */
--ease-in: cubic-bezier(0.55, 0, 1, 0.45);   /* Accelerate — exiting */
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1); /* Both — moving between states */
--spring: cubic-bezier(0.34, 1.56, 0.64, 1);  /* Overshoot — playful, use deliberately */
```

Prefer `transform` and `opacity` for anything animated — they're the only properties that run on the compositor thread without triggering layout/paint. Animating `width`, `height`, `top`, or `left` causes jank; use `transform: scale()` / `translate()` instead.

## Accessibility — non-negotiable, not optional polish

These map directly to the patterns below. Skipping one of these while implementing the matching pattern is an incomplete implementation, not a stylistic choice:

1. **Reduced motion** — every non-trivial animation needs a `prefers-reduced-motion` fallback. Both reference files show this per-pattern.
2. **Focus-visible** — anything with a hover state needs an equivalent keyboard-focus state (`:focus-visible`, not `:focus`, to avoid showing rings on mouse clicks). Hover-only feedback excludes keyboard users entirely.
3. **ARIA-live regions** — toasts, inline validation, and other notifications that appear without moving focus must be in an `aria-live="polite"` (or `"assertive"` for errors/urgent) region, or screen-reader users never learn they appeared.
4. **Touch targets** — interactive elements should be ≥44×44px (or have adequate padding to reach it), especially for anything gesture- or swipe-based, where small targets make dismissal accidental or impossible on a touchscreen.
5. **Focus management on transitions** — after any route/page change, move focus to the new content (typically its heading). Without this, keyboard and screen-reader users stay focused on an element that no longer exists, with no signal anything happened. This is WCAG 2.4.3, not stylistic.
6. **Keyboard equivalents for gestures** — swipe, long-press, pinch, and drag all have a non-gesture fallback in the patterns below (a button, a keyboard handler, or both). A gesture-only interaction is a hard block for keyboard-only and many motor-impaired users, not a degraded experience — treat it as a missing feature, not missing polish.

## Common Failure Modes

- **Janky animations** — animating layout properties instead of `transform`/`opacity`
- **Over-animation** — motion on every state change causes fatigue, not delight; reserve it for changes worth noticing
- **Blocking interactions** — never disable user input for the duration of an animation; let people interrupt or skip
- **Memory leaks** — clean up timers/listeners tied to animations on unmount/removal
- **Silent notifications** — a toast with no `aria-live` region is invisible to screen readers even though it's visually correct

## Next step

Go to `references/react-framer.md` or `references/vanilla-css.md` now for working code covering: button microinteractions, skeleton/progress loading states, toggles, page transitions (with focus management), ripple feedback, toast/notification systems, drag-and-drop, swipe-to-dismiss, long-press, and pinch-to-zoom — each with the accessibility requirements above built in, not bolted on after.
