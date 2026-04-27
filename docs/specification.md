# Org Agent Tooling Specification

## Purpose

This repository defines organization-level agent tooling that improves coding-agent execution without taking ownership away from the repositories being worked in.

The output of this repository is:
- reusable skills
- deterministic scripts
- documentation that defines shared working standards

This repository is not a product repo. It is a standards and enablement repo.

## Problem Statement

Coding agents can move quickly, but they often drift in scope, understate trade-offs, skip tests, blur responsibilities, and leave deployment or observability gaps unaddressed.

The organization needs a reusable tooling layer that:
- improves decision quality
- enforces core engineering expectations
- supports specialist workflows
- remains compatible with repo-local standards and instructions

## Core Constraint

The org layer must not be possessive.

That means:
- repo-local instructions remain authoritative for local implementation details
- org-level skills compose with repo-local skills instead of replacing them
- org-level scripts enforce shared expectations without hardcoding repo-specific workflows
- when local docs are explicit, the org layer defers
- when local docs are silent, the org layer can guide

## Design Principles

### Composition over replacement

This repo defines shared framing, review discipline, and enforcement. It does not try to own every repo’s runtime, branch policy, deployment flow, or implementation conventions.

### Evidence over assumption

The tooling should prefer observed repo behavior and documented contracts over memory or generic assumptions.

### Clear role boundaries

Planning, implementation, standards review, and acceptance review should remain distinct workloads.

### Small enforceable contracts

Shared rules should be stated in a way that can be reviewed, checked, and gradually automated.

### Minimal mandatory dependency surface

Org-level tooling must avoid unnecessary dependency on repo-specific platforms, design tools, or environment-specific integrations. In particular, this repo does not require Stitch or any Stitch MCP dependency.

## Organization Pillars

The following pillars are mandatory across the organization and should be enforced by skills, scripts, and documentation in this repo.

### 1. Small PRs

Changes should be narrow in scope, reviewable, and decomposed when they mix unrelated concerns.

Expected enforcement:
- warn on broad or mixed-scope changes
- encourage decomposition by concern
- make exceptions explicit

### 2. Single Responsibility Principle

A unit of change should have one clear reason to change.

Expected enforcement:
- flag changes that mix unrelated behavior, refactor, infra, and documentation without justification
- encourage ownership boundaries in code and in PR scope

### 3. Unit Tests

Behavior changes should include unit test coverage or an explicit reason why unit tests are not the right layer.

Expected enforcement:
- require test impact to be addressed
- require exceptions to be named explicitly

### 4. Observability

Production-impacting work should state how success and failure will be detected.

Expected enforcement:
- require observability impact to be discussed
- require gaps to be named when observability is deferred

## Change Classification

Every meaningful task should be classified at the start as one of:
- `troubleshooting`
- `feature`
- `chore`
- `fix`
- `documentation`

Classification is required because expected trade-offs, validation depth, and deliverables differ by change type.

## Required Thinking Contract

When a user asks for a code, configuration, or workflow change, the org tooling should require explicit treatment of:
- end state
- prerequisites
- deploy prerequisites when relevant
- trade-offs
- constraints
- loose ends

This is a hard requirement, not a stylistic preference.

## Required Review Contract

Before commit or PR handoff, the tooling should push for review readiness.

Minimum expectations:
- the change type is explicit
- the end state is explicit
- test impact is explicit
- observability impact is explicit
- prerequisites and deploy prerequisites are explicit when relevant
- trade-offs and unresolved items are explicit

Whether a repo requires formal code review before every commit remains a repo-local policy, but this repository should support that gate.

## Skill Model

This repository should provide a small set of reusable organization-level skills.

### Observer

The observer is the primary org-level orchestration skill.

Responsibilities:
- classify the work
- require the thinking contract
- enforce the four pillars
- surface prerequisites and deploy prerequisites
- identify loose ends and trade-offs
- guide handoff to the correct specialist workflow

Non-responsibilities:
- owning repo-local implementation details
- overriding repo-local instructions
- forcing a single repo workflow on every codebase

### Planner

The planner handles:
- solution design
- sequencing
- scope framing
- trade-off analysis

The planner should operate at decision level, not exact wiring level.

### Standards Review

The standards review skill checks local work against:
- repo-local instructions
- local standards docs
- deployment or runtime docs when relevant
- org-wide standards from this repo where applicable

It should distinguish:
- standards violations
- documentation gaps

### Standards Discovery

The standards discovery skill documents observed repo behavior in a concise, human-friendly form.

It should:
- prefer observed behavior over aspiration
- mark inference explicitly
- avoid inventing standards where evidence is weak

### Acceptance Review

Acceptance review should evaluate implemented work as a user-facing experience where applicable.

It may capture:
- issues
- friction points
- suggestions

But it should avoid repo-specific tool lock-in and should not depend on a particular design MCP stack.

## Script Model

This repository should provide deterministic helpers that support the pillars and the required thinking contract.

Initial script targets:
- `check-pr-size`
- `check-unit-test-expectation`
- `check-observability-expectation`
- `check-change-brief`

Script expectations:
- repo-agnostic by default
- configurable where needed
- warning-first adoption path
- no hard dependency on one product repo’s commands or structure

## Documentation Model

This repository’s documentation should define:
- org-wide working contracts
- skill responsibilities
- enforcement expectations
- exception handling
- adoption guidance

It should not become a copy of any one application repo’s local standards.

## Explicit Non-Goals

This repo does not define:
- app-specific UX rules
- repo-specific branch strategies
- repo-specific deployment commands
- product route contracts
- cluster, environment, or secret naming for product repos
- dependency on Stitch, Stitch MCP, or other repo-specific design tooling

## Initial Repository Structure

- `docs/`
  - specifications and operating contracts
- `skills/`
  - org-level reusable skills
- `scripts/`
  - deterministic enforcement helpers

## Near-Term Deliverables

The first practical outputs of this repo should be:
- observer skill contract
- planner skill contract
- standards review contract
- standards discovery contract
- change brief template
- PR size check
- unit test expectation check
- observability expectation check

## Success Criteria

This repository is successful when:
- coding agents surface stronger trade-off analysis by default
- repo-local standards remain intact
- review quality improves without forcing one workflow on every repo
- the four organization pillars become visible and enforceable
- specialist skills can be layered on top without losing org-level discipline
