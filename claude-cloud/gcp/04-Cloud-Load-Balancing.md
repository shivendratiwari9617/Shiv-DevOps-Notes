# 4. Cloud Load Balancing

## Main Service – Cloud Load Balancing
Cloud Load Balancing is a fully distributed, software-defined LB service with **no pre-warming and no single appliance**. Global external LBs use a **single anycast IP** served from Google's edge (GFE/Envoy), so users enter at the nearest PoP. It offers **L7 (HTTP/S, Envoy-based proxy)** and **L4 (TCP/UDP: proxy or passthrough/Maglev)** options in **global/regional** and **external/internal** flavors. It is built as a chain of resources: **Forwarding Rule → Target Proxy → URL Map → Backend Service → Backends (MIG/NEG)**.

---

## Entities and Sub-Entities

### 1. Load Balancer Types (choose by layer, scope and exposure)
- **Global External Application LB (HTTP/S)**: an L7 Envoy-based proxy at Google's edge with a global anycast IP. Supports Cloud CDN, Cloud Armor, multi-region failover and advanced traffic management.
- **Regional External / Internal Application LB**: an L7 Envoy proxy in a single region using a **proxy-only subnet**. The internal version handles east-west microservice traffic inside the VPC.
- **Cross-region Internal Application LB**: an internal L7 LB with global backends and regional frontends, for multi-region internal HA.
- **External/Internal Proxy Network LB**: L4 TCP proxy (with optional SSL offload) that terminates the connection at the proxy. Used for non-HTTP TCP services that need global reach.
- **External Passthrough Network LB**: L4 **Maglev**-based, regional, **does not terminate** connections. It preserves the client source IP, supports TCP/UDP/ESP/ICMP, and return traffic goes **Direct Server Return**.
- **Internal Passthrough Network LB (ILB)**: an L4 regional private LB. It is also used as a **next hop** for routing to NVAs/firewalls.

### 2. Forwarding Rule (Frontend)
- The **IP address + protocol + port** that receives traffic, pointing to a target proxy (proxy LBs) or a backend service (passthrough LBs).
- **Global vs Regional** and **External vs Internal (`loadBalancingScheme`)**: `EXTERNAL_MANAGED` (Envoy-based, current), `EXTERNAL` (classic), `INTERNAL`, `INTERNAL_MANAGED`. Reserve a **static IP** so DNS stays stable.

### 3. Target Proxy
- **Target HTTP(S) Proxy**: terminates client connections and references the **URL map**. The HTTPS proxy also holds **SSL certificates** and the **SSL policy**.
- **Target TCP/SSL Proxy**: L4 proxies for proxy network LBs.
- **SSL Policy**: controls minimum TLS version (e.g., TLS 1.2) and cipher profile (COMPATIBLE/MODERN/RESTRICTED/CUSTOM) for compliance.

### 4. SSL Certificates
- **Google-managed certificates**: automatically provisioned and renewed (Let's Encrypt-style). The domain's DNS must point to the LB IP.
- **Self-managed certificates**: you upload the cert and key (e.g., EV/wildcard from a corporate CA). Rotation is your job.
- **Certificate Manager**: scales to thousands of certs with **certificate maps** (SNI to cert), **DNS authorization** (so certs can be issued *before* the DNS cutover) and wildcard support. Used for SaaS custom domains.

### 5. URL Map (Routing Rules)
- The L7 routing table: **host rules → path matchers → path rules/route rules → backend service/bucket**. Example: `api.x.com/v1/*` → `api-v1-backend`.
- **Advanced traffic management**: weighted traffic splitting (**canary 90/10**), header/cookie-based routing, URL rewrites, redirects (HTTP→HTTPS), **fault injection**, request mirroring, retries and timeouts.
- **Default service**: the catch-all backend used when nothing else matches.

### 6. Backend Service
- Defines **how traffic is distributed** to backends: protocol (HTTP/HTTPS/HTTP2/gRPC/TCP), named port, timeout, **health check**, **balancing mode**, **session affinity** and **connection draining**.
- **Balancing mode**: `UTILIZATION` (CPU-based, instance groups), `RATE` (max RPS per instance/endpoint) or `CONNECTION` (L4). Together with **capacity scaler** (0–1), it controls spillover and lets you drain a backend.
- **Session affinity**: NONE, CLIENT_IP, GENERATED_COOKIE, HEADER_FIELD, HTTP_COOKIE or STRONG_COOKIE. Used for sticky sessions, best effort only.
- **Locality LB policy**: ROUND_ROBIN, LEAST_REQUEST, RING_HASH, MAGLEV or WEIGHTED_MAGLEV (Envoy-based LBs).
- **Outlier detection**: automatically ejects unhealthy endpoints based on consecutive 5xx/errors (circuit breaking at the LB).
- **Connection draining timeout**: how long in-flight requests have to finish when a backend is removed. Important for zero-downtime deploys.
- **Cloud CDN / Cloud Armor / IAP**: enabled **per backend service** (security policy attached here).

### 7. Backend Bucket
- A **GCS bucket** used as a backend for static content (SPA, images), usually with **Cloud CDN enabled**. Routed by the URL map (e.g., `/static/*`).

### 8. Backends
- **Managed Instance Group (MIG)**: zonal or regional group of identical VMs with autoscaling and autohealing. A classic backend.
- **Network Endpoint Groups (NEGs)**: endpoint-level backends:
  - **Zonal NEG (GCE_VM_IP_PORT)**: IP:port endpoints. GKE **container-native LB** sends traffic straight to **Pod IPs**, skipping kube-proxy/iptables hops, which gives better latency and health checks.
  - **Serverless NEG**: points to **Cloud Run / Cloud Functions / App Engine** so serverless services sit behind a global LB with Armor/CDN/custom domains.
  - **Internet NEG**: an external FQDN/IP endpoint (on-prem or another cloud origin), e.g. for CDN in front of a third-party origin.
  - **Hybrid connectivity NEG (NON_GCP_PRIVATE_IP_PORT)**: on-prem endpoints reached over VPN/Interconnect, for hybrid load balancing.
  - **PSC NEG**: a backend that points to a Private Service Connect published service or a Google API.

### 9. Health Checks
- Probes (HTTP/HTTPS/HTTP2/gRPC/TCP/SSL) with **interval, timeout, healthy/unhealthy thresholds** and a request path (e.g., `/healthz`). Only healthy backends receive traffic.
- Probes come from **`35.191.0.0/16` and `130.211.0.0/22`**. A firewall rule **must allow** these ranges, or every backend shows UNHEALTHY. This is a very common outage cause.
- **LB health check vs MIG autohealing health check**: the first controls traffic routing, the second recreates VMs. Use separate, more lenient thresholds for autohealing.

### 10. Proxy-only Subnet
- A dedicated subnet (`purpose=REGIONAL_MANAGED_PROXY`, e.g. /23) where regional Envoy proxies get their IPs. **Required** for regional and internal Application LBs and regional proxy LBs.
- Backends see the proxy IPs as the source, so firewall rules must allow the proxy-only range. The client IP is passed in `X-Forwarded-For`.

### 11. Supporting Features
- **Cloud Armor**: WAF/DDoS security policies at the edge for the backend service (covered in detail in service 8).
- **Cloud CDN**: edge caching on the backend service/bucket (covered in service 8).
- **Identity-Aware Proxy (IAP)**: zero-trust authentication in front of the backend service. Users authenticate with Google/IdP before reaching the app.
- **LB Logging and Monitoring**: per-request logs (status, latency, `statusDetails` such as `backend_timeout`, `failed_to_pick_backend`) and metrics for SLOs.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Global External HTTPS Load Balancer from the Console? Step by step.**
**A:** ☰ **Network services → Load balancing** → **+ CREATE LOAD BALANCER** → **Application Load Balancer (HTTP/S)** → **Public facing (external)** → **Global** → **Global external Application LB** → **CONFIGURE**. **Frontend configuration**: Protocol **HTTPS**, IP **create a static IP**, Certificate → **CREATE A NEW CERTIFICATE** (Google-managed, enter domain) and check **Enable HTTP to HTTPS redirect**. **Backend configuration** → **CREATE A BACKEND SERVICE**: Backend type (Instance group/Serverless NEG), add the backend, set port, **CREATE A HEALTH CHECK** (`/healthz`), optionally tick Cloud CDN and pick a Cloud Armor policy → **CREATE**. **Routing rules**: host/path rules → **CREATE**. Then point the DNS A record to the static IP and wait for the cert to become ACTIVE.

**Q2. All backends show UNHEALTHY after you create the LB. What do you check?**
**A:** 1) A **firewall rule allowing `35.191.0.0/16` and `130.211.0.0/22`** (plus the proxy-only subnet for regional LBs) on the health-check port to the backend targets. This is the #1 cause. 2) The health check port/path matches the app and returns **200** (not a 301 redirect or 401). 3) The **named port** on the instance group matches the backend service. 4) The app listens on `0.0.0.0`, not `127.0.0.1`. 5) Use LB logs (`statusDetails`) and the **Backend health** view on the backend service details page.

**Q3. How do you do a canary release of 10% traffic using the LB?**
**A:** Create two backend services (`app-v1`, `app-v2`). In the **URL map route rule**, use `weightedBackendServices` with weights 90/10. In the Console: open the LB → **EDIT** → **Routing rules** → **Advanced host and path rule** → define the route action with weights → **UPDATE**. Watch the **error rate/latency SLIs** per backend in Cloud Monitoring, then shift gradually (10→25→50→100) or roll back instantly by setting the weight to 0. For header-based canaries (internal users first), match on `x-canary: true`.

**Q4. Global vs Regional, and Proxy vs Passthrough – how do you choose?**
**A:** **HTTP(S) public traffic for global users** → Global External Application LB (anycast, CDN, Armor). **Data residency or a single region** → Regional External Application LB. **Internal microservices** → Internal Application LB (or a mesh). **Non-HTTP TCP/UDP that needs the client source IP preserved** (gaming, VoIP, syslog) → **Passthrough Network LB**. **Global TCP with TLS offload** → Proxy Network LB. **Routing to firewall appliances** → Internal passthrough LB as a next hop.

**Q5. How do you expose a GKE service through a Global LB with best performance?**
**A:** Use **container-native load balancing with NEGs** (default on VPC-native clusters). The LB targets Pod IPs directly, avoiding the double hop through NodePort/kube-proxy, and health-checks real pods. Configure it through the **Gateway API** (`gatewayClassName: gke-l7-global-external-managed`) + `HTTPRoute`, or a legacy Ingress. Attach Cloud Armor/CDN/IAP with `GCPBackendPolicy` or `BackendConfig`. For multi-cluster setups, use **Multi-cluster Gateway** with fleet-based failover.

**Q6. Users get intermittent 502 errors. How do you troubleshoot?**
**A:** Check the **LB request logs** in Cloud Logging, filtering `resource.type="http_load_balancer" httpRequest.status=502`, and read **`jsonPayload.statusDetails`**: `backend_connection_closed_before_data_sent_to_client` usually means the backend **keepalive timeout is shorter than the LB's** (fix: set the app keepalive above **620s**). `failed_to_pick_backend` means no healthy backends. `backend_timeout` means you need to raise the backend service timeout or fix slow requests. Also check connection draining during deploys and backend CPU/memory saturation.

**Q7. How do you put Cloud Run behind a global LB with a custom domain and WAF?**
**A:** Create a **Serverless NEG**: in the LB wizard, go to Backend → **CREATE A BACKEND SERVICE** → Backend type **Serverless network endpoint group** → **CREATE SERVERLESS NETWORK ENDPOINT GROUP** → region + select the Cloud Run service. Attach a **Cloud Armor** policy and enable CDN if needed. Use a Google-managed cert for the custom domain. Set Cloud Run **ingress to "Internal and Cloud Load Balancing"** so nobody can bypass the LB through the `run.app` URL. For multi-region, add serverless NEGs from several regions to the same backend service.

**Q8. How do you achieve zero-downtime deployments behind a load balancer?**
**A:** Set a **connection draining** timeout (e.g., 30–60s) on the backend service and handle **SIGTERM gracefully** in the app (fail readiness first, then finish in-flight requests). Use **MIG rolling updates** with `maxUnavailable=0, maxSurge=N`, or GKE rolling updates with readiness probes plus `preStop` sleeps. Use proper **health checks** so new instances get traffic only when they are ready. For risky changes, use **weighted traffic splitting** for canary or blue/green.

**Q9. How do you design multi-region active-active HA with automatic failover?**
**A:** Use a **Global External Application LB** with one backend service containing backends (MIGs/NEGs) in **two or more regions**. The GFE routes users to the **closest healthy region** and **spills over or fails over automatically** when a region is unhealthy or at capacity (based on balancing mode/max rate). Make the data layer multi-region too (Spanner/AlloyDB cross-region replicas/Firestore multi-region). Test failover regularly with **capacity scaler = 0** game days. Track a global availability SLO.

**Q10. How do you manage TLS certificates at scale, e.g. SaaS custom domains for thousands of customers?**
**A:** Use **Certificate Manager** with **certificate maps** attached to the target HTTPS proxy, which supports thousands of certs selected by **SNI**. Use **DNS authorization** so certs can be issued before the customer's DNS points to you, and so wildcard certs are possible. Google-managed certs **renew automatically**. Monitor expiry and provisioning state with alerts. Enforce TLS 1.2+ with an **SSL policy** (MODERN/RESTRICTED profile). Manage all of it in Terraform, with the certificate lifecycle driven by the onboarding API.
