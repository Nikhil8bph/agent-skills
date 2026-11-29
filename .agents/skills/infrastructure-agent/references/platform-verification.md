# Infrastructure verification

Derive services, images, versions, retention, provider selection, and operational thresholds from the approved plan and contracts. When a required dependency appears in one source only, identify the discrepancy and return it to the owning stage.

## Configuration and runtime

- For an approved single-host Compose profile, use named persistent volumes, resource and log limits, health-gated startup, and the documented operator ingress and TLS boundary. Keep dependencies on private networks and expose only documented paths, including WebSocket and signed object-transfer exceptions.
- Separate liveness from readiness. Verify failure of a downstream dependency does not cause an unrelated service restart loop. Verify migration ordering and preserve each service's database credentials and schema ownership.
- Exercise the enabled database, message broker, cache, object storage, and search profiles. Check replica-set initialization, topic and DLQ creation, approved retention and compatibility, TTL and persistence behavior, bucket policy, and bootstrap or rebuild paths where applicable.
- Keep access tokens out of logs, URLs, and storage covered by the security policy. Verify secret injection, telemetry redaction, correlation IDs, dashboards, and alerts. Distinguish authoritative data, derived indexes, and disposable data. Search authorization remains with the owning service.
- Record operator inputs, safe defaults, resource assumptions, image pins, and any required SBOM and license evidence. Verify backup encryption and restore, rollback, and upgrade steps for affected persistent stores.

## Traceability and checks

| Source | Evidence |
| --- | --- |
| BRD operational requirements | Capacity, recovery objectives, security, diagnostics, and limits |
| Plan and ADRs | Approved topology, versions, ownership, observability, and recovery model |
| OpenAPI and gateway contracts | Ingress prefixes, public/internal surfaces, CORS, TLS, rates, and diagnostics |
| AsyncAPI | Producer and consumer ownership, partitioning, retries, retention, DLQ, and registry compatibility |
| JSON Schema | Resolved references, preserved versions, and project validation results |
| Integration contracts | Provider configuration and privacy or redaction requirements |

Validate configuration syntax, rendered manifests, environment inputs, image/platform compatibility, contract/schema references, and secret leakage. When a runnable profile is available, verify dependency health, migrations, applicable runtime integrations, telemetry export, and recovery. Report how validation was run and which checks were unavailable.
