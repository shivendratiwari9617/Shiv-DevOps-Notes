# Platform Engineering — Design Problems: Revision Notes

**Scope:** Section 3 (Platform Engineering) → Design problems: D1 Multi-tenant Kubernetes platform · D2 Internal developer portal · D3 Self-service provisioning · D4 GPU / ML platform.
**Format per problem:** **Say it in the interview** (a spoken walkthrough) → **Requirements and SLOs** → **Estimates** → **Architecture** → **Failure modes** → **Operations and product** → **Trade-offs** → **Snippets** → **Follow-ups**.
**Verification:** tool facts and YAML marked *verified* come from official docs (see `Platform_Concepts_Revision_Notes.md` for source links). Numbers in estimates are **illustrative assumptions**; always state your own. Items marked **(general knowledge)** are standard practice not re-verified here.

**Answer order for any design round (from the SRE notes, adapted for platforms):**
1. Clarify users, journeys, scale, and SLOs. 2. Estimate. 3. Design. 4. Failure deep dive ("what if it is down, slow, or wrong?"). 5. Operations: upgrades, observability, cost. 6. Product: adoption and metrics. 7. Trade-offs and what to build first.

**Platform-specific reminders (what product-company interviewers listen for):**
- Name the **users** and their top journeys before drawing boxes.
- Give the **platform itself SLOs** and say what happens when the platform is down (production traffic must not depend on it).
- Mention **adoption, escape hatches, deprecation, and feedback loops**, not only components.

---

## D1. Multi-Tenant Kubernetes Platform

### Say it in the interview
"I'd first confirm who the tenants are: trusted internal teams or untrusted customers. Assume about 30 internal teams and 150 services. For trusted teams I'd run a **fleet of managed clusters** split by environment and region, with a **namespace per team per environment**, plus guardrails: RBAC tied to our identity provider, ResourceQuota, default-deny network policy, Pod Security levels, and admission policies. Everything is declared in Git and applied by Argo CD, and onboarding a team is a pull request that generates its namespaces and policies. Nodes come from Karpenter pools; ingress is Gateway API; cost is allocated by team labels. I'd keep clusters disposable so a bad cluster can be rebuilt from Git, and I'd run an upgrade train because Kubernetes minor versions go out of support about 14 months after release."

### Requirements and SLOs (illustrative)
- Onboard a new team in under 1 hour with no tickets; create a new service namespace in minutes.
- Tenant isolation: one team cannot read another's secrets or traffic, or starve it of resources.
- Platform SLOs: Kubernetes API availability 99.95% (managed control plane), deployment pipeline 99.9%, node provisioning p95 under 5 minutes.
- Compliance: audit logs, least privilege, encryption.

### Estimates (illustrative)
- 150 services × ~6 pods × 3 environments ≈ 2,700 pods; at ~30 pods/node ≈ 90 nodes plus headroom → about 120 nodes across clusters.
- This is far below upstream scale limits **(general knowledge)**, so the constraint is isolation and operations, not size.
- Quota example per team: 20 CPU request / 64 GiB request, 100 pods (tuned from actual usage).

### Architecture
```
           Git (platform repo + team repos)
                     |
              Argo CD (ApplicationSets)
        ________________|_________________
       |            |            |        |
   dev-us      stg-us       prod-us   prod-eu   (cluster per env/region)
   [Gateway API] [Karpenter NodePools] [Kyverno/VAP] [OpenCost] [External Secrets]
   ns: team-a-prod  ns: team-b-prod ... (quota, netpol, PSA, RBAC from IdP groups)
```
- **Isolation model (verified):** namespace per tenant is well supported with negligible overhead but does not isolate cluster-scoped resources (CRDs, StorageClasses, webhooks); a virtual control plane or dedicated cluster isolates more at higher cost. For trusted teams: namespaces + guardrails. For sensitive or untrusted tenants: dedicated cluster or node pool with sandboxing.
- **Tenant bundle (generated per team):** Namespace with `pod-security.kubernetes.io/enforce: restricted`, ResourceQuota, default-deny NetworkPolicy (allow DNS), RoleBindings to IdP groups, cost labels, and a ServiceAccount for workload identity.
- **Delivery:** Argo CD ApplicationSet (verified generators: List, Cluster, Git, Matrix, ...) fans platform add-ons and tenant bundles out to every cluster; team apps live in team repos.
- **Nodes:** Karpenter `NodePool` per workload class (general, spot-tolerant batch, dedicated for heavy tenants) with taints; consolidation enabled with disruption budgets.
- **Traffic:** Gateway API Gateways owned by the platform; teams attach HTTPRoutes (`allowedRoutes` controls cross-namespace attachment).
- **Policy:** ValidatingAdmissionPolicy or Kyverno for required labels, no privileged containers, approved registries; audit first, then enforce.
- **Secrets and identity:** External Secrets or CSI from a secrets manager; workload identity federation for cloud access (no static keys).
- **Observability and cost:** per-cluster metrics/logs/traces with tenant labels; OpenCost for allocation by namespace and label.

### Failure modes and mitigations
| Failure | Impact | Mitigation |
|---|---|---|
| Admission webhook down with fail-closed | No pod creation | HA webhooks, timeouts, exclude system namespaces, prefer built-in VAP for simple rules |
| One tenant exhausts shared resources | Noisy neighbour | Quotas, LimitRange defaults, priority classes, dedicated node pool |
| Bad platform add-on rollout | Fleet-wide issue | Staged rollout: dev, one prod cluster, then the rest; automatic pause on SLO burn |
| Cluster control-plane or etcd trouble | Cannot deploy or scale; running pods continue | Managed control plane, cluster-as-cattle rebuild from Git, no runtime dependency on the API server |
| Upgrade breaks workloads | Outage | Deprecated-API checks, staging soak, PDBs, wave rollout, rollback plan (EKS allows rollback of in-place upgrades within 7 days) |
| Missing cost labels | Cost not attributable | Policy requires labels; reject or warn |
| Cross-tenant data access | Security incident | Default-deny netpol, RBAC least privilege, namespace-scoped secrets, audit logs |

### Operations and product
- **Upgrade train (verified windows):** upstream supports roughly the last three minor releases with about 14 months of patches each; EKS standard support is 14 months, then 12 months of paid extended support. Keep a calendar and upgrade continuously.
- **Platform SLOs and on-call:** the platform team is on-call; blameless reviews of platform incidents.
- **Product metrics:** time to onboard a team, % workloads on the golden path, policy violations trend, NPS, cost per team, deploy lead time.
- **Adoption:** pilot with 2 teams, publish migration guides, retire the old environment on a date.

### Trade-offs
- **Namespaces vs vClusters vs clusters:** isolation vs cost vs operational load.
- **Few large clusters vs many small:** larger clusters mean higher efficiency and larger blast radius; smaller clusters limit blast radius at higher overhead. A common compromise is cluster per environment and region, with a cell approach for critical workloads.
- **Self-managed vs managed control plane:** managed reduces toil but limits control.

### Snippets (verified building blocks)
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef: {group: karpenter.k8s.aws, kind: EC2NodeClass, name: default}
      expireAfter: 720h
      requirements:
      - {key: "karpenter.sh/capacity-type", operator: In, values: ["spot","on-demand"]}
      - {key: "kubernetes.io/arch", operator: In, values: ["arm64","amd64"]}
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
    - nodes: 10%
    - {schedule: "0 9 * * mon-fri", duration: 8h, nodes: "0"}   # no voluntary disruption in business hours
  limits: {cpu: "1000", memory: 1000Gi}
```
Tenant namespace with Pod Security labels, ResourceQuota, and default-deny policy: see `Platform_Concepts_Revision_Notes.md` G5.

### Follow-ups
- **"A team needs its own CRDs and operators. What do you do?"** "Namespaces cannot isolate CRDs, so I would give them a virtual control plane or a dedicated cluster, depending on isolation and cost."
- **"How do you prevent one team's bad deploy from affecting others?"** "Quotas and priorities for resources, network policy for traffic, PDBs and topology spread for availability, and for the platform itself staged rollouts with automatic pause."
- **"How would you handle a regulated tenant?"** "Dedicated cluster or node pool, stricter policies, encryption with customer-controlled keys, separate audit trail, and documented controls."

---

## D2. Internal Developer Portal

### Say it in the interview
"I'd start with the developer journeys: find a service and its owner, create a new service, see its deploys and health, and read its docs. For a 300-engineer company I'd build on **Backstage**: the software catalog fed automatically from `catalog-info.yaml` files in repos, software templates for scaffolding, and TechDocs. Critically, the portal is a **front door, not a dependency**: every action must also be possible through Git or CLI, so a portal outage never blocks a production deploy. The hard problem isn't the UI, it's **data quality**: ownership, lifecycle, and dependencies must stay current, so I'd auto-register from templates, require owners, and show scorecards."

### Requirements and SLOs (illustrative)
- Catalog of about 150 services plus APIs, resources, teams (several thousand entities); page loads under 2 seconds p95; SSO; permissions.
- Portal availability 99.9%, but **not on the production critical path**.
- Support top journeys: discover, create, deploy/status, docs, on-call info.

### Estimates (illustrative)
- 300 users, ~100 weekly active; modest traffic, so a small Postgres-backed deployment suffices; catalog refresh cadence minutes.
- Entity count: 150 components + APIs + resources + users and groups, a few thousand total.

### Architecture
```
Developers --SSO(OIDC)--> Backstage (frontend + backend plugins) --> PostgreSQL
                               |         |            |
                    catalog providers  scaffolder   TechDocs (built in CI, stored in object storage)
                    (discover catalog-info.yaml     actions -> GitHub / Argo CD / Crossplane APIs
                     in repos)
Plugins: CI status, Argo CD, on-call, cost, SLOs, scorecards
```
- **Catalog (verified):** descriptors named `catalog-info.yaml` (`apiVersion: backstage.io/v1alpha1`; kinds include Component, API, System, Domain, Resource, Group, User, Template, Location); `spec.owner` and `lifecycle` give ownership and maturity.
- **Scaffolder (verified):** `scaffolder.backstage.io/v1beta3` Template; steps like `fetch:template`, `publish:github`, `catalog:register` create a repo with CI and register it.
- **TechDocs (verified):** docs-like-code built from Markdown beside the code.
- **Integrations:** CI/CD status, Argo CD deployments, incident and on-call tools, cost, and SLO dashboards, linked per component.

### Failure modes and mitigations
| Failure | Impact | Mitigation |
|---|---|---|
| Portal down | Lost convenience only | Keep Git and CLI paths; do not put the portal on the deploy path; status page |
| Stale or missing catalog data | Trust erodes | Auto-register at creation, require owner, nightly validation, scorecards, alert on orphans after reorgs |
| Plugin sprawl | Maintenance burden, slow upgrades | Curate plugins, own a small core set, version pin, test upgrades |
| Scaffolder action fails midway | Half-created repo or resources | Idempotent steps, clear error output, cleanup action, retry |
| Overbroad permissions | Wrong people create or change things | Permission framework, scoped tokens, audit log |
| Catalog provider rate limits (SCM API) | Slow ingestion | Back-off, caching, webhooks instead of polling where possible |

### Operations and product
- **Metrics:** weekly active users, % of services in the catalog with a valid owner, template usage, time-to-first-deploy, search success, NPS.
- **Adoption:** start with the catalog and one template; add scorecards that teams care about (for example SLO defined, on-call set, docs present); hold office hours.
- **Ownership:** the platform team owns the portal as a product, with a roadmap and support SLOs.
- **Caution:** Backstage is a framework needing engineering investment; compare with managed portals based on team capacity.

### Trade-offs
- **Build on Backstage vs buy a managed portal:** flexibility and ecosystem vs ongoing engineering cost.
- **Few curated plugins vs many integrations:** simpler upgrades vs coverage.
- **Strict catalog requirements vs low friction:** data quality vs adoption; solve with automation.

### Snippets (verified)
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: artist-web
  description: The place to be, for great artists
  tags: [java]
spec:
  type: website
  lifecycle: production
  owner: artist-relations-team
  system: public-websites
```
Template example: see `Platform_Concepts_Revision_Notes.md` N1.

### Follow-ups
- **"How do you keep the catalog accurate?"** "Generate entries from templates so they exist on day one, enforce an owner, validate descriptors in CI, auto-discover repos, and flag orphaned or stale entities with scorecards and reminders."
- **"What if the portal is down during an incident?"** "Nothing critical depends on it: runbooks, dashboards, and deploys are reachable directly, and the on-call tool is separate."
- **"How would you show the portal's value?"** "Time-to-first-deploy, onboarding time, number of services with owners and docs, and developer satisfaction before and after."

---

## D3. Self-Service Provisioning (Databases, Queues, Environments)

### Say it in the interview
"I'd give developers a small, opinionated API, for example `Database` with `tier` and `env`, reachable by pull request or portal form. Behind it, a **control plane such as Crossplane** (or a Terraform pipeline) provisions the resource with encryption, backups, network isolation, tags, and monitoring baked in. **Policy** checks the request, **quotas** and cost guardrails prevent runaway spend, and the connection secret is delivered through the secrets manager. The request is **asynchronous and idempotent** with visible status, so retries never create duplicates and developers always know where it is. Most requests complete without a human; only risky tiers need approval."

### Requirements and SLOs (illustrative)
- Fulfilment p95 within a target dominated by the cloud provider's provisioning time (for example minutes for a managed database); success rate 99%+; zero manual steps for standard tiers.
- Secure by default, auditable, cost-attributed, easy to delete.

### Estimates (illustrative)
- 50 requests/day across databases, queues, buckets; peak bursts at sprint starts; cloud API rate limits matter more than platform throughput.

### Architecture
```
Request (PR / portal / API) -> validation + policy -> control plane (Crossplane XR or Terraform job)
    -> composition: cloud resources + security defaults + tags + monitoring
    -> secret to secrets manager -> status/conditions back to requester -> catalog registration
```
- **Crossplane model (verified, v2):** an **XRD** defines the API (`apiextensions.crossplane.io/v2`, `scope: Namespaced` by default); a **Composition** is a pipeline of functions (`mode: Pipeline`); developers create namespaced composite resources. Claims are not used for v2 namespaced XRs. Crossplane is CNCF graduated.
- **Terraform alternative:** a module per capability, plan in CI, saved plan applied by a pipeline identity, remote state with locking, per-team state to limit blast radius (see DevOps notes).
- **Account/project strategy:** account per team or environment for blast-radius and billing isolation **(general knowledge)**.
- **Delivery of outputs:** connection details through a secrets manager (not email or chat); workload identity for access.
- **Lifecycle:** TTL and ownership on ephemeral resources; deletion protection for production data stores; scheduled drift reports.

### Failure modes and mitigations
| Failure | Impact | Mitigation |
|---|---|---|
| Partial provisioning | Orphaned resources, cost | Idempotent reconcile, status conditions, garbage collection, owner tags, cleanup jobs |
| Cloud API throttling or quota exhaustion | Slow or failed requests | Rate limiting and retries with backoff, queueing, quota monitoring, multiple accounts |
| Bad composition or module release | Wrong config for new requests | Versioned compositions, staged rollout, tests, only new requests use new versions |
| Provider or controller outage | Requests stall; existing resources keep running | HA controllers, alerts on reconcile errors, status page |
| Drift from manual console changes | Config deviation | Continuous reconcile (Crossplane) or scheduled refresh-only plans (Terraform), restrict console writes |
| Accidental deletion | Data loss | Deletion protection, `prevent_destroy`, backups, approval for production deletes |
| Runaway cost | Budget overrun | Tier limits, quotas, budgets and alerts, TTL for non-prod |

### Operations and product
- **Metrics:** request-to-fulfilment latency, % fully automated, failure rate by cause, orphaned resource count, cost per tier, satisfaction.
- **Experience:** one clear status view; actionable errors; examples for each tier; escape hatch (request a custom shape via review).
- **Governance without tickets:** policy as code, quotas, tagging enforcement; approvals only for high-risk tiers.
- **Deprecation:** version APIs; migrate users to new compositions with automated PRs.

### Trade-offs
- **Crossplane vs Terraform pipeline:** continuous reconciliation and Kubernetes-native API vs mature ecosystem and simpler mental model for many teams.
- **Fewer, opinionated tiers vs flexibility:** safety and speed vs coverage; add options only when demand is proven.
- **Sync vs async API:** simple UX vs reliability for long-running operations (choose async).

### Snippets (verified shapes; *composed* instance)
```yaml
# XRD (verified, Crossplane v2)
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: apps.example.crossplane.io
spec:
  scope: Namespaced
  group: example.crossplane.io
  names: {kind: App, plural: apps}
  versions:
  - name: v1
    served: true
    referenceable: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              image: {type: string}
            required: [image]
```
```yaml
# what a developer submits (composed)
apiVersion: example.crossplane.io/v1
kind: App
metadata:
  name: my-app
  namespace: team-a
spec:
  image: ghcr.io/acme/app:1.2.3
```

### Follow-ups
- **"How do you make provisioning idempotent?"** "Use declarative resources reconciled by a controller, or Terraform with state, and deterministic names/ownership tags; for an HTTP API, require idempotency keys and return an operation resource."
- **"How do you stop orphaned cloud resources?"** "Owner and TTL tags, reconciliation that deletes when the claim is deleted, periodic scans for untagged or ownerless resources, and cost reports by owner."
- **"A composition change broke new databases. What now?"** "Roll back the composition version, fix forward with tests, and use versioned, staged rollouts so only new requests use the new version."

---

## D4. GPU / ML Platform

### Say it in the interview
"The core problem is that GPUs are scarce, expensive, and slow to provision, so the platform is about **fair sharing, high utilization, and reliability**. For training and batch jobs I'd use Kubernetes with GPU node pools and **Kueue** for quota and queueing: each team gets a ClusterQueue with a nominal quota, teams in a cohort can borrow idle capacity, and preemption returns it when the owner needs it. For serving I'd use **KServe** in standard mode for GPU workloads, with autoscaling on queue depth and warm replicas to hide model load time. I'd track GPU utilization and cost per job and per token, and I'd checkpoint training so node failures don't lose days of work."

### Requirements and SLOs (illustrative)
- 40 ML engineers; ~200 GPUs mixed across training and inference; multiple teams with different priorities.
- Training: high-priority job queue wait p90 under 30 minutes; jobs survive node failures via checkpoints.
- Inference: availability 99.9% and per-model p99 latency targets; safe model rollout and rollback.
- Cost: target GPU utilization above 60–70%; cost visibility per team.

### Estimates (illustrative)
- If a GPU costs $X/hour, 200 GPUs at 40% utilization wastes 120 GPU-equivalents; raising utilization to 65% is worth more than most other optimisations.
- Model load: multi-GB weights can take minutes to pull and load, so autoscaling alone cannot absorb spikes; warm replicas required.

### Architecture
```
ML engineers -> portal/CLI/notebooks -> submit job (labelled with queue) -> Kueue (admit/queue/preempt)
                                              |                              |
                                      GPU node pools (Karpenter or managed)  Kubeflow/Ray/JobSet/plain Jobs
Serving: KServe InferenceService (standard mode, GPU) <- model registry <- artifact store (object storage)
Cross-cutting: monitoring (GPU util), cost allocation, data access, identity, policy
```
- **Kueue (verified):** ResourceFlavor (maps to node labels, for example GPU models); ClusterQueue with `nominalQuota`, `borrowingLimit`, `lendingLimit`; cohorts for borrowing; LocalQueue per team namespace; Workloads created per job; StrictFIFO or BestEffortFIFO; preemption by priority and for cohort members over their nominal quota; fair sharing; integrations with Kubeflow training jobs, RayJob, JobSet, and Pods. It does **not** replace the scheduler or autoscaler.
- **KServe (verified):** `serving.kserve.io/v1beta1` InferenceService; **standard (raw Deployment) mode** for full resource control and GPU/production use; **serverless (Knative) mode** for scale-to-zero and bursty predictive traffic; HPA and optional KEDA for autoscaling in standard mode.
- **Node provisioning:** Karpenter provisions right-sized nodes directly and consolidates (verified behaviour); use taints so only GPU workloads land on GPU nodes; pair with Kueue so jobs wait for quota instead of triggering unlimited node creation.
- **GPU sharing (general knowledge):** whole-GPU allocation via the device plugin (`nvidia.com/gpu`); sharing through time-slicing or hardware partitioning (such as MIG) with different isolation guarantees.
- **Data and storage:** object store for datasets and checkpoints, a caching layer for hot data, and high-throughput networking for distributed training **(general knowledge)**.
- **Governance:** quotas per team, priorities for production inference over experiments, namespace isolation, workload identity for data access, audit.

### Failure modes and mitigations
| Failure | Impact | Mitigation |
|---|---|---|
| GPU node failure mid-training | Lost progress | Periodic checkpoints, automatic retries, resume from last checkpoint |
| Fragmentation (jobs need 8 GPUs but free GPUs are scattered) | Long queues despite free capacity | Gang scheduling via the queueing layer, bin-packing, topology-aware placement, right-sized jobs |
| Preemption thrash | Wasted compute | Priority tiers, minimum runtime, checkpoint-aware preemption, borrowing limits |
| Slow inference cold start | Latency spikes during scale-up | Warm replicas, pre-pulled images and weights, scale on queue depth, scheduled pre-scaling |
| Noisy neighbour on shared GPUs | Unpredictable latency | Dedicated GPUs for latency-critical models; use hardware partitioning where isolation is needed |
| Quota unfairness | Team conflict | Cohorts with borrowing and preemption, visible dashboards, periodic quota review |
| Bad model rollout | Quality or latency regression | Shadow/canary traffic, eval gates, automatic rollback, versioned models |
| Capacity shortage (cloud GPU supply) | Jobs wait | Multiple regions or instance types, reservations for baseline, spot for fault-tolerant batch |

### Operations and product
- **Metrics:** GPU utilization (for example from DCGM exporter **(general knowledge)**), queue wait time per priority, job success rate, preemption count, cost per training run and per 1,000 inferences or per token, model rollout failure rate.
- **User experience:** one command or portal action to submit a job with a template; clear queue position and reasons for waiting; notebooks and reproducible environments.
- **Adoption:** start with one team's workloads; provide templates for training and serving; show cost savings and shorter queue times.
- **Cost governance:** showback per team; idle detection and auto-shutdown for notebooks; spot for tolerant jobs.

### Trade-offs
- **Reserved vs on-demand vs spot GPUs:** reliability and price vs flexibility.
- **Shared cluster with quotas vs dedicated per team:** utilization vs isolation and simplicity.
- **KServe standard vs serverless mode:** control and GPU suitability vs scale-to-zero economics.
- **Whole GPU vs sharing:** isolation and predictability vs utilization.

### Snippets (verified shape; GPU adaptation *composed*)
```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: gpu-flavor
  # nodeLabels would select the GPU node pool here
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: team-ml
spec:
  namespaceSelector: {}
  resourceGroups:
  - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
    flavors:
    - name: gpu-flavor
      resources:
      - {name: cpu, nominalQuota: 256}
      - {name: memory, nominalQuota: 2048Gi}
      - {name: nvidia.com/gpu, nominalQuota: 16}
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  namespace: team-ml
  name: train
spec:
  clusterQueue: team-ml
```
A job joins with the label `kueue.x-k8s.io/queue-name: train`. The Kueue docs use `foo.com/gpu` as the example GPU resource name; with NVIDIA's device plugin the resource is `nvidia.com/gpu`.

```yaml
apiVersion: "serving.kserve.io/v1beta1"
kind: "InferenceService"
metadata:
  name: "sklearn-iris"
  namespace: kserve-test
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
```

### Follow-ups
- **"Two teams fight over GPUs. How do you design fairness?"** "Per-team ClusterQueues in a shared cohort, nominal quotas that sum to capacity, borrowing of idle quota, preemption of borrowed capacity when the owner needs it back, priority tiers (production inference above experiments), and dashboards so everyone sees quotas and wait times."
- **"How do you improve GPU utilization?"** "Right-size jobs, gang schedule to avoid fragmentation, queue batch work to fill gaps, use spot for fault-tolerant work with checkpoints, shut down idle notebooks, and measure utilization per team."
- **"How do you roll out a new model safely?"** "Offline evals, shadow or canary traffic on a small share, compare quality, latency, and cost to baseline, automatic rollback, and versioned artifacts. Treat model and prompt changes like deploys."
- **"What fails first at scale?"** "GPU supply and queue fairness, then data throughput and cold-start latency; node failures need checkpointing from day one."
