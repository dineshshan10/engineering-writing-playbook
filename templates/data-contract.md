# Data contract
## Copyable template
- Dataset / version / status / producer / consumers:
- Schema (types, nullability, definitions):
- Grain / keys / units / timezone:
- Quality rules and enforcement:
- Freshness and completeness:
- Security / access:
- Compatibility / notification / deprecation:
- Support / runbook:

## Example (fictional)
orders_v2; version 2.0.0; draft; producer: data platform; consumers: finance and analytics.
| Field | Type | Nullable | Meaning |
| --- | --- | --- | --- |
| order_id | string | no | Order identifier |
| line_id | string | no | Line identifier within order |
| qty | integer | no | Nonnegative item quantity |
| unit_price_cents | integer | no | Nonnegative USD unit price |
| line_status | string | no | pending, delivered, cancelled |
| source_version | integer | no | Monotonic version per key |
Grain: one current row per (order_id, line_id). Revenue: sum qty × unit_price_cents for delivered rows only; this simplified example excludes tax, discounts and refunds. Enforce keys, allowed statuses and exact eligible-source reconciliation before publishing. Daily publication by 07:00 UTC for source changes through 00:00 UTC, with explicit watermark and stale indicator. Restrict access to approved consumers. Treat grain changes, removals, semantic changes and new enum values as potentially breaking; assess actual consumer compatibility and agree migration before rollout. Owner: data platform on-call; use the approved publication runbook.
