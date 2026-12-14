# SRE — Core Concepts: Revision Notes

**Scope:** Section 1 (SRE) → Concepts → **Core** (8 topics) from `High_Demand_Topics_By_Role.md`.
**Use:** quick revision before interviews. Each topic follows the same layout:
`What it is → Why it matters → Key ideas → Numbers/formulas → Interview Q&A → Common mistakes → 30-second answer`

| # | Topic |
|---|---|
| 1 | SLI / SLO / SLA, error budgets, burn-rate alerting |
| 2 | Incident management, on-call, blameless postmortems |
| 3 | Observability (metrics, logs, traces; Prometheus, Grafana, Datadog) |
| 4 | Toil reduction and automation |
| 5 | Capacity planning, load testing, back-of-envelope estimation |
| 6 | Reliability-focused system design |
| 7 | Resilience patterns |
| 8 | Alert quality (fatigue, signal-to-noise, symptom-based alerting) |

---

## 1. SLI / SLO / SLA, Error Budgets, Burn-Rate Alerting

### What it is
- **SLI (Service Level Indicator):** a measurement of user-visible behaviour, usually a ratio: `good events / valid events`.
- **SLO (Service Level Objective):** the internal target for an SLI over a window. Example: "99.9% of requests succeed in under 300 ms, over 30 days."
- **SLA (Service Level Agreement):** a contract with consequences (credits, penalties). Always looser than the SLO.
- **Error budget:** `1 − SLO`. The amount of unreliability you are allowed. Spending it on releases and experiments is how product velocity and reliability are balanced.

### Why it matters
- Replaces arguments ("is it reliable enough?") with a number both product and engineering agreed on.
- 100% is the wrong target: it is unaffordable, users cannot perceive it past their own network's reliability, and it freezes all change.

### Key ideas
- **Good SLIs** measure the user journey: availability, latency (percentiles), correctness, freshness (data pipelines), throughput, durability.
- **Measure close to the user:** load balancer or client-side, not only server-side metrics.
- **Use percentiles (p95/p99), not averages.** Averages hide the slow tail. Never average percentiles across instances; aggregate histograms instead.
- **Critical User Journeys (CUJs):** write SLOs per journey (checkout, login, search), not per component.
- **Window:** rolling 28/30 days is common. Calendar windows reset budgets and encourage end-of-month risk-taking.
- **SLO must be tighter than the SLA** so you react before you pay.
- **Error budget policy** (agreed in advance, written down): what happens when the budget is spent. Typical actions: freeze risky releases, shift engineers to reliability work, require extra review. Signed off by product and engineering leadership.
- **Dependencies:** your SLO cannot exceed what your critical dependencies provide (see availability math below).

### Numbers and formulas
| SLO | Allowed downtime per 30 days | Per year |
|---|---|---|
| 99% | 7.2 hours | 3.65 days |
| 99.9% | 43.2 min | 8.76 hours |
| 99.95% | 21.6 min | 4.38 hours |
| 99.99% | 4.32 min | 52.6 min |
| 99.999% | 26 sec | 5.26 min |

- **Request-based budget:** `allowed bad requests = total requests × (1 − SLO)`.
- **Burn rate** = `observed error rate / (1 − SLO)`. Burn rate 1 means the budget runs out exactly at the end of the window. Burn rate 10 means it is gone in 1/10 of the window.
- **Serial dependencies multiply:** five services at 99.9% each give about `0.999^5 ≈ 99.5%`.
- **Redundant (parallel) components:** `1 − (1 − a)^n`, valid only if failures are independent (shared regions, config and deploys break that assumption).

### Burn-rate alerting (multi-window, multi-burn-rate)
Alert on how fast budget is being spent, not on raw error rate. Pair a long window (is it real?) with a short window (is it still happening?). Values below are for a 30-day SLO, from the Google SRE Workbook.

| Severity | Burn rate | Long window | Short window | Budget consumed |
|---|---|---|---|---|
| Page | 14.4× | 1 h | 5 min | 2% |
| Page | 6× | 6 h | 30 min | 5% |
| Ticket | 1× | 3 days | 6 hours | 10% |

- Fast burn = acute outage, wake someone. Slow burn = chronic leak, handle in working hours.
- The short window makes the alert reset quickly after recovery, which reduces noise.

### Interview Q&A
- **Q: How do you choose an SLO target?** Start from user expectations and measured history, not aspiration. Check what dependencies allow, what the SLA says, and what the cost of each extra nine is (each roughly 10× harder). Review it regularly.
- **Q: Product wants 100% availability. Your response?** Explain it is unattainable and not valuable beyond the user's own connection reliability. Propose a target based on user impact, show the cost of each nine, and use the error budget to trade velocity against reliability.
- **Q: Service is at 99.99% but customers complain. Why?** The SLI is wrong or too coarse: averages hide the tail, a heavy customer segment or region is hurt, measurement is server-side so it misses failures upstream, synthetic probes differ from real traffic, or the SLI ignores correctness and latency.
- **Q: Budget is exhausted and a critical launch is tomorrow?** Follow the pre-agreed policy. Assess launch risk (feature flags, canary, small blast radius), get explicit sign-off from the business owner for an exception, and document it. The policy exists so this is a business decision, not a debate.
- **Q: Why not alert on every SLO miss?** Alerts should reflect budget burn and user impact. Static thresholds page on harmless blips and miss slow leaks.
- **Q: SLO for a batch or data pipeline?** Freshness (age of newest data), completeness, correctness, and coverage, not request latency.

### Common mistakes (red flags)
- SLOs copied from the SLA or set at "as high as possible."
- Component SLOs only (CPU, pod count) with no user-facing SLI.
- Averages instead of percentiles.
- No error budget policy, so the budget is ignored when exhausted.
- Too many SLOs per service (aim for a few per critical journey).

### 30-second answer
"An SLI measures user experience as a good-events ratio, an SLO is the target for it, and an SLA is the contractual promise that sits looser. The error budget is 1 minus the SLO and is spent on change. We alert on budget burn rate with multi-window alerts, and a written error budget policy decides what happens when it runs out."

---

## 2. Incident Management, On-Call, Blameless Postmortems

### What it is
A structured process to **detect, mitigate, resolve, and learn from** production failures, with clear roles, communication, and follow-up.

### Why it matters
Incidents cannot be fully prevented. Fast, calm, well-coordinated response limits user impact, and good learning prevents repeats.

### Incident lifecycle
`Detect → Triage (severity) → Mitigate → Resolve → Postmortem → Follow-up actions`
- **Mitigate first, root-cause later.** Restore service by the fastest safe means: rollback, feature flag off, traffic shift or failover, scale out, load shedding, restart.
- **Rollback is usually safer than a hot fix** because it is a known-good state.
- Preserve evidence (logs, metrics, heap or thread dumps) before restarting if feasible.

### Roles (Incident Command System style)
| Role | Responsibility |
|---|---|
| Incident Commander (IC) | Owns the incident, makes decisions, delegates, does **not** debug |
| Ops / Tech lead | Hands-on investigation and mitigation |
| Communications lead | Status page, stakeholder and customer updates, regular cadence |
| Scribe | Timeline and decisions log (feeds the postmortem) |
| SMEs | Brought in for specific components |

### Severity and escalation
- Define severity by **user and business impact**, not by cause (for example SEV1 = major user-facing outage or data loss, SEV3 = minor degradation).
- Severity drives who is paged, update frequency, and whether executives are notified.
- Escalation policy: primary → secondary → manager, with time-based auto-escalation.

### Key metrics
- **MTTD** (detect), **MTTA** (acknowledge), **MTTR** (restore, repair, or resolve depending on definition: state yours).
- Means hide outliers. Prefer percentiles and track incident count, repeat incidents, and the share **detected by monitoring vs by customers**.

### On-call health
- Rotation size big enough to be sustainable (commonly 6–8+ people per rotation), primary + secondary, follow-the-sun where possible.
- Load guideline from Google: at most about **2 incidents per 12-hour shift** so there is time to fix and learn.
- Every page needs an actionable runbook; shadowing and handover notes for new people; fair compensation and time off after a heavy shift.
- Track pages per shift, off-hours pages, and noisy alerts. Reducing them is real engineering work.

### Blameless postmortem
- **Goal:** learn how the system and process allowed the failure, not find someone to punish. People act sensibly given what they knew; fix the conditions.
- **Structure:** summary and impact (users, duration, revenue) → timeline → detection → response → **contributing factors** (rarely one "root cause") → what went well / badly / where we got lucky → action items with owner, priority, and due date → lessons.
- **Action items:** prefer fixes that remove the class of failure (guardrails, automation, tests) over "be more careful" or "add a doc." Track to completion.
- **5 Whys has limits:** it forces a single linear chain. Complex failures have multiple interacting causes.
- Share widely; review recurring themes across postmortems.

### Interview Q&A
- **Q: You are IC and two seniors disagree on mitigation. What do you do?** Time-box the debate, prefer the lowest-risk reversible action (usually rollback), assign one person to test each hypothesis in parallel if safe, make and log the decision, and revisit afterward.
- **Q: Leadership wants someone blamed after an outage.** Explain blame hides information and makes people conceal mistakes. Offer accountability for fixing systems: owners for action items, and a review of process or decisions, not individuals.
- **Q: How do you reduce repeat incidents and prove it?** Tag incidents by cause category, track recurrence rate, close action items, and show trends (fewer repeats, lower MTTR, fewer customer-detected incidents).
- **Q: Design on-call for 8 engineers running a 24x7 service.** One primary and one secondary weekly rotation, escalation to a manager, runbooks, paging only on SLO-impacting symptoms, handover notes, shadow period, load and compensation review, quarterly alert-quality audit.
- **Q: Worst outage you handled?** Use a structured story: situation, impact, your role, actions and decisions, outcome, what changed afterwards, measurable result.

### Common mistakes (red flags)
- Hero culture ("I fixed it alone at 3 AM").
- Debugging root cause while users are still down.
- IC doing hands-on debugging instead of coordinating.
- Postmortems with no owners or deadlines, or "human error" as the root cause.
- No customer communication cadence.

### 30-second answer
"Detect, triage by impact, mitigate first, resolve, then learn. Clear roles: an IC who coordinates, an ops lead who fixes, a comms lead. Postmortems are blameless, list contributing factors and have owned, tracked action items. On-call stays healthy with limited load, runbooks, and alert quality work."

---

## 3. Observability (Metrics, Logs, Traces; Prometheus, Grafana, Datadog)

### What it is
The ability to understand a system's internal state from its outputs, so you can answer **new questions** (unknown-unknowns) without shipping new code. **Monitoring** answers known questions ("is CPU above 90%?").

### Signals
| Signal | Best for | Cost/risk |
|---|---|---|
| **Metrics** (numeric time series) | Trends, alerting, SLOs, capacity | Cardinality explosion |
| **Logs** (events with context) | Detail on what happened | Volume, cost, PII |
| **Traces** (request path across services) | Latency and dependency analysis | Sampling needed |
| **Profiles** (continuous profiling) | CPU/memory hot spots in code | Overhead, tooling |

Debugging flow: **metric alert → dashboard narrows scope → trace shows slow hop → logs show the error → profile shows the code.**

### Frameworks
- **Golden signals (Google):** latency, traffic, errors, saturation.
- **RED** (request-driven services): Rate, Errors, Duration.
- **USE** (resources): Utilization, Saturation, Errors.

### Metrics essentials
- Types: **counter** (only increases; use `rate()`), **gauge** (goes up/down), **histogram** (bucketed distribution, aggregatable), **summary** (client-side quantiles, not aggregatable).
- **Cardinality** = number of unique label combinations. Never use unbounded labels (user ID, request ID, full URL). It is the top cause of Prometheus memory blow-ups and observability bills.
- **Histogram quantile:** `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))`.
- Error ratio example: `sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`.

### Prometheus (know the basics)
- **Pull model:** scrapes `/metrics` endpoints found via service discovery; stores in a local TSDB (WAL, compaction).
- Strengths: simple, powerful PromQL, great Kubernetes fit. Limits: single node storage and no built-in long-term or global view.
- Scale out with **Thanos, Mimir/Cortex, or VictoriaMetrics** (remote write, long-term storage, global query).
- **Alertmanager:** groups, deduplicates, routes, silences, and inhibits alerts.
- Use recording rules for expensive queries; watch series churn and scrape duration.

### Logs
- **Structured (JSON)** with trace/request IDs, service, level; sample noisy debug logs; scrub PII/secrets.
- Pipeline example: agent (Fluent Bit / Vector) → buffer (Kafka) → store (Loki, Elasticsearch, ClickHouse). Retention tiers control cost.

### Tracing and OpenTelemetry
- **OpenTelemetry (OTel):** vendor-neutral standard for SDKs, the Collector, and the OTLP protocol; covers traces, metrics, and logs.
- **Context propagation** (W3C Trace Context) links spans across services; broken propagation = broken traces.
- **Sampling:** head-based (decide at the start, cheap, may miss rare errors) vs **tail-based** (decide after the trace completes; keep slow and error traces; needs more resources).

### Tool landscape
- **Prometheus + Grafana (+ Loki, Tempo):** open source, flexible, you operate it.
- **Datadog / New Relic / Dynatrace / Honeycomb:** managed, fast to adopt, cost grows with data and cardinality.
- Build-vs-buy trade-off: engineering time and control vs licence cost and vendor lock-in. OTel reduces lock-in.

### Interview Q&A
- **Q: Monitoring vs observability?** Monitoring tracks predefined checks; observability lets you ask arbitrary new questions using high-cardinality, correlated telemetry.
- **Q: p99 spiked but the average looks fine. How do you debug?** Confirm via histogram percentiles, slice by endpoint, region, version, and customer, use traces to find the slow hop, check saturation (CPU throttling, GC, connection pools), then logs and profiles for that service. Compare against recent deploys.
- **Q: Prometheus is running out of memory. What do you check?** Series count and churn (high cardinality labels), scrape targets and interval, expensive queries, retention. Fix: drop or relabel labels, recording rules, shard by function, move long-term data to Thanos/Mimir.
- **Q: Instrument a new microservice end to end.** RED metrics via a shared library, structured logs with trace IDs, OTel tracing with propagation, health and readiness endpoints, SLO dashboard, burn-rate alerts, runbook.
- **Q: Cut observability cost by 40% without losing signal?** Find top cost drivers, remove unused metrics and high-cardinality labels, sample traces (tail-based for errors/slow), reduce debug logs, tier retention, aggregate at the collector, review dashboards and alerts nobody uses.

### Common mistakes (red flags)
- Dashboards with no purpose ("wall of graphs"), no hierarchy from overview to drill-down.
- Alerting on causes (CPU 80%) instead of symptoms.
- Unbounded labels. Averaging percentiles. Logs without correlation IDs.
- Monitoring that depends on the system being monitored.

### 30-second answer
"Observability lets us debug unknown problems using correlated metrics, logs, traces, and profiles. We use golden signals, RED and USE, instrument with OpenTelemetry, and keep cardinality and cost under control. Prometheus stores metrics and Alertmanager routes alerts; at scale we add Thanos or Mimir."

---

## 4. Toil Reduction and Automation

### What it is
**Toil** is operational work that is manual, repetitive, automatable, tactical (reactive), has no enduring value, and **scales linearly with service growth**. Examples: manual deploys, ticket-driven access grants, restarting stuck jobs, hand-editing configs.

### What is NOT toil
Engineering projects, design, postmortem write-ups, and one-off work that improves the system. Overhead like meetings is not toil either, but it is not engineering time.

### Why it matters
- Toil crowds out engineering work and burns people out.
- Google SRE guideline: keep toil **below ~50% of time**; the rest goes to engineering that reduces future toil.
- If operations load grows linearly with the service, the team must grow linearly too, which does not scale.

### How to attack it
1. **Measure:** time-track or tag tickets and pages; list the top toil sources by hours per week.
2. **Prioritise** with `frequency × time per occurrence × number of people` against the cost to automate, and the risk of the manual step.
3. **Eliminate before automating:** can the work be removed by changing the design, defaults, or process?
4. **Automate safely:** idempotent scripts, dry-run mode, logging, rollback, tests, and review. Automation can cause bigger outages than manual work.
5. **Self-service** over tickets: give developers guardrailed tools.
6. **Verify and sustain:** track toil % and pages per week; stop the toil from returning.

### Automation maturity (rough ladder)
`manual → documented runbook → script → one-click tool → self-service → fully automatic / self-healing`

### Interview Q&A
- **Q: How do you decide what to automate first?** Highest hours saved per effort, then risk reduction (error-prone manual steps), then people impact (on-call pain). Include maintenance cost of the automation.
- **Q: Tell me about a time you reduced toil.** Name the task, how you measured it, what you built, and the result (for example "cut 12 hours per week of access requests to near zero with a self-service workflow").
- **Q: When should you NOT automate?** Rare tasks, unstable processes, or when automation cost exceeds benefit, or when the process itself should be removed.
- **Q: Risks of automation?** Runaway actions at scale, hidden dependencies, loss of operator skill. Mitigate with rate limits, canarying the automation, circuit breakers, audit logs, and human approval for destructive actions.

### Common mistakes (red flags)
- Automating a bad process instead of fixing it.
- Throwaway scripts with no owner, tests, or docs.
- No measurement ("it felt like toil").
- Calling any ops work toil, or any engineering work valuable.

### 30-second answer
"Toil is manual, repetitive, automatable work with no lasting value that grows with the service. I measure it, rank by time saved versus effort and risk, remove it by design where possible, then automate with safe, tested tooling or self-service, and keep it under about half of the team's time."

---

## 5. Capacity Planning, Load Testing, Back-of-Envelope Estimation

### What it is
Making sure the system has **enough resources, at acceptable cost, for expected and unexpected demand**, and proving it with tests.

### Capacity planning process
1. **Forecast demand:** organic growth, seasonality (daily, weekly, events), launches, marketing, and inorganic changes (new customer onboarding).
2. **Know unit capacity:** how much load one instance/shard handles at target latency (from load tests).
3. **Add headroom:** for spikes, failures (N+1 or N+2), deployments, and slow scale-up.
4. **Plan for failure:** can remaining zones/regions absorb traffic if one fails?
5. **Review regularly,** compare forecast to actuals, and tie to cost.

### Resource view
Look at the bottleneck across CPU, memory, disk I/O, network, locks, thread/connection pools, database, and downstream services. Capacity is set by the **tightest** constraint.

### Why utilization is not "free"
- Queueing theory: as utilization approaches 100%, latency rises sharply (the "hockey stick"). Target well below saturation (commonly 50–70% for latency-sensitive services).
- **Little's Law:** `L = λ × W` (items in system = arrival rate × time in system). Useful to size pools and queues.

### Load testing types
| Type | Purpose |
|---|---|
| Load | Expected peak behaviour |
| Stress | Find the breaking point and failure mode |
| Soak / endurance | Memory leaks, resource exhaustion over hours |
| Spike | Sudden surges, autoscaling response |
| Breakpoint | Max sustainable throughput |

- Tools: k6, Locust, Gatling, JMeter, Vegeta. Use realistic data, think time, and traffic mix; consider **traffic replay or shadowing** for production-like tests.
- **Coordinated omission:** a load tool that waits for slow responses before sending the next request under-reports latency. Use open-loop (constant arrival rate) tests.
- Safe testing in production: limit blast radius, use synthetic tenants, have a kill switch, and watch SLOs.

### Autoscaling caveats
- Scale-up lag (instance boot, image pull, cache warm-up) means spikes can hurt before capacity arrives. Use warm pools, predictive scaling, or keep headroom.
- Flapping from bad thresholds or metrics lag; set cooldowns and scale-down policies.
- Scaling a stressed, failing dependency can make things worse (more connections to an overloaded database).

### Back-of-envelope toolkit
- **Seconds per day ≈ 86,400** (~100k). `QPS = requests per day / 86,400`.
- Example: 1M daily users × 10 requests = 10M/day ≈ **115 QPS average**; peak is often 3–10× average.
- **Storage:** `items × size × retention × replication factor`. **Bandwidth:** `QPS × payload size`.
- Rough latency numbers: memory reference ~100 ns; SSD random read ~100 µs; same-datacenter round trip ~0.5 ms; cross-region ~50–150 ms.
- Servers needed ≈ `peak QPS / QPS per server`, then add headroom and N+1.

### Interview Q&A
- **Q: Plan capacity for a 10× traffic event.** Baseline and forecast, find bottlenecks via load tests, scale-out plan and pre-warm, raise quotas and limits (cloud and database), check dependencies, set load-shedding and degradation, run a game day, define a rollback and on-call plan, and monitor in real time.
- **Q: Autoscaling is too slow and spikes cause outages.** Check metric lag and cooldowns; pre-scale or schedule for known events, keep headroom, use faster-starting images and warm pools, add load shedding and queueing, and scale on a leading indicator (queue depth, request rate).
- **Q: p99 doubled after a deploy but CPU is flat.** Compare versions with traces, look for lock contention, GC pauses, new downstream call, connection pool limits, retries, cold caches, or noisy neighbours; use a profile or flame graph.
- **Q: How do you load test in production safely?** Small percentage first, isolated test data, strict abort conditions tied to SLO burn, kill switch, off-peak where possible, and notify stakeholders.

### Common mistakes (red flags)
- Planning for average instead of peak. No N+1 or regional failover capacity.
- Load tests with unrealistic data or traffic mix.
- Ignoring quotas, connection limits, and dependency capacity.
- Treating CPU as the only resource.

### 30-second answer
"Forecast demand, measure per-instance capacity with realistic load tests, add headroom for spikes and failures, and verify the bottleneck across the whole stack including dependencies. Keep utilization low enough for stable latency and revisit forecasts against real data and cost."

---

## 6. Reliability-Focused System Design

### What it is
Designing systems with **failure as a normal condition**: explicit SLOs, known failure modes, bounded blast radius, and safe operations.

### Answer framework (use in interviews)
1. **Clarify:** users, use cases, scale, read/write ratio, latency and availability targets (**SLOs**), consistency needs, constraints.
2. **Estimate:** QPS, storage, bandwidth, growth.
3. **High-level design:** components, data flow, APIs, data model.
4. **Deep dive on reliability:** for each component ask *"what if it is down, slow, or wrong?"*; redundancy, replication, failover, data durability, degradation.
5. **Operability:** observability, alerting, deployment and rollback, config changes, runbooks.
6. **Scale and cost:** bottlenecks, caching, sharding, capacity, cost trade-offs.
7. **Security and compliance.**
8. **Trade-offs:** state alternatives, what you would build first (MVP) and what comes later.

### Reliability building blocks
- **Redundancy** at every layer (instances, zones, regions) and **no single point of failure (SPOF)**.
- **Stateless services** behind load balancers with health checks and connection draining; keep state in replicated stores.
- **Data:** replication (sync vs async), backups with tested restores, point-in-time recovery, RTO/RPO targets.
- **Isolation:** bulkheads, separate pools per tenant or priority, cell-based architecture to limit blast radius.
- **Graceful degradation:** keep core features working when optional ones fail (serve cached or stale data, disable recommendations).
- **Safe change:** canary, progressive rollout, feature flags, backward-compatible migrations.
- **Control plane vs data plane:** the data plane should keep serving traffic when the control plane is down (static stability).

### HA and DR options
| Strategy | RTO | RPO | Cost |
|---|---|---|---|
| Backup and restore | hours | hours | lowest |
| Pilot light | tens of minutes | minutes | low |
| Warm standby | minutes | seconds–minutes | medium |
| Active-active multi-region | near zero | near zero | highest, hardest consistency |

- **RTO:** how long you can be down. **RPO:** how much data you can lose.
- Active-active needs a conflict and consistency strategy (CAP/PACELC trade-offs); active-passive needs **tested** failover.

### Failure-mode checklist
Dependency down or slow, partial failure, network partition, bad deploy or config, traffic spike or retry storm, data corruption, expired certificate or credentials, quota or limit hit, region failure, human error.

### Interview Q&A
- **Q: Design a highly available payment/notification service.** Start with SLOs and correctness needs (idempotency, no double charge), multi-AZ stateless tier, replicated store with durable writes, queues with retries and dead-letter handling, idempotency keys, rate limits, graceful degradation, monitoring on SLO burn, and DR with tested failover.
- **Q: A downstream dependency is slow, not down. What happens?** Threads and connections pile up and the slowness spreads upstream. Protect with timeouts, circuit breaker, bulkheads, load shedding, caching or fallback, and tight retry budgets.
- **Q: Active-active vs active-passive?** Active-active gives lower failover time and better capacity use but needs conflict handling and costs more; active-passive is simpler but failover must be rehearsed and standby capacity must be real.
- **Q: What do you not protect against, and why?** State explicit limits (for example, simultaneous multi-region failure) tied to cost versus risk and the SLO.

### Common mistakes (red flags)
- Happy-path-only design; no failure analysis.
- Claiming "exactly once" without idempotency.
- Backups never restored. Failover never tested.
- Shared fate hidden (one DNS, IAM, or config system for every region).
- Ignoring operations (rollout, rollback, monitoring).

### 30-second answer
"I start with requirements and SLOs, estimate scale, sketch the architecture, then interrogate every component for failure modes: redundancy, isolation, degradation, data durability, and safe rollout. I finish with observability, cost, and explicit trade-offs."

---

## 7. Resilience Patterns

### What it is
Techniques that keep a service useful when parts of it, or its dependencies, fail or slow down, and that stop failures from cascading.

### The patterns
| Pattern | What it does | Watch out for |
|---|---|---|
| **Timeouts** | Bound waiting on every remote call | Missing or too-long timeouts cause resource exhaustion; set from dependency latency (e.g., p99 + margin) |
| **Retries** with **exponential backoff + jitter** | Recover from transient errors | Retry storms; retry only idempotent operations and only retryable errors |
| **Retry budget** | Cap retries to a fraction of traffic (for example ≤10%) | Without it, retries amplify load |
| **Circuit breaker** | Stop calling a failing dependency; closed → open → half-open probes | Tuning thresholds; needs a fallback |
| **Bulkhead** | Separate resource pools so one failure cannot consume everything | Over-partitioning wastes capacity |
| **Load shedding** | Reject excess low-priority work to protect the core | Needs priority classification |
| **Rate limiting** | Limit per client or tenant (token bucket, leaky bucket, sliding window) | Fairness, distributed counters |
| **Backpressure** | Signal upstream to slow down instead of queueing unboundedly | Unbounded queues hide overload |
| **Hedged requests** | Send a second request after a delay to cut tail latency | Extra load; only for idempotent, cheap calls |
| **Graceful degradation** | Return partial or cached results | Decide what is essential in advance |
| **Idempotency keys** | Make retries safe | Needs durable storage of keys |
| **Deadline propagation** | Pass remaining time budget downstream | Stops wasted work after caller gave up |
| **Caching / request coalescing** | Reduce load and absorb spikes | Stampedes, stale data |

### Failure modes to name
- **Cascading failure:** overload in one component spreads (retries and queues multiply load).
- **Retry storm / amplification:** retries at several layers multiply (3 retries at each of 3 layers can turn one request into dozens of calls).
- **Thundering herd / cache stampede:** many clients hit the origin at once after a cache expiry or restart. Fix with jitter, request coalescing, staggered TTLs, locking or early refresh.
- **Metastable failure:** a system stays broken after the trigger is gone because a feedback loop (retries, cold caches, queue backlog) sustains overload. Recovery needs shedding load, disabling retries, or draining queues.
- **Fail-open vs fail-closed:** choose by risk. Auth failing closed protects security; a feature flag service failing open keeps the site up.

### Backoff formula (example)
`sleep = random(0, min(cap, base × 2^attempt))` ("full jitter"). Jitter prevents synchronised retries.

### Interview Q&A
- **Q: How can retries cause an outage?** They multiply load on an already struggling dependency, across layers, and synchronise without jitter. Use budgets, backoff with jitter, deadlines, and retry at one layer only.
- **Q: Circuit breaker states?** Closed (normal), open (fail fast), half-open (limited probes to test recovery).
- **Q: What is a metastable failure? Example and mitigation.** A sustained overload state kept alive by a feedback loop, for example retry traffic plus a cold cache after a brief outage. Mitigate with load shedding, retry limits, request prioritisation, and gradual traffic ramp-up.
- **Q: Rate limiting algorithms?** Token bucket (allows bursts), leaky bucket (smooth output), fixed window (simple, edge bursts), sliding window (accurate, more memory).
- **Q: Scaling out during an overload: good idea?** Sometimes, but new instances start cold and hit dependencies harder; shed load and protect dependencies first.

### Common mistakes (red flags)
- No timeouts, or infinite retries, or retries without jitter.
- Retrying non-idempotent operations (double payments).
- Unbounded queues.
- Circuit breakers without fallbacks, or never tested.
- Assuming patterns work without failure testing (chaos or game days).

### 30-second answer
"Every remote call needs a timeout. Retries use backoff, jitter, and a budget, and only for idempotent operations. Circuit breakers and bulkheads isolate failing dependencies, load shedding and backpressure protect capacity, and graceful degradation keeps core features alive. I verify them with failure testing."

---

## 8. Alert Quality (Fatigue, Signal-to-Noise, Symptom-Based Alerting)

### What it is
Designing alerts so that **every page is urgent, actionable, and about user impact**, and so humans are not trained to ignore the pager.

### Principles
- **Alert on symptoms, not causes.** "Checkout error rate high" (user pain) beats "CPU 85%" (may be fine). Use cause-based metrics for dashboards and diagnosis.
- **Page only when** the issue is urgent, needs human action now, and affects SLOs. Everything else is a ticket, a dashboard, or auto-remediation.
- **Every alert needs:** clear title, impact, severity, dashboard link, runbook link, and an owner.
- **SLO-based (burn-rate) alerts** reduce noise and catch slow leaks (see topic 1).
- **Tune continuously:** a noisy alert is a bug.

### Common noise sources and fixes
| Problem | Fix |
|---|---|
| Flapping alerts | Longer evaluation window, `for:` duration, hysteresis |
| Duplicate alerts for one failure | Grouping and deduplication; inhibition (suppress downstream alerts when the root alert fires) |
| Static thresholds on variable load | Ratios, SLO burn rate, anomaly detection (with care) |
| Alerts with no action | Delete, downgrade to ticket, or automate the fix |
| Alerts from low-value services | Route to ticket or business hours |
| Maintenance noise | Silences, maintenance windows |
| Missing data treated as OK | Explicit "no data" and dead-man's-switch alerts |

### Alert quality metrics
- **Actionable rate:** % of pages that needed human action (target high; aim for near 100%).
- **Pages per shift** and **off-hours pages** (see the ~2 incidents per 12-hour shift guideline).
- **Time to acknowledge and resolve,** repeat alerts, and **detected by customer vs monitoring** share.
- Monthly or quarterly alert review: top noisiest, top unactionable, and any incident with no alert.

### Routing and escalation
- Severity-based routing (page vs Slack vs ticket), ownership by service, schedules and escalation policy (PagerDuty, Opsgenie).
- Meta-monitoring: **who watches the monitoring system?** Use a dead-man's switch (a heartbeat that pages if it stops) and an independent, out-of-band notification path.

### Interview Q&A
- **Q: Design alerting for 500 microservices and 20 teams.** Standard SLO and RED-based alerts via shared templates, per-team ownership and routing, burn-rate paging, ticket-level alerts for slow burn, inhibition rules, runbook requirement, central quality dashboard, and periodic reviews.
- **Q: The team is suffering alert fatigue. What do you do?** Measure first (top noisy alerts, actionable rate), delete or fix the worst offenders, convert cause-based alerts to symptom-based ones, group and inhibit, add runbooks and auto-remediation, set an on-call load budget.
- **Q: Cause-based alerts: always bad?** No. They are useful as non-paging signals or for resource exhaustion that will certainly become user impact (disk filling in 2 hours, expiring certificate).
- **Q: How do you know your alerts are good?** High actionable rate, incidents are detected by alerts before customers, low pages per shift, and postmortems rarely say "no alert fired."

### Common mistakes (red flags)
- Paging on everything "just in case."
- No runbooks or owners. Alerts nobody can explain.
- Never deleting alerts after incidents ("add an alert" as every action item).
- Monitoring that fails silently.

### 30-second answer
"Page only for urgent, actionable, user-impacting symptoms, ideally using SLO burn rates. Everything else becomes a ticket or a dashboard. Each alert has an owner and a runbook, and we measure actionable rate and pages per shift and keep pruning noise."

---

## One-Page Recap (Last-Minute Revision)

| Topic | Remember this |
|---|---|
| SLO / error budget | SLI = good/valid ratio, SLO = target, SLA = contract. Budget = 1 − SLO. Burn-rate alerts: 14.4× over 1 h and 6× over 6 h page, 1× over 3 days is a ticket |
| Incidents | Mitigate first. IC coordinates, does not debug. Blameless postmortem with contributing factors and tracked actions |
| Observability | Metrics, logs, traces, profiles. Golden signals, RED, USE. Control cardinality and cost. OTel for portability |
| Toil | Manual, repetitive, automatable, no lasting value, scales linearly. Keep below ~50%. Eliminate, then automate safely |
| Capacity | Forecast, headroom, N+1, load test with realistic traffic. Latency climbs sharply near saturation |
| System design | SLOs first, then ask "what if it is down, slow, or wrong?" for each component. Test failover and restores |
| Resilience | Timeouts, retries with backoff + jitter + budget, circuit breakers, bulkheads, load shedding, idempotency |
| Alert quality | Symptoms over causes. Page only if urgent, actionable and impactful. Measure actionable rate and pages per shift |

### Numbers worth memorising
- 99.9% ≈ 43 min per 30 days; 99.99% ≈ 4.3 min; 99.999% ≈ 26 s.
- Burn-rate pairs: 14.4× / 1 h / 5 min; 6× / 6 h / 30 min; 1× / 3 d / 6 h.
- Serial availability multiplies: 5 × 99.9% ≈ 99.5%.
- Seconds per day ≈ 86,400. Peak ≈ 3–10× average (typical, verify per service).
- Toil budget < ~50%. On-call load ≤ ~2 incidents per 12-hour shift.
