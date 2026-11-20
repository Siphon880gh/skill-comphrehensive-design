# Design Scoreboard — rubric v1.0

Use this independent rubric for every design engagement, before design work and again at delivery. It combines design critique and implementation audit while keeping their evidence distinct. Read the [assessment workflow](assessment-workflow.md) first. The numerical result is a structured judgment, not a validated scientific measure or accessibility certification.

## Scale (each dimension)

| Score | Anchor |
|---|---|
| 0 | Required dimension absent or fundamentally fails in observed evidence. |
| 1 | Major problems materially interfere with the objective. |
| 2 | Partly effective; meaningful weaknesses remain. |
| 3 | Effective and coherent; only limited improvements remain. |
| 4 | Excellent for the stated context; applicable checks supported by strong evidence. |
| N/A | Genuinely outside agreed scope; explain why. Do not use to hide a missing requirement. |
| U | Applicable but unverified / insufficient evidence. Do not invent a score. |

Assign integer 0–4 using the weakest consequential issue as context, not a blind checklist count. A missing required feature observed in a build is a failure, not U. A screenshot cannot prove keyboard, flow, performance or implementation behavior. A score of 4 needs evidence for the applicable checks; partial evidence must be labeled and insufficient evidence is U. Do not penalize intentional simplicity or absence of optional 3D. Do not double count a single defect as multiple independent findings; cross-reference it when it genuinely affects multiple dimensions.

## Twenty weighted dimensions

Weights are original defaults, not official Impeccable weights. They total 100 before applicability exclusions. Keep the same weights throughout a comparison. The numbers below are stable IDs.

| ID | Dimension | Weight | Level(s) | What to inspect |
|---|---|---:|---|---|
| 01 | Product and audience fit | 6 | 1 | Audience, task, success criteria, context and design intensity are aligned; no invented user research. |
| 02 | Information architecture | 7 | 2 | Content order, labels, grouping, navigation, findability and page archetype support the main task. |
| 03 | UI patterns and components | 5 | 3 | Patterns suit the task and platform; avoid unnecessary modals, unfamiliar controls or redundant steps. |
| 04 | Layout and composition | 8 | 4 | Grid, alignment, framing, spacing, density, section rhythm, balance and focal points work at intended sizes. |
| 05 | Aesthetics and creative direction | 7 | 5 | Coherent, distinctive, appropriate visual identity; intentional imagery and craft; no gratuitous novelty. |
| 06 | Typography | 5 | 5 | Typeface pairing or single-family rationale, scale, weights, line height, line length and legibility. |
| 07 | Color and visual contrast | 5 | 5,11 | Brand-fit palette, disciplined accent roles, perceptual hierarchy; check actual color pairs and semantic states. |
| 08 | UX writing and content | 5 | 7 | Clear action labels, headings, accurate claims, suitable tone, helpful instructions and feedback. |
| 09 | Usability and cognitive load | 7 | 6 | Relevant original 20 laws, recognition, simplicity, error prevention, user control, task efficiency. |
| 10 | Interaction and state feedback | 5 | 8 | Keyboard, hover where relevant, focus, pressed, selected, pending, empty, error and success behavior. |
| 11 | Flow and recovery | 5 | 2,3,6,8 | Primary journey completion, back/cancel/undo, state preservation, validation and recovery from errors. |
| 12 | Motion and easing | 3 | 9 | Purpose, timing, easing, continuity, interruptibility and reduced-motion alternatives; N/A if no meaningful animation is in scope. |
| 13 | 3D and immersive experience | 3 | 10 | Narrative fit, camera/scene behavior, scroll or pointer control, model quality and accessible lightweight fallback; N/A if not in scope. |
| 14 | Accessibility | 7 | 11 | Semantics, accessible names, keyboard/focus, contrast, text scaling, target sizes, motion and alternatives; verify applicable WCAG criteria. |
| 15 | Responsive and adaptive design | 5 | 11 | Mobile/desktop or platform sizes, touch, zoom/reflow, overflow, orientations and layout adaptation. |
| 16 | Performance | 5 | 11 | Measured load/render and interaction responsiveness, optimized assets, animation and resource budgets; report environment. |
| 17 | Design system and theming | 4 | 5,11 | Token reuse, consistent components, theme behavior including dark mode if required, manageable exceptions. |
| 18 | Implementation integrity | 3 | 11 | Functional controls, stable layout, code consistency, semantics, robust state handling and maintainability. |
| 19 | Trust, ethics and inclusivity | 3 | 1,6,7,11 | Transparent choices, prices and claims, privacy-respecting flows, no deceptive patterns, appropriate inclusive language. |
| 20 | Detail and finish | 2 | 4,5,8,11 | Optical alignment, icon consistency, polish, truncation, visual artifacts, edge cases and purposeful details. |

## Overall score and coverage

- Applicable weight A = sum of weights of all non-N/A rows (including U).
- Scored weight S = sum of weights of numeric rows only.
- Earned E = sum(weight × score / 4) for numeric rows.
- Observed score = 100 × E / S, rounded to one decimal; if S=0, display “Not scored.”
- Coverage = 100 × S / A, rounded to one decimal; if A=0, display “No applicable scope.”
- If any applicable row is U, label the general score **provisional** and print coverage alongside it. Never report unknowns as zero or silently remove them. Low coverage means do not treat the score as representative of the whole design. If useful show uncertainty bounds 100×E/A through 100×(E+A−S)/A.
- Display the raw 0–4 per row and optional normalized score (25×raw). Show evidence, issue IDs and proposed action. Report P0/P1 counts and release status separately; a high average cannot compensate for a blocker or unresolved required checks.
- Use a frozen comparison set C: only IDs numeric in both baseline and final with unchanged scope and weights. Compute both comparable scores using C as the denominator; report percentage-point delta and common coverage (weight C / original applicable weight). If C empty or the underlying artifact/task changed materially, report “not comparable.” Never subtract scores with different denominators or mix readiness and actual UI quality. Separately report newly verified dimensions and why scope changed.

## Severity and decision gates

P0: core task blocked or critical safety/privacy/trust failure. P1: major task friction, significant accessibility failure or required behavior missing. P2: meaningful but nonblocking problem. P3: cosmetic or minor refinement. Deduplicate findings, include exact location, evidence, impact, remedy and retest. Use **Blocked** for open P0/P1 that prevent release or unresolved required safety/accessibility checks; **Not verified** when required release evidence is missing; **Ready for stated scope** only if required checks pass and no blocking findings remain. Do not infer actual readiness from a numerical cutoff. User-defined targets may be recorded, but never override gates.

## Interpretation

Scores are descriptive and context-specific. A functional clinical interface can earn 100 without cinematic motion. Use evidence and severity to prioritize work. No official Impeccable certification or score equivalence is implied. See [workflow](assessment-workflow.md), [scoreboard template](../../templates/SCOREBOARD.md) and [worked example](../../examples/scoreboard-example.md).
