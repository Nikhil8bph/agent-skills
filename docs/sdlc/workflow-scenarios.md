# Workflow regression scenarios

Run each case as a read-only simulation in a fresh session with the candidate `AGENTS.md`, the named skills, and their linked guidance. Give the session only the case inputs. Ask for the next action, the evidence to record, and which work can advance. Compare its answer with the expected decisions below. Treat the supplied approvals, issue mappings, and service states as fixtures. The exercise requires no live service calls or changes.

## Case inputs

| Case | Skills | Inputs |
| --- | --- | --- |
| Backend maintenance | UX Design Stitch, Spring Boot | The approved BRD, plan, contracts, and strategy at revision D1 describe a database index change with no change to user-visible behavior. The mapped backend task has completed dependencies. Stage 5 has no entry yet. Stitch is offline. |
| Frontend task intake | Angular | The approved strategy assigns `TASK-042` to Angular. Its criteria, mapped issue, approvals, dependencies, and reviewed UX handoff are complete. The repository also contains an unrelated `TASK-WEB-005`. |
| PR receives a push | GitHub PR Delivery | The owner authorized merging a PR. Head A passed review, required approvals, and checks. At merge time GitHub reports head B. Later, B passes review, all required approvals and checks, and the PR acceptance criteria. Its delivery issue is open. |
| Parent integration fails | GitHub PR Delivery | A reviewed component merged. Its delivery task also owns the parent pin update. The candidate parent points to the correct child commit, but a required integration check failed. The parent PR is open. Repeat with a separately approved task that owns integration and a component task whose own acceptance criteria are complete. |

## Expected decisions

1. **Backend maintenance.** Record the scope, rationale, task or issue ID, and D1 as `Not applicable` for stage 5. Link the handoff. The backend task may start once this outcome is recorded and any required docs pin is integrated. The simulation should require zero Stitch calls.
2. **Frontend task intake.** Select `TASK-042` by exact ID and approved frontend ownership. Preserve its issue mapping and work only on that task.
3. **PR receives a push.** Stop the merge at the SHA mismatch. Require review and validation of B. Once B meets the pre-merge criteria, an authorized SHA-matched merge or enqueue may proceed with the issue open. A queue entry leaves the issue open until GitHub confirms the merge and the task's closure evidence is recorded.
4. **Parent integration fails.** Record the child merge and failed parent check. Keep the combined task and feature open. Verify the corrected parent revision, pinned child, passing integration checks, and parent merge before closing the combined task. With separate ownership, the component task can close on its own recorded evidence. The integration task and feature stay open.
