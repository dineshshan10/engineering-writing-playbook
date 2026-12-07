# Data contract

Use this to make the producer-consumer agreement explicit and enforceable. A schema alone is not a complete contract.

Copy the headings and replace the placeholders with project-specific information. Keep only sections relevant to the reader.

## Header

[Dataset] · [Version] · [Status] · [Producer] · [Consumers]

Name the accountable producer and intended consumers. Distinguish a proposed contract from an active commitment.

## Schema

[Field] · [Type] · [Nullability] · [Description]

Describe the actual interface and required fields. Avoid relying on names alone to convey meaning.

## Semantics

[Grain] · [Keys] · [Units] · [Timezone] · [Business definitions]

Specify what each record represents and how important values are interpreted. Address ambiguity around aggregation, timestamps and identity.

## Quality and enforcement

[Rule] · [Threshold] · [Enforcement point] · [Failure behavior]

Define testable guarantees and what happens when they fail. Do not promise guarantees that are not enforced.

## Freshness and completeness

[Cadence] · [Watermark] · [Expected coverage] · [Stale behavior]

Define when data is available and how consumers recognize incomplete or stale data. Distinguish event time from publication time.

## Security and access

[Classification] · [Permissions] · [Retention]

State applicable access and privacy requirements. Do not expose sensitive values in the contract.

## Change policy

[Compatibility rules] · [Versioning] · [Notice] · [Deprecation]

Explain how changes are assessed and coordinated with consumers. Do not assume every additive change is automatically compatible.

## Support

[Owner] · [Escalation path] · [Runbook link]

Make it clear who responds to violations and where recovery procedures live.
