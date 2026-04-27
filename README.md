# Org Agent Tooling

This project defines reusable organization-level agent working style and enforcement.

The goal is to build organization-level skills, scripts, and documentation that improve coding-agent output without overriding repo-local ownership. The tooling should standardize engineering practice while staying compatible with existing repo skills and local standards.

## Design Goals
- Preserve the strong parts of the `uneepi-v2` operating model.
- Keep repo-local instructions authoritative for local implementation details.
- Add an organization-level observer/orchestrator layer instead of a possessive top-down controller.
- Enforce four organization pillars:
  - small PRs
  - single responsibility principle
  - unit tests
  - observability

## Initial Structure
- `docs/`: specifications and operating-model documents.
- `skills/`: future org-level reusable skills.
- `scripts/`: future deterministic checks and helpers.

## Specification
- `docs/specification.md`: the repository specification and operating contract for org-level agent tooling.

## Working Principle
The org layer should prefer composition over replacement:
- repo-local `AGENTS.md`, `STANDARDS.md`, deployment contracts, and local skills remain the owner for repo-specific rules;
- org-level tooling supplies shared framing, review discipline, guardrails, and reusable enforcement.
