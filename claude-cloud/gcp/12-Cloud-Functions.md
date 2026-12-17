# 12. Cloud Functions (Cloud Run functions)

## Main Service – Cloud Functions
Cloud Functions is GCP's **Function-as-a-Service (FaaS)**. You deploy **only source code** (Node.js, Python, Go, Java, .NET, Ruby, PHP), and Google **builds it with Cloud Build + Buildpacks into a container**, stores it in Artifact Registry, and runs it on demand, scaling from zero. **Gen2 functions are now "Cloud Run functions"**: they run on **Cloud Run infrastructure**, gaining concurrency, longer timeouts, bigger instances and traffic splitting, and are triggered by **HTTP or events through Eventarc**. It is best for **event-driven glue code and lightweight APIs** where you don't want to manage containers.

---

## Entities and Sub-Entities

### 1. Function
- A single-purpose unit of code with an **entry point** (the function name in your code), runtime, region, trigger, memory/CPU, timeout and service account. Each deploy creates a new version (a Cloud Run revision in Gen2).
- **Function signatures**: **HTTP function** (request/response handler) or **CloudEvent function** (receives a CNCF CloudEvent payload for event triggers). Use the **Functions Framework** for local testing.

### 2. Generations
- **1st gen (legacy)**: its own infrastructure, **1 request per instance**, max 9 min timeout (HTTP and event), up to 8 GB, limited triggers. **Avoid it for new workloads.**
- **2nd gen / Cloud Run functions**: built on Cloud Run + Eventarc. **Concurrency up to 1000**, **HTTP timeout up to 60 min** (event 9 min), **up to 32 GiB / 8 vCPU**, **min instances, traffic splitting**, 90+ event sources and better cold-start handling. **This is the production standard.**

### 3. Runtime and Build
- **Runtimes**: language versions with **automatic base image security patching** (configurable runtime update policy: automatic or on-deploy). Watch **runtime deprecation dates**.
- **Build process**: source upload → **Cloud Build** (Buildpacks) → image in **Artifact Registry** (`gcf-artifacts` repo) → deploy. Builds use a **build service account** (set a custom least-privilege one) and can run on **Cloud Build private pools** for private dependencies.
- **Dependencies**: `package.json`, `requirements.txt`, `go.mod` and so on, resolved at build time. Vendor private packages or use **Artifact Registry remote/virtual repos**.

### 4. HTTP Triggers
- Each function gets an **HTTPS endpoint** (`https://REGION-PROJECT.cloudfunctions.net/NAME` or a `run.app` URL). Invocation is controlled by **IAM**: `roles/run.invoker` (Gen2) or `roles/cloudfunctions.invoker` (Gen1).
- **Require authentication** (OIDC ID token) for private APIs. Allow `allUsers` only for public webhooks (with signature validation in code).

### 5. Event Triggers (Eventarc)
- **Eventarc trigger**: routes events to the function as **CloudEvents**, filtered by event type and attributes. Uses a **trigger service account** that has `roles/run.invoker` + `roles/eventarc.eventReceiver`.
- **Direct sources**: **Pub/Sub** (message published), **Cloud Storage** (`object.v1.finalized`, deleted, archived, metadataUpdated), **Firestore** (document written), **Firebase**.
- **Cloud Audit Logs events**: trigger on **any Google API call** recorded in audit logs (e.g., `storage.buckets.create`, `compute.instances.insert`). Good for **security automation and governance**.
- **Event delivery**: through a Pub/Sub transport topic with **at-least-once delivery**. Functions **must be idempotent**, because duplicates can happen.

### 6. Retries and Error Handling
- **Retry on failure** (event functions): when enabled, failed events are **retried with exponential backoff for up to 7 days** (or until the Pub/Sub retention limit).
- **Infinite retry risk**: a permanent error (bad payload) retries forever. Guard with **event age checks**, return success for unrecoverable errors, and use a **dead-letter topic** on the underlying subscription.

### 7. Scaling and Concurrency
- **Autoscaling from zero** based on incoming requests/events. **Max instances** caps scale (protects downstream systems and cost). **Min instances** removes cold starts for latency-critical functions.
- **Concurrency (Gen2)**: multiple requests per instance (default 1 in the Console for function parity, configurable up to 1000). The code must be **thread-safe**, with global state handled carefully.

### 8. Resources and Timeouts
- **Memory/CPU**: 128 MiB–32 GiB, with CPU scaled to memory or set separately (Gen2). **Timeout**: HTTP up to 60 min (Gen2), event-driven up to 9 min.
- **Global scope reuse**: initialize clients and DB connections **outside the handler** so warm invocations reuse them. Use **lazy initialization** for rarely used heavy objects.

### 9. Service Account (Runtime Identity)
- The function's identity for calling Google APIs through ADC. The default is the Compute default SA (Editor), so **always assign a dedicated least-privilege SA** per function.
- There are separate identities for **runtime SA**, **build SA** and **Eventarc trigger SA**. Each gets only the permissions it needs.

### 10. Networking
- **Ingress settings**: `ALLOW_ALL`, `ALLOW_INTERNAL_ONLY` (VPC/VPC-SC/internal sources) or `ALLOW_INTERNAL_AND_GCLB` (behind an external LB with Cloud Armor).
- **Egress**: **Serverless VPC Access connector** or **Direct VPC egress** (Gen2) to reach private IPs (Cloud SQL private IP, Memorystore, internal APIs). Use egress **all-traffic + Cloud NAT** for a static outbound IP.

### 11. Configuration and Secrets
- **Runtime environment variables** and **build environment variables** (e.g., `GOOGLE_NODE_RUN_SCRIPTS`).
- **Secret Manager integration**: expose secrets as **env vars (resolved at instance start)** or **mounted files (fetched on read; use a version alias like `latest` for rotation)**. Never put secrets in plain env vars or source code.

### 12. Observability
- Logs go to **Cloud Logging** automatically (stdout/stderr; structured JSON gets severity and trace correlation). Metrics include **execution count, execution time, active instances, memory usage and errors**.
- Unhandled exceptions are grouped in **Error Reporting**. **Cloud Trace** shows latency breakdowns of downstream calls.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Cloud Function from the Console? Step by step.**
**A:** ☰ **Cloud Run** → **WRITE A FUNCTION** (or search "Cloud Run functions" → **CREATE FUNCTION**). Enter a **Service name**, **Region**, **Runtime** (e.g., Python 3.12). **Trigger**: **Authentication: Require authentication** for HTTP, or click **+ ADD TRIGGER** → Pub/Sub / Cloud Storage trigger. Expand **Containers, Volumes, Networking, Security**: memory/CPU, **timeout**, **min/max instances**, **concurrency**, env vars, **secrets**, **VPC egress**, **Service account** (dedicated SA) → **CREATE**. In the **Source** editor, write the code, set the **Function entry point** → **SAVE AND REDEPLOY**.

**Q2. How do you trigger a function when a file is uploaded to a GCS bucket?**
**A:** Create the function with **+ ADD TRIGGER → Cloud Storage trigger** → **Event type: `google.cloud.storage.object.v1.finalized`** → **Bucket: BROWSE** → select the bucket → choose the **trigger service account** → **SAVE TRIGGER**. Grant the **GCS service agent** `roles/pubsub.publisher` (the Console offers to do this). The function receives a CloudEvent with `bucket` and `name`. **Make it idempotent** (e.g., skip if the output already exists) and **never write back to the same bucket/prefix** without a filter, or you get an infinite trigger loop.

**Q3. Your event-driven function processes the same message twice. Why, and how do you fix it?**
**A:** Eventarc/Pub/Sub delivery is **at-least-once**, so duplicates are expected (retries, ack deadline timeouts, redeliveries). Fix it with **idempotency**: use the **CloudEvent `id`** (or the message ID/business key) as a dedup key in **Firestore/Memorystore/DB** with a transaction or conditional insert (`INSERT ... ON CONFLICT DO NOTHING`). Make side effects idempotent (upserts, idempotency keys for payment APIs). If you truly need exactly-once semantics, use **Pub/Sub exactly-once delivery** with pull subscribers.

**Q4. A function with "retry on failure" enabled is retrying forever and running up cost. What do you do?**
**A:** It is a **poison message**: a permanent error retries for up to 7 days. Immediate fix: deploy a fix, or temporarily **disable retries**/pause the trigger. Make the code **classify errors**: return success (and log/alert) on **non-retryable** errors (bad payload), and throw only on **transient** ones. Add an **event age check** (drop events older than N minutes). Configure a **dead-letter topic** with max delivery attempts on the trigger's subscription. Alert on the error-rate metric.

**Q5. When do you use Cloud Functions vs Cloud Run?**
**A:** **Cloud Functions**: **event glue and small single-purpose handlers** (GCS → process, Pub/Sub → transform, audit log → remediate, webhooks), with source-only deploys and no Dockerfile. **Cloud Run**: full **microservices/APIs with multiple routes**, custom runtimes or binaries, **sidecars**, specific container control, or an existing Docker CI pipeline. Since Gen2 runs on Cloud Run, the trade-off is mostly **developer experience**: functions = code-first, Cloud Run = container-first.

**Q6. How do you automate security remediation with Cloud Functions? Give a real example.**
**A:** Example: **auto-remediate public GCS buckets**. Create an **Eventarc trigger on Cloud Audit Logs** with `serviceName=storage.googleapis.com`, `methodName=storage.setIamPermissions`. The function checks the bucket's IAM policy, and if `allUsers`/`allAuthenticatedUsers` is present, **removes the binding**, **labels the bucket** and **posts to Slack/creates a ticket**. Run it with a dedicated SA that has only `storage.buckets.getIamPolicy/setIamPolicy`. Also enforce preventive org policies (`storage.publicAccessPrevention`). This is detective + corrective control, which interviewers like.

**Q7. How do you deploy functions through CI/CD instead of the Console?**
**A:** Keep the function source in Git with **unit tests** (Functions Framework locally). The pipeline (**Cloud Build / GitHub Actions with WIF**) runs lint/test/SCA, then `gcloud functions deploy NAME --gen2 --runtime=python312 --region=asia-south1 --source=. --entry-point=handler --trigger-topic=orders --service-account=fn-sa@... --no-allow-unauthenticated`, or better, **Terraform `google_cloudfunctions2_function`** with the source zip in GCS. Promote across dev/stage/prod projects, and **canary through Cloud Run traffic splitting** on the underlying service.

**Q8. Functions time out when calling a Cloud SQL private IP or internal API. How do you troubleshoot?**
**A:** 1) Check that **VPC egress** is configured (Direct VPC egress or connector). Without it, the function cannot reach private IPs. 2) Check the **egress setting**: `private-ranges-only` covers RFC1918, but non-RFC1918 internal ranges need **all-traffic**. 3) **Firewall rules** must allow the connector/subnet range to reach the DB port. 4) Check the **connector health/throughput** (scale min/max instances). 5) Connection pooling: initialize the pool in **global scope** with a small size. 6) Look at the function logs and **Connectivity Tests** from the subnet.

**Q9. How do you control cost and protect downstream systems when functions scale?**
**A:** Set **max instances** to limit parallelism (protects DB connection limits and third-party API rate limits). Use **concurrency > 1** in Gen2 to reduce instance count. Right-size **memory/CPU**, because billing is memory/CPU × time. Use **Cloud Tasks** for rate-controlled dispatch (max dispatches per second). Set **min instances only when needed** (it costs money while idle). Track execution counts and cost per function with **labels** and budget alerts.

**Q10. How do you secure a public webhook function (e.g., GitHub/Stripe webhook)?**
**A:** The function must allow unauthenticated calls (the external caller has no Google token), so **validate the request signature** in code (HMAC with a shared secret from **Secret Manager**, e.g. the `X-Hub-Signature-256` / Stripe signature header) and **reject replays** using timestamps. Put it **behind an external LB with Cloud Armor** (ingress `internal-and-gclb`) for rate limiting and IP allowlists (GitHub/Stripe publish their IP ranges). Use a least-privilege SA, return quickly, and **hand off processing to Pub/Sub** for reliability.
