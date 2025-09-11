# Multi-Cluster Deployment and Promotion Design

This documentation describes how to design, deploy, and promote applications across Sandbox, Test, and Prod groups of Kubernetes clusters using GitOps-driven continuous delivery, policy gates, and progressive rollout strategies.

## Scope and Audience
- Platform Engineering, DevOps, SRE, and Security teams
- Application teams adopting multi-environment, multi-cluster delivery

## Environments
- Sandbox: Fast inner-loop feedback, low blast radius, permissive policies
- Test: Integration, e2e, performance, staging-like with production parity where feasible
- Prod: Highly controlled, audited, and resilient multi-cluster deployment

## Principles
- GitOps single source of truth for desired state and promotion
- Trunk-based development with environment overlays
- Immutable, signed artifacts with SBOMs and provenance
- Progressive delivery with automated and manual gates
- Defense-in-depth security and secrets management
- Observability-first with SLOs, error budgets, and automated rollback

## Quick Architecture View
```mermaid
flowchart LR
  dev[Developers]
  vcs[Git: App Source]
  ci[CI: Build/Test/Scan/Sign]
  reg[(OCI Registry)]
  manRepo[Git: App Manifests (Kustomize/Helm)]
  ps[Policy: Quality/Security Gates]

  dev --> vcs --> ci --> reg
  ci -->|Update Overlays via PR| manRepo
  ps --> manRepo

  subgraph Cluster Groups
    subgraph Sandbox
      s1[Argo CD/Flux]:::gitops
    end
    subgraph Test
      t1[Argo CD/Flux]:::gitops
    end
    subgraph Prod
      p1[Argo CD/Flux]:::gitops
    end
  end

  manRepo -->|Sync| s1
  manRepo -->|Sync (after promotion)| t1
  manRepo -->|Sync (after approval)| p1

  classDef gitops fill:#eef,stroke:#88f,stroke-width:1px;
```

## Document Map
- Architecture: `architecture.md`
- CI/CD and Promotion Workflow: `cicd-promotion.md`
- GitOps Repo Structure and Config Management: `gitops-config.md`
- Deployment Strategies and Safeguards: `deployment-strategies.md`
- Observability, SLOs, Rollback, and DR: `observability-dr.md`
- Security and Secrets Management: `security-secrets.md`
- Operational Promotion Runbook: `runbook.md`

## How to Use
1. Read `architecture.md` for the big picture and cluster layout.
2. Implement CI per `cicd-promotion.md` and adopt the GitOps structure in `gitops-config.md`.
3. Choose rollout strategies from `deployment-strategies.md`.
4. Enforce policies and secrets as in `security-secrets.md`.
5. Operate with `observability-dr.md` and follow `runbook.md` for promotions.

