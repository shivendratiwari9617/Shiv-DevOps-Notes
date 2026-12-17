# 11. Azure App Service

## Main Service – Azure App Service
App Service is a **fully managed PaaS** for hosting web apps, REST APIs and mobile backends (.NET, Java, Node.js, Python, PHP, or custom containers) on Windows or Linux. Microsoft manages the OS, patching, load balancing and runtime. You manage the **code/container, configuration and scaling**. Apps run on an **App Service Plan** (a set of dedicated VM instances) that defines region, OS, SKU, instance count and cost. One plan can host many apps, which share its compute. It gives built-in CI/CD, **deployment slots**, autoscale, managed certificates, Entra authentication and VNet integration, so teams ship quickly without managing servers.

---

## Entities and Sub-Entities

### 1. App Service Plan (ASP)
- The compute and billing unit. Defines **OS (Linux/Windows), region, SKU, instance count and zone redundancy**. **All apps in a plan share its VMs**, and billing is per plan instance, not per app.
- **SKUs**: Free/Shared (dev only, shared CPU quota), **Basic** (manual scale, no slots), **Standard** (autoscale, 5 slots, backups), **Premium v3** (faster hardware, 20 slots, zone redundancy, **automatic scaling**, VNet features) and the newer Premium generation, and **Isolated v2** (single-tenant on an ASE). Use **Premium v3 or above for production**.
- **Scale up** = change the SKU (more CPU/RAM). **Scale out** = more instances (load balanced by the front-end). **Per-app scaling** lets selected apps use only a subset of the plan's instances.

### 2. Web App (Code or Container)
- The deployable app, with the URL `<name>.azurewebsites.net` (globally unique) and an SCM/Kudu site `<name>.scm.azurewebsites.net`. **Publish as code** (built-in runtime stacks, e.g., Node 20, .NET 8, Python 3.12, Java 17) or as a **container** (image from ACR or Docker Hub, Linux or Windows containers, multi-container with Compose in preview/limited).
- **Always On** (keeps the app loaded, needs Basic+), **ARR Affinity** (sticky session cookie, disable for stateless apps), **HTTPS Only**, **minimum TLS 1.2**, HTTP/2, WebSockets, and **Health check** are the key platform settings.

### 3. Deployment Slots
- Live, named copies of the app (`staging`, `canary`) with their own hostname and config, running on the same plan. **Swap** exchanges slots after the target is **warmed up**, so the production switch is near zero-downtime and **instantly reversible** (swap back).
- **Slot-sticky settings** (marked "Deployment slot setting") stay with the slot (e.g., a staging DB connection string), the rest swap with the app. **Swap with preview** (multi-phase), **Auto-swap**, and **traffic routing** (send 5–10% of production traffic to a slot for canary testing).

### 4. Configuration: App Settings, Connection Strings, Key Vault References
- **Application settings** become environment variables, and **Connection strings** have typed prefixes. Both are encrypted at rest and can be slot-sticky.
- **Key Vault references**: `@Microsoft.KeyVault(SecretUri=https://kv.vault.azure.net/secrets/db/)` resolved by the app's **managed identity** (needs `Key Vault Secrets User`). It gives secret rotation without redeploying and keeps secrets out of config.
- **Path mappings** (mount Azure Files/Blob storage), **startup command**, and **general settings** (platform bitness, stack version).

### 5. Identity and Authentication
- **Managed identity** (system or user-assigned) for accessing Key Vault, Storage, SQL and ACR with no secrets.
- **Authentication (Easy Auth)**: a built-in module that handles sign-in with **Microsoft Entra ID**, Google, GitHub etc. in front of your code. It injects identity headers (`X-MS-CLIENT-PRINCIPAL`), so the app needs no auth code. Can require authentication for all requests and redirect or return 401.

### 6. Networking – Inbound
- **Access restrictions**: allow/deny rules by IP, **service tag** (e.g., `AzureFrontDoor.Backend`), VNet subnet, and HTTP header (e.g., `X-Azure-FDID`). Separate rules for the main site and the SCM site.
- **Private Endpoint**: a private IP for the app inside your VNet (needs Private DNS `privatelink.azurewebsites.net`), with public network access disabled for private-only apps. Typically fronted by Application Gateway or Front Door Premium.

### 7. Networking – Outbound
- **Regional VNet Integration**: a **delegated subnet** (`Microsoft.Web/serverFarms`) lets the app call private resources (SQL private endpoint, VMs, on-prem over VPN/ExpressRoute). **Route all** sends all outbound traffic through the VNet (for NSG/UDR/Firewall control), and a **NAT Gateway** on that subnet gives a **static outbound IP** and avoids SNAT limits.
- **Hybrid Connections** (relay to a TCP host:port on-prem without a VPN). The plan also has a **fixed set of outbound IPs** (list in properties) for partner allow-listing when you do not use NAT.

### 8. Custom Domains and TLS
- Add a custom domain after DNS validation: **CNAME** (or A for apex) + **`asuid` TXT** verification record. **App Service Managed Certificate** (free, auto-renewed, for non-wildcard hostnames), or **Key Vault certificates / purchased certs**, bound with **SNI SSL** (IP SSL only for legacy clients).
- Enforce **HTTPS only** and TLS 1.2+, optionally **client certificates** (mTLS) for service-to-service use.

### 9. Scaling and Autoscale
- **Manual** scale, **rule-based autoscale** (Standard+: CPU, memory, HTTP queue, schedule, custom metrics, with min/max/default and cooldown), and **Automatic scaling** (Premium v2/v3: the platform scales out based on HTTP load with **pre-warmed instances**, no rules needed, and per-app max burst).
- **Zone redundancy** (Premium v2/v3, Isolated v2) spreads the plan's instances across 3 zones (use 3+ instances for a 99.99% SLA).

### 10. Deployment Options and Kudu
- **Deployment Center**: GitHub Actions (generated workflow, **OIDC** to Azure), Azure DevOps, Local Git, **ZIP deploy / Run-from-Package** (`WEBSITE_RUN_FROM_PACKAGE=1`, read-only, atomic, faster cold start) and **container CI/CD** (webhook from ACR on new image).
- **Kudu/SCM**: debug console, process explorer, log stream, deployment history. **Disable basic auth publishing credentials** (use Entra/OIDC), and lock down the SCM site with access restrictions.

### 11. Monitoring and Diagnostics
- **Application Insights** (auto-instrumentation or SDK/OpenTelemetry), **App Service logs** (application logging, web server logs, detailed errors, failed request tracing) to Storage/Log Analytics via **Diagnostic settings** (`AppServiceHTTPLogs`, `AppServiceConsoleLogs`, `AppServiceAppLogs`, `AppServiceAuditLogs`).
- **Health check** (path probed every minute, removes unhealthy instances from the load balancer rotation, and can replace them), **Diagnose and solve problems** (guided detectors), **Metrics** (CPU, memory, HTTP 5xx, response time, requests, connections), **Autoheal** rules (restart on memory or slow requests).

### 12. Backup, Restore and WebJobs
- **Backup and restore** (Standard+): scheduled or on-demand backup of app content, configuration and linked DBs to a Storage account, restore into a slot or a new app. **Custom backups** and **snapshots** (Premium) support point-in-time restore.
- **WebJobs** (continuous or triggered background tasks in the same plan) for simple jobs. Larger background work usually goes to Functions, Container Apps jobs or AKS.

### 13. App Service Environment v3 (ASE)
- A **single-tenant, isolated deployment** of App Service inside your VNet (**external** with a public VIP or **internal** with an ILB VIP), with **Isolated v2** plans. It provides network isolation, large scale (up to 200 plan instances), and compliance (no shared infrastructure).
- **Zone redundant** option available. ASEv3 has no separate stamp fee, so you pay for the Isolated v2 instances (zone-redundant ASEs have a minimum instance count). Use it only when isolation or scale demands it, because it costs significantly more.

---

## Interview Questions – Product-Company Mindset

**Q1. App Service vs AKS vs Container Apps vs Functions: how do you choose?**
**A:** **App Service**: standard web apps/APIs where you want the least operational burden (slots, managed TLS, autoscale, Easy Auth) and do not need Kubernetes features. **Container Apps**: containerized microservices/event-driven jobs with KEDA scaling to zero, Dapr, and revisions, with no cluster management. **AKS**: when you need full Kubernetes control (custom operators, service mesh, GPU, complex networking, many services at large scale). **Functions**: short event-driven code with per-execution billing. A product-company answer: start on the simplest PaaS that meets the SLO and move up only when a requirement justifies the added ops cost.

**Q2. How do you create a production web app from the Azure Portal? Step by step.**
**A:** Search **"App Services" → + Create → Web App**. **Basics**: Subscription, RG, **Name** (globally unique), **Publish: Code** (or Container), **Runtime stack** (e.g., .NET 8 / Node 20), **OS: Linux**, Region, **Linux plan: Create new**, **Pricing plan: Premium v3 P1v3**, **Zone redundancy: Enabled**. **Deployment**: enable **Continuous deployment** (GitHub org/repo/branch) and **disable basic authentication**. **Networking**: set **public access Off** and add a **private endpoint**, plus enable VNet integration if the app calls private resources. **Monitor + secure**: enable **Application Insights** and Defender → **Review + create → Create**. Then enable the **system-assigned managed identity** in Settings → Identity.

**Q3. How do you deploy with zero downtime using slots? Step by step.**
**A:** Open the web app → **Deployment → Deployment slots → + Add Slot** → name `staging`, **Clone settings from: production** → **Add**. Deploy the new build to `staging` (CI), test it at `<app>-staging.azurewebsites.net`, and warm it up. Mark environment-specific settings as **"Deployment slot setting"** (**Settings → Environment variables → edit → tick it**) so they do not move with the swap. Then **Deployment slots → Swap**: Source `staging`, Target `production`, optionally **Perform swap with preview** → **Start Swap**. Rollback is a second swap. For canary, set **Traffic %** on the slot (e.g., 10%) and watch the error rate before the swap.

**Q4. Scale up vs scale out, and how do you configure autoscale? Step by step.**
**A:** **Scale up** changes the SKU (more CPU/RAM per instance, restarts the instances), while **scale out** adds instances, which is what stateless apps should use (plus keep ≥ 2–3 instances for availability). Autoscale: open the **App Service plan → Settings → Scale out (App Service plan) → Custom autoscale → Scale based on a metric → + Add a rule**: `CPU Percentage > 70% over 10 min → Increase count by 1`, a second rule `< 30% → Decrease count by 1`, with **Instance limits** min 3, max 10 → **Save**. On Premium v3 you can enable **Automatic scaling** with **pre-warmed instances** instead. Keep apps stateless (sessions in Redis), and turn **ARR affinity off**.

**Q5. Design a private, secure web app in App Service for a regulated product.**
**A:** **Inbound**: Front Door Premium (WAF) → **Private Link** → the app's **Private Endpoint**, with **public network access disabled**, so the app is reachable only through the WAF. **Outbound**: **VNet integration** (delegated subnet) with **Route all** through **Azure Firewall**, a NAT Gateway for a static IP, and SQL/Storage/Key Vault by **Private Endpoints + Private DNS**. **Identity**: managed identity everywhere, **Easy Auth with Entra ID**, no secrets (Key Vault references for the unavoidable ones). Add Defender for App Service, diagnostic logs to Log Analytics, policy to deny public access, and **HTTPS-only/TLS 1.2** with basic auth disabled.

**Q6. How do you handle secrets in App Service without storing them in config? Step by step.**
**A:** Turn on the **managed identity**: web app → **Settings → Identity → System assigned → On → Save**. Give it access: **Key Vault → Access control (IAM) → + Add → Add role assignment → Key Vault Secrets User → Managed identity → select the app**. In the app: **Settings → Environment variables → App settings → + Add**: Name `DB_PASSWORD`, Value `@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/db-password/)` → **Apply → Confirm**. The status should show a green check (Key Vault reference resolved). Use versionless URIs so rotation propagates (refreshed within a day, or restart/redeploy to force). Better still, use **managed identity auth to the database** and have no password.

**Q7. How do you add a custom domain with TLS? Step by step.**
**A:** First create DNS records at your DNS (note #5): **CNAME `www` → `<app>.azurewebsites.net`** and **TXT `asuid.www` → Custom Domain Verification ID** (shown in the app's Custom domains page). Then **Settings → Custom domains → + Add custom domain**: Domain provider **All other domain services**, TLS/SSL certificate **App Service Managed Certificate**, TLS/SSL type **SNI SSL**, enter the domain → **Validate → Add**. Under **Settings → Certificates** confirm the managed cert (auto-renewed), and turn on **HTTPS Only** with **Minimum TLS 1.2**. For apex or wildcard domains use a Key Vault certificate. Behind Front Door, the custom domain lives on Front Door instead.

**Q8. The app is slow or returns 502/503 intermittently. How do you troubleshoot?**
**A:** Start at **Diagnose and solve problems** (Availability and Performance, CPU and memory detectors), then the **metrics** (CPU, memory working set, response time, Http5xx, connections) to see whether the plan is saturated (scale out or fix the leak). Check **Application Insights** (failed dependencies, slow requests, exceptions), **Log stream** and **Kudu** (process explorer, memory dump). Typical causes: **cold start without Always On**, instances unhealthy (set the **Health check** path), **SNAT port exhaustion** on outbound calls, a noisy neighbour app in the same plan (split the plan), slow DB queries, or a bad deployment (swap back). Use **Autoheal** as a stopgap, not a fix.

**Q9. What is SNAT port exhaustion in App Service, and how do you fix it?**
**A:** Each instance gets a **limited pool of SNAT ports** (128 preallocated) for outbound connections to public endpoints, so apps that open many short-lived connections (to the same destination IP:port) hit timeouts and intermittent failures. Detect it with the **Diagnose and solve problems → SNAT Port Exhaustion** detector. Fix: **reuse connections** (HttpClient singleton, connection pooling, keep-alive), use **Private Endpoints/Service Endpoints** for Azure services (no SNAT), and enable **VNet integration with Route all + a NAT Gateway** (about 64k ports per IP) for the rest. Scaling out also helps, since the pool is per instance.

**Q10. Set up CI/CD to App Service with GitHub Actions without stored secrets. Step by step.**
**A:** Create an Entra app with a **federated credential** for your repo/environment (note #2) and give it **Website Contributor** on the web app or RG. In the app, open **Deployment → Deployment Center** → Source **GitHub**, select Org/Repo/Branch, choose **User-assigned identity** (OIDC) for authentication → **Save**, which commits the workflow. The pipeline uses `azure/login` (OIDC) then `azure/webapps-deploy` to the **`staging` slot**, runs smoke tests, then `az webapp deployment slot swap`. For containers push to ACR, then deploy by digest. Disable basic-auth publishing profiles, and protect the `production` environment with required reviewers.

**Q11. How do you make an App Service workload highly available across zones and regions?**
**A:** In a region: **Premium v3 with zone redundancy** and **3+ instances**, zone-redundant dependencies (SQL zone-redundant, ZRS storage), and **Health check** to evict bad instances. Across regions: deploy **two apps/plans in two regions** with the same IaC, behind **Front Door** (active-active or active-passive, health probes at `/healthz`), with data replication (Cosmos DB multi-region or SQL failover group), and **Key Vault/ACR** replicated per region. Lock the origin to Front Door (access restriction by `AzureFrontDoor.Backend` + `X-Azure-FDID`, or Private Link). Test failover and record RTO and RPO.

**Q12. How do you control App Service cost, and when do you need an ASE?**
**A:** **Pack apps densely** into shared plans (Premium v3 with room for CPU and memory), but isolate noisy or critical apps in their own plan. Use **autoscale** and **scheduled scale-in** at night, **Reserved Instances/Savings Plan** for Premium v3 baseline, delete idle slots and dev plans (use Free/Basic, or stop them), and watch **Cost Analysis by tag**. Choose an **ASE v3** only for strict **network isolation, single-tenancy compliance, or very large scale** (many instances/high throughput), since it adds cost. Otherwise, Private Endpoint + VNet integration + WAF gives enough isolation on the multi-tenant offering.
