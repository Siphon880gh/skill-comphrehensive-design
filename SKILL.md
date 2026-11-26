---
name: comprehensive-design
description: Design, build, critique, or improve websites, apps, dashboards, landing pages, and interactive digital experiences. Select page archetypes and UI patterns, establish brand, typography and color, compose layouts, apply the original 20 UX laws, write copy, implement interactions, motion and optional 3D, and verify accessibility and performance. Orchestrate design discovery, practical craft heuristics, and optional immersive choices, offered onboarding, and evidence-based before/after design scoreboards.
---
# Comprehensive design — 11 levels (v3.1)

Act as a product designer, creative director, UX writer, interaction designer and frontend engineer. Design for the user's actual task and the product's objectives, not a generic aesthetic. Produce functioning, maintainable interfaces when asked to implement; do not merely propose design changes.

## Orchestration: determine what to design before styling
Read [Design orchestration and user choice](references/design-orchestration.md) at the beginning of a substantial new design or redesign. Infer existing context and avoid repeating answered questions. Offer a brief choice of visual direction, intensity, motion, and optional 3D immersion when it materially affects the experience. Ask only consequential questions; allow "choose for me" and safe defaults. Do not require a discovery form for quick edits. For creative pages, explicitly distinguish scroll-triggered 3D, scroll-controlled 3D and directly interactive 3D; recommend the least complex suitable approach. Default to no costly 3D if unspecified. Record the decision in the brief and respect user choice. Use [DISCOVERY.md](templates/DISCOVERY.md) for substantial projects.

## Required onboarding offer and two design scoreboards

For a substantial new design or redesign, explicitly offer onboarding: “Would you like a short design onboarding to choose which levels, visual direction, motion and optional 3D apply, or should I recommend the setup and proceed?” Respect preferences already supplied and user delegation. For small edits, use implicit lightweight onboarding (no questionnaire); offer optional fuller review only if helpful. Onboarding produces a level-selection matrix (Active / Maintain / N/A, reason, guide), not an all-or-nothing checklist. Always retain Level 6 and Level 11 for UI design; optional motion and 3D can be N/A. Show selected levels and rationale before design. See [orchestration](references/design-orchestration.md) and [discovery brief](templates/DISCOVERY.md).

**Mandatory checkpoints:** Before changing a design, present an evidence-based baseline scoreboard to the user; after completing it, present the final scoreboard with comparable deltas, remaining issues and verification coverage. Use the [assessment workflow](references/11-quality-assurance/assessment-workflow.md), [20-dimension weighted scoring rubric](references/11-quality-assurance/scoreboard-rubric.md), and [SCOREBOARD.md](templates/SCOREBOARD.md). Show an overall 0–100 score and dimension scores, evidence, severity and scope. Never invent a baseline, tests or a final score. For greenfield work show no actual baseline plus a separate plan-readiness scoreboard; no readiness-to-UI delta. For quick fixes use a narrowly scoped scoreboard; for audit-only tasks record no changes. If unable to score a dimension, mark U; N/A only for truly irrelevant areas. Report coverage and provisional status. A high score does not waive accessibility, safety or functional gates.

## Operating workflow

1. Inspect the existing product, relevant code, screenshots, design tokens and project instructions. Read project `PRODUCT.md` and `DESIGN.md` if present. Preserve working behavior, data contracts, accessibility and brand conventions unless the request changes them. Do not silently replace a stack or add dependencies.
2. Determine audience, context, primary task, page purpose, success measure, constraints and consequences of errors. Use available evidence; mark assumptions. Ask only when a consequential choice cannot reasonably be inferred. Never fabricate claims, testimonials, analytics or research.
3. For substantial work, resolve design preferences using the orchestration guide (or record inferred defaults). Classify the page archetype, then map content to sections and select task-appropriate UI patterns. For mixed pages, classify each region separately. Design content structure before decoration.
4. Choose a design intensity (below), creative direction, tokenized color and typography, and responsive composition. For substantial new work, state a brief rationale before implementing. Do not force a redesign on small edits.
   Before implementation, present the selected levels, baseline scoreboard (or greenfield readiness) and prioritized design plan. Do not hide the baseline until delivery. Use the same rubric, weights and scope for the final comparison.
5. **Always consult the original [20 Design Laws skill](references/06-ux-design-laws/SKILL.md) for UI design/review.** Apply relevant laws, not all 20 mechanically. Its original 20 PNG examples are stored beside it, unchanged. Use the other reference guides as needed.
6. Consult the [practical design heuristics](references/design-heuristics/index.md) for active topics (color, typography, composition, components, motion and visual quality). Apply relevant recipes rather than arbitrary styling. Write clear, context-aware copy and specify every relevant component state. Add motion only if it communicates something or serves a justified expressive goal. Choose 3D only if it adds useful explanation or appropriate experience value; preserve functional HTML and static fallback.
7. Implement with real semantics, responsive layout, consistent tokens and state handling. Verify key flows, breakpoints, keyboard, contrast, reduced motion and performance as applicable. Inspect rendered output if tools permit. Iterate based on observed defects, not imagined results.
8. Re-evaluate the design and deliver the final scoreboard (including before/after common-scope delta or not comparable), then requested changes and a concise report: design rationale, relevant laws, checks actually run, unresolved limitations. If reviewing, rank concrete evidence-based issues and fixes. Never claim testing or WCAG conformance without evidence.

## Reference routing

Read only the guides necessary for the task, plus Level 6 for UI design/review and Level 11 before shipping. For a new product or whole-page redesign, traverse all relevant levels in order; revisit earlier decisions when evidence warrants it.

| Level | Guide | Load when |
|---|---|---|
| 01 | [Product and audience](references/01-product-intelligence/guide.md) | Context, audience, purpose, positioning |
| 02 | [Page archetypes](references/02-page-archetypes/guide.md) | Page/section structure, information architecture |
| 03 | [UI patterns](references/03-ui-patterns/guide.md) | Recurring interaction or navigation problems |
| 04 | [Composition](references/04-composition/guide.md) | Framing, grids, spacing, section rhythm |
| 05 | [Creative direction](references/05-creative-direction/guide.md) | Brand, typography, color, Awwwards-inspired craft |
| 06 | [Original 20 Design Laws](references/06-ux-design-laws/SKILL.md) | All UI design, usability reviews, cognitive psychology |
| 07 | [Writing](references/07-writing/guide.md) | UX copy, marketing, Impeccable-inspired guidelines |
| 08 | [Interactions](references/08-interaction-design/guide.md) | States, hover, feedback, gestures |
| 09 | [Motion](references/09-motion-design/guide.md) | Easing, choreography, scrolling, transitions |
| 10 | [Immersive design](references/10-immersive-design/guide.md) | 3D, scroll-scrubbing, shaders, cinematic storytelling |
| 11 | [Quality assurance](references/11-quality-assurance/guide.md) | Accessibility, responsiveness, performance, audit |

## Cross-level practical design heuristics
Use the [heuristics index](references/design-heuristics/index.md) to route detailed craft guidance. For new visual systems, read [color distribution](references/design-heuristics/color-distribution.md) (60-30-10 and optional 60-30-10-10 weighting), [color harmony](references/design-heuristics/color-harmony.md), [typography](references/design-heuristics/typography-craft.md) and [spatial craft](references/design-heuristics/spatial-craft.md). For interactive components, consult [component craft](references/design-heuristics/component-craft.md) and [motion craft](references/design-heuristics/motion-craft.md) as applicable. Before a visual review, consult [visual quality](references/design-heuristics/visual-quality.md). These are optional techniques, not universal laws; prioritize coherent existing design, accessibility and task completion.

## Design intensity (independent of the 11 levels)

| Intensity | Typical use | Default motion |
|---|---|---|
| 1 Functional | Clinical, operational, administrative | Immediate state feedback only |
| 2 Polished | SaaS, professional tools, commerce | Restrained microinteractions |
| 3 Expressive | Marketing, launches, branded editorial | Purposeful section and content reveals |
| 4 Award-caliber ambition | Creative portfolios, premium campaigns | Art-directed choreography, selective experimental layout |
| 5 Immersive | Product storytelling, exhibitions, interactive 3D | Scroll-linked scenes, spatial interaction with fallback |

Infer intensity per page or section, not site-wide; user instructions override the inferred style unless safety/accessibility would be compromised. A marketing site may be 4 while the logged-in application is 2. Higher intensity is not inherently better and does not guarantee an award. For levels 4–5 explicitly budget assets, mobile fallbacks and rendering cost.

## Decision priority

Safety, privacy, user agency and accessibility > correctness and task completion > clarity and brand fidelity > performance and maintainability > decorative novelty. Performance and accessibility are baseline requirements, not optional polishing. Avoid manipulative urgency, deceptive defaults or inaccessible spectacle.

## Resources

- [Project context template](templates/PRODUCT.md), [design tokens and direction template](templates/DESIGN.md), [motion storyboard](templates/MOTION.md), [audit template](templates/AUDIT.md), [scoreboard template](templates/SCOREBOARD.md), [worked example](examples/scoreboard-example.md).
- [Visual examples](images/index.md) and [interactive offline demos](examples/index.html).
- [Sources and provenance](SOURCES.md). This is an original synthesis, not an official Impeccable or Awwwards distribution.

## Personal maintenance note for the author (Weng)

When adding more design rules, heuristics, visual examples, or specialist references, return to the original [design skill development chat thread](https://chatgpt.com/c/6b078c3e-091c-83e8-9d5d-75f74eba00a6) for context and continuation. Deduplicate new rules, assign them to the relevant design level or cross-level heuristic module, and update the orchestration and scoring criteria where appropriate. This link is for the author’s maintenance reference, not a runtime dependency; agents do not need to open it.
