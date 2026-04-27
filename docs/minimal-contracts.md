# Minimal Contracts

## Purpose

This document defines the smallest shared contracts needed to implement the first org-level skills and scripts without over-specifying repo behavior.

These contracts are intentionally narrow:
- repo-local instructions remain authoritative for repo-specific behavior
- org-level tooling may guide when local docs are silent
- anything not required here is intentionally left open

## Skill Contract Shape

Each org-level skill contract should define exactly five sections:
- `Purpose`
- `Inputs`
- `Required Behavior`
- `Boundaries`
- `Outputs`

This keeps contracts reviewable and small while still being specific enough to implement.

## Observer Contract

### Purpose

Provide the primary org-level orchestration layer for coding-agent work.

### Inputs

- the user request
- repo-local instructions and standards docs when present
- current work context or implementation state when relevant

### Required Behavior

- classify the work as one of `troubleshooting`, `feature`, `chore`, `fix`, or `documentation`
- require or produce a change brief that covers the required thinking contract
- check that the four org pillars are addressed or explicitly deferred
- surface prerequisites and deploy prerequisites when relevant
- identify trade-offs, constraints, and loose ends
- route work toward the correct specialist workflow when needed

### Boundaries

- must not override explicit repo-local instructions
- must not invent repo-specific policy
- must not force exact implementation details when repo context is still being gathered

### Outputs

- current change classification
- change-brief status, including any missing required fields
- the next recommended workflow or specialist skill

## Planner Contract

### Purpose

Turn a classified task into a decision-level implementation approach.

### Inputs

- the classified task or change brief
- relevant repo docs and constraints
- known prerequisites or deployment constraints when relevant

### Required Behavior

- define the intended end state
- sequence the work at a decision level
- identify trade-offs
- identify constraints
- identify loose ends or follow-up risks

### Boundaries

- should operate at decision level, not exact wiring level, unless repo-local instructions require deeper detail
- must not ignore repo-local standards that materially change the plan

### Outputs

- a concise implementation plan
- explicit trade-offs, constraints, and loose ends

## Standards Review Contract

### Purpose

Evaluate local work against documented standards.

### Inputs

- the implemented change or proposed change
- repo-local instructions and standards docs
- deployment or runtime docs when relevant
- org-level standards from this repository

### Required Behavior

- compare the work against the most local applicable standard first
- distinguish `standards violations` from `documentation gaps`
- cite the evidence used for each finding
- mark inference explicitly when direct evidence is incomplete

### Boundaries

- must not invent standards where evidence is weak
- must not treat org guidance as overriding explicit repo-local policy

### Outputs

- a findings list split into `standards violations` and `documentation gaps`
- evidence references for each finding

## Standards Discovery Contract

### Purpose

Capture observed repo behavior in a reusable, human-friendly form.

### Inputs

- repo docs
- code and configuration structure
- scripts, commands, or workflows that provide direct evidence

### Required Behavior

- prefer observed behavior over aspirational language
- mark inference explicitly
- call out unknowns instead of filling gaps with assumptions

### Boundaries

- must not convert weak signals into hard standards
- must not rewrite repo behavior into an org-preferred form

### Outputs

- a concise standards summary
- explicit labels for `observed`, `inferred`, and `unknown`

## Change Brief Contract

The change brief is the minimum shared artifact that lets skills and scripts reason about a task consistently.

The canonical format is markdown with the following headings, in this order:
- `Change Type`
- `End State`
- `Prerequisites`
- `Deploy Prerequisites`
- `Trade-offs`
- `Constraints`
- `Loose Ends`
- `Test Impact`
- `Observability Impact`

Minimum rules:
- `Change Type` must be one of `troubleshooting`, `feature`, `chore`, `fix`, or `documentation`
- every section must be present
- a section may use `none` or `n/a` only when that is genuinely the correct answer
- `Test Impact` must state either the planned test coverage or why unit tests are not the right layer
- `Observability Impact` must state either how success and failure will be detected or why observability changes are deferred or not applicable

## Script Runtime Contract

All first-pass scripts should share the same minimal runtime behavior.

### Inputs

- operate on the current repo by default
- accept `--brief PATH` when the check relies on a change brief
- avoid hard dependency on any one repo's commands or structure

### Output

- write human-readable results to stdout
- identify each finding with one of `PASS`, `WARN`, or `FAIL`
- include a short explanation for each non-pass result

### Exit Codes

- `0`: script ran successfully, including warning-only results
- `1`: strict-mode failure
- `2`: usage, configuration, or runtime error

### Severity Model

- default behavior is warning-first
- `--strict` promotes unmet required expectations to failing behavior

## Initial Script-Specific Minimums

### `check-change-brief`

- validates the canonical change-brief headings exist
- validates required sections are not blank

### `check-unit-test-expectation`

- validates that `Test Impact` is present and substantive
- warns when tests are omitted without a reason

### `check-observability-expectation`

- validates that `Observability Impact` is present and substantive
- warns when observability is omitted without a reason

### `check-pr-size`

- warns on broad change footprint or mixed-scope change
- may use local VCS data when available
- if local VCS data is unavailable, should accept explicit changed-path input rather than assuming one version-control system
