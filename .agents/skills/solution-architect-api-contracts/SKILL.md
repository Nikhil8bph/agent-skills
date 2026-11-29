---
name: solution-architect-api-contracts
description: Design REST, DTO, event, and integration contracts from an approved BRD and application plan. Use for OpenAPI, AsyncAPI, JSON Schema, errors, and endpoint security.
---

# Solution Architect for API Contracts

Stage 3 of [AGENTS.md](../../../AGENTS.md). Read the approved canonical BRD and application development plan. Inspect existing contracts under `docs/contracts/` before proposing changes. Route business-rule or architecture gaps back to the owning stage.

## Specify the interfaces

1. Map each required workflow to the plan's service boundaries and communication choices. Trace interfaces to requirement IDs.
2. Define each REST operation, validation, authorization, rate limits, request and response schemas, status codes, examples, and errors. Define one coherent policy for success, error, and pagination responses. Reuse the product's approved envelope when it exists. For a new product, propose and obtain approval for the shape in stage 3.
3. Define event versioning, topics, keys, payloads, producer and consumer ownership, ordering, delivery guarantees, idempotency, retry, and DLQ behavior where applicable.
4. Specify authorized external integrations, webhook authenticity and replay/deduplication behavior, and any required test-provider contracts. Assess compatibility and document migrations for breaking changes.
5. Use the [contract checklist and specification outline](references/contract-specification.md) when authoring the prose and machine-readable proposals. Validate schema references and agreement between examples and definitions.

## Deliver and hand off

Prepare the specification proposal under `docs/drafts/` and supply proposed OpenAPI, AsyncAPI, and JSON Schema changes in the handoff. The artifact owner publishes `docs/03-api-contract-integration-specification.md` and the machine-readable artifacts under `docs/contracts/`. Link approved revisions and unresolved decisions on the feature using [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Stage 4 requires the canonical artifacts and the user's confirmation. In a submodule workspace, use the approved docs commit pinned by the parent.
