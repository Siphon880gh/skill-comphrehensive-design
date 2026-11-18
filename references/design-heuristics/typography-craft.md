# Typography craft
- **Role pairing:** Use one strong family or a complementary display/body pair. Compare x-height, stroke weight, widths, language coverage and numeric forms. Use a monospace face only when appropriate for technical data. Avoid arbitrary font switching; check licenses and fallbacks.
- **Scale:** Pick a limited modular or hand-tuned hierarchy (e.g. 14, 16, 20, 24, 32, 48 px). A 1.2 or 1.25 ratio can start a scale; do not force exact arithmetic on content. Use fluid sizing with sensible bounds, readable text at zoom, and native semantics independent of visual size.
- **Leading and tracking:** Large headlines may benefit from tighter leading (e.g. 1.1–1.2); body text often works at 1.4–1.65. Adjust to face, language and available measure. Do not clip ascenders/descenders or impose tight tracking on body text. Headings should sit closer to the content they introduce than the preceding section.
- **Baseline alignment:** Align prices and units or mixed-size text on a shared baseline when they form one phrase (`align-items: baseline`). Center visually only where the content relationship calls for it. Use tabular numerals for changing metrics and columns of numbers; align amounts consistently.
- **Weight and layout stability:** Avoid making all headings bold or every label uppercase. If active tabs change weight, reserve the widest label width or signal the state with underline/color/icon without moving neighboring controls. Avoid shifts when loading fonts; choose compatible fallback metrics.
- **Wrapping:** Use readable line lengths for long prose (roughly 45–75 characters), keep short headings naturally balanced where supported, allow localized text to wrap, and reserve ellipsis for cases with an accessible way to recover the full value.
- **Optical corrections:** Align visible glyphs, not just bounding boxes. Adjust exceptional icon/text offsets locally; do not break shared grid systems unnecessarily.

![Baseline and component geometry examples](../../images/heuristics/spatial-craft.svg)

**Acceptance:** Type roles are immediately clear, text reflows with zoom and localization, related mixed-size elements align, state changes do not shift adjacent controls, and dense data remains readable.
