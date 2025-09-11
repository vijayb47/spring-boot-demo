# Architecture: Multi-Cluster Deployment and Promotion

This document details the target architecture for deploying and promoting applications through Sandbox, Test, and Prod cluster groups using GitOps and progressive delivery.

## Objectives
- Separate concerns by environment and cluster group
- Enable rapid iteration in Sandbox with guardrails
- Assure integration quality in Test with production-like characteristics
- Deliver resilient, controlled, and compliant deployments in Prod

## Cluster Groups and Topology
```mermaid
flowchart TB
  subgraph Sandbox Group
    direction TB
    sbx1[Sbx-Cluster-1]:::k8s
    sbx2[Sbx-Cluster-2 (optional)]:::k8s
    sbx_gitops[Argo CD/Flux (in-cluster or mgmt)]:::gitops
  end

  subgraph Test Group
    direction TB
    tst1[Test-Cluster-1]:::k8s
    tst2[Test-Cluster-2 (perf)]:::k8s
    tst_gitops[Argo CD/Flux]:::gitops
  end

  subgraph Prod Group
    direction TB
    prd1[Prod-Cluster-1 (Zone A)]:::k8s
    prd2[Prod-Cluster-2 (Zone B)]:::k8s
    prd3[Prod-Cluster-3 (optional, DR/Geo)]:::k8s
    prd_gitops[Argo CD/Flux]:::gitops
  end

  mgmt[(Mgmt/Control Plane)]:::infra
  reg[(OCI Registry)]:::infra
  manif_repo[(Git: Manifests)]:::infra
  app_repo[(Git: App Source)]:::infra

  app_repo -->|CI Builds/Tests/Scans| reg
  app_repo -->|PR to manifests| manif_repo

  manif_repo <-->|Pull/SYNC| sbx_gitops
  manif_repo <-->|Pull/SYNC| tst_gitops
  manif_repo <-->|Pull/SYNC| prd_gitops

  classDef k8s fill:#f8fff8,stroke:#5cb85c,stroke-width:1px;
  classDef gitops fill:#eef,stroke:#88f,stroke-width:1px;
  classDef infra fill:#fff7e6,stroke:#f0ad4e,stroke-width:1px;
```

### Management Plane Options
- In-cluster GitOps controllers per cluster group
- Centralized management cluster that deploys Argo CD/Flux instances with App-of-Apps pattern
- Multi-tenant controllers per environment with SSO and RBAC scoping

## Network and Security Boundaries
- Private clusters for Test/Prod; Sandbox may be public but restricted
- Egress controls: allow-only to registry, Git, and observability endpoints
- Ingress via gateway (e.g., Istio/NGINX) with WAF and mTLS inside the mesh
- Secrets from external manager (e.g., External Secrets Operator with AWS/GCP/Azure KMS/SM)
- Policy agents (OPA/Gatekeeper/Kyverno) enforce constraints per environment

## Git Repositories
- Application Source: Microservices code, unit/integration tests, Dockerfiles
- Manifests Repo: Kustomize or Helm base plus environment overlays by cluster group
- Platform Repo (optional): Cluster bootstrap, infra add-ons, policies

## Artifact and Provenance
- CI produces signed OCI images (Cosign), SBOMs (Syft), and attestations (SLSA)
- Admission controller verifies signatures before rollouts in Test/Prod

## Promotion Model
```mermaid
sequenceDiagram
  participant Dev as Developer
  participant CI as CI Pipeline
  participant Repo as Manifests Repo
  participant Sbx as Sandbox GitOps
  participant Tst as Test GitOps
  participant Prd as Prod GitOps

  Dev->>CI: Push to main / tag release
  CI->>CI: Build, test, scan, sign image
  CI->>Repo: Update Sandbox overlay (PR)
  Repo-->>Sbx: Sync Sandbox
  Sbx-->>Repo: Health OK, e2e passed
  CI->>Repo: Promote to Test overlay (PR)
  Repo-->>Tst: Sync Test
  Tst-->>Repo: Conformance + perf signals
  CI->>Repo: Promote to Prod overlay (PR + approval)
  Repo-->>Prd: Sync Prod progressively
```

## High Availability and Resilience
- Multiple Prod clusters across zones/regions
- Global traffic management (e.g., DNS, GSLB) with health-based routing
- Stateful workloads leverage multi-zone storage or active/standby designs

## Configuration Strategy
- Base manifests define shared defaults
- Overlays per environment and per cluster group
- Runtime config via ConfigMap/Secret pairs, feature flags, and mesh config

## Cost and Capacity Considerations
- Sandbox right-sized with autoscaling and lower quotas
- Test sized to mimic Prod load for perf where feasible
- Prod sized for N+1 failure tolerance and surge during rollouts

