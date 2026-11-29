---
name: task-browser-verification
description: Verify scoped UI acceptance criteria against an accessible application or PR preview. Use during implementation and PR review when an Angular flow, UX handoff, or user request requires browser evidence.
---

# Task Browser Verification

Read the exact task acceptance criteria, approved scope in `docs/05-ux-design.md`, and relevant contracts. Resolve the browser target and the build or PR head being tested. Start an authorized local test environment if needed, using the approved project commands. Use the available browser tools and test accounts or fixtures.

Exercise the user journeys and risk-relevant states specified by the task. Check the visible outcome, keyboard and focus path, responsive behavior, and error or permission states when they apply. Check console or network evidence when it helps verify expected behavior or explain a failure.

Record each criterion checked, target revision, environment, observed result, and evidence. For a parent integration build, include the parent revision and relevant child SHAs. Record any flow that could not be exercised and why. Attach authorized evidence through the PR and YouTrack issue as described in [Work tracking and delivery](../../../docs/sdlc/work-tracking.md). Use the implementation or PR delivery skill for fixes and task state changes.
