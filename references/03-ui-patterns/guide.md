# 03 — UI patterns and component architecture

A page archetype describes a whole page, a pattern solves a recurring problem, and a component implements a piece of the pattern. Example: project dashboard → Kanban workflow → draggable task card. Select patterns by task and constraints; use established library primitives before creating custom controls.

| Problem | Candidate pattern | Conditions / pitfalls |
|---|---|---|
| Global navigation | Header, sidebar, bottom nav | Match destinations and screen size; active state |
| Deep hierarchy | Breadcrumbs, tree | Real hierarchy, not browser history; keyboard support |
| Switch peer views | Tabs | Use for related views, not unrelated page navigation |
| Reveal optional details | Accordion/disclosure | Keep essential information visible |
| Search large corpus | Search with suggestions | Retain query; keyboard, escape, no results |
| Rapid expert actions | Command palette | Supplement visible controls; shortcuts documented |
| Refine collection | Faceted filters, chips | Count, clear/reset, applied state; URL persistence if useful |
| Browse many records | Table, list, card grid | Tables for comparison; cards for visual items |
| Inspect without losing list | Master-detail, drawer | Preserve selection, scroll and back behavior |
| Complex dependent input | Wizard | Step validation, resume, back, honest progress |
| Small contextual action | Menu or popover | Focus, escape, outside click where appropriate |
| Consequential choice | Dialog | Explicit action, cancel, accessible name, focus return |
| Transient feedback | Status message/toast | Critical errors also persistent and contextual |
| Reversible operation | Undo | Clear time window and actual restoration |
| Workflow statuses | Kanban | Keyboard/non-drag alternative, meaningful columns |
| Large collection | Pagination or load more | Stable position, accessible navigation; avoid endless traps |
| Loading | Skeleton or progress | Match layout; avoid fake progress |
| Empty state | Explanation + next action | Differentiate first-use, filters and failure |
| Data exploration | Chart plus accessible table/summary | Units, legends, scale, non-color cues |
| Authentication | Sign-in and recovery | Accessible input, password managers, security constraints |
| Bulk changes | Selection + action bar | Count, scope, confirmation for destructive changes |
| Preference toggles | Switch or checkbox | Use switch for immediate boolean settings; label state |

## Component contract
Define semantics, variants, data, states, event behavior, keyboard model, focus management, error behavior, responsive layout and tokens. Prefer native elements. For custom widgets, consult WAI-ARIA APG; ARIA does not add functionality. Use CSS/JS or framework state appropriately. Do not add complex patterns just to look sophisticated.

![Pattern comparison](../../images/ui-patterns.svg)

## Acceptance
Users recognize controls, complete tasks with keyboard/touch, recover from errors and keep their context. Pattern fits the data scale and frequency. No essential action depends on hover, dragging or memory alone.
