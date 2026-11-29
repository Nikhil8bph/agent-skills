---
name: implementation-architect
description: Turn approved requirements, architecture, and API contracts into a traceable work breakdown, delivery phases, dependencies, verification criteria, and YouTrack tasks.
---

# Implementation Architect

Stage 4 of [AGENTS.md](../../../AGENTS.md). Read the approved canonical BRD, application development plan, API specification, and relevant machine-readable contracts. Route gaps to the owning stage.

## Plan the work

1. Trace BRD requirement IDs through architecture components and API/event references to each backlog item and task. Preserve existing IDs and scope boundaries.
2. Sequence milestones around dependencies and release outcomes. Identify blockers and work that can progress independently.
3. Use the five-tier hierarchy `Phase/Milestone → BLI → Task → Activity → Subtask`. Give backlog items and tasks stable `BLI-*` and `TASK-*` IDs. Give each task one reviewable scope, Given-When-Then criteria, prerequisites, and verification evidence.
4. Decompose implementation work by discipline into concrete changes and checks. For an approved [submodule layout](../../../docs/sdlc/work-tracking.md#parent-repository-with-submodules), identify each task's owning repositories, prerequisite docs pins, and any required parent pin update and integration evidence. Use the [strategy template and decomposition prompts](references/strategy-template.md).
5. Separate the evidence needed to merge each PR from the evidence needed to close its task after merge. Assign an owner and verification criteria for production delivery when it is in scope.

## Deliver and hand off

Write `docs/04-implementation-strategy.md`. Obtain the user's approval before synchronizing YouTrack. Use [Work tracking and delivery](../../../docs/sdlc/work-tracking.md) to reuse issues by plan ID and link tasks, dependencies, and the feature. Include issue IDs in the handoff and track live status in YouTrack. The approved strategy goes to stage 5, then to stage 6 for implementation.
