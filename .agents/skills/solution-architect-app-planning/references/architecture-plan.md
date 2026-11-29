# Application development plan

## Evaluate options

| Decision | Evidence to compare |
| --- | --- |
| Frontend | Required platforms, accessibility, client state, frontend architecture, deployment, and team expertise |
| Modular monolith or services | Domain coupling, data ownership, team autonomy, independent scale, release cadence, and operational cost |
| Repository layout | Ownership, repository access, independent reviews, CI responsibilities, and how a product revision identifies the component versions |
| Synchronous or asynchronous communication | Latency, availability, consistency, failure propagation, event processing, and consumer ownership |
| Transactional, document, cache, object, and search stores | Query model, consistency, retention, migration, recovery, and whether the data is authoritative or rebuildable |
| Security and integration | Trust boundaries, identity, tenant isolation, external provider constraints, abuse exposure, and required verification environments |

Use technologies such as Angular, Spring Boot, relational/document databases, Redis, Kafka, object storage, and search only where requirements justify them. Compare options instead of selecting a service from a fixed inventory.

## Address failure modes

- For workflows that commit data and publish events, describe the consistency mechanism, such as a transactional outbox with idempotent consumers.
- Define purpose, ownership, expiry, and invalidation for cache entries and ephemeral records. Describe recovery behavior for data and messaging services.
- Describe how search indexes can be rebuilt from authoritative data. Keep search ingestion off critical transactional paths where the plan requires decoupling.
- Define how trust is established across ingress, workloads, tenants, and external providers. Document rate-limit strategy and ownership. Stage 3 defines endpoint-specific limits.

## Plan outline

1. **Scope and feasibility** with key requirements, measurable NFRs, and risk.
2. **ADRs** with options, trade-offs, chosen topology, dependencies, and explicit unresolved decisions.
3. **Component and deployment views** with bounded contexts, module layout, environment profiles, and communication matrix.
4. **Data model** with schemas, ownership, identifiers, constraints, indexes, audit/retention and deletion semantics, migrations, and recovery.
5. **Security, reliability, and operations** with trust boundaries, observability, rate limiting, consistency, retries, limits, RPO/RTO, and backup and rollback approach.
6. **Integration responsibilities and stage 3 handoff** with provider ownership, failure behavior, and questions for wire-contract design.
