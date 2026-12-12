# Platform Engineering Rapid-Fire Interview Questions – In-Depth Technical, 1–2 Line Answers (Product-Company Mindset)

> How to use: read the question, answer in 1–2 lines, then check. These go **deeper than the SRE set** – Kubernetes internals, tenancy, IaC at scale, GitOps, policy, identity, landing zones, developer platform design.
>
> Product-company lens for every answer: **the platform is a product, developers are customers.** Talk about **cognitive load, adoption, time-to-first-deploy, guardrails-not-gates, blast radius, cost per team, and platform SLOs.**

---

## 0. Facts & numbers to memorise

| Item | Value |
|---|---|
| DORA metrics | Deployment frequency · lead time for changes · change failure rate · time to restore |
| PSA levels / modes | privileged · baseline · restricted / enforce · audit · warn |
| Admission order | Mutating webhooks → schema validation → validating webhooks (+ ValidatingAdmissionPolicy/CEL) → persist to etcd |
| etcd | Raft quorum (3 nodes tolerate 1 failure, 5 tolerate 2) · default DB quota 2 GB (recommended max ~8 GB) |
| Kubelet default max pods | 110 per node (cloud CNIs may lower/raise: EKS depends on ENIs × IPs) |
| Eviction defaults (hard) | memory.available < 100Mi · nodefs.available < 10 % · imagefs.available < 15 % |
| Backstage entity kinds | Component, API, Resource, System, Domain, Group, User, Template, Location |
| Crossplane building blocks | XRD → Composite Resource (XR) → Claim · Composition (pipeline of Functions) · Providers/ProviderConfig · Managed Resources |
| Gateway API objects | GatewayClass → Gateway → HTTPRoute/GRPCRoute |
| Terraform exit codes (`plan -detailed-exitcode`) | 0 no change · 1 error · 2 changes |
| EKS pods per node | `ENIs × (IPs per ENI − 1) + 2` (without prefix delegation) |
| OIDC token claims used for trust | `iss` (issuer) · `sub` (subject) · `aud` (audience) |

---

## 1. Platform engineering fundamentals & product thinking

1. **Platform engineering vs DevOps vs SRE?** DevOps is a culture, SRE ties reliability to SLOs, platform engineering productises shared capabilities (self-service, golden paths) to reduce developer cognitive load.
2. **What does "platform as a product" mean?** Internal customers, a roadmap, user research, SLOs, docs, support and adoption metrics – not a ticket queue.
3. **Golden path vs golden cage?** A golden path is the easiest supported route with escape hatches; a cage forces one way and drives teams to bypass you.
4. **Thinnest Viable Platform?** The smallest set of capabilities that removes the most developer pain; grow from measured need, not tool wish-lists.
5. **What is cognitive load in this context?** The amount developers must learn to ship (K8s, IAM, Terraform, observability); the platform hides undifferentiated heavy lifting.
6. **Team Topologies interaction modes?** X-as-a-Service (default), facilitation (enable teams), collaboration (build something new together, time-boxed).
7. **How do you measure platform success?** DORA, time-to-first-deploy, time-to-provision, adoption %, tickets per team, DevEx survey/NPS, platform SLOs.
8. **How do you drive adoption without mandating?** Design partners, solve the top pain first, make it the easiest path, free extras (dashboards, canary), enforce only security-critical controls.
9. **How do you handle teams that deviate?** Offer extension points; if they diverge, they own the cost; repeated deviations become roadmap input.
10. **Build vs buy vs adopt OSS?** Don't build commodity; adopt OSS (Argo, Kyverno, Backstage) where flexibility matters; buy managed where operating it adds no differentiation; build only the glue encoding your standards.
11. **What is a platform SLO?** Reliability target for the platform itself: pipeline success rate/duration, claim-to-ready time, cluster API availability, portal availability.
12. **Why does platform reliability matter more?** It multiplies: one fault becomes N teams' outage (and can block fixes if CI shares the fault).
13. **How do you prioritise a platform backlog?** Impact on developer time and risk × number of teams affected ÷ effort; validate with usage data and interviews.
14. **How do you sunset a platform feature?** Usage metrics, deprecation notice, migration tool, grace period (N-1 support), then remove – avoid permanent dual maintenance.
15. **What's the biggest platform failure mode?** Building without customers: low adoption, shadow platforms, and a platform team that becomes a bottleneck.
16. **Self-service with guardrails – define.** Teams act without approvals for the common case because policy-as-code makes unsafe actions impossible or auto-rejected.
17. **Platform team size/shape?** Small core (product manager, platform engineers) + embedded enablement; reserve ~20 % capacity for support and toil.

## 2. Internal Developer Platform & Backstage

18. **What is Backstage?** An open-source developer portal framework: software catalog, scaffolder templates, TechDocs, plugin ecosystem.
19. **Backstage vs SaaS portals (Port, Cortex, OpsLevel)?** Backstage = max flexibility but needs real engineering to run; SaaS = faster time-to-value, less customisation.
20. **How does the software catalog get data?** `catalog-info.yaml` in repos, discovered via GitHub/other providers; ownership from Groups/Users synced from the IdP.
21. **How do you keep the catalog fresh?** Auto-discovery, CI check that owner/lifecycle exist, stale/orphan reports, ownership synced from SSO groups.
22. **How do scaffolder templates work?** Input form → actions (fetch skeleton, publish repo, open PRs, register in catalog, custom actions like PagerDuty/Slack) → everything auditable via Git.
23. **Template drift problem?** Scaffolding is a one-time copy; avoid it by putting logic in versioned shared artifacts (Helm library chart, pipeline library) and rolling updates via Renovate.
24. **Why must the portal not be a hard dependency?** Pipelines and deploys should keep working if the portal is down – the portal creates PRs/API calls, it doesn't execute delivery.
25. **How do you secure Backstage?** SSO/OIDC, the permission framework (RBAC), least-privilege tokens (GitHub App), secrets via a manager, audit logs, network restrictions.
26. **Scaling Backstage?** Managed Postgres, multiple replicas, tune catalog processing intervals, use event-driven (webhook) providers, avoid GitHub rate limits with a GitHub App.
27. **Upgrade pain in Backstage?** Monthly releases with breaking changes – keep custom code minimal, use `versions:bump` regularly, test in staging.
28. **What is a "production readiness scorecard"?** Per-service checks (SLO, owner, runbook, on-call, alerts, backups) shown in the portal to drive standards without police work.
29. **Which plugins add most value?** Kubernetes/ArgoCD status, CI history, on-call (PagerDuty), SLO card, docs, cost – put operational context where developers already look.
30. **How do you generate docs for the platform API?** TechDocs from Markdown in repos, plus schema-generated reference (XRD/OpenAPI), examples and a quickstart.
31. **Ephemeral/preview environments – value?** Per-PR environments cut integration contention and speed feedback; need TTL, cost caps and auto-destroy.
32. **How do you collect developer feedback?** Quarterly DevEx survey, office hours, support-channel analysis, usage analytics, design-partner reviews.

## 3. Kubernetes internals (platform-level depth)

33. **What is the controller pattern?** Controllers watch desired state (via informers), compare with actual, and reconcile – level-triggered and idempotent.
34. **Informers and work queues?** Informers cache objects locally via list+watch and push keys to a rate-limited work queue consumed by reconcile workers.
35. **Why level-triggered, not edge-triggered?** Missed events don't matter; each reconcile looks at current state, making controllers robust to restarts and drops.
36. **What are finalizers?** Keys that block deletion until a controller cleans up external resources; a stuck finalizer = stuck-Terminating object.
37. **ownerReferences?** Link dependents to owners for garbage collection (delete owner → cascade).
38. **Leader election?** Only one replica of a controller acts (Lease object) to avoid double-reconciling; others stand by for HA.
39. **resourceVersion and optimistic concurrency?** Each update carries a version; conflicting writers get a 409 and retry – prevents lost updates.
40. **Server-side apply?** The API server tracks field ownership (managedFields), enabling multiple controllers/tools to co-manage an object and surfacing conflicts.
41. **CRD vs aggregated API?** CRDs are declarative and easy (stored in etcd); aggregated APIs need your own server for custom storage/logic.
42. **Operator – what is it?** A custom controller + CRDs encoding operational knowledge for an application (install, upgrade, backup, failover).
43. **Admission chain?** Mutating → schema validation → validating (webhooks, ValidatingAdmissionPolicy) → persisted; webhooks add latency and a failure mode.
44. **ValidatingAdmissionPolicy (CEL)?** In-process, webhook-free validation rules using CEL – lower latency/risk than external webhooks for simple policies.
45. **API Priority and Fairness?** Classifies requests into flows/priority levels so a noisy client can't starve critical traffic.
46. **What stresses the API server?** Large LISTs without pagination/resourceVersion, watch storms, too many objects/events, chatty controllers, heavy webhooks.
47. **etcd performance factors?** Disk fsync latency, DB size, object churn, large objects (1 MiB-ish limits); compact/defrag and keep objects small.
48. **Why not run 10k nodes in one cluster?** Control-plane limits (etcd, API, scheduler throughput), blast radius, upgrade risk – shard into multiple clusters.
49. **Scheduler basics?** Filter (predicates) nodes then score them; honours requests, affinity, taints, topology spread, priority/preemption.
50. **Scheduler bin-packing vs spreading?** Default favours spread (LeastAllocated); cost-focused platforms tune toward MostAllocated plus autoscaler consolidation.
51. **PriorityClass and preemption?** Higher-priority pods can evict lower ones to schedule; use for platform-critical and tier-1 workloads.
52. **Kubelet eviction?** Under node pressure it evicts BestEffort/over-request pods first based on thresholds (memory.available, nodefs, imagefs).
53. **How is CPU enforced?** CFS quota for limits (throttling) and cpu.shares for requests (relative weight under contention).
54. **How is memory enforced?** cgroup limit → OOM kill when exceeded; requests only affect scheduling and eviction ranking.
55. **Container runtime stack?** kubelet → CRI → containerd → runc (OCI runtime); images are layered OCI artifacts with snapshotters.
56. **What replaced dockershim?** containerd/CRI-O directly via CRI; use `crictl`/`ctr`, not `docker`, on nodes.
57. **Pod lifecycle on termination?** Endpoint removal and preStop run, SIGTERM sent, grace period, then SIGKILL – readiness removal and LB deregistration race with SIGTERM.
58. **Static vs mirror pods?** Kubelet runs static pods from local manifests (used for control-plane components) and creates read-only mirror pods in the API.
59. **How do Services get endpoints?** EndpointSlices maintained from ready pods; kube-proxy or eBPF dataplane programs the rules.
60. **kube-proxy modes?** iptables (default), IPVS (scales better), nftables; eBPF CNIs (Cilium) can replace it entirely.
61. **ConfigMap/Secret limits and behaviour?** ~1 MiB object limit; Secrets are base64 (not encrypted) unless etcd encryption at rest (KMS provider) is enabled; env vars don't hot-reload, mounted files do.
62. **Helm vs Kustomize?** Helm = templated packages with release lifecycle; Kustomize = patch-based overlays on plain YAML; many platforms use Helm for packaging + Kustomize/values layering per env.
63. **How does Helm store release state?** As Secrets in the namespace (release history) – limit history and watch size for etcd bloat.
64. **Why can `helm upgrade` fail on CRDs?** Helm installs CRDs from `crds/` once but doesn't upgrade them – manage CRDs separately (own chart/ArgoCD app, server-side apply).
65. **How do you debug a stuck Terminating namespace?** Find remaining resources/finalizers (`kubectl api-resources --verbs=list`, APIService/webhook issues); fix the controller, don't blindly patch finalizers.

## 4. Multi-tenancy, isolation & policy

66. **Namespace-per-team: what does it isolate?** Names, RBAC, quotas, and policy scope – not the kernel or the node; it's a soft boundary.
67. **Levels of tenancy isolation?** Namespaces (soft) → dedicated node pools (taints) → virtual clusters (vcluster) → sandboxed runtimes (gVisor/Kata) → separate clusters/accounts (hard).
68. **ResourceQuota vs LimitRange?** Quota caps namespace totals (CPU, memory, object counts); LimitRange sets per-pod/container defaults and min/max.
69. **Noisy neighbour mitigations?** Quotas, requests/limits defaults, PriorityClasses, dedicated pools for batch, pod anti-affinity, node pressure alerts.
70. **Pod Security Admission?** Built-in enforcement of Pod Security Standards (privileged/baseline/restricted) per namespace via labels, in enforce/audit/warn modes.
71. **Kyverno vs OPA Gatekeeper?** Kyverno = Kubernetes-native YAML policies (validate/mutate/generate/verifyImages); Gatekeeper = Rego constraint templates, general-purpose language, steeper learning curve.
72. **Audit → enforce rollout?** Run policies in audit mode, publish reports, give teams a deadline, then enforce; exceptions via time-boxed PolicyException.
73. **How do you prevent a policy engine outage from blocking deploys?** HA replicas, exclude kube-system/platform namespaces, appropriate failurePolicy, tuned timeouts, monitor webhook latency.
74. **Generate policies – example use?** Auto-create default NetworkPolicy, quota, LimitRange, PDB or RoleBindings when a namespace is created.
75. **How do you enforce image provenance?** Kyverno `verifyImages` (cosign signatures/attestations), approved registries, digest pinning.
76. **NetworkPolicy semantics?** Additive allow-lists selected by pod; once any policy selects a pod for a direction, everything else in that direction is denied; CNI must enforce it.
77. **Beyond NetworkPolicy?** Cilium L7/FQDN policies, service-mesh AuthorizationPolicy with mTLS identity, egress gateways.
78. **RBAC best practices?** Group-based via OIDC, least privilege, no wildcards, namespaced Roles over ClusterRoles, no standing cluster-admin, audit regularly.
79. **How do humans authenticate to clusters?** OIDC via the corporate IdP (kubelogin), short-lived tokens, groups mapped to RoleBindings; break-glass with approval and audit.
80. **How do you handle cross-tenant ingress host collisions?** Policy to enforce unique hosts per namespace/domain ownership, or per-team Gateways/delegated routes.
81. **When do you give a tenant a dedicated cluster?** Regulatory isolation, hostile/untrusted workloads, very different upgrade cadence, or extreme noisy-neighbour risk.
82. **What is vcluster?** A virtual control plane running inside a host namespace – tenants get their own API server/CRDs with lower cost than a full cluster.
83. **Namespace lifecycle automation?** Generate namespace + quota + policies + RBAC + identity from a tenant spec in Git (namespace-as-a-service).

## 5. GitOps & delivery platform

84. **GitOps principles?** Declarative desired state in Git, versioned/immutable, pulled and continuously reconciled by an agent, with drift correction.
85. **ArgoCD vs Flux?** Argo = UI-centric, Applications/ApplicationSets, broad adoption; Flux = toolkit of controllers, Git-native and composable; both are valid.
86. **ArgoCD components?** API server, repo-server (renders manifests), application-controller (reconciles), Redis, dex/SSO; controller can be sharded.
87. **ApplicationSet generators?** List, cluster, Git (directories/files), matrix/merge, pull-request, SCM provider – generate many Applications from one template.
88. **App-of-apps vs ApplicationSet?** App-of-apps is a parent Application managing child Applications; ApplicationSet templates Applications from generators and scales better.
89. **Sync waves and hooks?** Waves order resource creation; PreSync/PostSync hooks run jobs (migrations, smoke tests) around a sync.
90. **Why does an app show OutOfSync forever?** Controllers/webhooks mutate fields (HPA replicas, injected sidecars) – use `ignoreDifferences` and server-side apply.
91. **Prune risk?** `prune: true` deletes resources removed from Git; protect stateful objects with `Prune=false` sync options and review diffs.
92. **How do you scale ArgoCD to thousands of apps?** Shard controllers, tune reconciliation timeout, webhooks instead of polling, scale repo-server and cache, split instances.
93. **Promotion model in GitOps?** Same artifact digest promoted by PRs per environment/cluster ring (dev → stage → prod), with automated checks and approvals.
94. **Secrets in GitOps?** Never plain; External Secrets Operator, Sealed Secrets or SOPS with KMS; Git holds references or ciphertext.
95. **Monorepo vs polyrepo for config?** Monorepo = easier discovery/atomic changes; polyrepo = clearer ownership/permissions – use CODEOWNERS and path-based rules either way.
96. **Rollback in GitOps?** `git revert` of the change (or pin previous digest); the controller reconciles back – auditable and fast.
97. **Progressive delivery add-on?** Argo Rollouts/Flagger for canary/blue-green with metric analysis and automated abort.
98. **Drift – what do you do?** Auto-heal (selfHeal) for platform-owned config; alert on manual changes; block console/kubectl writes in prod via RBAC/policy.
99. **Pull vs push deploy model trade-offs?** Pull needs only outbound access and keeps creds in-cluster; push is simpler to start but spreads cluster credentials and lacks continuous reconciliation.
100. **How do you gate prod syncs?** PR approvals/CODEOWNERS, sync windows, automated pre-checks, health-based progressive rollout across clusters.

## 6. IaC at scale, abstractions & Crossplane

101. **Terraform state design at scale?** One state per component per environment/account, remote encrypted backend with locking, restricted access – small blast radius, fast plans.
102. **Module registry strategy?** Versioned (semver) opinionated modules with secure defaults, examples and tests; consumers pin versions and upgrade via Renovate.
103. **Terragrunt/Atlantis role?** Terragrunt DRYs config and orchestrates dependencies; Atlantis runs plan/apply from PRs with locking and RBAC.
104. **Policy-as-code in IaC pipeline?** Checkov/OPA/conftest on plan/JSON, Sentinel in TFC; fail PRs on public buckets, missing encryption/tags, forbidden regions.
105. **How do you keep humans out of prod?** CI-only applies via OIDC roles, read-only human access, SCP/Azure Policy/Org Policy denying console writes, break-glass with audit.
106. **Terraform vs Crossplane?** Terraform = mature push-based plan/apply, huge ecosystem; Crossplane = Kubernetes-native control plane with continuous reconciliation and a developer-facing API, but steeper debugging and provider maturity gaps.
107. **XRD, XR, Claim?** XRD defines the API schema; XR is the cluster-scoped composite instance; Claim is the namespaced, team-facing request that creates an XR.
108. **What is a Composition?** Maps an XR to a set of managed resources (per cloud) – today as a pipeline of Composition Functions.
109. **Composition Functions – why?** They replace in-YAML patching with real logic (Go templating, KCL, Python) in a pipeline, making complex compositions testable.
110. **Safe composition rollouts?** CompositionRevisions with manual update policy so changes roll out per claim/ring rather than mutating all resources at once.
111. **`deletionPolicy: Orphan` – why default for stateful?** Deleting a claim must not delete a production database; Orphan removes Crossplane's object but leaves the cloud resource.
112. **Crossplane `Usage` and `managementPolicies`?** `Usage` blocks deleting resources others depend on; `managementPolicies` (e.g., Observe) let you import/observe without controlling.
113. **ProviderConfig and identity?** Credentials/config per cloud account; use workload identity (IRSA/Azure WI/GCP WI) and separate ProviderConfigs per account/env for blast radius and cost isolation.
114. **CRD explosion problem?** Large providers install thousands of CRDs, stressing API server/memory – use provider families and install only needed services.
115. **Reconcile storms/cloud throttling?** Many managed resources polling cloud APIs hit rate limits – tune poll interval and max-reconcile-rate, split providers/accounts.
116. **Abstraction leakage – how to handle?** Tiered capabilities, optional provider-specific fields via an extension block, and a guarded native pass-through for tier C.
117. **API portability vs data portability?** Changing `placement.cloud` for a stateful resource creates a new instance; moving data needs replication/migration tooling and a plan.
118. **How do you version a platform API?** alpha → beta → v1 with conversion/compatibility rules, deprecation windows, changelog, and usage telemetry to retire old versions.
119. **How do you test compositions?** `crossplane render`/schema validation in CI, e2e tests in sandbox accounts per cloud (Chainsaw/Kuttl), capability contract tests (connect, write, read).
120. **When is Terraform still the right tool?** Foundational, low-churn infra (landing zone, networks, cluster bootstrap) and anything outside the capability catalogue.
121. **Cluster API – what is it?** Declarative lifecycle management of Kubernetes clusters (create/upgrade/scale) as Kubernetes resources across providers.
122. **Terraform drift vs Crossplane drift?** Terraform sees drift only when run; Crossplane continuously reconciles and overwrites manual changes (good for compliance, risky for emergency hotfixes).

## 7. Cluster lifecycle, upgrades & fleet management

123. **K8s upgrade strategy?** Preflight (deprecated APIs, add-on compat, quotas, IPs, PDBs, backups) → non-prod ring → control plane → add-ons → nodes via blue/green or surge → SLO-gated promotion.
124. **In-place vs blue/green cluster upgrades?** In-place is cheaper but riskier; blue/green clusters give instant rollback at higher cost and need traffic/data handling.
125. **Can you roll back a control-plane upgrade?** Managed services (EKS/AKS/GKE) don't support it – rehearse in lower rings and keep node-level rollback.
126. **How do you find deprecated APIs pre-upgrade?** `pluto`/`kubent`, `apiserver_requested_deprecated_apis` metric, manifest linting in CI, per-team reports.
127. **Why do drains hang?** PDBs with maxUnavailable 0/single replica, local storage, finalizers, long terminationGracePeriod; enforce PDB policy and drain timeouts.
128. **Node image strategy?** Immutable AMIs/images (Bottlerocket/AL2023/Ubuntu) pinned and rolled by ring; avoid in-place patching.
129. **Karpenter key concepts?** NodePool (constraints/limits/disruption), EC2NodeClass (AMI/subnet/SG), consolidation, drift replacement, interruption handling.
130. **Karpenter disruption risks?** Aggressive consolidation evicts pods; use disruption budgets, `do-not-disrupt`, PDBs and graceful shutdown.
131. **Cluster Autoscaler vs Karpenter?** CA scales predefined node groups slowly; Karpenter picks right-sized instances just-in-time and bin-packs/consolidates.
132. **Fleet management approach?** Clusters registered with labels (cloud/env/ring) and add-ons delivered via ApplicationSet cluster generator; versions promoted by ring branch/tag.
133. **How many clusters should we run?** Per environment/region/compliance boundary, balancing blast radius, cost and ops overhead – not one per team, not one for everything.
134. **Backup/DR of the platform itself?** Rebuild from Git (Terraform + GitOps), Velero/CSI snapshots for state, etcd backups for self-managed, restore drills.
135. **Platform add-ons – what's the minimum set?** CNI/CoreDNS, ingress/Gateway, cert-manager, external-dns, external-secrets, policy engine, metrics/logs agents, autoscaler, backup, cost tool.
136. **IP planning for clusters?** Non-overlapping CIDRs from IPAM, secondary CIDR/prefix delegation or overlay for pods, size subnets for surge during upgrades.
137. **How do you automate cluster creation?** Terraform/Cluster API module with versioned inputs → registers in ArgoCD → add-ons sync → conformance/smoke tests → handed to tenants.
138. **Conformance testing?** Sonobuoy (CNCF conformance) plus custom smoke tests (PVC, ingress+cert, DNS, secret sync, policy deny, identity).

## 7b. Networking & traffic

139. **CNI types and trade-offs?** Overlay (VXLAN/Geneve; simple, encap overhead) vs routed/VPC-native (AWS VPC CNI, Azure CNI, GKE alias IPs; native IPs but IP-hungry) vs eBPF (Cilium; observability, policy, kube-proxy replacement).
140. **AWS VPC CNI IP behaviour?** Pre-allocates warm ENI/IPs per node (WARM_ENI/IP targets) – can exhaust subnets; prefix delegation or custom networking mitigates.
141. **Ingress vs Gateway API?** Ingress is simple L7 with annotation sprawl; Gateway API is role-oriented (GatewayClass/Gateway/Route), more expressive and portable.
142. **Service mesh – when worth it?** When you need uniform mTLS, traffic shaping, retries/timeouts and telemetry across many services; otherwise adds latency, complexity, and resource cost.
143. **Sidecar vs ambient mesh?** Sidecars inject a proxy per pod (resource/lifecycle overhead); ambient uses node-level ztunnel (+ optional waypoints) to cut overhead.
144. **mTLS identity in meshes?** SPIFFE IDs issued per workload (service account), used by AuthorizationPolicy for service-to-service authz.
145. **CoreDNS tuning for platforms?** NodeLocal DNSCache, autoscaled replicas, PDB + anti-affinity, `ndots` reduction, caching, monitor latency/SERVFAIL.
146. **Egress control patterns?** NAT with fixed EIPs for allow-lists, egress gateways, FQDN policies, VPC endpoints/private links, deny-by-default.
147. **Cross-cluster service discovery?** Cilium Cluster Mesh, Istio multi-cluster, MCS API, or API gateway/DNS – keep cross-cluster calls deliberate (latency, failure coupling).
148. **L4 vs L7 LB in platform?** L4 (NLB) for TCP/TLS passthrough and static IPs; L7 (ALB/Gateway) for host/path routing, WAF and auth integration.
149. **Cert management at scale?** cert-manager with ClusterIssuers (ACME DNS-01 or private CA), automatic renewal, expiry alerts, central domain ownership delegation.

## 8. Cloud foundation, accounts & identity

150. **Why multiple accounts/subscriptions/projects?** Isolation boundary for IAM, blast radius, quotas, billing, and compliance scoping – automated via vending.
151. **AWS Organizations building blocks?** Management account (minimal use), OUs, SCPs, delegated admin accounts (security, logging), Control Tower/AFT for baselines.
152. **SCP vs IAM policy vs permission boundary?** SCP = max permissions for accounts; IAM policy = grants; boundary = max for a role/user; effective = intersection of all that apply.
153. **Azure landing-zone equivalents?** Management groups, Azure Policy initiatives, subscription vending, hub-spoke/vWAN, Defender for Cloud; GCP: org/folders/projects, Org Policy, Shared VPC.
154. **Account vending flow?** Request as code (PR) → pipeline creates account/subscription/project → baseline (logging, guardrails, network, budgets, identity) → outputs registered in catalog.
155. **Transit Gateway vs peering vs PrivateLink?** TGW = hub routing at scale; peering = point-to-point, non-transitive; PrivateLink = expose a service privately without routing whole networks.
156. **Avoiding CIDR overlap?** Central IPAM (AWS VPC IPAM/NetBox) with automated allocation in vending; reserve ranges per cloud/env/region.
157. **Workforce vs workload identity?** Workforce = humans via SSO (SAML/OIDC, SCIM); workload = services via OIDC federation/IRSA/Workload Identity (no static keys).
158. **OIDC federation trust mechanics?** Cloud trusts the issuer; the token's `iss/sub/aud` claims are matched in a trust policy to allow assuming a specific role.
159. **IRSA vs EKS Pod Identity?** IRSA uses OIDC provider + SA annotation per cluster; Pod Identity uses an EKS agent and associations – simpler cross-cluster role reuse.
160. **How do you do JIT privileged access?** Time-boxed elevation with approval (Entra PIM, AWS TEAM/Identity Center), ticket-linked, session logged, auto-expire.
161. **Break-glass design?** Vaulted creds, hardware MFA, approvals, alert on use, rotation and review afterwards; tested regularly.
162. **Central logging architecture?** Org-level CloudTrail/Activity/Audit logs to a locked-down log-archive account (object lock, KMS, replication), with SIEM ingestion.
163. **Tagging strategy?** Mandatory `team`, `cost-center`, `env`, `owner`, `tier`, data classification – enforced by policy and inherited from account metadata.
164. **Cost guardrails for sandboxes?** Budgets with actions, allowed-service lists, TTL tags, scheduled nuke, GuardDuty/anomaly alerts.
165. **How do you roll out a landing-zone change safely?** Version the baseline, test in a canary/sandbox account, ring by OU, plan across sample accounts, drift detection, rollback by pinning previous module version.
166. **SCP gotchas?** Over-broad denies break global services (IAM, CloudFront, Route 53); use `NotAction`/conditions, test in sandbox OU, keep break-glass exceptions.

## 9. Security & supply chain on the platform

167. **Secrets architecture?** Central manager (Vault/cloud) → External Secrets/CSI to pods; short-lived/dynamic where possible; rotation and audit; etcd encryption.
168. **Vault HA essentials?** Raft integrated storage over 3/5 nodes, auto-unseal via KMS, audit devices, snapshots, perf standbys/DR replication, one-node-at-a-time operations.
169. **Dynamic secrets benefit/risk?** Short-lived DB creds shrink blast radius, but apps must handle lease expiry/rotation (pool max lifetime < TTL).
170. **SBOM, signing, provenance?** SBOM = component inventory; signature = integrity/authenticity (cosign); provenance (SLSA/in-toto) = who built what from which source.
171. **SLSA in one line?** Levels of build-integrity assurance (scripted build, provenance, hardened/isolated builder, non-falsifiable provenance).
172. **Keyless vs key-based signing?** Keyless uses OIDC identity + transparency log (needs Fulcio/Rekor access); key-based (KMS) works in restricted/air-gapped networks.
173. **Container hardening defaults?** Non-root, read-only root FS, drop capabilities, seccomp RuntimeDefault, no privileged/hostPath, distroless/slim base.
174. **How do you handle a critical CVE across 200 services?** SBOM/inventory query → affected list by owner → mitigate (WAF/flag) → rebuild base image → rollout via pipeline rings → verify by scan.
175. **Dependency confusion defence?** Scoped/reserved package names, proxy registry routing rules, lockfiles with hashes, allow-lists.
176. **Runtime security tools?** Falco/Tetragon (eBPF) for suspicious behaviour, plus cloud threat detection; feed alerts to the same incident workflow.
177. **Zero standing privileges for platform admins?** SSO groups with JIT elevation, no static kubeconfigs, audit all admin actions.
178. **Multi-tenant secrets isolation?** Per-team paths/namespaces/policies in the secret manager; ExternalSecret stores scoped per tenant.

## 10. Observability & cost as platform services

179. **Observability-as-a-service design?** Auto-instrumentation defaults, standard labels, per-team dashboards/alerts from templates, SLO-as-code, quotas for cardinality/logs.
180. **Multi-tenant metrics?** Mimir/Cortex/Thanos with tenant IDs (e.g., X-Scope-OrgID), per-tenant limits, or per-team Prometheus agents with remote write.
181. **OTel Collector topology?** Agent (DaemonSet/sidecar) for local collection + gateway tier for processing (batching, sampling, PII scrubbing) and export.
182. **Cardinality governance?** Label allow-lists, scrape-time limits, relabel drops, per-team series budgets, dashboards of top series by team.
183. **Platform-owned alerts?** Cluster/addon health (API latency, scheduler pending, node readiness, DNS, webhook latency, ArgoCD sync failures) with their own on-call.
184. **Showback vs chargeback?** Showback reports usage/cost to teams for awareness; chargeback bills them – start with showback to build trust.
185. **How does Kubecost/OpenCost allocate?** By namespace/label using requests/usage, with shared/idle cost distribution and cloud billing integration.
186. **FOCUS?** FinOps Open Cost and Usage Specification – normalised billing schema enabling multi-cloud cost reporting.
187. **Top Kubernetes cost levers?** Right-size requests (VPA data), bin-pack/consolidate (Karpenter), Spot for tolerant workloads, schedule non-prod shutdown, cut cross-AZ/NAT traffic.
188. **Idle cost problem?** Over-requested resources and empty nodes waste money; track allocation efficiency (usage ÷ requests) per team.
189. **Platform telemetry on itself?** Adoption, template usage, pipeline duration/success, claim-to-ready time, ticket volume, DevEx survey – reviewed quarterly.

## 11. CI/CD platform

190. **Jenkins at platform scale?** Controller light (0 executors), ephemeral K8s agents, JCasC + pinned plugins, split controllers per BU, fast restore.
191. **Shared library governance?** Versioned (`@vN`), semver, unit tests (JenkinsPipelineUnit), canary adopters, deprecation policy.
192. **Build isolation – Kaniko/BuildKit vs DinD?** Rootless builders avoid privileged/socket mounts (node-root risk); registry caching replaces local layer cache.
193. **Cache strategy for builds?** Dependency proxy (Nexus/Artifactory), remote build cache, registry layer cache, test sharding, incremental monorepo builds.
194. **Break-glass CI?** A runner/path outside the primary cluster/registry so a platform fault doesn't block fixing it.
195. **How do you keep CI cheap?** Spot agents, ephemeral scale-to-zero, caching, fail-fast ordering, retention policies for artifacts/logs.
196. **PR environments design?** Namespace per PR with Helm values, ephemeral dependencies, TTL labels, cost caps and automatic teardown on close.
197. **Registry strategy?** Internal registry/pull-through cache for all external images, immutable tags, retention, vulnerability scanning, geo/cloud replication.
198. **Why block `docker.io` in prod?** Rate limits, supply-chain risk and availability dependency; mirror/approve images internally.

## 12. Multi-cloud & portability (platform view)

199. **Why multi-cloud for a platform?** Customer/regulatory demand, acquisitions, resilience or leverage – not for its own sake; it costs duplicate baseline, skills and egress.
200. **What do you standardise across clouds?** Interfaces and operating model: Kubernetes API, IaC module contracts, OIDC identity, observability schema, policy-as-code, registry/artifact flow.
201. **What do you leave cloud-native?** Differentiating managed services behind contracts (managed Postgres, queues, KMS) – avoid lowest-common-denominator.
202. **Terraform multi-provider structure?** Per-cloud root stacks calling contract modules (providers can't be chosen dynamically per resource), pipeline selects stack from a manifest.
203. **Parity contract for Kubernetes across clouds?** Same StorageClass names, IngressClass/Gateway, PSA labels, identity annotation abstraction, conformance + smoke tests.
204. **Cross-cloud networking and DNS?** Non-overlapping CIDRs, VPN/Interconnect for management/replication only, DNS forwarders per cloud, avoid chatty cross-cloud request paths.
205. **How do you control cross-cloud egress cost?** Keep requests within a cloud/cell, async replication, local caches, egress budgets and top-talker reviews.

## 13. Scenario rapid-fire ("what would you do?")

206. **Adoption of the portal is low – first move?** Interview users and design partners, fix their top pain, remove friction in the happy path, show metrics to leadership – don't add features blindly.
207. **A team demands cluster-admin?** Find the underlying need, grant scoped/JIT access or a namespace-level role; platform provides the capability instead.
208. **A tenant's batch job starves others?** Quotas + priority classes + dedicated batch NodePool with taints, add alerts and usage dashboards.
209. **Kyverno outage blocks all deploys?** Restore webhook (HA, exclusions), temporarily relax `failurePolicy`/delete webhook config with break-glass, add chaos tests and monitoring.
210. **Upgrade broke tenants via removed APIs?** Roll back node/app where possible, fix manifests, then add API-deprecation scanning to preflight and per-team reports.
211. **Node drain stuck during upgrade?** Find blocking PDB/finalizer/local storage, notify the owner, fix PDB policy; never force-delete without approval.
212. **Subnets out of IPs mid-upgrade?** Pause the roll, free IPs (scale non-prod, orphan ENIs), lower warm pool, then add secondary CIDR/prefix delegation.
213. **Image pull rate limit during node roll?** Stop the roll, switch to a pull-through cache/mirror, pre-pull critical images, enforce internal registry policy.
214. **ArgoCD slow with thousands of apps?** Shard controllers, tune reconcile timeouts, use webhooks, scale repo-server, split instances.
215. **A team's Terraform import wants to replace the prod DB?** Stop; fix argument mismatches until zero-diff, add `prevent_destroy`, peer-review any plan with replacement.
216. **Crossplane claim deletion removed a DB?** Post-incident: set `deletionPolicy: Orphan` by default, add `Usage`/Kyverno deletion guards, backups and cloud deletion protection.
217. **SCP change broke pipelines?** Roll back or add exception for the role, analyse CloudTrail AccessDenied, test SCPs in sandbox OU before wider rollout.
218. **Teams bypass the golden path?** Ask why (speed? missing feature?), fix friction or add extension points; enforce only security-critical controls.
219. **Cost spike in a shared cluster?** Allocate by namespace, find requests vs usage, runaway autoscaling, idle PVCs/LBs, cross-AZ traffic, then add quotas and budget alerts.
220. **Control-plane API latency up?** Check APF, noisy clients (audit logs), large LISTs, webhook latency, etcd health; throttle or fix the offending controller.
221. **New cloud/region onboarding request?** Business case, supported-matrix check, contract modules + conformance suite, landing zone vending, pilot team, runbooks, cost review.
222. **Two teams want conflicting platform changes?** Use data (impact, number of users), RFC with both, find a shared abstraction, timebox decision by platform product owner.

## 14. Behavioural & product-mindset one-liners

223. **Describe your platform's "customer"?** Developers and their products; I'd rather measure their lead time and satisfaction than count platform features.
224. **How do you say no to a custom request?** Show the cost to the roadmap/ops, offer the paved-road alternative or an extension point, and escalate only on business-critical gaps.
225. **How do you communicate platform changes?** Changelog, deprecation timelines, migration tooling, office hours, and per-team impact reports.
226. **How do you balance standardisation and autonomy?** Standardise undifferentiated concerns (security, CI, runtime); allow choice where it differentiates the product.
227. **How do you justify platform headcount?** Developer hours saved × cost, faster lead time, fewer incidents/audit findings, lower cloud spend.
228. **How do you run platform on-call?** Own the platform SLOs, runbooks for top failure modes, shared rota, post-incident actions into backlog, protect against burnout.
229. **First 30/60/90 days as a platform engineer?** Learn developer journey and pain, ship one quick win, baseline metrics, then roadmap with design partners.
230. **Biggest lesson from a platform migration?** Migrate in waves with design partners, automate conversion, keep old and new in parallel briefly, and measure adoption.
231. **How do you handle a platform incident affecting all teams?** Freeze changes, communicate on the internal status channel, protect tier-1, restore, then fix guardrails (blast-radius control).
232. **How do you keep docs useful?** Docs-as-code next to templates, tested examples, search, and linking errors to docs.

---

## 15. Multi-cloud deep-dive (platform view – additional)

233. **What is the platform's job in a multi-cloud company?** Give developers one consistent way to build/run/ship regardless of cloud, by standardising interfaces and operating model while hiding provider differences.
234. **Contract modules – what are they?** Same inputs/outputs across clouds with per-cloud implementations behind them (e.g., `postgres` → RDS / Flexible Server / Cloud SQL), versioned and tested in all three.
235. **Why per-cloud Terraform root stacks?** Providers can't be chosen dynamically per resource and each cloud needs its own auth; a pipeline picks the stack from a manifest.
236. **Capability tiers in a cloud-agnostic API?** A = commodity and portable (object store, Postgres, queue), B = portable with caveats (cache, search), C = cloud-native pass-through (DynamoDB, BigQuery, Cosmos).
237. **How do you avoid lowest-common-denominator?** Required core fields + optional provider extension block + guarded native pass-through; abstract intent, not every feature.
238. **Landing-zone parity across clouds?** Same *intent* via SCP / Azure Policy / GCP Org Policy (no public storage, encryption, region lock, tags), mapped in a parity matrix and tested.
239. **Workforce identity across clouds?** One IdP (Entra ID/Okta) federated to AWS IAM Identity Center (SCIM+SAML), Azure RBAC and GCP Workforce Identity Federation; JIT elevation for prod.
240. **Workload identity across clouds?** K8s ServiceAccount → IRSA/Pod Identity (AWS), Azure Workload Identity, GKE Workload Identity; CI via OIDC federation – no static keys.
241. **Fleet GitOps across clouds?** ArgoCD per cloud/cluster pulling from Git (no cross-cloud control dependency) with ApplicationSets keyed by cluster labels (`cloud`, `env`, `ring`).
242. **Parity contract for clusters?** Same StorageClass names, IngressClass/Gateway, PSA labels, NetworkPolicy behaviour, resource defaults, identity-annotation abstraction – verified by conformance + smoke tests.
243. **Cross-cloud networking principle?** Non-overlapping CIDRs from IPAM; VPN/Direct Connect/ExpressRoute/Interconnect only for management, replication and DR – not the request path.
244. **Cross-cloud DNS?** Conditional forwarders (Route 53 Resolver / Azure DNS Private Resolver / Cloud DNS forwarding) per domain; test resolution in the vending pipeline.
245. **Cost normalisation across clouds?** FOCUS-format exports into one dataset, mandatory tags/labels (GCP labels have format limits), cost per team/capability/cloud, duplicate baseline shown explicitly.
246. **Tags vs labels?** AWS/Azure use tags, GCP uses labels (restricted charset/length) – define one canonical schema and map per cloud in modules.
247. **Registry strategy across clouds?** Build once, replicate by digest to ECR/ACR/Artifact Registry (+ signatures with `cosign copy`); pull only from the local-cloud registry at runtime.
248. **Control-plane independence?** No cloud's cluster should need another cloud to run, scale or deploy – per-cloud ArgoCD, registries and break-glass runners.
249. **Platform control plane across clouds (Crossplane)?** Management cluster with provider families and per-account ProviderConfigs using workload identity; compositions per cloud behind one XRD.
250. **Checklist to onboard a new cloud/region?** Business case, supported-matrix entry, landing zone vending, network/IPAM, cluster module + conformance, add-on set, identity, observability, cost tagging, runbooks, pilot team.
251. **Vendor lock-in – balanced view?** Reduce it with portable skills and interfaces (K8s, Terraform, OTel, Postgres), but accept native services where they add value; lock-in is a risk to price, not always to eliminate.
252. **Skills strategy for multi-cloud platform teams?** Cloud champions, pairing, restricted approved-service menu, shared runbook structure, game days in each cloud.
253. **Multi-cloud pitfalls to name?** Leaky abstractions, duplicated baseline cost, egress surprises, inconsistent policies, provider-version drift, skills dilution.

---

## 16. 10 one-liners to memorise

1. **The platform is a product; developers are customers – measure adoption and lead time.**
2. **Paved road, not paved cage: easiest path wins, escape hatches exist.**
3. **Guardrails beat gates: policy-as-code, audit → enforce.**
4. **Blast radius: separate accounts, clusters per env/region, state per component, rings for every change.**
5. **Git is the source of truth; controllers reconcile; rollback = revert.**
6. **Abstract intent, not resources – but tier the abstraction; API portability ≠ data portability.**
7. **No static credentials: OIDC federation and workload identity everywhere.**
8. **The platform's own reliability multiplies – give it SLOs and break-glass paths.**
9. **Every external dependency (registry, DNS, IdP) is a risk to mirror or de-couple.**
10. **Show cost per team and per transaction – transparency drives behaviour.**
