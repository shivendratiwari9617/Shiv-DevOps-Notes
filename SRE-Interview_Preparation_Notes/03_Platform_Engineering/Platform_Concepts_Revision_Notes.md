# Platform Engineering — Concepts: Revision Notes

**Scope:** Section 3 (Platform Engineering) → Concepts: Core (5), Growing (7), Niche (5).
**Format per topic:** **Say it in the interview** (spoken, first person) → **How it works** (mechanics, defaults, limits) → **Hands-on** (real YAML / commands) → **Follow-ups** (spoken answers) → **Gotchas** → **Sources**.

**Verification policy**
- Tool and framework facts below were checked against official docs / primary sources on 2026-12-12 (links per topic).
- Examples labelled *composed* are my own, built only from verified syntax.
- Parts marked **(general knowledge)** are widely accepted practice that I did not re-verify in this session (service-mesh internals, API design guidance, GPU device plugins). Check them against current docs before quoting exact numbers.
- Not verified at the source: Gartner's "80% by 2026" claim (Gartner pages were blocked; it is repeated by Microsoft Learn), State of Platform Engineering survey statistics, Karpenter's and Kueue's CNCF maturity level.

| Tier | # | Topic |
|---|---|---|
| Core | C1 | Platform engineering as a function |
| Core | C2 | Kubernetes as a platform |
| Core | C3 | Self-service infrastructure |
| Core | C4 | Platform as a product |
| Core | C5 | Developer experience and developer productivity |
| Growing | G1 | Internal developer platform and golden paths |
| Growing | G2 | AI / ML platform and GPU scheduling |
| Growing | G3 | Service mesh and Gateway API |
| Growing | G4 | FinOps: cost visibility per team |
| Growing | G5 | Multi-tenancy |
| Growing | G6 | Policy and guardrails |
| Growing | G7 | Migration programs |
| Niche | N1 | Backstage developer portal |
| Niche | N2 | Crossplane |
| Niche | N3 | Cilium and eBPF |
| Niche | N4 | Workload identity and SPIFFE/SPIRE |
| Niche | N5 | API design for platform interfaces |

---

# PART A — CORE

## C1. Platform Engineering as a Function

### Say it in the interview
"Platform engineering is building and running an internal platform, a set of self-service capabilities like environments, CI/CD, observability, and secrets, so product teams can ship without becoming infrastructure experts. The point is to **reduce cognitive load and coordination cost** for stream-aligned product teams. The CNCF defines a platform as an integrated collection of capabilities defined and presented according to the needs of its users. DORA's 2025 data shows how mainstream this is: about 90% of organizations report using an internal platform and 76% have dedicated platform teams. But platform quality matters: DORA found that with a high-quality platform the effect of AI adoption on organizational performance is strongly positive, and with a poor one it is negligible. So I treat the platform as a product with users, a roadmap, and adoption metrics, not as a ticket queue."

### How it works
- **Definitions (verified):**
  - CNCF: "A platform for cloud-native computing is an integrated collection of capabilities defined and presented according to the needs of the platform's users." It is "the thinnest reasonable layer"; a platform could even start as "a wiki page".
  - Fowler/Bottcher (2018): "A digital platform is a foundation of self-service APIs, tools, services, knowledge and support which are arranged as a compelling internal product." Autonomous teams use it to deliver features faster with reduced coordination; "You build it, you run it" is the mantra.
- **Where it sits (Team Topologies):** four team types: stream-aligned, enabling, complicated-subsystem, **platform**. The platform team provides "a compelling internal product to accelerate delivery by stream-aligned teams". Three interaction modes: **collaboration**, **X-as-a-Service**, **facilitation**. A healthy platform is consumed mostly as X-as-a-Service; collaboration is used while discovering new capabilities.
- **CNCF capability domains (13):** web portals, APIs/CLIs, golden-path templates and docs, build/test automation, deliver/verify automation, development environments, observability (including costs), infrastructure, data, messaging, identity and secrets, security, artifact storage.
- **Why it exists:** without it each team re-solves CI, cluster setup, and compliance, which causes fragmentation and "rumour-driven development" (Spotify's phrase for engineers learning how to build things from hallway rumours).
- **What platform teams do:** research user needs and plan a roadmap, market and evangelise the platform, and manage interfaces (portals, APIs, docs, templates, CLIs).
- **Risk (DORA 2024):** internal platforms improved individual productivity, team performance, and organisational performance, **but** can lead to decreased change stability and throughput if implemented without developer independence and user-centred design.

### Hands-on
Quick self-check of whether a "platform" is real, using verified CNCF measurement categories:
| Category | Example measures |
|---|---|
| User satisfaction and productivity | active users, retention, NPS, SPACE survey |
| Organisational efficiency | request-to-fulfilment latency, time to deploy a new service, time for a new user's first change |
| Product and feature delivery | the four DORA metrics |

### Follow-ups
- **"Platform team vs DevOps team vs SRE?"** "DevOps is a culture and set of practices. SRE owns reliability of production services using SLOs and error budgets. A platform team builds an internal product, the paved road, that makes the right way the easy way. In practice they overlap; the platform team's customer is the developer, and its success metric is adoption and developer outcomes."
- **"How do you prevent the platform from becoming a bottleneck?"** "Self-service first, no ticket queue for common paths; X-as-a-Service interaction with clear APIs; collaboration only for new capabilities; and a thin, optional, composable platform so teams that need something different can opt out, taking on the extra responsibility."
- **"What if adoption is low?"** "I treat it as product feedback, not a mandate problem. CNCF's white paper warns that platform teams that release without feedback or rely on top-down mandates 'are almost certain to find resistance and resentment'. I interview users, find the friction, and fix the top reasons they avoid it."

### Gotchas
- Calling an infrastructure team a "platform team" without a product mindset, roadmap, or user feedback.
- Building the platform for the platform team's tastes, not the users' journeys.
- Mandating adoption instead of earning it.

**Sources:** [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · [DORA platform engineering capability](https://dora.dev/capabilities/platform-engineering/) · [DORA 2025 announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) · [DORA 2024 report](https://dora.dev/research/2024/dora-report/) · [Team Topologies key concepts](https://teamtopologies.com/key-concepts) · [Fowler: What I talk about when I talk about platforms](https://martinfowler.com/articles/talk-about-platforms.html)

---

## C2. Kubernetes as a Platform

### Say it in the interview
"Kubernetes is not the platform; it's the foundation I build the platform on. Its strength is the declarative API and controller pattern: users declare desired state and controllers reconcile it, and I can extend it with CRDs and operators to expose higher-level abstractions like 'a database' or 'an app'. As a platform owner I think in two planes: the **control plane**, which decides and changes things, and the **data plane**, which carries user traffic. My job is to run clusters reliably, upgrade them without downtime on a predictable cadence, give tenants safe isolation, and hide Kubernetes complexity behind golden paths so most developers never write raw YAML."

### How it works
- **Control plane:** API server, etcd (state), scheduler, controller manager. **Data plane:** kubelet, container runtime, kube-proxy or an eBPF replacement, running pods. If the control plane is down, existing pods keep running, but you cannot create, scale, or heal anything. That is why you keep control-plane dependencies off the request path.
- **Controller pattern:** a loop observes actual state, compares with desired state, and acts. CRDs plus controllers (**operators**) let a platform add new APIs.
- **Support and upgrades (verified):**
  - Upstream Kubernetes keeps roughly the last **three minor releases**, and each minor gets patch support for about **14 months** (12 months standard plus a 2-month maintenance mode); patch releases are typically monthly.
  - **Amazon EKS:** a minor version is under standard support for the first **14 months** after release, then extended support for the next **12 months** (extra cost, on by default); after that the cluster is auto-upgraded. EKS says a minor release arrives about once every four months upstream; in-place upgrades can be rolled back within 7 days.
  - Consequence: if you do not upgrade, you pay or lose support. Platform teams therefore run an **upgrade train**: a standing, rehearsed process, not a project.
- **Ingress / traffic:** **Gateway API** (`gateway.networking.k8s.io/v1`) is the role-oriented successor to Ingress: GatewayClass (infrastructure provider), Gateway (cluster operator), Routes such as HTTPRoute (application developer). See G3.
- **Pod security:** Pod Security Admission (stable since Kubernetes 1.25) with levels `privileged`, `baseline`, `restricted`, set by namespace labels. See G5.

### Hands-on
**Zero-downtime upgrade checklist** (*composed*, standard practice):
1. Read release notes and check deprecated APIs in manifests (`kubectl get --raw /metrics` for deprecated-API usage metrics, or a scanner such as `pluto`).
2. Upgrade a non-production cluster first; run conformance and platform smoke tests.
3. Upgrade the control plane; then upgrade node groups in waves (surge new nodes, **cordon and drain** old ones).
4. Protect workloads with `PodDisruptionBudget` and `readiness` probes so drains respect availability.
5. Watch SLOs and error budgets during each wave; pause on burn.
6. Keep a rollback path (EKS allows rolling back an in-place upgrade within 7 days).

**Default-deny plus Pod Security on a namespace** (verified building blocks, combined *composed*):
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
```

### Follow-ups
- **"How do you upgrade 200 clusters?"** "Treat it as a pipeline: canary clusters first, then waves by risk, automated pre-checks for deprecated APIs and add-on compatibility, SLO-gated promotion, and automatic pause on error-budget burn. Clusters are cattle: upgrades are the same code path every time."
- **"What happens to workloads if etcd or the API server is down?"** "Running pods continue serving, since kubelets keep them running. What breaks is changes: no scheduling, scaling, deploys, or self-healing for new failures. So I keep autoscaling headroom and avoid designs where request serving calls the API server."
- **"When would you NOT use Kubernetes?"** "For small, simple, or highly bursty event-driven workloads where managed services or serverless give less operational burden; or when the team cannot staff the platform."

### Gotchas
- Exposing raw Kubernetes to every developer creates cognitive load, so abstract it.
- Skipping minor versions or running out of support forces expensive extended support.
- Admission webhooks that fail closed can block all pod creation during an outage; set a sensible `failurePolicy`, timeouts, and exclusions.

**Sources:** [Kubernetes patch releases](https://kubernetes.io/releases/patch-releases/) · [Kubernetes releases](https://kubernetes.io/releases/) · [EKS Kubernetes versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) · [Gateway API overview](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/) · [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)

---

## C3. Self-Service Infrastructure

### Say it in the interview
"Self-service means a developer can get what they need, a new service, a database, a queue, an environment, in minutes, through a portal, CLI, or a pull request, without filing a ticket. The key is that **guardrails are built in**: the request runs through templates and policy, so what they get is secure, compliant, tagged for cost, and observable by default. The platform team's job moves from doing the work to **building the API that does the work**. I measure it by request-to-fulfilment time and the share of requests completed without human intervention."

### How it works
- **Pattern:** request (portal form, PR, or API) → validation and policy → provisioning (IaC or a control-plane controller) → registration in the catalog (ownership, docs, cost tags) → outputs delivered (connection details via a secrets manager).
- **Two common implementations:**
  - **Template + pipeline:** a Backstage scaffolder template creates a repo from a skeleton, wires CI/CD, and registers the component in the catalog (see N1).
  - **Kubernetes-native control plane:** Crossplane lets developers declare a custom resource (for example an `App` or `Database`) and a Composition pipeline creates the cloud resources (see N2). Argo CD ApplicationSet can fan the result out to environments and clusters.
- **Design principles:** golden path by default; sensible, secure defaults; few inputs; idempotent; observable (every request has status and logs); clear feedback on outcome (DORA found "clear feedback on the outcome of my tasks" is the capability most correlated with a positive developer experience); escape hatch for special cases.
- **Governance without tickets:** policy as code (G6), quotas (G5), cost tags (G4).

### Hands-on
**Argo CD ApplicationSet** generating one app per cluster (verified syntax, condensed from the docs):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - list:
      elements:
      - {cluster: engineering-dev, url: https://1.2.3.4}
  template:
    metadata:
      name: '{{.cluster}}-guestbook'
    spec:
      project: my-project
      source:
        repoURL: https://github.com/infra-team/cluster-deployments.git
        targetRevision: HEAD
        path: 'guestbook/{{.cluster}}'
      destination:
        server: '{{.url}}'
        namespace: guestbook
```
Generators in the docs include List, Cluster, Git, Matrix, Merge, SCM Provider, Pull Request, Cluster Decision Resource, Plugin, and OCI; Matrix combines two generators' parameters.

### Follow-ups
- **"How do you let teams provision databases themselves safely?"** "A single, opinionated API for 'a Postgres database' with a few inputs (size tier, environment). Behind it, a composition applies encryption, backups, network isolation, tagging, and monitoring. Policy blocks anything outside the allowed shapes. They get the connection secret through the secrets manager, not by email."
- **"Terraform modules or Crossplane?"** "Terraform modules are mature and fit pipeline-driven workflows. Crossplane gives a continuously reconciled, Kubernetes-native API, so the platform is an API with drift correction. I'd choose by team skills and how much I want a control-plane model; many orgs combine them."
- **"How do you measure self-service?"** "Request-to-fulfilment latency, percentage of requests fulfilled with zero human touches, and time to a new engineer's first change."

### Gotchas
- A portal form that creates a ticket is not self-service.
- Too many inputs make the template a thin wrapper over raw cloud APIs.
- No clear status or errors; developers cannot tell why a request failed.

**Sources:** [Argo CD ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/) · [ApplicationSet generators](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators/) · [DORA platform engineering capability](https://dora.dev/capabilities/platform-engineering/)

---

## C4. Platform as a Product

### Say it in the interview
"Treating the platform as a product means developers are my customers, and I act like a product team: user research, a roadmap, a minimum viable platform, feedback loops, adoption and satisfaction metrics, and a willingness to deprecate things nobody uses. CNCF lists 'platform as a product' as the first attribute of a good platform and recommends including product managers from the start. DORA's guidance is the same: adopt a product-management mindset, map critical user journeys, start with a minimum viable platform, and shift cognitive load down. I'd rather ship the thinnest viable platform that solves a real pain and earn adoption than build a big platform nobody asked for."

### How it works
- **CNCF seven attributes of a platform (verified):** platform as a product; user experience; documentation and onboarding; self-service; reduced cognitive load; optional and composable; secure by default.
- **Product practices:** discovery interviews and shadowing; define critical user journeys (create a service, deploy, debug, get a database); a public roadmap; release notes; support channel with SLOs; **NPS or satisfaction surveys**; adoption funnel (aware → tried → active → retained).
- **Thinnest Viable Platform (Skelton):** "could be just a wiki page"; do not make it thicker than necessary.
- **CNCF Platform Engineering Maturity Model (verified):** five aspects, each evaluated independently, across four levels.

| Aspect | Provisional | Operational | Scalable | Optimizing |
|---|---|---|---|---|
| Investment | Voluntary or temporary | Dedicated team | As product | Enabled ecosystem |
| Adoption | Erratic | Extrinsic push | Intrinsic pull | Participatory |
| Interfaces | Custom processes | Standard tooling | Self-service solutions | Integrated services |
| Operations | By request | Centrally tracked | Centrally enabled | Managed services |
| Measurement | Ad hoc | Consistent collection | Insights | Quantitative and qualitative |

  Caveat from the paper: higher maturity needs more funding and people; "reaching the highest level should not be a goal in itself."
- **Product-company culture link:** Netflix describes its centralized tools as a **paved road**: "for a tool to be widely accepted, it must be compelling, add tremendous value, and reduce the overall cognitive load." Teams may choose alternatives but take on the added maintenance responsibility. (Spotify's golden path: the "opinionated and supported" path to build something.)
- **Evidence it works:** Spotify reported a 55% decrease in onboarding time (time until a new engineer's 10th pull request) after Backstage, across 280 engineering teams (their own 2020 announcement; vendor-reported, not independent).

### Hands-on
**Platform product one-pager** (*composed* template to bring to an interview):
```
Users: stream-aligned product teams (~120 engineers, 25 services)
Top journeys: create service, deploy to prod, get a database, debug an incident
Problem: new service takes ~2 weeks; 6 different CI setups
MVP (thinnest viable): service template + shared pipeline + default dashboards
Success metrics: time-to-first-deploy (14d -> 1d), % services on template, NPS, deploy frequency
Roadmap: Q1 template+CI, Q2 databases self-service, Q3 preview environments
Feedback: monthly office hours, quarterly survey, in-portal feedback button
Deprecation: old Jenkins jobs sunset with migration help by date X
```

### Follow-ups
- **"How do you decide what to build?"** "Interviews and data on top friction: ticket volume, onboarding time, incident causes, and DORA metrics. I prioritise by developers affected times pain, and by what unblocks other capabilities. I validate with a small pilot team before building broadly."
- **"Mandate or pull?"** "Pull. A mandate gets compliance and resentment. I make the platform the easiest path, and where there is a real security or compliance need I enforce it via guardrails, with a clear reason and migration help."
- **"How do you show impact to leadership?"** "Before and after on time-to-first-deploy, lead time, change failure rate, cost per service, and satisfaction, tied to business outcomes like faster launches."

### Gotchas
- No product manager and no user research.
- Measuring activity (features shipped) instead of adoption and outcomes.
- Cargo-culting Backstage as "the platform"; a portal without capabilities behind it is a facade.

**Sources:** [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · [CNCF Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/) · [DORA platform engineering capability](https://dora.dev/capabilities/platform-engineering/) · [Netflix: How We Build Code at Netflix](https://netflixtechblog.com/how-we-build-code-at-netflix-c5d9bd727f15) · [Spotify golden paths](https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem) · [Announcing Backstage](https://backstage.io/blog/2020/03/16/announcing-backstage) · [Thinnest Viable Platform](https://teamtopologies.com/key-concepts-content/what-is-a-thinnest-viable-platform-tvp)

---

## C5. Developer Experience and Developer Productivity

### Say it in the interview
"I think of developer experience as three things from the DevEx research: **fast feedback loops, low cognitive load, and the ability to get into flow**. A platform improves productivity by removing waiting and confusion, not by pushing people to work faster. To measure it I combine system metrics, like DORA's lead time and deployment frequency, with developer surveys, because no single number captures productivity. SPACE reminds me that productivity has several dimensions, satisfaction, performance, activity, collaboration, and efficiency and flow, and that activity counts such as commits are the weakest signal."

### How it works
- **DevEx framework (Noda, Storey, Forsgren, Greiler, ACM Queue, 2023):** three core dimensions: **feedback loops** (how fast developers get a result from tools: builds, tests, reviews), **cognitive load** (the mental effort needed to complete a task), **flow state** (ability to work with focus and few interruptions).
- **SPACE (Forsgren et al., ACM Queue, 2021):** Satisfaction and well-being; Performance; Activity; Communication and collaboration; Efficiency and flow. Use metrics from several dimensions and include perceptual (survey) data.
- **DX Core 4 (vendor framework, getdx.com):** four dimensions: **speed, effectiveness, quality, impact**; it says it encapsulates DORA, SPACE, and DevEx. Its reported results (3–12% efficiency gain, 14% more time on feature work, 15% higher engagement across 300+ companies) are **vendor claims**.
- **DORA four keys:** deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time. Recent reports note that platforms can improve productivity but may reduce stability if implemented without developer independence.
- **Typical platform levers:** faster CI (cache, parallelism), preview environments, one-command local setup, golden-path templates, good docs and search, fewer approvals, clear error messages and outcome feedback.
- **Measurement principle:** use trends within a team to find bottlenecks. Never rank individuals or compare teams on these metrics (Goodhart's law: a measure that becomes a target gets gamed).

### Hands-on
**Starter metric set for a platform team** (*composed* from verified frameworks):
| Dimension | Metric | Source |
|---|---|---|
| Feedback loops | PR CI duration p50/p90, time to first review | pipeline and SCM data |
| Cognitive load | survey: "How easy is it to ship a change?" (1–5) | quarterly survey |
| Flow | survey: interruptions, time in focus blocks | survey |
| Delivery | lead time, deployment frequency, change failure rate, recovery time | CI/CD and incident tools |
| Adoption | % services on golden path, weekly active users of portal | portal and catalog |
| Satisfaction | NPS for the platform | survey |

### Follow-ups
- **"How do you measure developer productivity without gaming?"** "Several signals across dimensions, system data plus surveys, used for trends and bottlenecks, never for individual performance reviews. I share the data with teams and ask them what is slowing them down."
- **"Where do you start improving DevEx?"** "Pick the slowest, most painful feedback loop, usually CI time or environment setup, measure it, fix the top cause, and re-measure."
- **"What does AI change?"** "DORA 2025 says AI amplifies what is already there: it correlates with higher throughput but also with lower delivery stability, and a high-quality platform strengthens the positive effect. So I invest in the platform and guardrails first."

### Gotchas
- Counting lines of code, commits, or tickets as productivity.
- Surveys with no follow-up action; engineers stop answering.
- Treating DX Core 4 benefits as independent proof.

**Sources:** [DevEx paper (ACM Queue)](https://queue.acm.org/doi/10.1145/3595878) · [SPACE (Microsoft Research page)](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/) · [DX Core 4](https://getdx.com/research/measuring-developer-productivity-with-the-dx-core-4/) · [DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)

---

# PART B — GROWING

## G1. Internal Developer Platform and Golden Paths

### Say it in the interview
"An internal developer platform is the integrated set of tools, templates, and APIs a company assembles so developers can build, ship, and run software. A **golden path** is the opinionated, supported, well-lit route through it for a common task, for example 'create a backend service'. Spotify described theirs as the 'opinionated and supported' path to build something, born to fight fragmentation; Netflix calls its version the paved road. The design rule is **make the right way the easy way, but don't trap people**: you can leave the path, but you then own what you build."

### How it works
- **Golden path contents for 'new service':** repo from a template, build/test pipeline, container image build with scanning, deployment via GitOps, default dashboards and alerts, an SLO template, secrets and identity wiring, catalog registration, and docs.
- **Why it works:** it concentrates platform investment on the 80% case, standardises security and observability, and lowers cognitive load.
- **Spotify (verified):** the first Golden Path began as a Hack Week project; it targeted "rumour-driven development". **Netflix (verified):** centralised tools form the paved road; teams may choose alternatives but "take on additional responsibility for maintaining these solutions."
- **Keep it alive:** a path must be maintained like a product: versioned templates, automated upgrades of generated services, deprecation notices, and metrics on usage.
- **Escape hatches:** document how to deviate, what extra responsibilities that brings, and how to still meet security baselines.

### Hands-on
**What a template-generated service gets by default** (*composed*):
```
/service
  Dockerfile              # multi-stage, non-root
  .github/workflows/ci.yml  # build once, test, scan, push by digest
  deploy/                 # Kustomize/Helm for Argo CD
  slo.yaml                # availability + latency SLO template
  catalog-info.yaml       # owner, lifecycle, dependencies (Backstage)
  docs/index.md           # TechDocs
```

### Follow-ups
- **"What if a team wants to go off the golden path?"** "That's allowed, Netflix-style: they get freedom and take on the maintenance, and they must still meet baseline security and compliance policies, enforced by guardrails. I also ask what the path lacks, because that is product feedback."
- **"How do you keep generated services up to date with template changes?"** "Treat templates like libraries: version them, publish changelogs, and automate pull requests that upgrade services (or use shared reusable workflows so fixes land centrally)."
- **"How do you measure golden path success?"** "Percent of new services on the path, time to first deploy, number of exceptions, and developer satisfaction."

### Gotchas
- Golden path that is really a mandate with no escape hatch.
- Stale templates that generate outdated services.
- No owner for the path.

**Sources:** [Spotify: golden paths](https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem) · [Netflix: paved road](https://netflixtechblog.com/how-we-build-code-at-netflix-c5d9bd727f15)

---

## G2. AI / ML Platform and GPU Scheduling

### Say it in the interview
"An AI/ML platform gives ML engineers self-service access to scarce, expensive accelerators and a path from experiment to production. For training and batch jobs the core problem is **fair, efficient sharing of GPU quota**, which is what Kueue does: it queues jobs and decides when they're admitted, wait, or are preempted, based on quotas across teams. For serving, KServe provides an `InferenceService` API with autoscaling and rollouts. My focus is utilization and cost, because idle GPUs are the biggest waste, plus reliability: node failures, long cold starts, and noisy neighbours."

### How it works
- **Kueue (verified):** manages quotas and how jobs consume them; decides when a job should wait, be admitted, or be preempted. It does **not** replace the scheduler or autoscaler.
  - **ResourceFlavor:** maps to node labels, for example different GPU models.
  - **ClusterQueue** (cluster-scoped): holds quotas (`nominalQuota`, `borrowingLimit`, `lendingLimit`) and supports **cohorts** so teams can borrow unused quota.
  - **LocalQueue** (namespaced): a team's entry point into a ClusterQueue.
  - **Workload:** created by Kueue for each job.
  - Queueing strategies StrictFIFO and BestEffortFIFO; **preemption** when a higher-priority workload arrives or a cohort member exceeds its nominal quota; **fair sharing**; integrates with Kubeflow training jobs, RayJob, JobSet, and plain Pods.
- **KServe (verified):** `InferenceService` (`serving.kserve.io/v1beta1`). Two deployment modes: **standard (raw Deployment)** for full control, GPU workloads, and production; **serverless (Knative)** for scale-to-zero and bursty traffic, recommended mainly for predictive models. Autoscaling with HPA and optional KEDA in standard mode.
- **GPU basics (general knowledge):** pods request GPUs as extended resources (for example `nvidia.com/gpu`) through a device plugin; whole GPUs are not overcommitted; sharing needs time-slicing or hardware partitioning (such as NVIDIA MIG). Long model-load and image-pull times make autoscaling slow, so keep warm capacity and scale on queue depth.
- **Node provisioning:** Karpenter provisions nodes directly instead of through node groups, so it can create GPU nodes on demand and consolidate them later; combine it with Kueue so jobs queue until quota exists instead of triggering unlimited node creation.
- **Reliability and cost:** checkpoint long trainings to survive node loss; use spot/preemptible for fault-tolerant batch; track utilization and cost per job or per token.

### Hands-on
**Kueue quotas** (verified YAML, `kueue.x-k8s.io/v1beta2`):
```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: default-flavor
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: cluster-queue
spec:
  namespaceSelector: {}
  resourceGroups:
  - coveredResources: ["cpu", "memory"]
    flavors:
    - name: default-flavor
      resources:
      - {name: cpu, nominalQuota: 9}
      - {name: memory, nominalQuota: 36Gi}
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  namespace: default
  name: user-queue
spec:
  clusterQueue: cluster-queue
```
A job joins the queue with the label `kueue.x-k8s.io/queue-name: user-queue`. For GPUs, add the GPU resource (the docs use `foo.com/gpu` as the example name; with NVIDIA it is `nvidia.com/gpu`) to `coveredResources` and a flavor per GPU model.

**KServe** (verified):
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
- **"Two teams fight over GPUs. How do you design fairness?"** "Per-team ClusterQueues in a shared cohort with nominal quotas, borrowing allowed when others are idle, and preemption of borrowed capacity when the owner needs it back. Priorities for production inference over experiments. Visibility dashboards so teams see their quota and queue time."
- **"Why is GPU autoscaling hard?"** "Nodes are scarce and slow to start, images and models are large, and a pod cannot use a fraction of a GPU without sharing features. So I scale on queue depth and keep warm replicas for latency-sensitive serving."
- **"KServe serverless vs standard mode?"** "Serverless gives scale-to-zero and revision-based canaries, good for bursty predictive models. Standard mode gives full resource control and is what I'd use for GPU and LLM workloads in production."

### Gotchas
- Idle reserved GPUs; no chargeback, so nobody feels the cost.
- Cold-start latency in serving; no warm pool.
- Treating Kueue as an autoscaler; it manages quota and admission, not node provisioning.

**Sources:** [Kueue overview](https://kueue.sigs.k8s.io/docs/overview/) · [Kueue cluster quotas](https://kueue.sigs.k8s.io/docs/tasks/manage/administer_cluster_quotas/) · [Kueue preemption](https://kueue.sigs.k8s.io/docs/concepts/preemption/) · [KServe docs](https://kserve.github.io/website/docs/admin-guide/overview)

---

## G3. Service Mesh and Gateway API

### Say it in the interview
"North-south traffic, from users into the cluster, is handled by an ingress layer. Kubernetes' **Gateway API** is the modern, role-oriented standard: infrastructure providers define GatewayClasses, cluster operators run Gateways, and application developers attach HTTPRoutes. East-west traffic, service to service, is where a **service mesh** helps by providing mutual TLS, traffic policy, retries, and uniform telemetry without changing application code. The cost is operational complexity and added latency and resource overhead, so I adopt a mesh when there's a clear need such as zero-trust mTLS or fine-grained traffic shifting, not by default."

### How it works
- **Gateway API (verified):** GatewayClass is cluster-scoped and defines a controller type (like StorageClass for gateways); **Gateway** defines listeners and addresses; Routes attach via `parentRefs`. GatewayClass and Gateway are GA, and the official examples use `gateway.networking.k8s.io/v1` for Gateway and HTTPRoute. Roles: infrastructure provider, cluster operator, application developer. By default routes from the same namespace are trusted; `allowedRoutes` controls cross-namespace attachment.
- **Service mesh (general knowledge):** a data plane of proxies (commonly Envoy) handles traffic; a control plane distributes config and certificates. Features: **mTLS** with automatic certificate rotation, L7 routing (canary, header-based), retries and timeouts, circuit breaking, and golden-signal metrics and traces.
- **Deployment models (general knowledge):** **sidecar** proxies per pod (rich features, resource and latency overhead, lifecycle complexity) versus **sidecar-less / ambient** models that move L4 processing to per-node components and L7 to shared proxies. Many teams alternatively use an eBPF-based dataplane (see N3).
- **Platform concerns:** who owns mesh upgrades; blast radius of a bad control-plane config; certificate expiry; debugging complexity; multi-cluster.

### Hands-on
**Gateway + HTTPRoute** (verified):
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-web
spec:
  gatewayClassName: example
  listeners:
  - protocol: HTTP
    port: 80
    name: prod-web-gw
    allowedRoutes:
      namespaces:
        from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: foo
spec:
  parentRefs:
  - name: prod-web
  rules:
  - backendRefs:
    - name: foo-svc
      port: 8080
```

### Follow-ups
- **"Do we need a service mesh?"** "Only if we need what it gives: uniform mTLS, traffic shifting, or consistent telemetry that is hard to get otherwise. If not, shared libraries, Gateway API, and network policy are simpler. I'd pilot on a few services and measure latency, resource cost, and operational burden."
- **"Gateway API vs Ingress?"** "Gateway API separates roles, is more expressive (routing, header matching, traffic splitting), and is portable across implementations; Ingress is limited and relies on controller-specific annotations."
- **"What goes wrong with meshes?"** "Bad control-plane config pushed to every proxy at once, certificate expiry, sidecar startup and shutdown ordering, and hard-to-debug latency. I stage config rollouts and monitor control-plane health."

### Gotchas
- Adopting a mesh because it's popular.
- Cross-namespace route attachment left too open.
- Ignoring proxy resource overhead at scale.

**Sources:** [Gateway API overview](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/) · [Gateway API getting started](https://gateway-api.sigs.k8s.io/guides/getting-started/simple-gateway/) (mesh internals: general knowledge)

---

## G4. FinOps: Cost Visibility per Team

### Say it in the interview
"FinOps is the practice of making cloud cost a shared engineering responsibility, with visibility, accountability, and optimisation driven by data. As a platform team I provide the **plumbing**: consistent tagging and labels, cost allocation down to team and service, dashboards, and budgets and alerts. The FinOps Foundation frames it as three phases, **Inform, Optimize, Operate**. The metric I care about is **unit economics**, cost per transaction, per customer, per token, because it ties spend to business value and tells you whether growth is efficient."

### How it works
- **FinOps definition (verified):** an operational framework and cultural practice that maximises the business value of technology and creates financial accountability through collaboration between engineering, finance, and business teams.
- **Phases:** **Inform** (visibility and allocation), **Optimize** (rates and usage), **Operate** (continuous improvement).
- **Six principles (verified headings):** teams need to collaborate; business value drives technology decisions; everyone takes ownership of their technology usage; FinOps data should be accessible, timely, and accurate; FinOps should be enabled centrally; take advantage of the variable cost model of the cloud.
- **Unit economics (verified):** brings together what is spent on technology and the value created, for example cost per transaction, per customer, per case resolved, per GB stored, or per token.
- **Kubernetes cost allocation:** OpenCost (a CNCF incubating project) provides real-time cost allocation broken down by Kubernetes concepts to the container level, covering CPU, GPU, memory, load balancers, persistent volumes, with cloud billing integrations. Allocate by namespace, label, and team ownership from the catalog.
- **Showback vs chargeback:** showback reports cost to teams; chargeback bills it to their budgets. Start with showback.
- **Platform levers:** right-sizing requests, autoscaling and consolidation (Karpenter), spot capacity for fault-tolerant work, TTL for ephemeral environments, storage lifecycle policies, quotas.

### Hands-on
**Allocation prerequisites** (*composed*): every workload carries `team`, `service`, and `env` labels (enforced by policy), mirrored as cloud resource tags; the catalog entry provides the owner; a daily cost report is joined by team and service. Example Kyverno-style policy to require the label is in G6.

### Follow-ups
- **"How would you cut Kubernetes cost 30% without hurting reliability?"** "Measure first by team and service. Then right-size requests using utilization data, enable consolidation and spot where fault-tolerant, set TTLs on dev and preview environments, remove idle resources, and negotiate commitments for the steady baseline. Verify against SLOs after each change."
- **"What is unit economics for an API?"** "Cost per 1,000 requests, tracked over time. If traffic doubles but unit cost falls, we are scaling efficiently."
- **"Showback or chargeback?"** "Begin with showback to build trust and data quality; move to chargeback only when allocation is accurate and teams can act on it."

### Gotchas
- Missing or inconsistent tags make allocation fiction.
- Optimising cost by removing headroom that protects SLOs.
- Blaming teams without giving them tools to act.

**Sources:** [What is FinOps](https://www.finops.org/introduction/what-is-finops/) · [FinOps phases](https://www.finops.org/framework/phases/) · [FinOps principles](https://www.finops.org/framework/principles/) · [Unit economics](https://www.finops.org/framework/capabilities/unit-economics/) · [OpenCost](https://opencost.io/)

---

## G5. Multi-Tenancy

### Say it in the interview
"Kubernetes has no first-class concept of a tenant, so multi-tenancy is something the platform builds from namespaces, RBAC, quotas, network policy, and pod security. The first decision is the **isolation model**: namespace-per-tenant is cheap and well supported but doesn't isolate cluster-scoped resources like CRDs; a virtual control plane per tenant isolates those at higher cost; a dedicated cluster is the strongest isolation at the highest cost and complexity. I choose by trust level: teams inside one company usually fit namespaces plus guardrails, while untrusted customers' code needs stronger isolation."

### How it works (verified from the Kubernetes docs)
- Use cases: multiple **teams** (internal) vs multiple **customers** (external). "Hard" and "soft" multi-tenancy are a spectrum with no single definition.
- **Namespace per tenant:** well supported, negligible resource cost, but can be hard to configure and doesn't cover cluster-scoped resources such as CRDs, StorageClasses, and webhooks.
- **Virtual control plane per tenant:** isolates non-namespaced resources at the cost of higher resource use and harder cross-tenant sharing.
- **Dedicated cluster per tenant:** most isolated; weigh against cost and complexity.
- **Controls:**
  - **RBAC** with least privilege.
  - **ResourceQuota** (namespaced; limits object counts and CPU/memory; containers must declare requests and limits).
  - **Network isolation:** recommended to start with default-deny and allow DNS; NetworkPolicy needs a supporting CNI.
  - **Pod Security Admission** labels per namespace.
  - Also: storage isolation, node isolation and sandboxing for untrusted workloads, API Priority and Fairness, QoS.
- **Noisy neighbour:** one tenant consuming shared CPU, memory, network, or API server capacity; mitigated by requests/limits, quotas, priority classes, API Priority and Fairness, and dedicated node pools.

### Hands-on
**Tenant namespace bundle** (*composed* from verified resources):
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 64Gi
    limits.cpu: "40"
    limits.memory: 128Gi
    pods: "100"
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
```
Plus a Namespace with `pod-security.kubernetes.io/enforce: restricted`, a RoleBinding for the team's group, and the cost labels.

### Follow-ups
- **"Namespaces, virtual clusters, or separate clusters?"** "Namespaces plus guardrails for trusted internal teams. Virtual clusters when tenants need their own CRDs or admin-like control. Separate clusters for strict isolation, regulatory separation, or very different lifecycles. I weigh isolation against cost and operations."
- **"How do you stop a team from starving others?"** "Quotas and LimitRanges, priority classes for critical workloads, node pools for heavy tenants, and visibility into usage."
- **"What does the docs' default-deny recommendation mean?"** "Start with a policy denying pod-to-pod traffic and then explicitly allow what's needed, including DNS."

### Gotchas
- Namespaces alone do not isolate CRDs, webhooks, or the API server load.
- NetworkPolicy has no effect without a supporting CNI.
- Quotas without LimitRange defaults cause pods without requests to be rejected.

**Sources:** [Kubernetes multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)

---

## G6. Policy and Guardrails (Admission Control, OPA / Kyverno)

### Say it in the interview
"Guardrails are automated policies that keep teams on safe ground without a human approval step. I enforce them at several points: in CI on manifests and Terraform, and at **admission** in the cluster as the backstop. In Kubernetes I have three main options: the built-in **ValidatingAdmissionPolicy**, which is CEL-based and stable since 1.30; **Kyverno**, a CNCF graduated project with Kubernetes-native policy types; and **OPA Gatekeeper** using Rego. I roll policies out in **audit or warn mode first**, publish what would have failed, then switch to enforce with a date and an exceptions process. Guardrails say 'you can go this way safely'; gates say 'stop until someone approves'."

### How it works (verified)
- **ValidatingAdmissionPolicy (VAP):** `admissionregistration.k8s.io/v1`, stable since Kubernetes 1.30. Three parts: policy, optional parameter resource, and binding. Validation expressions are CEL. Binding `validationActions`: `Deny`, `Warn`, `Audit` (`Deny` and `Warn` cannot be combined).
- **Kyverno:** policies use `policies.kyverno.io/v1` kinds (ValidatingPolicy, MutatingPolicy, GeneratingPolicy, DeletingPolicy, ImageValidatingPolicy) and namespaced variants; **ValidatingPolicy** is stable (Kyverno 1.20) and a superset of VAP. The older `ClusterPolicy` (`kyverno.io/v1`) uses `Enforce` (blocks) or `Audit` (allows and records a PolicyReport); its `spec.validationFailureAction` field is deprecated in newer docs. CNCF level: graduated.
- **OPA Gatekeeper:** `ConstraintTemplate` holds Rego and a parameter schema; a `Constraint` instance (for example `K8sRequiredLabels`) defines the match and parameters. Can deny, warn, or dry-run at admission, and audit existing resources.
- **Where to enforce:** pre-commit and CI (fast feedback), admission (runtime backstop), and continuous audit of existing resources.
- **Rollout:** audit/warn → report → enforce with exceptions that expire.
- **Examples worth enforcing:** required ownership and cost labels, no privileged containers, approved registries only, resource requests set, no `latest` tags, signed images.

### Hands-on
**Kyverno ValidatingPolicy** (verified example):
```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: check-labels
spec:
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
    - apiGroups: ['']
      apiVersions: [v1]
      operations: [CREATE, UPDATE]
      resources: [pods]
  validations:
  - message: label 'environment' is required
    expression: "'environment' in object.metadata.?labels.orValue([])"
```

**Kubernetes ValidatingAdmissionPolicy + binding** (verified example):
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: "demo-policy.example.com"
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: ["apps"]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["deployments"]
  validations:
  - expression: "object.spec.replicas <= 5"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "demo-binding-test.example.com"
spec:
  policyName: "demo-policy.example.com"
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: test
```

### Follow-ups
- **"How do you introduce a strict policy without breaking teams?"** "Warn or audit mode first, publish the list of violations with fix guidance, give a date, then enforce. Exceptions are time-limited and tracked. I also make the compliant path the template default so most teams never hit the policy."
- **"Kyverno, Gatekeeper, or built-in VAP?"** "VAP for simple built-in validations with no extra component. Kyverno when I want Kubernetes-native policy types including mutation, generation, and image verification. Gatekeeper when I need OPA/Rego reuse across systems. I pick one primary engine to avoid confusion."
- **"What is the risk of admission control?"** "A failing webhook with `failurePolicy: Fail` can block pod creation cluster-wide. I set timeouts, scope namespaces, exclude system namespaces, run it highly available, and monitor it."

### Gotchas
- Enforcing on day one; teams then bypass or fight the platform.
- Policy that duplicates but conflicts between CI and admission.
- Exceptions without expiry.

**Sources:** [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) · [Kyverno policy types](https://kyverno.io/docs/policy-types/overview/) · [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/howto)

---

## G7. Migration Programs (Legacy to Platform, VM to Kubernetes, On-Prem to Cloud)

### Say it in the interview
"A migration is a product launch with a deadline, not a lift-and-shift project. I start with an inventory and a tiering by business criticality and complexity, pick a few willing pilot teams, prove the golden path, then move in waves with a **migration kit**: automation, docs, office hours, and platform engineers pairing with teams. I measure progress by services migrated and by the outcome, such as lower toil and faster deploys, and I set a **deprecation date** for the old system with a clear communication plan, because without a sunset date migrations never finish."

### How it works
- **Phases:** discover (inventory, dependencies, owners) → tier (critical, complex, simple) → pilot (2–3 friendly teams) → wave migration → decommission.
- **Patterns:** **strangler** (route traffic gradually from old to new), **blue/green** cutover with rollback, **dual-run** with comparison for risky systems, data migration with replication and verified cutover.
- **Make migration cheap for teams:** codemods and templates, automated PRs, compatibility shims, default configs, and platform engineers who do the first migration with them.
- **Governance:** migration dashboard (per team, per service), weekly reviews, clear owners, executive sponsorship, and exceptions with end dates.
- **Risk controls:** rollback plan per service, SLO monitoring during cutover, freeze windows, and capacity for both systems during overlap.
- **Related lifecycle work:** Kubernetes versions leave support roughly 14 months after release, so platform teams routinely migrate workloads across clusters and versions.

### Hands-on
**Wave plan skeleton** (*composed*):
```
Wave 0: pilot (3 teams) - prove golden path, collect friction -> fix
Wave 1: simple stateless services (40%) - automated PRs, 2-week window
Wave 2: services with state, queues (35%) - pairing + data migration runbook
Wave 3: critical/legacy (25%) - dual-run, extended freeze, rollback drill
Sunset: old platform read-only on date X, turned off on date Y
Metrics: % migrated, incidents during cutover, deploy lead time before/after, toil hours
```

### Follow-ups
- **"How do you get teams to migrate when they're busy shipping features?"** "Reduce their effort to near zero with automation and pairing, show concrete benefits, align with their roadmap windows, and get leadership to set a firm sunset date. I never rely on goodwill alone."
- **"A critical service cannot tolerate downtime. What do you do?"** "Dual-run behind a traffic splitter, compare outputs and SLIs, shift traffic gradually with instant rollback, and migrate data using replication with a verified cutover."
- **"How do you know the migration succeeded?"** "The old system is turned off, SLOs held during the move, and the target metrics, such as lead time and cost, improved."

### Gotchas
- No sunset date, so two systems run forever.
- Migrating the hardest service first.
- Counting migrated services without measuring outcomes.

**Sources:** [Kubernetes patch releases](https://kubernetes.io/releases/patch-releases/) (14-month support); migration patterns are general practice.

---

# PART C — NICHE

## N1. Backstage Developer Portal

### Say it in the interview
"Backstage is an open-source framework for building a developer portal. It was open-sourced by Spotify in 2020 and is a CNCF **incubating** project. Its three most useful pieces are the **Software Catalog**, descriptors in `catalog-info.yaml` that record who owns what and how things relate, **Software Templates** for scaffolding new services with the scaffolder, and **TechDocs** for docs-like-code. A caution: Backstage is a framework, not a product you just install, so it needs real engineering investment, and the portal is only as valuable as the capabilities and data behind it."

### How it works (verified)
- **Catalog descriptor:** the docs recommend the filename `catalog-info.yaml`. Envelope fields: `apiVersion` (`backstage.io/v1alpha1`), `kind`, `metadata` (`name` required), `spec`. Entity kinds: Component, Template, API, Group, User, Resource, System, Domain, Location (organisations can add their own).
- **Software Templates:** `apiVersion: scaffolder.backstage.io/v1beta3`, `kind: Template`. `parameters` are JSONSchema rendered as a form; `steps` run actions such as `fetch:template`, `publish:github`, and `catalog:register`.
- **TechDocs:** "docs-like-code"; Markdown beside the code is built (MkDocs-based) and rendered inside Backstage.
- **CNCF level:** incubating (moved to Incubating on 15 March 2022).
- **Adoption claim:** Spotify reported a 55% decrease in onboarding time (time to 10th pull request) at the time of announcement (vendor-reported).

### Hands-on
**catalog-info.yaml** (verified docs example):
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: artist-web
  description: The place to be, for great artists
  annotations:
    circleci.com/project-slug: github/example-org/artist-website
  tags: [java]
spec:
  type: website
  lifecycle: production
  owner: artist-relations-team
  system: public-websites
```

**Software template** (verified, condensed):
```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: v1beta3-demo
  title: Test Action template
spec:
  owner: backstage/techdocs-core
  type: service
  parameters:
    - title: Fill in some steps
      required: [name]
      properties:
        name: {title: Name, type: string}
    - title: Choose a location
      required: [repoUrl]
      properties:
        repoUrl:
          type: string
          ui:field: RepoUrlPicker
          ui:options: {allowedHosts: [github.com]}
  steps:
    - id: fetchBase
      action: fetch:template
      input:
        url: ./template
        values: {name: "${{ parameters.name }}"}
    - id: publish
      action: publish:github
      input:
        repoUrl: ${{ parameters.repoUrl }}
        defaultBranch: 'main'
    - id: register
      action: catalog:register
      input:
        repoContentsUrl: ${{ steps.publish.output.repoContentsUrl }}
        catalogInfoPath: '/catalog-info.yaml'
```

### Follow-ups
- **"Why is catalog data quality the hard part?"** "A catalog that is out of date erodes trust. I generate entries automatically from templates, require ownership, scan repos for missing descriptors, and surface a scorecard so teams see gaps."
- **"Build or buy a portal?"** "Backstage gives flexibility and ecosystem but needs a dedicated team to run and customise. Managed or commercial portals reduce that burden at the cost of flexibility and licence fees. I'd decide on team capacity and customisation needs."
- **"What should be in the portal first?"** "Catalog with ownership, a service template, links to deploy, logs, and dashboards, and docs search. Start with the top developer journeys."

### Gotchas
- A portal with no automation behind it is a bookmark page.
- Stale catalog data.
- Treating the portal as the platform; it is the front door.

**Sources:** [Backstage descriptor format](https://backstage.io/docs/features/software-catalog/descriptor-format/) · [Writing templates](https://backstage.io/docs/features/software-templates/writing-templates/) · [TechDocs](https://backstage.io/docs/features/techdocs/) · [What is Backstage](https://backstage.io/docs/overview/what-is-backstage/) · [CNCF Backstage](https://www.cncf.io/projects/backstage/)

---

## N2. Crossplane

### Say it in the interview
"Crossplane turns Kubernetes into a universal control plane: platform engineers define their own APIs, like an `App` or `Database`, and Crossplane continuously reconciles the real cloud resources behind them. It's a CNCF graduated project. The model is an **XRD** (schema of your custom API), a **Composition** (a pipeline of functions that creates the underlying resources), and the **composite resource (XR)** developers create. Crossplane v2 changed the model significantly: composite and managed resources are now **namespaced**, claims are no longer needed, and compositions are function pipelines."

### How it works (verified)
- **Current docs show v2.5 as latest.** Quotes from the "what's new" page: "Composite resources are now namespaced", "Managed resources are now namespaced", "Composition supports any Kubernetes resource", and v2 "removes the need for awkward abstractions like claims". New namespaced and cluster-scoped XRs "don't support claims". Native patch-and-transform composition was removed in favour of functions.
- **XRD:** defines the XR's schema (creates a CRD); the XRD name must be `<plural>.<group>`; in v2 `spec.scope` defaults to `Namespaced` (`Cluster` is allowed; `LegacyCluster` applies to the v1 XRD API and supports claims).
- **Composition:** "a pipeline of composition functions" (`mode: Pipeline`), such as function-patch-and-transform, go-templating, KCL, Python, or CEL-based functions.
- **CNCF level:** graduated.
- **Why teams choose it:** a continuously reconciling, Kubernetes-native API with drift correction, RBAC, and GitOps compatibility. **Trade-offs:** a learning curve, you operate another control plane, and provider coverage and quality vary.

### Hands-on
**XRD** (verified, v2):
```yaml
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: apps.example.crossplane.io
spec:
  scope: Namespaced
  group: example.crossplane.io
  names:
    kind: App
    plural: apps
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
              image:
                type: string
            required: [image]
```

**Composition as a function pipeline** (verified shape, condensed from docs):
```yaml
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-patch-and-transform
spec:
  package: xpkg.crossplane.io/crossplane-contrib/function-patch-and-transform:v0.8.2
---
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: example
spec:
  compositeTypeRef:
    apiVersion: custom-api.example.org/v1alpha1
    kind: AcmeBucket
  mode: Pipeline
  pipeline:
  - step: patch-and-transform
    functionRef:
      name: function-patch-and-transform
    input:
      apiVersion: pt.fn.crossplane.io/v1beta1
      kind: Resources
      resources:
      - name: storage-bucket
        base:
          apiVersion: s3.aws.m.upbound.io/v1beta1
          kind: Bucket
          spec:
            forProvider:
              region: us-east-2
```

**What a developer writes** (*composed*):
```yaml
apiVersion: example.crossplane.io/v1
kind: App
metadata:
  name: my-app
  namespace: team-a
spec:
  image: ghcr.io/acme/app:1.2.3
```

### Follow-ups
- **"Crossplane vs Terraform?"** "Terraform runs on demand from a pipeline and tracks state in a backend; Crossplane runs continuously in the cluster, reconciles drift, and presents resources as Kubernetes APIs. I'd pick Crossplane when I want a control-plane platform API and GitOps; Terraform when teams already have strong pipelines and modules."
- **"What changed in Crossplane v2?"** "Namespaced XRs and managed resources, claims removed for the new scope, compositions are function pipelines (native patch-and-transform removed), and composition can include any Kubernetes resource."
- **"Operational risks?"** "Provider upgrades and API changes, controller scaling, blast radius of a bad composition, and debugging layers of abstraction. I version compositions and roll them out progressively."

### Gotchas
- Mixing v1 claims-based docs with v2 behaviour.
- Overly generic compositions that expose too many knobs.
- No tests for compositions.

**Sources:** [Crossplane what's new](https://docs.crossplane.io/latest/whats-new/) · [Composite resource definitions](https://docs.crossplane.io/latest/composition/composite-resource-definitions/) · [Compositions](https://docs.crossplane.io/latest/composition/compositions/) · [Get started with composition](https://docs.crossplane.io/latest/get-started/get-started-with-composition/)

---

## N3. Cilium and eBPF

### Say it in the interview
"Cilium is a Kubernetes networking, security, and observability layer built on eBPF, a CNCF graduated project. Because eBPF runs sandboxed programs in the Linux kernel, Cilium can do load balancing, policy enforcement, and observability with less overhead than iptables-based approaches. For a platform it gives me three things: a CNI, an optional **kube-proxy replacement**, **L3/L4 and L7 network policy**, and **Hubble** for flow-level visibility, so I can answer 'who is talking to whom, and what got blocked'."

### How it works (verified)
- **eBPF dataplane:** built on eBPF (docs: Cilium overview).
- **kube-proxy replacement:** install without kube-proxy (`kubeadm init --skip-phases=addon/kube-proxy`) and set `kubeProxyReplacement=true` in Helm. Removing kube-proxy on a running cluster **will break existing service connections**, so plan the migration.
- **Hubble:** a fully distributed networking and security observability platform built on Cilium and eBPF; answers service dependency maps, HTTP/DNS/TCP failures, latency, and which connections policy blocked.
- **CiliumNetworkPolicy (L7):** extends Kubernetes NetworkPolicy with application-layer rules (for example HTTP method and path).
- **CNCF level:** graduated.
- **Platform trade-offs:** kernel version requirements and upgrade coordination; deeper debugging skills needed; stronger networking features versus another critical component to operate.

### Hands-on
**L7 policy** (based on the docs' Star Wars demo; *the path was truncated in my fetch but the surrounding text confirms POST `/v1/request-landing`*):
```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: rule1
spec:
  description: "L7 policy to restrict access to specific HTTP call"
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules:
        http:
        - method: "POST"
          path: "/v1/request-landing"
```

### Follow-ups
- **"Why eBPF for networking?"** "It runs in the kernel with efficient maps instead of long iptables chains, scales better with many services, and gives rich observability without sidecars."
- **"What is the risk of replacing kube-proxy on a live cluster?"** "Existing service connections can break, so I'd build new clusters without kube-proxy, or migrate node pools in waves with a rollback."
- **"How do you use Hubble operationally?"** "To verify policies in audit before enforcing, to debug dropped connections, and to see service dependency maps during incidents."

### Gotchas
- Kernel version mismatches.
- Enforcing L7 policy without testing; it can break traffic silently.
- Skipping a migration plan for kube-proxy replacement.

**Sources:** [Cilium overview](https://docs.cilium.io/en/stable/overview/intro/) · [kube-proxy free](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/) · [Cilium getting-started demo](https://docs.cilium.io/en/stable/gettingstarted/demo/)

---

## N4. Workload Identity and SPIFFE / SPIRE

### Say it in the interview
"Workload identity means each service proves who it is with short-lived, automatically rotated credentials instead of shared static secrets. **SPIFFE** is the standard: every workload gets an ID like `spiffe://acme.com/billing/payments` and a verifiable document, an **SVID**, either an X.509 certificate or a JWT. **SPIRE** is the implementation: a server and a per-node agent that attest the node and then the workload before issuing identities. With that I can do mutual TLS between services and authorisation based on identity, and it also solves the 'secret zero' problem."

### How it works (verified)
- **SPIFFE ID:** `spiffe://<trust domain>/<workload identifier>`.
- **SVID:** an X.509 certificate or a JWT. The docs advise preferring X.509-SVIDs where possible because JWT tokens are replayable; JWTs fit cases such as an L7 proxy in between. The **Workload API** delivers SVIDs and trust bundles; keys are short-lived and rotated automatically.
- **SPIRE:** a Server plus an Agent on every node. **Node attestation:** the agent proves its node's identity to the server (for example through an AWS instance identity document). **Workload attestation:** agent plugins query the OS about the calling process and match selectors against registered entries; **registration entries** map selectors to SPIFFE IDs.
- **CNCF level:** SPIFFE and SPIRE are graduated.
- **Cloud equivalents (general knowledge):** Kubernetes service accounts federated to cloud IAM (for example AWS IAM Roles for Service Accounts or EKS Pod Identity) give pods cloud credentials without static keys.

### Hands-on
**Identity design checklist** (*composed*):
1. One trust domain per environment or org boundary.
2. Define SPIFFE IDs by service, for example `spiffe://acme.com/ns/payments/sa/api`.
3. Use X.509-SVIDs for mTLS between services; use JWT-SVIDs only when a proxy needs them.
4. Authorise by identity (policy checks the caller's ID), not by network location.
5. Rotate automatically; alert on attestation failures and expiry.

### Follow-ups
- **"What is secret zero and how does SPIRE solve it?"** "It's the initial credential needed to get other credentials. SPIRE avoids storing one by attesting the node and the workload from platform facts, then issuing short-lived identities."
- **"Why short-lived identities?"** "A leaked credential expires quickly and is scoped to one workload, reducing blast radius compared with long-lived keys."
- **"SPIRE or cloud IAM federation?"** "Cloud federation is simpler for cloud API access. SPIFFE/SPIRE shines for service-to-service identity across clusters and clouds, and for mTLS independent of a single cloud."

### Gotchas
- Using JWT-SVIDs everywhere despite replay risk.
- No plan for SPIRE server availability and upgrades.
- Treating identity as only authentication; authorisation policy is still required.

**Sources:** [SPIFFE concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) · [SPIRE concepts](https://spiffe.io/docs/latest/spire-about/spire-concepts/) · [CNCF projects](https://www.cncf.io/projects/)

---

## N5. API Design for Platform Interfaces

**(general knowledge, standard practice; not re-verified against a single source)**

### Say it in the interview
"A platform is an API, so its interfaces, REST, gRPC, a CLI, a Kubernetes CRD, have to be designed like product APIs: stable, consistent, and evolvable. I prefer **additive, backward-compatible changes**, explicit versioning with a deprecation policy, **idempotent** operations so retries are safe, pagination and filtering on list endpoints, clear error models, and good defaults. Developers build automation on top of these interfaces, so a breaking change can break many teams at once."

### How it works
- **Choose the right interface:** CLI and portal for humans; REST/gRPC for programmatic access; Kubernetes CRDs for declarative, GitOps-friendly interfaces.
- **Compatibility rules:** adding optional fields is safe; removing or renaming fields, changing types, or changing semantics is breaking. Never break within a version.
- **Versioning and deprecation:** version in the path or API group (`v1`); announce deprecations with dates, emit warnings in responses and CLIs, track usage per consumer, and support the old version for a stated period.
- **Idempotency:** create/update operations accept an idempotency key or use declarative upserts; retries must not duplicate resources.
- **Pagination and limits:** cursor-based pagination for large collections; rate limits and quotas with clear errors.
- **Errors:** machine-readable codes plus human-readable messages and a remediation hint; consistent status model.
- **Async operations:** long-running provisioning returns an operation resource with status, not a hanging request.
- **Observability and SLOs:** every platform API has SLIs (availability, latency, success of provisioning) and a status page.

### Hands-on
**Provisioning API shape** (*composed*):
```
POST /v1/databases            Idempotency-Key: 7f3a...
{ "name": "orders", "tier": "small", "env": "prod" }
-> 202 Accepted, Location: /v1/operations/op-123

GET /v1/operations/op-123
-> { "status": "RUNNING", "progress": "creating replica", "error": null }

GET /v1/databases?pageSize=50&pageToken=...
-> { "items": [...], "nextPageToken": "..." }
```

### Follow-ups
- **"How do you deprecate an API in use by 100 teams?"** "Measure usage per consumer, announce with a date and a migration guide, add warnings in responses, offer automated migration or pairing, escalate to owners of remaining callers, then turn it off on the published date."
- **"Why idempotency for provisioning?"** "Networks and CI retry. Without idempotency a retry could create duplicate databases and double the cost."
- **"CRD or REST for a platform API?"** "CRDs if consumers already use Kubernetes and GitOps and want declarative reconciliation; REST/gRPC for broader consumers and imperative workflows."

### Gotchas
- Leaking implementation details so you cannot change internals.
- Breaking changes without versioning.
- No operation status for long-running requests.

**Sources:** none single-source; widely used API-design practice.
