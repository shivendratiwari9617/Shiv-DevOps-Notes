# 29. Amazon Managed Prometheus (AMP), Amazon Managed Grafana (AMG), AWS X-Ray and OpenTelemetry (ADOT)

## Main Service – Open-Standards Observability on AWS
This stack gives **Kubernetes-grade, vendor-neutral observability** on managed AWS services. **OpenTelemetry (OTel) / AWS Distro for OpenTelemetry (ADOT)** instruments applications and collects **metrics, traces and logs** in the standard **OTLP** format. **Amazon Managed Service for Prometheus (AMP)** stores and queries **Prometheus metrics** (PromQL) at scale, with **recording and alerting rules**. **Amazon Managed Grafana (AMG)** provides **dashboards and unified alerting** across AMP, CloudWatch, X-Ray, OpenSearch and more. **AWS X-Ray** stores **distributed traces** and builds service maps. Together they replace self-hosted Prometheus/Grafana/Jaeger operations, while keeping portability, and complement CloudWatch (note #28).

---

## Entities and Sub-Entities

### Amazon Managed Service for Prometheus (AMP)

#### 1. Workspace and Endpoints
- A **workspace** is an isolated, **Prometheus-compatible, multi-AZ, auto-scaling metrics store** (no servers or storage to manage). It exposes **remote write** (`.../workspaces/<id>/api/v1/remote_write`) and **query** (`.../api/v1/query`, `query_range`, labels, series) HTTPS endpoints authenticated with **AWS SigV4** (IAM), with **VPC interface endpoints** for private access.
- **Retention** defaults to **150 days** (configurable up to ~3 years), with ingestion/query limits per workspace (active series, ingestion rate), and **separate workspaces per environment/tenant** for isolation and cost attribution.

#### 2. Ingestion: Remote Write, Collectors and Managed Scraper
- Metrics reach AMP via **`remote_write`** from a **Prometheus server (agent mode)**, the **ADOT/OpenTelemetry Collector** (`prometheus` receiver → `prometheusremotewrite` exporter + `sigv4auth` extension) or **Grafana Agent/Alloy**. The caller needs IAM `aps:RemoteWrite` (Pod Identity/IRSA for pods).
- **AWS managed collector (scraper)**: agentless scraping of **EKS** clusters by AMP (**`aws amp create-scraper`** or EKS console → **Observability → Add scraper**), where AWS runs the collection, so there are no Prometheus pods, with a scrape config and the cluster's access entry. Good for simplicity, while custom collectors give more control (relabeling, extra receivers).

#### 3. PromQL, Rules and Alertmanager
- **PromQL** for queries (`rate()`, `histogram_quantile()`, `sum by()`), **rule groups namespaces** (YAML uploaded to a workspace) with **recording rules** (precompute expensive queries and SLI ratios) and **alerting rules** (`for:` duration, labels, annotations).
- **Alert manager** in AMP (YAML definition: routes, inhibition, grouping, **receivers = Amazon SNS topic**, with the topic policy allowing `aps.amazonaws.com`), then SNS → PagerDuty/Slack/Chatbot/Lambda. Alternatively use **Grafana alerting** (AMG) with contact points.

#### 4. Kubernetes Metric Sources
- Standard exporters: **kube-state-metrics** (object state: deployments, pods, HPA), **node-exporter** (host metrics), **cAdvisor/kubelet** (container CPU/memory), **CoreDNS, API server, etcd/controller metrics**, plus application metrics via **ServiceMonitor/PodMonitor** (Prometheus Operator CRDs) or annotations. The **kube-prometheus-stack** Helm chart (agent mode + remote write to AMP) is a common setup.
- **Cardinality** is the main scaling/cost lever: avoid unbounded labels (`userId`, `requestId`, full URLs), drop unneeded metrics with `metric_relabel_configs`, and monitor `prometheus_tsdb_head_series`.

#### 5. AMP Security, Multi-Account and Cost
- IAM actions: `aps:RemoteWrite`, `aps:QueryMetrics`, `aps:GetLabels/GetSeries/GetMetricMetadata`, `aps:PutRuleGroupsNamespace`; workspace **resource policies** and **cross-account** remote write/query via roles. Encrypt at rest (AWS-managed or CMK), TLS in transit, **CloudTrail** audit.
- **Pricing** is by **samples ingested** (per 10M), **metric storage (GB-month)** and **query samples processed**, so control with scrape interval (30–60 s), dropped series, recording rules for dashboards, and bounded queries.

### Amazon Managed Grafana (AMG)

#### 6. Workspace, Authentication and Authorization
- An AMG **workspace** is a managed **Grafana** instance (versions maintained by AWS, Standard or **Enterprise plugins** license), accessed via URL with **IAM Identity Center (SSO)** or **SAML** (Okta/Entra ID), with roles **Admin / Editor / Viewer** assigned to users/groups (and Grafana teams/folders for fine-grained permissions). **Service accounts/tokens** are for automation (dashboards as code).
- **Permission type**: **service-managed** (AWS creates the roles to read the chosen data sources, simple) or **customer-managed** (your IAM role, for cross-account/custom access). Pricing is **per active editor/administrator and viewer** per month.

#### 7. Data Sources and Network Access
- Built-in data sources: **AMP (Prometheus)**, **CloudWatch** (metrics/logs), **X-Ray** (traces), **OpenSearch**, **Athena**, **Timestream**, **Redshift**, **IoT SiteWise**, plus third-party/Enterprise (Datadog, Splunk, Elastic, ServiceNow, etc.). AMP data source uses **SigV4 auth** with the workspace IAM role and **default region**.
- **Network access control**: restrict workspace access by **IP/prefix lists or VPCe**, and attach the workspace to a **VPC** (to reach private data sources such as an internal OpenSearch/Prometheus). Cross-account CloudWatch via **assumed roles** in each account.

#### 8. Dashboards, Alerting and Correlation
- **Dashboards** (panels, variables like `cluster`, `namespace`, `pod`, templating, annotations for deploys) built in the UI or **as code** (JSON provisioning, **Terraform `grafana` provider**, Grafonnet/Jsonnet, `grafana-operator`), organized in folders with permissions. Import community dashboards (Kubernetes cluster, node exporter, Golden Signals).
- **Grafana unified alerting**: **alert rules** (multi-dimensional, on any data source), **contact points** (SNS, Slack, PagerDuty, email, webhook), **notification policies** (routing/grouping/mute timings). **Correlations/Explore** link **metrics → logs → traces** (e.g., exemplars in Prometheus metrics open the X-Ray/trace view, **trace-to-logs** by trace ID).

### AWS X-Ray

#### 9. Traces, Segments, Subsegments and the Service Map
- A **trace** follows a request across services via a **trace ID** (`X-Amzn-Trace-Id`, or W3C `traceparent` with OTel), composed of **segments** (a service's work) and **subsegments** (downstream calls: DynamoDB, HTTP, SQL). The **service map** visualizes nodes/edges with request counts, latency and **error/fault/throttle** rates.
- **Annotations** (indexed key-values for **filtering/searching**, e.g., `customerTier=gold`) vs **metadata** (not indexed, extra debug data). **Filter expressions** (`responsetime > 2 and service("checkout")`) and **Groups** with CloudWatch metrics/alarms, and **Insights** detect anomalies.

#### 10. Sampling and Integrations
- **Sampling rules** decide which requests are traced (default **1 request/second + 5% of additional** per service), configurable by service/URL/method and with reservoir + fixed rate (central sampling via the X-Ray service), which controls cost and overhead.
- **Native integrations**: **Lambda (Active tracing)**, **API Gateway (stage tracing)**, **ALB** (adds the trace header), **SQS/SNS** (trace propagation), **ECS/EKS/EC2** via the **ADOT collector** (or the legacy X-Ray daemon). AWS recommends **OpenTelemetry instrumentation** (the X-Ray SDKs are in maintenance mode), and **CloudWatch Application Signals/Transaction Search** build on the same traces (spans indexed in CloudWatch Logs for search and analytics).

### OpenTelemetry and ADOT

#### 11. OpenTelemetry Concepts (API, SDK, Collector, OTLP)
- **OpenTelemetry** is the CNCF vendor-neutral standard for **telemetry generation and export**: **APIs/SDKs** per language, **semantic conventions** (standard attribute names like `http.request.method`, `service.name`), **OTLP** (gRPC/HTTP) protocol, and the **Collector**. Signals: **traces, metrics, logs** (and profiles in progress), sharing **resource attributes** (`service.name`, `k8s.pod.name`, `cloud.region`).
- **Instrumentation**: **automatic** (Java agent, Python, Node.js, .NET, Go eBPF/operator injection) and **manual** (custom spans/metrics). **Context propagation** (W3C Trace Context, baggage, X-Ray header) keeps traces connected across services/queues.

#### 12. ADOT Collector: Receivers, Processors, Exporters
- **ADOT** is **AWS-supported, security-patched distribution** of the OTel Collector with AWS components. Config pipelines: **receivers** (`otlp`, `prometheus`, `awsecscontainermetrics`, `awscontainerinsightreceiver`) → **processors** (`memory_limiter`, `batch`, `resourcedetection` (EC2/EKS/ECS), `attributes`, `filter`, `tail_sampling`) → **exporters** (`awsxray`, `prometheusremotewrite` + `sigv4auth`, `awsemf` (CloudWatch metrics via EMF), `awscloudwatchlogs`, `otlp` to other vendors).
- Because the backend is configured in the collector, you can **switch or dual-ship** to AMP/X-Ray/CloudWatch/Datadog **without changing application code**.

#### 13. Deploying ADOT on EKS, ECS and Lambda
- **EKS**: install the **`adot` EKS add-on** (needs **cert-manager**), which provides the OpenTelemetry **operator**, then deploy collectors using the **`OpenTelemetryCollector` CRD** in modes **Deployment (gateway)**, **DaemonSet (per-node agent)**, **StatefulSet (with Target Allocator for sharded Prometheus scraping)** or **sidecar**, with the **`Instrumentation` CRD** to auto-inject language agents via pod annotations (`instrumentation.opentelemetry.io/inject-java: "true"`). IAM via **Pod Identity/IRSA**.
- **ECS**: ADOT collector **sidecar** container (task role permissions), **Lambda**: the **ADOT Lambda layer** (managed collector extension) with `AWS_LAMBDA_EXEC_WRAPPER`, **EC2**: ADOT collector via systemd/SSM.

#### 14. Telemetry Architecture Patterns and Sampling
- **Agent + gateway**: DaemonSet collectors (low overhead, local buffering, k8s metadata enrichment) forward to a **central gateway collector** (HA Deployment behind a Service) that does batching, **tail-based sampling** (keep errors/slow traces), filtering and fan-out to AMP/X-Ray/CloudWatch. **Head sampling** (decide at the start, cheap) vs **tail sampling** (decide after the trace completes, smarter but needs to buffer spans and route by trace ID).
- Reliability: `memory_limiter` + `batch`, **sending queues/retries**, resource limits, horizontal scaling (Target Allocator for Prometheus scrape sharding), and monitor the collector's own metrics (`otelcol_*`, dropped spans/points).

#### 15. Observability Practices: SLOs, Correlation and Governance
- Instrument **RED metrics** (rate, errors, duration) per service and **USE** per resource, define **SLIs via recording rules** (`sum(rate(http_requests_total{code!~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`), and **multi-window, multi-burn-rate alert rules** for SLOs (tools such as **Sloth/Pyrra** generate them). Add `trace_id` to structured logs and **exemplars** to metrics for **metrics → traces → logs** navigation.
- Governance: standard resource attributes/labels (`service`, `env`, `team`, `version`), **cardinality budgets**, retention tiers, dashboards/alerts/rules as code with PR review, and ownership/runbook annotations on alerts.

---

## Interview Questions – Product-Company Mindset

**Q1. Design a monitoring stack for a multi-cluster EKS platform using AWS-managed services.**
**A:** In each cluster run **ADOT/Prometheus-agent collectors** (or the **AMP managed scraper**) scraping kube-state-metrics, node-exporter, cAdvisor, CoreDNS and app `ServiceMonitor`s, and **remote-write** to an **AMP workspace** per environment (labels `cluster`, `env`). Run **recording and alerting rules** in AMP and route alerts through AMP Alertmanager/SNS (PagerDuty/Slack), visualize in **AMG** (SSO, folders by team) with CloudWatch and X-Ray data sources, ship traces with the ADOT collector to **X-Ray**, and send logs via Fluent Bit to **CloudWatch Logs/OpenSearch**. Everything is IaC (Terraform/Helm), with SLO dashboards and burn-rate alerts, **cardinality limits** and cost monitoring.

**Q2. How do you create an AMP workspace and connect Prometheus to it? Step by step.**
**A:** **Amazon Managed Service for Prometheus → Create workspace** → enter an **alias** (`prod-eks`) → **Create workspace**, then copy the **Remote write URL** and **Query URL**. Create an **IAM role** (Pod Identity or IRSA) for the collector with `aps:RemoteWrite`. Deploy the collector, e.g., Prometheus in agent mode via Helm: `remoteWrite: - url: https://aps-workspaces.<region>.amazonaws.com/workspaces/<ws-id>/api/v1/remote_write` with `sigv4: { region: <region> }` and `queue_config` tuned, plus the **external label** `cluster: prod-eks`. Or use the EKS console **Observability → Add scraper** (managed collector) pointing to the workspace. Verify with a PromQL `up` query in AMG.

**Q3. How do you set up Amazon Managed Grafana with SSO and an AMP data source? Click by click.**
**A:** **Amazon Managed Grafana → Create workspace** → name → **Authentication access: AWS IAM Identity Center** (or SAML) → **Permission type: Service managed** → **Data sources: select Amazon Managed Service for Prometheus, CloudWatch, X-Ray** → **Notification channels: Amazon SNS** → **Create workspace**. Open the workspace → **Configure users → Assign new user or group → Make admin** (Editor/Viewer for others). Sign in at the workspace URL → **Connections → Data sources → Add data source → Prometheus** → URL = the AMP **query endpoint** (without `/api/v1/query`), **Auth: SigV4 auth** (default region, role from the workspace) → **Save & test**. Then **Dashboards → Import** a Kubernetes dashboard, and set folder permissions per team.

**Q4. How do you implement distributed tracing with OpenTelemetry and X-Ray on EKS?**
**A:** Install the **ADOT add-on** (EKS → Add-ons; cert-manager first), deploy an **`OpenTelemetryCollector`** (receiver `otlp`, processors `memory_limiter`, `batch`, `resourcedetection`, exporter **`awsxray`**) with Pod Identity role permissions (`xray:PutTraceSegments`, `PutTelemetryRecords`), and an **`Instrumentation`** resource, then annotate the workloads (`instrumentation.opentelemetry.io/inject-java: "true"`) for **auto-instrumentation** or add the OTel SDK manually. Configure the sampling (e.g., 10% head sampling plus tail sampling for errors/slow requests in a gateway collector) and **propagate context** (W3C + X-Ray) across HTTP and queues. View in **CloudWatch/X-Ray → Trace Map**, search by annotation, and add `trace_id` to logs for correlation.

**Q5. Your Prometheus/AMP cost is growing fast and queries are slow. What do you do?**
**A:** Diagnose **active series and ingestion rate** per metric/label (`topk(20, count by (__name__)({__name__=~".+"}))`), find **high-cardinality labels** (pod names with churn, user IDs, URLs) and drop or aggregate them using `metric_relabel_configs`/`labeldrop`/`keep`, increase the **scrape interval** (15 s → 30–60 s) for non-critical targets, remove unused exporters/metrics (Kubernetes histogram buckets), and use **recording rules** so that dashboards query pre-aggregated series rather than raw high-cardinality data. Limit dashboard time ranges/step, set per-team workspaces/quotas for cost attribution, and review retention. Add **alerts on active series growth** and use ADOT/collector filters to enforce a label allow-list.

**Q6. How do you create alerting from AMP? Rule groups and notification routing.**
**A:** In **AMP → select the workspace → Rules management → Add namespace** (upload YAML with `groups: - name: slo rules: - alert: HighErrorRate expr: sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.02 for: 10m labels: {severity: page} annotations: {runbook: ...}`) and **recording rules** for SLIs. Then **Alert manager → Add definition**: `route` (group_by `alertname, cluster`, severity matchers), `receivers: - name: pager sns_configs: - topic_arn: arn:aws:sns:...` (the SNS topic policy allowing `aps.amazonaws.com`), `inhibit_rules` (suppress warnings when critical fires). SNS forwards to PagerDuty/Slack through Chatbot/Lambda. Alternatively, create **Grafana alert rules** with contact points when you need multi-source alerts.

**Q7. Explain head vs tail sampling and how you choose the strategy.**
**A:** **Head sampling** decides at the root span (e.g., probabilistic 5%), which is cheap and simple but may **miss rare errors/slow requests**. **Tail sampling** (collector `tail_sampling` processor) buffers all spans of a trace, then decides with policies (**keep 100% of errors, latency > 2 s, specific tenants; sample 5% of the rest**), giving higher value traces at the cost of **memory and the need to route all spans of a trace to the same collector** (trace-ID load balancing exporter in front of a gateway tier). Typical production: head sampling for baseline volume control plus tail sampling in the gateway for errors/latency, and per-service rules tuned by cost and debugging needs.

**Q8. How do you correlate metrics, logs and traces during an incident?**
**A:** Standardize **resource attributes** (`service.name`, `env`, `version`, `k8s.*`) and inject **`trace_id`/`span_id` into structured logs** (OTel logging instrumentation). Enable **exemplars** on latency histograms so a p99 spike links to a sample trace. In Grafana: start at the SLO/RED dashboard (AMP), click a spike → **Explore the trace** (X-Ray data source via exemplar/trace ID) → **jump to logs** (CloudWatch Logs Insights query by `trace_id`). Also overlay **deploy annotations** (CodeDeploy/GitHub events), and use X-Ray **service map/Insights** to find the failing dependency. Document this flow in the runbooks.

**Q9. AMP shows no data for a service, or `remote_write` fails with 403/429. How do you troubleshoot?**
**A:** **No data**: check the **ServiceMonitor/PodMonitor selectors and labels** match the Prometheus/collector config (`serviceMonitorSelector`), the scrape target page (`/targets`) for errors (network policies, SG, wrong port/path), relabeling dropping series, and the metric name/labels in PromQL. **403**: the collector's IAM role lacks `aps:RemoteWrite` on the workspace ARN, wrong region/SigV4 config, Pod Identity/IRSA association missing, or VPC endpoint policy blocking. **429/limits**: ingestion rate or active-series limits (check `prometheus_remote_storage_*` metrics, AMP CloudWatch usage metrics), so reduce cardinality or request a quota increase. **Backpressure**: tune `queue_config` (capacity, `max_shards`) and monitor `prometheus_remote_storage_samples_pending`.

**Q10. How do you manage Grafana dashboards and alerts as code across teams?**
**A:** Store dashboards as **JSON/Jsonnet** in Git (one folder per team/service), and provision them via the **Terraform `grafana` provider** (`grafana_dashboard`, `grafana_folder`, `grafana_rule_group`, `grafana_contact_point`) using an AMG **service account token**, or `grafana-operator`/Helm. PR review checks (lint with `mixtool`/`dashboard-linter`), dashboard variables (cluster/namespace) for reuse, and **templates/golden dashboards** (RED/USE, Kubernetes, Kafka). Restrict UI editing in prod (read-only folders, Editors only in sandbox), version via Git tags, and tie each alert rule to an owner and runbook. This avoids "snowflake dashboards" and makes disaster recovery trivial.

**Q11. AMP vs CloudWatch vs self-managed Prometheus (Thanos/Mimir): how do you choose?**
**A:** **CloudWatch**: great for **AWS service metrics, alarms-to-automation and logs**, weaker on high-cardinality Kubernetes/application metrics and PromQL. **AMP**: **managed Prometheus with PromQL, ecosystem compatibility and no storage/HA operations**, scaling to large series counts, billed per sample/storage/query. **Self-managed Prometheus + Thanos/Mimir/Cortex**: maximum control and potentially lower unit cost at massive scale, but a heavy **operational burden** (HA, compaction, upgrades). Most product teams choose **AMP + AMG + ADOT** for EKS and keep **CloudWatch for AWS-native signals**, with OTel keeping them portable.

**Q12. How do you migrate from X-Ray SDKs/agents to OpenTelemetry without losing visibility?**
**A:** Run the **ADOT collector** next to the existing X-Ray daemon (gateway/DaemonSet) exporting to **X-Ray (`awsxray` exporter)**, then migrate services incrementally: replace the **X-Ray SDK with OTel SDK/auto-instrumentation** (Java agent/Python/Node), configure the **X-Ray propagator** (`xray` plus `tracecontext`) so traces stay connected between migrated and legacy services, keep sampling parity (X-Ray sampling rules → collector sampler/tail sampling), validate service maps and latency in X-Ray, then retire the daemon. For Lambda switch to the **ADOT Lambda layer** (or Application Signals). The benefit is vendor neutrality (add AMP/Grafana/Datadog exporters later) with no app re-instrumentation.
