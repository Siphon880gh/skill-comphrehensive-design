# 04 — Composition and spatial design

## Framing and grouping
Use whitespace first, then subtle surface change, then border or elevation when stronger containment is useful. Put a coherent related group (e.g. address fields and validation, or a chart with legend and filters) inside one panel, not a separate card around every line. Give groups informative headings and consistent padding. Avoid nested card stacks and meaningless rounded rectangles. Match the boundaries to content semantics.

## Section rhythm
Separate major page sections through whitespace, heading, layout variation, a tonal background shift or a rule. Alternating white and tinted surfaces can help long landing pages read as distinct chapters. Do not alternate mechanically; reserve bold brand-colored bands for meaningful moments and recalculate text/control contrast on each surface. Avoid using color alone as the boundary signal. Preserve a consistent content max-width and gutters across full-bleed sections.

## Layout and alignment
- Establish a responsive grid: e.g. 12 columns wide, 6 medium, 4 narrow, but choose based on content. CSS Grid for two-dimensional relationships, Flexbox for one-dimensional flows. Avoid fixed pixel positioning for content.
- Use a coherent spacing scale (e.g. 4, 8, 12, 16, 24, 32, 48, 64, 96 px). Smaller gaps within related groups; larger gaps between groups. Use fluid section spacing where appropriate.
- Align text baselines, card edges, form controls and column gutters. Use asymmetric layouts when hierarchy or storytelling justifies them, not arbitrary offset.
- Match density to work: compact rows for expert scanning, comfortable whitespace for reading and marketing. Allow zoom and text wrapping; never truncate essential information without access to full text.
- Make hierarchy with scale, weight, position, whitespace and restrained color. Use one dominant focal point per view when possible. Avoid uniform emphasis and decorative noise.
- Use elevation for layering or interactivity; distinguish modal overlays from static panels. Use borders, shadows and radii as tokens rather than random per-card choices.

![Framing and section rhythm](../../images/composition.svg)

## Acceptance
At a glance, can users tell which elements belong together and where each section begins? Does the same hierarchy survive mobile reflow, 200% zoom, long text and empty data? Remove containers that convey no relationship.

## Practical craft references
- [Spatial Craft](../design-heuristics/spatial-craft.md)
- [Typography Craft](../design-heuristics/typography-craft.md)
