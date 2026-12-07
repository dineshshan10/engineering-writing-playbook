# Engineering Writing in the AI Era

I have come to appreciate the importance of a strong writing culture throughout my engineering career, across different organizations.

Writing brings clarity to a problem, makes technical reasoning visible and gives others an opportunity to challenge an idea before it becomes an implementation.

With AI, writing engineering documents has become considerably easier. But I wonder if we are getting better at communicating our thinking or simply getting faster at producing documents.

## The problem with AI-generated documents

AI can turn a few notes into a detailed design document. That is useful, but a polished document can still leave fundamental questions unanswered.

What problem are we solving? Why did we choose this approach? What alternatives did we consider? How do we know the design will work?

When these questions remain unanswered, more content creates more work for reviewers.

The problem is not AI-generated writing or the length of a document. It is content that adds volume without adding clarity.

**Writing is part of the thinking process, not just the output of it.**

## Choose the right document

Not every engineering problem needs a design document.

Sometimes the team is still trying to understand a problem. Sometimes the direction is clear, but the implementation needs review. Sometimes the decision has already been made and only the reasoning needs to be preserved.

These are different writing needs.

- [Problem brief](templates/problem-brief.md) helps establish the problem and its impact before proposing a solution.
- [Proposal](templates/proposal.md) makes the case for investing time and resources.
- [RFC](templates/rfc.md) invites feedback on a proposed direction and helps reach a decision.
- [Design document](templates/design-doc.md) explains how a system will be built and the technical trade-offs involved.
- [Architecture decision record](templates/decision-record.md) preserves a significant decision and its rationale.
- [Execution plan](templates/execution-plan.md) establishes milestones, ownership and dependencies.
- [Status update](templates/status-update.md) communicates progress, risks and decisions needed.
- [Runbook](templates/runbook.md) guides diagnosis, mitigation and recovery.
- [Incident review](templates/incident-review.md) explains what happened and what needs to change.
- [Engineering README](templates/readme.md) helps engineers understand and use a system.
- [Data contract](templates/data-contract.md) defines what producers and consumers agree to support.

These documents are not mandatory steps in a workflow. An RFC and a design document can be combined when appropriate. A small, reversible change may need nothing more than a pull request.

## What makes a document useful

I find it helpful to focus on a few principles when writing or reviewing engineering documents.

**Make the purpose clear.** A reviewer should understand what feedback or action is expected without reading the entire document.

**Define goals and non-goals.** Explicit scope boundaries keep discussions focused on the problem being solved.

**Explain the reasoning.** A design becomes more useful when it captures why an approach was selected, which alternatives were considered and what trade-offs were accepted.

**Separate facts from assumptions.** Measurements, estimates and proposed targets should be distinguishable. Missing information should remain an open question.

**Make correctness verifiable.** Define acceptance criteria and explain how the system will be tested. For data systems, this may involve grain, uniqueness, source reconciliation, freshness and compatibility with existing consumers.

**Consider failure and recovery.** Explain what happens when a dependency fails, a migration is interrupted or a rollout needs to be reversed.

The depth of these sections depends on the complexity and risk of the work. They are not a checklist that every document must satisfy.

## Writing and reviewing are connected

A document is useful only if the people affected by the work can engage with it.

For consequential decisions, establish who needs to review the proposal, who owns the decision and when a decision is needed. Circulate drafts while feedback can still influence the outcome.

Separate blocking concerns from suggestions. Record important decisions and their rationale. Update documentation when implementation changes the original design.

This is particularly important in data engineering, where a change to the grain of a shared table or the definition of a metric can affect consumers beyond the team making the change.

A technically sound implementation is not enough if the people relying on it do not understand what changed.

## How AI fits into the writing process

AI is useful throughout the document lifecycle.

It can organize notes into a coherent draft, challenge assumptions, identify missing alternatives and suggest edge cases. It can also help remove unnecessary content and make a document easier to review.

But the author remains responsible for the evidence, technical decisions and claims made in the document.

There is another dimension to this. Engineering documents increasingly serve as input to coding agents. An ambiguous interface or an unspecified failure condition can become an unintended implementation decision.

Clear contracts, constraints, acceptance criteria and boundaries matter to both human engineers and agents.

I would rather start with a few well-reasoned notes and use AI to improve them than start with a comprehensive generated document and try to recover the reasoning afterward.

## Engineering Writing Playbook

I put together a public collection of 11 engineering document templates based on established writing practices.

Each template contains conventional section headings and concise authoring guidance in Markdown comments. The guidance is visible in the source but hidden in the rendered document.

The templates can be copied directly and adapted to the needs of an actual project. There is no requirement to use every section or every document.

The repository also includes an [AI writing guide](ai-writing-guide.md) and an [engineering document review checklist](review-checklist.md).

[Explore the Engineering Writing Playbook on GitHub](https://github.com/dineshshan10/engineering-writing-playbook).

These are independently developed templates informed by publicly available engineering practices. They are not official templates from any employer.

## Final thoughts

A strong writing culture does not come from requiring more documents. It comes from making reasoning visible, encouraging meaningful review and preserving knowledge that others can build on.

Templates provide a useful starting point. AI can make the writing process easier. Neither replaces engineering judgment.

Thanks for reading!

## References

- [Design Docs at Google by Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Markdown Architectural Decision Records](https://github.com/adr/madr)
- [Rust RFC template](https://github.com/rust-lang/rfcs/blob/master/0000-template.md)
- [Postmortem Culture in the Google SRE book](https://sre.google/sre-book/postmortem-culture/)
