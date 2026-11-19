# 08 — Interaction design and microinteractions

Specify state transitions as well as visual variants. A control must communicate availability, identity and result of action. Do not rely on hover for discovery of essential functions.

| State | Expected behavior |
|---|---|
| Default | Label/action clear, sufficient contrast |
| Hover | Subtle color, border or elevation change; only on hover-capable pointers |
| Focus-visible | Distinct, unobscured keyboard focus indicator |
| Pressed | Immediate feedback, no layout jump |
| Selected/current | Persistent indication using text/shape/state semantics as well as color |
| Disabled | Prevent activation; explain why when not evident; avoid confusing fake controls |
| Loading | Prevent unintended duplicate submissions, communicate progress/status |
| Success | Actual result, useful next step |
| Error | Contextual message and recovery; preserve input where feasible |

Use native button/links appropriately. Keyboard tab sequence matches reading order. Dialogs manage focus, close with Escape when appropriate and return focus. Popovers do not hide critical content on touch. Use `@media (hover: hover) and (pointer: fine)` for hover embellishment; always support keyboard and touch. Maintain target size through transitions. For toggle controls expose actual state, not just style.

## Microinteractions
Define trigger → feedback → rule → state after completion. Examples: button press acknowledges input; copy action reports actual clipboard result; save status reflects network response; optimistic update rolls back on failure; drag/drop shows valid drop targets and offers move buttons. Avoid fake success, toasts for every trivial click, cursor replacement that hides native feedback, or magnetic buttons that shift targets out of reach.

## Implementation examples
```css
.action { transition: background-color 150ms ease-out, transform 120ms ease-out; }
@media (hover: hover) and (pointer: fine) {
  .action:not(:disabled):hover { background-color: var(--action-hover); }
}
.action:focus-visible { outline: 3px solid var(--focus); outline-offset: 3px; }
.action:not(:disabled):active { transform: scale(.98); }
@media (prefers-reduced-motion: reduce) { .action { transition: none; } .action:not(:disabled):active { transform: none; } }
```
Use real tokens with verified contrast; select semantic HTML and actual disabled behavior.

![Component state examples](../../images/component-states.svg)

## Acceptance
Every actionable component has appropriate feedback and state semantics. Test keyboard, touch, double submission, slow/failing network, focus return, reduced motion and recovery. Do not make any core task depend on animation finishing.

## Practical craft references
- [Component Craft](../design-heuristics/component-craft.md)
- [Motion Craft](../design-heuristics/motion-craft.md)
