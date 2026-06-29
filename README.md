# incident-runbook-doctor

A zero-dependency CLI that audits incident runbooks for ownership, severity, symptoms, dashboards, rollback steps, escalation, customer comms, verification, and last-tested evidence.

```bash
npx incident-runbook-doctor docs/runbooks/api-outage.md --profile strict
npx incident-runbook-doctor runbook.md --format markdown
```

## Why people use it

A runbook is only useful if an on-call engineer can follow it under pressure. Thin docs, missing owners, no rollback steps, stale review dates, no dashboards, or no escalation path turn incidents into guesswork. This tool gives teams a quick CI-friendly quality gate for operational readiness.

## Checks

- Runbook has a clear title and enough context.
- Owner/team is documented.
- Severity and customer impact are described.
- Symptoms, alerts, and detection signals exist.
- Dashboards, metrics, logs, or SLOs are linked.
- Initial triage steps are present.
- Mitigation and rollback steps are present.
- Escalation/on-call path is documented.
- Verification/success criteria are documented.
- Post-incident follow-up is included.
- Customer/status-page communication guidance is present.
- Safety warnings / things not to do are included.
- Required access/permissions are documented.
- Concrete commands or console paths are present.
- Data-related runbooks mention backup/restore/snapshot concerns.
- TODO/TBD/FIXME placeholders are rejected.
- Strict mode requires Last tested/Last reviewed date.
- Strict mode checks stale review dates, timeboxed escalation, backup owner, and useful links.

## CLI

```text
incident-runbook-doctor <runbook.md> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx incident-runbook-doctor docs/runbooks/api-outage.md --profile strict --fail-on-warning
```

## Good fit for

- SRE/on-call runbooks
- incident response docs
- production service templates
- platform engineering repos
- pull request checks for operational docs
