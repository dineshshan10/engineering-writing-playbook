# Design document

Use this when a change needs enough technical reasoning that reviewers can evaluate it before implementation. Scale the depth to the risk.

Copy the headings and replace the placeholders with project-specific information. Keep only sections relevant to the reader.

## Header

[Title] · [Author] · [Status] · [Reviewers] · [Approval owner] · [Review date]

Identify who owns the design and who needs to review it. Avoid implying approval while required reviews remain open.

## Summary

[Proposed design and requested feedback]

Explain what will change, why, and what feedback is needed in a few sentences. Do not repeat the entire document.

## Context and problem

[Current system, problem, evidence, related decisions]

Describe the relevant current behavior and constraints. Link existing documentation rather than reproducing unrelated history.

## Goals and non-goals

[Success criteria and explicit exclusions]

State measurable outcomes where possible. Non-goals should clarify plausible scope boundaries, not obvious statements such as avoiding bugs.

## Proposed design

[Architecture, components, interfaces, responsibilities]

Walk through the important flow and explain why the boundaries exist. Use a diagram when it reduces ambiguity; avoid diagrams that merely decorate the document.

## Data and contracts

[Schema, grain, keys, interfaces, invariants]

Specify what producers and consumers can rely on, including compatibility and ownership. Include only contracts affected by the design.

## Failure modes and operations

[Errors, retries, recovery, monitoring]

Explain what happens under partial failure, duplicate requests or other relevant edge cases. Avoid promises of reliability without a mechanism.

## Security, privacy and cost

[Controls, risks, estimates and assumptions]

Identify applicable requirements and how they are satisfied. Distinguish estimates from measurements; do not invent benchmarks.

## Alternatives and trade-offs

[Option, benefit, drawback, reason not selected]

Discuss credible alternatives, including retaining the current approach when relevant. Explain what the selected design sacrifices.

## Testing and acceptance

[Test, expected result, validation source]

Describe how correctness will be demonstrated, including negative cases and meaningful comparison baselines. Avoid vague claims that testing will be comprehensive.

## Rollout and rollback

[Stages, gates, rollback triggers and verification]

Explain how the change reaches production safely and how recovery works. Address irreversible changes explicitly rather than assuming a rollback is possible.

## Open questions and approval

[Question, owner, due date; decision and rationale]

Keep unresolved issues visible. Record actual approval and any conditions only after the decision is made.
