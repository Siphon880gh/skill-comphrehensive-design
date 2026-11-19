# 10 — Immersive and experiential design

## Select a technique, not a buzzword
| Need | Lowest suitable technique |
|---|---|
| Small depth / tilt / perspective | CSS transforms, no canvas needed |
| Product rotation with fixed views | Optimized image sequence or video with static fallback |
| Real interactive geometry / configurator | Three.js, React Three Fiber in React, or suitable 3D engine |
| Complex GPU effects | WebGL or WebGPU with capability detection and fallback |
| Authored visual scene | Spline or offline DCC workflow, subject to asset/license/performance constraints |
| Scroll narrative | Sticky region + native scroll timeline or GSAP ScrollTrigger scrub |

Use 3D when it communicates geometry, customization, scale, narrative or an intentional brand experience. Do not add a heavy canvas to an ordinary data-entry page. If user asks for award-caliber or immersive work, propose a specific concept, narrative and visual budget; no promise of awards.

## Scene choreography
Define chapters: initial hero framing → camera/object movement → feature detail/exploded view → reassembly or resolution → next action. For each beat specify camera position/target, model transforms, light/material changes, visible HTML text, trigger or progress range, fallback and interaction affordances. Use one primary visual focus. Keep product facts and CTAs in semantic HTML, not exclusively canvas. Use stable dimensions to avoid layout shift.

For scroll-triggered 3D, play an authored camera/object animation when the scene becomes active. For scroll-controlled 3D, define a range and map normalized progress to position, quaternion, scale or timeline; use reversible interpolation. Recalculate ranges on resize/content change, clamp progress, avoid duplicate scroll listeners; dispose of scenes on unmount. Use sticky pinning only while it serves the narrative, without scroll-jacking. For a configurator, use labeled HTML controls, keyboard-accessible options and text summary of selection. For pointer effects, make touch/reduced-motion alternatives and avoid essential pointer-only actions.

## Assets and rendering
Use authorized GLB/glTF models, optimized geometry/textures (Draco/Meshopt or KTX2 where supported), appropriate lighting/materials, bounded device pixel ratio and adaptive quality. Load the poster/essential content first, lazy-load 3D near view or on interaction. Pause offscreen/hidden work, release textures/geometries/listeners on unmount, handle context loss and unsupported GPU. Avoid unbounded particle counts and full-resolution postprocessing; measure frame cost on representative devices. Provide a real static image/text fallback for no WebGL, low-powered mobile and reduced motion. Do not claim a fallback exists if only a blank canvas is shown.

## Stack decisions
Prefer existing project stack. CSS-only depth is sufficient for many effects. Three.js for camera, lights, geometry and materials; R3F only when React fits; GSAP ScrollTrigger for complex sequencing where justified; Motion for UI transitions. Check current API docs, licenses and installed versions before adding dependencies. Avoid redundant animation engines. Never silently fetch unknown 3D assets or use third-party tracking.

![Scene storyboard](../../images/immersive.svg)

[Offline scroll-controlled CSS 3D demo](../../examples/scroll-3d.html) and [Three.js sample](../../examples/threejs/README.md). CSS demo is not WebGL; the Three.js sample requires local setup and a dependency.

## Acceptance
User can understand and complete the page without 3D. Keyboard, touch, backward scroll, resizing, reduced motion, loading failure and context loss have usable behavior. Test performance, memory and visual continuity on representative devices. No unsupported claim of GPU performance or accessibility.

## Practical craft references
- [Motion Craft](../design-heuristics/motion-craft.md)

## User choice gate
For new creative experiences, offer none, CSS depth, scroll-triggered 3D, scroll-controlled 3D or direct interactive 3D when the choice matters. Follow [design orchestration](../design-orchestration.md). Never infer that a high design intensity requires a 3D dependency; preserve accessible content and fallback.
