# 26. Log Analytics and Application Insights

## Main Service – Log Analytics (log platform) and Application Insights (APM)
**Log Analytics** is the **log store and query engine** of Azure Monitor: data from resources, VMs, containers and apps lands in **workspace tables** and is analyzed with **KQL (Kusto Query Language)**, used for dashboards, alerts, investigations and as the backend for Sentinel. **Application Insights** is Azure Monitor's **Application Performance Management (APM)** feature: it collects **requests, dependencies, exceptions, traces, custom events/metrics, page views and availability results** from your code (via the **Azure Monitor OpenTelemetry Distro** or auto-instrumentation) and provides **Application Map, end-to-end transaction tracing, Live Metrics, Failures/Performance blades, availability tests and usage analytics**. Modern Application Insights is **workspace-based**, so its data lives in a Log Analytics workspace and is queried with the same KQL. This note covers the **platform internals and the developer/SRE workflows** you are expected to explain in depth (see note #25 for alerts, action groups and autoscale).

---

## Entities and Sub-Entities

### 1. Workspace, Tables and Schema
- A **workspace** has **tables** (Azure tables such as `AzureActivity`, `AzureDiagnostics`, `Heartbeat`, `Perf`, `Syslog`, `Event`, `ContainerLogV2`, `KubePodInventory`, `AppRequests`, plus **custom tables** ending in `_CL`) and **columns** with types. Every row has **`TimeGenerated`**, **`_ResourceId`**, **`_BilledSize`**, **`_IsBillable`** and **`Type`**.
- Each table has a **plan** (Analytics, Basic, Auxiliary), **interactive retention**, **total retention** (archive up to 12 years) and optional **summary rules**. **Workspace functions** and **query packs** give reusable KQL.

### 2. Ingestion Paths
- **Azure Monitor Agent + Data Collection Rules** (VMs/Arc), **Diagnostic settings** (Azure resources), **Logs Ingestion API** (custom apps, with a DCR and DCE, replacing the legacy HTTP Data Collector API), **Application Insights SDK/OpenTelemetry**, **Container Insights**, **Sentinel/Defender connectors**, and **Event Hubs/Storage** import for some sources.
- **DCR transformations** (KQL at ingestion) filter, enrich or reshape data **before storage**, reducing both cost and noise.

### 3. KQL Essentials
- A pipeline language: `Table | where ... | extend ... | summarize ... by bin(TimeGenerated, 5m) | order by ... | render timechart`. Key operators: **`where`, `project`, `extend`, `summarize`** (`count()`, `countif()`, `avg()`, `percentile()`, `dcount()`, `arg_max()`), **`join`** (`inner`, `leftouter`, `leftanti`), **`union`**, **`let`**, **`parse`/`extract`**, **`mv-expand`**, **`make-series`** and **`series_decompose_anomalies`** (anomaly detection), **`todynamic`/`parse_json`** for JSON.
- **Performance rules**: filter on **time first**, filter **early**, **`project` only needed columns**, prefer **`has`** (term index) over **`contains`**, avoid `search *`, use `materialize()` for repeated sub-queries, and limit cross-workspace queries.

### 4. Workspace Design, Access and Governance
- **Access modes**: **workspace-context** (access to everything the user's role allows in the workspace) vs **resource-context** (users see only logs of resources they have access to), plus **table-level RBAC** and roles **Log Analytics Reader/Contributor**. **Cross-workspace queries** use `workspace("name").Table`.
- Typical design: **central workspace per region/compliance boundary** for platform and security logs, and workload workspaces only where isolation, retention, residency or cost attribution demand it. **Dedicated clusters** (large volume) add CMK, cross-workspace sharing of commitment and double encryption. **Private Link (AMPLS)** keeps ingestion and queries off the public internet.

### 5. Retention, Archive, Search Jobs and Export
- Data is **interactive** (fast KQL) for the retention period, then **archived** (long-term) and queried through **search jobs** (results into a new table) or **restored** (temporarily rehydrate a time range). **Data export rules** continuously send selected tables to **Storage** or **Event Hubs**.
- **Summary rules** aggregate high-volume logs into cheaper summary tables, keeping long-term trends without raw-data cost.

### 6. Application Insights Resource and Instrumentation
- A **workspace-based Application Insights resource** is identified by a **connection string** (`InstrumentationKey=...;IngestionEndpoint=...`), set via `APPLICATIONINSIGHTS_CONNECTION_STRING`. Recommended instrumentation: **Azure Monitor OpenTelemetry Distro** (.NET, Java, Node.js, Python), the **Java 3.x agent** (codeless), and **JavaScript SDK** for browsers (page views, browser timings, RUM). **Auto-instrumentation** is available for App Service, Functions, VMs and AKS (no code change for supported stacks). Classic Application Insights SDKs are still supported.
- **Cloud role name and instance** (`cloud_RoleName`, `cloud_RoleInstance`) identify services on the **Application Map**, so set them explicitly for every microservice.

### 7. Telemetry Types and Tables
- **Requests** (incoming operations: `AppRequests`), **Dependencies** (outgoing calls to SQL, HTTP, Service Bus: `AppDependencies`), **Exceptions** (`AppExceptions`), **Traces** (logs: `AppTraces`), **Custom events/metrics** (`AppEvents`, `AppMetrics`), **Page views/browser timings**, **availability results** (`AppAvailabilityResults`) and **performance counters**. In the Application Insights **Logs** blade the classic names (`requests`, `dependencies`, `exceptions`, `traces`) are used, and in the workspace the `App*` names.
- Correlation fields: **`operation_Id`** (end-to-end trace ID), **`operation_ParentId`**, `operation_Name`, `session_Id`, `user_Id`, `customDimensions`.

### 8. Distributed Tracing and Application Map
- Context flows between services using **W3C Trace Context** (`traceparent` header, also through messaging properties for Service Bus/Event Hubs when instrumented), so one user request shows as **one end-to-end transaction** across APIs, queues, databases and functions. The **Application Map** shows nodes (roles) and edges (calls) with call rates, failures and latency.
- OpenTelemetry gives vendor-neutral spans/metrics/logs, so you can also send data to other backends (OTLP) or collectors.

### 9. Investigation Features
- **Live Metrics** (about 1-second telemetry, for releases and incidents), **Transaction search** and **End-to-end transaction details**, **Failures** (grouped by operation, exception type, dependency, response code) and **Performance** (slowest operations, with samples), **Profiler** (code-level hot paths) and **Snapshot Debugger** (state at the time of exceptions), **Smart Detection/anomaly alerts**, **Usage** (users, sessions, funnels, retention, cohorts) and **Workbooks**.
- **Availability tests**: **Standard test** (URL, multi-region probes, success criteria, SSL expiry checks, custom headers) and **TrackAvailability** (custom/Azure Function tests for private endpoints or multi-step flows).

### 10. Sampling, Daily Cap and Cost Controls
- **Sampling** reduces volume while keeping statistically valid metrics: **adaptive** (default in the .NET SDK, adjusts to a target rate), **fixed-rate**, and **ingestion sampling** (server-side). **Telemetry processors/initializers** drop noisy dependencies (health checks), redact PII and add dimensions. A **daily cap** protects against runaway cost (but data stops when reached).
- Cost drivers: GB ingested (per telemetry volume), retention beyond the included period (Application Insights data typically includes about 90 days), and multi-step availability tests. Prefer **metrics (pre-aggregated)** for dashboards and sample **traces** aggressively.

### 11. Security and Compliance
- **Entra authentication for ingestion** (disable local/instrumentation-key-only auth; grant **Monitoring Metrics Publisher** to the app's managed identity), **Private Link scopes**, **IP address masking**, **PII scrubbing** in telemetry processors, **CMK** (dedicated cluster), data residency by region, and RBAC on resources and workspaces.
- Treat **connection strings as configuration, not secrets**, but still enforce **Entra-only ingestion** so stolen strings can't inject fake telemetry.

---

## KQL Examples to Know
- Error rate by operation (App Insights): `requests | where timestamp > ago(1h) | summarize total=count(), failed=countif(success == false), p95=percentile(duration, 95) by operation_Name | extend failRate = failed * 100.0 / total | order by failRate desc`
- Slow/failed dependencies: `dependencies | where timestamp > ago(1h) and success == false | summarize count() by target, type, resultCode | top 10 by count_`
- End-to-end trace: `union requests, dependencies, exceptions, traces | where operation_Id == "<id>" | order by timestamp asc | project timestamp, itemType, name, resultCode, cloud_RoleName`
- Failed sign-ins then success (security): `SigninLogs | where TimeGenerated > ago(1d) | summarize fails=countif(ResultType != 0), ok=countif(ResultType == 0) by UserPrincipalName, IPAddress | where fails > 10 and ok > 0`
- AKS restarts: `KubePodInventory | where TimeGenerated > ago(1h) | summarize restarts=max(ContainerRestartCount) by Namespace, Name | top 10 by restarts`
- Billable volume: `Usage | where TimeGenerated > ago(7d) and IsBillable | summarize GB=sum(Quantity)/1024 by DataType | top 10 by GB`

---

## Interview Questions – Product-Company Mindset

**Q1. How do Log Analytics, Application Insights and Azure Monitor relate, and when do you use separate resources or workspaces?**
**A:** **Azure Monitor** is the umbrella platform. **Log Analytics** is the log store and KQL engine. **Application Insights** is the APM feature whose data is stored in a Log Analytics workspace (**workspace-based**; classic mode is retired). Use **one Application Insights resource per application/environment** (clear Application Map, cost and RBAC), pointing to a **shared regional workspace** (per environment/compliance boundary) so you can join app telemetry with infrastructure logs. Split workspaces only for data residency, access isolation, different retention or cost attribution, because every extra workspace complicates cross-queries and alerts.

**Q2. How do you create Application Insights and instrument an app? Step by step.**
**A:** Search **"Application Insights" → + Create** → Subscription, RG, Name, Region, **Resource mode: Workspace-based**, select the **Log Analytics workspace** → **Review + create**. Copy the **Connection string** from **Overview**. For **App Service**: web app → **Settings → Application Insights → Turn on → select the resource → Instrument your application (.NET/Node/Java/Python) → Apply**. For code-based use the **Azure Monitor OpenTelemetry Distro** (e.g., Python `configure_azure_monitor()`, Node `useAzureMonitor()`, .NET `UseAzureMonitor()`) and set `APPLICATIONINSIGHTS_CONNECTION_STRING` (as an environment variable or Key Vault reference). **Set `OTEL_SERVICE_NAME`/cloud role name**, add custom spans/events for business flows, and deploy. Verify in **Live Metrics** and **Transaction search**.

**Q3. Users report slow checkout. How do you find the cause with Application Insights? Step by step.**
**A:** Open **Investigate → Performance**, choose the **slow operation** (e.g., `POST /checkout`), and view the **duration distribution and the slowest samples**. Click a sample to open **End-to-end transaction details**: the timeline shows which **dependency** (SQL, payment API, Service Bus) consumed the time, with exceptions and traces correlated by `operation_Id`. Check the **Application Map** for the failing or slow edge and its call rate/failure %, **Failures → Dependencies** for error codes, and compare to the **time of the last deployment/change** (Change Analysis, release annotations). If code-level detail is needed, use **Profiler** or **Snapshot Debugger**. Then fix (index, cache, timeout/retry/circuit breaker), and add an SLO alert for the operation's P95.

**Q4. Write KQL for common SRE questions and explain how you keep queries fast.**
**A:** Examples are in the section above: error rate and P95 by operation (`summarize ... by operation_Name`), top failing dependencies, an end-to-end trace by `operation_Id`, billable volume by table. To keep queries efficient: **always scope the time range first**, **filter early** on indexed/low-cardinality columns, use **`has`** instead of `contains`, **`project`** only needed columns before joins, put the **smaller table on the left** of a join (and use `leftsemi/leftanti` where applicable), avoid `search *` and wildcard `union *`, use **`materialize()`** for reused subqueries, and save frequently used logic as **workspace functions/query packs**. For alerting queries keep them cheap and bounded, since they run on a schedule.

**Q5. How do you get distributed tracing across microservices and message queues?**
**A:** Instrument every service with the **OpenTelemetry distro** so **W3C `traceparent`** propagates over HTTP and gRPC automatically, and for **Service Bus/Event Hubs** use the SDK instrumentation that injects trace context into message properties (or add it manually). Set a unique **`cloud_RoleName`** per service (Application Map nodes), and log with the trace/span IDs so logs correlate. In the portal use **Transaction search → end-to-end transaction** or the KQL `union requests, dependencies, exceptions, traces | where operation_Id == ...`. For async flows (queue → worker) the trace links the producer and consumer spans. Make sure gateways (APIM, Front Door) forward the headers, and sample consistently (parent-based sampling).

**Q6. Application Insights ingestion cost is high. How do you reduce it without losing observability?**
**A:** Identify volume by table and operation (`union AppRequests, AppDependencies, AppTraces | summarize count() by Type, OperationName`). Then: enable **adaptive/fixed-rate sampling** (e.g., keep 10–20% of successful requests but 100% of failures through processors), **filter noisy telemetry** (health probes, chatty dependency calls like Redis pings), lower the **log level** for `traces`, avoid logging large payloads, and rely on **pre-aggregated metrics** for dashboards. Use a **daily cap** in non-prod, keep production caps as an alarm (**Configure → Usage and estimated costs → Daily cap**), choose **Basic logs** for verbose tables where supported, and review cost weekly per app with `_BilledSize`.

**Q7. How do you set up availability monitoring and SLO-based alerting? Step by step.**
**A:** In the Application Insights resource go to **Investigate → Availability → + Add Standard test**: name, **URL** (a deep health endpoint like `/healthz`), **test frequency 5 min**, **5 test locations**, **success criteria** (HTTP 200, content match, SSL certificate remaining lifetime ≥ 14 days), **Alerts: Enabled** with an **action group** → **Create**. For private endpoints use **TrackAvailability** from an Azure Function in the VNet. For SLOs, define **SLIs** (success rate, P95 latency) from `requests`, create **log search or metric alerts** on **burn rate** (fast window like 5 min/1 h and slow window like 30 min/6 h), and route Sev1 to paging, with a runbook. Combine synthetic checks (outside-in) with real-user telemetry (inside-out).

**Q8. How do you secure Application Insights and Log Analytics?**
**A:** **Ingestion**: **disable local authentication** (`Properties → Local Authentication → Disabled`), have apps authenticate with **managed identity** (`Monitoring Metrics Publisher`) via the distro's Entra option, and use **Private Link (AMPLS)** to keep traffic private. **Data**: scrub **PII/secrets** with processors (never log tokens, card numbers), mask IPs, apply **retention by table**, and use **CMK on a dedicated cluster** if required. **Access**: **resource-context RBAC** and **table-level RBAC** (e.g., only SecOps reads `SigninLogs`), **Log Analytics Reader** for broad read, and Policy to require diagnostics and deny public ingestion where feasible. Audit queries via `LAQueryLogs`.

**Q9. How do you design retention, archive and restore for compliance and cost?**
**A:** Classify tables: **operational** (app logs, metrics: 30–90 days interactive), **security/audit** (Activity Log, Entra, Key Vault AuditEvent: 1–7 years total retention), **debug/verbose** (Basic/Auxiliary plan, short). Configure per table: **Workspace → Settings → Tables → ⋯ → Manage table → Interactive retention / Total retention → Save**. Old data stays in **archive** (cheap), and when needed you run a **search job** (query results into a `_SRCH` table) or **Restore logs** for a time range, both billed per GB scanned/restored. For legal hold or off-platform storage use **Data export rules** (**Settings → Data export → + New export rule** → source tables → Storage/Event Hubs) with immutable blob storage. Document recovery time for archived data.

**Q10. How do you ingest custom application or on-prem logs into Log Analytics? Step by step.**
**A:** Use the **Logs Ingestion API** with a **DCR-based custom table**. In the workspace: **Settings → Tables → + Create → New custom log (DCR-based)**: Table name (`AppAudit_CL`), create a **Data Collection Rule** and **Data Collection Endpoint**, upload a **sample JSON** to define the schema, add an optional **transformation** (`source | where severity != "debug" | extend TimeGenerated = todatetime(ts)`) → **Create**. Register an Entra app or managed identity and grant it **Monitoring Metrics Publisher** on the DCR, then POST JSON to the DCE with a bearer token (`https://<dce>/dataCollectionRules/<dcr-id>/streams/Custom-AppAudit_CL?api-version=2023-01-01`). For files on VMs use **AMA with a custom-text-log DCR**. The old HTTP Data Collector API is being retired.

**Q11. Give KQL investigations you would run during a security or operational incident.**
**A:** **Who deleted resources**: `AzureActivity | where OperationNameValue endswith "DELETE" and ActivityStatusValue == "Success" | project TimeGenerated, Caller, CallerIpAddress, ResourceId`. **Brute-force sign-ins**: the `SigninLogs` query above. **Key Vault access anomalies**: `AzureDiagnostics | where ResourceProvider == "MICROSOFT.KEYVAULT" and OperationName == "SecretGet" | summarize count() by CallerIPAddress, identity_claim_appid_g`. **VM down**: the `Heartbeat` gap query. **AKS crash loops**: `KubePodInventory`/`ContainerLogV2` joins by pod. **NSG/firewall denies**: `AZFWApplicationRule | where Action == "Deny"`. Always pin the **time window around the incident**, pivot by **identity, IP and resource**, and save the final queries as functions/playbook steps.

**Q12. Telemetry is missing or looks wrong in Application Insights. How do you troubleshoot?**
**A:** Check the basics: the **connection string** is correct (and the app can reach the ingestion endpoint, or the **private link/AMPLS** and firewall rules allow it), **Entra-only ingestion** is satisfied if enabled (identity has `Monitoring Metrics Publisher`), the **daily cap** wasn't hit, and **sampling** isn't dropping what you expect. Verify with **Live Metrics** (real-time) and the SDK/distro debug logging. Wrong or merged nodes on the map mean missing/duplicate **`cloud_RoleName`**. Gaps in traces across services mean **context propagation** isn't flowing (a proxy dropping `traceparent`, an uninstrumented messaging hop). Data delays (a few minutes) are normal ingestion latency. For duplicated or missing data after migration from classic SDK to **OpenTelemetry**, check that only one SDK is active and the auto-instrumentation isn't also on.
