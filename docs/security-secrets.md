# Security and Secrets Management

Security is built into the pipeline and runtime via least privilege, signing, and policy enforcement.

## Identity and Access
- SSO with OIDC for GitOps UI and cluster access
- Namespace-level RBAC with least privilege
- Workload identity (IRSA/Workload Identity/Azure MSI) for cloud access

## Supply Chain Security
- Sign images and manifests; verify in admission (Cosign/Policy Controller)
- SBOMs and vulnerability scanning with thresholds
- SLSA level targets for build provenance

## Secrets Management
- External Secrets Operator fetches from secret stores (AWS Secrets Manager, GCP SM, Azure Key Vault, HashiCorp Vault)
- Encrypt at rest and in transit; rotate on schedule and on incident
- Separate dev/test/prod secrets; never commit secrets to Git

### Example ExternalSecret
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: app-store
    kind: ClusterSecretStore
  target:
    name: app-secret
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: /prod/app/database-url
```

## Network and Runtime Security
- NetworkPolicies default-deny; allow only required egress/ingress
- Pod Security Standards: restricted in Prod, baseline in Test, baseline/permissive in Sandbox
- Runtime scanning and anomaly detection for critical workloads

## Compliance and Audit
- Audit logs for cluster and GitOps actions retained
- Change approvals and evidence linked to promotions

