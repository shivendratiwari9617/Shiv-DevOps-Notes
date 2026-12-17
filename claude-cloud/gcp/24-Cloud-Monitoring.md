# 24. Cloud Monitoring

## Main Service – Cloud Monitoring
Cloud Monitoring is GCP's **managed metrics, dashboards, alerting and SLO platform** (part of Google Cloud Observability). It runs on **Monarch**, Google's planet-scale in-memory time-series database. It automatically collects **6,500+ built-in metrics** from GCP services. It also ingests **agent metrics (Ops Agent)**, **custom/OpenTelemetry metrics**, **Prometheus metrics (Managed Service for Prometheus)** and **log-based metrics**. You query them with **PromQL or MQL**, visualize them in dashboards, and **alert** through notification channels. **SLO monitoring** with error-budget burn-rate alerts is built in.

---

## Entities and Sub-Entities

### 1. Metrics Scope
- The **"single pane of glass" configuration**: a **scoping project** that can view metrics from **up to 375 monitored projects**. Production setups use a **central observability project** per environment/org to monitor all workloads.
- Access is controlled by IAM on the scoping project (`roles/monitoring.viewer`, `editor`, `admin`, `alertPolicyEditor`).

### 2. Metric Types and Time Series
- **Metric descriptor**: `metric.type` (e.g., `compute.googleapis.com/instance/cpu/utilization`), **kind** (`GAUGE`, `DELTA`, `CUMULATIVE`), **value type** (INT64, DOUBLE, DISTRIBUTION, BOOL), unit and labels.
- **Time series**: a unique combination of **metric + metric labels + monitored resource (resource type + labels like `project_id`, `zone`, `instance_id`)**, with points over time.
- **Distribution metrics**: histograms (buckets) used for **latency percentiles (p50/p95/p99)**. These are essential for SLIs.
- **Cardinality**: every unique label combination is a new time series. **High-cardinality labels (user_id, request_id) blow up cost and query performance**, so avoid them.

### 3. Metric Sources
- **System metrics**: GCP services (GCE, GKE, Cloud Run, LB, Cloud SQL, Pub/Sub…), collected free and automatically.
- **Ops Agent** (VMs): a single agent (Fluent Bit + OpenTelemetry) that collects **guest OS metrics (memory, disk usage, processes)** and **third-party app metrics** (Nginx, MySQL, Redis, JVM) **plus logs**. Memory/disk-used metrics are **not available without an agent**.
- **Custom metrics** (`custom.googleapis.com/*` / `workload.googleapis.com/*`): from apps through **OpenTelemetry**/client libraries. **Log-based metrics**: counters/distributions extracted from logs.
- **Google Cloud Managed Service for Prometheus (GMP)**: a **fully managed, global, Monarch-backed Prometheus** for GKE and elsewhere. **Managed collection** (PodMonitoring CRDs) or self-deployed collectors, with **PromQL** in Cloud Monitoring and Grafana. No Prometheus server storage or scaling to manage.

### 4. Querying – PromQL, MQL and Metrics Explorer
- **Metrics Explorer**: an interactive UI to build charts with **aligners** (per-series time aggregation: rate, delta, mean, percentile) and **reducers** (cross-series aggregation: sum, mean, p99 by label group).
- **PromQL** (the recommended standard) works for all Cloud Monitoring metrics, not just Prometheus ones. **MQL** (Monitoring Query Language) is the older, now deprecated-for-new-use language.

### 5. Dashboards
- **Predefined dashboards** (automatically created per service: GKE, Cloud SQL, LB, VM) and **custom dashboards** (widgets: line/stacked charts, heatmaps, scorecards, gauges, **log panels, alert/incident widgets, SLO widgets**, text/markdown).
- **Dashboards as code** (JSON through API/Terraform `google_monitoring_dashboard`), **filters/template variables** (env, cluster, service) and **Grafana** integration.

### 6. Alerting Policies
- **Condition types**: **metric threshold** (e.g., CPU > 80% for 5 min), **metric absence** (no data, e.g. a heartbeat or batch job stopped), **PromQL-based conditions**, **log-based alerts** (match a log entry pattern), **forecast** (predicts a threshold breach, e.g. disk full in 24h), **SLO burn-rate**.
- **Settings**: **retest window/duration** (prevents flapping), **aggregation (aligner/reducer)**, **evaluation of missing data**, **auto-close** duration, **severity** (Critical/Error/Warning), and **documentation (markdown runbook link + variables)** included in notifications.
- **Incidents**: open when a condition is met, with **acknowledge/close** states and history. **Snooze** suppresses alerts during planned maintenance.

### 7. Notification Channels
- **Email, SMS, Mobile app, Slack, PagerDuty, Webhooks, Pub/Sub** (for automation/auto-remediation), Google Chat.
- **Routing by severity**: Critical → PagerDuty (page on-call), Warning → Slack/ticket. **Avoid alert fatigue**: page only on **user-impacting symptoms**.

### 8. Uptime Checks and Synthetic Monitoring
- **Uptime checks**: probes from **multiple global locations** (HTTP/HTTPS/TCP) against public endpoints, or **private uptime checks** (through Service Directory) for internal endpoints, with content matching, SSL **certificate expiry checks** and latency.
- **Synthetic monitors**: run **scripted user journeys (Mocha/Puppeteer through Cloud Functions)**, e.g. login → add to cart → checkout, on a schedule. Measures end-to-end availability.

### 9. Services and SLOs (Service Monitoring)
- **Service**: a logical service defined automatically (GKE workloads, Cloud Run, App Engine, Istio/Cloud Service Mesh) or as a **custom service**.
- **SLI types**: **request-based** (good requests / total requests, e.g. availability = non-5xx ratio, latency = requests < 300ms) or **windows-based** (percentage of good time windows).
- **SLO**: target + compliance period, e.g. **99.9% availability over a rolling 28 days** → **error budget = 0.1%** (~40 min/28d).
- **Burn-rate alerts**: alert when the error budget is being consumed too fast. **Multi-window, multi-burn-rate** (Google SRE workbook): **fast burn (e.g., 14.4× over 1h → page)** and **slow burn (e.g., 6× over 6h or 1× over 3d → ticket)**.

### 10. Groups and Monitored Resources
- **Resource groups**: dynamic collections of resources by name/label/tag (e.g., all `env=prod` VMs) for aggregated charts and group-level alerts.
- **Monitored resource types**: `gce_instance`, `k8s_container`, `cloud_run_revision`, `https_lb_rule`, `cloudsql_database`, and so on. Choose the right resource type in alerts/queries.

### 11. Additional Capabilities
- **Cloud Monitoring API** (write/read metrics, manage policies), **Terraform resources** (`google_monitoring_alert_policy`, `google_monitoring_slo`, `uptime_check_config`, notification channels): **monitoring as code**.
- **Application Monitoring / App Hub**: application-centric views that group services and workloads with **golden signals** (traffic, latency, errors, saturation) automatically.
- **Pricing**: billed per **ingested metric volume (samples/bytes)** for chargeable metrics (custom, Prometheus, agent), plus API read calls. GCP system metrics are free. **Control cardinality and scrape intervals.**

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an alerting policy from the Console? Step by step.**
**A:** ☰ **Monitoring → Alerting** → **+ CREATE POLICY** → **Select a metric** (e.g., `Cloud Run Revision → Request Count` filtered by `response_code_class = 5xx`) or switch to **PromQL** mode → **Transform data** (rolling window 5 min, function `rate`, group by service) → **NEXT** → **Condition type: Threshold**, above `X`, **Retest window 5 min** → **NEXT** → **Notification channels** (PagerDuty for critical) → **Severity**, **Incident autoclose duration** → **Documentation** (runbook link, dashboard, owner) → name the policy → **CREATE POLICY**. In production, manage it in **Terraform** and alert on **SLO burn rate** instead of raw thresholds.

**Q2. How do you define an SLO and burn-rate alert for a Cloud Run/GKE service?**
**A:** ☰ **Monitoring → SLOs** (or **Services**) → select the service (auto-detected) or **+ DEFINE SERVICE** → **+ CREATE SLO** → **SLI: Availability** (request-based; good = non-5xx) or **Latency** (threshold 300ms) → **Compliance period: Rolling 28 days**, **Goal: 99.9%** → **CREATE SLO**. Then on the SLO → **CREATE SLO ALERT** → **Lookback 1h, burn-rate threshold 14.4** → PagerDuty. Add a **second alert: 6h lookback, burn rate 6** → ticket/Slack. Review the **error budget** weekly, and **freeze feature releases** when the budget is exhausted.

**Q3. Why alert on SLO burn rate instead of CPU/memory thresholds?**
**A:** CPU/memory alerts are **cause-based**: they are noisy, often don't affect users, and cause **alert fatigue**. **SLO burn-rate alerts are symptom-based**: they fire **only when users are actually affected** and **scale with severity** (fast burn means a big outage, so page; slow burn means degradation, so ticket). **Multi-window** (long + short window) cuts false positives and gives fast recovery detection. Keep resource metrics in **dashboards and warnings** for diagnosis and capacity planning, not for paging.

**Q4. How do you set up centralized monitoring for 200 projects?**
**A:** Create **central observability projects** (`obs-prod`, `obs-nonprod`) and add workload projects to their **metrics scopes** (up to 375 per scope), automated in the **project factory (Terraform `google_monitoring_monitored_project`)**. Use **standard dashboards and alert policies as code** (modules per service type: GKE, Cloud SQL, LB), **team-level notification channels** routed by labels, and **GMP** for Prometheus metrics across clusters. Grant teams `monitoring.viewer` on the scoping project. Logs are centralized separately through log sinks (next service).

**Q5. How do you monitor memory and disk usage on Compute Engine VMs?**
**A:** By default, GCE only provides **hypervisor-level metrics** (CPU, network, disk I/O). **Memory and disk-space utilization need the Ops Agent**. Install it fleet-wide through **VM Manager OS policies** (or the Console: **VM instances → Observability → Install Ops Agent**, or bake it into **golden images**). Then use the metrics `agent.googleapis.com/memory/percent_used` and `disk/percent_used`. Create **forecast alerts** (disk full within 24h) and threshold warnings. Also configure **third-party integrations** (nginx/MySQL receivers) in the Ops Agent config.

**Q6. How do you run Prometheus monitoring on GKE without managing Prometheus servers?**
**A:** Enable **Managed Service for Prometheus** (on by default for new GKE clusters: **managed collection**). Deploy **`PodMonitoring`/`ClusterPodMonitoring`** CRDs that select app pods and scrape endpoints (`/metrics`). Metrics are stored in **Monarch** (global, **24 months retention**, no storage to manage). Query them with **PromQL in Cloud Monitoring/Grafana** (point Grafana at the GMP frontend/data source syncer). Use **Rules/ClusterRules** CRDs for recording/alerting rules or Cloud Monitoring PromQL alerts. Control cost by **filtering metrics** and scrape intervals.

**Q7. Your monitoring bill doubled. How do you investigate and reduce it?**
**A:** Open ☰ **Monitoring → Metrics Management**: find the **top metrics by ingested volume/cardinality** (usually custom/Prometheus metrics with **high-cardinality labels** like `user_id`, `path` with IDs, or pod UIDs). Fixes: **drop or relabel** high-cardinality labels at the collector (`metricRelabeling`), **exclude unused metrics** (disable them in Metrics Management), **raise scrape intervals** (15s → 60s for non-critical metrics), and aggregate before export. Also check **log-based metrics** with high-cardinality labels. Add **cardinality guardrails in code reviews** and track the monitoring cost per team.

**Q8. How do you detect a silent failure, e.g. a nightly batch job that stopped running?**
**A:** Use a **metric-absence alert**: the job emits a **custom metric / log-based metric** on success (e.g., `batch_job_success` count). Alert policy → **Condition type: Metric absence** → **no data for 25 hours** → page/ticket. Alternatives: a **log-based alert** on the job failure pattern, a **heartbeat** pattern (the job pings an endpoint covered by an uptime check), or a **Cloud Scheduler/Workflows** failure alert. This catches failures that never produce error logs because the job **never ran**.

**Q9. How do you set up uptime checks and SSL certificate expiry monitoring?**
**A:** ☰ **Monitoring → Uptime checks** → **+ CREATE UPTIME CHECK** → **Protocol HTTPS**, **Resource type: URL**, hostname + path `/healthz` → **Check frequency 1 min**, **Regions: global** → **Response validation**: content match + status 200 → check **SSL certificate validation** → **Alert & notification**: create an alert (failure from 2+ regions for 2 min) → **CREATE**. For cert expiry, use the built-in **"SSL certificate expiring soon"** alert condition (e.g., < 30 days). For internal endpoints, use **private uptime checks** through Service Directory.

**Q10. How do you build an observability strategy for a microservices product as an SRE lead?**
**A:** **Golden signals per service** (latency, traffic, errors, saturation) with **standard dashboards as code**, plus **SLOs for critical user journeys** (availability + latency) with **multi-burn-rate alerts** routed to the owning team's on-call. Instrument **OpenTelemetry** (metrics + traces + logs, correlated by trace ID). **GMP** for Kubernetes, **synthetic monitors** for key flows (login/checkout), and **runbooks in alert documentation**. **Error budget policy** (budget exhausted → reliability work first). Run regular **alert hygiene reviews** (actionability, noise) and **postmortems** that feed new SLIs and alerts.
