# Senior SRE – Real-Time Production Incident (Interview Guide)

> Stack: Kubernetes (EKS/AKS/GKE), Terraform, Jenkins, Prometheus, Grafana, Dynatrace, PostgreSQL (RDS / Azure Flexible Server / Cloud SQL), multi-cloud (AWS primary, GCP analytics + DR, Azure enterprise/AD integrations).
>
> How to use this doc: Part 1 is the story you tell (5–7 minutes). Parts 2–9 are the depth to answer follow-ups. Part 10 is the cross-question bank. Replace names/numbers with your own where needed, but keep the **logic** — it is what interviewers test.

---

## ISSUE WE ARE SOLVING (read this first)

### Issue Title
**SEV-1: Checkout API latency spike (p99 320 ms → 8 s) and ~12 % 5xx errors right after a release, during a peak sale.**

### Problem Statement (one line)
Customers could not complete orders because the checkout service became extremely slow and failed, 10 minutes after a Jenkins deployment.

### What was broken (symptoms)
- p99 latency 320 ms → 8+ s; 5xx error rate ~12 %.
- Pods were *Running* (no crash) but slow – a "gray failure".
- Only the new version (v2.14.0) pods were failing.
- SLO error budget burned ~30 % in 15 minutes.

### Business Impact
Lost orders and revenue during a live campaign, cart abandonment, payment-partner timeouts, SLO breach.

### Root Cause (short)
1. New release called the Pricing service **without timeout, with 3 retries, one call per item (N+1)** → retry storm.
2. **CPU limit too low → CFS throttling**; CPU % looked normal so **HPA did not scale**.
3. **DB connection pool exhausted** (remote call made inside a DB transaction).
4. **Terraform drift**: someone changed the RDS parameter group in the console, so `max_connections` was 200 instead of 500.

### What we did to solve it
- **Immediate (mitigation):** Helm rollback to the last good version → service restored in 17 min.
- **Short term:** timeouts, circuit breaker, retry budget, bulk pricing API, PgBouncer, fix `max_connections` in Terraform.
- **Long term (prevention):** canary + automatic rollback in Jenkins, KEDA autoscaling, throttling/DB alerts, drift detection, chaos/load tests with dependency latency.

### Result
MTTR 17 min, no recurrence, detection time cut from ~10 min to ~2 min.

---

## 0. The 30-second Summary (say this first)

> "During a flash-sale, our **Checkout API** went from p99 **320 ms to 8+ s** with **~12 % 5xx** right after a Jenkins-driven release. Dynatrace flagged it in 2 minutes. I rolled back first to stop customer impact (MTTR 17 min), then did RCA. Root cause was a **chain**, not one bug: (1) the release added a call to the Pricing service **without a timeout and with 3 retries** → **retry storm**; (2) pods had **low CPU limits → CFS throttling**, so CPU % looked normal and **HPA never scaled**; (3) request threads were stuck, **DB connection pool exhausted** (RDS max_connections hit); (4) a **manual console change** to the DB parameter group (Terraform drift) had lowered `max_connections`. Fixes: timeouts + circuit breaker + retry budget, throttling-aware autoscaling (RPS/latency based via KEDA), PgBouncer, drift detection in Terraform pipeline, and canary + SLO-gated deploys in Jenkins."

Key phrase: **"Mitigate first, root-cause second, prevent third."**

---

## 1. Context – Why this was a P1 (Product-company mindset)

| Item | Value |
|---|---|
| Service | `checkout-api` (Java Spring Boot), 24 pods, namespace `prod-checkout` |
| Traffic | Normal 1.2k RPS, sale peak 4.5k RPS |
| SLO | 99.9 % availability, p99 latency < 500 ms (30-day window) |
| Error budget | 43.2 min/month → burned **~30 % in 15 minutes** |
| Business impact | ~₹/$ revenue per minute lost, cart abandonment, marketing spend on live campaign, partner SLA (payment gateway timeouts) |
| Severity | **SEV-1** (customer-facing revenue path, SLO burn-rate alert fast-burn) |

**Product mindset points to say out loud:**
- I do not think "pod is crashing"; I think "**which customer journey is broken and how many users**".
- First question: *what changed?* (deploy, config, traffic, infra, dependency, cert, quota).
- Customer impact first → rollback/mitigation over debugging live.
- Error budget decides whether we freeze releases after.
- Communicate: incident channel, status page, stakeholders update every 15 min.

---

## 2. Architecture (draw this on whiteboard)

```
User → CDN/WAF (CloudFront / Cloud Armor / Front Door)
     → ALB / Ingress-NGINX (EKS)
     → checkout-api (K8s Deployment, HPA)
           ├─ pricing-service (internal, ClusterIP)     ← new dependency in release
           ├─ inventory-service
           ├─ Redis (ElastiCache)
           ├─ PostgreSQL (RDS Multi-AZ)                 ← connection pool bottleneck
           └─ Payment gateway (external, via egress NAT)
Observability: Prometheus (+Thanos) → Grafana ; Dynatrace OneAgent (Operator) ; Loki/CloudWatch logs
CI/CD: Jenkins (shared library) → ECR → Helm → ArgoCD/kubectl ; Terraform (S3 + DynamoDB lock) for infra
Multi-cloud: GCP (BigQuery analytics, DR Cloud SQL replica), Azure (Entra ID SSO, Azure DevOps boards)
```

---

## 3. Timeline (T = minutes from first alert)

| T | Event |
|---|---|
| T-10 | Jenkins pipeline `checkout-api` v2.14.0 deployed via rolling update (maxSurge 25 %, maxUnavailable 0). Smoke tests passed (only hit `/health` – **gap**). |
| T0 | Dynatrace **Davis AI problem**: "Response time degradation – checkout-api". Prometheus alert `SLOFastBurn` (14.4x burn rate) fires → PagerDuty. |
| T+2 | I ack, open incident bridge, declare SEV-1, assign Incident Commander (me initially), comms lead, scribe. |
| T+4 | Check "what changed": Jenkins deploy 10 min ago = prime suspect. |
| T+6 | Dynatrace service flow shows time spent in **outgoing calls to pricing-service** and **DB connection acquire wait**. |
| T+9 | Decision: **rollback** (Helm rollback to v2.13.4) rather than debug live. |
| T+12 | Rollback complete; error rate dropping. |
| T+17 | p99 back to ~350 ms, 5xx < 0.1 %. Incident **mitigated**. |
| T+17 → next day | Deep RCA, post-mortem, action items. |

---

## 4. Troubleshooting – Step by Step (the actual method)

### 4.1 Golden framework used
1. **Detect & Triage** – Is it real? Scope? (all users vs region vs one endpoint)
2. **What changed?** – deploys, feature flags, Terraform applies, cert expiry, traffic.
3. **Use the 4 Golden Signals** – Latency, Traffic, Errors, Saturation (and USE for resources, RED for services).
4. **Top-down narrowing** – User → Edge → Ingress → Service → Pod → Node → Dependency → Cloud.
5. **Mitigate** – rollback / scale / feature-flag off / traffic shift / rate-limit.
6. **Verify with metrics**, not "looks fine".
7. **RCA with evidence**, blameless post-mortem, action items with owners & dates.

### 4.2 Step 1 – Scope the blast radius (Grafana / Prometheus)

RED metrics for the service:
```promql
# Error ratio
sum(rate(http_server_requests_seconds_count{app="checkout-api",status=~"5.."}[5m]))
/
sum(rate(http_server_requests_seconds_count{app="checkout-api"}[5m]))

# p99 latency
histogram_quantile(0.99,
  sum by (le) (rate(http_server_requests_seconds_bucket{app="checkout-api"}[5m])))

# Traffic
sum(rate(http_server_requests_seconds_count{app="checkout-api"}[5m]))
```
Finding: errors on **/checkout/confirm** and **/cart/price** only; `/health`, `/catalog` fine → points to dependency path, not whole cluster/network.

Split by version label (very important for deploy-related issues):
```promql
sum by (version) (rate(http_server_requests_seconds_count{app="checkout-api",status=~"5.."}[5m]))
```
→ only `v2.14.0` pods were erroring (during rolling update both versions exist). Strong evidence of release regression.

### 4.3 Step 2 – Kubernetes health
```bash
kubectl -n prod-checkout get pods -o wide
kubectl -n prod-checkout rollout status deploy/checkout-api
kubectl -n prod-checkout rollout history deploy/checkout-api
kubectl -n prod-checkout describe pod <pod>        # events, probes, OOMKilled, restarts
kubectl -n prod-checkout logs <pod> --tail=200 --since=15m
kubectl -n prod-checkout logs <pod> --previous      # if restarted
kubectl top pods -n prod-checkout --containers
kubectl get events -n prod-checkout --sort-by=.lastTimestamp | tail -30
kubectl get hpa -n prod-checkout
```
Findings:
- Pods **Running, not crashing**, readiness mostly OK → *not* a crash-loop issue. This is the "gray failure" type: **alive but slow**.
- `kubectl top` showed CPU ~ 480m of 500m limit.
- HPA: target 70 % CPU, current 62 %, replicas stuck at 24 (max 60). **Why didn't it scale?** → next step.

### 4.4 Step 3 – The CPU throttling trap (high-value interview topic)
CPU usage looked "ok" but the app was starved.
```promql
# Fraction of periods throttled
sum(rate(container_cpu_cfs_throttled_periods_total{namespace="prod-checkout",container="checkout-api"}[5m]))
/
sum(rate(container_cpu_cfs_periods_total{namespace="prod-checkout",container="checkout-api"}[5m]))
```
Result: **~68 % throttled** on v2.14.0 pods.

Explanation:
- Limit = 500m → kernel CFS gives 50 ms per 100 ms period. New version used more CPU for JSON parsing of pricing responses + retries → hits quota in the first part of period → threads **paused** for the rest.
- Utilization (usage/request) stays capped near the limit and HPA works on **usage vs request**; since request=400m and usage capped at ~480m the % computed looked marginal, and metrics-server lags (15–60 s). So **HPA reacted late/never**.
- Lesson: **monitor throttling, not just CPU %**; for latency-sensitive Java services, set CPU request properly and often **no CPU limit** (or generous) + proper request; keep memory limit = request.

### 4.5 Step 4 – Dynatrace deep dive (code-level)
- **Problems card** → Davis shows root cause entity: `checkout-api` → downstream `pricing-service`.
- **Service flow** → 78 % of response time in call to `pricing-service`; avg 6.2 s.
- **Distributed trace (PurePath)** → thread waiting in `HikariPool.getConnection()` → **connection acquisition timeout 30 s** and calls to pricing without timeout.
- **Method hotspots** → `PricingClient.fetchBulk()` called in a loop (**N+1**: one call per cart item vs bulk).
- **Failure rate / exception analysis** → `SQLTransientConnectionException: Connection is not available, request timed out after 30000ms`, `ReadTimeoutException`.
- **JVM metrics** → thread pool active threads = max (200), queue growing; GC normal (so not memory).
- **Deployment event** in Dynatrace (Jenkins annotated) lined up exactly with onset of degradation → change correlation.

Why both Dynatrace and Prometheus? Prometheus = cheap, high-cardinality-limited metrics, alerting rules, SLOs, infra; Dynatrace = automatic distributed tracing, code-level, topology + AI root cause. Use each for what it is good at.

### 4.6 Step 5 – Database (RDS PostgreSQL)
```sql
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;
SELECT count(*) FROM pg_stat_activity;          -- close to max_connections
SHOW max_connections;
SELECT pid, now()-query_start AS dur, state, wait_event_type, wait_event, left(query,80)
FROM pg_stat_activity WHERE state <> 'idle' ORDER BY dur DESC LIMIT 20;
```
CloudWatch: `DatabaseConnections` flat-lined at limit, CPU only 35 % → **not a DB compute problem, a connection problem**.
- Many sessions "idle in transaction" – app held a transaction open while waiting on the HTTP call to pricing (**anti-pattern: remote call inside DB transaction**).
- `max_connections` was **200**, expected 500 (from Terraform).

### 4.7 Step 6 – Terraform drift discovery
```bash
terraform plan -refresh-only
# aws_db_parameter_group.checkout ... max_connections: "500" -> "200" (changed outside Terraform)
```
Someone applied a cost-saving change in the console two weeks ago (smaller instance class → parameter derived from `{DBInstanceClassMemory/...}` formula → lower). The latent risk was hidden until a traffic peak + retry storm.
Lesson: **drift detection** (scheduled `terraform plan -detailed-exitcode` in Jenkins, alert on exit code 2), restrict console write access (SCP / IAM / Azure Policy / GCP Org policy), everything via PR.

### 4.8 Step 7 – Mitigation decision
Options considered:
| Option | Pros | Cons | Decision |
|---|---|---|---|
| Scale pods up | quick | more pods → more DB connections → **worsens** DB exhaustion | ❌ |
| Increase DB max_connections | helps | needs reboot of RDS param group (static param) → downtime risk | ❌ now |
| Feature flag off new pricing path | good | flag didn't exist for it | ❌ |
| **Rollback to v2.13.4** | known good, fast, low risk | lose new feature temporarily | ✅ |

```bash
helm -n prod-checkout history checkout-api
helm -n prod-checkout rollback checkout-api 37 --wait --timeout 5m
kubectl -n prod-checkout rollout status deploy/checkout-api
```
Also temporarily **rate-limited** non-critical endpoints at ingress and enabled **shed-load** for recommendations to protect checkout.
Verify: error ratio < 0.1 %, p99 < 500 ms for 15 consecutive min, DB connections down to ~120, throttling < 5 %.

### 4.9 Why retries made it worse (retry storm math)
- 4.5k RPS × 3 retries on failure = up to ~13.5k RPS to pricing-service → pricing saturated → more failures → more retries (positive feedback loop, metastable failure).
- Fix: **timeouts < caller's deadline**, **exponential backoff + jitter**, **retry budget (≤10 % extra)**, **circuit breaker** (Resilience4j / Istio outlier detection), **bulkheads** (separate thread pools per dependency), **deadline propagation**.

---

## 5. Root Cause (5 Whys)

1. Why 5xx / high latency? → request threads blocked, pool exhausted.
2. Why blocked? → pricing calls slow, no timeout, N+1, held DB connection during remote call.
3. Why was pricing slow? → retry storm + CPU throttling on checkout pods; pricing saturated.
4. Why didn't system self-heal / scale? → HPA based on CPU usage hid throttling; scaling would have hurt DB anyway; no circuit breaker.
5. Why did it reach prod? → load test didn't model sale-peak/dependency slowness, smoke test only `/health`, no canary with SLO analysis, DB drift unnoticed.

**Contributing factors:** Terraform drift, missing alert on throttling and on DB connection saturation, no timeouts standard in libraries.
**Trigger:** Release v2.14.0 at peak.
**Root cause:** Missing resilience patterns + resource misconfiguration + undetected infra drift.

---

## 6. Permanent Fixes (Corrective & Preventive Actions)

| Area | Action | Owner / Type |
|---|---|---|
| App | Timeouts (connect 200 ms, read 800 ms), bulk pricing API (fix N+1), no remote call in DB txn, Resilience4j circuit breaker + bulkhead | Dev team |
| K8s | Right-size requests; remove/raise CPU limits for latency-critical; PDB; topology spread; readiness probe checks dependency *shallowly*; `preStop` + graceful shutdown | SRE |
| Autoscaling | **KEDA** scale on RPS/latency/queue (Prometheus scaler) + HPA CPU; cap max so DB isn't overwhelmed | SRE |
| DB | **PgBouncer** (transaction pooling) – 1000s client conns → 100 server conns; fix `max_connections` in TF; alert at 80 % | SRE/DBA |
| Terraform | Scheduled drift detection in Jenkins; remote state with locking; `prevent_destroy`; policy-as-code (OPA/Sentinel/Checkov); disable console writes | Platform |
| Jenkins | Pipeline gates: unit → integration → **contract tests** → deploy canary (5 %→25 %→100 %) with **automated analysis** (Prometheus/Dynatrace SLO query), auto-rollback; deploy freeze windows during peak | SRE |
| Testing | Load test at 2× peak w/ **dependency latency injection** (chaos – Litmus/Chaos Mesh), game day | SRE/QA |
| Observability | Alerts: throttling > 25 %, Hikari pending threads > 0, DB conns > 80 %, burn-rate multi-window; Dynatrace deployment events; SLO dashboards | SRE |
| Process | Blameless post-mortem, runbook updated, error-budget policy (freeze if budget < 0) | Eng mgmt |

### Sample Prometheus alert rules
```yaml
groups:
- name: checkout-slo
  rules:
  - alert: CheckoutSLOFastBurn
    expr: |
      (sum(rate(http_server_requests_seconds_count{app="checkout-api",status=~"5.."}[5m]))
        / sum(rate(http_server_requests_seconds_count{app="checkout-api"}[5m]))) > (14.4 * 0.001)
      and
      (sum(rate(http_server_requests_seconds_count{app="checkout-api",status=~"5.."}[1h]))
        / sum(rate(http_server_requests_seconds_count{app="checkout-api"}[1h]))) > (14.4 * 0.001)
    for: 2m
    labels: {severity: page}
    annotations:
      summary: "Checkout error budget burning 14.4x"
      runbook: "https://wiki/runbooks/checkout-slo"
  - alert: CPUThrottlingHigh
    expr: |
      sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="prod-checkout"}[5m]))
      / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="prod-checkout"}[5m])) > 0.25
    for: 10m
    labels: {severity: ticket}
  - alert: DBConnectionsNearLimit
    expr: aws_rds_database_connections_average{dbinstance_identifier="checkout"} / 500 > 0.8
    for: 5m
    labels: {severity: page}
```
(Multi-window multi-burn-rate: fast burn = page, slow burn 6x/6h = ticket — from Google SRE Workbook.)

### Sample Jenkins pipeline gate (canary + auto-rollback)
```groovy
pipeline {
  agent { kubernetes { yamlFile 'ci/agent.yaml' } }
  options { timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds() }
  stages {
    stage('Build & Test')   { steps { sh 'mvn -B verify' } }
    stage('Image Scan')     { steps { sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE' } }
    stage('Canary 5%')      { steps { sh 'helm upgrade checkout ./chart --set canary.weight=5 --atomic --timeout 5m' } }
    stage('SLO Analysis')   {
      steps {
        script {
          def bad = sh(returnStdout:true, script:'./ci/promq.sh "canary_error_ratio > 0.01 or canary_p99 > 0.5"').trim()
          if (bad == "1") { sh 'helm rollback checkout 0'; error 'Canary failed SLO' }
        }
      }
    }
    stage('Promote')        { steps { sh 'helm upgrade checkout ./chart --set canary.weight=100 --atomic' } }
  }
  post { failure { slackSend channel:'#deploys', message:"Rolled back ${env.BUILD_URL}" } }
}
```

---

## 7. Cloud-specific equivalents (interviewers love "what if it was Azure/GCP?")

| Concern | AWS | Azure | GCP |
|---|---|---|---|
| K8s | EKS | AKS | GKE |
| LB / edge | ALB, CloudFront, WAF | App Gateway, Front Door | GCLB, Cloud CDN, Cloud Armor |
| DB | RDS / Aurora | Azure DB for PostgreSQL Flexible | Cloud SQL / AlloyDB |
| Metrics/logs native | CloudWatch, X-Ray | Azure Monitor, App Insights, Log Analytics | Cloud Monitoring, Cloud Logging, Trace |
| IAM for pods | IRSA / Pod Identity | Workload Identity (Entra) | Workload Identity Federation |
| Secrets | Secrets Manager / SSM | Key Vault | Secret Manager |
| Node autoscale | Cluster Autoscaler / Karpenter | AKS autoscaler / KEDA add-on | GKE Autopilot / NAP |
| Terraform state | S3 + DynamoDB lock | Storage account blob (lease lock) | GCS (native lock) |
| Block console drift | SCP, AWS Config | Azure Policy | Org Policy, Config Controller |
| Egress | NAT Gateway (port exhaustion!) | NAT GW / Azure Firewall (SNAT exhaustion) | Cloud NAT (port allocation) |

Cloud-specific gotchas I have actually watched for:
- **AWS**: NAT Gateway 55k ports/destination → `ErrorPortAllocation`; ENI/IP limits per node (VPC CNI → prefix delegation); EBS volume AZ pinning; RDS Multi-AZ failover ~60–120 s and DNS caching in JVM (set `networkaddress.cache.ttl`).
- **Azure**: SNAT port exhaustion on AKS outbound; Entra token expiry; AKS node pool upgrade surge; Azure CNI IP exhaustion in subnet.
- **GCP**: Cloud NAT min ports per VM; GKE IP alias range exhaustion (pods/services secondary ranges); quotas (CPUs per region); Cloud SQL connection limits & proxy.

---

## 8. Other real incidents you can mention (short STAR bullets, each with a "why interviewer asks")

1. **OOMKilled loops** – Java heap = memory limit. Fix: `-XX:MaxRAMPercentage=70`, limit > heap + metaspace + threads; check `container_memory_working_set_bytes` vs limit; `kubectl describe` → `Reason: OOMKilled, Exit 137`.
2. **Node NotReady / DiskPressure** – containerd image garbage, logs filling `/var/lib`. `kubectl describe node`, `df -h`, `crictl images`, kubelet eviction thresholds; fix with log rotation, ephemeral-storage requests, node replacement (cordon → drain → terminate).
3. **DNS latency (CoreDNS, ndots:5)** – 5 lookups per external hostname → intermittent 5 s delays (conntrack race UDP). Fix: NodeLocal DNSCache, `ndots:2`, FQDN with trailing dot, scale CoreDNS. Metric: `coredns_dns_request_duration_seconds`.
4. **Terraform state lock / corrupt apply** – Jenkins job killed mid-apply, DynamoDB lock stuck. `terraform force-unlock <ID>` only after confirming no running apply; restore state from S3 versioning. Prevention: single pipeline, `-lock-timeout`, saved plan files (`plan -out` → `apply plan.tfplan`).
5. **Certificate expiry** – cert-manager renewal failed (DNS-01 creds rotated). Fix + alert at `certmanager_certificate_expiration_timestamp_seconds - time() < 14d`; synthetic checks.
6. **Prometheus itself falling over** – cardinality explosion from `user_id` label → OOM. `topk(10, count by (__name__)({__name__=~".+"}))`, TSDB status page, relabel drop, enforce `sample_limit`, use Thanos/Mimir for scale.
7. **Jenkins controller outage** – agents on static VMs, disk full by workspace. Move to ephemeral K8s agents, JCasC, backup `JENKINS_HOME`, config as code.
8. **Kafka consumer lag / HPA flapping** – set `stabilizationWindowSeconds`, scale on lag via KEDA.
9. **Intermittent 502/504 during deploy** – missing graceful shutdown; fix `preStop: sleep 10`, `terminationGracePeriodSeconds`, readiness probe, PDB, ALB deregistration delay.
10. **Cost incident** – unbounded log ingestion in Dynatrace/Datadog/CloudWatch, 3 TB/day; sampling, log level, retention tiers.

---

## 9. Concepts you MUST be able to explain crisply

**SLI / SLO / SLA / Error budget** – SLI = measurement (good events / valid events); SLO = target; SLA = contract with penalty; budget = 1 − SLO. Budget exhausted → prioritize reliability over features.

**MTTD / MTTA / MTTR / MTBF** – detect, acknowledge, restore, between failures. Target is lowering MTTD & MTTR via good alerts and rollbacks.

**Symptom-based vs cause-based alerting** – page on user-visible symptoms (SLO burn), ticket on causes (throttling, disk 80 %).

**Rolling vs Blue/Green vs Canary** – rolling cheap but mixed versions; blue/green instant rollback, 2× cost; canary best risk control with metrics analysis.

**Liveness vs Readiness vs Startup probe** – liveness restarts a dead process (don't check dependencies!), readiness removes from Service endpoints, startup protects slow boot.

**Requests vs Limits** – requests = scheduling + guaranteed share; limits = hard cap (CPU throttled, memory OOM kill). QoS classes: Guaranteed / Burstable / BestEffort (evicted first).

**HPA vs VPA vs Cluster Autoscaler vs KEDA** – pod count by metric / pod size / node count / event-driven external metrics (scale to zero).

**Terraform essentials** – state, remote backend + locking, modules, workspaces vs separate state per env, `import`, `moved` blocks, `lifecycle` (`create_before_destroy`, `prevent_destroy`, `ignore_changes`), drift, `plan -refresh-only`, sensitive values in state (encrypt backend), provider version pinning.

**Prometheus essentials** – pull model, service discovery, counters vs gauges vs histograms, `rate()` vs `irate()`, `histogram_quantile` (aggregate buckets first, never average percentiles), recording rules, Alertmanager (grouping, inhibition, silences, routing), federation/Thanos/Mimir for long-term, cardinality.

**Dynatrace essentials** – OneAgent (full-stack, auto-instrumentation), ActiveGate, Smartscape topology, PurePath tracing, Davis AI causal root cause (vs threshold alerts), SLOs, synthetic monitoring, Kubernetes via Dynatrace Operator, deployment events via API.

**Grafana essentials** – data sources, variables, RED/USE dashboards, Alerting (unified), dashboards-as-code (Jsonnet/Terraform provider), annotations for deploys, exemplars to jump metrics→traces.

**Observability pillars** – metrics, logs, traces (+ profiles, events); correlate via trace ID in logs.

---

## 10. Cross-Question Bank (with model answers)

**Q1. Why did you rollback instead of fixing forward?**
A: Customer impact and error-budget burn were rising by the minute. Rollback was a known-good, tested, 3-minute action with low risk. Fix-forward needed code changes, build, test = 30+ min and new risk. Rule: *restore service first; debug in a calm environment.* I'd fix-forward only if rollback is unsafe (e.g., irreversible DB migration — which is why we use expand/contract migrations).

**Q2. How did you know the deploy was the cause, not traffic?**
A: Split metrics by `version` label — only v2.14.0 pods errored while v2.13 pods in the same rolling window were healthy under the same traffic. Dynatrace deployment event matched the start time. And after rollback it recovered at the same traffic level (controlled "experiment").

**Q3. CPU usage was only ~70 %, how can it be CPU problem?**
A: CPU *limit* enforcement via CFS quota → throttling. Usage is capped at the limit; the app is stalled even though node CPU is free. Check `container_cpu_cfs_throttled_periods_total`. HPA acts on usage/request and with lag, so it didn't help.

**Q4. Why not just scale up replicas?**
A: Bottleneck was downstream (DB connections, pricing). More replicas = more connections (24 pods × 20 pool = 480 > 200 max) → worsens. Scaling a non-bottleneck tier amplifies failure. Need connection pooling and backpressure first.

**Q5. How do you calculate DB pool size?**
A: Start with `connections ≈ (core_count × 2) + effective_spindle_count` for DB side; for apps: `pool_per_pod × max_pods ≤ ~80 % of max_connections`, leaving room for admin/migrations/replicas. Use PgBouncer to decouple client concurrency from server connections.

**Q6. How do you set timeouts?**
A: Budget top-down: user-facing SLA 2 s → checkout deadline 1.5 s → pricing call 500 ms → DB 200 ms. Downstream timeout always < upstream timeout. Propagate deadlines. Add jittered backoff and retry only idempotent operations, with retry budget.

**Q7. What's a circuit breaker and how is it different from retry?**
A: Retry handles transient failure; circuit breaker stops calling an unhealthy dependency (closed → open → half-open) to fail fast and let it recover. Combine: timeout → retry (limited) → circuit breaker → fallback (cached price).

**Q8. How would you prevent this reaching production?**
A: Canary with automated SLO analysis, load test w/ latency injection, contract tests, realistic smoke test (business transaction not `/health`), feature flags, progressive delivery (Argo Rollouts/Flagger), peak-hour deploy freeze, production readiness review checklist.

**Q9. How do you handle Terraform drift in a team?**
A: Scheduled `plan -detailed-exitcode` (0 none, 1 error, 2 drift) → alert; decide per case: revert reality to code (apply) or update code to match (if the change is right). Guardrails: IAM/SCP/Azure Policy deny manual changes, PR review + `terraform plan` comment on PR, Checkov/tfsec, state per environment, no secrets in code.

**Q10. Terraform state lost/corrupt – what do you do?**
A: Don't panic-apply. S3 versioning → restore previous state; or `terraform import` resources; use `terraform state list/show/mv/rm`. Check lock; make backup `terraform state pull > backup.json` before surgery.

**Q11. Pod is stuck in Pending / CrashLoopBackOff / ImagePullBackOff / Terminating – approach?**
- Pending: `describe` events → insufficient CPU/mem, taints, nodeSelector/affinity, PVC unbound, quota, IP exhaustion.
- CrashLoopBackOff: `logs --previous`, exit code (137 OOM, 1 app error, 139 segfault), probes too aggressive, missing secret/config.
- ImagePullBackOff: tag wrong, registry auth (ECR token/imagePullSecret/ACR attach), network/NAT.
- Terminating: finalizers, preStop hang, node unreachable; `kubectl delete --force --grace-period=0` last resort.

**Q12. Service reachable inside cluster but not from outside?**
A: Walk the path: DNS → LB/health checks → Security Group/NSG/Firewall → Ingress rules/class → Service selectors/endpoints (`kubectl get endpoints`) → targetPort → NetworkPolicy → pod listening on 0.0.0.0? Tools: `kubectl port-forward`, `curl -v`, `nslookup`, `kubectl exec ... -- nc -zv`, ephemeral debug container `kubectl debug`.

**Q13. Prometheus shows no data / target down?**
A: Targets page; ServiceMonitor label selectors; namespace selectors; port name; NetworkPolicy; scrape timeout; auth; relabeling dropping target; check `up` metric; Prometheus logs.

**Q14. How do you reduce alert fatigue?**
A: Page only on SLO symptoms with burn-rate; `for:` durations; group/inhibit in Alertmanager; every alert needs runbook + owner; review weekly, delete noisy ones; track pages per on-call shift (target < 2 per 12 h).

**Q15. Dynatrace vs Prometheus – why both?**
A: Prometheus: open, K8s-native, cheap, PromQL, SLO/alert-as-code, custom business metrics. Dynatrace: auto-discovery, full-stack tracing, AI-based RCA, minimal instrumentation, great for fast triage across many teams. Cost/lock-in tradeoff; we used OpenTelemetry to stay vendor-neutral where possible.

**Q16. What is the role of IC / how did you run the incident?**
A: IC coordinates, doesn't debug. Roles: IC, Ops lead (hands on keyboard), Comms lead, Scribe. Single bridge, timeline kept in doc, hypotheses tracked, updates every 15 min, decisions logged, avoid parallel conflicting changes (one change at a time, announce in channel).

**Q17. Blameless post-mortem – what does it contain?**
A: Summary, impact (users/revenue/SLO), timeline, root cause & contributing factors (5 whys), what went well/poorly/lucky, action items (owner, priority, due date, tracked in Jira), detection & response metrics. Focus on systems, not people.

**Q18. DB migration with rollback?**
A: Expand/Contract (backward compatible): add nullable column → deploy code writing both → backfill → switch reads → remove old later. Never combine destructive migration with app release.

**Q19. Multi-region / DR?**
A: Define RTO/RPO; active-passive with Cloud SQL / RDS cross-region replica, Route53/Traffic Manager/Cloud DNS health-check failover, infra reproducible by Terraform, regular DR drills; data replication lag monitoring.

**Q20. What would you do differently / what did you learn?**
A: Treat dependencies as unreliable by default; observe saturation (throttling, pools, queues), not just utilisation; make deploys safe by construction (canary + auto-rollback) rather than relying on people; guard infra with drift detection and policy.

---

## 11. Command Cheat-Sheet (quick recall)

```bash
# K8s triage
kubectl get po -A | grep -v Running
kubectl get events -A --sort-by=.lastTimestamp | tail -40
kubectl describe node <n> | grep -A8 "Allocated resources"
kubectl top node ; kubectl top pod -A --sort-by=cpu | head
kubectl rollout undo deploy/<d>          # or helm rollback
kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>
kubectl auth can-i --list --as system:serviceaccount:ns:sa
kubectl cordon/drain <node> --ignore-daemonsets --delete-emptydir-data

# Terraform
terraform fmt -check && terraform validate
terraform plan -out=tfplan -lock-timeout=5m
terraform plan -refresh-only
terraform state list ; terraform state show <addr> ; terraform state mv/rm
terraform import <addr> <id>
terraform force-unlock <LOCK_ID>

# AWS / Azure / GCP quick checks
aws eks update-kubeconfig --name <c> ; aws rds describe-events --duration 120
az aks get-credentials -g <rg> -n <c> ; az monitor activity-log list --offset 2h
gcloud container clusters get-credentials <c> ; gcloud logging read 'severity>=ERROR' --freshness=1h

# Linux
ss -tulpn ; ss -s ; dmesg -T | tail ; journalctl -u kubelet -n 200
iostat -x 1 ; vmstat 1 ; top -H -p <pid> ; jstack <pid> ; jcmd <pid> GC.heap_info
```

---

## 12. How to present in the interview (2-minute STAR)

- **Situation:** Flash-sale peak, checkout p99 8 s, 12 % 5xx, SEV-1, 10 min after Jenkins deploy.
- **Task:** As on-call SRE/IC: restore service, find root cause, make recurrence impossible.
- **Action:** Scoped via RED by version → Dynatrace PurePath pointed to pricing calls + Hikari wait → saw throttling and DB connection saturation → rolled back via Helm → verified SLIs → RCA found Terraform drift on RDS param group, missing timeouts/circuit breaker, CPU-limit throttling hiding from HPA → implemented canary+auto-rollback in Jenkins, KEDA, PgBouncer, drift detection, alerts, resilience library defaults, chaos tests.
- **Result:** MTTR 17 min; no recurrence in 6 months; deploy failure rate fell, p99 stable ~300 ms at 2× load test; error budget policy adopted; MTTD cut from ~10 to ~2 min with burn-rate alerts.

> Tip: If asked about numbers you don't remember, say "approximately", and explain how you'd measure it. Interviewers value method over memorised values. Never claim something you can't explain — if the interviewer drills into a tool you used less (e.g., GCP), say what you'd do and map it to the AWS equivalent from Part 7.
