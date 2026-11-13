# 07 — UX writing and marketing communication

Original guidance informed by Impeccable's UX copy discipline, Nielsen Norman Group and plain-language practice. This is not a verbatim copy of upstream skills; see SOURCES.md.

## Interface writing rules
- Put the action or outcome first. Use familiar words, active voice and direct verbs. Use consistent nouns for the same object across UI, docs and notifications.
- Labels identify what the control does; prefer “Save changes” over “Submit”, “Download invoice” over “Click here”. Use accessible names for icon-only controls. Do not rely on placeholder text as a label.
- Avoid repeating what is already obvious from a heading or control. Use supporting text only to explain consequences, constraints, unfamiliar terms or next steps. Concise does not mean ambiguous.
- Errors state what happened, how to fix it and whether data was retained when known. Avoid blame, jargon, vague apologies, unsupported guarantees and exposing sensitive internals. Associate messages with relevant fields; summarize multiple errors when useful.
- Empty states distinguish never-created, filtered, permission denied and failed loading. Explain why and give a relevant next action. Loading messages communicate actual status, never fake progress.
- Confirm successful actions with concrete outcome, reference or next step. For destructive actions name the object and consequences; give clear cancellation and reversibility when available.
- Write for localization: avoid hard-coded concatenation, accommodate text expansion, pluralization, dates and number formats; never embed essential text in images.

| Context | Weak | Better |
|---|---|---|
| CTA | Submit | Save changes |
| Form error | Invalid value | Enter a date on or after March 1. |
| Network error | Oops! | We couldn't save your changes. Retry. |
| First-use empty | No data | No projects yet. Create a project to get started. |
| Filter empty | No items | No results for these filters. Clear filters. |
| Destructive | Are you sure? | Delete “Q4 plan” and its 12 tasks? |
| Confirmation | Success! | Appointment scheduled for Tuesday at 10 AM. |
| Hero | Unlock the power of innovation | Automate your weekly client reports. |

Examples are fictional; don't insert specific dates, retention or success claims unless true.

## Marketing copy
Use a specific promise for the audience, credible mechanism, relevant benefit, proof from real evidence and a concrete next action. Write a hero as headline + support + primary CTA, optionally secondary CTA with a distinct purpose. Sequence problem → solution → proof → objections → action only when it fits the audience's awareness. Avoid buzzwords, inflated claims, generic superlatives, fabricated social proof, false urgency and repetitive three-part phrasing. Use natural language and match tone to the brand. On high-stakes products, clarity and accurate disclosures outrank conversion. Avoid keyword stuffing.

## Impeccable-inspired copy review pass
Read the entire flow as a user; remove redundant labels and descriptions, fix vague verbs, simplify sentences, check information timing, match tone and validate every error/recovery path. Use headings to scan, not slogans everywhere. Keep technical terms when the actual audience needs them. Do not impose an arbitrary reading grade on specialist language. If the official Impeccable skill is separately installed, use its clarification/critique capabilities as appropriate and reconcile conflicts with project requirements.

## Acceptance
Does each piece of copy tell the user something necessary, accurate and actionable? Can the user recover without guessing? Are claims substantiated, labels consistent and localized text supported?
