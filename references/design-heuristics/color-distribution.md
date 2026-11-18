# Color distribution and accent discipline
## 60-30-10 rule
**Why:** A limited palette with unequal visual emphasis supports hierarchy, recognition and coherence; it also reduces arbitrary design choices. This is a composition heuristic, not a pixel-count requirement.

| Role | Starting weight | Implementation |
|---|---|---|
| Dominant | 60% | Main canvas and largest quiet surfaces; usually a neutral or restrained brand tone |
| Supporting | 30% | Secondary surfaces, navigation, supporting typography or structural areas |
| Accent | 10% | Key action, selection and a small number of focal elements |

**Rule:** Choose these roles before styling components. Reuse semantic tokens and shades of the same family; let whitespace and hierarchy do most of the work. Use primary action treatment consistently. A secondary button may be outlined or text-only. Do not distribute accent equally to every card or heading.

## 60-30-10-10 rule (optional four-role variation)
Treat the four numbers as relative weights, not literal percentages: they total 110. One normalized allocation is approximately 55/27/9/9 percent. Alternatively preserve the 60/30/10 split and let semantic status colors appear only when needed, outside the decorative budget. The fourth role can be a complementary accent, contextual emphasis or a second brand color. This is our working interpretation, not a verified transcription of a specific video or an official brand standard. Do not add a fourth hue merely to satisfy the formula.

## Example: restrained payment interface
Neutral canvas `#F0F4F8`, supporting navy `#183B66`, primary blue `#006ACD`, optional green `#116E48` for a positive transaction **with sign and text**. This is a fictional example, not an official palette of any payment service. Assign distinct foreground/on-action tokens. Test normal and large text, meaningful boundaries, focus and hover against their actual backgrounds; color role alone does not ensure contrast.

![Color allocation and accent hierarchy](../../images/heuristics/color-distribution.svg)

## Practical application
- Establish a single dominant surface family per theme; prefer quiet content areas over indiscriminate colored cards.
- Use one leading accent for primary actions. Add a second expressive accent only if it has a defined role and improves the composition.
- Reserve high chroma for the focal point. Use lower-chroma surrounding surfaces to reduce visual competition.
- Choose neutrals and secondary colors with compatible undertones. Keep semantic warning/error/success independent from decorative palette proportions.
- Use tonal changes to differentiate meaningful page sections, not automatic alternation. A dashboard may use almost entirely neutral surfaces; a campaign can be more colorful.
- Include light/dark, hover, focus, active, disabled, selected, overlays and data visualization. Do not use hue alone for meaning.

**Acceptance:** Identify dominant/support/accent at a glance; primary action remains identifiable in grayscale; no arbitrary colors are introduced; roles repeat consistently across pages; measured contrast passes for each applicable state. Break the proportions when brand, content, data or accessibility requires it, and explain why.
