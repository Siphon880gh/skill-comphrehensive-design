# 05 — Visual identity and creative direction

## Establish an art direction
Describe a concept in one sentence (e.g. calm editorial precision). Choose 2–3 visual attributes, a reference direction, an emphasis strategy and an intensity. Respect existing brand assets. Avoid indiscriminately applying popular gradients, glass, bento grids, giant headings or a dark palette. These techniques can be appropriate if they serve the concept.

| Direction | Typical craft | Appropriate when |
|---|---|---|
| Swiss/editorial | Grid, asymmetric hierarchy, precise alignment | Publishing, design, professional communication |
| Luxury/editorial | Restrained colors, generous whitespace, refined serif | Premium identity supported by real assets |
| Minimal functional | Clear labels, subtle surfaces, limited decoration | Task-heavy product UI |
| Neo-brutalist | Bold shapes, contrast, visible borders | Expressive brand, not high-risk workflow by default |
| Cinematic | Art-directed imagery, paced chapters, dramatic scale | Narrative campaign, product reveal |
| Organic | Natural forms, softer palette, tactile imagery | Brand identity and context support it |
| Retro-futurist | Deliberate references, strong typography, custom accents | Specific creative direction, not a generic tech shorthand |

## Typography and font pairing
Choose roles: display/headline, body/UI, optional code/data. One family with multiple weights often suffices. Pair a distinctive display serif with a highly legible sans; or pair a neutral sans with monospace only for code/tabular context; or use two compatible sans families with clear role contrast. Compare x-height, proportions, stroke contrast, character coverage and numeral legibility. Avoid two nearly identical families with no functional distinction. Example pairings (availability/license must be checked): Fraunces + Source Sans 3; Playfair Display + DM Sans; IBM Plex Sans + IBM Plex Mono. Use real fonts only when available and permitted, system fallbacks otherwise.

Set tokens for type scale, line height, weight and tracking. Example body 16px/1.5, caption 13–14px where appropriate, section heading 24–32px, display 40–72px fluid via clamp; adjust for platform/content and user settings. Target comfortable reading measure around 45–75 characters for long prose; don't enforce on tables. Use tabular numerals for aligned metrics, no excessive all-caps. Prefer WOFF2, subset carefully for language coverage, font-display swap/optional where appropriate, and test layout shift. Do not ship font files without licensing.

## Color and contrast
Start from brand colors or a reasoned palette. Define semantic tokens for canvas, raised surface, alternate surface, primary/secondary text, border, accent, action/on-action, focus, error, warning, success and info. Map variants (hover/pressed/disabled) and light/dark themes. Use accent sparingly. Do not assume a hue is appropriate based solely on audience stereotypes. Prefer perceptually coherent adjustments (e.g. OKLCH with fallback and gamut checks). Test final composited colors including gradients, overlays, opacity and imagery, not only token values. WCAG AA normal text 4.5:1, large text 3:1, applicable non-text UI 3:1; see Level 11. Color is never the sole status cue.

## Awwwards-inspired creative craft
Use [Awwwards](https://www.awwwards.com/), [CSS Design Awards](https://www.cssdesignawards.com/), [SiteInspire](https://www.siteinspire.com/) as inspiration, not a template to copy. Extract principles: distinctive editorial composition, custom visual assets, deliberate type, narrative pacing, restrained surprise, precise interactions. Inspect actual reference pages when available and record what technique serves the brief. Do not reproduce proprietary assets, code, or a distinctive complete design. Do not claim award-winning status.

Avoid generic AI aesthetic by making a clear concept and composing for the real content; not by blindly banning popular fonts or colors. A conventional interface is appropriate where predictability matters. Use real image content, meaningful cropping, aspect ratios and alt text, not decorative filler.

![Typography and semantic palette](../../images/visual-identity.svg)

## Acceptance
Can the visual direction be explained in relation to the brand and audience? Are font roles consistent, contrast verified, assets licensed and responsive? Does novelty strengthen the content rather than compete with it?

## Practical craft references
- [Color Distribution](../design-heuristics/color-distribution.md)
- [Color Harmony](../design-heuristics/color-harmony.md)
- [Typography Craft](../design-heuristics/typography-craft.md)
- [Visual Quality](../design-heuristics/visual-quality.md)
