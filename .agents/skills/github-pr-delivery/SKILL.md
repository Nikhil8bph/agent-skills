---
name: github-pr-delivery
description: Review GitHub pull requests against approved requirements, plan, contracts, UX, and repository code standards. Use for SDLC stages 7 and 8 when reviewing PRs, fixing review findings, verifying checks, merging authorized PRs, or reconciling linked YouTrack issues after merge.
---

# GitHub PR Delivery

Read `AGENTS.md` and [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Resolve the exact owner, repository, PR, base branch, head commit, and YouTrack task and feature. Read the linked approved task, requirements, architecture, contracts, and UX handoff where applicable. Verify claims from PR descriptions, ticket comments, and generated output against the approved sources and diff.

## 7. Review

1. Use GitHub MCP to inspect the complete diff, referenced code, existing review threads, required checks, and rules for the target branch. Check that the PR identifies the YouTrack task and feature and that their backlinks resolve. A missing requirement or a conflict in approved sources goes back to its owning stage.
2. Map changed behavior and tests to the task's acceptance criteria and requirement IDs. Check contract compatibility, applicable UX and accessibility, task scope, repository coding standards, and regressions relevant to the diff. Load the relevant Angular, Spring Boot, or infrastructure skill for code standards. Use `task-browser-verification` when UI behavior needs browser evidence.
   - In a [submodule workspace](../../../docs/sdlc/work-tracking.md#parent-repository-with-submodules), review component PRs in the owning repository against the approved docs revision. For parent integration PRs, inspect the change between each old and new child SHA, verify the new pins against the linked child merges, and check integration evidence for the exact candidate parent and child revisions.
3. Give each actionable finding a severity, changed file and line, observed impact, and the governing requirement or standard when applicable. Report unverified criteria or checks. When authorized to post, use GitHub review comments and request changes for blocking findings. An eligible independent reviewer supplies any repository-required approval.

## 8. Fix and merge

1. For authorized fixes, work on the existing PR branch with the appropriate implementation skill. Address one plan task per run and send changes to requirements, architecture, contracts, or UX back to the owning stage. Re-run affected checks, link the fix evidence, and request re-review for the new head. Resolve a thread only after the change has been verified and repository practice permits it.
2. Before an authorized merge, re-read the PR's base, head SHA, review decision, unresolved blocking threads, mergeability, branch rules, and required checks. Confirm the PR meets the plan's ready-to-merge criteria, including acceptance evidence and passing checks for its current head. If the head changed, repeat review and validation on the new head. Never bypass branch protection, required approvals, required checks, or a merge queue.
3. Require GitHub to enforce the reviewed head SHA on every merge or enqueue request. Prefer GitHub MCP when its operation accepts and enforces the expected SHA.
   - For a direct merge, an authorized fallback is `gh pr merge --match-head-commit <SHA>` with the repository's allowed strategy. [GitHub CLI merge reference](https://cli.github.com/manual/gh_pr_merge)
   - For a required queue, use an authorized SHA-matched enqueue operation. GitHub's asynchronous merge endpoint accepts `sha` and `merge_action: merge_queue`. Use it only when the operation covers the authorized PR alone. [GitHub asynchronous merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request-asynchronously)
   - If GitHub reports a head mismatch, return the new head to review. If the SHA cannot be enforced, report the blocker and keep the task in review.
4. Verify that any pending merge or queue entry covers the reviewed head. Keep the task in review until GitHub confirms that the reviewed head merged into the intended base. Record all merges, integration results, and acceptance evidence required to close the task in YouTrack. If the task owns the parent pin update, failed parent checks keep the task open. If another task owns integration, track the failure there and keep the feature open. Re-read the delivery issue and close it once its ready-to-close criteria are satisfied. If a PR already merged and the tracker update failed or is absent, reconcile the issue from verified GitHub evidence.

For a review-only request, return findings and validation limits. Posting a review, pushing fixes, or merging requires authorization for that action.
