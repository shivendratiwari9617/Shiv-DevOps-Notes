# SRE — Concepts: Revision Notes (Short Form, Technical)

**Scope:** Section 1 (SRE) → **Concepts** → Core (8), Growing (7), Niche (3).
**Format per topic:** **90-second answer** = *What it means* → *How it works*, then **Interview Q&A**.
Terms already covered in `SRE_Terms_Revision_Notes.md` (burn rate, golden signals, cascading failure, severity, etc.) are referenced, not repeated.

| Tier | # | Topic |
|---|---|---|
| Core | C1 | SLI / SLO / SLA, error budgets, burn-rate alerting |
| Core | C2 | Incident management, on-call, blameless postmortems |
| Core | C3 | Observability (metrics, logs, traces) |
| Core | C4 | Toil reduction and automation |
| Core | C5 | Capacity planning, load testing, estimation |
| Core | C6 | Reliability-focused system design |
| Core | C7 | Resilience patterns |
| Core | C8 | Alert quality |
| Growing | G1 | OpenTelemetry |
| Growing | G2 | Observability cost control and tool consolidation |
| Growing | G3 | High availability, multi-region design, DR drills |
| Growing | G4 | AIOps / LLM-assisted root-cause analysis |
| Growing | G5 | Reliability and observability of AI/LLM systems |
| Growing | G6 | Security and business observability |
| Growing | G7 | Availability math |
| Niche | N1 | Chaos engineering and game days |
| Niche | N2 | Cell-based architecture, shuffle sharding, static stability |
| Niche | N3 | Production readiness reviews, reliability maturity models |

---

# PART A — CORE

## C1. SLI / SLO / SLA, Error Budgets, Burn-Rate Alerting

### 90-second answer
**What it means**
- **SLI:** a measurement of user-visible quality, as a ratio `good events / valid events`.
- **SLO:** the internal target for an SLI over a window ("99.9% of requests succeed under 300 ms over 30 days").
- **SLA:** a contract with penalties; always looser than the SLO.
- **Error budget:** `1 − SLO`, the unreliability you are allowed to spend on change.
- **Burn-rate alert:** pages on how fast the budget is being spent (details: Terms #3).

**How it works**
- Choose SLIs from the user journey: availability, latency percentiles, correctness, freshness (pipelines), durability. Measure at the load balancer or client, not only inside the service.
- Targets come from user expectations and measured history, not aspiration. 100% is the wrong target: unaffordable and invisible past the user's own network reliability.
- Budget math (30 days): 99.9% → 43.2 min; 99.99% → 4.32 min; 99.999% → 26 s. Each extra nine is roughly 10× harder.
- Request-based budget: `allowed bad requests = total requests × (1 − SLO)`.
- A written **error budget policy** decides what happens at exhaustion (release freeze, reliability work).
- Your SLO cannot exceed what your hard dependencies allow (see G7).

### Interview Q&A
- **Q: How do you pick an SLO target?** Start from user expectations and history, check dependency limits and the SLA, weigh the cost of each nine, and review regularly.
- **Q: Product wants 100%. Response?** Explain it is unattainable and not valuable, show the cost per nine, and use the error budget to trade velocity against reliability.
- **Q: 99.99% but customers complain. Why?** Wrong or coarse SLI: averages hide the tail, one segment or region is hurt, server-side measurement misses upstream failure, synthetic probes differ from real traffic, or correctness and latency are ignored.

---

## C2. Incident Management, On-Call, Blameless Postmortems

### 90-second answer
**What it means**
- A structured process to **detect, mitigate, resolve, and learn from** production failures.
- **On-call:** engineers carry the pager on a rotation to respond.
- **Blameless postmortem:** a written review that finds how the system and process allowed the failure, without blaming people.

**How it works**
- **Lifecycle:** detect → triage by impact → **mitigate first** (rollback, flag off, failover, scale out, shed load) → resolve → postmortem → tracked follow-up. Rollback is usually safer than a hot fix.
- **Roles:** IC, ops lead, comms lead, scribe (see Terms #7). Keep a timeline and decision log.
- **On-call health:** primary and secondary, sustainable rotation size, runbooks linked from alerts, handover notes, shadowing. Google's guideline: about **2 incidents per 12-hour shift** or fewer.
- **Postmortem:** impact → timeline → detection → response → **contributing factors** (rarely one root cause) → what went well, badly, and where we got lucky → action items with owner, priority, due date. Prefer fixes that remove a class of failure (guardrails, automation, tests) over "be more careful." 5 Whys is useful but forces a single linear chain.
- Track repeat incidents and the share **detected by monitoring vs customers**.

### Interview Q&A
- **Q: You are IC and two seniors disagree on mitigation.** Time-box the debate, prefer the lowest-risk reversible action (usually rollback), test both hypotheses in parallel only if safe, log the decision, and revisit afterwards.
- **Q: Leadership wants someone blamed.** Blame hides information. Offer accountability for fixing systems: owned action items and a review of decisions and process.
- **Q: How do you prove you reduced repeat incidents?** Categorise incidents, track recurrence rate and action-item closure, and show trends in repeats, MTTR, and customer-detected incidents.

---

## C3. Observability (Metrics, Logs, Traces)

### 90-second answer
**What it means**
- The ability to understand a system's internal state from its outputs and ask **new questions** (unknown-unknowns). Monitoring checks known conditions.
- Signals: **metrics** (numeric time series), **logs** (event records), **traces** (a request's path across services), **profiles** (where CPU/memory is spent).

**How it works**
- **Debug flow:** metric alert → dashboard narrows scope → trace shows the slow hop → logs show the error → profile shows the code.
- **Metric types:** counter (use `rate()`), gauge, histogram (aggregatable), summary (not aggregatable).
- **Cardinality** = unique label combinations. Unbounded labels (user ID, URL) are the top cause of Prometheus memory blow-ups and large bills.
- **Prometheus:** pull model, service discovery, local TSDB (WAL, compaction), PromQL, Alertmanager (group, dedupe, route, silence, inhibit). Scale with Thanos, Mimir/Cortex, or VictoriaMetrics for long-term and global views.
- **Logs:** structured JSON with trace IDs, sampled debug, PII scrubbed, shipped via agent → buffer → store (Loki, Elasticsearch, ClickHouse).
- **Traces:** context propagation (W3C `traceparent`); head vs tail sampling (G1).
- **Build vs buy:** Prometheus/Grafana/Loki/Tempo (you operate it) vs Datadog, New Relic, Honeycomb (fast, cost grows with data).

### Interview Q&A
- **Q: Monitoring vs observability?** Monitoring tracks predefined checks; observability lets you ask arbitrary questions using high-cardinality, correlated telemetry.
- **Q: p99 spiked but the average is fine.** Confirm with histograms, slice by endpoint/region/version/customer, find the slow hop in traces, check saturation (CPU throttling, GC, pools), then logs and profiles; compare against recent deploys.
- **Q: Prometheus is out of memory.** Check active series and churn (high-cardinality labels), scrape targets, expensive queries, and retention. Drop or relabel labels, add recording rules, shard, offload long-term data.

---

## C4. Toil Reduction and Automation

### 90-second answer
**What it means**
- **Toil:** operational work that is manual, repetitive, automatable, reactive, has no lasting value, and **grows linearly with the service** (manual deploys, ticket-driven access grants, restarting stuck jobs).
- Not toil: engineering projects, design, postmortem writing.

**How it works**
- Google guideline: keep toil **under about 50%** of the team's time; the rest funds engineering that removes future toil.
- Process: **measure** (time-track or tag tickets and pages) → **prioritise** by `frequency × time × people` versus cost to automate and risk → **eliminate** by design or process change before automating → **automate safely** (idempotent, dry-run, logged, tested, reviewable, rollback) → **self-service** instead of tickets → track toil % and pages per week so it does not return.
- Maturity ladder: manual → runbook → script → tool → self-service → self-healing.
- Automation can cause bigger outages than manual work, so add rate limits, canaries, audit logs, and approval for destructive steps.

### Interview Q&A
- **Q: What do you automate first?** Highest hours saved per effort, then error-prone or risky manual steps, then on-call pain; include automation maintenance cost.
- **Q: Tell me about reducing toil.** Name the task, how you measured it, what you built, and the result in hours or pages saved.
- **Q: When should you not automate?** Rare tasks, unstable processes, or when cost exceeds benefit; or when the process itself should be removed.

---

## C5. Capacity Planning, Load Testing, Estimation

### 90-second answer
**What it means**
- Ensuring the system has **enough resources, at acceptable cost, for expected and unexpected demand**, and proving it with tests.

**How it works**
- **Process:** forecast demand (growth, seasonality, launches) → measure per-instance capacity with load tests → add headroom (N+1/N+2, spikes, deploys) → check that remaining zones can absorb a failure → review forecast against actuals.
- **Bottleneck:** capacity is set by the tightest of CPU, memory, disk I/O, network, locks, pools, database, and dependencies. Utilization targets stay well below saturation (Terms #4).
- **Load test types:** load, stress, soak (leaks), spike (autoscaling), breakpoint. Tools: k6, Locust, Gatling, Vegeta. Use realistic data and traffic mix; prefer **open-loop** tests to avoid **coordinated omission** (a closed-loop tool under-reports latency when the system slows).
- **Autoscaling caveats:** scale-up lag (boot, image pull, cache warm-up), flapping from bad thresholds, and scaling a failing dependency can worsen it.
- **Estimation:** seconds per day ≈ 86,400. `QPS = requests per day / 86,400`; peak ≈ 3–10× average. 1M users × 10 requests ≈ 115 QPS average. Storage = `items × size × retention × replicas`. Latency ballpark: memory ~100 ns, SSD ~100 µs, same-DC round trip ~0.5 ms, cross-region ~50–150 ms.

### Interview Q&A
- **Q: Plan for 10× traffic.** Baseline and forecast, find bottlenecks via load tests, pre-scale and warm, raise quotas and limits, check dependencies, set degradation and load shedding, run a game day, keep a rollback and on-call plan.
- **Q: Autoscaling too slow during spikes.** Check metric lag and cooldowns; schedule or pre-scale for known events, keep headroom, use warm pools and faster images, add queueing and shedding, scale on leading indicators (queue depth).
- **Q: How do you load test in production safely?** Small traffic share, isolated test data, abort rules tied to SLO burn, kill switch, off-peak, stakeholders informed.

---

## C6. Reliability-Focused System Design

### 90-second answer
**What it means**
- Designing systems that treat **failure as normal**: explicit SLOs, known failure modes, bounded blast radius, safe operations.

**How it works**
- **Interview framework:** clarify requirements and SLOs → estimate scale → high-level design and data flow → for each component ask **"what if it is down, slow, or wrong?"** → operability (observability, deploy and rollback, runbooks) → scale and cost → security → trade-offs and what to build first.
- **Building blocks:** redundancy and no SPOF; stateless services behind health-checked load balancers; replicated data with tested backups and PITR; isolation (bulkheads, cells); graceful degradation (serve cached or stale); safe change (canary, flags, backward-compatible migrations); data plane independent of control plane.
- **Failure checklist:** dependency slow or down, partial failure, partition, bad deploy or config, retry storm, data corruption, expired certificate, quota hit, region loss, human error.
- Idempotency keys are needed for any retry on money or state changes. HA/DR options: G3.

### Interview Q&A
- **Q: Design a highly available payment service.** SLOs and correctness first (idempotency, no double charge), multi-AZ stateless tier, durable replicated store, queues with retries and DLQ, rate limits, degradation, SLO-burn alerts, DR with tested failover.
- **Q: A dependency is slow, not down.** Threads and connections pile up and the slowness spreads upstream. Use timeouts, circuit breakers, bulkheads, load shedding, fallbacks, and tight retry budgets.
- **Q: What do you not protect against?** State explicit limits (for example simultaneous multi-region failure) tied to cost versus risk and the SLO.

---

## C7. Resilience Patterns

### 90-second answer
**What it means**
- Techniques that keep a service useful when parts fail or slow down, and that stop failures from cascading (failure types: Terms #5).

**How it works**
- **Timeouts:** bound every remote call; set from dependency latency (for example p99 plus margin).
- **Retries:** exponential backoff with **full jitter**, `sleep = random(0, min(cap, base × 2^attempt))`; only for idempotent, retryable errors; capped by a **retry budget** (for example ≤10% extra traffic).
- **Circuit breaker:** closed → open (fail fast) → half-open (probe); needs a fallback.
- **Bulkhead:** separate pools so one failure cannot consume everything.
- **Load shedding:** reject low-priority excess to protect the core. **Backpressure:** push slowdown upstream instead of unbounded queues.
- **Rate limiting:** token bucket (allows bursts), leaky bucket (smooth), fixed window (edge bursts), sliding window (accurate).
- **Hedged requests:** send a second request after a delay to cut tail latency (idempotent, cheap calls only).
- **Graceful degradation, idempotency keys, deadline propagation, caching and request coalescing.**
- Verify with failure testing, not by assumption.

### Interview Q&A
- **Q: How can retries cause an outage?** They multiply load across layers and synchronise; use budgets, jitter, deadlines, and one retry layer.
- **Q: Circuit breaker states?** Closed (normal), open (fail fast), half-open (limited probes to test recovery).
- **Q: Scaling out during overload: good idea?** Sometimes, but new instances start cold and hit dependencies harder; shed load and protect dependencies first.

---

## C8. Alert Quality

### 90-second answer
**What it means**
- Designing alerts so every page is **urgent, actionable, and about user impact**, and the team does not learn to ignore the pager (alert fatigue).

**How it works**
- **Symptoms, not causes:** page on "checkout error rate high," not "CPU 85%." Cause metrics go to dashboards and diagnosis. Exception: certain future impact (disk full in 2 hours, certificate expiry).
- **Page only if** urgent, needs a human now, and affects SLOs. Otherwise ticket, dashboard, or auto-remediation.
- **Every alert has** an owner, severity, impact, dashboard and runbook links.
- **Noise fixes:** `for:` durations and hysteresis for flapping; grouping and **inhibition** to suppress downstream alerts; ratios and burn rate instead of static thresholds; delete unactionable alerts; explicit "no data" alerts.
- **Measure:** actionable rate (target near 100%), pages per shift, off-hours pages, detected-by-customer share; review the noisiest alerts regularly.
- **Meta-monitoring:** a dead-man's-switch heartbeat and an independent, out-of-band paging path so the monitor cannot fail silently.

### Interview Q&A
- **Q: Alerting for 500 microservices and 20 teams.** Shared SLO/RED alert templates, per-team ownership and routing, burn-rate paging, ticket-level slow-burn alerts, inhibition, runbook requirement, central quality dashboard, periodic reviews.
- **Q: The team has alert fatigue.** Measure the worst offenders, delete or fix them, convert cause alerts to symptoms, group and inhibit, add runbooks and auto-remediation, set an on-call load budget.
- **Q: How do you know alerts are good?** High actionable rate, incidents caught by alerts before customers, low pages per shift, and postmortems rarely say "no alert fired."

---

# PART B — GROWING

## G1. OpenTelemetry (OTel)

### 90-second answer
**What it means**
- A vendor-neutral CNCF standard for generating, collecting, and exporting **traces, metrics, and logs**. It standardises *instrumentation and transport*, not storage or dashboards.

**How it works**
- **Parts:** API and SDK per language; automatic vs manual instrumentation; **OTLP** protocol (gRPC 4317, HTTP 4318); **Collector** pipeline `receivers → processors → exporters`; **semantic conventions** for consistent attribute names.
- **Collector layout:** agent per node (local collection, metadata) feeding a gateway tier (batching, tail sampling, routing, retries). Add `memory_limiter` and `batch` processors.
- **Context propagation:** W3C `traceparent` links spans; a service or queue that drops headers breaks traces.
- **Sampling:** head-based (cheap, may miss rare errors) vs tail-based (keeps errors and slow traces; needs complete traces and trace-ID routing).
- Always set `service.name`, version, and environment. Maturity varies by signal and language; adoption surveys show high investment but low full rollout.

### Interview Q&A
- **Q: Why OTel over a vendor agent?** Portability, one standard across languages and teams, and the Collector as a central control point for filtering, sampling, and cost.
- **Q: Traces are broken between two services.** Check header propagation, a proxy or queue stripping headers, mismatched propagators, and independent sampling decisions.
- **Q: Roll it out across 200 services.** Auto-instrumentation plus a shared library, enforce conventions, Collector gateway, migrate team by team, then custom spans on critical journeys.

---

## G2. Observability Cost Control and Tool Consolidation

### 90-second answer
**What it means**
- Managing the cost and sprawl of telemetry and tools **without losing the signal needed for reliability**. Cost is the top tool-selection criterion in Grafana's surveys, and organisations often run many overlapping tools.

**How it works**
- **Attribute first:** cost by signal, team, service, and tool; find the top drivers.
- **Cost sources:** metrics = active series, scrape interval, retention; logs = ingest and indexing (often the largest); traces = span volume; vendor pricing (per series, host, or GB).
- **Levers:** cardinality governance; tail-based trace sampling; lower log levels and trimmed payloads; retention tiers (hot, warm, cold); recording rules and downsampling; filtering at the Collector before the paid backend; delete unused dashboards, alerts, exporters.
- **Guardrails:** per-team quotas, cardinality limits, CI checks for new metrics, ingest-growth alerts.
- **Consolidate** by capability and ownership; standardise on OTel so backends can change. Build vs buy by total cost of ownership.
- Never cut the data that drives SLO alerts and incident debugging.

### Interview Q&A
- **Q: Cut observability cost 40% without losing signal.** Attribute cost, attack cardinality, log volume, trace sampling, and retention, add quotas and CI checks, and verify SLO alerts and key debug paths still work.
- **Q: Keep or drop a metric?** If no alert, SLO, dashboard, or past incident uses it, drop or sample it.
- **Q: Build or buy?** SaaS for time to value at small scale; open source for unit cost at large scale with a dedicated team; OTel keeps the option to switch.

---

## G3. High Availability, Multi-Region Design, DR Drills

### 90-second answer
**What it means**
- **HA:** continuing to serve through component, zone, or region failure. **DR:** recovering after large-scale loss. Both must be **proven by testing**.
- **RTO:** how long you can be down. **RPO:** how much data you can lose.

**How it works**
- **Failure domains:** instance → rack → AZ → region. Multi-AZ gives most HA value cheaply; multi-region adds latency, consistency complexity, and cost.
- **Strategies (RTO / RPO / cost):** backup and restore (hours / hours / lowest); pilot light (tens of minutes / minutes / low); warm standby (minutes / seconds-minutes / medium); active-active (near zero / near zero / highest).
- **Traffic steering:** global load balancer or anycast with real health checks; DNS failover is slower because of resolver caching.
- **Data is the hard part:** async replication risks losing recent writes (RPO > 0); sync replication adds latency; **split brain** is prevented with quorum or fencing; active-active needs a conflict strategy (partitioning by tenant, last-writer-wins, CRDTs, or a globally consistent database).
- **Failback** and data re-sync must be planned. The surviving region needs real capacity, quotas, and the same dependencies. Hidden shared fate (global IAM, DNS, config, CI/CD) defeats multi-region.
- **Test ladder:** tabletop → backup restore test → component failover → full regional drill → recurring automated drills. Measure real RTO and RPO.

### Interview Q&A
- **Q: Survive a full-region failure; what do you not protect?** Multi-region stateless tier, replicated data with a defined RPO, global steering, warm capacity, tested runbooks. State exclusions (simultaneous multi-region or global control-plane outage) by cost versus risk.
- **Q: How do you validate DR works?** Scheduled drills with measured RTO/RPO and tracked findings, plus restore tests. A good answer names a real drill and what it uncovered.
- **Q: Async replica is 30 s behind and the primary dies.** Weigh up to 30 s of data loss against downtime cost and the business RPO; fence the old primary, promote, reconcile lost writes, and communicate the loss window.

---

## G4. AIOps / LLM-Assisted Root-Cause Analysis

### 90-second answer
**What it means**
- Using ML and large language models to assist operations: correlate alerts, summarise incidents, suggest causes, draft runbooks and postmortems, and in limited cases act. Survey interest is high (about 91% see value in AI-assisted RCA) but trust in autonomy is lower (about half call it very valuable or critical).

**How it works**
- **Use cases, low to high risk:** summarisation → alert correlation and dedupe → anomaly detection (seasonal baselines, needs tuning) → RCA assistance (retrieve similar incidents, recent changes, logs, traces) → runbook automation → autonomous remediation (narrow scope only).
- **Design rules:** read-only by default; human approval for write actions; least-privilege, short-lived credentials; audit prompts, tool calls, and actions; ground answers in real telemetry and show evidence links; allowlisted actions with rate limits, dry-run, rollback, and a kill switch; evaluate offline on past incidents.
- **Risks:** hallucinated causes or commands; **prompt injection** via log or ticket text; sensitive data sent to external models; over-trust; automation feedback loops.
- **Measure:** MTTA/MTTR, time to first useful hypothesis, suggestion acceptance rate, incidents caused by automation (target zero).

### Interview Q&A
- **Q: Use LLMs to improve on-call without making it worse.** Start read-only (summaries, correlated alerts, linked evidence), add approved runbook steps, evaluate on historical incidents, keep scoped credentials and audit logs, expand autonomy only for reversible, well-understood actions.
- **Q: Risks of an agent that runs commands?** Destructive hallucinated actions, prompt injection, excess permissions, data leakage, runaway loops; mitigate with allowlists, approvals, least privilege, rate limits, kill switches.
- **Q: Anomaly detection vs static thresholds?** Anomaly detection handles seasonality but is noisier and less explainable; use it for non-paging signals first and keep SLO burn-rate alerts for paging.

---

## G5. Reliability and Observability of AI/LLM Systems

### 90-second answer
**What it means**
- Applying SRE practice to services that **serve or depend on models**: inference endpoints, LLM features, RAG pipelines, and the GPU infrastructure beneath them. **Quality** becomes an SLI.

**How it works**
- **SLIs:** **TTFT** (time to first token), inter-token latency / tokens per second, end-to-end latency percentiles, availability, error and rate-limit (429) rate, **quality** (eval scores, groundedness, refusal rate), cost per request.
- **Why it differs:** latency depends on input and output length (segment by token bucket); GPU memory (KV cache) limits concurrency and batching trades throughput for latency; model cold starts take minutes so autoscaling is slow; provider requests-per-minute and tokens-per-minute quotas; non-deterministic output means failures can be silently wrong.
- **Reliability techniques:** fallback model or provider, cached or templated answers, timeouts and streaming, retry budgets (retries are costly), token-aware rate limiting and priority (interactive over batch), semantic or exact caching, autoscale on queue depth, and **roll out models and prompts like deploys** (shadow, canary, eval gate, rollback; version prompts).
- **Observability:** trace retrieval → model → tool calls with token counts and model and prompt versions; sample and evaluate outputs continuously; alert on quality drift, cost spikes, refusal spikes; redact sensitive data. RAG adds vector-database availability and index freshness as SLIs.

### Interview Q&A
- **Q: How is SLO design different for an LLM feature?** Add TTFT, tokens/sec, a quality SLI from evals or user feedback, and cost; segment latency by token size. Availability alone misses silently bad answers.
- **Q: The LLM provider rate-limits you during a spike.** Token-aware limiting and prioritisation, cache, shed low-priority work, fall back to a second model or provider, queue batch work; longer term reserved capacity and multi-provider design.
- **Q: Roll out a new model or prompt safely.** Offline evals, shadow or canary on a small share, compare quality, latency, and cost to baseline, automatic rollback on regression.

---

## G6. Security and Business Observability

### 90-second answer
**What it means**
- **Security observability:** can we see malicious or unauthorised activity?
- **Business observability:** can we see whether business outcomes (orders, payments, sign-ups) are healthy? A system can be "up" while customers cannot pay.

**How it works**
- **Security signals:** cloud and Kubernetes audit logs, authentication and authorisation events, network flow and DNS logs, runtime security (for example Falco), WAF and DDoS metrics, config changes. Centralise and protect logs (restricted access, tamper resistance, adequate retention), write detection rules (impossible travel, privilege escalation, unusual egress), and correlate with deploy and change events. Watch cost, PII in logs, and silos between security and SRE tooling.
- **Business SLIs:** orders per minute, checkout and payment success rate, conversion, revenue per minute. They catch silent failures that technical metrics miss.
- **Implementation:** emit business events as metrics or traces with the same context (service, version, region); alert on deviation from a **seasonality-aware** baseline; tie incident severity to business impact. Pitfalls: noisy, delayed, low-volume metrics, unclear ownership, sensitive customer data.

### Interview Q&A
- **Q: Dashboards are green but revenue dropped.** Check business SLIs (checkout, payment errors), recent deploys and config changes, segment by region, device, and payment method, trace a failing journey, then add a business alert.
- **Q: Which logs matter for security investigations?** Cloud and Kubernetes audit logs, authentication events, network and DNS logs, admin actions, and deploy and config changes, centrally stored with restricted access.
- **Q: Avoid noise in business alerts?** Compare to seasonal baselines, require sustained deviation, use ratios, and page only on significant impact.

---

## G7. Availability Math

### 90-second answer
**What it means**
- Putting numbers on availability so design and SLO decisions rest on arithmetic, not intuition.

**How it works**
- **Serial (all required):** `A = A1 × A2 × … × An`. Five 99.9% services → ≈ 99.5%.
- **Parallel (any one suffices):** `A = 1 − (1 − a)^n`. Two independent 99.9% replicas → 99.9999% in theory. In practice failures are **correlated** (shared deploys, config, bugs, AZ, dependency), so real availability is much lower.
- **From failure and repair:** `A = MTBF / (MTBF + MTTR)` (Terms #2). Reducing MTTR is usually the cheapest lever.
- **Downtime:** `(1 − A) × period`.
- **Worked chain:** LB 99.99%, app 99.95%, DB 99.95%, cache 99.9% → `0.9999 × 0.9995 × 0.9995 × 0.999 ≈ 99.79%` (≈ 90 minutes per 30 days).
- **Dependency budgeting:** to reach 99.9% through five hard dependencies each needs about 99.98%, or some must become soft (fallback, cache, async).

### Interview Q&A
- **Q: Five dependencies at 99.9% each; what can you promise?** At best about 99.5% if all are hard dependencies. To promise more, make some soft, add redundancy, or improve them.
- **Q: Why is two-replica redundancy not "six nines"?** The formula assumes independence; correlated failures from shared software, config, infrastructure, and operators break it.
- **Q: Cheapest way to improve availability?** Often cut MTTR (detection, automated rollback, failover), because most downtime comes from changes and slow recovery.

---

# PART C — NICHE

## N1. Chaos Engineering and Game Days

### 90-second answer
**What it means**
- **Chaos engineering:** deliberately injecting controlled failure to verify the system behaves as expected, finding weaknesses before real incidents do.
- **Game day:** a planned team exercise simulating a failure to practise the response.

**How it works**
- **Cycle:** define **steady state** with SLIs → state a **hypothesis** ("if one replica dies, success stays above 99.9%") → inject the smallest realistic fault with a limited **blast radius** → observe and **abort** on guardrail breach → fix and **automate** the experiment as a regression test.
- **Fault types:** instance or pod kill, AZ loss, latency and packet loss, dependency errors, DNS failure, disk full, CPU or memory pressure, clock skew, certificate expiry.
- **Prerequisites:** working SLO dashboards and alerts, safe rollback, an informed on-call team, an abort switch.
- **Progression:** staging → small production blast radius off-peak → continuous automated experiments.
- **Tools:** Chaos Monkey, Gremlin, LitmusChaos, Chaos Mesh, AWS Fault Injection Service, Toxiproxy.
- **Game days:** pick a scenario, assign roles, run it, record surprises; variants include Wheel of Misfortune and DR tests.

### Interview Q&A
- **Q: Design a chaos program from scratch.** Start with observability and rollback readiness, run tabletop and staging experiments, then small production experiments with abort rules, publish and fix findings, automate repeats, gain sponsorship by showing prevented incidents.
- **Q: First experiment on a payment system?** Kill a replica or inject dependency latency in staging, checking idempotency, retries, and no duplicate charges.
- **Q: Convince leadership to allow it in production?** Show the cost of unknown failure modes, start with minimal blast radius and clear abort conditions, run at low traffic with on-call ready, and present findings that prevented real incidents.

---

## N2. Cell-Based Architecture, Shuffle Sharding, Static Stability

### 90-second answer
**What it means**
- **Cell-based architecture:** many independent, identical copies of the stack ("cells"), each serving a slice of customers.
- **Shuffle sharding:** each customer is mapped to a random small subset of workers, so one bad customer rarely hurts another.
- **Static stability:** the system keeps working in its current state when a dependency, usually a control plane, fails.

**How it works**
- **Cells:** a full stack with **no shared state** across cells and a thin, highly reliable routing layer. A cell failure affects about **1/N** of customers, and deploying cell by cell is a natural canary. Trade-offs: overhead, less burst capacity, and complex cross-cell operations and rebalancing.
- **Shuffle sharding:** with N workers and k per customer there are `C(N, k)` possible shards; two customers fully collide with probability `1/C(N,k)`. Example: 8 workers, 2 each → `C(8,2) = 28`, about 3.6%. Clients retry across their assigned workers.
- **Static stability:** separate control plane and data plane; **pre-provision** capacity instead of scaling during an outage, cache config and credentials locally, avoid runtime calls to global services on the critical path, keep serving the last known good state. Example: run enough spare capacity in other AZs so an AZ loss needs no scale-out.

### Interview Q&A
- **Q: What is a cell-based architecture and when use it?** Independent stacks behind a thin router that bound blast radius and enable cell-by-cell rollout; at large scale where global failure is unacceptable.
- **Q: Explain shuffle sharding with numbers.** Each customer gets k of N workers; a bad customer hurts only its k workers; full overlap probability is `1/C(N,k)` (for 8 and 2, 1 in 28).
- **Q: Weakness of cells?** The router and any shared component become single points of failure, and moving customers between cells is complex.

---

## N3. Production Readiness Reviews, Reliability Maturity Models

### 90-second answer
**What it means**
- **PRR:** a structured check that a service is ready to launch or be supported by SRE.
- **Maturity model:** a staged framework for assessing and improving an organisation's reliability practices.

**How it works**
- **PRR checklist:** SLOs and alerts; failure modes and dependencies; capacity and load tests; canary, rollback, and flags; on-call, runbooks, ownership; backups and DR with RTO/RPO; security and compliance. Output: gaps with owners and deadlines and a **go / conditional go / not-ready** decision. Keep it risk-based (tier-0 services get deeper review) and collaborative, not a gate teams dread.
- **Engagement model (Google-style):** SRE support is earned; services failing standards can be handed back.
- **Maturity stages:** Reactive → Proactive (SLOs, postmortems) → Managed (error budgets drive decisions, automation) → Optimised (chaos testing, reliability in planning). Score dimensions: SLOs, incidents, observability, change safety, capacity, toil, on-call, culture.
- **Program components:** weekly ops review, monthly SLO review, cross-team postmortem review, reliability roadmap, leadership metrics (SLO attainment, incidents, MTTR, repeats, toil, on-call load), templates, service tiering. Use maturity as a guide; outcomes matter more than the level number.

### Interview Q&A
- **Q: What do you check in a PRR?** SLOs and alerting, failure modes, capacity, safe rollout and rollback, on-call and runbooks, backups and DR, security; output owned gaps and a launch recommendation.
- **Q: A team fails the PRR on a major gap but wants to launch.** Quantify the risk, propose mitigations (limited rollout, feature flag, reduced scope, conditional go with deadline), and have the business owner accept the risk explicitly and in writing.
- **Q: How do you measure SRE success?** SLO attainment, MTTR and repeat rate, share of incidents caught by monitoring, toil %, on-call load, action-item closure, developer satisfaction, not uptime alone.

---

## One-Page Recap

| Topic | Remember this |
|---|---|
| C1 SLO / budget | SLI = good/valid, SLO = target, SLA = looser contract. 99.9% ≈ 43.2 min/30 d. Written budget policy |
| C2 Incidents | Mitigate first; IC coordinates; blameless postmortem with contributing factors and owned actions; ≤ ~2 incidents per 12 h shift |
| C3 Observability | Metrics, logs, traces, profiles; control cardinality; histograms not averaged percentiles; Prometheus + Thanos/Mimir at scale |
| C4 Toil | Manual, repetitive, automatable, no lasting value, scales linearly; keep under ~50%; eliminate, then automate safely |
| C5 Capacity | Forecast, per-instance capacity from realistic open-loop tests, N+1 headroom; QPS = per day / 86,400; peak 3–10× |
| C6 Design | SLOs first; "down, slow, or wrong?" per component; tested failover and restores |
| C7 Resilience | Timeouts; backoff + full jitter + retry budget; circuit breaker; bulkhead; shed load; idempotency |
| C8 Alert quality | Symptoms over causes; page only if urgent, actionable, impactful; measure actionable rate; dead-man's switch |
| G1 OTel | SDK + OTLP + Collector; semantic conventions; head vs tail sampling |
| G2 Obs cost | Attribute, cut cardinality/logs/sampling/retention, add quotas; protect SLO signals |
| G3 HA / DR | Data and split brain are hard; hidden shared fate; failback; test and measure RTO/RPO |
| G4 AIOps | Read-only first; human approval for writes; least privilege; evaluate on past incidents |
| G5 AI/LLM | TTFT, tokens/sec, quality, cost; GPU and provider limits; fallbacks; roll models like deploys |
| G6 Security + business | Business SLIs catch silent failures; protected audit and auth logs |
| G7 Availability math | Serial multiplies; parallel only if independent; `A = MTBF/(MTBF+MTTR)` |
| N1 Chaos | Steady state → hypothesis → small fault → abort rules → fix and automate |
| N2 Cells / shuffle / static stability | ≈ 1/N blast radius; collision `1/C(N,k)`; data plane serves without control plane |
| N3 PRR / maturity | Risk-based launch checklist with owned gaps; maturity guides, outcomes matter |
