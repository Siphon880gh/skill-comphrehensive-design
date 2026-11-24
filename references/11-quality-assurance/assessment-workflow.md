# Assessment workflow — two checkpoints

## 1. Offer onboarding and set scope

Follow [design orchestration](../design-orchestration.md). Establish a screen/flow inventory, primary user tasks, target devices, project constraints, selected levels, reference modules and optional intensity/motion/3D. Mark each level Active / Maintain / N/A and why. Maintain means preserve and check existing quality, not ignore it. Level 6 and 11 are required for UI design; do not opt out of accessibility or usability. Record decisions and assumptions in [DISCOVERY.md](../../templates/DISCOVERY.md). Freeze rubric version, weights, task scenarios, screen set, viewport/theme/state matrix and comparison scope before editing. Use minimal scope for small changes; never silently claim a whole product audit.

## 2. Before designing — always present a scoreboard

Present a concise user-facing baseline before modifying files or committing to a design. Include target, evidence, overall score, coverage, dimension breakdown, priorities, selected levels and proposed next steps. Do not wait until the final report to reveal the baseline. If the interface exists, inspect available source, screenshots or rendered screens and run feasible checks. Do not modify the design during baseline capture. Distinguish observed from inferred evidence; list unavailable tools and unknown dimensions. Save a project-local baseline snapshot if appropriate and permitted, without replacing prior records. If the user explicitly wants to skip discovery, do not skip the baseline: use available evidence and assumptions. If no evidence of existing design is available, show unknowns rather than inventing ratings.

For greenfield work, there is no existing UI to rate. Show **Actual design: Not yet built / not scored** and a separate **Design readiness scoreboard** (0–4 each, equal weights): product/audience clarity; task and content structure; visual direction and assets; interaction/implementation plan; acceptance and validation plan. Apply the same U/N/A coverage rules. Evidence here is the brief only. Summarize known assumptions, missing decisions and intended design targets. Do not use readiness as baseline for a UI improvement delta. If a rendered prototype exists, label it explicitly and score only observable dimensions. After creating the interface use the actual rubric, and optionally update readiness separately.

## 3. Design and implement

Load selected references. Prioritize P0/P1 and main tasks; preserve strengths. Record a short plan linking proposed changes to dimensions and specific findings. Deliver the requested implementation, not just audit commentary, unless the user asked for review only. Do not claim changes before actually making them.

## 4. After designing — always present a second scoreboard

Reinspect the same targets under the same conditions where possible. Prefer rendered screenshots at representative breakpoints, keyboard and touch walkthroughs, state checks, actual contrast calculations, source inspection, and measured performance. Use platform-appropriate checks for native apps. Reapply the unchanged rubric, report evidence, severity and coverage. If only a design mockup was delivered, score visible aspects and leave implementation checks U. Record any scope changes and calculate delta only on common numeric dimensions. Show the baseline and final next to each other, with changes and remaining issues. For greenfield, explicitly state no comparable prior actual UI. If the user requests critique only, return the pre-review score and an unchanged post-review status (no design changes); avoid a fabricated improvement. If work is interrupted, return available post evidence and unknowns. On subsequent revisions keep chronological snapshots.

## Evidence policy

Record screen/route/component, scenario, state, viewport, theme, device/browser and timestamp as applicable. Cite screenshot, file/line, measurement, test command/result or direct observation. Clearly label simulated walkthroughs (not user research). Use tool evidence when available, not fake logs. A finding can have multiple rubric tags; keep a single severity ID. Report tests not run. Do not claim WCAG compliance or production performance based on visual judgment or a single automated test. Compare equivalent screenshots and conditions; flag new content, backend differences or device changes. For large apps sample explicitly and do not extrapolate scores to unsampled pages. Keep results factual even when grading your own implementation; preferably rerun checks independently or use a separate reviewer if available.

Use [scoreboard rubric](scoreboard-rubric.md) and [template](../../templates/SCOREBOARD.md). The [worked example](../../examples/scoreboard-example.md) illustrates calculations, not an actual project result. For implementation changes, also use [AUDIT.md](../../templates/AUDIT.md).
