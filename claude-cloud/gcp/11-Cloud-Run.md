# 11. Cloud Run

## Main Service – Cloud Run
Cloud Run is a fully managed **serverless container platform**, built on the **Knative API** and running on Google's infrastructure with **gVisor/microVM sandboxing**. It runs any **stateless container that listens on `$PORT`**. It **autoscales from zero to thousands of instances** based on concurrent requests, and is **billed per 100ms of CPU/memory** (request-based) or per instance lifetime (instance-based). There are no clusters, nodes or patching to manage. Built in: HTTPS endpoints, traffic splitting, revisions and IAM-based invocation. It supports **Services** (request-driven), **Jobs** (run-to-completion) and **Worker Pools** (pull-based background work).

---

## Entities and Sub-Entities

### 1. Service
- A long-running, request-driven app with a **stable HTTPS URL** (`https://SERVICE-HASH.REGION.run.app`) and optional custom domains. It is regional, and serves HTTP/1.1, **HTTP/2 (gRPC), WebSockets and server-streaming**.
- Each deploy creates a new **immutable revision**. The service manages **traffic routing** between revisions.

### 2. Revision
- An **immutable snapshot** of the container image digest plus its config (env vars, CPU/memory, concurrency, SA, secrets, scaling). It is the unit of **rollback and traffic splitting**.
- **Revision tags**: named URLs (`https://canary---svc-hash.run.app`) for **testing a revision before giving it any production traffic**.

### 3. Traffic Management
- **Traffic splitting**: route percentages across revisions (e.g., 90% stable / 10% new) for **canary or blue-green**. Rollback is instant: move 100% back to the old revision.
- **`--no-traffic` deploy**: deploy a new revision with 0% traffic, test it through its tag URL, then gradually migrate traffic. **Latest revision** mode sends all traffic to new deployments automatically.

### 4. Container Instance
- A running copy of a revision, sandboxed with **gVisor (1st gen)** or a **microVM with full Linux compatibility (2nd gen execution environment)**. The 2nd gen environment adds better networking/CPU performance and NFS/GCS FUSE mounts.
- **Container contract**: listen on `0.0.0.0:$PORT`, be **stateless**, use the **in-memory** filesystem (writes use RAM), and handle **SIGTERM** (10s grace) for graceful shutdown.
- **Sidecars (multi-container)**: up to 10 containers per instance, with one ingress container. Used for proxies, OpenTelemetry collectors or the Cloud SQL proxy.

### 5. Autoscaling
- Scales on **concurrent in-flight requests** and **CPU utilization (60% target)**. **Scale to zero** after idle (cold starts on the next request).
- **Min instances**: keep N instances warm to **remove cold starts** for latency-sensitive APIs (you pay for idle time at a lower rate). **Max instances**: cap scaling to **protect downstream DBs** and control cost.
- **Cold start mitigation**: min instances, **startup CPU boost**, smaller images, lazy initialization, and lighter runtimes (Go, or Java with GraalVM/CRaC).

### 6. Concurrency
- **Max concurrent requests per instance** (default **80**, max 1000). Higher concurrency means fewer instances and lower cost, but the app must be **thread-safe** and have enough CPU/memory.
- Set **concurrency=1** for CPU-heavy or non-thread-safe workloads (this was the Cloud Functions gen1 model). Tune it with load tests.

### 7. CPU Allocation (Billing Model)
- **Request-based billing (CPU only during requests)**: CPU is throttled outside requests. The cheapest option for request/response APIs. **Background threads after the response will stall.**
- **Instance-based billing (CPU always allocated)**: CPU is available for the whole instance lifetime. Needed for **background tasks, async processing, in-memory caches, OpenTelemetry flushes**. Billed differently (no per-request fee).
- **Resources**: up to **8 vCPU / 32 GiB** memory, plus **GPU support (NVIDIA L4)** for AI inference with scale to zero.

### 8. Cloud Run Jobs
- **Run-to-completion** containers (batch, ETL, migrations, scheduled reports) that don't serve HTTP. Executions can run **parallel tasks** (`--tasks=N`, each gets `CLOUD_RUN_TASK_INDEX` for sharding).
- **Task timeout** (up to 7 days for jobs), **max retries per task**, triggered by **Cloud Scheduler**, Workflows, or manually. Each run is an **Execution**.

### 9. Worker Pools
- Always-on, **non-HTTP** background instances for **pull-based workloads** (Pub/Sub pull, Kafka consumers, queue workers). No public endpoint and no request-based autoscaling (scaled manually or by an external autoscaler).

### 10. Ingress Controls
- **All**: reachable from the internet. **Internal**: only from the **same VPC/Shared VPC, VPC-SC perimeter, internal LBs, Pub/Sub/Eventarc/Scheduler/Workflows** in the project. **Internal and Cloud Load Balancing**: internal + traffic from external Application LB.
- Combine **Internal + LB** with Cloud Armor/IAP on the LB so nobody can **bypass the WAF** through the default `run.app` URL. You can also **disable the default URL** completely.

### 11. Authentication (Invoker IAM)
- **Public**: `allUsers` gets `roles/run.invoker` (public websites/APIs, blocked by Domain Restricted Sharing unless an exception is made).
- **Authenticated (default for private services)**: callers present a **Google-signed OIDC ID token** (`audience = service URL`) and need `roles/run.invoker`. Used for **service-to-service auth**, Pub/Sub push, Scheduler and Eventarc.
- **IAP on Cloud Run**: user-facing authentication (Google/Workforce identities) directly on the service, without needing an LB.

### 12. Service Identity
- Every revision runs as a **service account** (default: the Compute default SA, which has Editor, so **always use a dedicated least-privilege SA**). Code gets credentials automatically through the metadata server, using ADC.

### 13. Networking – Egress
- **Direct VPC egress** (recommended): instances get IPs **directly in a VPC subnet**. No connector VMs, lower latency, cost scales to zero. **Serverless VPC Access connector**: the older managed-VM bridge.
- **Egress setting**: `private-ranges-only` (only RFC1918 goes through the VPC) or `all-traffic` (everything goes through the VPC, so you can use **Cloud NAT for a static egress IP** and firewall/VPC-SC control).

### 14. Configuration and Secrets
- **Environment variables**, **Secret Manager integration** (mount as an **env var at startup** or a **volume file**; volume mounts with `latest` pick up rotations), and **Cloud SQL connections** (built-in Unix socket through the Auth Proxy).
- **Volume mounts**: in-memory (emptyDir), **Cloud Storage FUSE**, **NFS (Filestore)**, for shared or large file access.
- **Request timeout**: default 5 min, max **60 min** for services. Long work should go to Jobs or async processing.

### 15. Triggers and Integrations
- **Eventarc**: routes events (GCS object finalize, Pub/Sub, **Audit Log events**, 100+ sources) to Cloud Run as **CloudEvents** over HTTP.
- **Pub/Sub push subscriptions** (OIDC-authenticated), **Cloud Scheduler** (cron via HTTP/OIDC), **Cloud Tasks** (rate-controlled async queues with retries), and **Workflows** orchestration.

### 16. Observability and Deployment
- Built-in **Cloud Logging** (stdout/stderr, structured JSON → severity/trace correlation), **request metrics** (latency, request count, instance count, container CPU/memory utilization, cold starts) and **Cloud Trace** integration.
- **Source deploy** (`gcloud run deploy --source .` → Cloud Build + Buildpacks → Artifact Registry), **YAML (Knative spec)**, Terraform, and **Cloud Deploy** pipelines with canary strategies. **Binary Authorization** is supported.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you deploy a container to Cloud Run from the Console? Step by step.**
**A:** ☰ **Cloud Run** → **DEPLOY CONTAINER → Service** (or **+ CREATE SERVICE**). Choose **Deploy one revision from an existing container image** → **SELECT** the image from Artifact Registry. Enter a Service name and **Region**. **Authentication**: **Require authentication** (private) or Allow unauthenticated. **Billing: Request-based**. **Service scaling**: min 1 / max 50. **Ingress: Internal and Cloud Load Balancing**. Expand **Container(s), Volumes, Networking, Security**: set the port, memory/CPU, **concurrency**, env vars, **Reference a secret**, **Networking → Connect to a VPC (Direct VPC egress)**, **Security → Service account** (dedicated SA) → **CREATE**.

**Q2. How do you do a canary release on Cloud Run?**
**A:** Deploy the new revision **with no traffic**: `gcloud run deploy svc --image=...:v2 --no-traffic --tag=canary`. Test it through `https://canary---svc-xyz.run.app`. In the Console: Service → **REVISIONS** tab → **MANAGE TRAFFIC** → set the new revision to **10%** → **SAVE**. Watch the **error rate and p95 latency** per revision in Cloud Monitoring, then move to 50% → 100%. **Rollback**: MANAGE TRAFFIC → 100% to the previous revision (instant, no rebuild). Automate it with **Cloud Deploy canary**.

**Q3. Users complain about slow first requests (cold starts). How do you fix it?**
**A:** 1) Set **min instances ≥ 1** (or more during peak hours) to keep instances warm. 2) Enable **Startup CPU boost**. 3) **Shrink the image** (distroless/alpine, multi-stage builds) and **lazy-load** heavy dependencies. 4) Use faster-starting runtimes (Go, Node, or Java with Spring Native/GraalVM). 5) Keep connection pools warm and **avoid synchronous work during init**. 6) Raise **concurrency** so fewer new instances are needed. Measure with the `container/startup_latencies` metric and request latency percentiles.

**Q4. Cloud Run is overwhelming your Cloud SQL database during traffic spikes. What do you do?**
**A:** Cloud Run can scale to hundreds of instances, and each opens DB connections, so you exhaust `max_connections`. Fixes: set **max instances** (instances × pool size < DB limit), use **small connection pools** per instance (e.g., 5), raise **concurrency** to reuse connections, use the **Cloud SQL Auth Proxy/connector**, and put **Cloud SQL Managed Connection Pooling**/PgBouncer in front. For writes, **buffer through Pub/Sub or Cloud Tasks** to smooth load. Monitor DB connections and add **read replicas** for reads.

**Q5. How do you implement secure service-to-service calls between Cloud Run services?**
**A:** Make the callee **private** (require auth, ingress **internal**). Grant the caller's service account **`roles/run.invoker` on the callee service only**. The caller fetches an **OIDC ID token** from the metadata server (`audience = callee URL`) and sends it as `Authorization: Bearer`. Cloud Run verifies it before your code runs. With **Direct VPC egress (all-traffic)** + internal ingress, traffic stays private. No API keys or shared secrets.

**Q6. Background work after returning the HTTP response doesn't complete. Why?**
**A:** With **request-based billing**, **CPU is throttled to near zero after the response is sent**, so background threads, async tasks, telemetry flushes and goroutines stall. Fixes: switch to **instance-based billing (CPU always allocated)**, **or** offload the work to **Cloud Tasks/Pub/Sub** that triggers another endpoint, **or** use **Cloud Run Jobs**/Worker Pools for long-running background processing. Finish critical work **before** sending the response.

**Q7. How do you run a scheduled batch job on Cloud Run?**
**A:** ☰ **Cloud Run → DEPLOY CONTAINER → Job** (or **JOBS** tab → **+ CREATE JOB**) → select the image, name, region → **Tasks: number of tasks / parallelism**, **Task timeout**, **Max retries** → **Security**: dedicated SA → **CREATE**. Then open the job → **TRIGGERS** tab → **ADD SCHEDULER TRIGGER** → cron `0 2 * * *`, timezone, invoker SA → **CREATE**. Shard the work with `CLOUD_RUN_TASK_INDEX`/`CLOUD_RUN_TASK_COUNT`, and make tasks **idempotent** for safe retries.

**Q8. When do you choose Cloud Run vs GKE vs Cloud Functions?**
**A:** **Cloud Run**: stateless HTTP/gRPC/event-driven containers, spiky traffic, scale to zero, small platform teams. The **default choice for most microservices**. **GKE**: complex platforms that need **stateful workloads, custom networking/service mesh, DaemonSets, GPUs at scale, multi-tenancy**, or many always-on services where node-level economics win. **Cloud Functions (now Cloud Run functions)**: single-purpose **event glue code** without managing containers. Many product companies use Cloud Run for APIs and GKE for the core platform, both on one CI/CD pipeline.

**Q9. How do you give a Cloud Run service a static outbound IP for partner allowlisting?**
**A:** Configure **Direct VPC egress** (or a VPC connector) with **egress = all-traffic**, so all outbound traffic goes through your VPC. Create a **Cloud Router + Cloud NAT** in that region and subnet with **manually reserved static external IPs**. Partners allowlist those NAT IPs. Watch NAT port usage at high concurrency. This also lets you apply **VPC firewall egress rules** and VPC-SC to Cloud Run traffic.

**Q10. How do you secure and govern Cloud Run services across a product company?**
**A:** Use **dedicated least-privilege SAs** per service, **private by default** (`roles/run.invoker` only to known callers), and **ingress internal / internal+LB** with **Cloud Armor** on a global LB for public endpoints. Store secrets in **Secret Manager**, not env literals. Enforce **Binary Authorization** (only images built and scanned by CI) and **Artifact Registry vulnerability scanning**. Org policies: **`run.allowedIngress`**, **`run.allowedVPCEgress`**, and Domain Restricted Sharing to stop `allUsers`. Deploy only through Terraform/Cloud Deploy, with audit logs.
