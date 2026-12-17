# 12. Azure Container Apps (ACA)

## Main Service – Azure Container Apps
Azure Container Apps is a **serverless container platform** built on Kubernetes (with **KEDA**, **Dapr** and **Envoy** managed for you). You deploy containers without managing a cluster, nodes, CNI or ingress controllers, and the platform provides **HTTPS ingress, revisions, traffic splitting, event-driven autoscaling (including scale to zero), jobs, secrets, managed identity and Dapr sidecars**. It fits microservices, APIs, background workers and event processors. If you need the Kubernetes API, custom operators, privileged workloads or deep node control, choose AKS instead.

---

## Entities and Sub-Entities

### 1. Container Apps Environment
- The **secure boundary** for a group of apps: shared virtual network, internal DNS/service discovery, logging destination and (optionally) Dapr components. Apps in the same environment can reach each other privately by app name.
- **Workload profiles environment** (recommended): mix **Consumption** (serverless, pay per use) and **Dedicated** profiles (D-series, E-series memory, GPU, with reserved capacity and bigger replica sizes). The older **Consumption-only environment** has fewer features.
- Created with a **VNet (BYO subnet, delegated to `Microsoft.App/environments`, `/27` minimum for workload profiles)** or an auto-created one. **Zone redundancy** and **internal vs external** (public vs private load balancer IP) are set at creation, so plan them first.

### 2. Container App
- The deployable unit: one or more **containers** (main + sidecars + **init containers**), CPU/memory per container, environment variables, **health probes** (startup, liveness, readiness), volumes, secrets and ingress. The platform runs Linux (amd64) containers, with no privileged mode and no node access.
- **Resources**: Consumption replicas support limited sizes (up to about 4 vCPU/8 GiB), Dedicated profiles support larger ones.

### 3. Revisions and Replicas
- A **revision** is an **immutable snapshot** of the app's template (image, env vars, scale rules, resources). A change to the template creates a **new revision**, and application-level settings (ingress, secrets, registries) apply to the app without a new revision.
- **Revision modes**: **Single** (default; new revision replaces the old one after it's healthy, so zero downtime) and **Multiple** (several revisions active at once with **traffic splitting by percentage** and **revision labels**, for blue-green and canary).
- A **replica** is one running instance of a revision. Replicas are scheduled and scaled by the platform.

### 4. Scaling (KEDA) and Scale to Zero
- **Min/max replicas** (defaults min 0, max 10; max up to 1,000). **Scale rules**: **HTTP** (concurrent requests per replica), **TCP**, **CPU/memory**, and any **KEDA scaler** (Azure Service Bus, Event Hubs, Storage Queue, Kafka, Cron, Prometheus, and so on).
- **Scale to zero** costs nothing when idle but brings a **cold start**, so set **min replicas ≥ 1** for latency-sensitive APIs. Scale rules authenticate with secrets or **managed identity**.

### 5. Ingress and Traffic Management
- Built-in **Envoy-based ingress**: **external** (internet via the environment's public IP) or **internal** (inside the environment/VNet only), protocols **HTTP/1.1, HTTP/2, gRPC, TCP**, with a **target port**, automatic **TLS**, **custom domains** with managed certificates, **IP restrictions**, **CORS**, session affinity and **client certificate** modes.
- **Traffic splitting** across revisions (weights), **revision labels** (stable URLs per revision), and **built-in authentication** (Easy Auth with Entra ID and others).

### 6. Networking
- **External environment**: public static IP in front of the apps. **Internal environment**: private VIP in your VNet (reach it from the hub, or put **Front Door Premium with Private Link** or **Application Gateway** in front). **Private Endpoint** for the environment is available for inbound private access.
- **Outbound control**: **UDR to Azure Firewall** or **NAT Gateway** (workload profiles) for static egress IPs, **peer-to-peer encryption** and **mTLS** between apps in the environment. Service-to-service calls use `http://<app-name>` inside the environment.

### 7. Dapr Integration
- An optional **Dapr sidecar** (enable per app with **App ID, app port, protocol**) provides building blocks: **service invocation**, **pub/sub**, **state stores**, **bindings**, **secrets** and configuration, with the **Dapr components** defined at the environment level and scoped to specific apps.
- It gives portable patterns (swap Service Bus for Kafka with a component change), mTLS between services and retries/timeouts as policies. Use it deliberately, because it adds a sidecar's cost and a learning curve.

### 8. Jobs
- **Container Apps Jobs** run containers to completion: **Manual**, **Schedule** (cron) and **Event-driven** (KEDA scaler, such as a queue message) triggers. Settings: **parallelism**, **replica completion count**, **retry limit**, **timeout**.
- Used for batch processing, database migrations, report generation, ETL and queue-driven one-shot workers. Executions and their logs are tracked per job run.

### 9. Secrets, Identity and Registries
- **Secrets** at app level (stored by the platform) or **Key Vault references** (resolved with a managed identity), exposed to containers as environment variables (`secretref:`) or **secret volumes**.
- **Managed identities** (system or user-assigned) for pulling images from **ACR** (`AcrPull`, no passwords), accessing Key Vault, Storage, Service Bus and SQL. Registry credentials use identity wherever possible.
- **Volumes**: ephemeral storage, **Azure Files** mounts (persistent, shared), secret volumes.

### 10. Observability
- **Log Analytics** (or Azure Monitor destination): `ContainerAppConsoleLogs_CL` (stdout/stderr) and `ContainerAppSystemLogs_CL` (platform events: revision provisioning, probe failures, scaling). **Metrics**: Replicas, Requests, CPU/memory usage, restarts, network, and the **log stream** and **console** (exec) in the Portal.
- **Application Insights/OpenTelemetry** (managed OpenTelemetry agent) for traces and metrics, and Azure Monitor alerts for 5xx, restart counts and replica saturation.

### 11. Deployment and Tooling
- **`az containerapp up`**, `az containerapp update`, **Bicep/Terraform** (`azurerm_container_app`, `azapi`), and **GitHub Actions / Azure DevOps** integration (Deployment → Continuous deployment). Use `--revision-suffix` or the commit SHA to name each revision.
- **Java components** (managed Eureka, Spring Cloud Config) and **dynamic sessions** (sandboxed code-interpreter style sessions) are specialized managed features.

---

## Interview Questions – Product-Company Mindset

**Q1. When do you choose Container Apps over AKS or App Service?**
**A:** **Container Apps**: containerized microservices, APIs and event-driven workers where you want **serverless scaling (including to zero), revisions/traffic splitting, Dapr and KEDA** without operating Kubernetes. **App Service**: simple web apps with slot-based deployment and the lowest learning curve. **AKS**: when you need the Kubernetes API (CRDs/operators, service mesh control, custom schedulers, privileged or DaemonSet workloads, GPU fine control, very large and bespoke platforms). The answer a product company wants: **start with ACA for most services and keep AKS for the platform-heavy ones**, which reduces ops overhead. Mention the portability since the artifacts are plain containers.

**Q2. How do you create a Container App with a new environment from the Portal? Step by step.**
**A:** Search **"Container Apps" → + Create → Container App**. **Basics**: Subscription, RG, **Container app name**, Region, and for **Container Apps Environment** click **Create new**: name, **Zone redundancy: Enabled**, **Monitoring** tab (Log Analytics workspace), **Networking** tab (**Use your own virtual network: Yes**, pick the VNet and an infrastructure subnet, **Virtual IP: External or Internal**) → **Create**. **Container** tab: untick **Use quickstart image**, **Image source: Azure Container Registry**, registry, image, tag, **Workload profile: Consumption**, CPU/memory. **Ingress** tab: **Enabled**, accept traffic from anywhere or limited to the environment, **Target port**. **Review + create → Create**. Then enable the managed identity and grant it **AcrPull**.

**Q3. How do you do a canary release with revisions and traffic splitting? Step by step.**
**A:** Open the app → **Application → Revisions and replicas → Revision management: Multiple** → **Apply**. Create the new version with **Create new revision** (change the image tag and give it a revision suffix such as `v2`), keep `v1` active. In the **Traffic** column set `v1 = 90`, `v2 = 10` → **Save**. Watch the error rate, latency and logs for `v2`, then move to 50/50 and 100/0. To roll back set `v1 = 100`. Revision labels (e.g., `green`) give a stable test URL before sending real traffic. Afterwards deactivate old revisions and return to **Single** mode.

**Q4. How do you scale a worker from a Service Bus queue, including scale to zero? Step by step.**
**A:** Open the app → **Application → Scale → Edit and deploy → Scale** tab. Set **Min replicas 0, Max replicas 30** → **+ Add** a rule: **Rule name** `sb-queue`, **Type: Custom** with **Custom rule type `azure-servicebus`**, **Metadata**: `queueName=orders`, `messageCount=20`, and **Authentication** using a **managed identity** (preferred) or a secret reference → **Add → Create** (this creates a new revision). KEDA adds a replica for roughly each 20 pending messages, and goes back to 0 when the queue is empty. Handle the **cold start** (keep min 1 for latency-sensitive), make processing **idempotent**, and set a Service Bus lock duration ≥ processing time.

**Q5. Design the network for a private microservices platform on Container Apps.**
**A:** Create a **workload-profiles environment** in a dedicated `/27+` subnet of the spoke VNet, **internal** (private VIP) with **zone redundancy**. Inbound: **Front Door Premium (WAF) → Private Link → environment**, or Application Gateway in the hub, with Private DNS for the environment's default domain (wildcard A record to the VIP). Outbound: **UDR → Azure Firewall** (or NAT Gateway for a static IP) and **Private Endpoints** for SQL, Storage, Key Vault and Service Bus. Use **internal ingress** for service-to-service traffic, **mTLS/peer-to-peer encryption**, and IP restrictions. Remember the subnet size, delegation and the environment network type cannot change after creation.

**Q6. How do you handle secrets and registry access securely?**
**A:** Pull images with a **managed identity that has `AcrPull`** (set the registry in the app to **Identity** authentication), not an admin password. For secrets, enable the identity, grant **Key Vault Secrets User**, then **Security → Secrets → + Add**: Key `db-password`, **Type: Key Vault reference**, paste the secret URL, select the identity → **Add**. In the container, add an environment variable with **Source: Reference a secret** → `db-password`. Prefer **identity-based access** to Azure services (SQL, Storage, Service Bus) so no secret exists. Rotation: use versionless Key Vault URLs, and restart the revision where needed.

**Q7. Container App vs Container Apps Job: how do you run batch and scheduled work?**
**A:** Apps are **long-running** (always have ≥ 1 replica or scale on demand) and serve traffic or process continuously. **Jobs** run **to completion**: **Manual**, **Schedule** (cron expression) or **Event-driven** (queue length triggers executions). Create it via **Container App Jobs → + Create**: Trigger type **Schedule** and **Cron expression** `0 2 * * *`, container image, CPU/memory, **Replica timeout**, **Retry limit**, **Parallelism**. Jobs are good for DB migrations (as a pre-deploy step), nightly ETL and queue workers that must finish a unit of work, and you pay only while they run.

**Q8. When do you use Dapr in Container Apps, and when should you avoid it?**
**A:** Use it when services need **consistent patterns across teams**: service-to-service invocation with retries and mTLS, **pub/sub** that can swap brokers by configuration, state stores and bindings. Enable it on the app (**Settings → Dapr → Enabled**, App ID, protocol, port) and define components under **Environment → Dapr components → + Add** with **scopes** to limit access to apps. Avoid it when a plain SDK is simpler (single broker, small team), because the sidecar adds resource cost, latency and an extra thing to debug and version. Keep component YAML in Git.

**Q9. A new revision shows "Provisioning failed" or keeps restarting. How do you troubleshoot?**
**A:** Open **Revisions and replicas** for the status message, then **Monitoring → Log stream** (or `az containerapp logs show`). In Log Analytics query `ContainerAppSystemLogs_CL` for `ImagePullFailure`, `ProbeFailed`, `ContainerBackOff`, then `ContainerAppConsoleLogs_CL` for app errors. Typical causes: **wrong image/tag or missing AcrPull**, the app not listening on the configured **target port** (or on `localhost` only), failing **startup/readiness probes** (too aggressive or wrong path), missing secrets/env vars, out-of-memory kills (raise memory), or the environment subnet/DNS blocking egress to the registry. Roll back by sending traffic to the previous revision.

**Q10. How do you set up CI/CD for Container Apps with safe rollout?**
**A:** In GitHub Actions: build and test, push the image to ACR with a **SHA tag**, scan it, then `azure/login` (**OIDC**) and `az containerapp update --image <acr>/<app>@<digest> --revision-suffix <sha>` in **Multiple revision mode**. Send **0% traffic** to the new revision, run **smoke tests** against its **revision label URL**, then shift traffic 10% → 50% → 100% by script, with automatic rollback on error-rate alerts (Azure Monitor). Protect the production environment with approvals, manage infrastructure in Bicep/Terraform, and clean up old revisions (inactive-revision limit).

**Q11. How do you control Container Apps cost?**
**A:** **Consumption** bills per vCPU-second and GiB-second **only while replicas are active** (plus request charges, with monthly free grants), and idle min replicas are billed at a lower idle rate. So: scale to zero for non-latency-critical apps, right-size CPU/memory from metrics, set sensible **max replicas** to cap runaway scale-outs, and use **Jobs** instead of always-on workers. For steady, high utilization use **Dedicated workload profiles** (and reservations/savings plans) where cost per unit is lower. Share one environment across related apps, but separate prod and non-prod environments, and tag for cost allocation.

**Q12. How do you make Container Apps highly available, and what are its limits?**
**A:** In a region: a **zone-redundant environment**, **min replicas ≥ 2–3** spread across zones, proper **readiness/liveness probes**, zone-redundant dependencies (Service Bus Premium, SQL, ZRS storage) and idempotent consumers. Across regions: deploy the same IaC in two regions behind **Front Door** with health probes, and replicate data and images (geo-replicated ACR). **Limits**: no privileged containers, no node/host access, no DaemonSets or CRDs, Linux amd64 images only, and some settings (network type, zone redundancy) are fixed at environment creation. If the platform needs any of those, the workload belongs on AKS.
