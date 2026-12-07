# Execution plan
## Copyable template
- Owner / target outcome / scope:
- Milestones (owner, date, dependency, acceptance):
- Risks and escalation:
- Launch and rollback gates:
- Communication / status cadence:

## Example (fictional)
Owner: platform lead. Target: migrate agreed consumers by Jan 15.
| Milestone | Owner | Due | Gate |
| --- | --- | --- | --- |
| Inventory consumers | Analytics | Dec 12 | Owners confirmed |
| Approve design | Platform | Dec 15 | Required reviewers approve |
| Pilot and backfill | Data engineering | Dec 22 | Source reconciliation passes |
| Parallel validation | Finance | Jan 8 | Consumers sign off |
| Migrate consumers | Platform | Jan 15 | Rollback route tested |
Escalate missed dependencies to platform lead; no cutover with failing gates. Keep v1 current until rollback window ends and deprecation is approved.
