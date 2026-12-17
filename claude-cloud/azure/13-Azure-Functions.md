# 13. Azure Functions

## Main Service – Azure Functions
Azure Functions is **event-driven, serverless compute**: you write small units of code (functions) that run in response to a **trigger** (HTTP request, timer, queue message, blob change, Event Hubs event and so on), and the platform handles provisioning, scaling and patching. A **Function App** is the unit of deployment, scaling and configuration, and it hosts one or more functions that share a runtime, plan and settings. **Bindings** declaratively read from or write to other services (Storage, Service Bus, Cosmos DB) without SDK boilerplate. It suits glue code, webhooks, event processing, scheduled jobs and lightweight APIs. Long-running, stateful or very latency-sensitive workloads need the right hosting plan or a different service.

---

## Entities and Sub-Entities

### 1. Function App and Function
- **Function App**: runs on a **Functions host** (runtime v4) with a language **worker** (isolated worker model for .NET, Node.js, Python, Java, PowerShell, or custom handlers). All functions in the app **scale together** and share app settings, identity, networking and the plan.
- **Function**: one **trigger** (exactly one) plus optional input/output **bindings**, described in code attributes/decorators (or `function.json`). Keep apps small and cohesive (by domain and scale profile), instead of one huge app.
- For .NET use the **isolated worker model** (the in-process model is being retired). Use Node programming model v4 and Python programming model v2 for the newer decorator-style code.

### 2. Hosting Plans
- **Flex Consumption** (recommended serverless, Linux): scale to zero, **per-function scaling**, **VNet integration/private endpoints**, optional **always-ready instances**, configurable instance memory (512 MB / 2 GB / 4 GB) and high scale limits.
- **Consumption** (classic): pay per execution and GB-s, scale to zero, **cold starts**, limited networking, **5-minute default / 10-minute max timeout**. **Premium (Elastic Premium EP1–EP3)**: **pre-warmed and always-on instances** (no cold start), VNet, longer runs (default 30 min, can be unbounded), slots.
- **Dedicated (App Service plan)**: runs on existing plan capacity (predictable, always on). **Functions on Container Apps**: your own container in an ACA environment (KEDA scaling, dedicated profiles). **HTTP triggers always time out at ~230 s** because of the front-end load balancer (use async patterns for longer work).

### 3. Triggers
- **HTTP**, **Timer** (NCRONTAB: 6 fields, `0 */5 * * * *`), **Blob**, **Queue**, **Service Bus** (queue/topic), **Event Hubs**, **Event Grid**, **Cosmos DB change feed**, **Kafka**, **SignalR**, **SQL**, and more. A trigger decides **how the function scales** (queue depth, event lag, partitions).
- **HTTP auth levels**: `anonymous`, `function` (function key), `admin` (master key). Real authentication should use **Easy Auth (Entra ID)** or API Management in front.

### 4. Bindings and Connections
- **Input bindings** (read a blob/document), **output bindings** (write to a queue/Cosmos/Service Bus) and **extension bundles** that supply the binding code. Connection information lives in app settings (a **connection name** prefix).
- **Identity-based connections** (preferred): `ServiceBusConnection__fullyQualifiedNamespace`, `AzureWebJobsStorage__accountName` plus a **managed identity** with the right data roles, so there are no connection strings or keys.

### 5. Required Storage Account
- Every Function App uses a **storage account** (`AzureWebJobsStorage`) for trigger state (blob leases, queue/timer singleton locks, Event Hubs checkpoints), function keys, and Durable state. Flex Consumption also keeps the **deployment package** in a blob container.
- Use a dedicated, **identity-authenticated**, zone/geo-redundant account per app (not shared with data), and protect it with Private Endpoints when the app is private.

### 6. Scale Controller, Concurrency and host.json
- The **scale controller** watches trigger sources and adds/removes instances (**target-based scaling** for Service Bus, Event Hubs, Storage queues and Cosmos DB is faster and more precise). **HTTP** scaling is per-instance **concurrency**-based.
- **host.json** tunes behavior: `functionTimeout`, queue `batchSize`/`newBatchThreshold`, Service Bus `maxConcurrentCalls`, Event Hubs `batchCheckpointFrequency`, HTTP `maxConcurrentRequests`, logging and sampling. **WEBSITE_MAX_DYNAMIC_APPLICATION_SCALE_OUT** / "Maximum instance count" caps scale-out to protect downstream systems.

### 7. Reliability: Retries, Poison Messages, Idempotency
- Triggers give **at-least-once** delivery, so functions must be **idempotent**. **Retry policies** (fixed delay or exponential backoff, max retry count) apply to supported triggers, and Service Bus/Queue triggers use the **broker's** redelivery.
- Failed Storage queue messages go to `<queue>-poison`, and Service Bus messages go to the **dead-letter queue** after `MaxDeliveryCount`. Event Hubs functions **checkpoint** after a batch, so an exception retries the batch (handle partial failures carefully).

### 8. Durable Functions
- An extension for **stateful, long-running workflows** in code: **Orchestrator** (deterministic, replayed from history), **Activity** (the actual work), **Entity** (small stateful actors) and **Client** (starts and manages instances).
- Patterns: **function chaining, fan-out/fan-in, async HTTP API (status endpoint), monitor/polling, human interaction (external events with timeouts)**. State is stored in a **task hub** (Azure Storage by default; Netherite, MSSQL or Durable Task Scheduler for higher scale). Orchestrator code must be deterministic (no `DateTime.Now`, random, direct I/O).

### 9. Networking and Security
- **Outbound VNet integration** (Flex, Premium, Dedicated) and **inbound Private Endpoints**, access restrictions, and NAT Gateway for stable egress IPs. Consumption has no VNet support.
- **Managed identity** for Azure resources, **Key Vault references** for secrets, **Easy Auth** for user/service callers, **API Management** or Front Door in front for throttling and a single public API. Host/master keys are **secrets**, so rotate them and do not use them as user authentication.

### 10. Deployment and Local Development
- **Azure Functions Core Tools** (`func start`, `func azure functionapp publish`), VS Code/Visual Studio, **GitHub Actions / Azure DevOps**, **run-from-package** (zip deploy) and **containers** (custom image). **Azurite** emulates Storage locally, and `local.settings.json` holds local settings.
- **Deployment slots** are available on Premium/Dedicated (check the current support on Flex) for swap-based releases. Infrastructure as code with Bicep/Terraform, with the app code deployed separately.

### 11. Monitoring
- **Application Insights** (connection string) for invocations, duration, failures, dependency calls, **distributed tracing**, **Live Metrics** and **sampling** (to control cost). **Function → Monitor** shows invocation traces, and Log Analytics tables (`requests`, `traces`, `exceptions`, `dependencies`) support KQL.
- Alert on **failure rate, duration, queue length/age, dead-letter count, instance count** and Functions host health.

---

## Interview Questions – Product-Company Mindset

**Q1. Which hosting plan do you choose, and how do you handle cold starts?**
**A:** **Flex Consumption** is the default for new serverless workloads: scale to zero, per-function scaling, VNet support, and **always-ready instances** for latency-critical triggers (HTTP). **Premium** when you need guaranteed pre-warmed instances, long runs, slots or mature VNet features. **Dedicated** to reuse spare App Service capacity. **Classic Consumption** only for simple, cost-focused, non-networked cases. **Cold start mitigation**: always-ready/pre-warmed instances, smaller deployment packages (run-from-package), lighter dependencies, async init, and avoiding scale-to-zero on user-facing APIs. For heavy stateful or very long jobs use **Container Apps Jobs** or AKS instead.

**Q2. How do you create a Function App from the Portal? Step by step.**
**A:** Search **"Function App" → + Create** and select the hosting option **Flex Consumption** (or Premium) → **Select**. **Basics**: Subscription, RG, **Function App name**, Region, **Runtime stack** (e.g., .NET 8 isolated, Node.js 20, Python 3.12), **Instance size** (2048 MB), **Zone redundancy** if needed. **Storage**: create a new storage account (select identity-based auth where offered). **Networking**: turn off public access and **enable network injection** with a subnet if private. **Monitoring**: **Enable Application Insights: Yes**. **Deployment**: connect GitHub for continuous deployment → **Review + create → Create**. Afterwards turn on **managed identity** and assign roles.

**Q3. Design a reliable queue-processing function (Service Bus) that handles duplicates and failures.**
**A:** Use a **Service Bus trigger** (identity-based connection) with the **PeekLock** semantics: the message is completed only when the function returns successfully. Make the handler **idempotent** (idempotency key or upsert, checks in the target store), set `MaxDeliveryCount` (e.g., 5) so poison messages reach the **dead-letter queue**, and add an alert and a **DLQ reprocessing job**. Tune `maxConcurrentCalls` to protect downstream databases, use exponential backoff for transient errors, and keep the lock duration above the processing time. Log a correlation ID, and emit metrics on the age of the oldest message.

**Q4. How do you secure a Function App that exposes an API?**
**A:** Put **API Management or Front Door (WAF)** in front, and restrict the function to only that source (**access restrictions** or **Private Endpoint** and public access disabled). Authenticate callers with **Easy Auth (Entra ID)** and validate tokens/roles in APIM (`validate-jwt`), rather than relying on function keys. Use a **managed identity** for all downstream access (Key Vault, Storage, SQL, Service Bus) with least-privilege roles, store the unavoidable secrets as **Key Vault references**, enable **VNet integration** for private dependencies, and set **HTTPS-only, TLS 1.2**, with CORS limited to known origins. Rotate host keys and disable FTP/basic publishing.

**Q5. How does scaling work for Event Hubs/Service Bus triggers, and how do you stop the function from overwhelming a database?**
**A:** The scale controller adds instances based on **event lag or queue length** (target-based scaling), and Event Hubs concurrency is bounded by the **number of partitions** (one consumer per partition per consumer group). To protect downstreams, set **maximum instance count** (Portal: **Settings → Scale and concurrency → Maximum instance count**), `maxConcurrentCalls`/`maxEventBatchSize` in `host.json`, use connection pooling, add **retry with backoff**, and buffer with a queue. Checkpoint after each batch, and make writes idempotent because replays can occur. Size Event Hubs partitions for peak parallelism up front, since they cannot be reduced later.

**Q6. When would you use Durable Functions, and what are the pitfalls?**
**A:** Use it for **multi-step workflows in code**: orchestrations with retries and compensation, fan-out/fan-in (process 1,000 files in parallel and aggregate), async HTTP APIs with polling, human approval with timeouts, and stateful entities. Pitfalls: **orchestrator code must be deterministic** (no I/O, time or random calls inside; put them in activities), keep history small (use sub-orchestrations or **ContinueAsNew** for infinite loops), version carefully for in-flight instances, and consider the storage provider's throughput (Netherite or Durable Task Scheduler for large scale). If the flow is mostly connectors with low code, **Logic Apps** may fit better. If it needs ordered messaging, plain Service Bus plus functions may be simpler.

**Q7. A function is not triggering or shows "Function host is not running". How do you troubleshoot?**
**A:** Check **Function App → Overview** and **Diagnose and solve problems → Function App Down or Reporting Errors**. Verify the **storage connection** (`AzureWebJobsStorage`: key rotated, identity missing `Storage Blob Data Owner`/`Queue Data Contributor`/`Table Data Contributor`, firewall blocking the app, wrong region/private DNS), the **trigger settings** (connection name, queue/topic name, consumer group, cron expression), and the **runtime/extension bundle version** mismatches in the logs. Look at **Application Insights → Failures/Traces** and `host.json` errors, the **Kudu/log stream**, a missing app setting after a slot swap, and the app being **stopped or disabled** (`AzureWebJobs.<name>.Disabled`). Then compare with the last deployment.

**Q8. How do you remove keys and use managed identity for storage and Service Bus connections? Step by step.**
**A:** Open the Function App → **Settings → Identity → System assigned → On → Save**. On the **storage account → Access control (IAM) → + Add → Add role assignment** add **Storage Blob Data Owner**, **Storage Queue Data Contributor** and **Storage Table Data Contributor** for the identity. On **Service Bus → IAM** add **Azure Service Bus Data Receiver/Sender**. In the Function App go to **Settings → Environment variables → App settings** and replace connection strings with `AzureWebJobsStorage__accountName=<account>` and `ServiceBusConnection__fullyQualifiedNamespace=<ns>.servicebus.windows.net` (delete the old `AzureWebJobsStorage`), → **Apply**. Restart and check the logs. Policy then enforces `allowSharedKeyAccess=false` on storage.

**Q9. How do you achieve safe CI/CD and zero-downtime releases for Functions?**
**A:** Build once, run tests, publish a **zip package**, deploy with GitHub Actions using **OIDC `azure/login`** and `Azure/functions-action`. On **Premium/Dedicated** deploy to a **staging slot**, warm it up and **swap** (mark trigger-related settings and, if needed, disable the staging slot's triggers so queues aren't consumed twice). On **Flex**, use rolling deployment with run-from-package and keep changes backward compatible (idempotent consumers, schema versioning). Gate with smoke tests, keep infrastructure in Bicep/Terraform, and enable **Application Insights** release annotations and alerts for automatic rollback.

**Q10. How do you monitor Functions in production, and control the monitoring cost?**
**A:** Enable **Application Insights** (workspace-based) and alert on: **failure rate, P95 duration, throttles/timeouts, instance count**, and trigger-specific signals (**queue length/oldest message age, DLQ count, Event Hubs lag**). Build a KQL query such as `requests | where success == false | summarize count() by operation_Name, resultCode` for triage, and use **distributed tracing** (`operation_Id`) across services. Control cost with **adaptive sampling**, excluding verbose categories in `host.json` logging (`logLevel`), and using retention policies on the workspace. Define SLOs (success rate and processing latency) and alert on burn rate.

**Q11. How do you optimize cost for Azure Functions?**
**A:** Match the plan to the pattern: **Consumption/Flex** for spiky or low-volume workloads (pay per execution and GB-s, with a monthly free grant), **Premium or Dedicated** for steady high volume (cheaper per execution at constant load) and when you also need VNet and no cold starts. Right-size **instance memory**, make functions **efficient** (shorter runtime, async I/O, batch processing), set **max instance counts**, avoid polling triggers when events exist (Event Grid instead of timers or blob polling), and trim logging/telemetry. Consolidate small apps on a shared plan when they share the same scale profile, and compare with **Container Apps** or **Logic Apps** where cheaper.

**Q12. How do you make a Function-based system highly available and recoverable?**
**A:** In a region: **zone-redundant Premium/Flex plan**, a **ZRS storage account**, and zone-redundant triggers sources (Service Bus Premium, Event Hubs). Across regions: deploy the same app in a **second region** (IaC) with **active-passive** consumers (a geo-DR namespace alias for Service Bus/Event Hubs, so the secondary starts consuming only after failover) or active-active for stateless HTTP behind **Front Door**. Use the **GRS/RA-GZRS** storage account carefully (do not share the host storage across regions), replicate data (Cosmos multi-region, SQL failover group), and keep secrets in regional Key Vaults. Test failover, define RTO/RPO, and make handlers idempotent so duplicates after failover are harmless.
