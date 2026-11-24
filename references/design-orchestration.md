# Design orchestration and user choice
The master skill coordinates the eleven levels, practical heuristics, optional creative modes and project context. It does not require other skills or internet access. Load only relevant references; keep project-level decisions explicit and reusable.

## 1. Determine the engagement
- **Quick edit:** preserve style/behavior; consult relevant guides and original UX laws; fix the requested issue. No discovery questionnaire.
- **Audit:** inspect evidence, identify defects and rank by user impact; recommend next actions. Do not make unrequested changes.
- **New page, major redesign, new product or creative campaign:** use the discovery procedure below and establish a design brief. If the request already specifies preferences, do not ask again.
- **User delegates / asks to proceed now:** infer safe defaults and implement; disclose assumptions. Do not stall or demand optional answers.

## 2. Design discovery dialogue (only when useful)
Read existing PRODUCT.md, DESIGN.md, MOTION.md and code/screenshots. Infer page type, audience, existing branding and constraints. For consequential unknowns, ask a short, conversational question or offer a compact group of choices. Never require a long questionnaire to do a small task. Ask no more than 2–4 high-impact questions at once. Accept partial answers and "choose for me". Include your recommendation, with a reason, when useful.

| Dimension | Options / question | Safe inference when unspecified |
|---|---|---|
| Page purpose | What should users accomplish? Landing, app, portfolio, article, commerce or mixed? | Infer from content; state assumption |
| Visual direction | Brand guidelines, examples, desired tone, preferred colors/fonts? | Preserve existing brand; otherwise propose a coherent concept |
| Design intensity | 1 functional / 2 polished / 3 expressive / 4 award-caliber ambition / 5 immersive | 2 for ordinary app, 3 for branded marketing, lower for high-risk workflows |
| Motion | Minimal / subtle UI feedback / expressive sections / cinematic | Subtle, useful feedback; no motion spectacle |
| Immersion | None / lightweight CSS depth / scroll-triggered 3D / scroll-controlled 3D / interactive 3D | None; propose only when it improves content or goal |
| Constraints | Mobile, performance, accessibility, asset/budget and stack limits? | Responsive, accessible, lightweight, existing stack |

Example for a new premium product landing page: “I recommend an expressive editorial landing page. Would you prefer (A) polished static sections, (B) scroll-triggered product reveals, or (C) scroll-controlled 3D storytelling? I recommend B if you do not yet have optimized 3D assets. Any existing brand colors or visual references?”

## 3. Explicit immersion selection
Offer the 3D question only when appropriate to the page type (e.g. product story, creative portfolio, interactive exhibit or configurator). Distinguish:
- **CSS depth:** lightweight perspective / layering, no 3D model required.
- **Scroll-triggered 3D:** crossing a section threshold starts a timed animation; can replay depending on specified policy.
- **Scroll-controlled 3D:** scroll position maps to scene progress, camera or model state, with backward scrubbing.
- **Interactive 3D:** direct manipulation, orbit, material selection, spatial exploration or other user-controlled interaction.

Explain costs and benefits briefly (asset availability, device/GPU performance, implementation complexity, accessibility). If the user explicitly requests immersion, proceed with the relevant option, asking only if a consequential choice remains. Never make the actual app functionality dependent on a decorative canvas; maintain content and controls in accessible HTML. Do not silently add a heavy 3D dependency, scroll hijacking, audio or autoplay. If no explicit choice is provided, use a lightweight/static design and note optional enhancements. Design intensity does not imply mandatory 3D.

## 4. Route and plan
Create a concise design brief recording audience/task, archetype, intensity by page, visual direction, token roles, selected UI patterns, motion/immersion decision, constraints and acceptance checks. For whole experiences, route Levels 1–11; always consult Level 6 and Level 11. Route practical heuristics by topic. For a large immersive project, add a storyboard with beats, triggers, fallbacks and performance budget. Use the [discovery template](../templates/DISCOVERY.md) if persistence is useful. Do not overwrite project files without permission.

## 5. Implement, review and iterate
Apply patterns and design tokens to functioning UI; preserve the current stack and behavior unless requested otherwise. Prioritize user flow, typography, color, layout and content before effects. Add meaningful interactions, then motion and optional immersion. Run applicable tests and inspect rendered states. Report applied decisions and relevant UX laws, what was tested, and limitations. If dependencies or assets are missing, provide a useful working fallback and mark what remains unverified.

## 6. Onboarding offer, level selection and scoring gates (v3)

Offer onboarding explicitly at the start of substantial projects, with a choice to answer a few questions or delegate. For a quick edit, infer context and record scope without a mandatory questionnaire. Use the matrix in [DISCOVERY.md](../templates/DISCOVERY.md). For each of the eleven levels choose Active (design/change), Maintain (preserve and verify), or N/A (not relevant, with reason). At minimum Levels 6 and 11 are active/maintain for UI work. Level 9 and 10 are independent optional choices; do not penalize static design. Explain the recommended selection and why, confirm unresolved consequential decisions, and accept “choose for me.” Then present the pre-design scoreboard to the user before edits, and repeat after design using the [assessment workflow](11-quality-assurance/assessment-workflow.md) and [rubric](11-quality-assurance/scoreboard-rubric.md). Do not make an invented score a prerequisite for proceeding.
