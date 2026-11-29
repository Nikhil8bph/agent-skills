---
name: ux-design-stitch
description: Create, review, and revise every required Google Stitch screen for an approved UX scope before implementation. Record the Angular handoff in docs/05-ux-design.md.
---

# UX Design Stitch

Stage 5 of [AGENTS.md](../../../AGENTS.md). Read the approved BRD, application plan, API specification, implementation strategy, and relevant files in `docs/contracts/`. Resolve one approved scope and its tasks. If several scopes are requested, use the approved dependency order or ask which to handle. A missing, unapproved, or contradictory input limits work to a non-mutating assessment. Route source gaps to the owning stage.

Determine UX impact before accessing Stitch. If the approved scope has no UX impact, record `Not applicable`, the scope, rationale, task or issue IDs, and approved source revision in `docs/05-ux-design.md`. Link the scoped handoff on the affected issues and integrate the docs pin when required. This completes stage 5 for that scope. For a scope with UX impact, follow the design workflow below. If Stitch is unavailable, stop at a non-mutating assessment.

## Design and review

1. Inventory every required screen, flow, and state. Map each to requirements, acceptance criteria, and frontend tasks. Form the Stitch brief from the approved behavior and existing design system using the [Stitch brief and review checklist](references/design-handoff.md).
2. Discover the Stitch MCP tools and input schemas. Reuse usable screens and generate every missing screen with Stitch. Record actual project and screen IDs against the inventory, including when work spans several batches.
3. Review every screen and its transitions against the brief, acceptance criteria, applicable contracts, responsive behavior, and accessibility requirements. Revise screens with findings in Stitch, then re-review the updated screens and affected flows. Refresh the inventory links when a revision changes the screen ID.
4. Keep the scope `Draft` while required screens or states are missing, unreviewed, or have unresolved findings. Mark it `Ready for Angular` only after the complete inventory has passed review. Complete this gate before implementation starts. If a later change invalidates readiness, reopen the affected scope, revise and re-review it, and refresh its handoff before implementation resumes.

## Deliver and hand off

Write or update the scope in `docs/05-ux-design.md` with the complete inventory, current screen links, review evidence, and any blockers. For a submodule workspace, deliver the handoff through the `docs` repository and integrate the reviewed revision into the parent before stage 6. Preserve other scopes and their links. Keep approved inputs read-only and attach only requested previews. The coordinating parent owns the Stitch session and handoff when delegation is authorized.

Use [Work tracking and delivery](../../../docs/sdlc/work-tracking.md) to link readiness, the handoff revision, and actual Stitch project and screen references from the YouTrack feature and affected design and frontend issues. Include their issue IDs in the handoff and preserve private design visibility.
