# 26. Cloud Trace, Cloud Profiler and Error Reporting

> The **APM (Application Performance Management)** part of Google Cloud Observability: **Trace** = *where is time spent across services*, **Profiler** = *where is CPU/memory spent inside the code*, **Error Reporting** = *what is crashing and how often*.

---

## A. Cloud Trace

### Main Service – Cloud Trace
Cloud Trace is GCP's **managed distributed tracing system**, based on Google's internal **Dapper**. It collects **latency data for requests as they flow through microservices, load balancers and Google APIs**, builds **end-to-end trace waterfalls**, and generates **latency distributions and automatic analysis reports** (regressions between versions). It accepts **OpenTelemetry (OTLP)** natively through the **Telemetry API**, and Cloud Run, App Engine, the LB and Google API clients emit spans automatically. It answers **"which service or call made this request slow?"**

### Entities and Sub-Entities
- **Trace**: the full record of **one request's end-to-end journey**, identified by a **128-bit trace ID** that is propagated across service boundaries. A trace is a tree of spans.
- **Span**: a single **timed operation** (an HTTP handler, DB query, outbound RPC) with **span ID, parent span ID, name, start/end time, attributes (labels), status, events and span kind** (SERVER/CLIENT/INTERNAL/PRODUCER/CONSUMER).
- **Root span**: the top-level span (often created at the **load balancer** or the first service), and its duration = **end-to-end latency** seen by the user.
- **Context propagation**: trace context passed in headers, **W3C `traceparent`** (standard) or legacy **`X-Cloud-Trace-Context`**. **Broken propagation** (a service that doesn't forward headers) creates **fragmented traces**.
- **Instrumentation**: **OpenTelemetry SDKs** (auto-instrumentation agents for Java/Python/Node/Go/.NET + manual spans) → export through **OTLP to the Telemetry API** or the **OTel Collector** (on GKE: the Google-built OTel Collector). Built-in for Cloud Run/App Engine/LB request spans.
- **Sampling**: controls overhead and cost. Use **head-based probabilistic sampling** (e.g., 1–10% of requests) or **parent-based** (follow the upstream decision). Configure it in the OTel SDK/Collector. **Tail-based sampling** (in the Collector) keeps errors and slow traces.
- **Trace Explorer**: a **latency heatmap/scatter plot**, filters by span name/attributes/latency/status, and a **waterfall view** with linked **logs** (correlated through trace ID in log entries).
- **Analysis reports**: automatic **latency distribution comparisons** (e.g., this week vs last week, version A vs B) that **detect performance regressions**.
- **IAM and pricing**: `roles/cloudtrace.agent` (write spans; give it to workload SAs), `cloudtrace.user` (view). Billed **per million spans ingested** beyond the free tier, so sampling controls cost.

---

## B. Cloud Profiler

### Main Service – Cloud Profiler
Cloud Profiler is a **continuous, low-overhead (<1–5%) statistical profiler** for **production workloads**. It **samples CPU time, heap allocations, threads, contention and wall time** from running apps (Go, Java, Node.js, Python, .NET) across all instances, and shows them as **interactive flame graphs** over time. It answers **"which function/line is burning CPU or memory?"** without reproducing issues locally, which helps **cut compute cost** and **fix latency hotspots**.

### Entities and Sub-Entities
- **Profiler agent**: a **library added to the app** (e.g., `cloud.google.com/go/profiler`, Java agent `-agentpath`, `@google-cloud/profiler`, `googlecloudprofiler` for Python). It collects a profile **about once per minute per deployment**, each sampling ~10s, spread across instances.
- **Deployment**: identified by **service name + version (+ zone)**. Lets you **compare profiles between versions** (e.g., v1.4 vs v1.5 after a deploy) to find regressions.
- **Profile types**:
  - **CPU time**: time spent executing on CPU per function (compute hotspots).
  - **Wall time**: elapsed time including waiting (I/O, locks, sleep). Finds **blocking** code.
  - **Heap**: **live memory** in use by allocation site (memory leaks). **Allocated heap**: total allocations (GC pressure).
  - **Contention**: time spent **waiting on mutexes/locks** (Go/Java). **Threads**: thread counts and states (Java/Go goroutines).
- **Flame graph**: frame width = share of resource usage. **Filters** (focus/hide/highlight functions), **weight** (time range), **compare to** (another version/time) to show the **delta** clearly.
- **IAM and cost**: `roles/cloudprofiler.agent` for workloads. **Profiler is free** (no charge for ingestion).

---

## C. Error Reporting

### Main Service – Error Reporting
Error Reporting **automatically aggregates and analyzes application errors** (exceptions with stack traces) from **Cloud Logging** or the Error Reporting API. It **deduplicates them into error groups**, tracks **occurrence counts, first/last seen, affected services and versions**, and **notifies you on new errors** and resolution regressions. It works out of the box for **Cloud Run, Cloud Functions, App Engine, GKE and Compute Engine** (any log entry containing a stack trace in a supported language format), so there is no agent to install for most workloads.

### Entities and Sub-Entities
- **Error event**: a single occurrence, which is **a log entry with a stack trace** (`jsonPayload.message`/`stack_trace`, or the `@type: type.googleapis.com/google.devtools.clouderrorreporting.v1beta1.ReportedErrorEvent` format) plus **service context (service, version)**, user and HTTP request info.
- **Error group**: events **grouped by stack-trace similarity** (exception type + frames). Shows **count, affected users, first seen, last seen, service/version histogram and sample stack traces** with links to logs/traces.
- **Resolution status**: **Open, Acknowledged, Resolved, Muted**. A **Resolved group that reappears is automatically reopened** (a regression signal).
- **Notifications**: **email/mobile/Slack (through notification channels) on new error groups** and on **resolved errors recurring**. Link to issue trackers (attach a Jira/GitHub issue URL).
- **Supported languages**: Go, Java, Node.js, Python, PHP, Ruby, .NET (stack-trace parsers). Structured JSON logs **must include the full stack trace** in the message field for detection.
- **IAM and pricing**: `roles/errorreporting.writer` (API reporting), `viewer`/`user`. **Free**, though the underlying logging ingestion is billed by Cloud Logging.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you set up distributed tracing for microservices on GKE/Cloud Run? Step by step.**
**A:** 1) Enable the **Cloud Trace API / Telemetry API** (☰ **APIs & Services → Library → Cloud Trace API → ENABLE**). 2) Add **OpenTelemetry SDK + auto-instrumentation** to each service (HTTP/gRPC/DB libraries) with the **W3C `traceparent`** propagator. 3) Export through **OTLP** to an **OTel Collector** (GKE DaemonSet/Deployment with the Google exporter or the Telemetry API), or directly from Cloud Run with a **sidecar collector**. 4) Grant workload SAs **`roles/cloudtrace.agent`** (and telemetry writer roles). 5) Configure **sampling** (e.g., 10% parent-based, keep 100% of errors through tail sampling). 6) View it in ☰ **Trace → Trace Explorer**, and add trace IDs to structured logs for correlation.

**Q2. p99 latency for the checkout API jumped from 300ms to 2s. How do you find the root cause?**
**A:** 1) **Monitoring**: confirm the SLO burn and find **when** it started. Correlate with **deploys/config changes**. 2) **Trace Explorer**: filter `checkout` root spans with latency > 1s, and open the **waterfall** to see **which child span dominates** (e.g., the `inventory-svc` → Cloud SQL query is 1.6s). 3) Use **analysis reports** to compare the latency distribution before and after the deploy. 4) Drill into **logs for that trace** and **Query Insights** for the slow SQL. 5) If the time is spent in-process, use **Profiler** to compare **CPU/wall time flame graphs** for the new version against the old one. Fix (index/rollback/cache), then verify p99 recovers.

**Q3. How do you use Cloud Profiler to reduce compute cost?**
**A:** Add the **profiler agent** to services (e.g., Go: `profiler.Start(profiler.Config{Service: "orders", ServiceVersion: "1.5.0"})`, with the SA holding `cloudprofiler.agent`). ☰ **Profiler** → choose the service → **CPU time** profile over 7 days → the **flame graph** shows the **widest frames**, e.g. JSON serialization at 35% of CPU or regex compilation inside a loop. Optimize them (cache compiled regex, faster serializer, avoid repeated allocations), deploy, and **compare v1.5 vs v1.6**. Lower CPU lets you **cut replicas and requests** (HPA/VPA), which gives real cost savings. Repeat for **heap** to cut memory requests.

**Q4. A Java service's memory keeps growing until it is OOMKilled. How do you investigate?**
**A:** Check the **container memory metrics** (steady increase = a leak, sawtooth = normal GC). In **Cloud Profiler → Heap profile**, compare **live heap at the start vs hours later**: the **growing allocation sites** (e.g., an unbounded `ConcurrentHashMap` cache, listeners never removed) stand out in the **compare view**. Check the **threads profile** for thread leaks. Fix it (bounded caches with eviction, close resources), set **JVM container-aware flags** (`-XX:MaxRAMPercentage=75`), and right-size limits. Verify the heap stays flat after the deploy, and add a **memory-growth alert**.

**Q5. How do you get notified when a new type of error appears after a deploy?**
**A:** Make sure services log **exceptions with full stack traces** (structured JSON with the stack in `message`, or use the Error Reporting client library) and set **service + version** (`serviceContext`). ☰ **Error Reporting** → **Configure notifications** → choose **notification channels** (email/Slack/mobile) → new error groups trigger alerts. After a deploy, filter by **version** to see **errors that only exist in the new version**. Wire it into **Cloud Deploy verification/canary analysis**: a spike in new error groups → fail the canary → roll back automatically.

**Q6. Traces are broken: each service shows separate traces instead of one end-to-end trace. Why?**
**A:** **Context propagation is broken**. Common causes: 1) a service **doesn't forward the `traceparent`** header (manual HTTP client without instrumentation), 2) **mixed propagators** (one uses W3C, another `X-Cloud-Trace-Context` or B3), so configure a **composite propagator** during migration, 3) **async boundaries** (Pub/Sub, queues) without **injecting context into message attributes**, 4) **service mesh/proxies** that strip headers, 5) different **sampling decisions** (use a **parent-based sampler**). Fix with consistent OTel instrumentation and propagation standards in **shared libraries**.

**Q7. How do you control tracing cost and overhead in a high-traffic product (50K RPS)?**
**A:** Use **head-based sampling at a low rate** (e.g., 0.1–1%) with a **parent-based** sampler, so the decision stays consistent across services. Add **tail-based sampling in the OTel Collector**: **keep 100% of error traces and slow traces (> p99)** and sample the rest. **Limit span attributes** (no large payloads or PII) and **drop noisy internal spans** (health checks). Use **batching exporters**. Watch the **spans-ingested metric and billing**. Metrics carry the **SLIs** (cheap, 100% coverage), and traces exist for **diagnosis**.

**Q8. Trace vs Profiler vs Error Reporting vs Logging – when do you use each during an incident?**
**A:** **Monitoring/SLO alerts** say *something is wrong* (symptom). **Trace** says *where across services* time is going (which hop or dependency). **Profiler** says *where inside the code* CPU/memory/locks are spent (function level), which is great for performance regressions and cost. **Error Reporting** says *what is failing and since when* (new exception groups, affected versions). **Logging** gives the *detailed context* of specific events (request payload metadata, audit trail). Correlate all of them with the **trace ID + service version**.

**Q9. How do you instrument Pub/Sub-based async flows for end-to-end tracing?**
**A:** At publish time, **inject trace context** (`traceparent`) into **message attributes** (the OTel messaging instrumentation, or the Pub/Sub client libraries' **built-in OpenTelemetry tracing**, which you enable in the client settings). The consumer **extracts the context** from attributes and starts a **CONSUMER span linked to the producer span** (span links for batch processing). Then traces show **publish → subscription delivery latency → processing**. Combine with Pub/Sub metrics (**oldest unacked message age**) to separate **queueing delay** from processing time.

**Q10. How do you build an APM practice across 40 microservices as an SRE lead?**
**A:** Standardize on **OpenTelemetry** through a **shared platform library/sidecar** (traces + metrics + logs with a **consistent resource attributes schema**: `service.name`, `service.version`, `deployment.environment`). Run the **OTel Collector** as the central pipeline (sampling, PII scrubbing, routing). Turn on **Profiler** for all CPU-heavy services, and **Error Reporting notifications** per team. Build **service dashboards** with golden signals + **trace exemplars** + error groups. Add **performance budgets in CI** (load tests compared against the baseline using Profiler and Trace analysis reports). Run regular **performance reviews** of top latency and cost hotspots.
