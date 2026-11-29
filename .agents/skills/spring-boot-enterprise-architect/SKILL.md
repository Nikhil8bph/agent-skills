---
name: spring-boot-enterprise-architect
description: Scaffold, implement, and review Spring Boot tasks using approved Maven topology, layered boundaries, persistence, security, and API and event contracts.
---

# Spring Boot Enterprise Architect

## Resolve the task

- Follow the stage 6 gate in [AGENTS.md](../../../AGENTS.md). Resolve one backend `TASK-*` from `docs/04-implementation-strategy.md`, its acceptance criteria and dependencies, and its matching YouTrack issue. Ask for the task ID if the scope is ambiguous.
- Read the relevant approved requirements, architecture, API specification, and machine-readable contracts. Verify the approvals, applicable stage 5 outcome, and completed dependencies. Stop at assessment if any gate is incomplete and route discrepancies to the owning stage.
- Preserve the approved topology, bounded contexts, and persistence ownership. Keep platform infrastructure and Angular outside backend task scope.

## Implement or review

- Use Maven only. For a parent with submodules, read the approved docs from the product root and work and run Maven checks in the `backend` repository. For an approved microservice topology, keep the aggregator/parent and wrapper at the backend root, with central dependency/plugin versions and isolated deployable leaf modules. Use approved interfaces or REST/events across service boundaries.
- Use a lowercase reverse-DNS base package per application or deployable service. Preserve each modular-monolith capability and its layer split. Add packages for actual responsibilities.
- Keep the dependency direction `Resource/Controller → Service → Facade → Repository`. Controllers own transport and validation. Services own business workflows and transactions. Facades coordinate persistence and integrations. Repositories own queries. Preserve the facade boundary and map DTOs explicitly.
- Implement routes, versioning, DTOs, pagination, error shapes, and response envelopes from the approved product contract. Reuse compatible shared types and verify serialization against the schemas. A mismatch in existing code or an unspecified shape goes back to the API-contract stage.
- Apply approved persistence, auditing, tenancy, authorization, and session rules consistently through queries and mutations. Externalize credentials and preserve supported profiles and migration ownership.

## References

- Use [Maven modules and Java packages](references/module-layout.md) for scaffolding or reviewing build and package boundaries.
- Use [Persistence and security](references/persistence-and-security.md) when touching migrations, audit fields, tenant filters, RBAC, authentication, sessions, or operational config.

## Handoff

Run focused unit, API/contract, persistence, and security or messaging tests applicable to the task. Verify affected mappings, migrations, profile configuration, and startup. Record evidence and blockers in the PR and YouTrack handoff using [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Stage 8 closes the task after a verified merge and completion of its required workstreams.
