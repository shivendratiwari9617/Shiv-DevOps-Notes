# 4 Production Platform Engineering Projects – End-to-End Implementation (Interview Guide)

> Mindset: **The platform is a product. Developers are my customers.** I do not measure success by "how many tools I installed", but by **developer productivity, adoption, safety by default, and cost**.
>
> Names, numbers and dates are **illustrative**. Replace them with yours but keep the method. Drop any tool you have not really used; interviewers follow up on every tool you name.
>
> Companion files: `SRE_Production_Projects_Implementation_Guide.md` (reliability projects), the two incident guides. These three projects are *different*: they are about **building the paved road** (self-service, tenancy, cloud foundation), not reliability engineering.

---

## Platform Engineering fundamentals (say these in the first 2 minutes)

| Concept | Crisp explanation |
|---|---|
| **Platform as a product** | Has customers (devs), a roadmap, user research, SLOs, docs, support, and adoption metrics. Not a ticket queue. |
| **Golden path / paved road** | The opinionated, supported, easiest way to build-run-ship a service (template → CI → deploy → observe). Teams *can* deviate but own the cost. Avoid "golden cage" (forced, rigid). |
| **Thinnest viable platform (TVP)** | Smallest set of services that removes the most cognitive load; grow from real pain, not from a tool wish-list. |
| **Cognitive load** | Developers should not need to learn K8s, IAM, Terraform and observability internals to ship. Platform hides *undifferentiated heavy lifting*, exposes *intent* (e.g., "I need a Postgres, 50 GB"). |
| **Team Topologies** | Stream-aligned teams (product) ← served by Platform team (enabling + X-as-a-Service). Interaction modes: X-as-a-Service (default), facilitation (onboarding), collaboration (early/new capability). |
| **Self-service with guardrails** | Policy-as-code makes the right thing the default and the dangerous thing impossible; no human approval for the common case. |
| **Metrics** | DORA (deploy freq, lead time, change failure rate, MTTR), SPACE/DevEx survey, time-to-first-deploy, time-to-provision, adoption %, platform NPS, support tickets per team, cost per team. |
| **Platform SLOs** | Pipeline success rate and duration, provisioning time, cluster API availability, portal availability. The platform's own reliability matters because it multiplies across all teams. |

Why product-company mindset: speed of the product teams is the competitive advantage; platform removes friction, enforces security/compliance **automatically**, and controls cloud cost – all while keeping blast radius small.

---

## Projects at a glance

| # | Project | Business problem | Core tech | Headline outcome |
|---|---|---|---|---|
| 1 | **Internal Developer Platform (IDP) – Portal, Golden Paths, Self-Service** | New service took ~3 weeks and 6 tickets to reach prod; every team reinvented CI/CD, dashboards, IaC | Backstage, GitHub, Jenkins shared library, ArgoCD, Terraform, Helm library chart, Prometheus/Grafana/Dynatrace | Time-to-first-prod-deploy 3 weeks → 1 day; 85 % of services on golden path; tickets −65 % |
| 2 | **Multi-Tenant Kubernetes Platform & Cluster Lifecycle (EKS + AKS/GKE)** | Each team ran its own cluster/snowflake; upgrades painful; cost and security inconsistent | Terraform, EKS/AKS/GKE, ArgoCD ApplicationSets, Karpenter, Kyverno, Cilium/VPC-CNI, cert-manager, external-dns, External Secrets, Kubecost | 40 teams on 4 shared clusters; upgrades from 4 h manual to automated rings; cost/team visible; −30 % infra cost |
| 3 | **Cloud Foundation / Landing Zone & Account (Subscription/Project) Vending – AWS, Azure, GCP** | Accounts created by hand, inconsistent security baselines, IP overlaps, audit findings | AWS Organizations/Control Tower + AFT, Azure Management Groups + ALZ, GCP Org/Folders + Project Factory, Terraform, IAM Identity Center + Entra ID, OPA/Checkov | New account/subscription in ~20 min vs 2 weeks; 100 % guardrail coverage; audit findings −90 % |
| 4 | **Multi-Cloud Product Platform – one product delivered as "cells" on AWS, Azure and GCP** | Enterprise customers demanded Azure / regional residency, analytics team needed GCP, single-cloud lock-in risk; each cloud was being built differently | Terraform contract modules, EKS/AKS/GKE, ArgoCD per cloud, cell-based routing, OIDC federation, OTel + Thanos + Dynatrace, Kafka replication, cross-cloud registry replication | New cloud cell in ~2 weeks vs ~4 months; same artifact digest everywhere; 3 enterprise deals unlocked; cross-cloud DR proven (RTO 2 h / RPO 15 min) |

How they connect (one story): **Project 3** gives each team a safe, compliant cloud account → **Project 2** gives them a shared, secure runtime → **Project 1** gives them one portal and golden paths to use both without learning the internals → **Project 4** takes the same platform contract and repeats it on a second and third cloud so the *product* can be delivered wherever the customer needs it.

---

# PROJECT 1 – Internal Developer Platform (Backstage + Golden Paths + Self-Service)

## 1.1 Problem statement
- Creating a new microservice took **~3 weeks, 6 tickets** (repo, CI, ECR repo, namespace, DB, DNS, dashboards, alerts, access).
- Each of 40 teams had a **different Jenkinsfile, Helm chart, alerts** → inconsistent security & reliability, hard to support, hard to upgrade.
- Onboarding a new developer took 2+ weeks; nobody knew *who owns what* during incidents ("service ownership unknown" in 30 % of incidents).
- Developer survey: top pain = "waiting on other teams" and "too many tools".

## 1.2 Goals & success metrics
| Goal | Target |
|---|---|
| Time to first production deploy of new service | < 1 day (from 3 weeks) |
| Adoption of golden path | ≥ 80 % of services in 12 months |
| Tickets to platform/infra team | −60 % |
| Ownership clarity | 100 % of prod services have owner, tier, on-call, runbook in catalog |
| Developer satisfaction | DevEx survey ≥ 4/5, platform NPS > 30 |
| Security default | 100 % new services get scans, signing, SLO, dashboards automatically |

## 1.3 Architecture
```
                         ┌───────────── Backstage Portal (SSO via Entra ID/Okta) ─────────────┐
 Developer ───────────►  │ Software Catalog │ Scaffolder (templates) │ TechDocs │ Plugins       │
                         └──────┬───────────────┬───────────────────────────────┬──────────────┘
                                │ catalog-info.yaml                │ creates PRs / repos          │ read APIs
                                ▼                                  ▼                              ▼
                         GitHub (org, CODEOWNERS)     Infra repo (Terraform modules, self-service)   K8s / ArgoCD / Prometheus /
                                │                                  │ Atlantis/Jenkins plan→apply     Dynatrace / PagerDuty / Jira APIs
                                ▼                                  ▼
          Jenkins (shared library: build→scan→sign→GitOps PR)   Cloud resources (DB, queue, bucket, IAM) per team
                                │
                                ▼
          GitOps repo → ArgoCD ApplicationSets → Clusters (Project 2) ; Argo Rollouts canary (SRE project 2)
Observability auto-wired: ServiceMonitor + SLO file + Grafana dashboard + Dynatrace tags generated from template
```
Key design rule: **Backstage is the front door, not the engine.** All actions create **Git PRs / call APIs** that real systems (Terraform, ArgoCD, Jenkins) execute; so the portal can go down and delivery still works (no hard dependency).

## 1.4 Implementation – phases

### Phase 0 – Discover (product thinking)
- Interviewed 15 devs/leads, mapped **value stream** (idea → prod) and measured wait times; found top 3 delays: infra provisioning, CI setup, access requests.
- Wrote platform vision, personas (backend dev, data dev, mobile dev), and a public roadmap; chose **TVP** = *service scaffolding + deploy + catalog* first, not everything.
- Baseline metrics: DORA, ticket counts, onboarding time.

### Phase 1 – Golden path artifacts (before the portal!)
Build the paved road first; the portal just exposes it.
- **Helm library chart** (`platform-app`): Deployment/Rollout, Service, HPA, PDB, ServiceMonitor, NetworkPolicy, probes, resource defaults, topology spread, securityContext (non-root, readOnlyRootFilesystem). Team values file is ~20 lines.
- **Jenkins shared library** `standardPipeline()` (test → scan → build with Kaniko → sign → GitOps PR) – teams get new features/fixes by library version bump.
- **Terraform self-service modules**: `postgres`, `redis`, `sqs-queue`, `s3-bucket`, `iam-role-irsa` with secure defaults (encryption, backups, private subnets, tags). Versioned, tested (Terratest), policy-checked.
- **Observability defaults**: SLO file skeleton, dashboard JSON generated, alert rules with runbook placeholder, Dynatrace tags via labels.
```yaml
# team values.yaml (what a developer actually writes)
app: { name: orders-api, team: payments, tier: "1" }
image: { repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders-api }
resources: { requests: { cpu: 500m, memory: 1Gi } }
autoscaling: { minReplicas: 3, maxReplicas: 20, targetRPS: 150 }
dependencies:
  postgres: { size: small, storageGb: 50 }     # → Terraform module via PR
```

### Phase 2 – Backstage deployment
- Backstage app (Node/TypeScript) built in Jenkins, run on K8s (2+ replicas), **PostgreSQL** backend (managed), auth via OIDC (Entra ID) with group → owner mapping, behind ingress + WAF, TechDocs built in CI and published to S3 (not built on the fly).
- **Software Catalog**: every repo has `catalog-info.yaml`; GitHub org discovery provider auto-ingests; entities: Component, API, Resource, System, Group, User.
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: orders-api
  annotations:
    github.com/project-slug: acme/orders-api
    backstage.io/kubernetes-id: orders-api
    prometheus.io/rule: http_server_requests_seconds_count{service="orders-api"}
    pagerduty.com/service-id: PABC123
    dynatrace.com/entity-tag: orders-api
spec: { type: service, lifecycle: production, owner: group:payments, system: checkout, dependsOn: [resource:orders-db] }
```
- **Scaffolder templates** (Software Templates): "New Java service", "New Python service", "New Postgres database", "New environment". Each template: collect inputs (name, team, tier, language, DB needs) → validate → create repo from skeleton → open PR in GitOps repo (ArgoCD app + namespace) and infra repo (Terraform) → register in catalog → create Slack channel/PagerDuty service via custom actions.
- **Plugins**: Kubernetes (pods/rollouts), ArgoCD (sync status), Grafana/Prometheus (SLO card), Dynatrace, Jenkins (last builds), PagerDuty (who is on call), cost (Kubecost), TechDocs.

### Phase 3 – Self-service infra with guardrails
- Template PR in infra repo → Atlantis/Jenkins `terraform plan` → Checkov/OPA policy (sizes, regions, encryption, tags, no public) → **auto-approve if within policy and small size**, human review only for exceptions (e.g., >500 GB, public endpoint) → apply via OIDC role.
- Credentials delivered via External Secrets / IRSA (never emailed or stored in Git).
- Cost estimation (Infracost) comment on PR; budget tags per team.

### Phase 4 – Adoption & enablement
- Migrated 3 volunteer teams (design partners) first; **co-built** features with them; "office hours", docs, demo videos; migration tool that generates `catalog-info.yaml` and values file from existing manifests.
- Carrots, not sticks: golden-path services get free canary, dashboards, SLO, support priority; legacy path remains allowed but without SLA from platform. Later, security-critical rules (signing, scanning) enforced by policy.
- Release notes/changelog, versioned library with deprecation policy (N-1 support), Slack support channel with response SLA.

### Phase 5 – Measure & iterate
- Dashboards: adoption %, template usage, time-to-first-deploy, pipeline p50/p95 duration, success rate, ticket volume, DevEx survey quarterly, DORA per team.
- Quarterly roadmap review with engineering leadership; deprecate unused features.

## 1.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | Fix |
|---|---|---|---|
| 1 | **Teams didn't adopt the portal** after launch (only 3 of 40) | Built platform before understanding needs; extra step vs. old habits; templates lacked real use-cases | Design-partner teams, interview-driven backlog, migrate-in-place tool, quick wins (free dashboards/canary), leadership sponsorship + metrics shared, removed friction in templates |
| 2 | **Catalog data stale / wrong owners** | Manually maintained `catalog-info.yaml`; team changes not reflected | Auto-discovery, ownership via GitHub teams/Entra groups sync, CI check that fails if `owner` missing/unknown, stale-entity report, entity `lifecycle` enforcement, orphan detection weekly |
| 3 | **Backstage slow, catalog processing lag (thousands of entities)** | Single instance, default processing intervals, heavy GitHub API calls hit rate limits | Scale replicas with catalog processing/`catalog` backend split, tune refresh intervals, GitHub App (higher rate limits) with caching, DB indexes, entity provider with events (webhooks) instead of polling |
| 4 | **Backstage upgrades broke custom plugins** (monthly releases, breaking API changes) | Heavy custom forks, version drift | `yarn backstage-cli versions:bump` cadence each month in CI, minimise custom code, plugins in own packages with tests, contract tests, canary Backstage in staging before prod |
| 5 | **Template updates don't reach already-scaffolded repos** (template drift) | Scaffolding is one-time copy | Put logic in shared **versioned artifacts** (Helm library chart, Jenkins shared library, reusable GitHub workflows, Renovate to bump versions) – repos only reference them; Renovate PRs roll out changes fleet-wide |
| 6 | **Terraform self-service created resources with wrong settings / sprawl** | Module defaults weak, free-form inputs | Constrain inputs via enums (`small/medium/large`), policy-as-code, mandatory tags (team, tier, cost-center), TTL tags for non-prod, Infracost budgets, lifecycle cleanup job |
| 7 | **Jenkins shared library change broke all pipelines at once** | Library used from `main` (unversioned) | Version pinning (`@Library('platform@v3')`), canary library branch for volunteer teams, tests with JenkinsPipelineUnit, changelog & deprecation window |
| 8 | **Self-service IAM requests raised privilege-escalation risk** | Teams could create roles with arbitrary policies | Permissions boundary on all team-created roles, curated IAM module (access patterns: read-bucket, write-queue), SCP guard, review only for custom policies |
| 9 | **Portal became a single point of failure for deploys** | Early templates called Backstage APIs from pipelines | Redesigned: portal only creates Git PRs; pipelines & ArgoCD don't depend on it; portal DR (multi-replica, DB backups) |
| 10 | **Secrets accidentally committed from templates** | Skeleton had sample credentials/`.env` | Gitleaks pre-commit + CI, push protection, skeleton uses External Secrets references only |
| 11 | **Developers complained golden path "too rigid"** | One-size-fits-all chart | Escape hatches (values overrides, extension points, `extraManifests`), documented "supported deviations", RFC process for new patterns promoted into golden path |
| 12 | **Support load stayed high** | Poor docs / error messages | TechDocs per template, linting errors with links to docs, FAQ bot in Slack, track top 10 support reasons → automate or document |

## 1.6 Results
- First prod deploy of a new service: **3 weeks → ~1 day** (some teams in hours).
- 85 % of services on the golden path after 12 months; DORA: deployment frequency ×4, change failure rate 20 % → 8 %.
- Tickets to infra/platform −65 %; ownership metadata 100 % for prod services; MTTR improved because on-call/owner/runbook visible in portal.
- Security: 100 % of new services scanned & signed by default; no secrets in repos via push protection.

## 1.7 Cross-questions & model answers (Project 1)

**Q: What is platform engineering and how is it different from DevOps/SRE?** DevOps is a culture/practice; SRE focuses on reliability with SLOs/error budgets; platform engineering productises internal capabilities (self-service golden paths) to reduce cognitive load and increase developer productivity. They overlap and cooperate.

**Q: Why Backstage? Alternatives?** Open-source, extensible catalog + templates + plugin ecosystem, large community. Alternatives: Port, Cortex, OpsLevel (SaaS, faster to adopt, less engineering), or a simple Git-based catalog + CLI. Trade-off: Backstage needs real engineering to run/upgrade; I chose it for flexibility and because we needed custom actions; for a smaller org I'd start with a SaaS portal.

**Q: What is the golden path, and how do you handle teams that need something else?** The supported opinionated route; deviations allowed through documented extension points or by taking ownership of the divergence. Repeated deviations → feedback to evolve the path.

**Q: How did you get adoption?** Treated it as a product: design partners, solved their top pain, made it the easiest path (not mandated), measured adoption and satisfaction, enablement, leadership sponsorship, and added policy only for critical security controls.

**Q: How does a template create everything end to end?** Scaffolder steps: `fetch:template` (skeleton) → `publish:github` (repo, branch protection, CODEOWNERS) → `github:pull-request` to GitOps repo (ArgoCD app, namespace, quotas) and infra repo (Terraform) → `catalog:register` → custom actions (PagerDuty service, Slack channel, Dynatrace tags). Everything is PR-based and auditable.

**Q: How do you roll out changes to 200 existing services?** Shared versioned artifacts + Renovate/Dependabot PRs; semantic versioning; canary group; deprecation policy; automated tests of the library against sample services; migration scripts.

**Q: How do you measure platform success?** DORA, time-to-first-deploy, adoption %, tickets/team, DevEx survey/NPS, platform SLOs (pipeline success, duration), cost per team, number of services with ownership/SLO.

**Q: Self-service but secure – how?** Policy-as-code at PR time (Checkov/OPA) and at admission (Kyverno), permission boundaries, SCPs, curated modules with safe defaults, short-lived OIDC credentials, audit via Git.

**Q: Terraform vs Crossplane for self-service infra?** Terraform: mature, huge provider ecosystem, team skills, plan review; it's push/CI-driven (drift only detected on plan). Crossplane: Kubernetes-native control plane, continuous reconciliation, XRD/Composition gives clean abstraction and claims (`PostgresInstance`) for developers; but steeper learning curve, debugging compositions, provider maturity gaps. I used Terraform + PR workflow for reliability and skills, and evaluated Crossplane for continuous reconciliation of high-churn resources.

**Q: What would you improve?** Add ephemeral preview environments per PR, cost-aware recommendations in portal, AI/search over docs, better scorecards (production readiness) per service.

---

# PROJECT 2 – Multi-Tenant Kubernetes Platform & Cluster Lifecycle (EKS + AKS/GKE)

## 2.1 Problem statement
- 40 teams ran ~18 **snowflake clusters** across AWS/Azure/GCP, different versions (1.22–1.28), different ingress, monitoring, security.
- Upgrades were manual, risky, took 4+ hours per cluster; several clusters out of support (CVE risk).
- Cluster-per-team = high cost (idle control planes/nodes, ~35 % utilisation), no cost attribution, inconsistent RBAC.
- Security audit findings: privileged pods, no network policies, wide cluster-admin.

## 2.2 Goals
| Goal | Target |
|---|---|
| Consolidate | 18 → 4 production clusters (2 AWS regions, 1 Azure, 1 GCP for specific workloads) + staging/dev |
| Isolation | Strong logical multi-tenancy (namespaces, quotas, policies, network isolation), hard isolation for sensitive tenants |
| Lifecycle | Cluster created in < 1 h by code; upgrades automated with rings; N-1 version policy |
| Cost | Utilisation 35 % → 60 %; per-team showback |
| Security | Restricted PodSecurity, default-deny network, no cluster-admin for humans, signed images only |
| Reliability | Platform SLO: API availability 99.95 %, pod scheduling latency p95 < 30 s |

## 2.3 Architecture
```
Terraform (cluster layer)                         GitOps (ArgoCD ApplicationSets - addon layer & tenants)
  VPC/VNet, subnets (secondary CIDR),               cluster-addons: cert-manager, external-dns, external-secrets, ingress (NGINX/ALB/Gateway API),
  EKS/AKS/GKE, node groups (system),                Karpenter NodePools, metrics-server, KEDA, Kyverno, Prometheus agent/Thanos sidecar,
  IAM/OIDC (IRSA/Workload Identity),                Dynatrace Operator, Velero, Kubecost, Cilium (policies), CoreDNS+NodeLocal DNS
  KMS, logging, registry access                   tenant-onboarding: Namespace, Quota, LimitRange, NetworkPolicy, RBAC, PDB defaults, priority classes
  ↓ outputs → cluster registered in ArgoCD (label: env, cloud, region, ring)
Rings: ring0 (dev/platform canary) → ring1 (staging, low-risk tenants) → ring2 (prod non-critical) → ring3 (prod tier-1)
Tenancy tiers: Standard (shared nodes, namespaces) | Restricted (dedicated NodePool w/ taints) | Isolated (vcluster or dedicated cluster)
```

## 2.4 Implementation – phases

### Phase 0 – Requirements & tenancy model
- Decision: **namespace-per-team-per-env** on shared clusters, **cluster-per-environment-per-region**. Why: lower cost/ops than cluster-per-team; control plane limits and blast radius considered (don't pack everything in one cluster: max ~5k nodes/150k pods theoretical but practical limits on API/etcd/webhooks).
- Threat model: soft multi-tenancy (trusted-but-isolated internal teams) → namespaces + RBAC + NetworkPolicy + PSA + quotas; sensitive/PCI → dedicated nodes (taints/tolerations, NodePool) or separate cluster.

### Phase 1 – Cluster as code (Terraform)
- One versioned module `platform-cluster` per cloud with identical *interface* (name, version, size, ring, region) and cloud-specific internals.
- EKS: managed add-ons pinned (vpc-cni, coredns, kube-proxy), OIDC provider, Karpenter IAM, system node group (3 AZ, on-demand, tainted `CriticalAddonsOnly`), private endpoint + authorised CIDRs, control plane logs, secrets encryption with KMS.
- IP planning: pods on **secondary CIDR 100.64.0.0/16 or prefix delegation**; (see incident guide about IP exhaustion).
- Cluster registration: Terraform creates ArgoCD cluster secret with labels `env=prod,cloud=aws,region=use1,ring=2`.
```hcl
module "cluster" {
  source          = "git::ssh://git@github.com/acme/tf-modules.git//platform-cluster?ref=v4.3.0"
  name            = "prod-use1-01"
  kubernetes_version = "1.29"
  ring            = 2
  vpc_id          = data.terraform_remote_state.network.outputs.vpc_id
  private_subnets = data.terraform_remote_state.network.outputs.private_subnets
  enable_karpenter = true
  admin_groups     = ["platform-admins"]      # humans via SSO groups, no static admins
}
```

### Phase 2 – Fleet add-ons via ArgoCD ApplicationSets
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: { name: addon-kyverno }
spec:
  generators:
  - clusters: { selector: { matchLabels: { managed-by: platform } } }
  template:
    metadata: { name: 'kyverno-{{name}}' }
    spec:
      project: platform
      source: { repoURL: https://github.com/acme/platform-addons, path: kyverno, targetRevision: '{{metadata.labels.ring}}-stable' }
      destination: { server: '{{server}}', namespace: kyverno }
      syncPolicy: { automated: { prune: true, selfHeal: true }, syncOptions: [ServerSideApply=true, CreateNamespace=true] }
```
Add-on versions promoted by ring using Git branches/tags (`ring0-stable` → `ring3-stable`) – same mechanism for every cluster in every cloud.

### Phase 3 – Tenant onboarding ("Namespace-as-a-Service")
Generated from a tenant spec (via Backstage template/PR):
```yaml
# tenants/payments/prod.yaml
team: payments
env: prod
tier: standard
quota: { cpu: "200", memory: 400Gi, pods: "400", persistentvolumeclaims: "20" }
rbac:
  admins: [group:payments-leads]
  developers: [group:payments-devs]    # Entra ID / Okta groups via OIDC
networkIsolation: default-deny
```
Creates: Namespace with labels (`team`, `cost-center`, PSA `restricted` enforce), `ResourceQuota`, `LimitRange` (default requests/limits), default-deny `NetworkPolicy` + allow DNS/ingress-controller/monitoring, RoleBindings, ServiceAccount (IRSA/Workload Identity), PDB/priority defaults, Prometheus scrape config, cost labels.

### Phase 4 – Policy & security (Kyverno / PSA / Cilium)
- **Pod Security Admission** `restricted` enforced on tenant namespaces; Kyverno for: approved registries + signature verification, require requests/limits, disallow `latest` tag, require `team/tier` labels, block hostPath/privileged/hostNetwork, require PDB for replicas>1 (generate default PDB), restrict LoadBalancer Service creation, mutate defaults (e.g. `imagePullPolicy`, topology spread).
- Policies rolled out **Audit → Enforce** with reports and a deadline; exceptions via `PolicyException` reviewed.
- NetworkPolicies (or CiliumNetworkPolicy with L7/FQDN for egress), mTLS option via service mesh (Istio/Linkerd) only where required (PCI), not by default (complexity cost).
- Human access: SSO groups → RBAC; break-glass role with approval & audit (JIT access); `kubectl` via OIDC (`kubelogin`); audit logs shipped to SIEM.
- Secrets: External Secrets Operator → AWS SM / Key Vault / GCP SM; Secrets encrypted at rest with KMS.

### Phase 5 – Capacity, autoscaling & cost
- **Karpenter** NodePools by workload class (general, memory-optimised, spot-batch, restricted-tenant) with `disruption` budgets & consolidation; Cluster Autoscaler on AKS/GKE (or NAP/Autopilot where suitable).
- HPA/KEDA for pods; VPA in recommend-mode to feed right-sizing; PriorityClasses (platform-critical > tier-1 > default > batch) with preemption.
- **Showback/chargeback**: Kubecost/OpenCost by namespace/label, shared-cost allocation (system, idle), monthly report to team leads, anomaly alerts, budgets.
- Quotas protect against runaway; requests-based bin-packing target; idle env auto-shutdown for dev (scale to 0 at night).

### Phase 6 – Upgrade & lifecycle automation
- Policy: **N-1** minor supported, upgrade quarterly; EKS/AKS/GKE extended support avoided (cost/CVE).
- Pipeline (Jenkins/GitHub Actions + Terraform + ArgoCD):
  1. **Preflight**: deprecated API scan (pluto/kubent), add-on compatibility matrix, quota & subnet IP check, PDB audit, backup (Velero), Dynatrace/Prometheus health baseline.
  2. Ring0 cluster upgrade → soak 3 days with synthetic + conformance tests (Sonobuoy/e2e smoke tests).
  3. Ring1 → Ring2 → Ring3 progressive, each gated on SLOs (pod scheduling, API latency, tenant error rates).
  4. Node strategy: **blue/green node pools** (create new, cordon/drain by AZ respecting PDBs, delete old); Karpenter drift-based replacement with disruption budgets; AMI via EKS-optimised/bottlerocket pinned & rolled via ring.
  5. Post-checks & automated rollback of node pool (control plane is one-way).
- Tenants notified automatically (calendar + Slack) with **deprecation reports per team** ("your Ingress uses removed API v1beta1").

### Phase 7 – Observability & operations for the platform
- Prometheus + Thanos (see SRE guide), Grafana "Platform SLO" dashboard: API server latency/error, etcd, scheduler pending, node readiness, CoreDNS latency, Karpenter provisioning time, admission webhook latency/failures.
- Dynatrace for workload auto-discovery per team; per-tenant dashboards (self-service view).
- Runbooks for node pressure, webhook failure, IP exhaustion, DNS issues; weekly platform on-call rotation; platform error budget.

## 2.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | Fix |
|---|---|---|---|
| 1 | **Noisy neighbour**: one team's batch job starved others (latency spikes, evictions) | No quotas/limits, shared nodes; memory overcommit | ResourceQuota + LimitRange defaults, PriorityClasses, separate batch NodePool (taint), pod QoS guidance, alerts on throttling & node pressure, namespace-level cost/usage dashboards |
| 2 | **Admission webhook outage blocked all deployments cluster-wide** (Kyverno pods unavailable) | `failurePolicy: Fail`, single replica, webhook on all namespaces including kube-system | HA Kyverno (3 replicas, PDB, anti-affinity), exclude `kube-system`/platform namespaces, `failurePolicy: Ignore` for non-critical policies, timeouts, monitor webhook latency, chaos tested |
| 3 | **Kyverno slow / API latency up** with many policies & big clusters | Heavy background scans, policy with expensive context/API calls | Tune background scan interval, narrow `match`, use `preconditions`, cache API lookups, resource limits for controllers, move rarely needed checks to CI (conftest) |
| 4 | **Upgrade broke tenants** (removed APIs: `policy/v1beta1` PDB, `networking.k8s.io/v1beta1` ingress) | No deprecated API discovery before upgrade | `pluto`/`kubent` + `apiserver_requested_deprecated_apis` metric, per-team report, preflight gate, ring0 soak, Git-based manifest linting (kubeconform) in CI |
| 5 | **Node upgrade stuck – drain never finishes** | PDBs with `maxUnavailable: 0`/single replica; pods with local storage/finalizers | PDB policy (Kyverno validate: no zero-disruption), min 2 replicas for HA tier, drain timeouts & alert, team notification, force only after approval |
| 6 | **IP exhaustion / pod density limits** on EKS & Azure CNI | Small subnets, warm IP pool, many small pods | Secondary CIDR/prefix delegation (EKS), Azure CNI Overlay/larger subnets, IPAM planning (non-overlapping CIDRs), capacity alerts |
| 7 | **ArgoCD slow / out of memory at 1,500+ apps** across clusters | Single application-controller, frequent reconciliation, large manifests | Controller sharding (`ARGOCD_CONTROLLER_REPLICAS`), tune `timeout.reconciliation`, webhooks instead of polling, repo-server cache & replicas, split instances (platform vs tenants), `ignoreDifferences` |
| 8 | **DNS latency / failures** under load (CoreDNS) | `ndots:5`, UDP conntrack race, CoreDNS under-scaled | NodeLocal DNSCache, CoreDNS autoscaler, `ndots:2` default via Kyverno mutate, PDB + anti-affinity for CoreDNS, monitoring |
| 9 | **Karpenter consolidation disrupted tenants** (pods evicted mid-request, spot interruptions) | Aggressive consolidation, no graceful shutdown, no PDBs | Disruption budgets (e.g., 10 % nodes, business-hours windows), `do-not-disrupt` annotation for sensitive pods, tier-1 on on-demand NodePool, graceful termination guidance + preStop, diverse instance types |
| 10 | **Cross-tenant data exposure risk** found in audit (no NetworkPolicy; shared Ingress host collision) | Default allow-all networking; ingress host claims unchecked | Default-deny NetworkPolicy via tenant onboarding, Kyverno policy preventing host collisions (unique host per namespace), egress allow-lists, dedicated ingress class for sensitive tenants |
| 11 | **Teams used cluster-admin via old kubeconfigs** | Static credentials from legacy clusters | OIDC-only access, disable legacy tokens/anonymous auth, rotate/delete old creds, audit logs, JIT break-glass |
| 12 | **etcd/API object bloat** (millions of Events/ConfigMaps/Jobs) | CronJobs without TTL, controllers leaking objects, large Helm release secrets | `ttlSecondsAfterFinished`, `successfulJobsHistoryLimit`, Helm history limit, alert on `apiserver_storage_objects`, API Priority & Fairness tuning, find noisy clients with audit logs |
| 13 | **Multi-cloud differences leaked to teams** (different ingress/storage classes/identity) | Abstraction missing | Standard interface: Gateway API/Ingress class names, StorageClass names (`standard`, `fast`), `ServiceAccount` annotations abstracted by chart (IRSA vs Workload Identity), conformance tests in each cloud |
| 14 | **Cost allocation inaccurate** (shared system costs, idle capacity unallocated) | Only requests-based allocation; missing labels | Mandatory labels via policy, Kubecost allocation with idle sharing, cloud tag sync, monthly review; showback before chargeback |
| 15 | **CRD upgrade failures via Helm** (CRDs not upgraded by `helm upgrade`) | Helm doesn't update CRDs in `crds/` dir | Manage CRDs as separate ArgoCD app/chart, server-side apply, pre-upgrade step, version compatibility tests |
| 16 | **Migration of teams from old clusters caused downtime** | Big-bang cutovers, DNS TTL, state | Migration playbook: dual-run, weighted DNS/traffic shifting, data migration rehearsals, namespace-by-namespace waves, rollback plan, Velero for PV restore |

## 2.6 Results
- 18 → 4 prod clusters; all within N-1; cluster upgrade effort from ~4 h hands-on each to **a pipeline with ring gates (≈30 min human attention)**.
- Utilisation 35 % → ~60 %; infra cost −30 %; per-team showback shipped monthly.
- Audit findings closed: no privileged pods, default-deny network, no standing cluster-admin; signature verification enforced.
- Platform SLO: API availability ≥ 99.95 %; pod scheduling p95 ~ 12 s.

## 2.7 Cross-questions & model answers (Project 2)

**Q: Cluster-per-team vs shared multi-tenant cluster?** Cluster-per-team: strong isolation, large ops/cost overhead, inconsistency. Shared: efficiency and uniform policy, but weaker isolation and shared blast radius. I chose shared clusters per env/region with namespace tenancy (soft), plus dedicated NodePools/vcluster/cluster for high-risk tenants. Selection based on threat model, compliance and noisy-neighbour risk.

**Q: How do you isolate tenants?** Namespace + RBAC (SSO groups), ResourceQuota/LimitRange, NetworkPolicy default deny, PSA restricted, Kyverno policies, separate service accounts/workload identity, node isolation (taints) for sensitive, secrets via external store, audit logging, dedicated ingress where needed. Kubernetes namespaces are not a hard security boundary – mention vcluster/Kata/gVisor/separate cluster for hostile multi-tenancy.

**Q: How do you upgrade 4 clusters across 3 clouds safely?** Preflight (deprecated APIs, add-ons, quotas, IPs, PDBs, backup) → ring0 → soak with tests → promote per ring with SLO gates → blue/green node pools → rollback at node level; control plane upgrade is one-way, so rehearsal is essential. Tenants are warned with a per-team deprecation report.

**Q: What are requests vs limits, and what policy did you set for tenants?** Requests: scheduling & guaranteed share; limits: ceiling (CPU throttled, memory OOM). Defaults via LimitRange; memory limit = request for predictability; CPU limits optional/generous for latency-sensitive to avoid throttling; quotas cap namespace totals. QoS classes Guaranteed/Burstable/BestEffort.

**Q: How does ArgoCD ApplicationSet cluster generator help?** One template generates an Application per registered cluster matching labels, so adding a cluster (Terraform registers it with labels) automatically installs all add-ons; versions promote by ring branch.

**Q: Karpenter vs Cluster Autoscaler?** CA scales node groups (ASGs) with fixed instance types per group, slower; Karpenter provisions right-sized nodes just-in-time from a set of constraints (NodePool/NodeClass), faster, bin-packs, consolidates and handles drift/expiry. Trade-offs: disruption control needs care (budgets, PDBs), AWS-first (Azure provider exists, GKE has NAP/Autopilot).

**Q: How did you prevent a bad policy/webhook from taking down the cluster?** HA replicas, exclusions for system namespaces, failurePolicy by criticality, timeouts, Audit→Enforce rollout, policy tests in CI (`kyverno test`), staged ring rollout of policies, monitoring webhook latency/errors, documented break-glass to delete webhook configuration.

**Q: How do you do cost allocation in shared clusters?** Namespace/label-based allocation using requests/usage (Kubecost/OpenCost), shared & idle costs distributed proportionally, cloud tags for non-K8s resources, monthly showback, budgets & anomaly alerts, right-sizing recommendations from VPA/Prometheus.

**Q: How do you handle stateful workloads on the platform?** Prefer managed data services provisioned by self-service Terraform (RDS, Cloud SQL, Azure DB); in-cluster state only via operators with PVs (topology-aware, `WaitForFirstConsumer`), backups with Velero/snapshots, restore drills; avoid zonal PV assumptions.

**Q: What is the control-plane/etcd scaling concern?** API server QPS, etcd DB size (default quota 2 GB/8 GB max recommended), object counts, large objects, watch/list storms, webhook latency; mitigated with TTLs, limits, APF, sharding clusters, and client best practices (informers, not polling).

**Q: What would you improve?** Move to Cluster API/Crossplane-style fleet management or managed fleet tools (Azure Fleet, GKE Fleet), add vcluster for dev environments, adopt Gateway API fully, automated rightsizing PRs.

---

# PROJECT 3 – Cloud Foundation / Landing Zone & Account Vending (AWS, Azure, GCP)

## 3.1 Problem statement
- Accounts/subscriptions/projects were created **manually** through tickets (≈2 weeks), with different baselines; some had public S3 buckets, no logging, root users without MFA.
- **Overlapping CIDRs** blocked private connectivity; networking "tribal knowledge".
- Audit/compliance (SOC2/ISO27001, PCI for payments) required evidence of centralised logging, least privilege, and guardrails.
- No cost attribution; shadow IT accounts; engineers shared admin credentials.

## 3.2 Goals
| Goal | Target |
|---|---|
| Vending time | New account/subscription/project in < 30 min, fully compliant |
| Guardrails | 100 % of accounts get baseline security, logging, network, budget automatically; preventive controls (SCP/Policy/OrgPolicy) |
| Identity | SSO only (Entra ID/Okta), no IAM users, short-lived creds; least privilege roles per persona |
| Network | Planned IPAM, hub-and-spoke, central egress/inspection, private connectivity across clouds |
| Visibility | Central logs, config/compliance, security findings, cost per team |
| Audit | Evidence continuously generated; audit findings −90 % |

## 3.3 Architecture
```
AWS:   Organization (management acct, minimal use)
        ├─ Security OU: log-archive, security-tooling (GuardDuty/SecurityHub/Config delegated admin), audit
        ├─ Infrastructure OU: network (Transit Gateway, central egress/inspection, Route53 Resolver), shared-services (ECR, CI)
        ├─ Workloads OU: prod / non-prod → team accounts (vended)
        ├─ Sandbox OU (budget-capped, auto-nuke), Suspended OU
        Controls: SCPs, Control Tower guardrails, AFT (Account Factory for Terraform), IAM Identity Center ← Entra ID (SCIM + SAML)
Azure: Tenant Root → Management Groups (Platform: identity, connectivity, management | Landing Zones: corp, online | Sandbox | Decommissioned)
        Subscriptions vended via pipeline; Azure Policy initiatives; hub VNet (Firewall, ExpressRoute/VPN, Private DNS), spokes peered; Log Analytics central
GCP:   Organization → Folders (prod/nonprod/sandbox/shared) → Projects (Project Factory); Org Policies; Shared VPC (host/service projects), Cloud NAT,
        centralised logging sink → BigQuery/GCS, Security Command Center
Cross-cloud: Site-to-site VPN / Direct Connect + ExpressRoute + Cloud Interconnect (via colo/transit), shared DNS forwarding, IPAM allocation (no overlap)
Identity: Entra ID (or Okta) as IdP → AWS IAM Identity Center, Azure RBAC, GCP Workforce Identity Federation. Workloads: OIDC federation (GitHub/Jenkins → cloud roles)
IaC: Terraform modules (baseline, network, logging, budget), pipeline: PR → plan → policy checks → approval → apply (per account state)
```

## 3.4 Implementation – phases

### Phase 0 – Requirements and design
- Compliance mapping (SOC2/ISO/PCI controls → technical guardrails), account/subscription **segmentation strategy**: separate prod/non-prod, per team/per workload, security & log accounts isolated (blast radius & billing & IAM boundaries).
- **IP address management**: global plan (e.g., 10.0.0.0/8 split per cloud/region/env; /16 per prod VPC, /20 for dev; 100.64/10 for pod CIDRs); AWS VPC IPAM + a source-of-truth repo/NetBox; allocation automated by pipeline.
- Naming/tagging standard: `team`, `cost-center`, `env`, `owner`, `data-classification`, `tier`; enforced via SCP/Policy/OrgPolicy + tag policies.

### Phase 1 – Core foundations (management/security/network accounts)
- AWS Organizations + Control Tower landing zone (or custom Terraform if more control needed); organisation-wide **CloudTrail** → log-archive bucket (object lock, KMS, cross-region replica), **AWS Config** aggregator, GuardDuty/SecurityHub/Inspector with delegated admins, IAM Access Analyzer.
- Network account: **Transit Gateway** with route tables per environment (prod, non-prod, shared) for isolation, central egress VPC with firewall (AWS Network Firewall/NAT), VPC endpoints for S3/ECR/STS in shared model, Route 53 Resolver endpoints & rules for hybrid/cross-cloud DNS.
- Azure: Management groups, Azure Policy initiatives (deny public IPs on NIC, require tags, allowed locations, diag settings → Log Analytics), hub VNet with Azure Firewall, Private DNS zones, Defender for Cloud.
- GCP: Org policies (e.g., `constraints/iam.disableServiceAccountKeyCreation`, restrict public IPs, domain-restricted sharing, resource locations), Shared VPC, central log sink, SCC.

### Phase 2 – Preventive guardrails (policy-as-code)
Example SCPs:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "DenyLeavingOrg", "Effect": "Deny", "Action": "organizations:LeaveOrganization", "Resource": "*" },
    { "Sid": "DenyDisablingSecurity", "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging","cloudtrail:DeleteTrail","config:StopConfigurationRecorder","guardduty:DeleteDetector"],
      "Resource": "*", "Condition": { "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/PlatformBreakGlass" } } },
    { "Sid": "RegionRestriction", "Effect": "Deny", "NotAction": ["iam:*","organizations:*","route53:*","cloudfront:*","support:*","sts:*"],
      "Resource": "*", "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["us-east-1","eu-west-1"] } } },
    { "Sid": "DenyRootUser", "Effect": "Deny", "Action": "*", "Resource": "*", "Condition": { "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" } } }
  ]
}
```
- Detective: AWS Config rules / Azure Policy audit / SCC findings → auto-ticket to owning team (tags) with SLA; auto-remediation for low-risk (e.g., enable bucket encryption).
- Terraform guardrails in pipeline: Checkov/OPA, `tflint`, Infracost.

### Phase 3 – Account/subscription/project vending
- Request via Backstage template (Project 1) → PR with `account-request.yaml` → pipeline.
```yaml
# account-requests/payments-prod.yaml
name: payments-prod
cloud: aws
env: prod
team: payments
owner_email: payments-leads@acme.com
cost_center: CC-1042
vpc: { size: /20, region: us-east-1, connectivity: [shared-services] }
budget_usd_monthly: 15000
data_classification: confidential
sso_groups: { admin: payments-leads, developer: payments-devs, readonly: security-audit }
```
- **AWS**: Control Tower **AFT** (Account Factory for Terraform): account request → creates account in OU → runs *global* and *account-specific customisations* (baseline: IAM password policy, EBS default encryption, S3 public access block, VPC from IPAM + TGW attachment, Route53 resolver rules, budgets & alerts, tags, OIDC provider for CI, permission sets, log shipping).
- **Azure**: subscription vending (ALZ subscription-vending Terraform module) → place in management group → policy inherited → spoke VNet peered to hub, RBAC from Entra groups, budgets, Defender plan, diagnostic settings.
- **GCP**: Project Factory (Terraform) → project in folder → APIs enabled, Shared VPC service project attach, org policy inherited, billing link, budget alerts, service accounts with WIF (no keys).
- Output: Backstage catalog Resource entity for the account (owner, cost-center), Slack notification, Jenkins/GitHub OIDC trust ready for team pipelines.

### Phase 4 – Identity & access
- **Workforce**: Entra ID → IAM Identity Center (SAML + SCIM provisioning), permission sets (Admin-break-glass, PowerUser-no-IAM, Developer, ReadOnly, Billing), groups per account; session duration short (1–4 h); MFA/conditional access; JIT elevation for prod admin with approval/ticket (e.g., Entra PIM, AWS TEAM).
- **Workloads/CI**: OIDC federation (GitHub Actions/Jenkins OIDC → `AssumeRoleWithWebIdentity`), IRSA/Pod Identity on EKS, Workload Identity on AKS/GKE; no long-lived keys; `iam:PassRole` restricted; permission boundaries on roles teams create.
- Access reviews quarterly; unused-permission detection (Access Analyzer/IAM Recommender/PIM insights) → right-size.

### Phase 5 – Observability, security & cost foundation
- Org-level logging pipeline (CloudTrail/Config/VPC Flow/DNS logs/Azure Activity/GCP Audit) → central bucket/Log Analytics → SIEM; retention by policy; tamper-proof (object lock).
- Metrics/telemetry onboarding: baseline CloudWatch/Azure Monitor/Cloud Monitoring exporters feed Prometheus/Grafana (YACE/azure-metrics-exporter/stackdriver exporter) and Dynatrace cloud integrations (AWS/Azure/GCP) per account via role created in baseline.
- **FinOps**: cost allocation tags activated, per-account budgets with alerts (50/80/100 %), anomaly detection, Savings Plans/CUDs managed centrally, monthly showback; sandbox auto-cleanup (aws-nuke / Azure policy TTL).

### Phase 6 – Operate the foundation like a product
- Landing-zone repo with semantic versions, changelog, test accounts (sandbox "canary" account gets new baseline first), Terratest/`terraform plan` across a sample of accounts before rollout, staged rollout by OU rings.
- **Drift detection** (nightly plans, Config/Policy compliance), SLOs: vending lead time, vending success rate, baseline compliance %, time-to-remediate findings.
- Break-glass procedure tested (hardware-token MFA, vaulted, alert on use).

## 3.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | Fix |
|---|---|---|---|
| 1 | **SCP blocked legitimate services / pipelines** (e.g., region deny broke CloudFront/IAM/global services; Terraform failures `AccessDenied` with explicit deny) | Over-broad deny without `NotAction` for global services; no testing | Test SCPs in sandbox OU first, `NotAction` list for global services, CloudTrail Access Denied analysis, IAM policy simulator, gradual rollout by OU, exception role for break-glass |
| 2 | **CIDR overlap** discovered when connecting two business units' VPCs and cloud-to-cloud | Teams picked random ranges | Central IPAM (AWS VPC IPAM/NetBox), allocation automated in vending, readdressing plan for legacy (new VPC + migration; or NAT/PrivateLink for overlap), non-routable 100.64/10 for pod networks |
| 3 | **AFT pipeline failures/stuck account provisioning** | Control Tower service-quota limits (concurrent account creation), customisation errors, state per account issues | Queue requests (1 at a time via AFT design), idempotent customisations, retry/alerting on AFT step functions, quota requests pre-approved, test requests in sandbox daily (synthetic vending test) |
| 4 | **Control Tower drift** (someone changed OU/guardrail manually) → "re-register OU" needed, blocks changes | Console changes by admins | Restrict console access in management account, drift alerts, `Repair`/re-register process documented, change via IaC only |
| 5 | **Entra ID → IAM Identity Center SCIM sync issues** (group nesting not synced, user deprovision delays, attribute mismatch) | SCIM limitations: nested groups unsupported, sync interval ~40 min | Flatten groups (dynamic groups in Entra), naming standards `aws-<account>-<role>`, monitoring of sync errors, break-glass local user in management account, SLA communicated |
| 6 | **Cross-cloud DNS resolution failed** (private zones not resolvable across AWS/Azure/GCP) | No forwarding architecture | Central resolver pattern: Route 53 Resolver inbound/outbound endpoints, Azure DNS Private Resolver, GCP Cloud DNS forwarding zones, conditional forwarders by domain (`aws.corp.acme`, `azure.corp.acme`, `gcp.corp.acme`), tested in vending pipeline |
| 7 | **Transit Gateway routing leaks** (non-prod could reach prod) | Single TGW route table | Separate TGW route tables/association-propagation per environment, blackhole routes, NACL/SG baseline, connectivity tests (Reachability Analyzer) in CI, network segmentation policy |
| 8 | **Central egress NAT/firewall bottleneck & cost surprise** | All traffic hairpinned through one inspection VPC; cross-AZ data processing charges | AZ-local egress, VPC endpoints for AWS services, right-size firewall throughput, selective inspection (internet egress, not east-west everything), monitor NAT port allocation errors |
| 9 | **Terraform state/permissions complexity across 200 accounts** | One state for everything or one role with admin everywhere | State per account/component in central bucket with per-account prefix, deploy role per account assumed via OIDC, read-only plan role for PRs, locked-down state bucket, workspace automation (Terragrunt/Atlantis) |
| 10 | **Tagging non-compliance** → cost allocation gaps (30 % untagged) | Tag policies not enforced; services not supporting tags | Tag policy + SCP requiring tags on create (where supported), Config/Policy audit, auto-tagging from account metadata (inherit account tags), weekly untagged report, cost allocation at account level as fallback |
| 11 | **Service quota limits in new accounts** (vCPU, EIP, VPC) delayed teams | New accounts start with low quotas | Quota request templates (Service Quotas) in baseline, automation to raise standard quotas, pre-flight checks |
| 12 | **GCP org policy blocked service account key creation** → legacy pipelines broke | Policy enforced before migration to Workload Identity | Inventory SA keys, migrate to WIF/OIDC, exception with expiry, enforce afterwards, alert on key creation attempts |
| 13 | **Azure Policy deny effects blocked deployments unexpectedly** (ARM/Terraform `RequestDisallowedByPolicy`) | Policy initiatives applied at root without audit phase | Start in `Audit` mode, compliance dashboards, then `Deny`; remediation tasks (`DeployIfNotExists`), clear policy error → doc links, exemptions with expiry |
| 14 | **Sandbox cost runaway** (crypto-mining/forgotten resources) | Weak budget enforcement, broad permissions | Budget actions (SCP attach/stop at 100 %), auto-nuke weekly, allowed services list, GuardDuty alerts, TTL tags |
| 15 | **Baseline update to 200 accounts caused failures in some** | Account-specific customisations diverged | Staged rollout by OU rings (sandbox → nonprod → prod), plan across sample accounts, drift reports, backwards-compatible module changes, rollback by pinning previous module version |
| 16 | **Audit asked for evidence; scrambling** | Evidence scattered | Compliance-as-code dashboards (Config conformance packs/Defender/SCC), immutable logs, exports of PRs/approvals from Git, control-to-evidence mapping doc, continuous control monitoring |

## 3.6 Results
- Account/subscription vending **2 weeks → ~20 min**, 100 % baseline coverage; ~220 accounts/subscriptions/projects managed by code.
- Audit findings −90 %; continuous evidence; zero IAM users/static keys in prod accounts; all human access via SSO with MFA and JIT.
- Cost attribution coverage 70 % → 97 %; sandbox cost −80 % with budgets + nuke; no CIDR conflicts since IPAM.
- Network connectivity setup from weeks to hours (self-service attach with routing templates).

## 3.7 Cross-questions & model answers (Project 3)

**Q: Why multiple accounts?** Strong isolation boundary for IAM, blast radius, quotas, billing, compliance scoping, and easier guardrails (SCP at OU level). Cost: more management overhead, so we automate vending.

**Q: SCP vs IAM policy vs permission boundary?** SCP: org-level *maximum* permissions for accounts (never grants, only filters; doesn't affect the management account). IAM policy: grants permissions to identities. Permission boundary: max permissions for a specific role/user. Effective permissions = intersection of SCP ∩ boundary ∩ (identity or resource policies).

**Q: How does AFT work?** Account requests as Terraform in a repo → pipeline calls Control Tower Account Factory (Service Catalog) → account created and enrolled → AFT runs global + account customisation pipelines (Terraform) → account baseline applied. Gives GitOps for accounts. Alternative: custom Organizations API + Terraform for more control; or Landing Zone Accelerator.

**Q: Azure equivalent?** Azure Landing Zones (ALZ): management groups hierarchy, Azure Policy at MG scope, subscription vending, hub-spoke or Virtual WAN; Terraform ALZ module/Bicep AVM. GCP: org/folder/project hierarchy with Org Policies, Project Factory, Shared VPC.

**Q: Hub-and-spoke vs full mesh vs Transit Gateway?** Peering is non-transitive and unmanageable at scale (n² connections). Hub-and-spoke with TGW/Virtual WAN/NCC gives central routing and inspection, segmentation via route tables. Trade-offs: cost per attachment/GB, single choke point (design for HA, AZ-local).

**Q: How do you connect AWS, Azure and GCP privately?** Site-to-site IPsec VPN (HA, BGP) for low/medium traffic; dedicated links via colo/partner (Direct Connect + ExpressRoute + Cloud Interconnect through a provider/ Equinix fabric) for bandwidth/latency; non-overlapping CIDRs, central DNS forwarding, consistent segmentation; consider data egress costs and avoiding chatty cross-cloud calls.

**Q: How do you give developers autonomy while controlling risk?** Preventive guardrails (SCP/Policy/OrgPolicy) for non-negotiables, detective controls for the rest, sandbox for experiments, self-service vending, templates for common patterns, permission boundaries, and exception process with expiry. "Guardrails, not gates."

**Q: How do you handle break-glass?** Dedicated role/user with hardware MFA, credentials vaulted, access requires approval or dual control, alert fires on use, session recording/CloudTrail review, post-use rotation and review.

**Q: How do you manage Terraform across hundreds of accounts?** Module registry with versions, per-account/per-component state, OIDC-assumed deploy roles, orchestration (Atlantis/Terragrunt/AFT pipelines), staged rollouts by OU, drift detection, policy checks, and clear ownership of layers (foundation vs workload).

**Q: How do you prove compliance continuously?** Controls mapped to guardrails; Config conformance packs/Azure Policy compliance/SCC; immutable central logs; PR/approval history as change evidence; dashboards and periodic access reviews; exceptions registered with expiry.

**Q: What would you improve?** Move more to event-driven auto-remediation, adopt AWS IPAM/NetBox integration end-to-end, introduce cell-based account strategy for large workloads, unify policy engine (OPA/Rego across clouds), add cost-aware vending (budgets from team forecasts).

---

# PROJECT 4 – Multi-Cloud Product Platform (One Product, Three Clouds, Cell-Based)

> Honest framing for interviews: **multi-cloud is a business decision, not a technical badge.** It costs more (duplicate baseline, egress, skills). We did it only where it paid back. Say this early – it shows maturity.

## 4.1 Problem statement / business drivers
| Driver | Detail |
|---|---|
| **Enterprise customers on Azure** | Large customers (banks, EU public sector) required the product to run in *their* cloud/region (Azure), with Microsoft marketplace/co-sell and Entra ID integration. Revenue blocked without it. |
| **Data residency** | EU/UK customers required data to stay in-region; some demanded a specific provider. |
| **Analytics/ML on GCP** | Data science team standardised on BigQuery/Vertex AI; needed product events in GCP. |
| **Leverage / exit strategy** | Avoid hard lock-in on a single provider's proprietary data services; negotiating position; concentration-risk requirement from auditors for tier-1 (DR outside primary provider). |
| **Pain today** | AWS was built by one team, an Azure PoC by another, GCP by a third → three different ways of doing infra, CI/CD, secrets, monitoring. 4 months to stand up a new environment. |

## 4.2 Principles (decisions that shaped everything – tell these in the interview)
1. **Portable where cheap, native where valuable.** Compute = Kubernetes (portable). Data = each cloud's managed Postgres (native, ops-free) behind a common contract. We did **not** build our own cross-cloud database or abstract away every cloud service.
2. **Cell-based architecture.** A *cell* = a complete, independent deployment of the product (cluster + data + queue + cache) in one cloud/region. Tenants are pinned to a cell. **A request never crosses clouds synchronously.** This kills cross-cloud latency/egress/failure coupling.
3. **Same artifact, same process, everywhere.** Build once → same image *digest* promoted to every cell. One GitOps model, one policy set, one observability schema.
4. **No cloud depends on another cloud to run.** Each cell can operate, scale and be recovered even if the other clouds are down (control-plane independence).
5. **Contract-first abstraction.** A thin, stable interface (inputs/outputs) with cloud-specific internals; escape hatches allowed.
6. **Approved service menu per cloud.** Teams may use only the cloud-native services on the approved list (e.g., managed Postgres, object storage, queue) – limits skill sprawl.

## 4.3 Goals
| Goal | Target |
|---|---|
| Time to stand up a new cell (cluster + data + network + observability) | ≤ 2 weeks (from ~4 months), mostly automated |
| Consistency | Same Helm chart / pipeline / policies in all clouds; < 5 % cloud-specific config |
| Release | Same digest promoted AWS → Azure → GCP cells with SLO gates |
| Residency | Tenant data and telemetry stay in assigned region |
| DR | Tier-1 recoverable in another cloud: RTO ≤ 4 h, RPO ≤ 15 min (not active-active) |
| Cost | Cell cost visible per cloud/tenant; duplicate-baseline overhead < 15 % |

## 4.4 Architecture
```
                       Global edge / DNS (neutral: Cloudflare or NS1; fallback Route53)
                       └─ Tenant router: tenant → cell lookup (replicated KV at edge, "fail-static" cache)
                 ┌───────────────────────┼───────────────────────┐
          CELL aws-use1-01        CELL azure-weu-01        CELL gcp-euw1-01       (each = full independent stack)
          EKS + Karpenter         AKS + Karpenter/CA       GKE (Standard/Autopilot)
          Aurora PostgreSQL       Azure DB PG Flexible     Cloud SQL / AlloyDB
          ElastiCache, SQS/MSK    Azure Cache, Service Bus/Event Hubs   Memorystore, Pub/Sub
          S3, KMS, ECR            Blob, Key Vault, ACR     GCS, Cloud KMS, Artifact Registry
          ArgoCD (local)          ArgoCD (local)           ArgoCD (local)       ← pulls from Git; no cross-cloud control dependency
          Prometheus+Thanos→S3    Prometheus+Thanos→Blob   Prometheus+Thanos→GCS ; Dynatrace OneAgent in each
                 │                       │                       │
                 └──── async only: Kafka/event streaming (MirrorMaker2 / Cluster Linking), CDC → GCS → BigQuery (analytics) ────┘

Identity:  Entra ID (workforce SSO to all clouds) ; workload → cloud via OIDC federation (IRSA / Azure Workload Identity / GKE Workload Identity; CI via OIDC)
Network:   per-cloud hub-spoke (Project 3) ; cross-cloud private links ONLY for management, replication, DR (VPN/Interconnect/ExpressRoute) ; IPAM → no overlapping CIDRs
Artifacts: Build once in CI → ECR (source of truth) → replicated by digest to ACR and Artifact Registry (+ cosign signatures + SBOM)
IaC:       Terraform "contract modules" (same inputs/outputs, per-cloud implementation) ; state stored in each cloud's own backend
DR:        Cross-cloud pilot-light for tier-1: continuous logical replication / backups copied to second cloud, infra pre-provisioned small, runbook automated
```

## 4.5 Implementation – phases

### Phase 0 – Business case & architecture decision (ADR)
- Quantified value (3 enterprise deals, EU residency), cost (extra ~12–15 % platform spend), risk. Wrote ADRs: "cell-based, no sync cross-cloud calls", "managed PG per cloud, no cross-cloud DB", "Kubernetes as portability layer", "approved service menu".
- Scoped **which workloads** go multi-cloud: tier-1 customer-facing product only. Internal tools, CI, data platform stay where they are.
- Staffing: platform core team + one "cloud champion" per cloud; training plan (cert pathways, pairing).

### Phase 1 – Foundation per cloud (reuse Project 3)
- Landing zone/subscription/project vended; hub networking, IPAM-allocated non-overlapping CIDRs (AWS 10.20/16, Azure 10.30/16, GCP 10.40/16, pod CIDRs 100.64/10 range split per cluster); central logging per region (residency); SSO from Entra ID; SCP/Azure Policy/Org Policy parity matrix (same *intent* – no public storage, encryption, region lock, tags).
- Private connectivity for management and replication only: HA VPN (BGP) to start, upgrade to Direct Connect / ExpressRoute / Interconnect via a colo/fabric when bandwidth justified.

### Phase 2 – Terraform contract modules
Same interface, different implementation. Teams/pipelines call the contract; the module picks the cloud.
```hcl
# contract: modules/postgres  (outputs identical in every cloud)
variable "name"            { type = string }
variable "size"            { type = string  validation { condition = contains(["small","medium","large"], var.size) error_message = "size must be small|medium|large" } }
variable "storage_gb"      { type = number }
variable "ha"              { type = bool    default = true }
variable "network"         { type = object({ vpc_id = string, subnet_ids = list(string) }) }
output  "endpoint"         { value = local.endpoint }       # host
output  "port"             { value = 5432 }
output  "secret_ref"       { value = local.secret_ref }     # reference consumed by External Secrets (not the password itself)
```
```
modules/postgres/
  aws/    → aws_rds_cluster (Aurora) or aws_db_instance, parameter group, KMS, SG, secret in Secrets Manager
  azure/  → azurerm_postgresql_flexible_server, private DNS zone link, Key Vault secret
  gcp/    → google_sql_database_instance (private IP via PSA), Secret Manager secret
  README  → t-shirt size → instance class mapping table per cloud
```
- t-shirt sizes map to per-cloud SKUs (`small` = db.t4g.large / Standard_D2ds_v5 / db-custom-2-8192) – documented and reviewed quarterly.
- Contract modules for: `platform-cluster`, `postgres`, `object-store`, `queue`, `cache`, `secrets-store`, `dns-zone`, `observability-agent`, `workload-identity`.
- **Tests**: `terraform validate/plan` in all three clouds in CI; Terratest in sandbox subscriptions/accounts nightly; policy checks (Checkov/OPA) same rule-set; module versions via registry with semver.
- Provider pinning (`aws`, `azurerm`, `google`), Renovate for controlled upgrades; separate state per cell/component stored **in that cloud's backend** (S3+lock / Azure Blob / GCS) so no cross-cloud state dependency.

### Phase 3 – Kubernetes parity (EKS / AKS / GKE) – reuse Project 2
- Same add-on set via ArgoCD (cert-manager, external-dns, External Secrets, Kyverno, KEDA, Prometheus agent, Dynatrace Operator, Velero, Gateway/ingress) with cloud-specific *values* only.
- **Parity contract** (must be identical for apps): StorageClass names (`standard`, `fast`), IngressClass/Gateway names, `topology.kubernetes.io/zone` spreading, PSA labels, NetworkPolicy behaviour, resource defaults, Service account → cloud identity annotation abstracted in the chart (`cloudIdentity: { role: ... }` renders IRSA / Azure WI / GKE WI annotation).
- **Conformance & smoke suite** run on every cluster after create/upgrade: Sonobuoy (CNCF conformance), plus our own tests (PVC bind, ingress + cert issuance, DNS, external secret sync, network policy deny, scale-up in < N s, pod identity works).
- ArgoCD **per cloud** (not a central hub): each cluster pulls from Git/registry in its own cloud; no cross-cloud control dependency. A thin "fleet view" (Backstage/Argo CD dashboard aggregation) is read-only.

### Phase 4 – CI/CD: build once, promote everywhere
```groovy
// Jenkins (stage excerpt) – promote the SAME digest to all registries
stage('Replicate') {
  steps {
    sh '''
      DIGEST=$(crane digest $ECR/orders-api:$GIT_COMMIT)
      crane copy $ECR/orders-api@$DIGEST $ACR/orders-api@$DIGEST      # preserves digest
      crane copy $ECR/orders-api@$DIGEST $GAR/orders-api@$DIGEST
      cosign copy $ECR/orders-api@$DIGEST $ACR/orders-api@$DIGEST      # signatures/attestations travel with image
      cosign copy $ECR/orders-api@$DIGEST $GAR/orders-api@$DIGEST
    '''
  }
}
```
- GitOps repo layout: `cells/<cloud>-<region>-<nn>/values.yaml` (cell-specific) + shared base; image **digest** identical in all cells; promotion = PR changing digest per cell in ring order.
- **Release rings**: dev → aws canary cell (5 % tenants) → aws full → azure cell → gcp cell; each step gated by that cell's SLO analysis (Argo Rollouts, see SRE guide).
- CI auth: OIDC federation to each cloud (GitHub/Jenkins issuer): AWS `AssumeRoleWithWebIdentity`, Azure federated credential (subject-matched), GCP Workload Identity Federation (attribute conditions). No static keys anywhere.
- Break-glass pipeline runner exists in Azure/GCP too so an AWS-side outage doesn't prevent deploying elsewhere.

### Phase 5 – Data & tenant routing
- **Tenant → cell mapping** stored in a small, highly available routing service whose data is replicated to the edge KV store; edge caches it, so a failure of the routing source fails **static** (keeps serving using last-known routing).
- Per-cell managed Postgres; **common baseline** = same major version, approved extension list, parameter baseline; schema migrations (Flyway) run in every cell as part of its rollout; migrations CI-tested against all three engines.
- Event streaming: each cell has local broker; cross-cell flows async via MirrorMaker 2 / Cluster Linking; consumers idempotent; topic naming includes `cell`.
- Analytics: CDC (Debezium) or outbox events → object storage (S3/Blob/GCS in region) → loaded to BigQuery (EU dataset for EU data); PII tokenised/pseudonymised before leaving the cell where residency demands.
- Secrets/keys: per-cell KMS/Key Vault/Cloud KMS keys (customer-managed), secrets via External Secrets Operator → app never sees cloud SDK differences.

### Phase 6 – Unified observability (OTel + Prometheus/Thanos + Dynatrace + Grafana)
- **OpenTelemetry** everywhere: common semantic conventions and mandatory resource attributes `cloud.provider`, `cloud.region`, `cell`, `tenant_tier`, `service`, `team`, `version`.
- Per cell: Prometheus + Thanos sidecar to that cloud's bucket (residency, no cross-cloud egress). Global Grafana uses **Thanos Query federation** (or Grafana multi-data-source) for read-only global view; alerting rules evaluated *in-cell* (Thanos Ruler/Prometheus) so alerting survives cross-cloud link loss.
- Managed-service metrics normalised: CloudWatch (YACE exporter), Azure Monitor exporter, Cloud Monitoring (stackdriver exporter) → recording rules map to common names (`db_cpu_utilization`, `db_connections`, `db_replication_lag_seconds`).
- Dynatrace: OneAgent via Operator in every cell; cloud integrations per cloud; management zones per cell/tenant tier; Davis for RCA; deployment events from pipeline.
- SLOs: **per-cell SLO** (burn-rate alerts) plus aggregated global SLO; error budget per cell drives rollout gating.
- Telemetry residency: traces/logs of EU tenants stay in EU backends (regional OTel gateways, PII scrubbing processor).
- External synthetic probes from a neutral vendor (so a provider-wide issue is still visible).

### Phase 7 – Cross-cloud DR (pilot light, not active-active)
- Tier-1 in AWS cell has DR partner in Azure cell (or GCP for some tenants), same-region-class where residency allows.
- Data: logical replication / DMS / continuous WAL archive to object storage replicated cross-cloud; backups copied (immutable, encrypted with customer keys); RPO 15 min target tracked as a metric (`last_replicated_age_seconds`).
- Compute: DR cell is a small always-on cluster (pilot light) with same GitOps state; scales on activation; images already replicated by digest.
- Runbook as code: promote DB from replicated state → scale cluster → flip tenant routing for affected tenants (edge KV update) → smoke test → comms. Quarterly drill; measured RTO/RPO recorded.

### Phase 8 – Operating model, cost, governance
- **FinOps**: normalise billing via FOCUS-format exports into one dataset (BigQuery/Athena); cost per cell, per tenant tier, per cloud; show duplicated baseline explicitly; commitments (Savings Plans / Reservations / CUDs) per cloud sized by cell baseline; egress budgets with alerts.
- **On-call/skills**: one platform on-call rota with cloud champions, runbooks per cloud, thin wrapper CLI (`plat cell status|scale|failover`) that hides vendor CLIs for common tasks, shared incident process.
- **Governance**: approved service menu, architecture review for exceptions, quarterly "should this cell exist?" review using cost/revenue.

## 4.6 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Terraform abstraction leaked** – one "universal" module with `count` per cloud became unreadable; features diverged | Tried to hide *all* differences behind one module | PR reviews, module complexity, bugs only on one cloud | **Contract + per-cloud implementation** (thin interface, native internals), t-shirt sizes, explicit escape hatches (`extra_settings` map), shared tests; accept 5–10 % cloud-specific code |
| 2 | **Cross-cloud chatty calls**: a service in AWS querying a DB in Azure → latency 80 ms/call, egress bill spike | Early migration kept cross-cloud dependencies | Dynatrace service flow showed cross-region hops; cloud billing egress line items | Enforced **cell rule**: no synchronous cross-cloud calls; moved dependency into the cell; async events + local caches for shared reference data; Kyverno/NetworkPolicy egress deny to other clouds' CIDRs for app namespaces |
| 3 | **Image signature verification failed in Azure/GCP** (Kyverno rejected pods) | `crane copy` copied image but cosign signature/attestation artifacts weren't copied; different registry host in policy | Kyverno policy reports, `cosign verify` on the target | Add `cosign copy` step, policy keyed by identity (keyless/Key) not registry path, verify in replication stage before promotion, replication job monitoring |
| 4 | **Workload identity differences caused auth failures** (Azure federated credential subject mismatch, GKE WIF attribute conditions, IRSA trust policy) | Each cloud has different claim formats and trust configuration | Token inspection (`jwt decode`), cloud audit logs | `workload-identity` contract module generating correct trust per cloud, standard claim conventions (`namespace/serviceaccount`), automated "can I get a token and call STS/AAD/IAM" smoke test per cell |
| 5 | **Managed Postgres inconsistencies** (extension not available on one provider, parameter names/limits differ, minor version lag) → migration worked on AWS, failed on Azure | Assumed "PostgreSQL is PostgreSQL" | Failed Flyway migration in Azure cell | Baseline: pinned major version, approved extension list (checked per provider), migrations tested in CI against all three managed engines (ephemeral instances/Testcontainers + nightly real-service test), migration linter bans non-portable features |
| 6 | **Storage/ingress behaviour differs** (EBS zonal PV vs Azure Disk/Files vs PD; LB annotations; idle timeouts differ: ALB 60 s vs Azure LB 4 min vs GCLB 30 s) → intermittent 502 / long-request failures | Provider defaults leaked into app behaviour | Compared failing requests by cell | Parity contract (StorageClass names, Gateway API), set explicit idle/keepalive timeouts per cloud via chart values, app keepalive < LB timeout, conformance tests with long-lived connections |
| 7 | **Observability fragmentation**: managed-service metrics/names differ; dashboards copy-pasted per cloud | No common schema | Dashboards inconsistent | OTel semantic conventions + mandatory attributes, recording rules map to common metric names, Grafana dashboards parameterised by `cloud/cell`, alert rules shared (same YAML, per-cell evaluation) |
| 8 | **Telemetry/PII crossed borders** (EU trace data shipped to central US backend) – compliance finding | Single global collector | Data-flow review during audit | Regional OTel gateways, PII scrubbing processor (attributes/redaction), regional Thanos buckets, data classification & residency policies, egress allow-lists, DLP checks in CI for log schemas |
| 9 | **Tenant routing became a single point of failure** | Edge lookups called central API synchronously | Game day: routing API down → all tenants 5xx | Replicated edge KV with local cache, **fail-static** behaviour (serve last-known), health-gated updates, routing changes via PR + canary tenants, TTL tuning |
| 10 | **Central CI/CD in AWS = cross-cloud outage coupling** | Jenkins & registry only in AWS | AWS-side incident blocked a hotfix to Azure cell | Per-cloud registries (replicated), local ArgoCD per cell, break-glass runner in each cloud, Git hosting is SaaS (independent), documented emergency deploy path |
| 11 | **Cross-cloud DR restore took ~5 h (target 2 h)** at first drill | Large DB restore from backup, egress throttle, infra not pre-provisioned, DNS/routing manual | Timestamped drill log | Logical replication to warm standby (RPO minutes), parallel restore, pre-provisioned pilot-light cluster, runbook automation, routing change via edge KV, rehearsals each quarter → RTO 2 h |
| 12 | **Kafka cross-cloud mirroring lag & duplicates** | MirrorMaker 2 offset translation, at-least-once, network jitter | Consumer lag dashboards, duplicate-event tests | Idempotent consumers (dedupe keys), per-cell topics with `cell` prefix, monitoring of replication lag SLO, avoid cross-cell consumer groups, use Cluster Linking where supported |
| 13 | **Provider/API throttling & Terraform instability** (ARM 429s, GCP quota errors, slow plans) | High parallelism, big state | Terraform logs | Lower `-parallelism`, split state by component, retries/backoff, quota pre-checks, pinned provider versions with staged upgrades (`azurerm` major upgrade tested in sandbox first) |
| 14 | **Provider version drift broke plans** (`azurerm`/`google` breaking changes) | Unpinned `~>` ranges, differing upgrade cadence | Unexpected diffs in plan | Exact pins in lockfile (`.terraform.lock.hcl`), Renovate PRs with plan-diff report, staged rollout (sandbox → nonprod → prod cells) |
| 15 | **Cost higher than forecast (+22 %)** at first | Duplicate baseline (NAT/firewall/Log Analytics/Defender), idle clusters, un-normalised billing, egress | Normalised FOCUS cost report | Right-size cells by tenant demand, shared hub services where safe, pilot-light only for tier-1, commitments per cloud after 3 months of data, egress budgets/alerts; Azure cell kept small until revenue ramp |
| 16 | **Team skill gap / slow incident response in the less-familiar cloud** | Engineers deep in AWS only | Incident review MTTR by cloud | Cloud champions, pairing, runbooks, `plat` wrapper CLI, game days in each cloud, restricted service menu, certifications budget |
| 17 | **Version skew between cells** during releases | Teams promoted different versions to different clouds | Dashboard of digest per cell | Digest-per-cell dashboard, policy "max 1 version skew" (alert), ring-based promotion pipeline, rollback by digest |
| 18 | **Cert/DNS automation inconsistent** (cert-manager DNS-01 with 3 DNS providers) | Zones split across clouds | cert-manager challenge failures | Central delegated DNS zones with one authoritative provider (e.g., Cloudflare/Route 53) + ClusterIssuers per cell, external-dns scoped to delegated subdomain per cell, test cert issuance in smoke suite |

## 4.7 Results
- New cell stand-up from **~4 months → ~2 weeks** (cluster, network, data, observability, policies, pipeline wired).
- Same image digest running in all cells; < 5 % cloud-specific config; one runbook structure; release time to all cells ≈ 1 day via rings.
- 3 enterprise contracts unlocked (Azure-hosted), EU residency satisfied, analytics team got near-real-time data in BigQuery.
- Cross-cloud DR proven in drill: **RTO ~2 h, RPO ~15 min** for tier-1 (meets 4 h/15 min target).
- Overhead of multi-cloud ~14 % of platform spend (target < 15 %) – visible in FOCUS dashboards and accepted by leadership as the cost of the revenue/residency/risk benefits.

## 4.8 Cross-questions & model answers (Project 4)

**Q: Why multi-cloud? Isn't it overkill?** Usually it is – so we scoped it tightly. Real drivers: customers required Azure/residency, data team on GCP, concentration-risk requirement for tier-1 DR, and negotiating leverage. Costs: duplicated baseline, egress, skills. We only multi-clouded the customer-facing product; everything else stays single-cloud.

**Q: Multi-cloud vs hybrid vs multi-region – differences?** Multi-region = one provider, multiple regions (cheapest resilience). Hybrid = on-prem + cloud. Multi-cloud = multiple providers. Multi-region covers most availability needs; multi-cloud mainly covers commercial, residency, provider-concentration or regulatory drivers.

**Q: How did you avoid lowest-common-denominator?** Portable compute (Kubernetes), but native managed services behind contract modules. We standardise **interfaces and operating model**, not every API. Teams may use the approved native services (managed Postgres, object store, queue) rather than self-hosting to be "portable".

**Q: What is a cell-based architecture and why here?** Independent, complete copies of the stack, each serving a subset of tenants. Limits blast radius, makes cloud/region placement a routing decision, avoids cross-cloud synchronous dependencies (latency, egress, coupled failure). Trade-offs: more units to operate, data not globally consistent, tenant migration between cells needs tooling.

**Q: How do you run the same app on three clouds with different identity systems?** App uses a standard Kubernetes ServiceAccount; the Helm chart renders the right annotation (IRSA / Azure Workload Identity / GKE Workload Identity), and the `workload-identity` Terraform contract builds the trust. App code uses the cloud SDK default credential chain – no keys. CI uses OIDC federation per cloud.

**Q: How do you manage Terraform across three providers?** Contract modules with per-cloud implementations, separate state per cell/component in each cloud's backend, pinned providers, plan in CI for all clouds, Terratest nightly in sandbox, policy-as-code with same rules, staged rollouts across cells. Not one giant root module.

**Q: How do you guarantee the same artifact everywhere?** Build once, promote by **digest**; replicate images + signatures/SBOM to each registry; admission policy verifies signature and digest; GitOps stores digest per cell; dashboard shows version skew.

**Q: How do you do DR across clouds?** Pilot light: replicated data (logical replication/WAL/backups copied cross-cloud, encrypted & immutable), small standby cluster with same GitOps state, images pre-replicated, automated runbook to promote data and shift tenant routing. We rejected active-active because cross-cloud synchronous consistency would add latency/complexity and violate the "no cross-cloud sync" principle. Measured RTO/RPO in quarterly drills.

**Q: How do you monitor across clouds without cross-cloud failure coupling?** Local Prometheus/Thanos and alert evaluation in each cell; global view by federated read-only query; OTel schema consistency; external synthetic checks; Dynatrace per cell; alert path independent of cross-cloud links; regional telemetry for residency.

**Q: Networking between clouds – what and why?** Private connectivity only for management, replication, and DR – not for request-path traffic. HA VPN with BGP initially; dedicated interconnect via colo when volume justifies. Non-overlapping CIDRs from IPAM; DNS forwarders; strict egress policies; watch egress costs.

**Q: Data egress costs – how controlled?** Keep traffic within the cell, async cross-cloud only, compress/batch replication, regional analytics landing zones, budgets and alerts on egress SKUs, review top talkers monthly.

**Q: How did you handle compliance/residency?** Tenant-to-cell pinning, regional data stores and telemetry pipelines, customer-managed keys per cell, PII scrubbing, per-cloud policy parity (SCP/Azure Policy/Org Policy), audit evidence per cell.

**Q: How do you decide when to add or retire a cell?** Business case (revenue, residency, latency), cost per cell from FOCUS dashboards, utilisation, operational risk. Quarterly "should this cell exist?" review.

**Q: What would you do differently?** Define contract modules and conformance tests before building cells; start with a smaller approved service menu; invest earlier in cost normalisation (FOCUS) and in the `plat` CLI; involve legal/compliance at the start for residency flows; consider Crossplane/Cluster API if fleet grows large.

**Q: When would you NOT do multi-cloud?** If the only reason is "avoid lock-in" in the abstract, if team is small, if workloads depend on deep provider-specific services, or if multi-region on one provider meets the availability and compliance needs. Lock-in is a risk to manage with portable skills (K8s, Terraform, OTel, Postgres), not always a reason to run everywhere.

---

# Common cross-questions across all 4 platform projects

**Q: What was YOUR role?** Use ownership verbs: "I defined the platform roadmap with engineering leads, designed the tenancy model and ApplicationSet-based add-on delivery, wrote the Terraform cluster/landing-zone modules, built the Backstage templates with two engineers, and led migrations/enablement."

**Q: Hardest problem?** Pick one story: *low adoption of IDP* (product problem), *webhook outage blocking deploys* (platform reliability), or *SCP blocking pipelines / CIDR overlap* (foundation). Tell it as symptom → hypothesis → evidence → fix → prevention.

**Q: How do you decide build vs buy vs adopt open source?** Evaluate: differentiation (don't build commodity), total cost incl. operations, team skills, integration, lock-in, time-to-value, security/compliance. Example: buy managed (EKS/AKS/GKE, managed Postgres), adopt OSS (ArgoCD, Kyverno, Backstage) where we need flexibility, build only glue and golden paths that encode our standards.

**Q: How do you handle migrations of teams?** Waves, design partners first, tooling to automate conversion, dual-run, clear deadlines + support, measure progress, decommission old paths to avoid permanent dual maintenance.

**Q: How do you balance standardisation and autonomy?** Paved road + escape hatches; standardise what's undifferentiated (security, CI, runtime), allow choice where it matters for product; RFC process to promote patterns.

**Q: How do you keep the platform reliable?** Platform SLOs and error budget, HA components, progressive rollouts of platform changes (rings), chaos tests of critical components (webhooks, DNS, ArgoCD), on-call, runbooks, no hard runtime dependency of production on portal.

**Q: How do you manage platform team capacity / roadmap?** Treat as product backlog: user research, impact vs effort, platform OKRs, capacity reserved for support (e.g., 20 %), reduce toil, communicate roadmap, sunset unused features.

**Q: Security by default – examples?** Restricted PSA, signed images, default-deny network, OIDC short-lived credentials, SCP preventive controls, encryption defaults in modules, secrets via external store, central logging, least-privilege roles.

**Q: Multi-cloud – why and how without lowest-common-denominator?** Reasons: acquisitions, data/AI services, customer requirements, resilience. Standardise the *interface* (K8s API, Terraform module contracts, OIDC identity, observability stack, policy-as-code) and use native services where they add value (managed DB, queue) behind module abstractions; be honest about the extra cost/complexity.

---

# How to present these in an interview

1. **Start with the customer pain and a number** ("new service took 3 weeks; 6 tickets").
2. **State the product approach**: personas, TVP, design partners, adoption metrics.
3. **Draw the architecture in 5–6 boxes**; explain *why* each choice and what alternative you rejected (Backstage vs SaaS portal, shared vs per-team clusters, Terraform vs Crossplane, AFT vs custom).
4. **Tell 2–3 issues in detail** (symptom → diagnosis → fix → prevention): this is the proof of hands-on depth.
5. **Close with outcomes and what you'd do next.**
6. If you didn't own a part: "My team did X; I owned Y; here's how X worked." Honesty + clear reasoning beats bluffing.

> Reminder: adapt numbers to your real experience, and remove anything you cannot explain in depth. For every tool named (Backstage, Karpenter, Kyverno, AFT, ALZ...), be ready for: *why this one, how it works, what failed, what you would change.*
