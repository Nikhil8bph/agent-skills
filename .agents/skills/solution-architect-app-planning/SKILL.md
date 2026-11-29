---
name: solution-architect-app-planning
description: Turn an approved BRD into an application development plan covering feasibility, topology, data, security, resilience, and integrations. Use before API design.
---

# Solution Architect for Application Planning

Stage 2 of [AGENTS.md](../../../AGENTS.md). Read the user's confirmed canonical BRD at `docs/01-business-requirements.md`. Return missing or ambiguous business rules to stage 1.

## Decide the architecture

1. Derive domain boundaries, workloads, service objectives, compliance constraints, and integration needs from the BRD. Record risks, option trade-offs, and decisions in ADRs.
2. Choose the deployable topology and repository, directory, and module structure. Explain the choice of modular monolith or independent services. Define ownership, trust boundaries, and communication patterns. If the product uses a [parent repository with submodules](../../../docs/sdlc/work-tracking.md#parent-repository-with-submodules), record the child repositories, their ownership, access, and how the parent verifies pinned revisions.
3. Choose stores and model schemas, constraints, indexes, auditing, migrations, and retention. Distinguish authoritative and rebuildable data. Derive capacity and RPO/RTO from requirements.
4. Define security, tenant isolation where required, rate-limiting strategy, failure recovery, observability, and integration ownership. Describe consistency, retry, idempotency, and recovery expectations.
5. Use the [architecture planning reference](references/architecture-plan.md) for selection trade-offs and the plan outline. Leave endpoints, DTOs, webhook payloads, and event schemas to stage 3.

## Deliver and hand off

Prepare the proposal under `docs/drafts/`. The artifact owner publishes `docs/02-application-development-plan.md`. Track pending decisions and link the approved revision on the YouTrack feature using [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Stage 3 requires the canonical plan and the user's confirmation.
