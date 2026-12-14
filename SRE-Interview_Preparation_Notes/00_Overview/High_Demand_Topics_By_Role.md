# High-Demand Topics by Role (SRE, DevOps, Platform, Production Engineering)

Verified on 12 Dec 2026 against industry surveys and real job postings (sources and caveats at the end).
Each point appears once, under the role where it fits best.

**Tiers**
- **Core** = appears in most postings / surveys. Must know well.
- **Growing** = common or rising, but not universal. Know the concept and one tool.
- **Niche** = only specific companies or teams. Awareness is enough.

Format per role: **Concepts** · **Terms** · **Actions** · **Behaviors** · **Design problems**.

---

## 1. SRE (Site Reliability Engineering)

### Concepts
**Core**
- SLI / SLO / SLA, error budgets, burn-rate alerting
- Incident management, on-call, blameless postmortems
- Observability: metrics, logs, traces (Prometheus, Grafana, Datadog)
- Toil reduction and automation
- Capacity planning, load testing, back-of-envelope estimation (QPS, storage, bandwidth, latency numbers)
- Reliability-focused system design (requirements, SLOs, failure modes, trade-offs)
- Resilience patterns (timeouts, retries with backoff + jitter, circuit breakers, bulkheads, load shedding, backpressure, rate limiting, idempotency, graceful degradation)
- Alert quality: alert fatigue, signal-to-noise, symptom-based alerting

**Growing**
- OpenTelemetry (high investment, low full adoption)
- Observability cost control and tool consolidation (cost is the top tool-selection criterion in the Grafana survey)
- High availability, multi-region design and disaster recovery drills (RTO / RPO, active-active vs active-passive)
- AIOps / LLM-assisted root-cause analysis (human-in-the-loop, least privilege, audit)
- Reliability and observability of AI/LLM systems (SLOs for latency, tokens/sec, quality; fallback models)
- Security and business observability
- Availability math (nines, serial vs parallel dependencies)

**Niche**
- Chaos engineering and game days
- Cell-based architecture, shuffle sharding, static stability
- Production readiness reviews, reliability maturity models

### Terms
- Golden signals, RED, USE
- MTTD, MTTA, MTTR
- Error budget policy, SLO window, CUJ (critical user journey), multi-window multi-burn-rate
- Percentiles (p95 / p99), tail latency, saturation, headroom
- Cascading failure, retry storm, thundering herd, metastable failure
- Blast radius, fail-open / fail-closed, single point of failure (SPOF), control plane vs data plane
- Severity levels, Incident Commander, runbook, escalation policy

### Actions
- Define SLOs with product teams
- Lead incidents: mitigate first, root-cause later
- Write postmortems with contributing factors and tracked action items
- Measure toil and automate the biggest sources
- Review service designs for failure modes before launch
- Answer design questions in order: clarify requirements and SLOs, estimate numbers, draw design and data flow, walk each component with "what if it is down, slow, or wrong?", cover rollout, observability, security and cost, then state trade-offs

### Behaviors
- Data-driven; "show me the SLO / the numbers"
- Blameless; focuses on systems, not people
- Says "no" to risky launches using error budgets
- Calm under pressure; clear communication during incidents
- Names failure modes without being prompted; gives numbers and justifies choices
- Fixes classes of problems, not single instances

### Design problems to practise
- Monitoring / alerting platform ("who monitors the monitor")
- Rate limiter
- Multi-region highly available service
- Feature flag service

---

## 2. DevOps

### Concepts
**Core**
- CI/CD pipelines and release automation (GitHub Actions, GitLab CI, Jenkins)
- Infrastructure as Code (Terraform; also CloudFormation / CDK on AWS)
- Containers and Docker (near-universal) and Kubernetes
- Configuration management (Ansible / Chef / Puppet)
- Compliance frameworks and audit evidence (SOC 2, FedRAMP, PCI)

**Growing**
- GitOps (ArgoCD / Flux)
- DevSecOps: image scanning, pipeline security, dependency scanning
- Deployment strategies (rolling, blue/green, canary) and feature flags
- Secrets management (Vault, cloud secret managers)
- Kubernetes autoscaling and node provisioning (HPA, KEDA, Karpenter)
- DORA metrics as knowledge (rarely a posting requirement)
- AI coding assistants and agents in delivery pipelines, with guardrails
- Serverless (mainly AWS-centric roles)

**Niche**
- Software supply-chain security (SBOM, SLSA, image signing)
- MLOps / LLMOps pipelines
- Pulumi, OpenTofu
- Bazel / remote build caching
- Compliance as code and policy as code

### Terms
- Pipeline as code, artifact, immutable infrastructure, trunk-based development, shift-left
- Terraform state, module, plan/apply, drift detection
- Helm, Kustomize, Dockerfile, multi-stage build, registry
- Rollback, expand-contract DB migration
- Deployment frequency, lead time, change failure rate
- SAST / DAST

### Actions
- Build and maintain pipelines; reduce build/deploy time and flaky tests
- Write and review Terraform; manage state safely
- Harden and scan container images
- Prepare audit evidence for compliance reviews

### Behaviors
- Automates everything repeatable; "if it's manual, fix it"
- Collaborates with developers; removes friction
- Small, frequent, reversible changes
- Security and quality built in, not bolted on
- Treats config and infra like code (review, test, version)

### Design problems to practise
- CI/CD for hundreds of services
- Artifact registry and multi-environment promotion
- Secrets management

---

## 3. Platform Engineering

### Concepts
**Core**
- Platform engineering as a function: internal platforms that developers use (adoption is near-universal)
- Kubernetes as a platform
- Self-service infrastructure
- Platform as a product (user focus, feedback, roadmap)
- Developer experience and developer productivity

**Growing**
- Internal developer platform and golden paths
- AI / ML platform and GPU scheduling (concept is growing; specific tools rarely required)
- Service mesh and Envoy
- FinOps: cost visibility and optimisation per team
- Multi-tenancy
- Policy and guardrails (OPA / Kyverno)
- Migration programs (legacy to platform, VM to Kubernetes, on-prem to cloud)

**Niche**
- Backstage developer portal
- Crossplane
- Cilium / eBPF networking and runtime security
- Workload identity and zero trust (SPIFFE/SPIRE)
- API design for platform interfaces (REST / gRPC, pagination, versioning, backward compatibility)

### Terms
- Golden path / paved road, scaffolding, software template
- Platform API, abstraction layer, Terraform modules, Helm charts as products
- Tenant, namespace, quota, noisy neighbor
- Operators, CRDs
- Cognitive load, platform adoption, time-to-first-deploy
- Guardrails vs gates

### Actions
- Build reusable templates and self-service workflows
- Gather developer feedback; run the roadmap like product management
- Provide standard CI/CD, observability, and security out of the box
- Operate and upgrade clusters without downtime
- Enforce policy automatically (not through tickets)
- Deprecate and migrate teams off legacy systems

### Behaviors
- Product mindset: customers, roadmap, feedback loops
- Reduces cognitive load instead of adding process
- Opinionated defaults with escape hatches
- Influences without authority; drives adoption, not mandates
- Documents well; communicates changes early

### Design problems to practise
- Multi-tenant Kubernetes platform
- Internal developer portal
- Self-service provisioning
- GPU / ML platform

---

## 4. Production Engineering (Meta-style / large-scale ops + software)

Note: "Production Engineer" at Meta is several tracks (software, network, hardware / fleet / data center). Check the specific job description.

### Concepts
**Core**
- Large-scale distributed systems operations (service ownership, on-call, escalation)
- Deep Linux internals and advanced networking troubleshooting
- Capacity, efficiency and cost at scale (capacity planning, buffers, forecasting, utilization)
- Database operations at scale (MySQL, replication, failover, backups, online schema change, data modeling)
- Caches and messaging in production (Redis, Kafka, invalidation, ordering, at-least-once vs exactly-once)
- Strong coding in at least one language (Python, Go, C++, Java, Rust, PHP/Hack)
- Scalability (sharding / partitioning, read replicas, caching, queues)
- Data consistency and replication (CAP / PACELC, quorum, leader election, coordination with etcd / ZooKeeper)

**Growing**
- Performance engineering and profiling (flame graphs, continuous profiling, regression detection)
- Safe rollouts and config pushes at scale (staged waves, kill switches, automatic rollback)
- Auto-remediation and self-healing systems
- Load balancing, reverse proxy, API gateway, service discovery
- Architecture patterns (microservices vs monolith, event-driven; CQRS, saga, outbox as awareness)
- Job schedulers and cron at scale
- Storage and data stores (object / block / file storage, data lakes, search, time-series and column stores)

**Niche**
- Hardware, firmware and data-center fleet reliability (specific Meta tracks)
- GPU / AI network infrastructure (RDMA / RoCE, NVLink)
- BGP, anycast, CDN, network production engineering
- eBPF and kernel tuning (scheduler, memory, TCP)

### Terms
- Fleet health, drain, rollout wave, bake time, config push
- Silent data corruption, gray failure
- Flame graph, perf, strace, tcpdump
- OOM, cgroups, page cache, I/O wait, conntrack, TIME_WAIT, NUMA
- Fan-out, hot key / hot partition, consistent hashing, DLQ

### Actions
- Debug production issues live (CPU, memory, network, disk, DNS)
- Write tools and services that remove manual operations
- Build health-check and remediation automation
- Drive post-incident fixes
- Partner with product engineers on design and reliability

### Behaviors
- Strong ownership; "my service, my pager"
- Hypothesis-driven debugging; first principles over tool tricks
- Bias to action in incidents, rigor in follow-up
- Writes code, not just scripts; cares about quality and tests
- Comfortable with scale, ambiguity, and being on call

### Design problems to practise
- Global load balancing / traffic management
- Distributed job scheduler
- Service discovery and config distribution
- Safe config rollout system
- Fleet auto-remediation
- Large-scale logging pipeline

---

# End


## Common Core (Needed in All Four Roles)

- Cloud fundamentals: AWS most requested, then GCP, then Azure
- VMs and hybrid cloud (most production apps still run on VMs)
- Linux fundamentals and networking (TCP, DNS, load balancing)
- Coding / scripting: Python and Go most requested; Bash; Java / C++ in some companies
- Security basics (IAM, least privilege)
- AI-assisted engineering: using AI coding tools and agents safely and effectively (prompt / context engineering)
- Cost awareness (cloud cost optimisation)
- Communication: RFCs, design reviews, incident updates, executive summaries
- System design interview round (large-scale design with failure modes; practise the role-specific problems above)

---

## Quick Role Differences

| Role | Main question it answers |
|---|---|
| SRE | "Is it reliable enough, and how do we prove it?" |
| DevOps | "How do we ship changes fast and safely?" |
| Platform Engineering | "How do we make developers productive via self-service?" |
| Production Engineering | "How do we run and optimize large systems with code?" |

---

## Removed After Verification (no evidence found, or too narrow)

- Renovate / Dependabot, Cluster API / vCluster, Gateway API, Kueue / Ray / KServe by name, OpenCost / Kubecost by name
- GreenOps, SPACE / DX Core 4 by name, GitHub OIDC hardening, EU DORA / NIS2
- Workload identity, Cilium, Crossplane, Backstage, SBOM / SLSA and chaos engineering are kept only as Niche

## Sources and Caveats

- Surveys: Grafana Observability Survey 2025 and 2026; DORA 2024 and 2025 reports; CNCF State of Cloud Native Development Q1 and Q3 2026; CNCF Technology Radar Q3 2026; State of Platform Engineering Vol. 3; Stack Overflow Developer Survey 2025.
- Job postings: Greenhouse (about 177 postings), LinkedIn (about 67 recent), Ashby (25), Palantir (42), Amazon DevOps (12), Google Staff SRE and Meta Production Engineer descriptions. Percentages are rough keyword counts on small samples and skew toward security and networking companies.
- Not verified: Gartner platform engineering predictions (blocked), Stack Overflow cloud and tool percentages (image-only charts), CNCF 2024 survey figures, Catchpoint SRE Report 2025 figures, Meta's own careers page (blocked).
- Survey interest is not the same as hiring requirements. AIOps, OpenTelemetry and AI platforms are strong in surveys but appear in far fewer postings.
