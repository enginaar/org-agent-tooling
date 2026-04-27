---
name: discover-standards
description: Use when documenting existing repo standards, access patterns, extension points, or onboarding guidance for a specific area. Inspect implemented code and canonical docs, then create or update one human-friendly standards doc in the owning location without inventing policy from weak evidence.
---

# Discover Standards

## Use This Skill When

- The user asks to document repo standards, conventions, extension points, or access patterns.
- The user wants a human-friendly explanation of how an area works and where to start.
- Repo knowledge is spread across code, `AGENTS.md`, standards docs, specs, or workflow docs and needs one readable owner.

## Not For

- Inventing new standards from scratch without code or doc evidence.
- Changing implementation policy unless the user explicitly asks to adopt a new rule.
- Producing fragmented machine-first output when one readable standards doc would do.

## Output Contract

- Write or update one owned markdown doc per pass.
- Prefer the most local owning location for area-specific guidance.
- Use a shared docs location only when the guidance is genuinely cross-cutting.
- Reuse an existing canonical standards doc when one already owns the topic.
- Structure the output using Diataxis.
- Keep the output concise, human-friendly, and evidence-backed.

## Diataxis Requirement

When documenting standards, organize the material by user need:

- `Tutorial`: guided onboarding for a newcomer completing a representative task
- `How-To`: task-oriented instructions for common goals and workflows
- `Reference`: rules, contracts, entry points, constraints, and canonical facts
- `Explanation`: rationale, trade-offs, architecture, and why the area works this way

Do not force all four sections to be equally large. Emphasize the categories supported by the evidence and the area being documented, but keep the Diataxis separation explicit.

## Workflow

1. Determine scope and owner.
   - If the user names an area, use it.
   - If not, infer the single best-fit area from the request.
   - If one repo area clearly owns the behavior, document it there.
   - If the behavior is genuinely shared, use a shared docs location.
   - Ask a question only when ownership or scope is genuinely ambiguous.
2. Build context from evidence.
   - Read the target area's `AGENTS.md` if present.
   - Read relevant canonical docs, standards docs, deployment docs, or workflow notes.
   - Read representative implementation files for the area.
3. Extract only what is worth documenting.
   - entry points and access patterns
   - repeated implementation standards
   - extension points
   - exceptions or transitional cases
   - validation expectations
4. Draft or update one owned standards doc.
   - Document observed behavior first.
   - Mark inferences explicitly.
   - Organize content into the appropriate Diataxis categories.
   - Keep sections short and scannable.
5. Ask follow-up questions only when ambiguity materially changes:
   - what the standard is
   - whether the pattern is canonical or transitional
   - which file should own the documentation
6. Keep the doc useful for both humans and agents.
   - Link to canonical code or docs as evidence when it materially helps.
   - Avoid noisy appendices unless ambiguity is high enough that explicit sourcing is necessary.

## Writing Rules

- Lead with what the repo does, not abstract philosophy.
- Explain access patterns, not just naming rules.
- Treat the codebase and canonical docs as the source of truth.
- If a pattern looks inconsistent, document it as an exception or ambiguity instead of forcing a false standard.
- Label conclusions as `observed`, `inferred`, or `unknown` when that distinction matters.
- Keep instructional steps in `Tutorial` or `How-To`, facts and contracts in `Reference`, and rationale in `Explanation`.
- Do not ask "why" questions unless the answer materially changes the resulting doc.

## Boundaries

- Do not convert weak signals into hard standards.
- Do not rewrite repo behavior into an org-preferred form.
- Do not claim certainty where only partial evidence exists.
- Do not create multiple tiny docs unless one file is clearly too broad to stay readable.

## Minimum Document Shape

- `Scope`
- `Tutorial` or `Start Here`
- `How-To`
- `Reference`
- `Explanation`
- `Exceptions And Ambiguities`
- `Validation Expectations`
- `Primary References` or `Evidence` when sourcing materially helps

## Reporting

- State the area documented.
- State the chosen doc location and why it owns the content.
- State which files and docs were used as evidence.
- State whether the output reflects observed behavior only or includes clarified ambiguity from user input.

## Exit Criteria

- One owned standards doc exists or was updated.
- The doc explains how to enter and extend the area safely.
- User questions were only asked when ambiguity materially affected correctness or doc ownership.
- The resulting markdown is readable and points back to canonical evidence without unnecessary sprawl.
