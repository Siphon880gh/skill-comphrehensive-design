# Motion and animation craft
Start with a reason: acknowledge input, explain spatial change, guide attention, reveal a relationship or tell a story. Repeated high-frequency actions generally need less motion. Ask the user before adding costly immersive effects when they have not expressed a preference.

| Technique | Starting approach | Exception / test |
|---|---|---|
| Press feedback | Fast, subtle scale or color change; 100–180ms | No delay to activation or motion-only state cue |
| Entrances | Fade/translate or small scale change near final state, ease-out | Do not hide essential content before scripts load |
| Exits | Brief ease-in or direct transition | Remove without animation if delay harms task |
| Moving between positions | Ease-in-out or interruptible spring | Reversal should remain continuous, not jump |
| Stagger | Small offsets across a few related elements | Avoid waiting for large lists or repeated navigation |
| Directional transitions | Direction reflects navigation hierarchy | Preserve orientation and keyboard focus |
| Accordion | Transition height/layout only when beneficial; retain semantics | Avoid fixed max-height clipping; reduced motion |
| Tooltip | Reasonable initial hover/focus delay; shorter subsequent nearby reveals where supported | Dismissible, hoverable and persistent where applicable; touch alternative |
| Drag/elastic feedback | Mild boundary resistance; preserve input state | Offer accessible non-drag controls; do not trap scroll |
| Error feedback | Clear text and focus; optional brief restrained motion | Avoid repeated shaking or motion-only error information |
| Theme changes | Change intentional properties rather than blanket transition | Avoid transitions on initial render and unintended focus/contrast flicker |

Prefer transforms/opacity for animation when appropriate; profile real rendering instead of assuming GPU acceleration. Avoid `transition: all`. Use shared duration and easing tokens, `prefers-reduced-motion`, interruptible transitions, and explicit cleanup. Avoid custom scroll hijacking, autoplay without controls, flashing and inaccessible pinned content. Scroll-triggered starts a timed sequence at a threshold; scroll-controlled maps progress to scroll. Choose the simpler technique that communicates the idea.

For 3D, choose CSS depth, rendered image sequence, or realtime model only as justified by purpose and budget. Provide static HTML/text and usable fallback for slow devices, unsupported graphics or reduced motion. Read [Level 10](../10-immersive-design/guide.md) and the [orchestration guide](../design-orchestration.md).

**Acceptance:** Every animation has a purpose, timing and fallback; rapid repeated input does not queue stale transitions; interactions remain operable at any animation phase; no motion blocks completion; performance verified when possible.
