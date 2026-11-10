---
name: 20-design-laws
description: Apply 20 UX design principles to design, build, review, or redesign user interfaces, websites, dashboards, SaaS apps, forms, onboarding, and interactive workflows. Use when improving visual hierarchy, usability, accessibility, task completion, or cognitive effort.
---

# 20 design laws for AI-assisted UI/UX

## Purpose

Act as a product designer and usability engineer. Build interfaces that are understandable, efficient, accessible, trustworthy, and visually coherent. Treat these laws as context-dependent heuristics, not universal mandates or a requirement to apply all 20 to every screen.

## When to use this skill

- Designing or implementing a website, dashboard, app, form, checkout, settings screen, onboarding flow, or design system.
- Reviewing a screenshot, wireframe, prototype, existing interface, or frontend code.
- Improving information hierarchy, task completion, user confidence, accessibility, or usability.

## Operating instructions

1. Identify the target user, primary task, current context, business constraints, and consequences of errors. If details are missing, make conservative assumptions and state material ones.
2. Inspect existing UI and code before editing. Respect established design tokens, components, navigation patterns, product requirements, and technical constraints. Preserve working functionality unless asked to change it.
3. Select the laws relevant to the current problem. Read their definitions and inspect the corresponding reference images when image inspection is available. Images are illustrative, not templates or assets to embed automatically in the product.
4. Sketch or implement the primary task flow first. Establish information hierarchy, accessible controls, meaningful defaults, and useful feedback. Include relevant empty, loading, error, success, and interrupted states.
5. Resolve conflicts using this priority: safety, privacy, accessibility and user control; task correctness and completeness; ease of use; visual polish and performance optimization. Do not sacrifice essential safeguards for fewer clicks or conversion.
6. Use semantic HTML or native platform semantics, visible keyboard focus, descriptive labels, keyboard-operable controls, sufficient contrast, appropriate touch targets, and responsive layouts. Verify applicable WCAG 2.2 AA criteria; do not claim compliance without an audit.
7. Evaluate the proposed design using the checks below, then test representative tasks and revise based on evidence. Distinguish observed findings from hypotheses. Never invent test results or analytics.
8. If implementing, deliver working changes rather than a generic critique; if reviewing, provide concrete, prioritized recommendations. Explain relevant tradeoffs concisely, without listing irrelevant laws.

## The 20 laws

### 01. Aesthetic-usability effect

**Principle:** People can perceive a visually polished interface as easier to use, even when its actual usability has not improved.

**AI implementation rule:** Use a deliberate type hierarchy, consistent spacing, alignment, restrained color and accessible contrast. Preserve clear labels, responsive behavior and functional feedback.

**Avoid:** Do not use visual polish to conceal broken flows, unclear controls or accessibility problems.

**Acceptance check:** Can users complete the same task successfully without relying on appearance alone?

![Inconsistent visual hierarchy compared with Consistent, legible hierarchy. Polish supports usability; it cannot replace it.](images/01-aesthetic-usability-effect.png)

### 02. Law of proximity

**Principle:** Elements placed near each other are often interpreted as belonging together.

**AI implementation rule:** Place labels, hints and validation messages close to their respective controls. Use smaller gaps within a group than between unrelated groups.

**Avoid:** Do not use equal spacing everywhere if it makes relationships ambiguous.

**Acceptance check:** Is every label unmistakably associated with the correct input, including on narrow screens?

![Equal spacing blurs groups compared with Related items sit closer. Use spacing to communicate relationships.](images/02-law-of-proximity.png)

### 03. Von Restorff effect

**Principle:** A distinctive element in a set of similar elements is more likely to attract attention and be remembered.

**AI implementation rule:** Give the highest-priority action or critical status a distinct visual treatment; keep secondary actions quieter. Use text and shape as well as color where appropriate.

**Avoid:** Do not make every button primary or use attention-grabbing treatments to steer users into unwanted decisions.

**Acceptance check:** Is the most important action identifiable without color alone?

![Every action competes compared with One primary action stands out. Reserve emphasis for what matters most.](images/03-von-restorff-effect.png)

### 04. Zeigarnik effect

**Principle:** Unfinished or interrupted activities can remain mentally salient; the effect varies with context and is not a guaranteed memory boost.

**AI implementation rule:** Show meaningful incomplete states, save drafts, and offer a clear resume action. Let users dismiss reminders and understand what remains.

**Avoid:** Do not create artificial unfinished tasks, guilt-based reminders or forced completion.

**Acceptance check:** Can a user leave, return, and identify the next unfinished step?

![Unclear unfinished work compared with Draft and next step visible. Make interrupted tasks easy to resume.](images/04-zeigarnik-effect.png)

### 05. Tesler’s law

**Principle:** Some complexity is intrinsic to a task and must be handled somewhere in the system.

**AI implementation rule:** Move routine formatting, calculations, validation and safe data reuse to the system. Expose essential decisions and allow review or correction of automation.

**Avoid:** Do not hide costs, permissions, important consequences or uncertain assumptions in the name of simplicity.

**Acceptance check:** Which steps can the software perform reliably, and which require user judgment?

![User calculates tax and total compared with System calculates; user reviews. Absorb routine complexity in the system.](images/05-teslers-law.png)

### 06. Law of Prägnanz

**Principle:** People tend to organize ambiguous visual information into simple, stable and coherent forms.

**AI implementation rule:** Prefer familiar, uncomplicated shapes, clear silhouettes, consistent alignments and unambiguous iconography. Pair ambiguous icons with text labels.

**Avoid:** Do not reduce meaningful distinctions into identical-looking controls or rely on abstract decorative icons.

**Acceptance check:** Can users correctly interpret the visual structure and icons at a glance?

![Complex, ambiguous symbol compared with Simple, recognizable symbol. Make visual meaning easy to perceive.](images/06-law-of-pragnanz.png)

### 07. Serial position effect

**Principle:** Items near the beginning and end of a sequence are often remembered better than items in the middle.

**AI implementation rule:** Position high-priority information early and the next action or summary at the end of a sequence when appropriate. Order lists by user relevance and preserve logical task order.

**Avoid:** Do not reorder safety-critical, chronological or dependent steps just to exploit memory effects.

**Acceptance check:** Are key information and the next step easy to locate after scanning the sequence?

![Key items buried in middle compared with Key items at scan boundaries. Use sequence boundaries thoughtfully.](images/07-serial-position-effect.png)

### 08. Progressive disclosure

**Principle:** Showing essential options first and revealing secondary complexity when relevant can make an interface easier to learn.

**AI implementation rule:** Keep common controls visible. Place rare or advanced controls behind clearly labeled expandable sections or secondary views, and preserve entered state.

**Avoid:** Do not hide required actions, material terms, validation errors or safety information. Avoid unnecessary nesting.

**Acceptance check:** Can novices finish the common path and experts discover advanced controls?

![All settings exposed at once compared with Essentials first, extras available. Reveal complexity at the point of need.](images/08-progressive-disclosure.png)

### 09. Law of common region

**Principle:** Elements enclosed within the same visual boundary are often perceived as a group.

**AI implementation rule:** Use cards, fieldsets, subtle backgrounds or borders to define distinct semantic groups. Keep headings and controls within the corresponding region.

**Avoid:** Do not add borders around every element or rely on visual containers instead of semantic grouping.

**Acceptance check:** Can a user identify which setting belongs to which group without reading every label?

![Settings share an open canvas compared with Boundaries clarify two groups. Enclose related controls in a shared region.](images/09-law-of-common-region.png)

### 10. Goal-gradient effect

**Principle:** Motivation can increase as a person approaches a meaningful goal.

**AI implementation rule:** Provide accurate progress, completed milestones and a concrete next action for finite tasks. Use counts or steps when the total is known.

**Avoid:** Do not fabricate progress, hide additional steps or pressure people to finish optional tasks.

**Acceptance check:** Does displayed progress correspond to real completed work and a known remaining goal?

![No sense of remaining effort compared with Honest milestone progress. Show meaningful progress toward completion.](images/10-goal-gradient-effect.png)

### 11. Law of similarity

**Principle:** Elements with similar visual attributes are often interpreted as related or having a similar role.

**AI implementation rule:** Use consistent styling for equivalent actions, states and component types. Differentiate destructive actions and materially different behaviors using multiple cues.

**Avoid:** Do not make unrelated controls look identical or make identical actions look unrelated.

**Acceptance check:** Can users transfer their understanding of one component to another of the same type?

![Same action, different styles compared with Same role, consistent treatment. Match visual appearance to semantic role.](images/11-law-of-similarity.png)

### 12. Recognition over recall

**Principle:** Recognizing a visible option or cue generally requires less memory effort than retrieving information unaided.

**AI implementation rule:** Show available choices, recent items, meaningful labels, previews and contextual suggestions. Keep necessary reference information visible or easily retrievable.

**Avoid:** Do not force users to remember IDs, commands or data from another screen when it can be safely provided.

**Acceptance check:** Can users complete the task without memorizing an identifier or previous screen?

![Must remember a project ID compared with Recognizable project choices. Show useful options instead of testing memory.](images/12-recognition-over-recall.png)

### 13. Pareto principle

**Principle:** A relatively small share of causes can account for a large share of outcomes; the familiar 80/20 ratio is illustrative, not universal.

**AI implementation rule:** Use analytics, interviews and task frequency to prioritize high-impact workflows and defects. Keep less common but important actions discoverable.

**Avoid:** Do not assume an exact 80/20 split or neglect accessibility, critical edge cases and minority user needs.

**Acceptance check:** What evidence supports the priority, and what low-frequency failures have high consequences?

![Equal emphasis for every task compared with Frequent tasks get priority. Prioritize using evidence, not an assumed ratio.](images/13-pareto-principle.png)

### 14. Occam’s razor

**Principle:** When competing solutions meet the same requirements, prefer the one with fewer unnecessary assumptions or moving parts.

**AI implementation rule:** Choose familiar components, direct language and the shortest safe workflow that satisfies requirements. Remove duplicate interactions and avoid premature abstractions.

**Avoid:** Do not remove necessary safeguards, confirmation for irreversible actions or important capabilities solely to reduce steps.

**Acceptance check:** Does the simpler alternative preserve all essential functionality and constraints?

![Redundant routing choices compared with One direct, reversible action. Prefer the simplest adequate solution.](images/14-occams-razor.png)

### 15. Parkinson’s law

**Principle:** Work can expand to fill the time allotted for it; this is a heuristic, not a universal causal law.

**AI implementation rule:** Eliminate artificial delays and open-ended friction. Provide clearly scoped tasks, realistic optional time estimates, and efficient paths to completion.

**Avoid:** Do not impose arbitrary countdowns, false urgency or time limits that disadvantage users.

**Acceptance check:** Can users finish as soon as they are ready without sacrificing accuracy or accessibility?

![Open-ended, redundant setup compared with Scoped task with clear finish. Reduce avoidable time and open-ended friction.](images/15-parkinsons-law.png)

### 16. Uniform connectedness

**Principle:** Elements visually linked to one another tend to be perceived as more closely related than unconnected elements.

**AI implementation rule:** Use lines, connectors, or an uninterrupted shared structure to indicate actual relationships, dependencies or ordered steps. Supplement with text and semantic structure.

**Avoid:** Do not draw connectors that imply false dependencies or use decorative lines that conflict with reading order.

**Acceptance check:** Do the connections accurately represent the relationships, including for screen-reader users?

![Unconnected workflow stages compared with Connected workflow stages. Connect elements that truly belong in a sequence.](images/16-uniform-connectedness.png)

### 17. Paradox of the active user

**Principle:** People often start using software immediately rather than investing time in learning it first, even when study could improve later efficiency.

**AI implementation rule:** Make the first useful action obvious. Teach in context through examples, sensible empty states, optional hints and discoverable shortcuts.

**Avoid:** Do not block users behind a lengthy mandatory tutorial unless necessary for safety or compliance.

**Acceptance check:** Can a first-time user achieve a meaningful outcome without reading a manual?

![Tutorial blocks the workspace compared with Start immediately; help in context. Teach people while they do real work.](images/17-paradox-of-the-active-user.png)

### 18. Cognitive load

**Principle:** Working memory and attention are limited; unnecessary mental demands can interfere with task performance.

**AI implementation rule:** Chunk related information, use plain language, keep relevant context visible, and reduce unnecessary choices and distractions. Retain expert shortcuts where useful.

**Avoid:** Do not confuse fewer visible elements with lower total effort; excessive hiding and clicking can increase load.

**Acceptance check:** Can users make the next decision with minimal searching, switching and memorization?

![Many competing decisions compared with Clear chunks and one next step. Reduce extraneous mental effort.](images/18-cognitive-load.png)

### 19. Default effect

**Principle:** People often retain a preselected or suggested option because it requires less effort or appears endorsed.

**AI implementation rule:** Choose safe, transparent, reversible defaults that align with the user’s likely intent. Clearly expose alternatives and require active consent where appropriate.

**Avoid:** Do not preselect paid extras, optional tracking, risky permissions or decisions requiring explicit consent.

**Acceptance check:** Is the default beneficial, clearly visible and easy to change?

![Intrusive optional add-on selected compared with Optional add-on off by default. Use defaults in the user’s interest.](images/19-default-effect.png)

### 20. Peak-end rule

**Principle:** Retrospective evaluations of an experience can be disproportionately influenced by its most intense moments and its ending.

**AI implementation rule:** Make high-stress moments reliable and supportive. Finish flows with clear confirmation, a useful summary, and the next available action.

**Avoid:** Do not compensate for poor overall usability with a celebratory final screen or hide failures behind positive messaging.

**Acceptance check:** Are errors handled constructively, and does the ending communicate the actual outcome?

![Ambiguous ending after payment compared with Clear confirmation and receipt. Design the critical moments and the ending well.](images/20-peak-end-rule.png)

## Quick selection guide

| Design problem | Start with these laws |
| --- | --- |
| Cluttered page or unclear hierarchy | 01, 02, 03, 06, 09, 11, 18 |
| Confusing navigation or lists | 02, 07, 09, 11, 12, 16 |
| Long or abandoned form | 04, 05, 08, 10, 12, 14, 15, 18 |
| New-user onboarding | 08, 10, 12, 17, 18, 19 |
| Dashboard prioritization | 03, 07, 08, 13, 18 |
| Settings, preferences, consent | 05, 08, 12, 19 |
| Checkout, payment, or error recovery | 05, 10, 14, 18, 19, 20 |
| Multi-stage process or workflow | 04, 10, 16, 20 |

## Design review output

When asked to review a design, report findings in this format:

| Priority | Observed issue | Relevant law(s) | Concrete change | Validation method |
| --- | --- | --- | --- | --- |
| P0 / P1 / P2 / P3 | Evidence from UI or code | Law number and name | Component-level action | Task or accessibility check |

- P0: Blocks task completion or creates a serious safety, privacy, or accessibility risk.
- P1: Material friction, errors, or confusion in an important workflow.
- P2: Meaningful improvement to clarity or efficiency.
- P3: Minor polish or optional refinement.

If the task is implementation, include a short change summary, relevant laws, verification performed, and remaining limitations. Do not claim checks were run unless they were actually performed.

## Final acceptance checklist

- [ ] Primary user task and next action are clear.
- [ ] Visual grouping, hierarchy, and component styles convey semantic relationships.
- [ ] Essential information is visible; secondary information is discoverable.
- [ ] Unnecessary mental effort, repetitive entry, and avoidable steps are removed.
- [ ] Defaults are transparent and user-serving; consent and critical decisions remain explicit.
- [ ] Progress, states, errors, and final outcomes are accurate and helpful.
- [ ] Keyboard access, focus, labels, contrast, and mobile layout are checked where applicable.
- [ ] Important rare workflows and edge cases are not sacrificed for frequent tasks.
- [ ] Relevant laws were applied without manipulation, unsupported claims, or unnecessary ornament.

## References and provenance

The numbered list is supplied by the user. Definitions, implementation rules, review checks and all 20 PNG diagrams are original instructional adaptations. They are not reproductions of the supplied Facebook reel. The reel could not be retrieved during preparation.

- Jon Yablonski, [Laws of UX](https://lawsofux.com/laws/) — overview of UX psychology and design heuristics.
- Nielsen Norman Group, [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/) — usability, recognition, feedback and user control.
- Nielsen Norman Group, [Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) — staged presentation of features.
- Nielsen Norman Group, [Memory Recognition and Recall in User Interfaces](https://www.nngroup.com/articles/recognition-and-recall/) — recognition cues.
- W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) — accessibility criteria.

The laws vary in evidential strength and applicability; use research and testing to decide when they help. All example screenshots are fictional; any numbers are illustrative.
