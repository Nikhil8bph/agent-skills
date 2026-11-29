# Stitch brief and Angular design handoff

## Inventory the scope and prepare the brief

- Identify the target persona, goal, permissions, entry points, and completion criteria.
- Include every distinct screen the approved scope requires across all frontend tasks, including required modal and permission flows. Record variants and states on their owning screens.
- Map navigation, page structure, and responsive behavior to the approved application shell and accessibility requirements.
- Map actions and displayed data to approved API operations, fields, events, and behaviors such as pagination, concurrency, or idempotency.
- Reuse design tokens, components, and states from the product where available. Capture relevant loading, empty, error, retry, validation, conflict, disabled, permission, offline/reconnect, and success states.
- Define keyboard flows, focus order, announcements, and responsive breakpoints before reviewing the Stitch result.

## Review and revise

- Inspect the current Stitch output for every inventory entry. Check that each flow is complete across screens, transitions, required states, expected breakpoints, and keyboard and focus behavior.
- Record each finding against its screen ID, affected requirement or acceptance criterion, and resolution. Make needed design changes using Stitch's screen-editing operation. Route changes to approved behavior or contracts to the owning stage.
- Re-read the revised screens in Stitch, re-review the affected transitions and states, and record the current screen references and result. When a revision produces a new ID, use that ID for the active handoff and record the prior one as superseded.
- Reconcile the full inventory against the reviewed screens. A missing screen, missing required state, or unresolved finding keeps the scope in `Draft`.

## Record each scope in docs/05-ux-design.md

For a scope with no UX impact, a `Not applicable` entry needs only the scope, rationale, task or issue IDs, and approved source revision. For scopes with UX impact, use the following sections.

| Section | Include |
| --- | --- |
| Scope and evidence | Date, scope, `Draft`, `Ready for Angular`, or `Superseded` status, source revisions, issue/task IDs, reviewed Stitch references, and blockers |
| Screen inventory | Screen purpose, requirement and task IDs, persona/permission, entry and exit routes, required states, current Stitch reference, and review result for each screen |
| Information architecture | Navigation context, flow transitions, and responsive behavior |
| Interaction and states | Screen responsibilities, approvals and validation, expected states, reusable component patterns, and visual tokens |
| Accessibility | Semantic structure, accessible names, keyboard path, focus, screen-reader announcements, non-color cues, contrast, zoom/reflow, and reduced motion where applicable |
| Data and Angular handoff | Approved operations, event/schema references, exact displayed contract fields, and the next frontend tasks |

Keep previously reviewed scopes and their links when updating this handoff.
