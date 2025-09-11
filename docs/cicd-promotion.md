# CI/CD and Promotion Workflow

This guide defines how code changes move from commit to running in Sandbox, Test, and Prod cluster groups using CI pipelines and GitOps-based CD.

## CI Pipeline Stages
1. Source and Dependency Fetch
2. Build and Unit Tests
3. Static Analysis and Security Scans
4. Build Container Image
5. SBOM Generation and Vulnerability Scan
6. Sign Artifacts (Cosign) and Create Attestations
7. Push to OCI Registry
8. Update Manifests (Sandbox overlay) via PR

```mermaid
flowchart LR
  A[Commit/Tag] --> B[Build + Unit Tests]
  B --> C[SAST/Lint]
  C --> D[Container Build]
  D --> E[SBOM + Scan]
  E --> F[Sign + Attest]
  F --> G[Push Image]
  G --> H[Open PR to Manifests: Sandbox]
```

## GitOps CD
- Argo CD or Flux watches the manifests repo and reconciles cluster state
- PR merge to `overlays/sandbox` triggers Sandbox rollout automatically
- Health checks and app-level e2e tests run post-deploy via hooks

## Promotion Strategy
- Promotion is commit-driven: merge a PR that updates the image tag in the next environment overlay
- Sandbox -> Test: automated upon health + e2e green and policy compliance
- Test -> Prod: requires human approval and change record, plus pre-prod checks

### Branching and Tags
- Trunk-based development (e.g., `main`) with short-lived feature branches
- Release tags (e.g., `v1.2.3`) for immutable releases
- Image tags set from Git SHA or release tag; overlays pin explicit immutable digests

## Policy Gates
- Image signature verification in admission
- Policy as code checks (Conftest/OPA) in CI for k8s manifests
- Vulnerability thresholds and license allowlists
- Error budget status check before Prod promotions

## Required Signals to Promote
- Sandbox: app healthy, smoke/e2e passed, no high vulns
- Test: integration tests passed, performance within budget, contract tests green
- Prod: change approval, error budget available, on-call ACK, DR readiness, canary bake OK

## Example GitHub Actions Snippet
```yaml
name: ci
on:
  push:
    branches: [ main ]
  workflow_dispatch: {}

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm test -- --ci
      - run: |
          docker build -t ${{ vars.REGISTRY }}/${{ vars.IMAGE }}:${{ github.sha }} .
          docker push ${{ vars.REGISTRY }}/${{ vars.IMAGE }}:${{ github.sha }}
      - name: Sign image
        run: cosign sign --key env://COSIGN_PRIVATE_KEY ${{ vars.REGISTRY }}/${{ vars.IMAGE }}@$(skopeo inspect docker://${{ vars.REGISTRY }}/${{ vars.IMAGE }}:${{ github.sha }} | jq -r .Digest)
      - name: Open PR to manifests (Sandbox)
        uses: peter-evans/create-pull-request@v6
        with:
          token: ${{ secrets.GH_TOKEN }}
          branch: chore/bump-sbx-${{ github.sha }}
          title: "Bump Sandbox to ${{ github.sha }}"
          commit-message: "Update Sandbox overlay to ${{ github.sha }}"
```

## Approvals and Change Management
- Use CODEOWNERS to require approvals for Test/Prod overlays
- Integrate with change calendars and incident comms for Prod

## Rollback
- Revert PR in manifests repo to previous digest; GitOps will reconcile
- For canary/blue-green, shift traffic back immediately; then revert

