# SRE Rapid-Fire Interview Questions – 1–2 Line Answers (Product-Company Mindset)

> How to use: read the question, answer out loud in 1–2 lines, then check. The **"Product lens"** tag shows how to sound like a product-company SRE: tie every answer to **customer impact, SLOs/error budget, speed of delivery, and cost**.
>
> Golden rule for every answer: **What is the customer impact? What is the fastest safe mitigation? How do we prevent it permanently?**

---

## 0. Numbers & facts to memorise

| Item | Value |
|---|---|
| Downtime per 30 days | 99 % = 7.2 h · 99.9 % = 43.2 min · 99.95 % = 21.6 min · 99.99 % = 4.32 min · 99.999 % = ~26 s |
| Burn-rate alerts (30-day SLO) | 14.4× over 1 h (+5 m) = 2 % budget · 6× over 6 h (+30 m) = 5 % · 3× over 24 h = 10 % · 1× over 3 d = 10 % |
| Burn rate formula | error ratio ÷ (1 − SLO) |
| HTTP | 502 bad upstream response · 503 unavailable/overloaded · 504 upstream timeout · 429 rate limited · 499 (nginx) client closed |
| Exit codes | 137 = SIGKILL (usually OOM) · 143 = SIGTERM · 139 = segfault · 1 = app error |
| HPA formula | desired = ceil(current replicas × current metric ÷ target metric) |
| Little's Law | L = λ × W (concurrency = arrival rate × time in system) |
| Terraform plan exit codes | 0 no change · 1 error · 2 changes/drift (`-detailed-exitcode`) |
| K8s rolling update defaults | maxSurge 25 %, maxUnavailable 25 % |
| Pod DNS default | `ndots:5` (many search-domain lookups) |
| Prometheus | `rate()` range ≥ 4× scrape interval · staleness lookback 5 min |
| TIME_WAIT | 2 × MSL (~60 s) on the side that closes first |
| AWS NAT Gateway | ~55,000 simultaneous connections per (destination IP, port, protocol) |

---

## 1. SRE fundamentals, SLIs, SLOs, error budgets

1. **SRE vs DevOps?** DevOps is a culture; SRE is a concrete engineering implementation of it with SLOs, error budgets and a toil cap. *Product lens:* SRE turns "be reliable" into a measurable contract with product.
2. **SLI, SLO, SLA?** SLI = measurement (good ÷ valid events); SLO = internal target; SLA = external contract with penalties, always looser than the SLO.
3. **What is an error budget?** 1 − SLO: the amount of unreliability we can "spend". It balances feature velocity against reliability.
4. **Budget exhausted – what happens?** Freeze risky releases and prioritise reliability work until it recovers (policy agreed with product beforehand).
5. **Budget barely used – what then?** We are too reliable: ship faster, take more risk, run chaos experiments.
6. **Why not 100 %?** Cost rises steeply per nine, users' own networks are ~99.9 %, and it freezes innovation.
7. **What makes a good SLI?** A ratio of good to valid events measured as close to the user as possible (edge/RUM), tied to a critical user journey.
8. **How do you pick an SLO?** From 30–90 days of data plus what the business needs for that journey; don't start at 99.99 % because it sounds good.
9. **Availability SLI example?** Non-5xx (and non-timeout) valid requests ÷ total valid requests, excluding health checks.
10. **Latency SLI example?** % of requests faster than a threshold (e.g., 500 ms), not an average; align the histogram bucket to the threshold.
11. **Why not alert on average latency?** Averages hide the tail; use percentiles/threshold ratios, and never average percentiles across pods.
12. **Burn rate?** How fast the budget is consumed relative to plan: error ratio ÷ (1 − SLO); 1× means the budget lasts exactly the window.
13. **Why multi-window, multi-burn-rate alerts?** Long window proves significance; short window makes the alert reset fast; mix of fast and slow burn catches both outages and slow bleed.
14. **Symptom vs cause alerting?** Page on user-visible symptoms (SLO burn); use causes (CPU, disk) for tickets and dashboards.
15. **Four golden signals?** Latency, traffic, errors, saturation.
16. **RED vs USE?** RED (rate, errors, duration) for services; USE (utilisation, saturation, errors) for resources.
17. **MTTD / MTTA / MTTR / MTBF?** Detect, acknowledge, restore, time between failures. Cheapest win is lowering MTTD and MTTR.
18. **Serial dependency math?** Availabilities multiply: three 99.9 % hard dependencies ≈ 99.7 %.
19. **What is toil?** Manual, repetitive, automatable, tactical work that scales with the service; keep it under ~50 % of SRE time.
20. **How do you reduce toil?** Automate the top repeat tasks, self-service, auto-remediation, delete noisy alerts, fix root causes. *Product lens:* toil saved = engineer-hours given back to roadmap.
21. **How do you set error-budget policy with product?** Agree in writing before incidents: thresholds, actions (freeze, review), exceptions, who decides.
22. **How do you handle SLOs for low-traffic services?** Synthetic probes for baseline traffic, longer windows, minimum-traffic conditions, ticket-only alerts.
23. **Per-service vs global SLO?** Both: global edge SLO shows customer truth, per-service/cell SLOs show ownership; a global average can hide a small-tenant outage.
24. **SLO vs SLA gap?** Keep SLO tighter than SLA so you act before contractual penalties.
25. **How do you prove reliability work is worth it?** Express in business terms: downtime minutes × revenue/min, SLO attainment, incident count, MTTR, toil hours saved.

## 2. Incident management & on-call

26. **First 5 minutes of a Sev-1?** Acknowledge, assess customer impact, declare severity, open a bridge, assign IC/ops/comms/scribe, ask "what changed?".
27. **Mitigate or root-cause first?** Mitigate first (rollback, shift traffic, shed load, disable feature); debug after customers are safe.
28. **Rollback vs fix-forward?** Rollback when it's a known-good, fast and safe action; fix-forward only if rollback is unsafe (e.g., irreversible migration).
29. **What does the Incident Commander do?** Coordinates and decides; does not debug. Keeps one bridge, one change at a time, a timeline and update cadence.
30. **Comms cadence?** Internal and status-page updates every 15–30 min even if "no change"; say impact, mitigation, next update time.
31. **How do you avoid conflicting changes in an incident?** One person makes changes, announced in channel; everything logged by the scribe.
32. **What goes in a postmortem?** Impact, timeline, root cause + contributing factors (5 whys), what went well/badly/lucky, action items with owners and due dates.
33. **Why blameless?** People hide information when blamed; fix systems and guardrails, not individuals.
34. **How do you track postmortem actions?** Tickets with owner, priority and SLA; review weekly; unresolved repeat causes escalate to leadership.
35. **Severity levels – how defined?** By customer impact and SLO burn (revenue path, % users, data loss), not by how loud the alert is.
36. **How do you reduce pager fatigue?** SLO-based paging, dedup/grouping, runbooks, delete noisy alerts, auto-remediate, target < 2 pages per 12-hour shift.
37. **What makes a good runbook?** Symptom, impact, dashboards, commands, decision points, rollback, owner, last-reviewed date – tested in game days.
38. **Escalation policy?** Primary → secondary → manager within defined minutes; no single person is a dependency.
39. **Healthy on-call?** Follow-the-sun or fair rota, handoff notes, compensation/time off after bad nights, shadowing for new people.
40. **How do you run a game day?** Hidden scenario, steady-state hypothesis, small blast radius, stop conditions, scribe measures detection/decision/recovery times, track fixes.
41. **"Is it us or the provider?"** Compare cells/regions/services, check change log and provider health feeds; open a provider case early but never wait for their RCA to mitigate.
42. **How do you handle a customer-facing incident message?** Honest, specific, no blame, no speculation; impact, workaround, next update time. *Product lens:* trust is part of reliability.
43. **When do you declare an incident over?** SLIs back within SLO for a sustained period, root mitigation verified, follow-up owner assigned.
44. **What is a near miss and why record it?** An incident that almost happened; free learning without customer impact.
45. **How do you measure incident response quality?** MTTD, MTTA, MTTR, time to mitigate, % incidents with postmortem, repeat-incident rate.

## 3. Kubernetes

46. **CrashLoopBackOff – how debug?** `kubectl describe` (exit code/events), `logs --previous`, check probes, config/secrets, OOM, dependency failures.
47. **Exit code 137?** SIGKILL, typically OOMKilled – check memory limit vs usage and JVM/off-heap sizing.
48. **Pod Pending causes?** Insufficient CPU/memory, taints/affinity, unbound PVC, quota, IP/pod-limit exhaustion – `describe pod` events show which.
49. **ImagePullBackOff causes?** Wrong tag, auth/imagePullSecret, registry rate limit, network/NAT, image missing for that arch.
50. **Requests vs limits?** Requests drive scheduling and guaranteed share; limits are hard caps (CPU throttled, memory OOM-killed).
51. **Why can CPU look fine but latency be bad?** CFS throttling at the CPU limit – check `container_cpu_cfs_throttled_periods_total`; raise/remove CPU limits for latency-critical pods.
52. **QoS classes?** Guaranteed (requests=limits), Burstable, BestEffort; BestEffort is evicted first.
53. **HPA vs VPA vs Cluster Autoscaler vs KEDA?** Pod count by metric / pod size / node count / event-driven scaling incl. scale-to-zero.
54. **Why might HPA not scale?** Metrics lag, CPU measured vs requests, throttling hides saturation, max replicas reached, no capacity, wrong metric.
55. **Liveness vs readiness vs startup?** Liveness restarts a hung process; readiness gates traffic; startup protects slow boots. Never check dependencies in liveness.
56. **What is a PDB?** Limits voluntary disruptions (drain, upgrades); a bad PDB (maxUnavailable 0) blocks node drains.
57. **Zero-downtime rollout checklist?** Readiness probe, `maxUnavailable: 0`, preStop sleep + graceful shutdown, PDB, topology spread, enough replicas.
58. **Why preStop sleep?** Endpoint removal and LB deregistration take seconds; sleeping lets in-flight/new requests drain before SIGTERM.
59. **Taints vs affinity?** Taints repel pods unless tolerated (node-side); affinity attracts/pins pods (pod-side).
60. **Topology spread constraints?** Spread replicas evenly across zones/nodes to survive an AZ loss.
61. **ClusterIP, NodePort, LoadBalancer?** Internal VIP; port on every node; cloud LB in front. Ingress/Gateway API adds L7 routing.
62. **How does kube-proxy work?** Programs iptables/IPVS rules to DNAT Service IPs to pod endpoints (eBPF CNIs can replace it).
63. **NetworkPolicy default?** Allow-all until a policy selects a pod; then it's default-deny for that direction; needs a CNI that enforces it.
64. **DNS slowness in pods?** `ndots:5` multiplies lookups, conntrack races on UDP, CoreDNS under-scaled – use NodeLocal DNSCache, FQDN, lower ndots.
65. **Node NotReady – causes?** Kubelet down, disk/memory pressure, CNI failure, network partition, runtime issues – check `describe node`, kubelet logs.
66. **What is etcd's role and risk?** Cluster state store; latency and size (default quota 2 GB) affect the API; too many objects/events slow everything.
67. **Pod IP exhaustion?** Cloud CNIs allocate VPC IPs; small subnets or warm-pool settings run out – use prefix delegation/secondary CIDR/overlay.
68. **Admission webhook risk?** `failurePolicy: Fail` with a down webhook blocks all creates; use HA, exclusions for system namespaces, sensible timeouts.
69. **StatefulSet vs Deployment?** StatefulSet gives stable identity and storage for stateful apps; Deployment is for interchangeable stateless pods.
70. **Why are zonal volumes tricky?** EBS/PD are zonal – pod must schedule in the volume's zone; use `WaitForFirstConsumer` and spread.
71. **cordon vs drain?** Cordon stops new scheduling; drain also evicts pods (respecting PDBs).
72. **K8s upgrade order?** Control plane → add-ons (CNI, CoreDNS, kube-proxy) → nodes; don't skip minors; scan deprecated APIs first.
73. **Version skew rule?** Kubelet may lag the API server by a few minor versions (2–3 depending on release) but never be newer.
74. **How do you debug a distroless pod?** `kubectl debug` with an ephemeral container (e.g., netshoot) targeting the pod.
75. **CronJob pitfalls?** Overlap (set `concurrencyPolicy: Forbid`), missed schedules, history growth (set TTL/limits), timezone.
76. **PriorityClass use?** Lets critical pods preempt lower-priority ones under capacity pressure (protect revenue path).
77. **Namespace quota purpose?** ResourceQuota/LimitRange cap team consumption and set defaults – protects against noisy neighbours.
78. **Karpenter vs Cluster Autoscaler?** Karpenter provisions right-sized nodes just-in-time and consolidates; CA scales predefined node groups.

## 4. Linux & networking

79. **High load average but low CPU?** Load counts runnable + uninterruptible (I/O wait) tasks – suspect disk/NFS stalls; check `iostat`, `vmstat`.
80. **`free` vs `available` memory?** `available` estimates memory usable without swapping (page cache is reclaimable) – look at that, not "free".
81. **OOM killer – how to confirm?** `dmesg -T | grep -i oom`, container exit 137, kernel logs; check cgroup limit vs RSS.
82. **Disk "full" but `df` shows space?** Inodes exhausted (`df -i`) or deleted-but-open files (`lsof +L1`).
83. **Too many open files?** Raise `ulimit -n`/systemd `LimitNOFILE`, find leaks with `lsof`/`ls /proc/PID/fd`.
84. **Lots of TIME_WAIT?** Normal on the closing side; fix with connection reuse/keep-alive; ephemeral port exhaustion is the real risk.
85. **Tools for network debug?** `ss -tulpn`, `curl -w` timing, `dig`, `traceroute/mtr`, `tcpdump`, `nc -zv`.
86. **TCP handshake?** SYN → SYN-ACK → ACK; timeouts at SYN suggest firewall/route, resets suggest closed port.
87. **502 vs 503 vs 504?** 502 invalid response from upstream (crash/reset/keep-alive mismatch); 503 no healthy backend/overload; 504 upstream timed out.
88. **Why intermittent 502 behind an LB?** Backend keep-alive timeout shorter than the LB idle timeout, or pods terminated without draining.
89. **MTU problem symptoms?** Small requests work, large payloads hang (PMTUD blackhole, VPN/overlay overhead).
90. **conntrack table full?** Packets dropped silently; raise `nf_conntrack_max`, reduce short-lived connections, check kernel logs.
91. **NAT port exhaustion?** Too many connections to the same destination from one NAT IP; add NAT IPs/gateways, reuse connections, use VPC endpoints.
92. **L4 vs L7 load balancer?** L4 routes by IP/port (fast, simple); L7 routes by HTTP content (host/path/headers, TLS, WAF).
93. **TLS troubleshooting?** `openssl s_client -connect host:443 -servername host`; check expiry, chain, SNI, protocol/cipher match.
94. **DNS troubleshooting?** `dig +trace`, check resolver, TTL, search domains, split-horizon, CoreDNS logs.
95. **How to find what is using CPU?** `top -H`, `pidstat`, `perf`, flame graphs; for Java `jstack`/async-profiler.
96. **Zombie processes?** Exited children not reaped by the parent; fix the parent or use a proper init (tini) in containers.
97. **What is `strace` for?** See system calls to find where a process blocks (file, network, locks).
98. **cgroups and namespaces?** cgroups limit resources; namespaces isolate views (pid, net, mount); containers are processes using both.

## 5. Observability (Prometheus, Grafana, Dynatrace, tracing, logs)

99. **Three pillars?** Metrics, logs, traces (plus profiles/events); correlate them with trace IDs.
100. **Pull vs push (Prometheus)?** Prometheus scrapes targets (service discovery, simple health via `up`); Pushgateway only for short-lived batch jobs.
101. **Metric types?** Counter (only up), gauge, histogram (aggregatable buckets), summary (client-side quantiles, not aggregatable).
102. **`rate` vs `irate` vs `increase`?** `rate` smoothed per-second average (alerts), `irate` last two samples (spiky graphs), `increase` total over the window.
103. **Correct p99 query?** `histogram_quantile(0.99, sum by (le)(rate(x_bucket[5m])))` – aggregate buckets first.
104. **High cardinality – impact and fix?** Series explosion → memory/OOM; drop labels (user_id, raw URL), use route templates, sample/label limits, relabeling.
105. **Recording rules – why?** Precompute expensive queries (SLIs, burn rates) for fast dashboards and cheap alerts.
106. **Alertmanager features?** Grouping, inhibition, silences, routing, dedup, `repeat_interval`.
107. **What is the `for:` clause?** Condition must hold for that duration before firing, preventing flapping.
108. **Alert on `up == 0`?** Target scrape failing; also alert on rule evaluation failures and Alertmanager notification failures.
109. **How do you scale Prometheus?** Shard/functional split, remote write, Thanos/Mimir/VictoriaMetrics for HA, long retention, global query.
110. **Thanos components?** Sidecar (upload), Store Gateway (read blocks), Query (global/dedup), Compactor (downsample), Ruler, Query Frontend.
111. **Prometheus staleness?** A series is considered stale ~5 min after last sample or immediately on target removal; affects alert gaps.
112. **Blackbox exporter use?** Probe endpoints from outside (HTTP/TCP/ICMP/DNS) – measures user-like availability and certificate expiry.
113. **Dead man's switch?** An always-firing alert routed to an external heartbeat so you're paged if alerting itself dies.
114. **Grafana tips for incidents?** Deploy annotations, variables (service/cluster), RED/USE rows, SLO panel with budget remaining, links to runbooks/traces.
115. **Loki vs ELK?** Loki indexes labels only (cheap, Prometheus-like); ELK full-text indexes (powerful search, higher cost).
116. **What is OpenTelemetry?** Vendor-neutral standard/SDK/collector for traces, metrics, logs – avoids lock-in.
117. **Head vs tail sampling?** Head decides at trace start (cheap); tail decides after seeing the whole trace (keeps errors/slow traces, costs more).
118. **Exemplars?** Trace IDs attached to metric samples so you jump from a latency spike to a trace.
119. **Dynatrace OneAgent?** Auto-instruments hosts/containers/processes (full-stack) for metrics, traces and topology with little config.
120. **PurePath / Smartscape / Davis?** Code-level distributed trace; auto-discovered dependency map; AI causal root-cause analysis.
121. **Why both Prometheus and Dynatrace?** Prometheus = open, cheap, SLO/alert-as-code, K8s-native; Dynatrace = auto-discovery, deep traces, AI RCA. *Product lens:* use each where it lowers MTTR per dollar.
122. **Synthetic vs RUM?** Synthetic = scripted probes (consistent, 24×7, catches outages with no traffic); RUM = real user experience (device, geography).
123. **Observability cost control?** Sampling, log level discipline, drop unused metrics, retention tiers, per-team budgets.
124. **Good dashboard rule?** One question per dashboard, start with SLO/golden signals, drill down to resources; no vanity charts.
125. **How do you correlate logs and traces?** Put `trace_id`/`span_id` in structured JSON logs and link from the trace UI.

## 6. Terraform & IaC

126. **What is Terraform state?** Mapping of code to real resources and attributes; used to compute plans. Treat as sensitive and critical.
127. **Remote state best practice?** Remote backend with locking, versioning, encryption, tight access, one state per component/env for small blast radius.
128. **Drift – detect and handle?** Scheduled `plan -detailed-exitcode` (exit 2); then revert reality to code or update code, and block console writes via policy.
129. **`count` vs `for_each`?** `count` is index-based (removing an item shifts and may recreate); `for_each` uses stable keys.
130. **Workspaces vs directories?** Workspaces share config and backend; directories give clearer blast radius, IAM and per-env differences. Prefer directories/modules.
131. **How do you import existing resources?** `import` blocks (+ `-generate-config-out`), refactor, iterate to a zero-diff plan, protect stateful with `prevent_destroy`.
132. **`moved` block?** Refactor addresses without destroying/recreating resources.
133. **`lifecycle` options?** `create_before_destroy`, `prevent_destroy`, `ignore_changes` (use sparingly – it hides drift), `replace_triggered_by`.
134. **Force a resource recreate?** `terraform apply -replace=addr` (modern replacement for `taint`).
135. **Why avoid `-target`?** It skips dependency graph, causes partial states; emergency use only and reconcile afterwards.
136. **State lock stuck?** Confirm no running apply, then `force-unlock <ID>`; fix the pipeline concurrency cause.
137. **Secrets and Terraform?** Don't hardcode; reference secret managers; remember state may still contain values → encrypt and restrict.
138. **Plan shows "forces replacement" on a DB?** Stop; find the immutable-argument change, fix code or use `ignore_changes`/`moved`; never apply blindly.
139. **How do you test IaC?** fmt/validate/tflint, policy (Checkov/OPA), plan review, `terraform test`/Terratest in sandbox, Infracost.
140. **Module design rules?** Small interface, secure defaults, versioned (semver), documented, tested; don't make "god" modules.
141. **Terraform vs CloudFormation/Pulumi/Bicep?** Terraform = multi-cloud workflow and ecosystem; CFN/Bicep = native, first-day service support; Pulumi = real languages.
142. **Terraform vs Ansible?** Terraform provisions infra declaratively with state; Ansible configures OS/software; prefer immutable images over in-place config.
143. **How to run Terraform safely in a team?** PR → plan comment → review → saved-plan apply from CI with OIDC roles; humans read-only.
144. **Provider upgrades?** Pin versions + lockfile, upgrade in sandbox, read breaking changes, roll through environments.
145. **Circular dependency fix?** Re-layer (network → data → compute), pass outputs via remote state/SSM, split rules into separate resources.

## 7. CI/CD & release engineering

146. **CI vs continuous delivery vs deployment?** Merge/build/test often; always releasable with approval; fully automated release to prod.
147. **Build once, deploy many?** One immutable artifact (image digest) promoted through environments; only config differs.
148. **Rolling vs blue/green vs canary?** Rolling = gradual, mixed versions; blue/green = instant switch, 2× capacity; canary = small % first with metric analysis (lowest blast radius).
149. **How does automated canary analysis decide?** Compares canary vs baseline SLIs (errors, latency) over a window; abort/rollback on breach.
150. **Feature flags – why?** Decouple deploy from release, instant kill switch, gradual exposure; remove stale flags.
151. **Safe DB migrations?** Expand/contract: add compatible schema → deploy code → backfill → switch → remove later; never destructive with the release.
152. **GitOps in one line?** Git is the source of truth; an in-cluster controller reconciles actual state to it; rollback = revert.
153. **Why ArgoCD over Jenkins push?** Pull-based, creds stay in cluster, drift correction, audit via Git; Jenkins stays the CI engine.
154. **Jenkins scale problems?** Controller overload, static agents, plugin hell – use ephemeral K8s agents, JCasC, pinned plugins, split controllers.
155. **Shared library benefits?** Standard pipelines, central security/quality gates, one fix updates all teams; version it (`@v3`).
156. **Flaky tests – approach?** Detect, quarantine with owner, fix root cause (time/state/ordering), track flake rate; no silent retries.
157. **DORA metrics?** Deployment frequency, lead time, change failure rate, time to restore. *Product lens:* speed and stability are not trade-offs.
158. **Pipeline security basics?** Least-privilege/OIDC creds, ephemeral agents, no secrets in logs, signed artifacts, trusted Jenkinsfile for PRs.
159. **Rollback for stateful change?** Backward-compatible schema + flags; PITR backups as last resort.
160. **Deploy-at-peak policy?** Safe-by-construction (canary + auto-rollback + budget gate) beats calendar freezes, but freeze for exceptional events.
161. **Change failure rate – how to lower?** Smaller batches, better tests, canary, flags, fast rollback.
162. **Trunk-based vs GitFlow?** Trunk-based = short-lived branches and frequent merges (best for SaaS); GitFlow suits versioned/long-release products.
163. **Artifact promotion rule?** Promote the same digest dev → stage → prod; never rebuild for prod.

## 8. Cloud (AWS / Azure / GCP)

164. **Region vs AZ?** Region = geographic area; AZ = isolated data centre(s) inside it. Multi-AZ for availability, multi-region for regional failure/DR.
165. **Multi-AZ vs read replica (RDS)?** Multi-AZ = synchronous standby for failover (classic standby not readable); read replica = async, for scaling reads/DR.
166. **Aurora Global Database?** Cross-region storage replication (lag typically <1 s), managed switchover (RPO 0) or detach-and-promote on failure.
167. **ALB vs NLB?** ALB L7 (HTTP routing, WAF); NLB L4 (TCP/TLS, very high throughput, static IPs).
168. **Route 53 routing policies?** Simple, weighted, latency, failover, geolocation, multi-value; health checks drive failover.
169. **Security group vs NACL?** SG stateful, instance-level, allow rules only; NACL stateless, subnet-level, allow and deny.
170. **VPC peering vs Transit Gateway?** Peering is non-transitive and n² at scale; TGW is hub-and-spoke with route tables and central inspection.
171. **IAM role vs user?** Roles give short-lived credentials via assumption (preferred); users have long-lived keys (avoid).
172. **IRSA / Workload Identity?** Maps a K8s ServiceAccount to a cloud IAM identity via OIDC – no static keys in pods (IRSA/Pod Identity, Azure Workload Identity, GKE Workload Identity).
173. **SCP?** Org-level guardrail that limits what accounts can do; never grants permissions.
174. **S3 consistency?** Strong read-after-write consistency for objects (since 2020); durability 11 nines; design for availability separately.
175. **EBS vs EFS vs S3?** Block (zonal, single-attach), shared NFS (regional), object storage – pick by access pattern.
176. **Azure equivalents quick list?** AKS, Azure Monitor/App Insights, Entra ID, Key Vault, NSG, Front Door/App Gateway, Azure DB for PostgreSQL.
177. **GCP equivalents quick list?** GKE, Cloud Monitoring/Logging, Cloud SQL/AlloyDB, Cloud Armor, Workload Identity, Secret Manager, global VPC with regional subnets.
178. **Azure NSG – stateful?** Yes, NSGs are stateful (as are AWS SGs and GCP firewall rules).
179. **Cloud quota surprise?** New accounts/regions have low limits (vCPU, IPs, LBs); alert on quota use and pre-approve headroom before failover/campaigns.
180. **Egress cost trap?** Cross-AZ/region/cloud and NAT traffic are billed; keep traffic local, use VPC endpoints/private links. *Product lens:* cost per transaction matters.
181. **Shared responsibility?** Provider secures the cloud; you secure what you run in it (IAM, config, data, patches).

## 9. Databases & data reliability

182. **Connection pool sizing?** `pods × pool ≤ ~80 % of max_connections`; use PgBouncer/RDS Proxy to decouple client concurrency from DB connections.
183. **Why can scaling pods make an outage worse?** More replicas = more DB connections/load on the real bottleneck; fix the bottleneck first.
184. **Replication lag – what to do?** Alert on lag as an RPO signal; reduce write bursts, bigger instance, avoid huge transactions, read-your-writes from primary when needed.
185. **RTO vs RPO?** Max acceptable downtime vs max acceptable data loss; they drive the DR strategy and cost.
186. **Backups vs replicas?** Replicas copy mistakes instantly (bad DELETE); backups/PITR protect against logical corruption – you need both and restore tests.
187. **How do you test backups?** Scheduled automated restore into a sandbox plus integrity/row-count checks; an untested backup is a hope.
188. **Slow query triage?** `EXPLAIN (ANALYZE)`, missing index, lock waits (`pg_stat_activity`), bloat/vacuum, N+1 patterns.
189. **"Idle in transaction" danger?** Holds locks/connections and blocks vacuum; usually remote calls inside a DB transaction – set timeouts and fix code.
190. **Cache stampede?** Many requests miss simultaneously and hammer the DB; use request coalescing, jittered TTLs, early refresh, locks.
191. **Redis eviction vs persistence?** Eviction policy drops keys under memory pressure; persistence (RDB/AOF) is durability – a cache isn't the system of record.
192. **Idempotency – why?** Retries and failovers replay requests; idempotency keys prevent double charges/orders.
193. **Outbox pattern?** Write event in the same transaction as data and publish asynchronously – no lost/phantom events.
194. **Sequences in failover?** Not always replicated – bump sequences on promotion or use UUID/ULID keys.
195. **Expand/contract benefit?** Both old and new app versions work against the schema, so rollback is safe.

## 10. Reliability patterns

196. **Timeouts – how to set?** Budget top-down from the user deadline; downstream timeout always shorter than upstream; propagate deadlines.
197. **Retries – rules?** Only idempotent ops, exponential backoff with jitter, bounded attempts, plus a retry budget (e.g., ≤10 % extra load).
198. **Retry storm?** Retries amplify load on a struggling dependency, creating a feedback loop (metastable failure); cap with budgets and circuit breakers.
199. **Circuit breaker?** Stops calling an unhealthy dependency (closed → open → half-open) to fail fast and let it recover.
200. **Bulkhead?** Isolate resources (thread/connection pools) per dependency so one slow dependency can't starve everything.
201. **Load shedding vs rate limiting?** Shedding drops low-priority work to protect the core under overload; rate limiting caps per-client usage.
202. **Backpressure?** Signal producers to slow down (queues, 429, bounded buffers) instead of accepting unbounded work.
203. **Graceful degradation?** Turn off non-critical features (recommendations) to protect the revenue path. *Product lens:* decide with product which features are expendable.
204. **Fail-open vs fail-closed?** Fail-open keeps service available (risk: security/accuracy); fail-closed protects safety (risk: availability) – choose per control.
205. **Thundering herd?** Many clients retry/reconnect/expire at once; add jitter, staggered TTLs, queues, gradual traffic shifts.
206. **Static stability?** System keeps working when a control plane is impaired because capacity and config are pre-provisioned.
207. **Cell-based architecture?** Independent full copies of the stack serving subsets of customers to limit blast radius.
208. **N+1 / AZ-loss headroom?** Capacity enough to lose one AZ/instance at peak and still meet SLO.
209. **Health checks – shallow or deep?** Liveness shallow; readiness checks critical hard dependencies only; a deep check that includes optional deps causes cascading outages.
210. **Hedged requests?** Send a duplicate request after a delay to cut tail latency; only for idempotent, cheap operations.
211. **SPOF hunt method?** Draw the dependency graph, ask "what if this disappears for 1 hour?" for DNS, IdP, CI, secrets, KMS, third-party APIs.

## 11. Capacity, performance & cost

212. **Capacity planning steps?** Load-test per-unit throughput, set headroom (N+1 AZ), forecast with history + business calendar, verify scale-up time < traffic ramp.
213. **Load vs stress vs soak vs spike test?** Expected load; beyond limits to find breaking point; long duration for leaks; sudden jump for autoscaling.
214. **Little's Law use?** Estimate concurrency/pool size: concurrent requests = RPS × latency.
215. **Why is p99 important?** Tail latency hits real users repeatedly, and fan-out makes tails dominate; averages hide it.
216. **Saturation signs?** Queue growth, throttling, pool waits, rising latency at flat throughput.
217. **Autoscaling lag problem?** Pod + node startup takes minutes; scale on leading indicators (RPS/queue), keep buffer/pre-scale for events.
218. **Spot instances – where?** Stateless, fault-tolerant, batch; diversify instance types, graceful termination, keep tier-1 baseline on on-demand.
219. **Right-sizing method?** Compare requests vs real p95 usage (VPA recommendations/Prometheus), adjust gradually.
220. **FinOps basics?** Tag/label for allocation, budgets and anomaly alerts, commitments for baseline, delete waste, measure cost per transaction/customer.
221. **Cost vs reliability trade-off?** Spend more on tier-1 redundancy, less on tier-3; show "cost of each nine" to leadership.
222. **Cache hit ratio impact?** Higher hit ratio cuts DB load and latency; track it as an SLI of the cache layer.
223. **Queue for load leveling?** Absorb spikes asynchronously so downstream runs at steady rate; watch queue age as the SLI.

## 12. Chaos engineering & disaster recovery

224. **Chaos engineering – purpose?** Test hypotheses about steady state under failure in a controlled way to build confidence, not break things randomly.
225. **Chaos experiment structure?** Steady-state SLI, hypothesis, small blast radius, stop condition, run, measure, fix, repeat.
226. **DR strategies?** Backup/restore → pilot light → warm standby → active-active (cost up, RTO/RPO down).
227. **Failover testing cadence?** Regular drills (at least quarterly for tier-1); untested DR is assumed broken.
228. **Split-brain prevention?** Single writer, fence the old primary, promote only after fencing, one traffic entry point.
229. **Planned vs unplanned DB failover?** Planned switchover waits for replica to catch up (RPO 0); unplanned promotes with replica lag as data loss.
230. **Failback – best practice?** A separate planned operation: re-seed the old primary as replica, verify, switch in a quiet window.
231. **Region-wide outage – what hidden dependencies fail?** IAM/STS, DNS control plane, registries, CI/CD, secrets/KMS, monitoring – map and de-couple them.
232. **Why gradual traffic shift on failover?** Cold caches, connection pools and quotas can overload the target; SLO gates at 10/25/50/100 %.

## 13. Security for SREs

233. **Least privilege in practice?** Narrow IAM roles, short-lived credentials, permission boundaries, regular access reviews, JIT for prod.
234. **Secrets management?** Vault/cloud secret manager + External Secrets; no secrets in Git/images; rotation and audit.
235. **A key leaked in Git – action?** Revoke/rotate immediately, check audit logs for use, then clean history; add push protection.
236. **Image security basics?** Minimal base, non-root, scan (Trivy), SBOM, sign (cosign), admit only signed images.
237. **Zero trust in one line?** Never trust network location; authenticate/authorise every request, least privilege, assume breach.
238. **Critical CVE response?** Identify affected services via SBOM/inventory, assess exposure, mitigate (WAF/flag), patch via pipeline, verify, track SLA.
239. **Break-glass access?** Vaulted, MFA/approval, alerted on use, session-logged, rotated after use.
240. **Why short-lived credentials?** Limits blast radius and removes key sprawl; use OIDC/STS everywhere.

## 14. Scenario rapid-fire ("what would you check first?")

241. **p99 latency suddenly up?** Check recent deploy/config/traffic; per-version/per-endpoint split; dependency latency; saturation (CPU throttling, pools, GC); then mitigate (rollback/scale/shed).
242. **5xx after deploy?** Compare canary vs stable by version label; roll back first, investigate with traces/logs.
243. **Only one pod/AZ is slow?** Node/AZ-specific issue: noisy neighbour, bad node, network; cordon/drain and compare.
244. **Pods fine, users complain?** Gray failure: check edge SLI, dependency health, DNS/cert, and synthetic journeys, not just pod status.
245. **DB CPU low but app slow?** Connection pool exhaustion/locks/idle-in-transaction or a slow remote call holding connections.
246. **Memory climbing over days?** Leak: heap dumps/profiles, compare allocations, restart as temporary mitigation, add memory-growth alert.
247. **Queue lag growing?** Consumers slower than producers, poison message, downstream slow; scale consumers (if downstream can take it), DLQ, fix root cause.
248. **Disk filling fast?** Find top dirs (`du`), logs/core dumps/WAL/temp; rotate/ship logs, expand volume, alert at 80 %.
249. **Intermittent timeouts?** Look for DNS, conntrack/NAT exhaustion, LB idle timeout, retries and long GC pauses – correlate with timing patterns.
250. **Cert expired in prod?** Renew/redeploy immediately, then add expiry alerts (14/7/3 days), external probes, and automate renewal.
251. **Autoscaling made it worse?** Scaling a non-bottleneck tier increased DB/dependency load; cap max, fix the real bottleneck, add backpressure.
252. **Prometheus OOM?** Cardinality explosion – inspect TSDB status, drop labels, add limits, shard or move to Thanos/Mimir.
253. **Alert storm during an outage?** Group/inhibit by cause, page once at the symptom level, silence children, fix alert design after.
254. **Bill doubled this month?** Cost explorer by service/tag, look for NAT/egress, logs ingestion, orphaned resources, autoscaling runaway; set budgets/anomaly alerts.
255. **Deploy stuck at 50 % rollout?** Check readiness failures, PDB/quota/capacity, image pull, new version crashing; rollback if SLO is burning.
256. **New region/cloud failover failed in drill?** Common causes: quota, secrets/keys not replicated, image missing, DNS TTL, IAM/trust per region – fix and re-test.
257. **A dependency (payment gateway) is down?** Circuit break, queue and retry idempotently, degrade checkout gracefully, switch provider if available, communicate.
258. **Everything slow after node roll?** Cold caches/image pulls, IP exhaustion, PDB-less mass eviction, DNS/CoreDNS disruption.

## 15. Product-company mindset & behavioural one-liners

259. **How do you explain reliability to a product manager?** "Which user journey matters, what failure rate users tolerate, and what it costs; the SLO makes that trade-off explicit."
260. **A PM wants to launch with a known risk?** Quantify risk against remaining error budget, propose mitigations (flag, canary, kill switch), agree rollback criteria, then decide together.
261. **How do you say "no" to a launch?** Show data (budget burned, open Sev-1 actions) and offer a safer path or date, not a flat refusal.
262. **Reliability vs velocity?** Not opposites – small safe deploys with fast rollback increase both; error budget is the arbiter.
263. **How do you prioritise reliability work?** Risk × customer impact × effort, using incident data and SLO burn; fix repeat causes first.
264. **What metrics do you report to leadership?** SLO attainment, error budget burn, incidents and MTTR trend, change failure rate, toil %, cost per transaction.
265. **How do you get developers to own reliability?** Give them SLO dashboards and alerts for their services, templates with defaults, blameless reviews, production-readiness checklists.
266. **What is a production-readiness review?** Pre-launch checklist: SLOs, alerts, runbook, scaling/DR tested, dependencies, rollback, on-call ownership.
267. **How do you handle a hero engineer?** Spread knowledge: runbooks, pairing, rotation; reliability must not depend on one person.
268. **Biggest lesson from an incident?** Treat dependencies as unreliable, watch saturation not just utilisation, and make deploys safe by construction.
269. **When do you automate vs document?** Automate frequent/risky/error-prone tasks; document rare, judgement-heavy ones – both live in the runbook.
270. **How do you stay effective as the platform grows?** Standardise (golden paths), self-service, measure toil, say no to bespoke snowflakes.
271. **How do you justify DR cost?** Compare annual cost to expected loss (downtime × revenue/min × probability) and contractual/regulatory needs.
272. **What would you do in your first 30 days?** Learn critical journeys and incidents, check SLO/alert quality, find top toil and SPOFs, ship one visible quick win.
273. **Tell me about a failure you caused.** Own it plainly: what happened, impact, what you changed in the system (guardrail/automation), not just "I'll be careful".
274. **How do you keep up with technology?** Read postmortems and release notes, run small experiments in sandbox, share learnings internally.

---

## 16. Multi-cloud (SRE view) – reliability, failover, observability across AWS / Azure / GCP

275. **Does multi-cloud make a system more reliable?** Only for provider-isolated failures; it adds failure modes (failover bugs, split-brain, drift) and does nothing for shared dependencies or bad releases. Prove it with measured availability, not theory.
276. **Valid reasons for multi-cloud?** Customer/regulatory demand, data residency, acquisitions, provider-concentration risk for tier-1, negotiating leverage – not "avoid lock-in" in the abstract.
277. **Multi-region vs multi-cloud for resilience?** Multi-region (one provider) covers most regional failures cheaply; multi-cloud covers provider-level/control-plane failures at much higher cost – use it only for the revenue path.
278. **What stays correlated across clouds?** Identity provider, DNS/CDN, CI/CD and Git, payment/SMS/email vendors, central KMS/secrets, observability SaaS and the humans – map and mitigate each.
279. **Why can a "second region" still fail in a provider event?** It shares global control planes (IAM/STS, DNS APIs, registries) and often your own tooling and monitoring hosted in the failing region.
280. **What is a "survival kit"?** Everything needed to fail over (runbooks, automation runners, break-glass creds, monitoring, status page) hosted outside the failing provider.
281. **Global SLO vs per-cloud/cell SLO?** Measure customer truth at the edge, plus per-cell SLOs for ownership; a global average hides small-cell outages.
282. **How do you keep SLIs comparable across clouds?** One shared SLI library (recording rules), OTel semantic conventions, mandatory labels (`cloud`, `region`, `cell`, `tier`), normalised managed-service metrics.
283. **Which monitoring do you trust in a provider outage?** Edge SLI and external multi-vantage synthetics; provider-native monitoring (CloudWatch etc.) can itself be impaired.
284. **Why evaluate alerts in each cloud/cell?** Alerting must survive loss of cross-cloud links and of the failing provider; global dashboards are for humans, not the paging path.
285. **"Is it us or the provider?" quick test?** One cell/provider bad while others are healthy ⇒ provider/cell-specific; several bad at once ⇒ shared dependency, release or us.
286. **How do you use provider health feeds?** As context in the incident channel (AWS Health, Azure Service Health, GCP PSH), never as the primary page – they're late and noisy.
287. **Static stability – multi-cloud example?** Pre-provisioned standby capacity and cached credentials so failover needs no control-plane calls in the failing provider.
288. **Automatic vs human-approved cross-cloud failover?** Automate stateless/read paths with quorum checks; human-approve stateful promotion (data loss/split-brain risk) but automate execution.
289. **Preventing split-brain cross-cloud?** Single writer, fence the old primary (edge stops routing, rotate/revoke DB creds), promote only after fencing, single traffic entry point.
290. **Achieving a few-minute RPO across clouds?** Continuous logical replication/CDC with lag as an SLI; watch DDL, sequences and replication-slot WAL growth.
291. **Encryption keys in cross-cloud DR?** App-level encrypted data needs keys the standby can use – dual-wrap data keys (AWS KMS + Cloud KMS/Key Vault) and test decryption on standby.
292. **Traffic steering for cross-cloud failover?** Neutral edge/DNS provider with multi-vantage health checks, API-driven weights, low TTL and proxy steering (some resolvers ignore TTL).
293. **Why shift traffic gradually on failover?** Cold caches, connection pools and quotas overload the target; 10/25/50/100 % with SLO gates and a waiting room.
294. **Quota risks in the standby cloud?** vCPU, IPs, LB limits are sized for idle; pre-approve headroom for failover size and alert on usage.
295. **Retry storm at failover?** Clients amplify load on the target; retry budgets, jitter, `Retry-After`, circuit breakers and edge rate limits.
296. **Cross-cloud latency/egress – design rule?** No synchronous cross-cloud request path; keep requests inside a cell/cloud, replicate asynchronously, cache reference data.
297. **How do you game-day a provider outage?** Blackhole the provider at the edge, deny egress to its control-plane APIs (STS/IAM/ARM), isolate the survival kit; measure decision time, RTO, actual RPO.
298. **Chaos tooling per cloud?** AWS FIS, Azure Chaos Studio, Litmus/Chaos Mesh and network-level faults for GCP/generic – keep one provider-agnostic experiment catalogue.
299. **Cloud-specific egress gotchas?** AWS NAT gateway port allocation, Azure SNAT exhaustion, GCP Cloud NAT min-ports – monitor and add IPs/ports.
300. **Where do cloud networking models differ?** AWS and Azure networks are regional; a GCP VPC is global (subnets regional); firewalls: AWS SG/Azure NSG/GCP rules are all stateful.
301. **Residency and telemetry?** Per-cell Prometheus/Thanos with regional buckets, regional OTel gateways with PII scrubbing, no cross-border log shipping by default.
302. **Time and incident records across clouds?** Everything in UTC, monitor NTP offset, one incident timeline and one bridge.
303. **On-call across three clouds?** Cloud champions in the rota, side-by-side runbooks, a wrapper CLI for common actions, cross-cloud game days.
304. **Provider SLA vs your SLO?** SLA credits don't restore customer trust; your SLO must account for provider SLAs and your failover time, and composite math isn't simply `1-(1-A)²`.
305. **Postmortem rule for provider-caused incidents?** Track provider-caused minutes separately but require *our* resilience action – never "waiting for vendor RCA" as the only item.
306. **What is the "multi-cloud premium"?** Duplicate baseline, egress, skills and tooling cost (often ~10–15 % of platform spend) – show it next to avoided downtime value.
307. **When would you not do cross-cloud DR?** If multi-region on one provider meets RTO/RPO, data can't replicate within RPO, or the team can't operate two clouds well – a tested single-provider DR beats an untested two-provider one.

---

## 17. 10 one-liners to memorise

1. **Mitigate first, root-cause second, prevent third.**
2. **Page on symptoms (SLO burn), ticket on causes.**
3. **Utilisation lies; watch saturation (throttling, pools, queues).**
4. **Timeouts + budgeted retries + circuit breakers, or retries become the outage.**
5. **Scaling a non-bottleneck makes failures worse.**
6. **An untested backup/DR is not a backup/DR.**
7. **Build once, promote the same digest, roll back by traffic or Git revert.**
8. **Everything as code; humans read-only in prod; drift is an alert.**
9. **Error budget is the contract between reliability and velocity.**
10. **Every incident must leave behind a guardrail, not just a lesson.**
