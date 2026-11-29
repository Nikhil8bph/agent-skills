# Business discovery and BRD

## Discovery prompts

Choose questions that can resolve open decisions for the current release.

| Area | Prompts |
| --- | --- |
| Outcomes | What problem, audience, and value justify the change? What measures define success over the relevant time horizon? Who approves scope? |
| Personas and access | Who uses, administers, or supports it? What goals, permissions, onboarding paths, and role distinctions matter? |
| Workflows | What triggers each flow? What are its inputs, validations, state transitions, outputs, notifications, and background actions? |
| Exceptions | What happens on invalid inputs, timeouts, duplicate requests, conflicting edits, and cancellation? What limits or recovery paths apply? |
| Data and integrations | What is captured, migrated, audited, retained, or exported? Which external services and privacy, residency, or compliance rules apply? |
| Non-functional requirements | What latency, load, concurrency, access, accessibility, platform support, security, and audit expectations can be tested? |

For an unclear decision, record the options and their effect on scope, cost, or behavior. Capture the chosen rule and any remaining uncertainty.

## BRD template

1. **Executive summary** with the problem, objective, audience, success measures, and decision owners.
2. **Personas and permissions** with roles, goals, and pain points.
3. **Scope** with MoSCoW priorities, release exclusions, assumptions, constraints, and dependencies.
4. **Functional requirements matrix** with a stable FR ID, capability, priority, and acceptance evidence for each requirement.
5. **User stories** in the form “As a [role], I want [feature], so that [benefit]”, with Given-When-Then scenarios for primary behavior and relevant failures.
6. **Non-functional requirements** with measurable thresholds or test criteria.
7. **Questions, decisions, and risks** with impact, resolution or mitigation, and owner where known.
