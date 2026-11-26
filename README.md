By Weng
![Last Commit](https://img.shields.io/github/last-commit/Siphon880gh/skill-comphrehensive-design/main)
<a target="_blank" href="https://github.com/Siphon880gh" rel="nofollow"><img src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" alt="Github" data-canonical-src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" style="max-width:8.5ch;"></a>
<a target="_blank" href="https://www.linkedin.com/in/weng-fung/" rel="nofollow"><img src="https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin&labelColor=blue" alt="Linked-In" data-canonical-src="https://img.shields.io/badge/LinkedIn-blue?style=flat&amp;logo=linkedin&amp;labelColor=blue" style="max-width:10ch;"></a>
<a target="_blank" href="https://www.youtube.com/@WengTeachesCode/" rel="nofollow"><img src="https://img.shields.io/badge/Youtube-red?style=flat&logo=youtube&labelColor=red" alt="Youtube" data-canonical-src="https://img.shields.io/badge/Youtube-red?style=flat&amp;logo=youtube&amp;labelColor=red" style="max-width:10ch;"></a>

Elevate your app’s design with user-centered experiences, polished aesthetics, intuitive UI patterns, compelling copywriting, and immersive 3D interactions, to name a few.

# Comprehensive Design Skill Pack

One orchestrating AI skill with eleven modular references. Includes the **complete, unchanged original 20 Design Laws skill and 20 PNG diagrams** under Level 06. Additional original SVG wireframes, reusable project templates and interactive examples are provided.

## Use
1. Extract this ZIP. Keep the `comprehensive-design/` folder intact so relative links work.
2. For an agent supporting local SKILL.md folders, install/copy the complete folder into the appropriate skills directory (for example Claude Code project `.claude/skills/comprehensive-design/` or Codex project `.agents/skills/comprehensive-design/`, subject to your agent version/configuration). Alternatively attach the ZIP or point the agent to `SKILL.md` and its references. No dependency needed to read the skill.
3. Optionally fill templates in the project root as `PRODUCT.md`, `DESIGN.md`, and `MOTION.md`. Preserve existing files instead of overwriting them.
4. Prompt: “Use the comprehensive-design skill. Identify the audience and page archetype, choose the appropriate design intensity and UI patterns, apply relevant original 20 design laws, implement the design, and validate accessibility, states, responsive behavior and performance. Add motion or 3D only where appropriate.”

## Examples
Open `examples/index.html` in a browser for local demos. The Three.js sample is optional and requires a package install; see its README. Visual guides are in `images/index.md`. The original Level 06 skill can also be installed independently by copying its directory (rename folder `20-design-laws` if required by your agent).

This is not the official Impeccable or Awwwards skill. The package includes original guidance inspired by those references, not upstream commands/hooks or site assets. See `SOURCES.md`.

## Version 2 additions
- [Design orchestration](references/design-orchestration.md): a lightweight discovery dialogue and optional immersive choices for consequential design tasks. Skip discovery for quick edits and respect prior decisions.
- [Practical design heuristics](references/design-heuristics/index.md): seven specialist modules, including 60-30-10 and optional four-role color weighting, color science, typography, spacing, component craft, motion and independent visual quality review.
- [Discovery brief](templates/DISCOVERY.md): record choices, recommendations and assumptions.
- Two original SVG craft illustrations. No third-party skill code or instructions have been bundled.

## Version 3 additions
- Explicit onboarding offer, per-level selection (Active / Maintain / N/A), and optional motion/3D choices; supports delegated defaults.
- Mandatory pre-design and post-design [assessment workflow](references/11-quality-assurance/assessment-workflow.md), a [20-dimension weighted rubric](references/11-quality-assurance/scoreboard-rubric.md), [scoreboard template](templates/SCOREBOARD.md), and [worked example](examples/scoreboard-example.md).
- Overall score with evidence coverage, per-dimension evidence and severity, comparable improvement delta and independent release gates. Greenfield plan readiness is separate from actual UI scoring. No third-party scoring skill bundled.

## Personal maintenance note for the author (Weng)

When adding more design rules, heuristics, visual examples, or specialist references, return to the original [design skill development chat thread](https://chatgpt.com/c/6b078c3e-091c-83e8-9d5d-75f74eba00a6) for context and continuation. Deduplicate new rules, assign them to the relevant design level or cross-level heuristic module, and update the orchestration and scoring criteria where appropriate. This link is for the author’s maintenance reference, not a runtime dependency; agents do not need to open it.
