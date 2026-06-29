# API Outage Runbook

Owner: platform-api. Backup owner / secondary contact: platform-lead. Last tested: 2026-06-01.

## Severity and customer impact

SEV1 when more than 20% of requests fail for 5 minutes. Customers cannot create orders and support should prepare a status page update.

## Symptoms and alerts

PagerDuty alert `api-error-rate-high` fires when error rate exceeds 5%. Symptoms include elevated latency, HTTP 500 responses, and failing checkout calls.

## Dashboards and metrics

Links: https://dash.example.com/api, https://logs.example.com/api. Check SLO burn, p95 latency, error rate, queue depth, and database connections.

## Initial triage

Within 10 minutes, assign an incident commander. Run `kubectl get pods -n production`, check deploy history, and compare error rate with recent releases.

## Required access and safety warnings

Requires production read access and deploy rollback role. Do not run destructive SQL. Never restart every pod at once.

## Mitigation and rollback

Disable the `checkout.new-flow` feature flag or roll back the deployment with `kubectl rollout undo deployment/api -n production`. If database errors are present, take a snapshot before changes.

## Escalation

If not mitigated within 15 minutes, page database on-call and engineering manager. Escalate customer communication to support lead.

## Verification

Verify health by checking 2xx rate, p95 latency under 300ms, and successful synthetic checkout. Confirm status page update if customer impact occurred.

## Customer communication

Post status page update after SEV1 confirmation and every 30 minutes until resolved. Support gets the incident channel link.

## Post-incident follow-up

Create a postmortem within 48 hours. Track action items and update this runbook if steps were missing.
