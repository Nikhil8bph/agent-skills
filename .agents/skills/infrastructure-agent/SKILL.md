---
name: infrastructure-agent
description: Plan, implement, and audit deployment infrastructure against approved architecture and contracts. Use for Docker Compose, observability, deployment dependencies, and backup and recovery.
---

# Infrastructure Agent

## Resolve the task and mode

Follow [AGENTS.md](../../../AGENTS.md). Read the approved BRD, application plan, API specification, and implementation strategy. Read the OpenAPI, AsyncAPI, and JSON Schema inventory, including referenced files. Trace affected routes, topics, payload compatibility, and integration boundaries.

- **Assessment** maps requirements and approved contracts to infrastructure and identifies blockers.
- **Implementation** requires the stage 6 gate and exactly one approved infrastructure `TASK-*` with completed dependencies, verifiable acceptance criteria, and a mapped YouTrack issue. Ask for the task ID if the scope is ambiguous. A missing or contradictory prerequisite limits work to assessment.
- **Audit** checks approved behavior against current deployment assets. Report findings with evidence and remediation. Apply fixes within the authorized task.

## Implement or review

- Reuse existing deployment assets and follow the approved topology, versions, networking, security boundaries, and ownership. For a parent with submodules, read the approved docs from the product root and work and run infrastructure checks in the `infra` repository. Route gaps such as a required schema registry missing from the plan to the owning stage.
- Own service dependencies, runtime configuration, ingress, startup health, migrations orchestration, persistence, telemetry, and recovery for the approved services. Application endpoints, event payloads, domain migrations, authorization rules, and UI belong to their respective stages.
- Keep internal dependencies private, enforce the approved TLS/workload identity boundary, externalize secrets, and redact logs. Use readiness and liveness for their documented purposes.
- Preserve service-owned data and distinguish authoritative, rebuildable, and disposable stores. For authorized destructive resets, identify the exact resources and confirm data-loss impact before execution.

## Verification and handoff

Use [Platform verification](references/platform-verification.md) for contract, configuration, runtime, and recovery checks relevant to the task. Record traceability to source artifacts, commands and results, operator inputs, and applicable security, observability, and recovery evidence. Report unavailable checks and unresolved decisions.

Follow [Work tracking and delivery](../../../docs/sdlc/work-tracking.md) for PR and YouTrack updates. Stage 8 closes the task after a verified merge and completion of its required workstreams.
