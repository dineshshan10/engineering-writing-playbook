# Design document
## Copyable template
- Status / author / reviewers / approval owner / target date:
- Summary and related decisions:
- Context / goals / non-goals:
- Architecture and interfaces:
- Data model / invariants / error states:
- Security / privacy / cost:
- Alternatives and trade-offs:
- Testing / acceptance criteria:
- Rollout / rollback / monitoring:
- Questions / owners / dates / approval:

## Example (fictional)
Draft; platform lead approves after finance and operations review. Build orders_v2 in staging from a consistent source snapshot and replay subsequent changes using source versions and durable checkpoints. Key: (order_id, line_id). Keep cancelled rows; delivered revenue sums qty × unit_price_cents only for delivered rows, in USD. Quarantine invalid keys and block publication on missing expected records. Deduplicate by key and source version; conflicting equal versions block publication. Restrict customer fields to authorized consumers.

Validate exact key coverage and revenue against source at the same watermark; test duplicate delivery, cancellation, late correction, retry and partial failure. Publish only after checks pass. Estimate compute after a representative pilot. Alternative: in-place backfill rejected because it exposes partial state. Run parallel, migrate consumers individually after sign-off, retain and refresh v1 through rollback window. Roll back a consumer to v1 if agreed invariants fail; disclose semantic differences, then investigate. No approval or benchmark is implied by this sample.
