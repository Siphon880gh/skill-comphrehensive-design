# 11 — Accessibility, responsiveness, performance and QA

## Accessibility baseline
Use WCAG 2.2 AA as a target; conformance requires actual evaluation. Normal text contrast ≥4.5:1; large text ≥3:1 (at least 18pt regular or 14pt bold, roughly 24px / 18.7px); applicable non-text UI component/state and meaningful graphics contrast ≥3:1 against adjacent colors. Exceptions exist (e.g. inactive controls, logos); do not use exceptions to justify unreadable essential information. AAA text targets 7:1 normal and 4.5:1 large. Calculate relative luminance from linearized sRGB and (Llighter+.05)/(Ldarker+.05). Test composited backgrounds, all interaction states and both themes. Do not use color alone; add icons/text/patterns. Provide descriptive labels, headings, landmarks, meaningful alt text (empty alt for decorative images), logical tab order and focus visibility/unobscured focus. Support keyboard without traps, accessible dialogs, announcements for meaningful status, error identification and correction. Provide alternatives to dragging and pointer-only interactions. WCAG 2.2 AA target size minimum 24×24 CSS px subject to exceptions; aim for comfortable 44px targets where appropriate. Support zoom, text spacing and reflow (including 320 CSS px wide where applicable). Respect reduced motion and avoid flashing; provide pause/stop/hide as required. Audit with keyboard and assistive tech in addition to automated tools.

## Responsive behavior
Design for content rather than named devices. Test narrow (320/375), medium (768), wide (1280/1440) widths and actual target devices. Verify portrait/landscape, 200% zoom, long translations, RTL where relevant, touch and keyboard. Use fluid grids, wrapping controls, responsive images, predictable reading order. Allow horizontal scrolling only for genuinely two-dimensional content where appropriate; make region accessible. Keep primary actions available without obscuring content. Check sticky headers, safe areas and virtual keyboard. Don't assume mobile is just desktop scaled down.

## Performance and reliability
Set project-specific budgets for images, JS, fonts and 3D. Optimize critical content first; reserve image dimensions, lazy-load noncritical content, use appropriate formats/sizes, minimize blocking JS and needless dependencies. Measure with real devices and representative network conditions. Core Web Vitals good thresholds: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 at 75th percentile field data; lab proxies do not establish field compliance. Profile animation frame time and memory; do not assume 60 fps. Handle network errors, empty states, permission errors and retries; protect against accidental duplicates. Respect privacy and consent, avoid exposing secrets in frontend.

## Audit procedure
1. Establish task and evidence: URL/screenshot/component/code, target audience, device, reproduction steps. Inspect rendered UI if available.
2. Check structure/patterns, brand, hierarchy, copy, original 20 laws, states and relevant motion/3D.
3. Test core flows, form validation, keyboard/focus, contrast, responsive overflow and reduced motion. If possible run automated checks and performance profiling; record what was actually run.
4. Rank findings: P0 blocker/safety/privacy; P1 major task or accessibility barrier; P2 significant clarity/efficiency; P3 polish. Include evidence, specific fix, relevant law/level, verification method.
5. Fix highest impact first and retest. Report limitations and assumptions; never invent measured results or claim compliance without full audit.

## Anti-pattern checklist
- Generic template aesthetics, decorative badges, random gradients, unnecessary panels or nested cards, inconsistent spacing and typography.
- Unclear page purpose, overlarge hero in functional UI, hidden primary actions, inappropriate pattern or weak section rhythm.
- Low contrast, color-only states, hover-only controls, missing focus, unreadable text or fixed-width overflow.
- Vague copy, unsupported claims, no error/recovery states, fake loading/success, deceptive defaults or urgency.
- Animation everywhere, excessive stagger, forced scrolling, heavyweight 3D without fallbacks, layout shift, unnecessary dependencies.

Use [audit template](../../templates/AUDIT.md). Use [contrast checker](../../examples/contrast.html) to test solid sRGB pairs; it does not verify all WCAG requirements.

## Practical craft references
- [Visual Quality](../design-heuristics/visual-quality.md)
- [Color Harmony](../design-heuristics/color-harmony.md)

## Mandatory before/after design scoring

Use the [assessment workflow](assessment-workflow.md) and [scoreboard rubric](scoreboard-rubric.md) for pre-design and post-design evaluations. The [template](../../templates/SCOREBOARD.md) records all dimensions, evidence, coverage, comparable change and release gates. Do not substitute a visual score for technical verification.
