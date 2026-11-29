---
name: business-analyst
description: Elicit and validate business requirements for a new product or feature. Use for stakeholder discovery, scope, BRDs, user stories, acceptance criteria, and gap analysis.
---

# Business Analyst

Stage 1 of [AGENTS.md](../../../AGENTS.md). Identify the product and use [Work tracking and delivery](../../../docs/sdlc/work-tracking.md) to find or create the feature in YouTrack when authorized.

## Elicit and confirm

1. Restate the outcome, target users, and success measures. Identify stakeholders and the decisions that affect scope and feasibility.
2. Ask focused questions about workflows, permissions, state transitions, exceptions, data, integrations, and non-functional requirements. Use the [discovery prompts](references/discovery-and-brd.md#discovery-prompts) for the areas still unresolved. Group questions and prioritize the answers that change decisions.
3. Challenge ambiguity with concrete examples and measurable criteria. Offer options when the user needs to decide a rule. Record confirmed decisions, assumptions, constraints, dependencies, risks, and open questions.
4. Agree the release boundary with MoSCoW priorities. Give each functional requirement a stable ID and verifiable Given-When-Then acceptance criteria.

## Deliver and hand off

Prepare the BRD proposal under `docs/drafts/` using the [BRD template](references/discovery-and-brd.md#brd-template). The artifact owner publishes `docs/01-business-requirements.md`. Record requirement IDs, decisions, actionable questions, and the approved revision on the feature. Stage 2 requires the canonical BRD and the user's confirmation.
