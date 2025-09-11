# Operational Promotion Runbook

Step-by-step guides for promoting an application from Sandbox to Test and Prod, including rollback.

## Prerequisites
- CI pipeline is green for the target commit/tag
- Sandbox deployment is healthy; smoke/e2e tests passed
- Error budget available; change window open (for Prod)
- On-call acked; blast radius understood

## Promote Sandbox -> Test
1. Open a PR in `app-manifests` updating `overlays/test` image digest
2. Ensure policy checks pass (OPA/Conftest)
3. Merge PR; GitOps syncs Test
4. Verify:
   - App health green in Test
   - Integration/contract tests pass
   - Performance within thresholds

## Promote Test -> Prod
1. Open a PR updating `overlays/prod` digests (per cluster if needed)
2. Obtain required approvals (CODEOWNERS/change mgmt)
3. Merge PR
4. Observe canary rollout:
   - Start 5–10% traffic for 15–30 minutes
   - Check SLOs, error rate, saturation
   - Increase progressively to 25% → 50% → 100%
5. If any KPI breaches, trigger rollback (see below)

## Rollback Procedure
1. For mesh-controlled canary/blue-green: shift traffic back to stable
2. Revert the last manifests PR to previous digest
3. Confirm GitOps sync completes
4. File an incident, capture context, start PIR template

## Validations Checklist
- Image provenance verified (signatures)
- Secrets present and rotated as needed
- Config flags and migrations are compatible
- Dashboards and alerts in place
- Run synthetic checks

## DR / Failover Drill
1. Simulate region outage in a controlled window
2. Validate traffic failover with GSLB
3. Validate data consistency and recovery point
4. Document results and remediate gaps

