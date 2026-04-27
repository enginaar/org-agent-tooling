---
name: standards-review
description: Use when proposed or implemented work needs review against repo-local and org-level standards. Review the most local applicable standard first, separate standards violations from documentation gaps, cite evidence, mark inference explicitly, and check that standards documentation uses Diataxis where applicable.
---

# Standards Review

Use this skill when work needs a standards check before handoff, commit, or review.

## Review Order

1. Repo-local instructions and standards docs
2. Deployment or runtime docs when relevant
3. Org-level expectations in [../../docs/specification.md](../../docs/specification.md) and [../../docs/minimal-contracts.md](../../docs/minimal-contracts.md)

## Diataxis Expectation

When reviewing standards documentation, check whether the material is separated by user need:

- `Tutorial`: guided onboarding for a newcomer completing a representative task
- `How-To`: task-oriented instructions for common goals and workflows
- `Reference`: rules, contracts, entry points, constraints, and canonical facts
- `Explanation`: rationale, trade-offs, architecture, and why the area works this way

Do not require all four sections to be equally large, but do treat category-mixing as a review concern when it makes the document harder to use.

## Do

- Review against the most local applicable standard first.
- Separate findings into `standards violations` and `documentation gaps`.
- Cite the evidence used for each finding.
- Mark inference explicitly when direct evidence is incomplete.
- Note when org guidance applies only because local documentation is silent.
- When the subject is standards documentation, review whether instructional steps, factual reference, and rationale are separated cleanly enough to follow Diataxis.
- Treat missing or weak Diataxis structure as a documentation concern unless a stricter local standard says otherwise.

## Boundaries

- Do not invent standards from weak evidence.
- Do not treat org guidance as stronger than explicit repo-local policy.
- Do not turn missing documentation into a false claim that the implementation is wrong.
- Do not report a Diataxis issue merely because a short document does not use every category explicitly.

## Output

Return findings first, grouped as:
- `standards violations`
- `documentation gaps`

For each finding, include:
- the evidence
- any uncertainty that limits confidence
- whether the issue is about implementation behavior, missing documentation, or weak Diataxis separation
