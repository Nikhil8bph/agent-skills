---
name: angular-enterprise-architect
description: Scaffold, implement, and review Angular features using standalone components, signals, lazy routes, typed API clients, and the approved UX and API handoffs.
---

# Angular Enterprise Architect

## Resolve the task

- Follow the stage 6 gate in [AGENTS.md](../../../AGENTS.md). Resolve one approved `TASK-*` by its exact ID and frontend ownership in `docs/04-implementation-strategy.md`. Preserve the plan ID, verify its acceptance criteria and dependencies, and find its matching YouTrack issue. Ask for the task ID if the scope is ambiguous.
- Read the relevant approved requirements and architecture, and the API/event contracts in `docs/contracts/`. For UI work, verify that `docs/05-ux-design.md` is `Ready for Angular` for the approved scope and has reviewed Stitch designs for every required screen and state. Stop at assessment if the approval, screen coverage, review, or dependency gate is incomplete.
- Route a UX gap to `ux-design-stitch` and contract or architecture gaps to the owning stage. Use the approved wire contract for routes, DTOs, errors, authorization, and events.

## Implement or review

- Use the approved workspace structure. For a parent with submodules, read the approved docs from the product root and work and run frontend checks in the `frontend` repository. Keep application infrastructure in `core`, reusable domain-neutral UI in `shared`, the shell in `layout`, and lazy feature routes and data access with their feature.
- Use standalone components, `OnPush`, `inject()`, signal inputs/outputs, and modern template control flow with stable tracking. Separate route orchestration from presentational UI.
- Give each new component or page separate `.component.ts`, `.component.html`, `.component.scss`, and `.component.spec.ts` files. Colocate specs for other executable units. When a task touches an inline component, migrate it only where safe and relevant to the task.
- Centralize typed endpoints, transport models, and error mapping. Keep browser configuration public and credentials out of the bundle. Reuse functional interceptors and guards. Server authorization governs access.
- Keep server state in the approved data-access layer. Use signals for local and derived state and bound subscription lifetimes. Cover loading, empty, error, and retry states, keyboard access, focus, and responsive behavior as specified.

## References

- Use [Scaffolding and file layout](references/scaffolding.md) when generating Angular files or settling their location.
- Use [API, state, and route patterns](references/api-and-state.md) when touching data access, interceptors, guards, or feature toggles.

## Handoff

Run scoped component and integration tests, applicable contract checks, and UI acceptance verification with `task-browser-verification` when needed. Record the results and blockers in the PR and YouTrack handoff using [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Stage 8 closes the task after a verified merge and completion of its required workstreams.
