# SRE — Terms: Revision Notes (Short Form, Technical)

**Scope:** Section 1 (SRE) → **Terms**, 7 groups.
**Format per group:** **90-second answer** = *What it means* (plain definition) → *How it works* (mechanism, formulas, examples), then **Interview Q&A**.

| # | Terms |
|---|---|
| 1 | Golden signals, RED, USE |
| 2 | MTTD, MTTA, MTTR |
| 3 | Error budget policy, SLO window, CUJ, multi-window multi-burn-rate |
| 4 | Percentiles, tail latency, saturation, headroom |
| 5 | Cascading failure, retry storm, thundering herd, metastable failure |
| 6 | Blast radius, fail-open / fail-closed, SPOF, control plane vs data plane |
| 7 | Severity levels, Incident Commander, runbook, escalation policy |

---

## 1. Golden Signals, RED, USE

### 90-second answer

**What it means**
- **Golden signals:** the four things to measure for any service: **latency, traffic, errors, saturation**.
- **RED:** a shorter version for request-driven services: **Rate, Errors, Duration**.
- **USE:** a checklist for *resources* (CPU, memory, disk, network): **Utilization, Saturation, Errors**.
- In one line: **RED = what the user experiences; USE = what the machine is doing.**

**How it works**
- **Latency:** time to serve a request. Track successful and failed requests **separately**; an instant 500 error is fast and drags the average down.
- **Traffic:** demand, for example requests/s.
- **Errors:** explicit (5xx), implicit (HTTP 200 with wrong content), and policy errors (slower than the SLO counts as failed).
- **Saturation:** how full the most constrained resource is. It is often the *leading* indicator, because queues build before users see failures.
- **RED in Prometheus:**
  - Rate: `sum(rate(http_requests_total[5m]))`
  - Errors: `sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`
  - Duration: `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))`
- **USE per resource:** Utilization = % of time busy or capacity used; Saturation = queued work (CPU run-queue longer than core count, swap activity, disk queue length); Errors = NIC drops, disk I/O errors, ECC errors.
- Golden signals ≈ RED + saturation.

### Interview Q&A
- **Q: RED vs USE?** RED measures what the caller experiences; USE finds the constrained resource behind it. Detect with RED, diagnose with USE.
- **Q: How do you measure saturation?** By queueing, not utilization: run-queue vs cores (`vmstat r`), disk `avgqu-sz`/await, thread or connection pool wait time, memory pressure (PSI), queue depth. A resource at 60% utilization can already be saturated if work arrives in bursts.
- **Q: What would you page on?** User-facing symptoms: error ratio and latency via SLO burn rate. Saturation is a ticket or early warning unless it predicts imminent user impact (disk full within hours).

---

## 2. MTTD, MTTA, MTTR

### 90-second answer

**What it means**
- **MTTD (Mean Time To Detect):** how long, on average, a failure exists before you notice it.
- **MTTA (Mean Time To Acknowledge):** how long, on average, from an alert firing to a human acknowledging it.
- **MTTR:** how long, on average, it takes to get back to normal. The "R" is ambiguous: **repair, recovery/restore, respond, or resolve**. Always state which one you mean (most SREs mean time to restore service).
- **MTBF (Mean Time Between Failures):** average time between incidents.

**How it works**
- **MTTD** = mean of `(detection time − failure start)`. Failure start is usually estimated afterwards from SLI data, so it is approximate.
- **MTTA** = mean of `(ack time − alert fired)`. It measures paging and on-call responsiveness.
- Also track **MTTM (time to mitigate)**, since mitigation comes before the full fix.
- **Availability link:** `A = MTBF / (MTBF + MTTR)`. MTBF 720 h and MTTR 1 h gives `720/721 ≈ 99.86%`; MTTR 10 min gives ≈ 99.98%.
- **Caveat:** incident durations are heavy-tailed (a few long incidents dominate), so the mean is unstable and samples are small. Google's study of SRE incident metrics found MTTR unreliable for judging improvements. Use **percentiles (p50/p90)**, split by severity, and read alongside incident count, repeat rate, and customer impact.

### Interview Q&A
- **Q: Which lever improves availability most cheaply?** MTTR and MTTD (better alerting, automated rollback, runbooks). Cutting MTTR from 60 to 10 minutes moves availability more than a modest MTBF gain costs.
- **Q: Why is MTTR a flawed KPI?** Skewed distribution, inconsistent definitions, small samples, and gaming risk (closing incidents early). Use percentiles plus impact-based metrics.
- **Q: How do you reduce MTTD?** SLO burn-rate alerts, synthetic probes on critical journeys, good instrumentation. Track the share of incidents **detected by customers vs monitoring**.

---

## 3. Error Budget Policy, SLO Window, CUJ, Multi-Window Multi-Burn-Rate

### 90-second answer

**What it means**
- **SLO window:** the time period the SLO is measured over, usually a rolling 28 or 30 days.
- **Error budget:** the amount of unreliability you are allowed: `1 − SLO`.
- **Error budget policy:** a written, pre-agreed rule for what happens when the budget runs out (for example freeze risky releases and fix reliability).
- **CUJ (Critical User Journey):** an end-to-end task a user performs to reach a goal (login, search, checkout).
- **Burn rate:** how fast you are spending the budget compared with the allowed pace.
- **Multi-window multi-burn-rate alert:** an alert on burn rate that checks a long window and a short window together.

**How it works**
- **Window:** rolling windows avoid the reset-at-month-end effect that encourages risk-taking.
- **Budget example:** a 99.9% SLO over 30 days allows 0.1% bad requests, or ≈ 43.2 minutes of full downtime.
- **Policy:** signed off by product and engineering in advance so it is enforced, not debated. It contains the trigger, the actions (release freeze, reliability sprint, extra review), an exceptions process, and owners.
- **CUJ:** SLOs are set per journey, because every component can be healthy while the journey fails.
- **Burn rate** = `observed error rate / (1 − SLO)`. Burn rate 1 uses the budget exactly over the window. **Time to exhaustion = window / burn rate** (14.4× on a 30-day window ≈ 50 hours).
- **Why two windows:** the long window proves the problem is real and significant; the short window proves it is still happening, so the alert resets quickly after recovery.
- **Standard values (30-day SLO):** **14.4× (1 h and 5 min) ≈ 2% of budget → page**; **6× (6 h and 30 min) ≈ 5% → page**; **1× (3 d and 6 h) ≈ 10% → ticket**.
- Rule for a 99.9% SLO: `error_ratio_1h > 14.4 * 0.001 AND error_ratio_5m > 14.4 * 0.001`.

### Interview Q&A
- **Q: What belongs in an error budget policy?** Trigger (budget exhausted or burn threshold), actions (freeze, reliability work, review), exceptions process with named approvers, owners, and review cadence.
- **Q: Why two windows in one alert?** The long window filters blips and measures significance; the short window clears the alert quickly after recovery, cutting noise and stale pages.
- **Q: Why SLOs per CUJ rather than per component?** Users experience journeys. Component SLOs miss cross-service failures and encourage optimising the wrong thing.

---

## 4. Percentiles, Tail Latency, Saturation, Headroom

### 90-second answer

**What it means**
- **Percentile (pXX):** the value below which XX% of requests fall. p99 is the threshold that the slowest 1% exceed.
- **Tail latency:** the slow end of the latency distribution (p99, p99.9), which averages hide.
- **Saturation:** how close a resource is to its limit, so work starts to queue.
- **Headroom:** spare capacity you deliberately keep for spikes, failures, and deployments.

**How it works**
- **Computing percentiles:** Prometheus estimates them from **histogram buckets** by linear interpolation inside a bucket, so accuracy depends on bucket boundaries; place buckets around the SLO threshold. **Percentiles cannot be averaged:** merge the histograms (`sum by (le)`), then compute the quantile.
- **Tail amplification:** if a request calls *n* backends in parallel and each is slow with probability *p*, then `P(at least one slow) = 1 − (1 − p)^n`. For p = 1% and n = 100 that is **≈ 63%**. This is why tails matter more at scale ("The Tail at Scale").
- **Saturation and queueing:** for a simple queue (M/M/1), response time `R = S / (1 − ρ)`, where S = service time and ρ = utilization. At ρ = 0.5, R = 2S; at 0.9, 10S; at 0.95, 20S. Latency does not rise linearly; it explodes near full utilization.
- **Headroom for N+1:** with *n* nodes and a post-failure utilization target *u*, normal utilization must stay below `u × (n − 1) / n`. Example: 4 nodes with a 70% post-failure target means ≤ **52.5%** normally.

### Interview Q&A
- **Q: p99 is high but average is fine. How do you debug?** Slice by endpoint, region, version, and customer; use traces for the slow hop; check GC pauses, lock contention, CPU throttling (cgroup CFS quota), connection-pool waits, retries, cold caches, and noisy neighbours; use a flame graph.
- **Q: Why can't you average p99 across instances?** Percentiles are not additive. Averaging p99s gives no valid percentile of the combined traffic; merge the raw histograms instead.
- **Q: How much headroom?** Enough to lose a failure domain (N+1 or a full AZ) while staying under the latency target, plus expected spike and scale-up lag. Derive it from load tests, not a guess.

---

## 5. Cascading Failure, Retry Storm, Thundering Herd, Metastable Failure

### 90-second answer

**What it means**
- **Cascading failure:** one component's failure overloads others, which then fail too, and the failure spreads.
- **Retry storm:** failing requests are retried so much that the retries themselves overload the system.
- **Thundering herd (cache stampede):** many clients hit the same backend at the same moment, for example when a cache entry expires.
- **Metastable failure:** the system stays broken even after the original trigger is gone, because a feedback loop keeps the overload alive.

**How it works**
- **Cascading:** load redistribution. With *n* nodes sharing load, losing one raises per-node load by `n/(n−1)`. Three nodes at 70% become two at **105%**, so they fail next. Resource exhaustion (threads, connections, memory) also spreads upstream when a dependency slows down.
- **Retry amplification:** if each layer makes *r* retries across *d* layers, worst-case attempts are `(1 + r)^d`. With r = 2 and d = 3 that is **27× load** on the bottom dependency exactly when it is weakest. Retries without jitter arrive in synchronised waves.
- **Thundering herd:** triggered by a hot key expiring, a restart, or a cron firing. Fixes: **single-flight / request coalescing**, **jittered TTLs**, stale-while-revalidate, probabilistic early refresh.
- **Metastable failure** (Bronson et al., HotOS 2021): a *trigger* (brief outage, spike) pushes a *vulnerable* system (high utilization, dependent on a warm cache) into a bad state kept alive by a **sustaining loop** (retries, cold cache, queue backlog). Recovery requires **reducing load below recovery capacity** (shed load, disable retries, drain queues, ramp traffic gradually). Removing the trigger is not enough.
- **Core defences:** timeouts, retries with exponential backoff + jitter and a **retry budget**, circuit breakers, load shedding, backpressure, deadline propagation.

### Interview Q&A
- **Q: How can retries cause an outage?** They multiply load on a degraded dependency, across layers, and synchronise into spikes. Use budgets (for example ≤10% extra requests), jitter, deadlines, retry only idempotent and retryable errors, and retry at one layer.
- **Q: How do you recover from a metastable failure?** Cut the sustaining load: shed or block traffic, turn off retries, drain or purge queues, then restore traffic in steps while caches warm. Long term: remove the amplifier and keep utilization away from the vulnerable zone.
- **Q: Cache stampede mitigations?** Request coalescing, jittered TTLs (±10–20%), serve stale while revalidating, early probabilistic refresh, and a lock or lease on regeneration.

---

## 6. Blast Radius, Fail-Open / Fail-Closed, SPOF, Control Plane vs Data Plane

### 90-second answer

**What it means**
- **Blast radius:** how much a failure or bad change can damage: the share of users, traffic, or infrastructure affected.
- **Fail-open / fail-closed:** what a component does when its check cannot answer. Fail-open **allows** traffic; fail-closed **blocks** it.
- **SPOF (single point of failure):** one component whose failure stops the whole system.
- **Control plane vs data plane:** the control plane **decides and changes** things (provisioning, scaling, config); the data plane **carries user traffic**.

**How it works**
- **Reducing blast radius:** **cells** (≈ 1/N of customers per cell), **canary and staged rollouts**, **per-tenant quotas and bulkheads**, **feature flags**.
- **Choosing fail mode:** compare the cost of being unavailable with the cost of unsafe access. Fail-open fits a feature-flag service or a rate limiter (availability matters). Fail-closed fits authorization and fraud checks (safety matters).
- **Hidden SPOFs:** obvious ones get redundancy; the dangerous ones are shared and hidden: DNS, identity/IAM, config store, certificate expiry, a single NAT gateway or AZ, a shared CI/CD pipeline.
- **Planes in practice:** Kubernetes API server, etcd, and scheduler (control) vs running pods and kube-proxy (data); AWS `RunInstances` (control) vs a running instance (data). Control planes are more complex and fail more often, so the data plane should **keep serving the last known good state** if the control plane is down (static stability).

### Interview Q&A
- **Q: Fail-open or fail-closed for a rate limiter? For auth?** Rate limiter: fail-open (its outage should not take the service down; add a coarse local fallback limit). Auth: fail-closed (granting access on failure is a security incident).
- **Q: How do you find hidden SPOFs?** Dependency mapping, design reviews asking "if this is down, what breaks?" for DNS, IAM, config, secrets, certificates, and pipelines, plus failure-injection tests and game days.
- **Q: Why separate control plane from data plane?** Different change and failure rates. If control-plane failure also stopped the data plane, every control-plane incident would be a customer outage.

---

## 7. Severity Levels, Incident Commander, Runbook, Escalation Policy

### 90-second answer

**What it means**
- **Severity level:** a rating of how serious an incident is, for example SEV1 (worst) to SEV4 (minor).
- **Incident Commander (IC):** the one person in charge of coordinating the response.
- **Runbook:** a written step-by-step guide for handling a known alert or task.
- **Escalation policy:** the rules for who is paged, in what order, and when to move to the next person.

**How it works**
- **Severity** is defined by **user and business impact**, not technical cause. Typical anchors: SEV1 = critical user journey down for a large share of users, data loss, or a security breach; SEV2 = major degradation or a key feature down; SEV3 = limited impact with a workaround; SEV4 = minor or cosmetic. Severity drives **who is paged, how often updates go out (for example every 15–30 minutes for SEV1), and who is informed**. It can be raised or lowered as facts change.
- **IC:** declares severity, assigns roles (ops lead, communications lead, scribe), makes and logs decisions, sets the update cadence, and hands over cleanly after long incidents. The IC **does not do hands-on debugging**, so the overall picture is never lost.
- **Runbook structure:** trigger and impact, diagnostic queries, mitigation steps, rollback, verification, escalation path, owner, last-reviewed date. Linked from the alert; increasingly **executable automation** (runbook as code).
- **Escalation:** for example primary on-call → secondary after 5–15 minutes without acknowledgement → manager or specialist team, with schedule layers and overrides, so an alert is never dropped.

### Interview Q&A
- **Q: How do you assign severity?** By customer impact (share of users, journey affected, duration), data or security risk, and revenue or compliance exposure. Use a pre-agreed rubric and allow re-rating.
- **Q: Why should the IC not debug?** The IC needs capacity for coordination, decisions, and communication. If the IC dives into code, nobody owns the incident as a whole.
- **Q: What makes a runbook good?** Tied to an alert, concise, tested in practice, clear decision points and rollback, a named owner, and automated where possible. A runbook nobody has exercised is likely wrong.

---

## One-Page Recap

| Term group | Remember this |
|---|---|
| Golden signals / RED / USE | Latency, traffic, errors, saturation. RED = service view, USE = resource view. Measure saturation by queueing |
| MTTD / MTTA / MTTR | State your MTTR definition. `A = MTBF/(MTBF+MTTR)`. Skewed data: use percentiles |
| Policy / window / CUJ / burn rate | Burn = error rate / (1−SLO); exhaustion time = window / burn. 14.4× 1h/5m, 6× 6h/30m page; 1× 3d/6h ticket |
| Percentiles / tail / saturation / headroom | Merge histograms, never average percentiles. `1−(1−p)^n` fan-out tail. `R = S/(1−ρ)`. N+1 headroom `u(n−1)/n` |
| Cascading / retry storm / herd / metastable | Load shifts `n/(n−1)`; retries `(1+r)^d`; coalesce + jitter; metastable needs load reduction, not just trigger removal |
| Blast radius / fail-open / SPOF / planes | Cells, canaries, quotas; fail mode by risk; hidden shared SPOFs; data plane keeps serving without control plane |
| Severity / IC / runbook / escalation | Impact-based severity with update cadence; IC coordinates; runbook as code; timed escalation chain |
