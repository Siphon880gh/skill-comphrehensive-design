# Color science and harmony
## Palette procedure
1. Obtain actual brand tokens, asset colors, target audience and desired tone; do not infer a culture's color meanings from stereotypes. If no brand exists, select a direction and compare two or three coherent palette concepts only if a choice matters.
2. Build a neutral surface/foreground family, one primary accent, optional secondary accent, and distinct semantic state colors. Slightly tinted neutrals can reinforce a warm or cool brand; neutral gray is equally valid where accurate color perception matters.
3. Choose harmony intentionally: monochromatic for restraint, analogous for continuity, complementary for selective contrast, split-complementary for nuance. Treat the color wheel as a starting point; lightness and chroma control matter as much as hue.
4. Adjust perceptual lightness and chroma independently with OKLCH where supported. Maintain a coherent hue through tonal scales except when intentional adjustments improve appearance or gamut. Avoid assuming equal lightness means equal WCAG contrast. Check rendered gamut, fallback, and the actual composited color; provide tested sRGB tokens where needed.
5. Concentrate saturation around focal actions. Reduce chroma on supporting elements; warm/cool contrast may separate subject and background, but use lightness/shape as well. Extract a candidate hue from product imagery only if it fits the brand and remains accessible.
6. Create a semantic token matrix for both themes and component states. Use CSS custom properties or the existing token system, not one-off values. Include on-primary, link, focus, error, warning, success, info and disabled tokens. Data categories may need distinct colors plus labels, patterns or markers.

## Accessibility checks
WCAG AA: normal text 4.5:1; large text 3:1 (at least 24 CSS px regular or about 18.67 CSS px bold); applicable non-text component boundaries and graphical objects 3:1 against adjacent colors. Check focus visibility, forced colors, reduced transparency where appropriate, gradients, opacity, imagery and color vision deficiency. Do not claim conformance from a palette test alone. Use the existing [contrast demo](../../examples/contrast.html).

**Acceptance:** All tokens serve a named role; no unnecessary high-chroma competition; theme pairs and state combinations measured; data and status remain distinguishable without hue alone. If a brand color fails as text, keep it for decorative use or create an accessible variant rather than silently sacrificing legibility.
