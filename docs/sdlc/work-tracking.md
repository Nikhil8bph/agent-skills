# Work tracking and delivery

## Product setup

Use one [YouTrack Cloud](https://nikhilshareware.youtrack.cloud/) project per product. Integrate each GitHub repository that ships the product with that project. Resolve the product from an existing issue, repository mapping, or user-supplied project key. Search for an existing project before provisioning one. If provisioning is authorized, confirm the target owner, key, and repositories before creating or linking anything. Use the provider's administration UI when the available MCP tools only discover projects. Configure the [YouTrack GitHub VCS integration](https://www.jetbrains.com/help/youtrack/cloud/github-integration.html) for each mapped repository to show PRs and their state in the issue activity.

- **YouTrack** owns features, delivery issues, priorities, owners, dependencies, readiness and delivery status, design and PR references, blockers, and operational follow-ups.
- **Git** owns approved BRDs, plans, machine-readable contracts under `docs/contracts/`, the UX handoff, stable requirement and task IDs, detailed work breakdowns, and application code.
- **GitHub** owns repositories, PRs, review discussions, CI results, rules, and merges. When requested, use GitHub Projects for views of repository and PR activity. Use GitHub MCP to find or create the board under the specified user or organization and maintain its views and PR entries. Track delivery issues in the product's YouTrack project.
- **Google Stitch** owns editable UX projects and screens. The repository handoff identifies the reviewed scopes and references their designs.

## Parent repository with submodules

Use this layout when the approved application development plan selects a parent repository with four Git submodules. The product root remains the Codex workspace root. The parent records the exact child commits for an integrated revision. [Git submodules](https://git-scm.com/docs/gitsubmodules)

| Workspace path | Repository ownership |
| --- | --- |
| Product root | Shared `AGENTS.md`, `.agents/skills/`, `.codex/config.toml`, `.gitmodules`, child commit pins, and integration CI |
| `frontend/` | Angular source and frontend checks |
| `backend/` | Spring Boot source, Maven build, migrations, and backend checks |
| `infra/` | Deployment configuration and operational checks |
| `docs/` | Stage documents, `05-ux-design.md`, `contracts/`, and product workflow documentation |

### Set up the checkout

1. Record the parent and child repositories, owners, access, and integration responsibilities in the application development plan. When adopting the layout around existing code, assemble it in a fresh checkout and preserve the child histories. Publish the child commits before adding their paths with `git submodule add` in an authorized parent setup.
2. Use `git clone --recurse-submodules` for a fresh checkout. For an existing clean checkout, use `git submodule update --init --recursive` to bring children to the recorded commits. Review local changes before changing a child checkout. Give parent CI read access to every required child and have it test the pinned revisions. [Cloning and updating submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) · [GitHub Actions checkout access](https://github.com/actions/checkout#checkout-multiple-repos-private)
3. Integrate the parent and all four children with the same product's YouTrack project. Keep each repository's own PRs and review rules.

### Deliver and integrate

1. Verify the owning Git root and remote before editing or committing. Read the parent and applicable child instructions. Use a work branch in the owning repository, and stage a child pin change separately in the parent as planned.
2. Publish approved document and contract revisions in the `docs` child. Integrate the approved docs commit into the parent before dependent stages rely on it. Skills use parent-relative paths such as `docs/05-ux-design.md` and `docs/contracts/`. In GitHub and YouTrack, link directly to the artifact and commit in the docs repository. When child CI needs a contract, use that approved docs revision.
3. Review and merge component PRs in their owning repositories. In the parent integration PR, link the component PRs and record the published commits after merge. Review the old and new child SHAs and run applicable integration checks from the candidate parent revision with its exact child pins.
4. Link the component and parent PRs to the relevant YouTrack tasks and feature. When the same task includes integration, verify both merges and integration evidence before closing it. If integration is a separate approved task, track it with dependencies and keep the feature open until the parent integration is verified.

## YouTrack issue model

| Work | Track in YouTrack | Link to the source |
| --- | --- | --- |
| Product feature | One parent feature issue with outcome, scope, priority, owner, milestone, open decisions, and requirement IDs | Approved BRD, architecture, API/spec contracts, and implementation plan |
| Milestone and BLI | Use the project's release or milestone field when available. Create or reuse a child feature/BLI issue when it needs its own ownership or delivery tracking | Phase and `BLI-*` IDs in the approved strategy |
| Delivery task | One issue per approved `TASK-*` with owner, owning repository where relevant, acceptance criteria, dependencies, verification evidence, and blockers | Feature or BLI, task section, applicable requirement and contract references |
| Activity and subtask | Keep execution steps in the task checklist. Split work into separate issues when it needs its own owner, dependency, or verification and the plan supports it | Activity/subtask in the strategy |
| UX scope | Record screen coverage and design readiness on the feature and affected frontend issues. Use a linked design issue when the scope needs separate scheduling or review | Matching `docs/05-ux-design.md` section, Stitch project, and current reviewed screens |
| Review or maintenance | Keep in-scope PR findings in GitHub review threads. Create a linked YouTrack defect or follow-up when further work needs separate ownership or scope | PR or comment, affected requirement, verification evidence |

Use the project's existing issue types, fields, states, tags, and link names. Discover permissible values before writing. Use stable plan IDs in searchable issue descriptions, and use parent-child and dependency links when available. Search within the selected project for the existing feature or plan ID before creating an issue. After a timeout or partial write, re-read the relevant issue and links before retrying. Reuse configured tags such as design or review tags when applicable. The issue IDs and links provide traceability.

## Adopt this workflow in an existing product

1. Before applying the new stage gates, have the artifact owner inventory the approved contract and UX revisions and their approval records. If both legacy and new paths exist, reconcile competing copies before publishing the migration.
2. The artifact owner moves `contracts/` to `docs/contracts/` and `docs/DESIGN.md` to `docs/05-ux-design.md`. Preserve contract content, requirement and task IDs, scope anchors, and reviewed Stitch screen references. Update affected document links, schema references, and lint, generation, or CI paths. Validate those consumers after the move.
3. Keep the original commit-pinned approval evidence in YouTrack and add links to the migrated revision. Reuse prior approval when the owner verifies that the move preserved the approved content and reviewed UX scope. Send substantive changes or incomplete screen coverage back to the owning stage before advancing.
4. Reconcile any legacy task-status table with GitHub evidence and import verified states, dates, and blockers into YouTrack. Treat the old table as historical after migration. The approved plan continues to define task scope and dependencies.

## Stage evidence and state

Record each stage's outcome on the feature or linked issue with the stage name, scoped artifact links, revision, decision, and approver when approval applies. Prefer immutable GitHub links to committed revisions. For material still in progress, identify the draft and use the available branch or PR link until there is a committed handoff. Record the user's actual approval before advancing.

For delivery tasks, map these milestones to existing YouTrack states:

1. **Planned** after stage 4 approval and task synchronization.
2. **In progress** when the owner starts an eligible task in stage 6, or resumes work for review fixes.
3. **In review** when the PR is ready and includes the acceptance and verification evidence. Return to active work while changes are being made.
4. **Blocked** when a dependency, unresolved decision, approval, or failed validation prevents the task from proceeding. Record the reason and evidence.
5. **Done** after GitHub confirms the merge and all workstreams and applicable acceptance criteria, validation, and Definition of Done have evidence. A draft, unmerged or merely closed PR, or a merge queue entry leaves the task open.

If a milestone has no matching state in the project, record it with the available issue fields or an evidence comment and report the state mapping gap.

Mark the parent feature done after its required tasks and feature-level acceptance criteria are verified, including any release or operational verification the approved scope requires. Record any new maintenance work in linked issues and take it through the stages that its scope affects.

When YouTrack is unavailable, report the issue ID if known and the exact pending update in the handoff. Continue local work if approvals and dependency readiness can be verified from existing evidence. Re-read remote state and apply pending updates when access returns. When GitHub is unavailable, retain the local diff and review evidence and leave merge and tracker closure pending.

## Production verification

When production delivery is in scope, name the release owner in the implementation strategy. After deployment, that owner records the target environment, deployed revision or artifact digest, deployment link and time, smoke-test result, and agreed rollback trigger on the feature or its linked release issue. If smoke checks fail, record the recovery outcome and keep release verification open.

Identify who will check the BRD success measure, when, and where the result will be recorded. If the measure is a feature acceptance criterion, keep the feature open until the result is verified. If the approved observation window extends beyond delivery and the measure is a follow-up, link the owned follow-up before closing the feature.

## Link each PR and UX handoff

- Use a branch name such as `codex/APP-123-sign-in` and a PR title such as `[APP-123] Add sign-in form` with the real delivery issue ID. In the PR description, include the real delivery and parent feature IDs as text and link both issues, the plan task ID, requirement IDs, relevant artifact revisions, and the acceptance and test evidence. Include UX links for UI changes. Put the parent feature ID in each relevant PR description, including when the task belongs to a BLI. With VCS integration, YouTrack associates PRs with issues referenced in the title or description.
- After opening or updating a PR, verify it appears on the delivery and feature issues. If the VCS integration is absent or activity cannot be verified, record the canonical GitHub PR URL on both issues through YouTrack MCP. Reuse a single PR reference on each issue when updating it.
- Link the scoped `docs/05-ux-design.md` revision and its outcome on the feature and affected issues. For `Not applicable`, include the no-UX rationale and approved source revision. For a design scope, also record the Stitch project and reviewed screen links or IDs. Update those references after re-review. Record incomplete coverage or blockers with the draft status. Preserve private design visibility, and attach previews only when authorized.
- After merging, record the GitHub merge reference, relevant checks, and acceptance evidence on the delivery issue. Link the delivery result from the feature. Review and merge details remain in GitHub.

## MCP access

This repository declares remote YouTrack and GitHub servers in [Codex configuration](../../.codex/config.toml). Supply `YOUTRACK_MCP_TOKEN` and `GITHUB_MCP_TOKEN` in the environment that launches Codex. Use authorized accounts with access to the intended product and only the permissions required for the operation. Use a YouTrack permanent token with YouTrack scope and a supported GitHub token with the necessary repository or Projects permissions. Keep credentials outside Git and issue content. Reopen the workspace after configuration or environment changes and verify discovery by finding the intended YouTrack project or issue and reading the GitHub repository or PR. [YouTrack MCP setup](https://www.jetbrains.com/help/youtrack/cloud/model-context-protocol-server.html) · [GitHub MCP remote setup](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-codex.md)

Prefer MCP for tracking, PRs, Projects, maintenance, reviews, and verification. Discover each operation and its schema before use. If GitHub MCP lacks a needed capability, use an already authenticated GitHub CLI or GitHub UI where available and authorized. Verify the result in the service before updating the other system. Remote writes apply only to the requested project and scope.
