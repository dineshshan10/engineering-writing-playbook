# Engineering Writing in the AI Era

Writing is part of engineering. It is how teams understand problems, discuss designs and make decisions.

AI has made writing easier. But are we getting better at communicating our thinking or just producing more documents?

## The problem

A few prompts can produce a detailed design document. Yet the reviewer may still struggle to understand the problem, the proposed solution or why it was chosen.

A document can be well written and still have very little substance. That is where AI slop becomes a problem.

**The quality of a document depends on the thinking behind it, not the number of pages.**

## Choose the right document

Not every engineering problem needs a design document. The type of document depends on what the team is trying to accomplish.

- [Problem brief](templates/problem-brief.md). Understand the problem and its impact.
- [Proposal](templates/proposal.md). Make the case for investing in an idea.
- [RFC](templates/rfc.md). Get feedback and agree on a direction.
- [Design document](templates/design-doc.md). Explain the implementation and technical trade-offs.
- [ADR](templates/decision-record.md). Record a significant decision and its rationale.
- [Execution plan](templates/execution-plan.md). Plan delivery, milestones and ownership.
- [Status update](templates/status-update.md). Communicate progress and blockers.
- [Runbook](templates/runbook.md). Diagnose and recover a system.
- [Incident review](templates/incident-review.md). Understand an incident and prevent recurrence.
- [README](templates/readme.md). Explain how to use a system.
- [Data contract](templates/data-contract.md). Define the agreement between data producers and consumers.

There is no need to write all of these for a single project. An RFC and a design document can be combined. A small change might only need a pull request.

## What matters

Before writing, establish the audience, purpose and expected outcome.

For a design document, I would focus on the following.

- **Problem and scope.** What are we solving? What is out of scope?
- **Reasoning.** Why this approach? What alternatives did we consider?
- **Trade-offs.** What are we gaining and what are we giving up?
- **Validation.** How do we know the design works?
- **Failure and recovery.** What can go wrong? How do we recover?

In data engineering, a change to table grain or metric definitions can affect multiple downstream systems. The design needs to account for consumer compatibility, historical data, validation and rollback.

The level of detail should depend on the complexity and impact of the change.

## Review and decide

Share the draft while there is still room to change the direction.

For consequential decisions, identify the reviewers, decision owner and expected decision date. Separate blocking concerns from suggestions.

Record the final decision and its rationale. When the implementation changes, update the relevant documentation.

## Writing with AI

I prefer to start with my own notes and use AI to improve them.

AI can organize the draft, challenge assumptions, suggest alternatives and identify missing edge cases. It should not invent evidence or make technical decisions on behalf of the author.

This becomes even more important when a design document is used as input to a coding agent.

An unclear contract, missing constraint or ambiguous acceptance criterion can become an implementation decision that nobody intended to make.

## Engineering Writing Playbook

I have put together 11 reusable engineering document templates based on established engineering practices.

The templates use conventional headings with short authoring instructions in Markdown comments. Open the source, copy the template and adapt it to the project.

The repository also includes an [AI writing guide](ai-writing-guide.md) and a [review checklist](review-checklist.md).

[Engineering Writing Playbook on GitHub](https://github.com/dineshshan10/engineering-writing-playbook)

These are independently developed templates, not official templates from any employer.

## Final thoughts

Good engineering writing makes the reasoning visible. Templates give us a starting point. AI helps us express it better.

We still need to own the thinking.

Thanks for reading!

## References

- [Design Docs at Google by Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Markdown Architectural Decision Records](https://github.com/adr/madr)
- [Rust RFC template](https://github.com/rust-lang/rfcs/blob/master/0000-template.md)
- [Postmortem Culture in the Google SRE book](https://sre.google/sre-book/postmortem-culture/)
