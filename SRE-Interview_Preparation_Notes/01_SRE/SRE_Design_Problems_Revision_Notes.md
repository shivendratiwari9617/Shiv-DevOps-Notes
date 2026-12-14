# SRE — Design Problems: Revision Notes (Short Form, Technical)

**Scope:** Section 1 (SRE) → **Design problems to practise**, 4 problems.
**Format per problem:** **90-second answer** = *What it means* (the problem in plain words) → *How it works* (requirements, numbers, architecture, failure modes, operations, trade-offs), then **Interview Q&A**.
Answer order follows `SRE_Actions_Revision_Notes.md` A6: clarify and SLOs → estimate → design → reliability deep dive → operations → trade-offs. All numbers are *illustrative assumptions*; state yours in the interview.

| # | Problem |
|---|---|
| D1 | Monitoring and alerting platform ("who monitors the monitor") |
| D2 | Rate limiter |
| D3 | Multi-region highly available service |
| D4 | Feature flag service |

---

## D1. Monitoring and Alerting Platform ("Who Monitors the Monitor")

### 90-second answer
**What it means**
- Design the system that collects metrics from many hosts and services, stores and queries them, evaluates alert rules, and notifies on-call. The twist: **the platform must keep alerting even when the systems it watches, or parts of itself, fail.**

**How it works**
- **Requirements and SLOs:** ingest millions of series; dashboards respond in seconds; **alert path SLO** (for example a firing rule reaches a human within 1–2 minutes, 99.99% available); multi-team with quotas.
- **Estimate (illustrative):** 100k hosts × 100 series = 10M active series; 15 s scrape interval → ≈ 670k samples/s; at ≈ 1.5 bytes per compressed sample ≈ 86 GB/day, ≈ 2.6 TB per 30 days before 3× replication.
- **Architecture:** collectors or agents (Prometheus, OTel Collector) → ingest layer (distributors, optionally a Kafka buffer) → sharded, replicated TSDB (Mimir, Thanos, VictoriaMetrics; replication factor 3) → object storage for long-term data → query frontend with caching. A separate **ruler** evaluates alert rules (replicated) → **Alertmanager cluster** (gossip HA, grouping, dedupe, inhibition, routing) → notification providers (PagerDuty, Slack, SMS/phone).
- **Isolate the alert path from the query path:** heavy dashboards must not slow rule evaluation. Give rule evaluation its own capacity and read from recent data.
- **Protect ingest:** per-tenant limits on series and samples, cardinality caps, backpressure and load shedding that favour critical metrics.
- **Who monitors the monitor:**
  - **Dead-man's switch:** an always-firing alert sent to an *external* service that pages when it stops.
  - A small **meta-monitoring stack in a different failure domain** (another region or provider) watching ingest, rule-evaluation lag, and notification success.
  - **Out-of-band paging:** a second notification provider and channel type (phone or SMS, not only chat).
  - **External synthetic probes** of user journeys, independent of internal telemetry.
- **Operations:** alert rules as code, reviewed, validated, and rolled out in stages; per-service SLO templates; ownership and runbook required.
- **Trade-offs:** pull vs push; self-hosted (cost control, operational load) vs SaaS (speed, lock-in, per-series cost); regional ingestion with a global query view; place the platform so a failure of production does not take monitoring with it.

### Interview Q&A
- **Q: How do you know the alerting system itself is working?** A dead-man's switch to an external receiver, meta-monitoring of rule-evaluation lag and notification errors from another failure domain, and regular end-to-end test pages.
- **Q: The platform is overloaded by a cardinality explosion. What do you do?** Per-tenant series limits and quotas, drop or relabel offending labels, shed non-critical ingest first, protect rule evaluation, and notify the owning team.
- **Q: Push or pull for metrics collection?** Pull gives discovery, up/down detection, and simple targets; push suits short-lived jobs, firewalled networks, or edge devices. Many platforms mix both via a gateway or OTel Collector.

---

## D2. Rate Limiter

### 90-second answer
**What it means**
- Design a service that restricts how many requests a client (user, API key, IP) can make in a time period, returning `429 Too Many Requests` with `Retry-After` when exceeded. Purpose: protect capacity, ensure fairness, and block abuse.

**How it works**
- **Requirements:** limit per key and per rule; low overhead (about 1–2 ms or less); accurate enough; highly available; configurable; observable. Decide the scope: per user, per tenant, per endpoint, or global.
- **Algorithms:**
  - **Token bucket:** state is `tokens` and `last_refill`. On request: `tokens = min(capacity, tokens + (now − last_refill) × rate)`; allow if `tokens ≥ 1`, then decrement. Allows bursts up to capacity.
  - **Leaky bucket:** smooths output at a constant rate.
  - **Fixed window counter:** simple, but allows up to 2× burst at window edges.
  - **Sliding window log:** exact, memory heavy. **Sliding window counter:** weighted blend of two windows, good accuracy with little memory.
- **Estimate (illustrative):** 100k QPS peak, 10M active keys × about 50–100 bytes ≈ 0.5–1 GB. A single Redis node handles roughly 100k ops/s, so **shard by key** with consistent hashing.
- **Architecture:** a gateway or edge check calls a central store (for example Redis) using **atomic operations or a Lua script** (read-modify-write in one step) so concurrent requests cannot race. For lower latency use **local in-process buckets with periodic sync** to the central store, accepting approximate limits.
- **Failure modes:**
  - **Store unavailable → fail-open** to a coarse **local** limit so the service stays up (fail-closed only for abuse-critical endpoints).
  - **Hot keys:** shard or split the counter, or apply per-node local limits.
  - **Clock skew:** use the store's time or monotonic logic.
  - **Retry storms from rejected clients:** return `Retry-After` and advise backoff with jitter.
- **Multi-region:** per-region limits (simple, but the global total can exceed the limit) or a global quota split across regions with asynchronous rebalancing.
- **Operations:** limit rules as code with staged rollout; headers (`X-RateLimit-Remaining`); metrics for allowed, rejected, and limiter latency; alerts on store health.
- **Trade-offs:** accuracy vs latency vs cost; centralised (accurate) vs local (fast, approximate).

### Interview Q&A
- **Q: Token bucket vs sliding window?** Token bucket permits controlled bursts and is cheap; sliding window counter enforces a smoother limit per period with slightly more state. Pick by whether bursts are acceptable.
- **Q: The Redis store goes down. What happens?** Fail-open to a local coarse limit, alert on the limiter, and fail-closed only for endpoints where abuse is the larger risk.
- **Q: How do you rate limit across many gateway nodes accurately?** Atomic central counters with sharding, or local token buckets with periodic synchronisation (approximate); choose by the accuracy required and latency budget.

---

## D3. Multi-Region Highly Available Service

### 90-second answer
**What it means**
- Design a service that keeps working, within its SLO, when a whole region fails, and that can be proven to do so. Typical illustrative targets: **99.99% availability, RTO ≤ 5 minutes, RPO ≤ 30 seconds.**

**How it works**
- **Architecture:**
  - **Global traffic management:** anycast or a global load balancer with real health checks and latency or geo routing (DNS-only failover is slower because of resolver caching).
  - **Regional stacks:** each region has a multi-AZ stateless tier behind a load balancer, a regional cache, and queues.
  - **Data layer:** choose by consistency need. (a) Primary region with async cross-region replicas: simple, RPO > 0. (b) Active-active **partitioned by tenant or home region**: low latency, no cross-region write conflicts. (c) Globally consistent database: no data loss, higher write latency.
- **Capacity:** the survivors must absorb the failed region. With *n* regions and a post-failure utilization target *u*, normal utilization must stay below `u × (n − 1) / n` (for example 3 regions, 80% target → about 53%). Pre-provision capacity and raise quotas in every region (static stability).
- **Failover:** automated health-based steering plus a rehearsed region-evacuation runbook; **fence** the failed primary to avoid split brain (quorum or fencing tokens); plan **failback** and data re-sync direction.
- **Hidden shared fate:** a global IAM, DNS, config, secrets, or CI/CD dependency defeats multi-region; keep the data plane working without the control plane and stage config changes region by region.
- **Failure modes:** async lag at failover (data loss up to RPO), partial regional degradation (gray failure) not caught by simple health checks, thundering herd on the surviving region, cache cold start, dependency not deployed in the other region.
- **Observability:** per-region SLIs and SLOs, external synthetic probes, replication-lag alerts.
- **Testing:** regular failover drills and game days; measure real RTO and RPO; track findings to closure.
- **Trade-offs:** cost (extra capacity), complexity (data consistency), and whether the extra nine is worth it; multi-AZ may be enough for the SLO.

### Interview Q&A
- **Q: Design to survive a full-region failure. What don't you protect?** Multi-region stateless tier, replicated data with a defined RPO, global steering, warm capacity, rehearsed failover. Exclusions: simultaneous multi-region failure or a global control-plane outage, accepted explicitly by cost versus risk.
- **Q: Active-active vs active-passive?** Active-active gives faster failover and better capacity use but needs a conflict and consistency strategy and costs more; active-passive is simpler but failover must be rehearsed and standby capacity must be real.
- **Q: How do you validate it?** Scheduled region-evacuation drills with measured RTO and RPO, backup restore tests, and fixes tracked to completion.

---

## D4. Feature Flag Service

### 90-second answer
**What it means**
- Design a service that lets teams turn features on or off, or roll them out gradually, at runtime without deploying code. The reliability goal: **flag reads must be effectively always available (for example 99.999%, ≈ 26 s of downtime per 30 days)** because every request in every service depends on them.

**How it works**
- **Requirements:** very low evaluation latency (sub-millisecond), high read availability, updates propagating in seconds (eventual consistency is fine), targeting rules (percentages, user attributes), audit log, access control, safe rollout and instant kill switch.
- **Key idea: separate the control plane from the data plane.**
  - **Control plane:** UI and API, rule storage, validation, RBAC, audit. Can be less available.
  - **Data plane:** SDKs in each application evaluate flags **locally from an in-memory ruleset**, with no network call per evaluation.
- **Distribution:** SDK fetches a **versioned snapshot** (ETag) from edge-cached endpoints or a relay proxy by polling (for example every 30 s) or streaming (SSE); persists to local disk; on failure it **serves the last known good ruleset**, and falls back to **default values compiled into the code** (fail-static).
- **Estimate (illustrative):** ruleset of a few MB; 10k instances polling every 30 s ≈ 330 requests/s, trivial for a CDN or relay tier; evaluations (billions per day) never leave the process.
- **Why 99.999% is reachable:** reads do not depend on the control plane or a database at request time; the CDN or relay is multi-region; SDKs tolerate total backend loss.
- **Failure modes and the flag service as a change vector:** a bad flag change can cause a global outage faster than a deploy. Mitigate with schema validation, staged rollout by environment and region, approval for production, instant rollback to the previous version, and an emergency kill switch. Other risks: stale flags (alert on SDK ruleset age), SDK bugs (wrap evaluation in try/catch and return defaults), and **flag debt** (clean up old flags).
- **Server-side vs client-side evaluation:** evaluating on the server keeps targeting rules private; client SDKs expose rules, so use per-user pre-evaluated flags there.
- **Observability:** evaluation counts, ruleset version per instance, propagation latency, flag-change audit linked to incidents.
- **Trade-offs:** push (fast, connection cost) vs poll (simple, slower); strong consistency is not needed and would reduce availability.

### Interview Q&A
- **Q: How do you get 99.999% read availability?** Evaluate locally in the SDK, distribute snapshots through a multi-region CDN or relay, cache to disk, and fall back to last known good then compiled defaults, so the control plane can be down without affecting reads.
- **Q: A bad flag change breaks production. How do you prevent and handle it?** Validation, staged rollout, approvals, per-environment rollout, instant rollback to the previous version, a kill switch, and alerting on error-rate change after a flag edit.
- **Q: Consistency of flag changes across instances?** Eventual consistency within seconds is acceptable; use versioned snapshots and expose ruleset version to detect stale instances; for strict atomic changes, gate on a single flag and avoid cross-flag assumptions.

---

## One-Page Recap

| Problem | Remember this |
|---|---|
| D1 Monitoring and alerting | Separate ingest, query, rule evaluation, notification; per-tenant limits; dead-man's switch + meta-monitoring in another failure domain + out-of-band paging |
| D2 Rate limiter | Token bucket `tokens = min(cap, tokens + Δt·rate)`; atomic central counters or local buckets with sync; fail-open to a local limit; `Retry-After` with jitter |
| D3 Multi-region HA | Global steering, regional multi-AZ stacks, data is the hard part, capacity `u(n−1)/n`, fence and plan failback, no hidden shared fate, drill failover |
| D4 Feature flags | Control plane vs data plane; local in-memory evaluation; versioned snapshots; last known good, then defaults; the flag service itself is a change risk |
