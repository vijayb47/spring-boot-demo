# GitOps Repo Structure and Config Management

This document prescribes the Git repository layout and configuration management conventions to support multi-cluster promotion.

## Repositories
- app-source repo: application code and CI configuration
- app-manifests repo: Kubernetes manifests, Kustomize/Helm, environment overlays
- platform-infra repo (optional): cluster bootstrap, add-ons, policies

## Manifests Repository Layout (Kustomize)
```
app-manifests/
  bases/
    app/
      deployment.yaml
      service.yaml
      kustomization.yaml
  overlays/
    sandbox/
      kustomization.yaml
      patch-replicas.yaml
      patch-resources.yaml
    test/
      kustomization.yaml
      patch-hpa.yaml
      patch-network.yaml
    prod/
      clusters/
        prod-a/
          kustomization.yaml
          patch-canary.yaml
        prod-b/
          kustomization.yaml
          patch-canary.yaml
      kustomization.yaml
```

### Image Tagging and Digests
- CI updates `images` or a `.env` file used by Kustomize to pin immutable digests
- Example `kustomization.yaml` snippet:
```yaml
images:
  - name: ghcr.io/acme/app
    newName: ghcr.io/acme/app
    digest: sha256:deadbeef...
```

## Helm Variant
If using Helm:
- Values files per environment and cluster
- Separate charts for app and shared components when appropriate

```
charts/app/
  Chart.yaml
  templates/
  values.yaml
values/
  sandbox.yaml
  test.yaml
  prod-a.yaml
  prod-b.yaml
```

## GitOps Application Definitions
Use an App-of-Apps pattern to register per-environment applications.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-sandbox
spec:
  destination:
    namespace: app
    server: https://kubernetes.default.svc
  source:
    repoURL: https://github.com/acme/app-manifests
    path: overlays/sandbox
    targetRevision: main
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## Configuration Layers
- Base: shared defaults
- Environment overlays: sandbox, test, prod
- Cluster overlays: per prod cluster for regional or capacity differences
- Secrets and runtime vars: External Secrets referencing secret stores

## Policy and Drift
- Policy CRDs (e.g., Kyverno) included via platform repo
- Git is the source of truth; drift is auto-corrected by reconciliation

