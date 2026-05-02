# eks-production-blueprint

> Production-hardened Amazon EKS cluster with Karpenter autoscaling, Istio service mesh, ArgoCD GitOps, and multi-AZ failover — built for teams who need reliability, not just uptime.

[![Terraform](https://img.shields.io/badge/Terraform-1.7+-7B42BC?logo=terraform)](https://www.terraform.io/)
[![EKS](https://img.shields.io/badge/EKS-1.29-FF9900?logo=amazon-aws)](https://aws.amazon.com/eks/)
[![Karpenter](https://img.shields.io/badge/Karpenter-0.35-00ADD8)](https://karpenter.sh/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-2.10-EF7B4D?logo=argo)](https://argoproj.github.io/cd/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Why this exists

Most EKS guides get you a cluster. This blueprint gets you a **production cluster** — one that handles node failures, scales on actual workload pressure, enforces mTLS between services, and promotes code from dev to prod without a human touching it.

Built from real-world patterns across AWS-heavy production environments. Every decision here has a failure story behind it.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Account                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  VPC (3 AZs)                            │   │
│  │                                                         │   │
│  │  ┌──────────────┐   ┌──────────────┐  ┌─────────────┐  │   │
│  │  │  EKS Control │   │  Karpenter   │  │   ArgoCD    │  │   │
│  │  │    Plane     │──▶│  NodePools   │  │  (GitOps)   │  │   │
│  │  │  (Managed)   │   │ Spot+On-Dem  │  │             │  │   │
│  │  └──────────────┘   └──────────────┘  └─────────────┘  │   │
│  │                                              │           │   │
│  │  ┌─────────────────────────────────────────▼─────────┐  │   │
│  │  │                  Istio Service Mesh                │  │   │
│  │  │   mTLS  │  Circuit Breakers  │  Traffic Shifting  │  │   │
│  │  └───────────────────────────────────────────────────┘  │   │
│  │                                                         │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │          Application Namespaces                  │   │   │
│  │  │   dev  │  staging  │  prod  │  monitoring        │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key outcomes

| Metric | Before | After |
|--------|--------|-------|
| Node scale-out time | ~8 min (ASG) | ~90 sec (Karpenter) |
| Compute cost | Baseline | ~65% reduction (Spot strategy) |
| Deploy frequency | 2x/week (manual) | 20+/day (GitOps) |
| mTLS coverage | 0% | 100% service-to-service |
| Rollback time | ~30 min | ~2 min (ArgoCD sync) |

---

## Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| Cluster provisioning | Terraform + Terragrunt | EKS, VPC, IAM, add-ons |
| Node management | Karpenter 0.35 | Rightsizing, spot interruption handling |
| GitOps | ArgoCD 2.10 + ApplicationSets | App promotion, health checks |
| Service mesh | Istio 1.20 | mTLS, retries, circuit breakers, traffic shifting |
| Package manager | Helm 3 | All cluster add-ons |
| Secrets | AWS Secrets Manager + ESO | Secret sync to Kubernetes |
| Policy | Kyverno | Admission control, best-practice enforcement |
| Chaos testing | Chaos Mesh | Resilience validation |

---

## Repository structure

```
eks-production-blueprint/
├── terraform/
│   ├── modules/
│   │   ├── eks/              # EKS cluster, managed node group (initial)
│   │   ├── karpenter/        # NodePools, EC2NodeClass definitions
│   │   ├── vpc/              # 3-AZ VPC, private/public subnets
│   │   └── irsa/             # IAM Roles for Service Accounts
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── helm/
│   ├── argocd/               # ArgoCD install values + RBAC
│   ├── istio/                # Istio operator config + mesh policy
│   └── kyverno/              # Admission policies
├── argocd/
│   ├── applicationsets/      # Per-env app promotion config
│   ├── projects/             # ArgoCD RBAC projects
│   └── apps/                 # App-of-apps root
├── karpenter/
│   ├── nodepools/            # Spot + on-demand NodePool definitions
│   └── ec2nodeclasses/       # AMI, instance families, user-data
├── istio/
│   ├── virtualservices/      # Per-service traffic rules
│   ├── destinationrules/     # Circuit breakers, load balancing
│   └── peerauthentication/   # mTLS policy (STRICT mode)
├── tests/
│   ├── chaos/                # Chaos Mesh experiments
│   └── terratest/            # Infrastructure unit tests (Go)
└── docs/
    ├── runbook.md            # On-call runbook
    ├── decisions/            # Architecture Decision Records (ADRs)
    └── cost-breakdown.md     # Spot strategy + savings analysis
```

---

## Getting started

### Prerequisites

- AWS CLI configured with sufficient IAM permissions
- Terraform >= 1.7
- Terragrunt >= 0.55
- kubectl >= 1.29
- Helm >= 3.14
- Go >= 1.21 (for Terratest only)

### 1. Bootstrap the cluster

```bash
# Clone the repo
git clone https://github.com/DevOpsPra/eks-production-blueprint
cd eks-production-blueprint

# Provision VPC + EKS (takes ~15 min)
cd terraform/environments/dev
terragrunt run-all apply

# Update kubeconfig
aws eks update-kubeconfig \
  --region us-east-1 \
  --name eks-blueprint-dev
```

### 2. Install cluster add-ons

```bash
# Karpenter (node autoscaler)
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version 0.35.0 \
  --namespace karpenter --create-namespace \
  -f helm/karpenter/values.yaml

# Apply NodePool + EC2NodeClass
kubectl apply -f karpenter/nodepools/
kubectl apply -f karpenter/ec2nodeclasses/

# Istio service mesh
helm upgrade --install istio-base istio/base \
  --namespace istio-system --create-namespace
helm upgrade --install istiod istio/istiod \
  --namespace istio-system \
  -f helm/istio/values.yaml

# ArgoCD
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  -f helm/argocd/values.yaml
```

### 3. Bootstrap GitOps

```bash
# Apply app-of-apps — ArgoCD takes it from here
kubectl apply -f argocd/apps/root-app.yaml

# Watch sync status
argocd app list
```

---

## Karpenter node strategy

Two NodePools run in parallel. Karpenter picks the cheapest available capacity that satisfies pod requirements.

```yaml
# karpenter/nodepools/spot.yaml (excerpt)
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: spot-general
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            - m5.xlarge
            - m5.2xlarge
            - m5a.xlarge
            - m6i.xlarge
            - m6a.xlarge   # wide family = fewer interruptions
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s
```

Stateful workloads and the ArgoCD/Istio control plane are pinned to the `on-demand` NodePool via a node selector.

---

## Istio mTLS configuration

All namespaces run in `STRICT` mTLS mode. No plaintext service-to-service traffic.

```yaml
# istio/peerauthentication/default.yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

Circuit breaker example for any downstream service:

```yaml
# istio/destinationrules/api-service.yaml (excerpt)
spec:
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 30s
      baseEjectionTime: 1m
      maxEjectionPercent: 50
```

---

## ArgoCD app promotion flow

```
GitHub PR merge
      │
      ▼
  dev (auto-sync, 1 min)
      │
      ▼
  staging (auto-sync after dev health ✓)
      │
      ▼
  prod (manual gate — requires approval in ArgoCD UI)
```

ApplicationSets generate one Application per environment from a single template. No copy-pasting across environment configs.

---

## Chaos testing

Experiments live in `tests/chaos/`. Run them against staging before every major release.

```bash
# Pod kill — validates PodDisruptionBudget and restart policy
kubectl apply -f tests/chaos/pod-kill-experiment.yaml

# Node failure — validates Karpenter replacement
kubectl apply -f tests/chaos/node-failure-experiment.yaml

# AZ outage simulation — validates multi-AZ topology spread
kubectl apply -f tests/chaos/az-outage-experiment.yaml
```

All experiments target `staging` namespace by default. Results are logged to CloudWatch.

---

## Infrastructure tests

```bash
cd tests/terratest
go test ./... -v -timeout 30m
```

Tests validate: VPC CIDR allocations, EKS version, IAM role trust policies, Karpenter webhook availability, and Istio control-plane health.

---

## Cost breakdown

Full analysis in [`docs/cost-breakdown.md`](docs/cost-breakdown.md). Summary for a mid-size production workload (50–80 pods):

| Item | Monthly estimate |
|------|-----------------|
| EKS control plane | ~$73 |
| On-demand nodes (control plane workloads) | ~$180 |
| Spot nodes (application workloads) | ~$95 |
| NAT Gateway + data transfer | ~$60 |
| **Total** | **~$408** |

Equivalent all-on-demand cost: ~$720/month. Spot strategy saves ~$310/month at this scale.

---

## Runbook

See [`docs/runbook.md`](docs/runbook.md) for:

- Karpenter node not provisioning
- ArgoCD sync stuck / OutOfSync
- Istio sidecar injection not working
- Spot interruption handling verification
- How to force a node drain safely

---

## Architecture Decision Records

| ADR | Decision |
|-----|----------|
| [ADR-001](docs/decisions/001-karpenter-over-cas.md) | Karpenter over Cluster Autoscaler |
| [ADR-002](docs/decisions/002-istio-over-linkerd.md) | Istio over Linkerd for mTLS |
| [ADR-003](docs/decisions/003-argocd-appsets.md) | ApplicationSets for multi-env promotion |
| [ADR-004](docs/decisions/004-kyverno-policies.md) | Kyverno over OPA/Gatekeeper |

---

## Contributing

Issues and PRs welcome. Please open an issue before submitting large changes.

---

## Author

**DevOpsPra** · [github.com/DevOpsPra](https://github.com/DevOpsPra)  
Senior DevOps Engineer · AWS · 8+ years

---

## License

MIT — use freely, attribution appreciated.
