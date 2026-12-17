# 4. Azure Load Balancing Services

## Main Service – Load Balancer, Application Gateway, Front Door, Traffic Manager
Azure has **four load-balancing services**, and the exam-style answer is to choose by two questions: **scope** (regional or global) and **layer** (L4 TCP/UDP or L7 HTTP/S).
- **Azure Load Balancer**: regional **L4**.
- **Application Gateway**: regional **L7** (+ WAF).
- **Front Door**: global **L7** (anycast edge, CDN, WAF).
- **Traffic Manager**: global **DNS-based** routing (no data-path proxy).

A typical production stack combines them: **Front Door (global) → Application Gateway (regional, WAF) → AKS/VMSS behind an internal Load Balancer.**

---

## Entities and Sub-Entities

### A. Azure Load Balancer (L4, regional)
- A **Standard SKU** (Basic is retired) zone-redundant layer-4 balancer using a **5-tuple hash** (source IP/port, destination IP/port, protocol). It is **secure by default**: inbound traffic is blocked until an NSG allows it.
- **Public LB** (internet-facing) and **Internal LB** (private frontend IP in a subnet). **Cross-region LB** (global tier) puts one anycast IP in front of regional public LBs. **Gateway LB** chains NVAs (firewall appliances) transparently.
- **Frontend IP configuration**: the public or private IP that clients connect to (can be zone-redundant or zonal).
- **Backend pool**: the NICs or IPs of VMs/VMSS instances that receive traffic.
- **Health probe**: TCP, HTTP or HTTPS check from `168.63.129.16`. An unhealthy instance stops receiving **new** flows. The probe must be allowed in the NSG (`AzureLoadBalancer` service tag).
- **Load-balancing rule**: frontend IP:port → backend pool:port, with session persistence (None / Client IP / Client IP + protocol), idle timeout (4–30 min), TCP reset and **Floating IP** (Direct Server Return, for SQL Always On).
- **Inbound NAT rule**: maps a frontend port to one specific VM (e.g., 50001 → VM1:22). **Outbound rule**: controls SNAT for backend VMs (use a NAT Gateway instead where possible). **HA ports**: a rule for all ports and protocols on an internal Standard LB, used with NVAs.

### B. Azure Application Gateway (L7, regional)
- A regional **HTTP/HTTPS reverse proxy and ADC** with **v2 SKU** (autoscaling, zone redundancy, static VIP, header rewrite) and an optional **WAF_v2**. It lives in a **dedicated subnet** (`/24` recommended). v1 is retired.
- **Frontend IP configuration**: public and/or private IP. **Listener**: port + protocol + (optional) hostname + TLS certificate. Types: *Basic* or *Multi-site* (host-based).
- **Request routing rule**: binds a listener to a backend. *Basic* sends everything to one backend, and *Path-based* uses a **URL path map** (`/api/*` → pool A, `/img/*` → pool B).
- **Backend pool**: IPs, FQDNs, VMs, VMSS or App Service. **Backend settings (HTTP settings)**: protocol, port, cookie affinity, connection draining, request timeout, host-header override, trusted root certificate for end-to-end TLS.
- **Health probe**: custom HTTP(S) path and match conditions (status code/body). Without it, the default probe may report a false state.
- **Rewrite rule sets** (headers/URL), **Redirect** (HTTP→HTTPS), **TLS termination or end-to-end TLS**, and **Key Vault certificate integration** through a managed identity.
- **WAF Policy**: OWASP **Core Rule Set / Default Rule Set**, bot protection, custom rules (geo, IP, rate limit), exclusions. **Detection** mode logs only and **Prevention** mode blocks. Policy can be applied per gateway, listener or path.
- **Application Gateway for Containers (AGC)**: the successor to AGIC for AKS ingress and Gateway API, with near-real-time pod updates.

### C. Azure Front Door (L7, global)
- A global **anycast** entry point at Microsoft edge POPs, with TCP/TLS termination near the user, **split-TCP** acceleration, caching (CDN), routing and **WAF**. **Standard** and **Premium** tiers (Premium adds Private Link to origins, bot protection and managed rule sets).
- **Profile → Endpoint** (`*.azurefd.net`) → **Route** (domains + path patterns + protocol → origin group). **Custom domains** use Azure-managed or BYO certificates (Key Vault).
- **Origin group**: a set of **origins** (App Service, AKS ingress, Storage, App Gateway, any public host) with a **health probe** and load-balancing settings (latency sensitivity, sample size). Routing: **priority, weight, latency-based** and session affinity.
- **Rule sets**: conditions/actions (URL redirect, rewrite, header modification, cache override, route override).
- **WAF policy** with managed rules (DRS), bot manager and **rate limiting**, and **Private Link origins** (Premium) so the origin has no public exposure.

### D. Azure Traffic Manager (DNS-based, global)
- Returns a DNS answer according to the routing method and endpoint health. It **does not proxy traffic**, so it is protocol-agnostic (any TCP/UDP service with a DNS name). Failover time depends on **DNS TTL** and client caching.
- **Profile → Endpoints**: Azure endpoints, External endpoints and Nested profiles.
- **Routing methods**: **Priority** (active-passive), **Weighted** (canary/blue-green), **Performance** (lowest latency), **Geographic** (data sovereignty), **Multivalue** and **Subnet** (by source IP).
- **Endpoint monitoring**: HTTP/HTTPS/TCP probe with interval, tolerated failures and timeout.

### E. Cross-Cutting Concepts
- **TLS**: *offload* (terminate at the edge, plain HTTP behind) vs *end-to-end* (re-encrypt to the backend, needed for compliance). Preserve the client IP through **`X-Forwarded-For`** (App Gateway, Front Door) and the original host through **`X-Forwarded-Host`**.
- **Zone redundancy**: spread across Availability Zones for an in-region HA SLA. **Health probes** are the core of failover for all four services.
- **Lock down the origin**: allow only the `AzureFrontDoor.Backend` service tag and validate the `X-Azure-FDID` header, or use Private Link. Without it, attackers bypass the WAF.

---

## Interview Questions – Product-Company Mindset

**Q1. Which Azure load-balancing service do you choose for a given workload?**
**A:** Ask **global or regional?** and **L4 or L7?** TCP/UDP inside a region (databases, game servers, internal APIs) → **Load Balancer**. HTTP(S) with WAF, path routing and TLS offload in a region → **Application Gateway**. A global HTTP app needing edge acceleration, CDN, global WAF and instant failover → **Front Door**. Non-HTTP global failover through DNS (or when you must keep your own data path) → **Traffic Manager**. The strongest answer is a **layered design**: Front Door → App Gateway/AGC → internal LB, each layer with a clear purpose.

**Q2. Design a multi-region, highly available web platform on Azure.**
**A:** **Front Door Premium** with WAF and a custom domain → an origin group with two regional origins (**active-active, latency-based**) → each region has **Application Gateway WAF_v2** or AKS ingress, zone-redundant, over AKS/App Service in 3 AZs → data tier with Cosmos DB multi-region or SQL **Failover Group**. Front Door probes `/healthz` in each region, and a failing region is removed within seconds. The origins accept traffic **only from Front Door** (Private Link or service tag + FDID header). Test it with chaos and failover drills, and define RTO/RPO.

**Q3. How do you create a public Standard Load Balancer from the Portal? Step by step.**
**A:** Search **"Load balancers"** → **+ Create**. On **Basics**, choose Subscription/RG/Name/Region, **SKU: Standard**, **Type: Public**, **Tier: Regional**. On **Frontend IP configuration → + Add**, create a new Standard public IP (zone-redundant). On **Backend pools → + Add**, choose the VNet and add VMs/VMSS NICs. On **Inbound rules → + Add a load balancing rule**, set frontend IP, backend pool, protocol TCP, port 443 → backend port 443, **create a health probe** (HTTP `/healthz`), and session persistence = None → **Save** → **Review + create** → **Create**. Finally add an NSG rule that allows 443 and `AzureLoadBalancer`.

**Q4. How do you create an Application Gateway WAF_v2 with path-based routing? Step by step.**
**A:** Search **"Application gateways"** → **+ Create**. **Basics**: name, region, **Tier: WAF V2**, autoscaling min/max, WAF policy, VNet and a **dedicated subnet**. **Frontends**: type **Public**, new public IP. **Backends → + Add a backend pool** for `api` and `web`. **Configuration → + Add a routing rule**: on **Listener** set name, frontend IP, protocol HTTPS, port 443, certificate (upload or Key Vault), listener type Multi-site, hostname. On **Backend targets**, choose target type **Backend pool**, add **Backend settings** (HTTPS, port, host override, custom probe) and add a **path-based rule** `/api/*` → `api` pool. **Review + create**.

**Q5. Application Gateway returns 502 Bad Gateway. How do you troubleshoot?**
**A:** First check **Monitoring → Backend health** for each pool, and the failing reason shown there. Typical causes are: the probe path returns non-200, the NSG or firewall on the backend blocks the gateway subnet, a certificate mismatch for end-to-end TLS (missing trusted root or wrong SNI/host header), or the backend timeout is too short. The next step is to look at the **access and firewall logs in Log Analytics** (`AzureDiagnostics` / `AGWAccessLogs`) for the error and upstream status. Fix the probe's host header override and path, which most commonly solves it.

**Q6. How do you create Front Door with a WAF in front of an App Service, and secure the origin? Step by step.**
**A:** Search **"Front Door and CDN profiles"** → **+ Create** → **Azure Front Door → Quick create**, tier **Premium**. Enter the endpoint name, **Origin type: App services**, pick the app, and select a **WAF policy** (create new: **Prevention** mode with the DRS ruleset) → **Review + create**. To lock the origin, on the App Service use **Networking → Access restrictions → + Add rule** with Service Tag `AzureFrontDoor.Backend` and an **X-Azure-FDID** header filter equal to your profile's ID. With Premium, use **Private Link** to the origin instead and disable public access.

**Q7. Load Balancer health probe shows all backends down, but the app works locally. Why?**
**A:** The probe comes from **`168.63.129.16`** (the `AzureLoadBalancer` service tag). It is usually blocked by an **NSG deny rule** or by a custom OS firewall rule. Also check that the app listens on the probe port on all interfaces (not only localhost), and that the HTTP probe path returns 200. For Standard LB, remember that inbound is **closed by default**, so the NSG must allow both the probe and the client traffic. Another case is a probe configured on a different port or protocol from the app.

**Q8. How do you do a canary or blue-green release with these services?**
**A:** With **Front Door**, put two origin groups (or origins in one group) and shift **weights** 95/5 → 50/50 → 0/100 while watching error rate and latency SLOs. With **Application Gateway**, use two backend pools and weighted routing through AKS ingress or rule changes. **Traffic Manager Weighted** works too, but DNS TTL makes it slower and coarser. For AKS, a service mesh or Gateway API (**AGC** weighted backends) gives per-request control. Automate rollback on SLO burn alerts from Azure Monitor.

**Q9. Front Door vs Traffic Manager for failover: which is faster and why?**
**A:** **Front Door** is faster. It proxies the traffic at the edge, so it detects an unhealthy origin through probes and reroutes immediately, with no client DNS dependency (seconds). **Traffic Manager** only changes the DNS answer, so clients and resolvers that cache the old answer keep failing until the **TTL** expires (minutes), and it does not support WAF, caching or TLS offload. Choose Traffic Manager only for non-HTTP workloads or when you need geographic or subnet-based DNS routing.

**Q10. How do you manage TLS certificates for Application Gateway and Front Door?**
**A:** Store certificates in **Key Vault**. Give the gateway a **user-assigned managed identity** with `Key Vault Secrets User`, and reference the secret ID (versionless) in the listener, so renewals are picked up automatically. In Front Door, use **Azure-managed certificates** for custom domains (auto-renewed after DNS validation) or **BYO certificates** from Key Vault. Use end-to-end TLS with a trusted CA on the backend, set a minimum of **TLS 1.2** (TLS policy), and alert on certificate expiry 30 days ahead.

**Q11. How do you expose AKS services to the internet on Azure?**
**A:** Options: (1) **Application Gateway for Containers (AGC)** or **AGIC** for native L7 plus WAF and **Gateway API**. (2) The **NGINX ingress / App Routing add-on** behind an **internal LB**, fronted by Application Gateway or **Front Door** (Private Link to the internal LB). (3) A plain **Service type LoadBalancer** for L4 only. A product-company pattern is Front Door Premium (global WAF) → Private Link → internal ingress in AKS, so the cluster has no public IP at all.

**Q12. How do you tune a WAF without breaking production traffic (false positives)?**
**A:** Launch in **Detection mode**, send logs to Log Analytics and review the **FirewallLog** (`ruleId`, `requestUri`, `action`) for a week with real traffic. Add narrow **exclusions** (e.g., a specific request-body field) or disable only the specific rule IDs that false-positive, never a whole rule group. Then switch to **Prevention** per route or listener. Add **custom rules** (rate limit per IP, geo-blocking, bot rules), and re-run the review after every release. Alert on spikes in blocked requests.
