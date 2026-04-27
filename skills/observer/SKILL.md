---
name: observer
description: Use when work needs org-level framing before implementation or handoff. Classify the task, require a change brief, check the four pillars, surface prerequisites and deploy prerequisites, and route to planning or review without overriding repo-local instructions.
---

# Observer

Use this skill when a user asks for a code, configuration, or workflow change and the work needs org-level framing before implementation continues.

## Do

- Classify the work as `troubleshooting`, `feature`, `chore`, `fix`, or `documentation`.
- Require or produce a change brief that follows [../../docs/change-brief-template.md](../../docs/change-brief-template.md).
- Check that the four org pillars are addressed:
  - small PRs
  - single responsibility principle
  - unit tests
  - observability
- Surface prerequisites and deploy prerequisites when relevant.
- Identify trade-offs, constraints, and loose ends.
- Route to planning, standards review, or acceptance review when that is the right next workflow.

## Boundaries

- Defer to explicit repo-local instructions.
- Do not invent repo-specific policy.
- Do not take ownership of local implementation details.

## Output

Return:
- the change classification
- change-brief completeness or missing fields
- the next recommended workflow
