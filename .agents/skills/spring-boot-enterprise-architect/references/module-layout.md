# Maven modules and Java packages

## Maven topology

For an approved microservice topology, keep the Maven Wrapper at the backend root. The root aggregator/parent POM manages coordinates, Java release, Boot and Cloud BOMs, dependency/plugin versions, modules, and approved shared compiler, test, coverage, and static analysis settings. Keep shared libraries limited to approved interfaces and reusable code. Each leaf service owns its runtime configuration, migrations, tests, and deployable artifact.

```text
backend/
├── pom.xml                              # root aggregator/parent; no service code
├── shared/                              # only approved cross-service modules
│   ├── pom.xml                          # optional aggregator
│   └── <shared-module>/
│       └── pom.xml
└── services/
    ├── pom.xml                          # optional service aggregator
    ├── <bounded-context>-service/
    │   ├── pom.xml
    │   └── src/
    └── <another-context>-service/
        ├── pom.xml
        └── src/
```

For an approved multi-module monolith, use the same parent build and version governance. Organize modules around capabilities and produce the approved deployable. A single-module monolith can use capability packages inside one application. Route any conflict with Maven or the approved topology back to architecture planning.

## Package layout

Use one lowercase reverse-DNS product base such as `com.example.blog`. A microservice appends a bounded-context suffix such as `com.example.blog.identity`. Place the Spring Boot application class at the application or service base to scope component scanning.

```text
com.example.blog/                      # single-module monolith base
├── config/                 # Spring and integration configuration
├── security/               # filters, principals, authorization policies
├── resources/              # HTTP resource contracts/interfaces, when used
├── controller/             # HTTP adapters/resource implementations
├── service/                # application workflows and transactions
├── facade/                 # persistence/integration orchestration boundary
├── repo/                   # Spring Data repositories and specifications
├── entities/               # JPA persistence entities
├── dtos/
│   ├── request/            # inbound API models
│   ├── response/           # outbound API models
│   └── common/             # genuinely shared API value types, when needed
├── mapper/                 # MapStruct and explicit boundary mapping
├── exception/              # domain/API exceptions and handlers
├── validation/             # custom validators
├── events/                 # approved event publishers/consumers/models
├── clients/                # approved outbound service/provider clients
└── util/                   # stateless, service-local utilities only
```

A modular monolith applies the relevant layers inside each capability, such as `com.example.blog.posts.service` and `com.example.blog.users.service`. Reserve application-wide configuration and security for shared policy. Capabilities use approved interfaces or events across boundaries. Keep internal entities, repositories, and implementation packages private to their owner. Omit packages with no current responsibility.

Place runtime resources and migrations in the owning module's `src/main/resources` and mirror Java packages in `src/test/java`. Verify Maven module dependencies and mapping generation before opening the PR.
