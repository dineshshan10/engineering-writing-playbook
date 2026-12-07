# Incident review
## Copyable template
- Status / owner / incident window (UTC):
- Summary / quantified impact:
- Timeline with evidence:
- Contributing factors:
- Detection and resolution:
- What helped / what slowed recovery:
- Action items (owner, due, measurable completion):
- Review and follow-up:

## Example (fictional)
Jan 4, 08:00–09:30 UTC; owner: platform lead. A trial consumer saw stale orders_v2 data for 90 minutes. Source corrections arrived after a checkpoint, but the test ingestion logic skipped them. At 08:10 monitoring flagged watermark lag; at 08:30 operator paused publication; at 09:30 replay and source reconciliation completed. Evidence would be run logs and validation outputs in a real incident.
Contributing factors: checkpoint advanced before durable application; retry test omitted late corrections. Recovery benefited from retained source changes. Actions: data engineer adds atomic checkpoint/replay test by Jan 8; operations adds lag drill by Jan 10; platform lead verifies both before broader rollout. Focus on system controls, not individual blame.
