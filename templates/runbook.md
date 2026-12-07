# Runbook

Use this to guide operators through diagnosis and recovery. A runbook must reflect the actual environment and be validated before operational use.

Copy the headings and replace the placeholders with project-specific information. Keep only sections relevant to the reader.

## Header

[Alert name] · [Owner] · [Severity criteria] · [Last verified date]

Identify the alert or failure mode and accountable owner. Record when the procedure was last tested, not merely when it was edited.

## Symptoms and impact

[Observed signals] · [Affected systems]

Describe how to recognize the problem and assess impact. Distinguish symptoms from suspected causes.

## Initial checks

[Verified dashboard or command] · [Expected result]

Start with fast, safe diagnostic checks. Include actual tested commands and permissions; never invent commands or expose credentials.

## Diagnosis

[Observed signal] → [Next diagnostic step]

Explain how results narrow down likely causes. Avoid assuming the first error message is the root cause.

## Mitigation

[Prerequisites] · [Procedure] · [Risk] · [Stop condition]

Document tested actions and their effects. State when an operator must stop, seek approval or escalate instead of continuing.

## Escalation

[Contact role] · [Channel] · [Evidence to share]

Make it clear who to contact and when. Keep contact paths current.

## Recovery verification

[Observable recovery criteria]

Verify the service and affected outputs, not just that a command succeeded. Specify relevant thresholds and any follow-up monitoring.

## Follow-up

[Incident record] · [Evidence] · [Runbook changes]

Preserve evidence and improve the procedure after a drill or incident. Do not mark untested changes as verified.
