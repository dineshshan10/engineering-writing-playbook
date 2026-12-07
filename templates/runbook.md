# Runbook
## Copyable template
- Alert / owner / severity criteria / last verified:
- Symptom and impact:
- First safe checks (exact tested commands or links, expected results):
- Diagnostic branches:
- Mitigation (prerequisites, permissions, risk, stop condition):
- Escalation role and channel:
- Recovery verification:
- Follow-up:

## Example (fictional; procedures must be adapted and tested)
Alert: orders_v2 publication overdue. Owner: data platform on-call. Last verified: not yet drilled.
Check orchestrator run status, source watermark and last published snapshot in approved monitoring tools. Expected: latest eligible snapshot published by agreed deadline. If source delayed, notify source owner; retain last valid snapshot and mark stale. If validation fails, do not bypass checks; inspect quarantined records and page dataset owner. Retry only after confirming idempotency, no concurrent run and authorization. If necessary, follow approved consumer rollback procedure, preserving evidence. Escalate immediately for incorrect published values. Recovery requires watermark catch-up, exact source reconciliation, valid keys and consumer confirmation. Record timeline and update runbook after drill. No executable commands are supplied for this fictional system.
