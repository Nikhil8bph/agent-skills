# Implementation strategy template

## Structure

1. **Executive strategy** with in-scope capabilities, approved architecture boundaries, and key assumptions.
2. **Delivery roadmap** with milestone outcomes, dependencies, ordering, and resource or timing estimates when available.
3. **Traceability matrix** linking requirement IDs → services/modules → API operations or events → BLI and task IDs.
4. **Work breakdown** with each backlog item's persona, priority and business value. For every task, include its approved ID, owning discipline, outcome, requirements, dependencies, relevant contract references, Given-When-Then criteria, work by discipline, and evidence to collect.
5. **Cross-cutting standards** applicable to the tasks, linked to project guidance and decided architecture.
6. **Definition of Done.** Under **Ready to merge**, list each PR's acceptance evidence, review, and required checks for its current head. Under **Ready to close**, list its task's required merges, integration results, and any remaining acceptance evidence to record before closing the issue. For production delivery, identify the release owner and link the [production verification guidance](../../../../docs/sdlc/work-tracking.md#production-verification).

## Decompose by discipline

| Discipline | Example task details when applicable |
| --- | --- |
| Persistence | Owning migration, indexes and constraints, compatibility, audit and retention, rollback, cache/TTL behavior |
| Spring Boot | Controller, service, facade, repository, and mapping boundaries. Persistence, authorization, tenancy, and event behavior backed by approved contracts |
| Angular | Feature routes, standalone pages and components, typed data access, state/error behavior, accessibility, and the required UX handoff |
| Infrastructure | Approved deployment profiles, dependency readiness, migrations orchestration, health, telemetry, recovery, and operational verification |
| Verification | Acceptance scenarios, unit and integration coverage, contract validation, UI/browser evidence, and failure paths |

For each activity, specify concrete subtasks tied to the plan and the actual code or contract surface. Keep CLI commands, code examples, and implementation conventions with the corresponding implementation skill. Sequence only the milestones and technologies supported by the approved sources.

For a parent with submodules, record which repository owns each activity and where the parent pin change and integration checks belong. If integration is a separate task, record the component tasks it depends on.
