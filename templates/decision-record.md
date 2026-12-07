# Architecture decision record
## Copyable template
- ID / status / date / decision owners:
- Context and constraints:
- Decision:
- Alternatives:
- Consequences and assumptions:
- Revisit conditions / related records:

## Example (fictional)
ADR-001; accepted Dec 10 by platform lead.
Context: inconsistent revenue semantics and multiple order-grain consumers.
Decision: publish versioned line-grain orders_v2 and order-grain compatibility view; retain v1 during migration.
Alternatives: fix v1 totals alone; defer. Both avoid migration but do not satisfy the desired line-level interface.
Consequences: clearer semantics; extra storage and dual operation; consumers must migrate explicitly.
Revisit if compatibility upkeep exceeds agreed budget or consumer requirements change. Preserve this rationale; link a superseding ADR if direction changes.
