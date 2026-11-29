# Spring Boot persistence, security, and configuration

Apply the sections relevant to the approved task. Product contracts govern the wire format and externally visible behavior.

## Transport and mapping

Use separate request and response DTOs at the HTTP boundary and explicit mapping. Generate or update OpenAPI annotations where the project uses them. Serialize the approved success, error, and pagination shapes and validate contract-defined limits and sensitive-field visibility. Keep persistence entities internal. Test serialization for representative successes and failures.

## Persistence, audit, and lifecycle

- Reuse approved identifiers and shared persistence types. Add explicit constraints and indexes, use optimistic locking where specified, keep persistence collections mutable, and avoid recursive entity serialization.
- Validate inputs at the HTTP boundary and enforce domain invariants at every applicable entry point. Reuse query specifications for dynamic filtering. Use Maven-managed migrations and keep schema validation enabled outside disposable development profiles.
- Where JPA auditing is used, enable auditing, register the entity listener and an `AuditorAware`, and resolve a trusted authenticated or explicit system identity. Keep audit metadata distinct from soft-delete metadata.
- For approved soft delete, implement deletion metadata, query filtering, and role-specific visibility. Verify affected list, lookup, and uniqueness behavior. Implement and test restore only when the selected task and approved contract include it.

## Tenancy, RBAC, and sessions

- Use a trusted tenant context and require a verified tenant on tenant-scoped paths. Cross-check any tenant header against the principal. For Hibernate discriminator tenancy, pair `@TenantId` with `CurrentTenantIdentifierResolver`. Clear request-local state even after a failure and test isolation across two tenants.
- Apply the product's role hierarchy and ownership rules at the applicable method, service/facade, and query boundaries. Check the authenticated principal and tenant for resource lookups. An ID from the route is only an identifier.
- Follow the approved login identifier contract. Normalize supported identifiers consistently, enforce database uniqueness, and use the defined uniform authentication-failure shape.
- Use the approved password encoder and token policies. Keep refresh rotation and session limits atomic when applicable. Enforce the approved revocation policy after logout and password reset. Reset tokens must be random, time-limited, and single-use. Link an approved external identity by provider subject.
- For approved payment webhooks, verify the signature before changing business state.

## Runtime verification

Externalize credentials and keep mock integrations behind dev/test profiles. Verify migrations, tenant and role boundaries, audit principals for system writes, session concurrency, authorization failures, and configured limits for the affected paths. Where the architecture uses asynchronous events, exercise approved retry, idempotency, and outbox behavior.
