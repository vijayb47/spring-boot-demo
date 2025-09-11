# Deployment Strategies, Policies, and Safeguards

This guide lists supported deployment patterns and the safeguards used at each environment level.

## Strategies
- Rolling Update: default in Sandbox/Test for stateless services
- Canary: default for Prod with small initial traffic percentage
- Blue-Green: for high-risk changes or stateful upgrades
- A/B and Feature Flags: for application-level routing and experimentation

## Progressive Delivery with Service Mesh
```mermaid
flowchart LR
  A[Version N] -->|90%| GW[Gateway]
  B[Version N+1 Canary] -->|10%| GW
  GW --> Users
```

### Example (Istio VirtualService)
```yaml
spec:
  http:
    - route:
        - destination: { host: app, subset: vN }
          weight: 90
        - destination: { host: app, subset: vNplus1 }
          weight: 10
```

## Policies by Environment
- Sandbox: permissive PodSecurity, quota limits, faster syncs, no change approval
- Test: stricter policies, signature verification optional but recommended
- Prod: mandatory image signature verification, PodSecurity restricted, PSS enforced, network policies mandatory

## Safeguards
- Pre- and post-deploy health checks and SLO guardrails
- Automatic rollback on error-rate/latency regressions beyond thresholds
- Freeze windows and change calendars for Prod
- Multi-Region surge capacity for rollouts

## State and Data Migrations
- Use backward-compatible schema changes (expand-contract)
- Gate migrations with feature flags; run read-only shadow traffic in Test
- Backup and point-in-time recovery validated before Prod

