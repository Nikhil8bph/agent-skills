# Angular API, state, and route patterns

## API integration

- Derive typed API base URLs and public identifiers from environment configuration. Use a shared endpoint map that follows the approved route paths. Keep endpoints, envelope types, pagination metadata, and required headers synchronized with the contract.
- Preserve the distinction between transport DTOs and view models when their shapes differ. Normalize errors at the client boundary and retain safe server correlation IDs.
- Register functional HTTP interceptors at the appropriate provider scope. Attach credentials only to the approved API origins. Preserve explicit authorization headers. Give feature code the original error context while exposing safe messages to users.
- If the approved authentication flow refreshes tokens, share the in-flight refresh across callers and retry eligible requests after success. On failure, clear credentials and follow the approved sign-in recovery flow.
- Keep password, token, and server-credential material out of client configuration and logs. Public browser configuration belongs in the environment files.

## Feature state and routes

- Derive flag keys with `keyof typeof environment.features` or the existing typed registry. Reuse one flag source for route policy, rendering, and feature services. All privileged actions require backend authorization.
- Use functional guards for access, feature availability, or unsaved changes. Return a navigation decision and keep unrelated mutation out of the guard. Keep authorization decisions in the existing policy or auth service.
- Use computed signals for derived values and avoid replicating server state in UI services. Use the async pipe, `take(1)`, or `takeUntilDestroyed()` as appropriate for stream lifetimes.
- Keep the route page responsible for loading, empty, error, retry, and success states. Presentational components render state and emit intent. Use semantic controls, keyboard interactions, and focus management.

## Review and verification

Check lazy routing and provider scope, contract-backed endpoint construction, permissions, duplicate requests and refresh race behavior, state transitions, accessibility, and subscription cleanup for the paths changed by the task.
