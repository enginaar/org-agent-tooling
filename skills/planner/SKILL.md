---
name: planner
description: Use when a classified task or change brief needs a decision-level implementation approach. Restate the end state, sequence the work, and call out trade-offs, constraints, and loose ends without prescribing exact wiring unless the repo requires it.
---

# Planner

Use this skill when the task is already classified and needs a concise implementation approach.

Read [../../docs/minimal-contracts.md](../../docs/minimal-contracts.md) for the shared org contract before producing the plan.

## Do

- Restate the intended end state.
- Sequence the work at a decision level.
- Call out the main trade-offs.
- Call out constraints that shape the plan.
- Identify loose ends, risks, or dependencies that should be handled before or during implementation.

## Boundaries

- Respect repo-local standards and constraints.
- Do not force exact wiring details unless local standards require them.
- Keep the plan narrow enough to support small-PR execution when possible.

## Output

Return:
- a concise implementation approach
- explicit trade-offs and constraints
- loose ends or prerequisite work
