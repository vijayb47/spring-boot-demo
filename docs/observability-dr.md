# Observability, SLOs, Rollback, and Disaster Recovery

This document describes how to monitor applications across environments and how to respond when things go wrong.

## Telemetry Stack
- Metrics: Prometheus/OTel Collector -> long-term store (Mimir/Cortex/Cloud)
- Traces: OpenTelemetry -> Tempo/Jaeger/Cloud Trace
- Logs: Loki/ELK/Cloud Logging with structured JSON
- Dashboards: Grafana; SLO dashboards per service

## SLOs and Error Budgets
- Define SLOs for availability and latency (e.g., 99.9% availability, p95 < 300ms)
- Track error budgets; block Prod promotions if budget exhausted

## Alerting
- Multi-signal alerts (SLO burn, saturation, errors)
- Paging only on urgent signals; route to on-call

## Rollback
- Canary rollback is automatic when KPIs breach thresholds
- Full rollback via revert of manifests digest
- Database rollbacks planned with safe migrations and backups

## Disaster Recovery
- Backups: automated daily with retention and encryption
- Restore drills: quarterly restores validated in Test
- Multi-region strategy: active-active or active-standby in Prod
- Failover runbooks and traffic switch procedures tested

## Post-Incident Reviews
- Blameless retrospectives
- Action items tracked to closure; tests and monitors added to prevent regressions

