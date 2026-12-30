# SRE Reliability Lab

A local reliability engineering lab for deploying, observing, deliberately breaking and recovering a service.

[Runbook](docs/RUNBOOK.md) · [Postmortem](docs/POSTMORTEM.md) · [Engineering reference](ENGINEERING_REFERENCE.md)

## What it demonstrates

- Local Kubernetes deployments, Helm and Terraform.
- Prometheus metrics, Grafana dashboards and alert-driven troubleshooting.
- Control failure, recover the service, then verify the recovery.

<a name="results"></a>

## Engineering evidence

The documented exercise followed **inactive → pending → firing → resolved** alert behavior. Controlled HTTP 500 responses triggered the alert; after recovery and the lookback window cleared, the alert returned to inactive. Adoption of the existing namespace into Terraform state was followed by a no-change plan.

**Stack:** FastAPI · Kubernetes (kind) · Helm · Terraform · Prometheus · Grafana · GitHub Actions.

## Run locally

Requires Docker, kind, kubectl, Helm, Terraform and Git. Use the [complete setup and recovery procedure](ENGINEERING_REFERENCE.md#quick-start).

## Scope

Local practice lab, not managed cloud or production SRE experience. The 99% SLO is a narrow lab objective, not measured production uptime. No production availability, throughput or capacity claims. Existing repository license terms remain unchanged.
