# 27. Container Insights and Managed Prometheus / Grafana

## Main Service – Kubernetes Observability on Azure
For AKS, Azure splits observability into complementary pieces:
- **Container Insights** collects **logs, events and inventory** (stdout/stderr, Kubernetes events, pod/node inventory) into a Log Analytics workspace using the **Azure Monitor Agent**.
- **Azure Monitor managed service for Prometheus** collects **metrics** (kubelet, cAdvisor, node-exporter, kube-state-metrics and your app `/metrics`) into an **Azure Monitor workspace**, queried with **PromQL**, with **Prometheus rule groups** for recording and alerting.
- **Azure Managed Grafana** provides **dashboards** over Prometheus, Azure Monitor and Log Analytics.

Together with **Application Insights/OpenTelemetry** (traces, note #26) and **control-plane logs** (note #9), they cover the **metrics + logs + traces** triad. The modern recommendation is: **metrics → Managed Prometheus + Grafana, logs → Container Insights (ContainerLogV2), traces → OpenTelemetry/Application Insights**.

---

## Entities and Sub-Entities

### 1. Container Insights (Logs, Events and Inventory)
- Deploys the **`ama-logs` DaemonSet** (per node) and **`ama-logs-rs` ReplicaSet** in `kube-system`, configured by a **Data Collection Rule (DCR)** and the optional **ConfigMap `container-azm-ms-agentconfig`**. Tables: **`ContainerLogV2`** (the current log schema with pod, namespace, container, source stream), **`KubePodInventory`, `KubeNodeInventory`, `KubeEvents`, `KubeServices`, `KubePVInventory`, `InsightsMetrics`, `Perf`**, and node **`Syslog`** (optional).
- The **portal experience**: Cluster, Nodes, Controllers, Containers and Deployments views, **Reports/Workbooks**, and **Live data** (live container logs, events and pod metrics without ingesting them). The **Basic logs plan** can be applied to `ContainerLogV2` for low-cost high-volume logs.

### 2. Cost and Data Collection Settings (Container Insights)
- **Presets** (in the enable wizard): **Standard**, **Cost-optimized** (longer collection interval, fewer streams), **Syslog**, **Logs and Events** and **Custom**. Settings: **collection interval**, **namespace filtering**, **which streams** (`ContainerLogV2`, `KubeEvents`, `KubePodInventory`...), and **Syslog** on/off.
- The **ConfigMap** controls fine-grained behavior: enable or exclude **stdout/stderr per namespace**, set `containerlog_schema_version = "v2"`, environment-variable collection, and **annotation-based filtering**. Logs are usually the **largest cost** on AKS, so tune them early.

### 3. Azure Monitor Workspace and Managed Prometheus
- An **Azure Monitor workspace (AMW)** is the dedicated store for **Prometheus metrics** (separate from Log Analytics), with **18 months** of retention by default, queried via **PromQL** (Grafana, the Portal's Metrics experience, API). Billing is based on **samples ingested** and **samples queried**.
- On the cluster, the **metrics add-on** deploys **`ama-metrics`** (ReplicaSet for service scrapes), **`ama-metrics-node`** (DaemonSet for node-local targets) and **kube-state-metrics**. A **DCR/DCE** per workspace handles ingestion. **Default targets**: kubelet, cAdvisor, node-exporter, kube-state-metrics (and optionally CoreDNS, kube-proxy, API server, control plane metrics).

### 4. Scrape Configuration: Settings, PodMonitor and ServiceMonitor
- **`ama-metrics-settings-configmap`** (enable or disable default targets, **keep lists** of metrics, scrape interval (default 30 s), **minimal ingestion profile** (on by default to cut cost)), **`ama-metrics-prometheus-config`** (custom Prometheus scrape configs), and the **PodMonitor / ServiceMonitor CRDs** (API group `azmonitoring.coreos.com/v1`) for Kubernetes-native discovery of your apps' `/metrics`.
- Example PodMonitor:
```yaml
apiVersion: azmonitoring.coreos.com/v1
kind: PodMonitor
metadata: { name: payments-api, namespace: payments }
spec:
  selector: { matchLabels: { app: payments-api } }
  podMetricsEndpoints:
    - port: metrics
      path: /metrics
      interval: 30s
```
- **Cardinality control**: avoid unbounded labels (user IDs, URLs with IDs), use `metricRelabelings` to drop labels/metrics, and keep lists for infrastructure metrics.

### 5. Prometheus Rule Groups (Recording and Alert Rules)
- **Rule groups** are Azure resources (`Microsoft.AlertsManagement/prometheusRuleGroups`) scoped to an AMW (and optionally a cluster) with **recording rules** (precompute expensive PromQL, such as SLI ratios) and **alert rules** (PromQL expression + `for` duration + severity + **action groups**). Alerts appear in Azure Monitor Alerts and use the same action groups as other alerts.
- **Recommended alert rules** (community Kubernetes mixin-style) can be enabled with one click: KubePodCrashLooping, KubePodNotReady, KubeNodeNotReady, KubeDeploymentReplicasMismatch, CPU/memory over-commit, PVC filling, KubeletTooManyPods, and more.

### 6. Azure Managed Grafana
- A managed **Grafana** instance with **Entra ID SSO**, **RBAC** (Grafana Admin/Editor/Viewer Azure roles), a **system-assigned managed identity** that reads data sources, **private endpoints**, optional **zone redundancy**, and **prebuilt AKS dashboards** (Kubernetes / Compute Resources: Cluster, Namespace (Pods), Workload, Node (Pods), Node Exporter, API server, CoreDNS).
- **Data sources** are preconfigured for **Azure Monitor (metrics, logs, Resource Graph)** and **Managed Prometheus** (link the Grafana to the AMW). The Grafana identity needs **Monitoring Reader** (subscriptions) and **Monitoring Data Reader** (AMW). Dashboards can be provisioned as code (JSON, Terraform `grafana` provider, API).

### 7. Key Metrics and PromQL Patterns
- **Pod/container**: `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`, **CPU throttling** (`container_cpu_cfs_throttled_periods_total`), `kube_pod_container_status_restarts_total`, OOMKilled (`kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}`), `kube_pod_status_phase`.
- **Node/cluster**: `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `kube_node_status_condition`, `kubelet_volume_stats_used_bytes`, `kube_deployment_status_replicas_unavailable`, **HPA** (`kube_horizontalpodautoscaler_status_desired_replicas` vs max). **Control plane**: `apiserver_request_duration_seconds`, `apiserver_request_total` (control plane metrics in Managed Prometheus), CoreDNS latency. **Ingress/app**: `nginx_ingress_controller_requests` and your RED metrics.

### 8. Control-Plane and Node-Level Observability
- **Control plane logs** via diagnostic settings (`kube-apiserver`, `kube-audit-admin`, `kube-controller-manager`, `kube-scheduler`, `cluster-autoscaler`, `guard`) to Log Analytics (note #9, #25). Use **`kube-audit-admin`** (excludes noisy reads) for cost, and the Resource-specific destination table.
- **Node problems**: node conditions (`MemoryPressure`, `DiskPressure`, `PIDPressure`, `NotReady`), kernel logs via **Syslog**, VMSS instance health, and the AKS **Diagnose and solve problems** blade.

### 9. Alert Design and SLOs on Kubernetes
- Alert on **symptoms** (error ratio, latency, saturation of user-facing services) and use **cause alerts** (crashloops, node pressure, PVC full, HPA at max, DNS failures) for diagnostics or low-severity routing. **Multi-window, multi-burn-rate SLO alerts** use **recording rules** (e.g., 5m/1h/6h error ratios) and fire when the error budget burns too fast.
- **Kubernetes context** matters: use **namespace, workload and team labels** to route alerts to the owning team, and add **runbook annotations**.

---

## Useful Queries
- KQL, errors in a namespace: `ContainerLogV2 | where TimeGenerated > ago(30m) and PodNamespace == "payments" and LogMessage has "error" | project TimeGenerated, PodName, ContainerName, LogMessage | order by TimeGenerated desc`
- KQL, restarts and warnings: `KubeEvents | where TimeGenerated > ago(1h) and Reason in ("BackOff","Failed","Evicted","FailedScheduling") | summarize count() by Namespace, Name, Reason`
- PromQL, CPU by pod: `sum(rate(container_cpu_usage_seconds_total{namespace="payments",container!=""}[5m])) by (pod)`
- PromQL, memory vs limit: `max(container_memory_working_set_bytes{container!=""}) by (namespace,pod) / max(kube_pod_container_resource_limits{resource="memory"}) by (namespace,pod)`
- PromQL, CPU throttling: `sum(rate(container_cpu_cfs_throttled_periods_total[5m])) by (pod) / sum(rate(container_cpu_cfs_periods_total[5m])) by (pod)`
- PromQL, crashlooping: `increase(kube_pod_container_status_restarts_total[15m]) > 3`
- PromQL, ingress 5xx ratio: `sum(rate(nginx_ingress_controller_requests{status=~"5.."}[5m])) / sum(rate(nginx_ingress_controller_requests[5m]))`

---

## Interview Questions – Product-Company Mindset

**Q1. Describe the observability stack for AKS on Azure and what each piece answers.**
**A:** **Managed Prometheus + Grafana** answers "**how healthy and saturated is it right now and over time?**" (cluster, node, pod and app metrics, with PromQL alerts and SLO burn rates). **Container Insights (ContainerLogV2/KubeEvents)** answers "**what happened?**" (application logs, Kubernetes events, inventory). **Application Insights/OpenTelemetry** answers "**which request and dependency was slow or failing?**" (distributed traces). **Control-plane logs/audit** answer "**who changed or called what in the cluster?**". Alerts go through **Azure Monitor action groups** to on-call, and everything is deployed as **IaC** with consistent labels (cluster, namespace, team). A strong answer also names the investigation flow: alert → Grafana → traces → logs → events/audit.

**Q2. How do you enable full monitoring on an existing AKS cluster? Step by step.**
**A:** Open the cluster → **Monitoring → Insights → Configure monitoring**. Tick **Enable Prometheus metrics** (choose or create an **Azure Monitor workspace**), **Enable Grafana** (choose or create an **Azure Managed Grafana**), **Enable Container logs** (choose a **Log Analytics workspace** and the **cost preset**, e.g., Cost-optimized, with **ContainerLogV2**), and **Enable recommended alert rules** → **Configure**. The add-ons roll out `ama-metrics`/`ama-logs` pods. Verify: `kubectl get pods -n kube-system | grep ama`, the cluster's **Insights** blade, and Grafana's **Kubernetes / Compute Resources** dashboards. The CLI equivalent is `az aks update --enable-azure-monitor-metrics --azure-monitor-workspace-resource-id <id> --grafana-resource-id <id>` plus `az aks enable-addons -a monitoring`.

**Q3. Create a crash-loop alert using Prometheus rules. Step by step.**
**A:** Open **AKS → Monitoring → Alerts → Set up recommended alert rules** and enable **KubePodCrashLooping** (a fast path), or for a custom rule go to the **Azure Monitor workspace → Settings → Rule groups → + Create**: Name, **Cluster name**, Scope, then **+ Add rule → Alert**: Name, **PromQL** `increase(kube_pod_container_status_restarts_total{namespace="payments"}[15m]) > 3`, **For: 5m**, **Severity 2**, **Action group**, annotations (summary/runbook URL) → **Create**. Add a **recording rule** if you reuse expensive queries. Validate by deploying a crashing test pod, and confirm the alert in **Monitor → Alerts**. Manage the rule group through Bicep/Terraform (`Microsoft.AlertsManagement/prometheusRuleGroups`), with severity and routing by namespace label.

**Q4. How do you set up Managed Grafana with proper access and dashboards? Step by step.**
**A:** Search **"Azure Managed Grafana" → + Create**: Subscription, RG, Name, Region, **Pricing plan: Standard**, zone redundancy, **Networking** (private endpoint if needed), **Permission** (include yourself as **Grafana Admin**, **system-assigned identity** with **Monitoring Reader** on the subscription) → **Review + create**. Link the **Azure Monitor workspace** (AMW → Overview → **Linked Grafana workspaces**) so Managed Prometheus appears as a data source. Give teams roles under **Access control (IAM)**: **Grafana Viewer/Editor** (Entra groups). Open the **Endpoint URL**, browse the prebuilt **Azure Managed Prometheus** folder, or **Dashboards → New → Import** (a Grafana.com ID or JSON) and pick the Prometheus data source. For production, keep dashboards in Git (JSON) and provision them through CI/CD so changes are reviewed.

**Q5. How do you monitor your own application's metrics on AKS, and how do you control cardinality?**
**A:** Expose **Prometheus-format metrics** at `/metrics` (client libraries or OpenTelemetry), name the port in the container, and create a **PodMonitor/ServiceMonitor** (`azmonitoring.coreos.com/v1`) selecting the pods, then `kubectl apply`. The `ama-metrics` pods start scraping, and the metrics are queryable in Grafana (`up{job="payments/payments-api"}`). To control **cardinality** (the main cost and stability risk): never use unbounded label values (user ID, full URL path, request ID), normalize routes (`/orders/{id}`), use `metricRelabelings` to drop heavy metrics/labels, increase the scrape interval for low-value targets, and review **active time series per metric** regularly. Set RED metrics (rate, errors, duration histograms) as a standard for every service.

**Q6. Container Insights logs are very expensive. How do you cut cost?**
**A:** Find the volume: `ContainerLogV2 | summarize GB=sum(_BilledSize)/1e9 by PodNamespace, PodName | top 10 by GB`. Then: use the **Cost-optimized preset**, **exclude noisy namespaces** (kube-system, gatekeeper, monitoring) in the **`container-azm-ms-agentconfig` ConfigMap**, disable **stderr/stdout** where not needed, turn off unused streams (KubeEvents scope, `KubePodInventory` frequency), and switch `ContainerLogV2` to the **Basic logs plan** (cheap ingestion for high-volume logs, limited KQL) with a **short retention + archive**. Fix the **applications** (lower log levels, no debug in production, structured logs, sampling of repetitive errors). Move metrics from `InsightsMetrics`/`Perf` to **Managed Prometheus**, which is cheaper and better for metrics.

**Q7. A service in AKS is slow and pods restart. Walk me through diagnosis with these tools.**
**A:** Start in **Grafana (Kubernetes / Compute Resources / Namespace (Pods))**: check **CPU vs requests/limits and throttling**, memory working set vs limit (OOM risk), restarts, and HPA behaviour. Run PromQL for `container_cpu_cfs_throttled_*` and `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}`. Then **KubeEvents** for `OOMKilling/BackOff/FailedScheduling/Evicted`, and **ContainerLogV2** for the app errors around the restart time. Use **Application Insights** traces to see slow dependencies, and check **node pressure** and autoscaler events. Typical fixes: raise memory limits or fix the leak, remove CPU limits or raise them to avoid throttling, tune probes, scale out/add nodes, and fix the slow dependency.

**Q8. How do you implement SLO-based monitoring for services on AKS?**
**A:** Define SLIs from **ingress/mesh or app metrics** (success ratio = non-5xx / total, latency = histogram buckets under a threshold). Create **recording rules** in a Prometheus rule group (`job:slo_errors_per_request:ratio_rate5m`, `...1h`, `...6h`) and **multi-window, multi-burn-rate alerts** (e.g., page when the 5m and 1h windows both burn the budget at 14× rate, ticket on 6h/3d windows at 1×–6×). Add **Grafana SLO dashboards** (error budget remaining, burn rate), route alerts by **team/service labels**, and link runbooks. Review SLOs monthly, and use the error budget to decide release pace versus reliability work.

**Q9. How do you monitor the AKS control plane and detect cluster-level issues?**
**A:** Enable **diagnostic settings** on the cluster (**Monitoring → Diagnostic settings → + Add**): `kube-apiserver`, **`kube-audit-admin`**, `kube-controller-manager`, `kube-scheduler`, `cluster-autoscaler` → Log Analytics (resource-specific table), and turn on the **control plane metrics** in Managed Prometheus (API server request rate/latency/errors, etcd-related, admission webhook duration). Alert on **API server 5xx or high latency**, failing admission webhooks (they can block deployments), autoscaler failures (`FailedScaleUp`), certificate/expiry events, and audit anomalies (new cluster-admin bindings, exec into pods). Use **Defender for Containers** for threat signals and the **AKS Diagnose and solve problems** blade for platform issues.

**Q10. How do you design observability for many clusters and teams?**
**A:** Use a **central Azure Monitor workspace per environment/region** (or per business unit if limits or isolation demand) and one **Managed Grafana** as a single pane with **Entra group RBAC** and **folders per team**, and add a **`cluster` label** on every metric to query across clusters. Logs go to **regional Log Analytics workspaces** with table-level retention. Enforce everything by **IaC + Azure Policy** (the monitoring add-ons, DCR associations and recommended alerts are applied when a cluster is created), publish **standard dashboards and alert baselines**, and let teams add service-specific rules in their repo. Track **ingestion cost per cluster/namespace** and apply quotas through scrape filters and log exclusions.

**Q11. Managed Prometheus vs self-hosted kube-prometheus-stack/Thanos vs a SaaS like Datadog: how do you choose?**
**A:** **Managed Prometheus** removes operating Prometheus (HA, storage, scaling, upgrades), integrates with **Azure identity, RBAC, Alerts/action groups and Grafana**, retains 18 months, and uses standard PromQL/CRDs, so it is the default on Azure. **Self-hosted** (kube-prometheus-stack, Thanos/Mimir) gives maximum control and portability (multi-cloud) but costs engineering time for scale, retention and upgrades. **SaaS (Datadog, New Relic, Grafana Cloud)** gives a unified APM/logs/metrics product and faster adoption with higher per-host/volume cost and data-egress considerations. Decide by **team capacity, multi-cloud needs, compliance and cost per series/host**, and keep the app side vendor-neutral with **OpenTelemetry/Prometheus formats**.

**Q12. Metrics or logs are missing from the AKS monitoring setup. How do you troubleshoot?**
**A:** Check the add-ons: `kubectl get pods -n kube-system | grep -E "ama-logs|ama-metrics"` (all Running, not OOM-restarting), then pod logs (`kubectl logs ama-metrics-xxxxx -n kube-system -c prometheus-collector` and `ama-logs`) for config parse errors. Verify the **DCR/DCE associations** on the cluster (**Insights → Configure monitoring** or the DCR resource), that **ConfigMaps** are valid (`ama-metrics-settings-configmap`, `container-azm-ms-agentconfig`), **network/firewall egress** to Monitor endpoints (or AMPLS DNS), workspace **daily cap/quota**, and **RBAC for Grafana** (`Monitoring Data Reader` on the AMW, data source linked). For a missing app target, check the **PodMonitor selector/port name** and `up` metrics in Grafana. Restart the collector pods after config changes, and wait for ingestion latency.
