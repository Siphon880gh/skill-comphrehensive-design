# 09 — Motion design and choreography

Motion should clarify state, causality, hierarchy or narrative. Design transitions to communicate where something comes from, where it goes and what changes. For expressive marketing, movement may also establish atmosphere; avoid distracting from reading or task execution.

| Motion type | Typical starting duration | Easing choice |
|---|---|---|
| Hover/press | 100–200 ms | ease-out or short standard curve |
| Tooltip/menu | 150–250 ms | ease-out enter, ease-in exit |
| Drawer/modal | 200–350 ms | decelerate on enter, accelerate on exit |
| Shared-element/layout | 200–500 ms | ease-in-out or well-tuned spring |
| Page/section reveal | 300–700 ms | ease-out, modest stagger |
| Cinematic beat | 600–1500 ms | narrative-specific, interruptible |
| Scroll-linked | Driven by scroll progress | Linear mapping unless deliberate interpolation |

Suggested tokens, not standards: `--ease-out: cubic-bezier(.16,1,.3,1)`, `--ease-in: cubic-bezier(.4,0,1,1)`, `--ease-standard: cubic-bezier(.2,.65,.3,1)`, `--duration-fast:150ms`, `--duration-medium:280ms`. Linear fits steady motion; springs suit physical interactions, but avoid needless bouncing/overshoot, especially task-heavy apps. Do not delay immediate feedback. Exit often shorter than entry. Limit stagger to avoid making users wait; animate coherent groups. Use transform/opacity where practical, profile other effects. Avoid animate-all; reserve layout animation for cases needing it (FLIP, view transitions or controlled layout changes). Avoid permanent `will-change`.

## Scroll-triggered versus scroll-controlled
Triggered: when a section enters a threshold, play a time-based sequence; decide whether to replay, reverse or run once. Use IntersectionObserver or library trigger. Keep content visible without JS. Controlled/scrubbed: map position in a defined scroll range to animation progress, including reverse scroll. Use native scroll-driven animations when supported, or a scoped requestAnimationFrame/GSAP ScrollTrigger fallback. Keep natural document scrolling, keyboard access, resizing and anchor navigation; never globally hijack wheel/touch. Avoid hiding readable content in sticky scenes.

## Choreography
Create a storyboard: trigger, start/end state, timing, easing, order, interruption/reversal behavior and fallback. Use shared-element transitions for continuity, subtle mask reveals for narrative, parallax only at appropriate intensity, and motion tokens for consistency. Prefer a single clear focal movement over many concurrent effects. For long running motion provide pause/stop controls when applicable. Avoid flashing and vestibular effects. Respect `prefers-reduced-motion` dynamically; reduce nonessential movement to static or minimal transitions and preserve all content.

![Motion curves and scroll mapping](../../images/motion.svg)

Open [easing demo](../../examples/easing.html) and [scroll demo](../../examples/scroll-3d.html) locally for interactive examples. The CSS 3D demo illustrates the distinction without libraries.

## Acceptance
Motion has a stated purpose, is interruptible where needed, doesn't block interaction or reading, respects reduced motion, avoids layout shifts and stays smooth on target devices. Measure rather than assume animation performance.

## Practical craft references
- [Motion Craft](../design-heuristics/motion-craft.md)
