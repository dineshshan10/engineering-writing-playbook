# Engineering Writing in the AI Era

*A practical guide to writing documents that help engineers think, decide, build and operate.*

One thing I appreciated about working at Meta was its writing culture. Writing is an important way for engineers to communicate their thinking and invite feedback before committing to a direction.

That matters even more today. AI can produce a ten-page design document in minutes. But the people reviewing it still need to understand the problem, evaluate the evidence and challenge the proposed solution.

The cost of producing a document has fallen. The responsibility of making a sound decision has not.

## Start with the reader, not the template

A document is useful when its reader can do something after reading it that they could not do before.

Before writing, answer five questions:

1. **Audience:** Who needs this information?
2. **Purpose:** What should this document accomplish?
3. **Context:** What does the reader need to understand?
4. **Reasoning:** What evidence, assumptions and trade-offs matter?
5. **Outcome:** What decision, action or understanding should follow?

For a decision document, put the recommendation and requested decision first. For a runbook, put the symptom and first safe action first. For a README, explain what the system does and how to get started.

A template should support the purpose, not dictate the length.

## Choose the document that fits the job

| Document | Question it answers | Expected outcome |
| --- | --- | --- |
| [Problem brief](templates/problem-brief.md) | What problem deserves attention? | Shared understanding |
| [Proposal](templates/proposal.md) | Why invest in this work? | Prioritization decision |
| [RFC](templates/rfc.md) | Which direction should we choose? | Reviewed decision |
| [Design document](templates/design-doc.md) | How should we build it safely? | Implementable design |
| [ADR](templates/decision-record.md) | Why did we make this choice? | Durable decision history |
| [Execution plan](templates/execution-plan.md) | How will we deliver it? | Owned milestones |
| [Status update](templates/status-update.md) | Where do we stand? | Shared status and unblocked work |
| [Runbook](templates/runbook.md) | How do we diagnose and recover? | Safe operational action |
| [Incident review](templates/incident-review.md) | What happened and what must change? | Learning and owned actions |
| [Engineering README](templates/readme.md) | How do I use this system? | Independent onboarding |
| [Data contract](templates/data-contract.md) | What can consumers rely on? | Testable agreement |

These are purposes, not mandatory handoffs. An RFC can include design details; a design document can itself be the decision vehicle. Small changes may need only a pull request. Record significant decisions in an ADR when future engineers will need the rationale.

## A practical example: changing a shared orders dataset

All examples in this repository are fictional, including names, numbers, dates and systems.

Imagine an order-level dataset used by finance and analytics. Finance uses the original order total while analytics calculates delivered line-item revenue. Cancellations create differences between the reports. In a fictional sample, the discrepancy is 3%.

A polished but weak proposal might say:

> We should modernize our data architecture to improve consistency and enable scalable analytics.

What is being changed? Who is affected? What makes it successful?

A more useful opening would be:

> Recommend publishing a versioned order-line dataset, with an order-level compatibility view. Keep the existing interface until consumers migrate. Validate delivered revenue against the authoritative order-line source before cutover.

This gives reviewers a decision to challenge. The recommendation is specific, but the trade-offs still need examination.

### Capture the reasoning

An RFC compares keeping order grain and correcting totals, introducing a versioned line-grain dataset, and deferring the change. Each option has benefits and costs. An accepted ADR records the selected direction and why it was chosen.

The design document establishes the composite key, handling of cancellations and late corrections, migration, access controls, testing and rollback. The execution plan identifies owners and dependencies. A data contract describes what consumers can rely on. A runbook explains what to do when publication fails.

The same problem produces different documents because each reader has a different job.

## Make reasoning visible

The most useful design documents explain not only what will be built but why alternatives were rejected.

**State the recommendation early.** Readers should not have to reach page seventeen to discover the decision being requested.

**Separate goals from non-goals.** For the example above, correcting delivered revenue is a goal. Redesigning the checkout service is not.

**Distinguish evidence from assumptions.** A measured discrepancy, an estimated migration cost and a proposed latency target are different kinds of information. Label them accordingly.

**Discuss realistic alternatives.** Include the current approach or deferral when meaningful. Do not manufacture weak alternatives just to make a preferred option look better.

**Describe failure and recovery.** What if a backfill is incomplete? What if a consumer still depends on the previous schema? What would trigger rollback? Design these paths before deployment.

**Define success.** For example, require unique composite keys, no missing expected source keys, exact reconciliation of eligible delivered revenue in integer cents for a common snapshot, and explicit consumer sign-off before switching traffic.

## Run the review, not just the document

Match the process to the risk. A reversible query optimization may need a pull request and a benchmark. A change to shared data semantics deserves input from affected consumers.

For consequential decisions, name the decision owner, relevant reviewers, requested decision and target date. Circulate a draft early enough for feedback to change the outcome.

Separate blocking concerns, suggestions and questions. A blocking concern should explain the risk and what would resolve it. Required reviewers must respond; silence is not approval. Record the decision, unresolved dissent and conditions for revisiting it.

After implementation, update living documentation to reflect the system that actually shipped. Preserve historical decision rationale and link superseding decisions rather than silently rewriting history.

## AI changes the reader as well as the writer

A design document may now become an input to a coding agent. Ambiguity about keys, permissions, error handling or acceptance criteria can become an implementation assumption.

Use AI to:

- Organize notes and improve readability.
- Identify unsupported claims and missing alternatives.
- Generate edge cases and propose testable acceptance criteria.
- Challenge a design from the perspective of consumers and operators.

Keep responsibility for facts, decisions, constraints and approval with the people accountable for the system. Use approved tools for confidential material. Never let generated text invent benchmarks, review approvals or incident histories.

For agent-facing specifications, include explicit inputs and outputs, constraints, examples, testable acceptance criteria and stop conditions. Ask the agent to surface consequential ambiguity rather than make silent decisions.

See the [AI writing guide](ai-writing-guide.md) and [review checklist](review-checklist.md).

## Make it a culture, not a process

A template cannot create a writing culture by itself. Teams need to read drafts, challenge assumptions respectfully, make decisions and maintain what they publish.

Start small. Choose a document that the team already writes, improve one example, and use it as a reference in the next review. Remove sections that do not serve the reader; mark important omitted concerns as not applicable when useful.

The goal is not to produce more documentation. It is to reduce ambiguity, make reasoning available to others and leave behind knowledge that survives the people who wrote it.

AI can help with the writing. We still need to own the thinking.

## Further reading

- [Design Docs at Google — Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Documenting Architecture Decisions — Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [Postmortem Culture — Google SRE](https://sre.google/sre-book/postmortem-culture/)

The templates are original, adaptable guidance, not official templates from Meta, Google or any other employer.
