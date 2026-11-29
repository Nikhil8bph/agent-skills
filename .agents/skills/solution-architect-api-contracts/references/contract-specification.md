# API contract and integration specification

## Specification outline

1. **Inputs and traceability** with approved requirement IDs, workflows, architecture decisions, and owning services.
2. **REST operations** with method, path, operation ID, auth, request and response schemas, status codes, headers, examples, and compatibility impact. Include pagination, concurrency, rate limits, or idempotency when required.
3. **Errors and envelopes** with their schemas, example responses, and the mapping from failure conditions to HTTP status and error semantics. Use one approved shape per response category across applicable operations. Validate all samples against the declared schemas.
4. **Events** with versioned payloads and the producer/consumer matrix. Include topic, partition or routing key, delivery/ordering expectations, retry and backoff, idempotency, and DLQ policy where applicable.
5. **Security** with endpoint roles and scopes, trusted identity and context, and per-operation limit keys, limits, and refill or reset policy when required by the architecture.
6. **External integrations** with approved payloads, trigger and ownership, verification, and test-provider behavior. Document migrations for breaking changes and resolve cross-document and cross-schema references.

## Integration checks

- Keep API payloads separate from storage entities and document field-level mapping where meaning or visibility differs.
- For payment or other webhooks, specify authentication, signature inputs, replay handling, duplicate delivery, retries, and idempotent handling tied to the approved persistence model.
- For notification providers, document delivery triggers, payload schema, error handling, and data visibility. Include mock mail, SMS, or other test contracts when those integrations are in scope.
- Review OpenAPI, AsyncAPI, and JSON Schema proposals using the project's validation tools, with compatibility checks for affected consumers where possible. Route architecture changes to stage 2.
