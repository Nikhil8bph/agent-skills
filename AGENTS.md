# Software Development Lifecycle

Run the stages in order for each product or feature scope. A stage can reuse an approved artifact that covers the scope. Record the artifact revision and approval before advancing. If a change invalidates an approval, return to the owning stage and revalidate the affected downstream work.

Use one [YouTrack](https://nikhilshareware.youtrack.cloud/) project per product, with a feature issue and linked delivery tasks. Git holds the approved specifications and source. Google Stitch holds the UX designs. GitHub holds PRs, CI, and merge records. Use [Work tracking and delivery](docs/sdlc/work-tracking.md) for issue mappings, PR and UX linking, tool setup, and tracker recovery.

When the approved plan uses a [parent repository with submodules](docs/sdlc/work-tracking.md#parent-repository-with-submodules), open Codex at the product root. The parent owns shared workflow configuration and integration. Work and open PRs in the repository that owns each change. Use the approved documents and contracts at the parent workspace paths, and account for required parent pin updates when verifying delivery.

The stage skills live in [`.agents/skills/`](.agents/skills/).

## Workflow Order

```mermaid
flowchart TD
    A[1. business-analyst] --> B[2. solution-architect-app-planning]
    B --> C[3. solution-architect-api-contracts]
    C --> D[4. implementation-architect]
    D --> U[5. ux-design-stitch]
    subgraph S["6. Implementation"]
        T{Select one eligible task}
        T --> I[Infrastructure]
        T --> BE[Spring Boot]
        T --> FE[Angular]
    end
    U --> T
    I --> R[7. Review the task PR]
    BE --> R
    FE --> R
    R -->|Changes requested| F[8. Fix findings and revalidate]
    F --> R
    R -->|Approved and checks passed| M[8. Merge and verify]
```

### 1. `business-analyst`

- Use first whenever a new product, platform, feature, or business idea is introduced.
- Elicit requirements, define MoSCoW scope, and prepare the **Business Requirement Document (BRD)** for `docs/01-business-requirements.md`. Capture personas, functional requirement IDs, Given-When-Then acceptance criteria, NFRs, risks, and open questions.
- Track the feature, decisions, and actionable questions in YouTrack. Stage 2 requires the canonical BRD and the user's confirmation.

### 2. `solution-architect-app-planning`

- Requires the **BRD** from stage 1 as mandatory input. If it's missing, ask for it (or re-run stage 1) before proceeding.
- Prepare the **Application Development Planning Document** for `docs/02-application-development-plan.md`. Cover feasibility, ADRs, topology, data models, security, rate limits, resilience, and integrations. Leave endpoint, DTO, and event design to stage 3.
- Link the architecture revision and track pending decisions in the feature issue. Stage 3 requires the canonical plan and the user's confirmation.

### 3. `solution-architect-api-contracts`

- Requires **both** the BRD (stage 1) and the Application Development Planning Document (stage 2) as mandatory input.
- Use approved architecture to prepare the **API Contract & Integration Specification** for `docs/03-api-contract-integration-specification.md` and its OpenAPI, AsyncAPI, and JSON Schema artifacts for `docs/contracts/`. Cover REST, events, DTOs and envelopes, endpoint security and rate limits, and in-scope integration contracts.
- Link the specification and machine-readable contract revisions in the feature issue. Stage 4 requires the canonical artifacts and the user's confirmation.

### 4. `implementation-architect`

- Requires **all three** prior artifacts as mandatory input: the BRD (stage 1), the Application Development Planning Document (stage 2), and the API Contract & Integration Specification Document (stage 3).
- Write `docs/04-implementation-strategy.md` with a five-tier WBS (Phase/Milestone → BLI → Task → Activity → Subtask), requirement-to-task traceability, dependencies, and a Definition of Done.
- Synchronize planned delivery issues in YouTrack after the user confirms the strategy. Stage 5 requires the approved strategy.

### 5. `ux-design-stitch`

- Determine UX impact from the approved outputs of stages 1–4 and the relevant contracts. If the scope has no UX impact, record `Not applicable`, the reason, and the approved source revision in its handoff. This satisfies stage 5 for that scope without a Stitch session.
- For a scope with UX impact, inventory every screen, flow, and required state. Use Google Stitch MCP to create missing screens, review the complete set, and revise and re-review screens with findings.
- For UX work, record the reviewed inventory and current Stitch links in `docs/05-ux-design.md` and link the handoff from the YouTrack feature and related design and frontend issues. Stage 6 can start for that scope once every required screen is covered and reviewed and the handoff is `Ready for Angular`. Return affected screens to design review when a change invalidates the handoff.
- Stop at a non-mutating assessment when the approved sources conflict or when a scope with UX impact requires an unavailable Stitch session.

### 6. Implementation

Begin after stage 5 is satisfied for the scope and the selected task's dependencies are complete. Use the task as the unit of implementation and PR review.

- **`angular-enterprise-architect`** implements frontend tasks from the approved contracts, strategy, and scoped UX handoff.
- **`infrastructure-agent`** implements approved deployment topology, service wiring, observability, and recovery. Stop at assessment when a required artifact or approval is missing.
- **`spring-boot-enterprise-architect`** implements backend tasks against the approved API/event contracts and strategy.
- Run task verification and open or update the authorized PR through GitHub MCP. Include the YouTrack task and feature IDs and links, plan task ID, acceptance criteria, and validation evidence. Move the YouTrack task to the project's review state when the PR is ready for review.

### 7. PR review

- Use [github-pr-delivery](.agents/skills/github-pr-delivery/SKILL.md) to review the current PR diff against approved requirements, task acceptance criteria, architecture, contracts, applicable UX, and repository code standards. Verify coverage and CI evidence for the head commit. Use `task-browser-verification` for applicable UI flows.
- Record actionable findings in GitHub when authorized. Request fixes for blocking findings and leave the task open until stage 8 verifies the merge.

### 8. Fix findings, merge, and close

- Fix in-scope findings on the existing PR branch using the relevant implementation skill. Route scope or specification changes back to the owning stage. Re-run affected validation and return the changed PR to stage 7.
- **Ready to merge.** Merge only when authorized, after the PR's acceptance evidence, review, approvals, required checks, and repository rules are satisfied for its current head.
- **Ready to close.** Verify the required merges in GitHub, complete any parent integration assigned to the task, and record the merge commits and task acceptance evidence in YouTrack. Then close the task. Close the feature after its required tasks and feature criteria are satisfied, including [production verification](docs/sdlc/work-tracking.md#production-verification) when delivery to production is in scope.

## Rules

- Store project planning, requirements, architecture, API specification, implementation strategy, UX handoff, decision, and project-report documents under `docs/` using an appropriate scoped subdirectory when needed. Do not create project documents at the repository root. Keep machine-readable API/event/schema contracts under `docs/contracts/`, and keep source-adjacent technical metadata only where its owning tool or framework requires it.
- Follow the directory and module topology approved by `docs/02-application-development-plan.md` and decomposed by `docs/04-implementation-strategy.md`; do not create ad hoc source roots, duplicate applications, or alternate folder conventions during implementation.
- Use Maven exclusively for Spring Boot builds. Do not create or recommend Gradle build files, Gradle wrappers, or Gradle commands; if an approved upstream artifact requires Gradle, report the conflict and route it back to the appropriate architecture stage. For an approved Spring Boot microservice architecture, use one root Maven aggregator/parent `pom.xml` with `packaging` set to `pom` to declare the module hierarchy and centrally manage Java, Spring Boot/Spring Cloud, dependency, and plugin versions. Keep the Maven Wrapper at the backend root. Put each deployable microservice in an isolated leaf module (optionally beneath domain/service aggregators); keep business code out of the root and never depend on another service's implementation module.
- Apply the Spring Boot package structure to monoliths as well as microservices. Give a single-module monolith a lowercase reverse-DNS product base package; give each microservice a distinct bounded-context/service suffix. Under each monolith application or microservice base, separate `config`, `security`, `resources`, `controller`, `service`, `facade`, `repo`, `entities`, `dtos.request`, `dtos.response`, mapping, exception, validation, event, and client responsibilities when they exist. For a modular monolith, keep each bounded context in its own capability package/module and repeat the applicable responsibility split inside it; do not flatten unrelated capabilities into global layer packages or create empty placeholder packages.
- Create every new Angular component/page with separate `.component.ts`, `.component.html`, `.component.scss`, and `.component.spec.ts` files. Keep tests colocated for other executable Angular units, and do not use inline component templates/styles or omit tests merely to reduce file count.
- Never jump straight to implementation without a BRD, Application Development Planning Document, API Contract & Integration Specification Document, and implementation strategy (BLIs/Tasks/Activities/Subtasks) in hand.
- Never fabricate business rules, architecture decisions, API contracts, or backlog items that weren't established in the preceding stage - go back and ask, or re-run the earlier skill.
- If a gap is discovered during implementation (e.g. a missing endpoint, an unclear business rule, or a task with no traceable requirement), resolve it by returning to the appropriate earlier stage rather than deciding it ad hoc in code.
- Execute exactly one `TASK-*` from `docs/04-implementation-strategy.md` per implementation or fix run. Dependencies may be read for context, but sibling tasks require separate runs and separate status updates.
- The `ux-design-stitch` stage handles one approved UX scope per run, which can cover multiple frontend tasks. It writes the canonical `docs/05-ux-design.md` handoff and saves requested design previews or references in a scoped design-artifact directory.
- When subagent delegation is available and authorized, prefer one isolated subagent per task. Keep file sets, shared services, and issue updates isolated. The coordinating parent owns the status transition after reviewing the evidence.
- Treat `docs/01-business-requirements.md`, `docs/02-application-development-plan.md`, `docs/03-api-contract-integration-specification.md`, and every file under `docs/contracts/` as read-only for agents. Stages 1–3 prepare proposed prose under `docs/drafts/` and present proposed contract changes in the handoff for the user or artifact owner to publish. Route discrepancies to the owning stage.
- Before creating code, configuration, scripts, or deployment assets, search for and reuse existing approved implementations and shared utilities. Follow SOLID principles, clean-code practices, focused responsibilities, explicit interfaces, idempotency, and task-scoped refactoring; do not duplicate behavior or add speculative abstractions.
