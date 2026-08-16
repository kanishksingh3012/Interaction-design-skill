# interaction-design

A Claude Skill for implementing microinteractions, motion, and UI feedback patterns — button feedback, loading states, toggles, page transitions, ripple, toast/notification systems, drag-and-drop, swipe-to-dismiss, long-press, and pinch-to-zoom.

Two implementation tracks:
- `references/react-framer.md` — React + Framer Motion
- `references/vanilla-css.md` — plain HTML/CSS/JS, no dependencies

`SKILL.md` covers the framework-agnostic theory (timing, easing, accessibility requirements) and routes to the right reference file based on the codebase it's used in.

Every pattern includes its accessibility requirement inline (focus-visible, aria-live, touch targets, keyboard fallbacks for gestures) rather than as a separate afterthought section.

## Use

Load into Claude as a Skill (`.skill` file included), or point Claude at `SKILL.md` directly.
