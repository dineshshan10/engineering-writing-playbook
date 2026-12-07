# RFC
## Copyable template
- Status / author / decision owner / reviewers / decision date:
- Recommendation and requested decision:
- Problem / evidence / why now:
- Goals / non-goals / constraints:
- Options and trade-offs:
- Risks / questions (owner, due date):
- Decision / rationale / dissent / revisit conditions:

## Example (fictional)
Status: accepted Dec 10. Author: data engineer; decider: platform lead; reviewers: finance, analytics, operations.
Recommendation: publish orders_v2 at line grain and a compatibility view at order grain. Keep v1 until migration is approved.
Problem: a 3% discrepancy in a sampled period caused by cancellation semantics.
Goal: consistent delivered revenue; non-goal: checkout changes.
Options: correct v1 totals (least migration, loses line-level detail); versioned v2 (more storage and migration, explicit line semantics); defer (no immediate cost, continued reconciliation).
Risk: unknown consumers; analytics lead to inventory by Dec 12.
Decision: accept v2 subject to design and consumer sign-off. Finance prefers fewer interfaces; revisit if maintaining compatibility becomes unsustainable.
