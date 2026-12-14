# SRE — Growing and Niche Concepts: Revision Notes

**Scope:** Section 1 (SRE) → Concepts → **Growing** (7 topics) and **Niche** (3 topics) from `High_Demand_Topics_By_Role.md`.
Companion to `SRE_Core_Concepts_Revision_Notes.md` (Core topics). Nothing from the Core notes is repeated; cross-references point there.

**How to use:**
- **Growing** = rising in demand. Know the concept, one tool, and one worked example.
- **Niche** = specific companies or teams. Be able to explain it clearly in 2 minutes.

Layout per topic: `What it is → Why it matters → Key ideas → Numbers/formulas → Interview Q&A → Common mistakes → 30-second answer`

| Tier | # | Topic |
|---|---|---|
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

# PART A — GROWING

## G1. OpenTelemetry (OTel)

### What it is
A vendor-neutral, open standard (CNCF project) for generating, collecting, and exporting telemetry: **traces, metrics, and logs** (profiling is emerging). It standardises *instrumentation and transport*, not storage or dashboards.

### Why it matters
- Instrument once, send to any backend (Grafana, Datadog, Honeycomb, Splunk...). Reduces vendor lock-in and re-instrumentation cost.
- Surveys show high investment but low full adoption (in Grafana's 2026 survey about three-quarters invest, but only about 10% use it across all production workloads). Treat it as a rising, still-maturing skill.

### Key ideas
- **Components:**
  - **API** (what code calls) and **SDK** (implementation, sampling, exporters), per language.
  - **Instrumentation:** automatic (agents or libraries, fast to adopt) vs manual (custom spans and attributes, more meaningful).
  - **OTLP:** the wire protocol (gRPC on port 4317, HTTP on 4318).
  - **Collector:** a standalone pipeline: `receivers → processors → exporters`.
  - **Semantic conventions:** standard attribute names (`http.request.method`, `service.name`) so data is consistent across services and vendors.
- **Collector deployment patterns:**
  - **Agent** (sidecar or DaemonSet per node): low-latency local collection, add host and pod metadata.
  - **Gateway** (central pool): batching, tail sampling, routing, retries, credential isolation.
  - Common setup: agent → gateway → backend.
- **Useful processors:** `batch`, `memory_limiter`, `attributes`/`resource` (add or drop labels), filtering, and sampling (probabilistic or tail-based).
- **Context propagation:** W3C Trace Context (`traceparent` header) links spans across services. Broken propagation (a service or queue that drops headers) breaks traces.
- **Sampling:** head-based (decided at trace start; cheap; may miss rare errors) vs tail-based (decided after the trace finishes; keeps errors and slow traces; needs the gateway to hold complete traces in memory and route by trace ID).
- **Resource attributes** (`service.name`, `service.version`, `deployment.environment`) are what make telemetry searchable. Always set them.
- Maturity differs by signal and language. Check the project status page before committing.

### Interview Q&A
- **Q: Why OpenTelemetry over a vendor agent?** Portability, one instrumentation standard across languages and teams, and the Collector as a central control point for filtering, sampling, and cost.
- **Q: Where would you run the Collector?** Agent per node for local collection and metadata; a gateway tier for sampling, batching, and routing. Add memory limits and queue/retry so it cannot take down the host or lose data silently.
- **Q: Traces are broken between two services. What do you check?** Header propagation (`traceparent`), a proxy or message queue stripping headers, mismatched propagators, sampling decisions made independently, and clock or ID format issues.
- **Q: How do you roll OTel out across 200 services?** Start with auto-instrumentation and a shared platform library, enforce semantic conventions and resource attributes, put a Collector gateway in front of the backend, migrate by team, then add custom spans for critical journeys.
- **Q: Head vs tail sampling?** Head is cheap but blind to outcome; tail keeps interesting traces but costs memory and needs trace-ID-aware routing.

### Common mistakes (red flags)
- Instrumenting without semantic conventions (every team names things differently).
- No `service.name`/environment attributes.
- Collector without memory limits, batching, or retry, so it drops data or crashes.
- Sending everything with no sampling, then being surprised by the bill.
- Treating OTel as a backend. It is not one.

### 30-second answer
"OpenTelemetry is the vendor-neutral standard for generating and shipping traces, metrics, and logs. SDKs instrument the code, OTLP transports it, and the Collector's receivers, processors, and exporters let me filter, sample, and route centrally. It cuts lock-in, and I control cost with sampling at the Collector."

---

## G2. Observability Cost Control and Tool Consolidation

### What it is
Managing the **cost and sprawl** of telemetry (metrics, logs, traces, and the tools that store them) without losing the signal needed for reliability.

### Why it matters
- Telemetry volume grows faster than traffic. Cost is the top tool-selection criterion in Grafana's surveys (65% in 2026, 74% in 2025), and organisations commonly run many tools (the 2025 survey average was about eight).
- Cost is a reliability concern: when the bill forces blind spots, incidents get slower to debug.

### Key ideas
- **Measure first:** break cost down by signal, team, service, and tool. Find the top 10 cost drivers. You cannot cut what you cannot attribute (use labels or tags for ownership and showback).
- **Where cost comes from:**
  - **Metrics:** number of active series (cardinality), scrape interval, retention.
  - **Logs:** ingest volume, indexing, retention. Often the largest line.
  - **Traces:** span volume and sampling rate.
  - **Vendor pricing quirks:** custom metrics billed per unique series, per host, or per GB ingested.
- **Levers:**
  - **Cardinality governance:** remove unbounded labels, drop unused metrics, relabel or aggregate at ingestion.
  - **Sampling:** tail-based trace sampling (keep errors and slow traces); sample noisy logs.
  - **Log hygiene:** lower default levels, remove debug in production, structured and trimmed payloads.
  - **Tiering and retention:** hot (days), warm (weeks), cold or object storage (months), different retention per environment.
  - **Pre-aggregation:** recording rules, rollups, downsampling old data.
  - **Pipeline control:** filter and route at the Collector or log pipeline before the paid backend.
  - **Delete unused dashboards, alerts, and exporters.** Unused telemetry is pure cost.
  - **Guardrails:** per-team quotas or budgets, cardinality limits, CI checks for new metrics, alerts on ingest growth.
- **Tool consolidation:**
  - Too many tools means context switching, duplicated data, and slower incidents.
  - Consolidate by capability and ownership. Standardise on OTel so the backend can change.
  - **Build vs buy:** open source (Prometheus, Loki, Tempo) costs engineering time and operations; SaaS costs licence fees and risks lock-in. Decide with total cost of ownership, not licence price alone.
- **Principle:** cut cost by removing low-value data, never by removing the signals that drive SLO alerts and incident debugging.

### Interview Q&A
- **Q: Reduce observability cost by 40% without losing signal. How?** Attribute cost, then target the largest drivers: cardinality and unused metrics, log volume and levels, trace sampling, retention tiers, and pre-aggregation. Add quotas and CI checks to stop regrowth. Validate that SLO alerts and top-incident debugging paths still work.
- **Q: How do you decide whether to keep a metric or log?** Does any alert, SLO, dashboard, or past incident use it? If not, drop or sample it. If yes, keep the aggregated form at full fidelity.
- **Q: Build or buy your observability stack?** Depends on scale, team skill, and compliance. SaaS wins on time to value for small teams; open source wins on unit cost at large scale but needs a dedicated team. OTel keeps the option to switch.
- **Q: How do you keep teams from adding costly telemetry?** Visibility (showback dashboards), budgets or quotas, cardinality limits, and review of new metrics and log fields.

### Common mistakes (red flags)
- Cutting the bill by lowering SLO-critical data.
- One-time cleanup with no guardrails, so cost returns in months.
- No ownership tags, so nobody is accountable.
- Many overlapping tools, each partly adopted.

### 30-second answer
"I attribute observability cost by signal and owner, then cut low-value data: cardinality, log volume, trace sampling, retention. I add quotas and CI checks so it stays down, standardise on OpenTelemetry so tools can be swapped, and never touch the data that drives SLO alerts."

---

## G3. High Availability, Multi-Region Design, DR Drills

*(HA/DR option table with RTO/RPO per strategy is in Core notes, topic 6. This topic goes deeper on mechanics and testing.)*

### What it is
Designing for continued service through component, zone, or region failure (**HA**), and recovering from large-scale loss (**DR**), then proving both work by **testing**.

### Why it matters
Regional and control-plane outages do happen. An untested failover plan is a hypothesis, not a capability.

### Key ideas
- **Failure domains:** instance → rack → AZ → region → provider. Decide the domain you survive and cost it.
- **Multi-AZ** gives most of the HA value cheaply (low latency, synchronous replication feasible). **Multi-region** adds protection from regional events but adds latency, data consistency complexity, and cost.
- **Traffic steering:** DNS failover (TTL and caching delay recovery), global load balancer or anycast (faster, health-check based), client-side retries across endpoints. Health checks must reflect real readiness, not just "process up."
- **Data is the hard part:**
  - **Async replication:** fast, but failover can lose recent writes (RPO > 0). **Sync replication:** no loss, but adds write latency and ties availability to the replica.
  - **Split brain:** two sites both think they are primary. Prevent with quorum, fencing, or a single authoritative promotion step.
  - **Active-active writes** need a conflict strategy: partition by tenant or region, last-writer-wins (risk of lost updates), CRDTs, or a globally consistent database (higher latency).
- **Failover and failback:** failover is rehearsed; **failback** (returning to the primary) is often forgotten and risky. Plan data re-sync direction.
- **Capacity:** the surviving region must absorb the load. Pre-provisioned or warm capacity, quotas raised in the DR region, and dependencies available there.
- **Hidden shared fate:** global control planes (IAM, DNS, config, secrets, CI/CD), one certificate authority, or a single dependency used by every region defeat multi-region.
- **Backups:** immutable and isolated copies (ransomware protection), tested restores, point-in-time recovery.
- **Testing ladder:**
  1. Tabletop exercise (walk through the plan).
  2. Backup restore test (measure real restore time against RTO).
  3. Component failover (database promotion).
  4. Full regional failover drill (staging, then production in a controlled window).
  5. Unannounced or automated recurring drills.
- **Measure real RTO and RPO** in drills; compare to targets and fix gaps.

### Interview Q&A
- **Q: Design to survive a full-region failure. What do you not protect?** Multi-region stateless tier, replicated data with a defined RPO, global traffic steering, warm capacity, and tested runbooks. State exclusions (for example simultaneous multi-region failure or a global control-plane outage) tied to cost versus risk.
- **Q: How do you validate DR works? When did you last fail over?** Scheduled drills with measured RTO/RPO, restore tests from backups, and findings tracked to closure. A good answer has a real drill and what it uncovered.
- **Q: DNS-based failover problems?** Resolver and client caching ignore low TTLs, so failover is slow and uneven. Prefer anycast or global load balancing for faster steering, with DNS as fallback.
- **Q: Async replica is 30 s behind and the primary dies. Promote?** Weigh data loss (up to 30 s of writes) against downtime cost and the business RPO. Fence the old primary, promote, reconcile lost writes where possible, and communicate the data-loss window.

### Common mistakes (red flags)
- DR plan never exercised, or backups never restored.
- Standby region with no capacity, quota, or the same dependencies.
- Forgetting failback and data reconciliation.
- Hidden single points of failure that span regions.
- Treating multi-region as always better. It adds complexity that can lower real availability.

### 30-second answer
"I choose the failure domain to survive, steer traffic with health-checked global routing, and treat data replication and split-brain as the hard part. Capacity and dependencies must exist in the other region, and I prove it with restore tests and failover drills that measure actual RTO and RPO."

---

## G4. AIOps / LLM-Assisted Root-Cause Analysis

### What it is
Using machine learning and large language models to assist operations: correlate alerts, summarise incidents, suggest causes, draft runbooks and postmortems, and in limited cases take remediation actions.

### Why it matters
- Surveys show strong interest (in Grafana's 2026 survey about 91% see value in AI-assisted root-cause analysis) but caution about autonomy (only about half rate autonomous action as very valuable or critical). So demand is "interest > requirement": know the concepts and the guardrails.

### Key ideas
- **Use cases (low to high risk):**
  1. **Summarisation:** incident timelines, alert context, handoff notes, postmortem drafts.
  2. **Alert correlation and deduplication:** group related alerts into one incident.
  3. **Anomaly detection:** statistical or ML baselines for seasonal metrics (needs tuning to avoid noise).
  4. **RCA assistance:** retrieve similar past incidents, recent deploys and changes, relevant logs and traces, suggest hypotheses.
  5. **Runbook assistance and automation:** guided steps or executed actions.
  6. **Autonomous remediation:** highest risk, narrow scope only.
- **Design principles:**
  - **Human in the loop for write actions;** read-only by default.
  - **Least privilege:** scoped, short-lived credentials; no broad admin access for an agent.
  - **Audit everything:** prompts, tool calls, actions, approvals.
  - **Ground the model** with real data (retrieval from telemetry, change events, runbooks). Show sources and evidence, not just conclusions.
  - **Guardrails:** allowlisted actions, rate limits, blast-radius limits, dry-run, easy rollback, kill switch.
  - **Evaluate offline** against past incidents before trusting it; track precision of suggestions and time saved.
- **Risks:**
  - **Hallucination:** confident but wrong causes or commands.
  - **Prompt injection:** malicious text in logs, tickets, or alert fields that steers the agent.
  - **Data leakage:** sending sensitive logs or secrets to external models. Redact and use approved providers.
  - **Over-trust and skill erosion:** engineers stop reasoning.
  - **Automation feedback loops:** an agent action triggers more alerts.
- **Measure value:** MTTR and MTTA trend, time to first useful hypothesis, alert reduction, acceptance rate of suggestions, and incidents caused by automation (should be zero).

### Interview Q&A
- **Q: How would you use LLMs to improve on-call without making things worse?** Start read-only: summarise alerts and incidents, surface related changes and past incidents with links to evidence. Add suggested runbook steps with human approval. Evaluate against historical incidents, keep scoped credentials and audit logs, and expand autonomy only for well-understood, reversible actions.
- **Q: What are the main risks of an agent that can run commands?** Hallucinated or destructive actions, prompt injection from telemetry content, excessive permissions, data leakage, and runaway loops. Mitigate with allowlists, approvals, least privilege, rate limits, and kill switches.
- **Q: How do you know it is working?** Compare MTTA/MTTR and responder effort against a baseline, measure suggestion accuracy, and review misses in postmortems.
- **Q: Anomaly detection vs static thresholds?** Anomaly detection handles seasonality but can be noisy and hard to explain. Use it for non-paging signals first, and keep SLO burn-rate alerts for paging.

### Common mistakes (red flags)
- Giving an agent broad write access on day one.
- Trusting output without evidence links.
- No evaluation on real past incidents.
- Ignoring data governance for logs sent to external models.

### 30-second answer
"I'd start with read-only assistance: summarise, correlate, and retrieve evidence. Write actions need approval, least privilege, audit, and kill switches. I evaluate on past incidents and judge success by MTTR and suggestion accuracy, and I watch for hallucination, prompt injection, and data leakage."

---

## G5. Reliability and Observability of AI/LLM Systems

### What it is
Applying SRE practices to services that **serve or depend on models**: inference endpoints, LLM-powered features, RAG pipelines, and the GPU infrastructure under them.

### Why it matters
Teams are shipping LLM features faster than they can operate them. LLM systems have unusual failure modes: slow and expensive requests, scarce GPUs, non-deterministic outputs, and **quality** as an SLI.

### Key ideas
- **SLIs for LLM services:**
  - **Time to first token (TTFT):** how soon streaming starts; drives perceived responsiveness.
  - **Inter-token latency / tokens per second:** streaming speed.
  - **End-to-end latency** (percentiles), **availability**, **error and rate-limit rate** (429s, timeouts).
  - **Quality:** correctness or groundedness scored by evals; refusal and safety-filter rates.
  - **Cost:** tokens and dollars per request or per user journey.
- **Why it behaves differently:**
  - Latency depends on **input and output length**, so averages mislead; track by token buckets.
  - **GPU memory (KV cache)** limits concurrency. Batching raises throughput but can raise latency. Overload shows as queueing.
  - **Cold start:** loading large models takes minutes; autoscaling is slow, so keep warm capacity.
  - **Provider limits:** requests-per-minute and tokens-per-minute quotas; shared-fate dependency on an external API.
  - **Non-determinism:** the same input gives different outputs; failures can be "silently wrong," not errors.
- **Reliability techniques:**
  - **Fallbacks:** secondary model or provider, smaller model, cached or templated answer, graceful "feature unavailable."
  - **Timeouts, streaming, and limited retries** (retries are costly; use budgets).
  - **Token-aware rate limiting and request prioritisation** (interactive over batch).
  - **Caching:** exact-match or semantic cache for repeated prompts.
  - **Autoscale on queue depth or concurrency,** not CPU.
  - **Safe rollout of models and prompts:** treat a model or prompt change like a deploy: shadow traffic, canary, eval gates, rollback. Version prompts.
  - **RAG dependencies:** vector database availability, index freshness, and retrieval quality are SLIs too.
- **Observability for LLM apps:** trace the whole chain (retrieval, model call, tool calls) with prompt, response metadata, token counts, latency, model and prompt version; sample and review outputs; run continuous evals on production samples; alert on quality drift, cost spikes, and refusal spikes. Redact sensitive data.
- **GPU infrastructure:** capacity planning for scarce, expensive hardware, utilization versus latency, node failure handling, and cost per token.

### Interview Q&A
- **Q: How is SLO design different for an LLM feature?** Add TTFT and tokens/sec, segment latency by input and output size, include a quality SLI measured by evals or user feedback, and track cost. Availability alone misses silently bad answers.
- **Q: Your LLM provider is rate-limiting you during a spike. What do you do?** Token-aware rate limiting and prioritisation, cache, shed low-priority work, fall back to a secondary model or provider, and queue batch work. Longer term: reserved capacity and multi-provider design.
- **Q: How do you roll out a new model or prompt safely?** Offline evals, shadow or canary on a small traffic share, compare quality, latency, and cost against the baseline, automatic rollback on regression.
- **Q: Autoscaling inference pods is slow. Why?** Large model load times and GPU scheduling delays. Keep warm replicas, scale on queue depth, and pre-scale for known peaks.

### Common mistakes (red flags)
- Only tracking uptime and latency, ignoring answer quality and cost.
- Treating a prompt or model change as "just config" with no rollout controls.
- Single provider, no fallback.
- Logging full prompts with sensitive data.

### 30-second answer
"I treat an LLM feature like any service, with extra SLIs: TTFT, tokens per second, quality from evals, and cost. I plan for GPU and provider limits, add fallbacks and token-aware rate limiting, roll models and prompts out like deploys, and trace the full retrieval-and-model chain."

---

## G6. Security and Business Observability

### What it is
Extending observability beyond system health to answer two more questions:
- **Security observability:** is something malicious or unauthorised happening?
- **Business observability:** is the business outcome healthy (orders, sign-ups, revenue)?

### Why it matters
A system can be "up" while customers cannot pay, or while an attacker moves through it. Surveys show roughly three-quarters of teams use SLO and security observability in some capacity, and business observability is still earlier in adoption.

### Key ideas — Security observability
- **Signals:** audit logs (cloud, Kubernetes API, application), authentication events, network flow logs, DNS logs, runtime security events (for example Falco), WAF and DDoS metrics, configuration changes.
- **Practices:** centralise and protect logs (tamper-resistant, restricted access), detection rules and alerts for suspicious behaviour (impossible travel, privilege escalation, unusual data egress), correlate with deploy and change events, link to incident response.
- **Overlap with reliability:** the same pipelines and tracing help investigate both outages and breaches; security incidents need their own response process, evidence handling, and access controls.
- **Pitfalls:** log volume cost, PII and secrets in logs, detection noise, siloed security and SRE tooling.

### Key ideas — Business observability
- **Business SLIs/KPIs:** orders per minute, successful checkouts, payment success rate, sign-up conversion, active sessions, revenue per minute.
- **Why it helps:** catches "silent failures" that technical metrics miss (a bad price calculation, a broken payment provider, a UI bug), and makes impact explicit when prioritising incidents.
- **How:** emit business events as metrics or traces with the same context (service, version, region), build dashboards beside technical ones, alert on **deviation from expected pattern** (seasonality-aware), and connect incident severity to business impact.
- **Pitfalls:** business metrics are noisy and delayed; low volume makes alerts flaky; ownership is unclear between engineering and product; avoid exposing sensitive customer data.

### Interview Q&A
- **Q: All dashboards are green but revenue dropped. What do you do?** Check business SLIs (checkout success, payment provider errors), recent deploys and config changes, segment by region, device, and payment method, trace a failing journey, and add a business-level alert so it is caught earlier next time.
- **Q: What logs matter for security investigations?** Cloud and Kubernetes audit logs, authentication and authorisation events, network and DNS logs, admin actions, and deployment and config changes, centrally stored with restricted access and sufficient retention.
- **Q: How do you avoid alert noise with business metrics?** Compare against seasonal baselines, require sustained deviation, use ratios rather than raw counts, and page only when the impact is significant.

### Common mistakes (red flags)
- Only infrastructure metrics. No view of user or business outcomes.
- Security logs scattered, unprotected, or short-lived.
- Sensitive data in telemetry.

### 30-second answer
"Reliability is about outcomes, so I add business SLIs such as checkout success to catch silent failures, and security signals such as audit and authentication logs, centralised and protected, so teams can detect misuse and investigate it with the same telemetry."

---

## G7. Availability Math

*(Basic nines table and serial/parallel formulas are in Core notes, topic 1. This topic adds the relationships and worked examples used in design interviews.)*

### What it is
Quantifying availability so design and SLO decisions rest on numbers.

### Key formulas
- **Availability from failure and repair:** `A = MTBF / (MTBF + MTTR)`. Improve it by failing less often **or** recovering faster. Cutting MTTR is usually cheaper than raising MTBF.
- **Serial dependencies (all must work):** `A = A1 × A2 × … × An`.
- **Redundant parallel components (any one suffices):** `A = 1 − (1 − a)^n`.
- **Combined path:** apply series and parallel rules to the request path, step by step.
- **Downtime from availability:** `downtime = (1 − A) × period`.
- **Error-budget view:** budget in minutes = `(1 − SLO) × window`.

### Worked examples
- **Serial chain:** load balancer 99.99%, app 99.95%, database 99.95%, cache 99.9% → `0.9999 × 0.9995 × 0.9995 × 0.999 ≈ 99.79%` (about 90 minutes per 30 days of expected downtime). The service cannot promise more than that unless the weakest links improve.
- **Redundancy:** two independent 99.9% replicas in parallel → `1 − 0.001² = 99.9999%` in theory.
  **Reality check:** failures are not independent. Shared deploys, shared config, the same bug, the same AZ, and the same dependency reduce the real number sharply. Redundancy protects against *independent* hardware failures, not correlated ones.
- **MTTR lever:** MTBF 30 days, MTTR 60 min → `A ≈ 99.86%`. MTTR 10 min → `≈ 99.98%`. Faster recovery moved more than a rare-failure improvement would cost.
- **Dependency budgeting:** if you want 99.9% and call five required services, each needs well above 99.9% (about 99.98% each), or you must make some optional and degrade gracefully.

### Interview Q&A
- **Q: Your service depends on five services at 99.9% each. What can you promise?** At best about 99.5% if all are hard dependencies. To promise more, make dependencies soft (fallbacks, caching, async), add redundancy, or improve them.
- **Q: Why is two-replica redundancy not "six nines"?** Failures are correlated (software bugs, bad deploys, shared infrastructure, operator error). The formula assumes independence, which is rarely true.
- **Q: Cheapest way to improve availability?** Often reduce MTTR (faster detection, automated rollback, failover), because most downtime comes from changes and slow recovery rather than hardware.
- **Q: Does availability by time equal availability by requests?** No. A short outage at peak can hurt more requests than a long one at night, so request-based SLIs are often a better measure.

### Common mistakes (red flags)
- Multiplying redundancy numbers while ignoring correlated failure.
- Ignoring hard dependencies when quoting an SLO.
- Quoting nines without stating the measurement window and the SLI.

### 30-second answer
"Hard dependencies multiply, so the chain is weaker than any one part. Redundancy helps only for independent failures. Availability is MTBF over MTBF plus MTTR, so faster recovery is often the cheapest improvement."

---

# PART B — NICHE

## N1. Chaos Engineering and Game Days

### What it is
**Chaos engineering** is disciplined experimentation: deliberately injecting failure into a system to verify it behaves as expected, finding weaknesses before real incidents do. **Game days** are planned team exercises that simulate failures to practise response.

### Why it matters
Designs and runbooks are assumptions until tested. Chaos turns "we believe it fails over" into evidence. It also builds responder confidence. It is a niche requirement because it needs mature observability and rollback first, so only some companies run it routinely.

### Key ideas
- **Experiment cycle:**
  1. Define **steady state** with SLIs (for example p99 latency and success rate).
  2. Form a **hypothesis** ("if one replica dies, success rate stays above 99.9%").
  3. Inject the **smallest realistic fault** with a limited **blast radius**.
  4. Observe against steady state; **abort** if guardrails are crossed.
  5. Learn, fix, and **automate** the experiment as a regression test.
- **Fault types:** instance or pod kill, AZ or region loss, latency and packet loss, dependency errors or timeouts, DNS failure, disk full, CPU or memory pressure, clock skew, certificate expiry, credential revocation.
- **Prerequisites (do not skip):** SLO dashboards and alerts that work, safe rollback, an on-call team that knows the experiment is happening, and a clear abort switch.
- **Progression:** staging → production off-peak with small blast radius → continuous automated experiments.
- **Tools:** Chaos Monkey (Netflix), Gremlin, LitmusChaos, Chaos Mesh, AWS Fault Injection Service, Toxiproxy (network faults).
- **Game days:** pick a scenario (for example "primary database failover"), assign roles (IC, observers), run it, and record what surprised you. Variants: Wheel of Misfortune (simulated on-call incident), disaster recovery tests.
- **Culture:** blameless, leadership-supported, scheduled and communicated; the goal is learning, not breaking things.

### Interview Q&A
- **Q: Design a chaos program for a company that has never done it.** Start with observability and rollback readiness, run tabletop and staging experiments, then small production experiments with strict abort rules, publish findings, fix them, and automate the repeatable ones. Gain sponsorship by tying results to reduced incidents.
- **Q: First experiment on a payment system?** Kill one replica or inject latency into a dependency in staging, checking idempotency, retries, and no duplicate charges. Prefer a failure already likely in production.
- **Q: How do you convince leadership to allow it in production?** Show the cost of unknown failure modes, begin with minimal blast radius and clear abort conditions, run during low traffic with the on-call team ready, and present findings that prevented real incidents.
- **Q: What did chaos testing reveal that unit or integration tests did not?** Good answers: missing timeouts, retry storms, broken failover, a hidden shared dependency, or alerts that did not fire.

### Common mistakes (red flags)
- Running chaos without monitoring or abort criteria.
- Random fault injection with no hypothesis.
- Large blast radius first.
- Findings not fixed, so the same experiment fails every quarter.

### 30-second answer
"Chaos engineering tests a hypothesis about steady state by injecting a small, controlled fault, with a limited blast radius and abort conditions, then fixes what it finds and automates the check. Game days rehearse the human response. It needs solid observability and rollback first."

---

## N2. Cell-Based Architecture, Shuffle Sharding, Static Stability

### What it is
Three related techniques to **limit blast radius** and keep serving during failures:
- **Cell-based architecture:** split the system into many independent, identical copies ("cells"), each serving a subset of customers.
- **Shuffle sharding:** give each customer a random small subset of workers so one customer's problem rarely affects another.
- **Static stability:** the system keeps working in its current state when a dependency (usually a control plane) fails, without needing to make changes.

### Why it matters
Large shared systems fail globally from one bad deploy, one bad customer, or one control-plane failure. These patterns turn "everyone is down" into "a small fraction is affected." Niche because it mostly matters at very large scale.

### Key ideas
- **Cell-based architecture:**
  - Each cell is a full stack (compute, data, queues) with **no shared state** across cells.
  - A thin **routing layer** maps a customer or key to a cell; it must be simple and highly reliable, since it is shared.
  - **Blast radius ≈ 1/N** of customers for a cell failure. Deploy to one cell at a time (a natural canary).
  - Cell size is a trade-off: small cells limit impact but cost more overhead and have less capacity to absorb bursts.
  - Challenges: cross-cell operations, rebalancing customers, routing layer reliability, and operational overhead.
- **Shuffle sharding:**
  - With N workers and each customer assigned k workers, the number of possible shards is `C(N, k)`. A bad customer hurts only workers in its shard, and another customer is fully affected only if they share the identical set.
  - Example: 8 workers, 2 per customer gives `C(8,2) = 28` combinations, so the chance two customers share the exact same pair is about 1/28 (≈3.6%). With 100 workers and 5 per customer there are tens of millions of combinations.
  - Clients should retry across their assigned workers so one bad worker does not break them.
  - Works for request routing, queues, and rate limiting.
- **Static stability:**
  - Separate the **control plane** (creates and changes resources, makes decisions) from the **data plane** (serves traffic). The data plane should keep running if the control plane is down.
  - Practices: pre-provision capacity rather than scaling on demand during an outage, cache configuration and credentials locally, avoid runtime calls to global services on the critical path, fail "static" (keep last known good).
  - Example: an AZ fails; you do not launch new instances in the other AZs (that needs a control plane that may also be degraded). Instead you already run enough spare capacity there.
- **Related ideas:** bulkheads, regional independence, and avoiding global config pushes.

### Interview Q&A
- **Q: What is a cell-based architecture and when would you use it?** Independent, identical stacks each serving a slice of customers behind a thin router, to bound blast radius and enable cell-by-cell rollout. Use it at large scale when global failure is unacceptable.
- **Q: Explain shuffle sharding with numbers.** Each customer maps to a random subset of k of N workers. A bad customer only impacts its k workers; two customers collide fully only with probability `1/C(N,k)`.
- **Q: What does static stability mean?** The data plane continues in its current state without needing control-plane actions. Example: pre-provisioned capacity across AZs so no scale-out is required during an AZ loss.
- **Q: What is the weakness of a cell design?** The router and any shared component become single points of failure, and operations such as moving customers between cells are complex.

### Common mistakes (red flags)
- Cells that secretly share a database, queue, or config service.
- A complex, stateful router.
- Relying on autoscaling and the control plane during the outage you are protecting against.
- Over-small cells that cannot absorb a hot customer.

### 30-second answer
"Cells split the system into independent copies so a failure hits only a fraction of customers. Shuffle sharding gives each customer a random subset of workers so collisions are rare. Static stability keeps the data plane serving without control-plane actions by pre-provisioning capacity."

---

## N3. Production Readiness Reviews and Reliability Maturity Models

### What it is
- **Production Readiness Review (PRR):** a structured check that a service is ready to launch or be supported by SRE: reliable, observable, operable, and safe to change.
- **Reliability maturity model:** a staged framework for assessing and improving an organisation's reliability practices over time (SLOs, incident response, observability, automation, culture).

### Why it matters
It moves reliability from heroics to a repeatable process and is how SRE scales across many teams. Niche because formal programs mainly exist in larger organisations.

### Key ideas — PRR
- **When:** before launch, before onboarding to SRE support, and periodically for existing services.
- **Typical checklist areas:**
  - **SLOs and monitoring:** defined SLIs and SLOs, dashboards, burn-rate alerts, runbooks.
  - **Architecture and failure modes:** SPOFs, dependency analysis, graceful degradation, timeouts and retries, data durability, backups and tested restore.
  - **Capacity and performance:** load tests, headroom, scaling behaviour, quotas.
  - **Change management:** canary or progressive rollout, rollback, feature flags, config safety.
  - **Operations:** on-call rotation, escalation, incident process, ownership documented.
  - **Security and compliance:** access control, secrets, patching, audit logging.
  - **Disaster recovery:** RTO/RPO defined and tested.
- **Output:** a list of gaps with owners and deadlines, and a clear go / go-with-conditions / not-ready decision.
- **Good practice:** use a checklist plus a conversation; keep it lightweight and risk-based (a tier-0 payment service gets a deeper review than an internal tool); make it a partnership, not a gate that teams dread.
- **Engagement model (Google-style):** SRE support is earned. A service must meet reliability standards to be onboarded and can be handed back to developers if reliability or toil is unmanageable.

### Key ideas — Maturity models and reliability programs
- **Typical stages:** Reactive (heroics, no SLOs) → Proactive (SLOs, postmortems, on-call basics) → Managed (error budgets drive decisions, automation, standard tooling) → Optimised (chaos testing, continuous improvement, reliability integrated into planning).
- **Dimensions to score:** SLOs and error budgets, incident management and learning, observability, change safety, capacity, automation and toil, on-call health, culture and ownership.
- **Org-level reliability program components:**
  - Regular **service reviews:** weekly operational review, monthly SLO review, postmortem review across teams.
  - **Reliability roadmap** and engineering time allocated to it.
  - **Reporting:** a small set of metrics for leadership (SLO attainment, incident count and severity, MTTR, repeat incidents, toil percentage, on-call load).
  - **Standards and templates:** SLO templates, postmortem template, launch checklist, shared libraries.
  - **Service tiering:** critical services get stricter requirements.
- **Use maturity models as a guide, not a scorecard to game.** The goal is outcomes (fewer, shorter incidents), not a higher level number.

### Interview Q&A
- **Q: What do you check in a production readiness review?** SLOs and alerting, failure modes and dependencies, capacity and load tests, safe deployment and rollback, on-call and runbooks, backups and DR, and security. Output: gaps with owners, and a launch recommendation.
- **Q: A team wants to launch but fails the PRR on a major gap. What do you do?** Quantify the risk, propose mitigations (limited rollout, feature flag, reduced scope, a conditional go with a deadline), and escalate to the business owner with a documented decision if they accept the risk.
- **Q: How do you measure the success of an SRE team or program?** SLO attainment, MTTR and repeat incident rate, share of incidents detected by monitoring, toil percentage, on-call load, action-item completion, and developer satisfaction, not uptime alone.
- **Q: How would you build reliability practices across 30 teams?** Tier services, publish standards and templates, start with the most critical services, embed or consult with teams, run recurring reviews, and show measurable wins to build buy-in.

### Common mistakes (red flags)
- PRR as a bureaucratic gate with no follow-through.
- Same heavy checklist for every service.
- Maturity score used as the goal.
- No ownership of action items after the review.

### 30-second answer
"A PRR is a risk-based launch checklist covering SLOs, monitoring, failure modes, capacity, safe rollout, on-call, and DR, producing owned action items and a go or not-ready decision. Maturity models and recurring reviews scale this across the organisation, measured by outcomes such as incident trends and toil."

---

## One-Page Recap (Growing and Niche)

| Topic | Remember this |
|---|---|
| G1 OpenTelemetry | Vendor-neutral SDKs + OTLP + Collector (receivers → processors → exporters). Semantic conventions and `service.name` are essential. Head vs tail sampling |
| G2 Observability cost | Attribute cost, then cut cardinality, log volume, trace sampling, retention. Quotas stop regrowth. Never cut SLO-critical signals |
| G3 HA / multi-region / DR | Data replication and split brain are the hard parts. Hidden shared fate defeats multi-region. Untested DR is a guess; measure real RTO/RPO |
| G4 AIOps | Read-only first, human approval for writes, least privilege, audit, evaluate on past incidents. Risks: hallucination, prompt injection, data leakage |
| G5 AI/LLM reliability | SLIs: TTFT, tokens/sec, quality, cost. Plan for GPU and provider limits; fallbacks; roll models and prompts out like deploys |
| G6 Security + business observability | Business SLIs catch silent failures; audit and authentication logs centralised and protected |
| G7 Availability math | Serial multiplies; parallel helps only for independent failures; A = MTBF/(MTBF+MTTR); MTTR is the cheapest lever |
| N1 Chaos engineering | Steady state → hypothesis → small fault → observe/abort → fix and automate. Needs observability and rollback first |
| N2 Cells / shuffle sharding / static stability | Cells ≈ 1/N blast radius; shuffle sharding collision chance 1/C(N,k); data plane runs without control plane |
| N3 PRR / maturity | Risk-based launch checklist with owned gaps; maturity models guide, outcomes matter; measure incidents, MTTR, toil |

### Numbers worth memorising
- OTLP ports: gRPC 4317, HTTP 4318.
- Shuffle sharding: `C(8,2) = 28`, so about 1 in 28 customers share an identical pair.
- `A = MTBF / (MTBF + MTTR)`. Parallel redundancy: `1 − (1 − a)^n` (independent failures only).
- Chain of 99.99%, 99.95%, 99.95%, 99.9% ≈ 99.79%.
