# 25. Azure Monitor

## Main Service – Azure Monitor
Azure Monitor is Azure's **unified observability platform**: it **collects, stores, analyzes and acts on telemetry** from Azure resources, applications, guest operating systems, containers and on-prem/multicloud workloads. Data lands in a few stores: **Metrics** (numeric time series, near real time), **Logs** (Log Analytics workspaces, queried with **KQL**), **Traces/Application telemetry** (Application Insights, note #26) and **Changes**. On top of the data sit **Alerts** (with **Action Groups**), **Autoscale**, **Workbooks/Dashboards/Grafana**, and **Insights** (VM, container, storage, network and more). The senior-engineer view is design-oriented: **what to collect, where to send it, how long to keep it, how to alert without noise, and how to keep cost under control**, all defined as code.

---

## Entities and Sub-Entities

### 1. Metrics
- **Platform metrics** are collected automatically and for free for most Azure resources (CPU %, requests, latency), at about **1-minute granularity**, retained **93 days**, and organized by **namespace, metric name and dimensions** (e.g., split by instance or status code). Aggregations: Average, Min, Max, Sum, Count.
- **Custom metrics** (from apps/agents/SDK/OpenTelemetry), **guest OS metrics** (via Azure Monitor Agent), and **Prometheus metrics** (Azure Monitor workspace with managed Prometheus, PromQL, note #27). **Metrics Explorer** charts, filters and splits metrics, and can create alerts or pin to dashboards.

### 2. Logs and the Log Analytics Workspace
- A **Log Analytics workspace** is the log store (tables, **KQL** queries, RBAC, retention, cost). Log types: **Activity Log** (subscription-level control-plane events, 90 days, note #1), **Resource logs** (data-plane logs per service, only after a diagnostic setting), **Entra ID logs**, **guest OS/application logs**, and **Application Insights** telemetry (workspace-based).
- **Table plans**: **Analytics** (full KQL, alerting), **Basic** (cheap, limited KQL, shorter interactive retention) and **Auxiliary** (low-cost long-term, rarely queried). **Retention**: interactive (default 30 days, up to 730) plus **long-term retention** (up to 12 years). **Commitment tiers** lower the per-GB price, and a **daily cap** limits ingestion.
- **Workspace design**: central platform workspace(s) per region/compliance boundary, **RBAC modes** (workspace-context vs **resource-context** access) and **table-level RBAC** to limit who sees what.

### 3. Diagnostic Settings
- A per-resource (or per-subscription for the Activity Log) configuration that routes **resource logs and metrics** to destinations: **Log Analytics workspace, Storage account** (cheap archive), **Event Hubs** (streaming to SIEM/partners) and partner solutions. Up to 5 settings per resource.
- Prefer **resource-specific tables** (e.g., `AZFWApplicationRule`) over the single **AzureDiagnostics** table. Enforce at scale with **Azure Policy DeployIfNotExists** ("Deploy Diagnostic Settings for X to Log Analytics").

### 4. Azure Monitor Agent (AMA) and Data Collection Rules (DCR)
- **AMA** replaces the legacy Log Analytics (MMA) agent, installed as a VM/Arc extension (managed identity auth). **DCRs** define **what to collect** (Windows events, syslog, performance counters, text/JSON logs, IIS logs), **transformations** (ingestion-time KQL to filter columns/rows and cut cost) and **destinations**. A DCR is associated with machines (**DCR associations**).
- **Data Collection Endpoints (DCE)** support private link and the **Logs Ingestion API** for custom sources.

### 5. Alert Rules
- **Metric alerts**: **static or dynamic (ML-based) thresholds**, evaluated every 1 minute or more, near real time, multi-resource and dimension-aware, and stateful (auto-resolve). **Log search alerts**: a **KQL query** run on a schedule (1 min – 1 day) with a count/measure threshold, dimensions, and an optional auto-resolve.
- **Activity log alerts**: control-plane events (resource deleted, role assignment created) and **Service Health/Resource Health** alerts. **Prometheus alert rules**, **Smart detection** and **availability tests** (Application Insights). Each alert has a **severity (0 Critical – 4 Verbose)**, a monitor condition (Fired/Resolved) and a user response state (New/Acknowledged/Closed).

### 6. Action Groups and Alert Processing Rules
- An **action group** (a reusable, global resource) defines **who/what is notified**: Email, SMS, voice, push (Azure app), and **actions**: Azure Function, Logic App, Webhook/Secure Webhook, **ITSM** connector (ServiceNow), Automation Runbook, Event Hubs. Enable the **common alert schema** so one handler works for all alert types.
- **Alert processing rules** modify alerts at scale: **suppress notifications** during maintenance windows, add action groups for a scope (e.g., all prod resources), with one-time or recurring schedules, without editing each alert rule.

### 7. Autoscale
- **Autoscale settings** for VMSS, App Service plans, Cloud Services and some others: **rules** (metric-based like CPU or queue length, or **schedule-based**) with scale-out and scale-in thresholds, **cooldown**, instance **min/max/default**, and notifications. **Predictive autoscale** (VMSS) uses ML to pre-scale for cyclical load. Containers use **KEDA/HPA** (note #9, #12).
- Pitfalls: scale-out and scale-in thresholds too close (**flapping**), too short cooldown, metric lag, and scaling on a metric the app doesn't actually scale with.

### 8. Visualization and Analysis
- **Workbooks** (interactive reports mixing text, KQL, metrics, parameters, and links; templates in the gallery; shareable and code-defined), **Azure Dashboards** (tile-based), **Azure Managed Grafana** (for Prometheus and multi-source dashboards), and **Power BI** (export). **Logs** blade with the **KQL** query editor and saved queries/query packs.
- **Insights**: **VM insights** (performance and dependency map), **Container insights** (note #27), **Application Insights** (note #26), **Storage/Network/Cosmos DB/Key Vault insights**, plus **Change Analysis** (what changed before the incident) and **Service Health/Resource Health** (platform issues vs your resource).

### 9. Cost and Governance
- **Costs**: log ingestion per GB (the biggest driver), retention beyond the free period, alert rules (per rule/time series), custom metrics, Prometheus samples, and queries on Basic/Auxiliary tables. Controls: **DCR transformations**, **Basic/Auxiliary plans**, **commitment tiers**, **daily cap** (as a safety net), sampling, and avoiding verbose debug logging in production.
- **Governance**: Azure Policy for diagnostics and agents, tags on workspaces, RBAC at table level, **private link scopes (AMPLS)** for private ingestion/query, and **IaC** for rules.

---

## Useful KQL Starters
- Heartbeat gap: `Heartbeat | summarize LastHeartbeat=max(TimeGenerated) by Computer | where LastHeartbeat < ago(10m)`
- Control-plane deletes: `AzureActivity | where OperationNameValue endswith "DELETE" and ActivityStatusValue == "Success" | project TimeGenerated, Caller, ResourceId`
- App error rate: `requests | summarize total=count(), failed=countif(success == false) by bin(timestamp, 5m) | extend rate = failed * 100.0 / total`

---

## Interview Questions – Product-Company Mindset

**Q1. Explain Azure Monitor's architecture and when you use metrics vs logs.**
**A:** Sources (resources, apps, VMs, containers, Activity Log) flow into **stores**: **Metrics** (lightweight time series, 1-minute, near real time, 93 days) and **Logs** (Log Analytics, rich KQL, long retention, cross-resource joins), and on top are **alerts, autoscale, workbooks and insights**. Use **metrics for fast, cheap, threshold-based alerting and autoscale** (CPU, queue length, 5xx count) and **logs for investigation, correlation, auditing and complex conditions** (who deleted what, failed logins by IP). Many signals exist in both. The mature pattern: **alert on metrics/SLO signals** first and use **logs for diagnosis**, with only the logs you need.

**Q2. Design enterprise-wide logging and monitoring for 100+ subscriptions.**
**A:** Create a **platform subscription** with central **Log Analytics workspaces** (per region or compliance boundary, plus a separate **Sentinel** workspace if SOC separation is needed), enforce **diagnostic settings and AMA/DCR through Azure Policy (DINE)** at the management group, and route the **Activity Log** of every subscription to the central workspace. Use **resource-context RBAC and table-level RBAC** so app teams see only their resources, set **retention by table** (e.g., 90 days interactive, 1–7 years archived for audit tables), and apply **DCR transformations** to drop noise. Provide **standard alert baselines and workbook templates** through IaC modules, and track ingestion cost per team via tags/`_BilledSize`.

**Q3. How do you create a Log Analytics workspace and enable diagnostics? Step by step.**
**A:** Search **"Log Analytics workspaces" → + Create** → Subscription, RG, **Name**, **Region** (same region as workloads when possible) → **Review + create**. Then set **Settings → Usage and estimated costs** (pricing tier/commitment, **Daily cap**), **Tables → Manage table** (retention, plan), and **Access control mode**. For a resource (e.g., a Key Vault): **Monitoring → Diagnostic settings → + Add diagnostic setting** → Name, tick **Audit logs** and **AllMetrics**, **Destination: Send to Log Analytics workspace** (**Destination table: Resource specific**) → **Save**. For the subscription Activity Log use **Monitor → Activity log → Export Activity Logs → Add diagnostic setting**. At scale, assign the **Policy initiative** that deploys these settings, with a remediation task for existing resources.

**Q4. Create a CPU alert with notifications. Step by step.**
**A:** First **Monitor → Alerts → Action groups → + Create**: Name, Display name, **Region: Global**, **Notifications** (Email/SMS/push, e.g., on-call), **Actions** (Webhook to PagerDuty or Logic App), enable the **common alert schema** → **Review + create**. Then **Monitor → Alerts → + Create → Alert rule**: **Scope** (VM/VMSS/App Service plan) → **Condition**: signal **Percentage CPU**, **Aggregation: Average**, **Threshold: Static > 80**, **Check every 1 min, Lookback 5 min** (or **Dynamic** threshold) → **Actions**: select the action group → **Details**: **Severity 2**, name, description, **Automatically resolve alerts** → **Review + create**. Test with the action group's **Test** button, and connect a runbook link in the description.

**Q5. How do you avoid alert fatigue and make alerts actionable?**
**A:** Alert on **symptoms tied to SLOs** (error rate, latency, availability, with **burn-rate** alerts over multiple windows), not on every resource metric. Every alert needs an **owner, severity, runbook link and clear action**, or it is deleted. Use **dynamic thresholds** for seasonal metrics, **multi-resource and dimension alerts** to avoid rule sprawl, **alert processing rules** to suppress during maintenance and route by tag, and auto-resolve. Page only for **customer-impacting Sev0/1**, send the rest to tickets/Teams, review the alert noise monthly (top firing rules), and tune or remove. Track **alerts per on-call shift** and time-to-acknowledge as team health metrics.

**Q6. How do you create a log search alert, and what are its pitfalls? Step by step.**
**A:** **Monitor → Alerts → + Create → Alert rule → Scope** (the Log Analytics workspace) → **Condition → Custom log search**: paste KQL (e.g., `AppExceptions | summarize count() by bin(TimeGenerated, 5m)`), choose **Measurement** (Table rows or aggregated value) and **Split by dimensions**, **Alert logic** (operator/threshold/number of violations), **Frequency 5 min, Lookback 5–15 min** → **Actions** (group) → **Details** (severity, auto-resolve) → **Create**. Pitfalls: **ingestion latency** (use lookback ≥ latency + frequency, and `ingestion_time()` for accuracy), cost per rule and per evaluation, expensive queries, missed data when the workspace is throttled/capped, and needing a **managed identity** with Reader on cross-workspace queries. Prefer metric alerts when the data is available as metrics (faster and cheaper).

**Q7. How do you configure autoscale properly? Step by step, and what goes wrong?**
**A:** Open the resource (App Service plan/VMSS) → **Settings → Scaling (Scale out)** → **Custom autoscale** → **Scale based on a metric** → **+ Add a rule**: Metric **CPU Percentage**, **Average, over 10 min, > 70 → Increase count by 1 (or 20%), cool down 5 min**; add a **scale-in rule**: **< 30 → Decrease by 1, cool down 10 min**. Set **Instance limits** (min 3 for zone spread, max 20, default 3), optionally a **schedule profile**, and enable **notifications** → **Save**. Problems: **flapping** (thresholds too close), a cooldown too short, scaling on CPU while the app is I/O or queue bound (use queue length or requests per instance), slow startup, and not testing with load. Watch **Autoscale run history** in the Activity Log.

**Q8. Logs or metrics are missing in Log Analytics. How do you troubleshoot?**
**A:** Check the **source path**: is there a **diagnostic setting** for that resource with the right categories and destination? For VMs/Arc, is **AMA installed and healthy** and the **DCR associated** (Heartbeat table, `az monitor data-collection rule association list`)? Then check the **destination**: wrong workspace/region, **daily cap reached** (ingestion stopped), table **retention/plan** (Basic tables aren't queryable like Analytics), **DCR transformation** dropping rows, private-link/AMPLS settings blocking ingestion, and **permissions** (RBAC mode, resource-context access, table-level RBAC). Allow for **ingestion latency** (minutes), and verify with `Usage | where TimeGenerated > ago(1d) | summarize sum(Quantity) by DataType`. Use the **Workspace Insights/Health** blade and the `_LogOperation` table for ingestion errors.

**Q9. Log Analytics cost is exploding. How do you bring it down?**
**A:** First find the biggest tables: `Usage | where IsBillable | summarize GB=sum(Quantity)/1024 by DataType | top 10 by GB`. Then **stop collecting what you don't use**: **DCR transformations** to drop noisy rows/columns (`| where severity >= 3`), reduce verbose debug/diagnostic categories, filter Windows/syslog events, move high-volume low-value tables to **Basic/Auxiliary plans**, lower app log levels and **sampling** in Application Insights, set shorter interactive retention with **archive** for compliance, buy a **commitment tier** when steady volume is above ~100 GB/day, keep a **daily cap** as a safety net on non-prod, and split noisy dev workspaces from prod. Charge teams back by resource tag (`_ResourceId`, `_BilledSize`).

**Q10. Build an SRE workbook. Step by step.**
**A:** **Monitor → Workbooks → + New** (or a template from the gallery). Add **parameters** (Subscription, Resource group, Time range) with **+ Add → Add parameter**. Add a **query** tile: **+ Add → Add query** → source **Logs**, resource type/workspace, KQL (e.g., request rate, failure %, P95 duration by operation), **Run Query**, choose **Visualization: Time chart** and set conditional thresholds/colors. Add **metrics** tiles (CPU, queue length), **links** to runbooks and **text** tiles for context → **Done editing → Save** (title, subscription, RG, location, shared) and pin to a **Dashboard** or **Grafana**. Store the workbook JSON in Git and deploy it with Bicep/Terraform, so it is reviewed and versioned.

**Q11. How do you manage monitoring as code?**
**A:** Define **alert rules, action groups, DCRs, diagnostic settings, workspaces, workbooks and autoscale** in Bicep/Terraform modules (AVM has modules for many), parameterized per environment, and deploy through the same CI/CD as the application (note #22). Provide a **platform "monitoring baseline" module** (default alerts per resource type: CPU, 5xx, latency, storage capacity, certificate expiry, backup failure) that teams get by default, and let them add service-specific rules. Use **Azure Policy** to enforce diagnostics and the baseline, **Git PR review** for threshold changes, and **tests** (deploy to a sandbox, fire a test alert). This avoids Portal-only alert drift and makes monitoring reproducible in DR regions.

**Q12. How do Service Health, Resource Health and Activity Log alerts fit into incident management?**
**A:** **Service Health** tells you about Azure platform incidents, planned maintenance and advisories affecting your subscriptions/regions/services, and **Resource Health** tells you about the health of a **specific resource** (e.g., VM unavailable due to platform event). Create alerts for both: **Monitor → Service Health → Health alerts → + Create service health alert** (select services, regions, event types) routed to an action group for the on-call and a status channel. Use **Activity Log alerts** for governance events (**resource group delete, role assignment writes, policy changes, Key Vault deletes**). During incidents, correlate: "is it us or Azure?" (Service/Resource Health), "what changed?" (Change Analysis, Activity Log, deployments), then metrics and logs.
