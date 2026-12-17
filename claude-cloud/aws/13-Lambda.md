# 13. AWS Lambda

## Main Service – AWS Lambda
Lambda is AWS's **serverless, event-driven compute service**: you upload code (zip or container image), and Lambda runs it in **isolated Firecracker microVM execution environments**, scaling automatically from zero to thousands of concurrent executions, with **pay-per-request-and-duration billing (per ms × memory)**. It is triggered by events (API, queue, stream, schedule, S3) and integrates with IAM, VPC, CloudWatch and X-Ray. You manage code, configuration, permissions and limits, and AWS manages servers, OS, scaling and availability across multiple AZs.

---

## Entities and Sub-Entities

### 1. Function, Runtime and Handler
- A **function** = code + configuration (runtime, **handler** entry point, memory, timeout, env vars, role, architecture). Runtimes: Node.js, Python, Java, .NET, Ruby, **custom runtime / `provided.al2023`** (Go, Rust, C++), or **container image** (up to 10 GB, built on an AWS base image or with the Runtime Interface Client).
- **Architecture**: **arm64 (Graviton)** is about 20% cheaper with better performance, and **x86_64**. Packaging limits: zip **50 MB direct upload / 250 MB unzipped** (including layers), container image **10 GB**.

### 2. Memory, CPU, Timeout and Ephemeral Storage
- **Memory 128 MB–10,240 MB**, and **CPU is allocated proportionally** (about 1 vCPU at 1,769 MB, up to 6 vCPUs). More memory can mean a shorter duration and equal or lower cost, so tune it with **Lambda Power Tuning**.
- **Timeout max 15 minutes** (default 3 s). **Ephemeral `/tmp`** 512 MB–10 GB (not shared and not persistent). Use EFS or S3 for shared/durable data.

### 3. Execution Environment Lifecycle and Cold Starts
- Phases: **Init** (download code, start runtime, run static/global code) → **Invoke** (handler) → **Shutdown**. After an invoke the environment is **frozen and reused** (**warm start**) for later requests, so initialize SDK clients/DB connections **outside the handler**.
- **Cold start** = new environment creation + init (more for Java/.NET, large packages, VPC no longer adds major latency thanks to Hyperplane ENIs). Mitigations: **Provisioned Concurrency**, **SnapStart** (Java, Python, .NET snapshot restore), smaller packages, lazy loading, arm64, and avoiding heavy frameworks.

### 4. Invocation Models
- **Synchronous** (caller waits: API Gateway, ALB, Function URL, SDK `RequestResponse`) with errors returned to the caller, who must retry. **Asynchronous** (S3, SNS, EventBridge, `Event`): Lambda queues the event internally and **retries twice** on failure (configurable 0–2, max event age up to 6 h), then sends it to a **DLQ or an On-failure destination**.
- **Event source mappings (polling)**: Lambda polls **SQS, Kinesis, DynamoDB Streams, MSK/Kafka, MQ** and invokes the function with **batches**. These have their own retry semantics (see below).
- Idempotency is mandatory (at-least-once delivery), e.g., using Powertools Idempotency with DynamoDB.

### 5. Event Source Mappings (ESM) in Detail
- Settings: **batch size**, **batching window**, **maximum concurrency** (SQS, caps concurrent Lambda executions per queue), **filter criteria** (reduce invocations), **`ReportBatchItemFailures` (partial batch response)** so only the failed records are retried.
- **Streams (Kinesis/DynamoDB)**: ordered per shard, a failing batch blocks the shard until it succeeds or expires, so use **bisect-on-error, max retry attempts, max record age, and an on-failure destination**. Watch the **`IteratorAge`** metric. **SQS**: visibility timeout ≥ 6× function timeout, plus a **DLQ with `maxReceiveCount`** on the queue (not on the function).

### 6. Triggers and Integrations
- **API Gateway/ALB/Function URL** (HTTP), **S3** (object events), **SNS**, **EventBridge** (rules, schedules, **EventBridge Scheduler**), **SQS/Kinesis/DynamoDB Streams/MSK**, **Cognito, IoT, CloudFront (Lambda@Edge), Step Functions** tasks, **CloudWatch Logs subscription**, and **CodeDeploy hooks**.
- **Function URL**: a dedicated HTTPS endpoint (`AuthType: AWS_IAM` or `NONE`, CORS settings) for simple use cases with no API Gateway (no WAF/usage plans natively, though CloudFront + WAF can front it).

### 7. Versions and Aliases
- **`$LATEST`** is mutable. **Publishing a version** creates an **immutable snapshot** (code + config). An **alias** (`prod`, `staging`) is a **named pointer** to a version, and it can split traffic **weighted between two versions** (e.g., 90/10 canary).
- Triggers and clients should point to the **alias ARN**, so a deploy only moves the alias. **CodeDeploy** automates canary/linear shifting with pre/post-traffic hook functions and **CloudWatch alarm-based rollback** (SAM `DeploymentPreference`).

### 8. IAM: Execution Role and Resource-Based Policy
- **Execution role** (trusts `lambda.amazonaws.com`): what the **function can do** (write logs: `AWSLambdaBasicExecutionRole`; read S3/SQS; `AWSLambdaVPCAccessExecutionRole` for VPC ENIs). One role per function, least privilege.
- **Resource-based policy** (function policy): **who can invoke** the function (e.g., `apigateway.amazonaws.com` with `SourceArn`, S3 bucket with `SourceAccount`, another AWS account). Always scope `SourceArn`/`SourceAccount` (confused-deputy protection). **Code signing** (AWS Signer) can enforce trusted code only.

### 9. Concurrency: Account, Reserved, Provisioned
- **Concurrency** = number of in-flight requests (**≈ requests/s × average duration (s)**). The **account limit is 1,000 per region by default** (can be raised), and the scaling rate for bursts is 1,000 new environments per 10 s per function.
- **Reserved concurrency**: a guaranteed AND maximum for a function (protects others from a noisy function, and **throttles to protect a downstream DB** by capping it). **Provisioned concurrency**: pre-initialized warm environments (no cold start, extra cost, schedulable with Application Auto Scaling). Throttled sync calls get **429 TooManyRequestsException**.

### 10. Networking: VPC-Connected Lambda
- By default Lambda runs in an AWS-managed network with internet access. With **VPC configuration** (subnets + SGs) it uses **Hyperplane ENIs** to reach private resources (RDS, ElastiCache, internal APIs). It then has **no internet** unless you add **NAT** (or VPC endpoints for AWS services).
- Use **private subnets in ≥2 AZs**, SG rules for the target DB, and **RDS Proxy** to pool database connections (otherwise a Lambda burst exhausts DB connections). Don't put Lambda in a VPC if it doesn't need to be.

### 11. Layers, Extensions and Environment Variables
- **Layers**: ZIP archives (libraries, runtimes, shared code) mounted at `/opt` (up to **5 per function**, counted in the 250 MB limit), shared across functions/accounts. **Extensions** (sidecar processes for monitoring/security/secrets: Datadog, Parameters and Secrets extension) run in the environment.
- **Environment variables** (4 KB total, encrypted at rest with KMS, optionally with a CMK and encryption helpers). For secrets use **Secrets Manager/SSM Parameter Store** with the caching extension or SDK caching (**not** plain env vars).

### 12. Observability: Logs, Metrics and Tracing
- **CloudWatch Logs** (`/aws/lambda/<fn>`, with **JSON structured logging** and **log-level controls**), **metrics**: `Invocations`, `Errors`, `Throttles`, `Duration` (p95/p99), `ConcurrentExecutions`, `ProvisionedConcurrencyUtilization`, `IteratorAge`, `AsyncEventAge`, `DeadLetterErrors`, and **Lambda Insights** for memory/CPU/network.
- **X-Ray/ADOT** tracing (`Tracing: Active`), **Powertools for AWS Lambda** (structured logger, tracer, metrics EMF, idempotency, batch processing). Set a retention period on log groups (default never expires = cost).

### 13. Billing Model and Cost Levers
- Cost = **requests** + **duration (ms) × memory (GB)** (+ provisioned concurrency, ephemeral storage above 512 MB, data transfer). A free tier covers 1M requests and 400,000 GB-s per month.
- Levers: arm64, right-sized memory (Power Tuning), shorter duration (reuse connections, async I/O), **event filtering**, batching, **Compute Savings Plans** (Lambda eligible), and avoiding retries storms or recursive loops (Lambda has **recursive loop detection** for SQS/SNS/Lambda chains).

### 14. Common Architecture Patterns
- **API backend**: API Gateway/ALB → Lambda → DynamoDB. **Event processing**: S3 → SQS → Lambda. **Fan-out**: SNS/EventBridge → many Lambdas. **Stream processing**: Kinesis → Lambda. **Glue code/automation**: EventBridge schedule → Lambda (cleanup, remediation, cost reports). **Orchestration**: Step Functions calling Lambdas (note #22). Use **response streaming** for large/low-TTFB responses.
- Anti-patterns: long-running jobs (> 15 min → Fargate/Batch), heavy steady load at high utilization (cheaper on containers), and Lambda-calling-Lambda synchronously (couple through queues/Step Functions).

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Lambda function with an API trigger from the console? Step by step.**
**A:** **Lambda → Create function → Author from scratch** → **Function name**, **Runtime** (Python 3.12/Node 20), **Architecture: arm64**, **Permissions → Create a new role with basic Lambda permissions** → **Create function**. Edit the code in the **Code** tab → **Deploy**. **Configuration** tab: set **Memory/Timeout** (General configuration), **Environment variables**, and **Permissions** (add least-privilege policies to the role). Click **+ Add trigger → API Gateway** → *Create a new API → HTTP API*, security (IAM/JWT/open) → **Add**. Use the **Test** tab (a test event) and check logs in **Monitor → View CloudWatch logs**. Then **Actions → Publish new version** and **Aliases → Create alias `prod`**.

**Q2. What is a cold start and how do you reduce it?**
**A:** A cold start is the **Init phase** when Lambda creates a new execution environment (download code, start the runtime, run the initialization code), and it adds latency to the first request (worst for Java/.NET and big packages). Reduce: **Provisioned Concurrency** on the alias (**Configuration → Concurrency → Provisioned concurrency configurations**, with scheduled scaling for peaks), **SnapStart** for Java/Python/.NET, a smaller deployment package/tree-shaking and lazy imports, **arm64**, more memory (more CPU), avoiding unnecessary VPC/SDK initialization per request, and initializing clients outside the handler. Measure with the `Init Duration` field in the REPORT log line.

**Q3. Your Lambda is throttled (429) or the DB is overwhelmed. How do you handle concurrency?**
**A:** Concurrency ≈ **RPS × duration**. Check `Throttles` and `ConcurrentExecutions`, and the account limit (default 1,000/region) → request an increase. Protect critical functions with **reserved concurrency** (a guarantee) and **cap noisy ones**, and for a downstream DB set a **reserved concurrency limit** or SQS **maximum concurrency** on the event source mapping, add **RDS Proxy** for connection pooling, and put a **queue (SQS) buffer** in front with partial batch failure handling. For sync APIs add **API Gateway throttling/usage plans** and retries with jitter on the client.

**Q4. How do you process SQS messages reliably with Lambda? Details that matter.**
**A:** Create an **SQS trigger** (**Add trigger → SQS**: batch size 10, batching window, **Report batch item failures**, maximum concurrency). Set the queue's **visibility timeout ≥ 6 × function timeout**, and a **DLQ with `maxReceiveCount` 3–5** on the **queue**. Return `batchItemFailures` with the failed message IDs so successful messages are not retried, make processing **idempotent** (Powertools Idempotency/DynamoDB conditional writes), use **FIFO** + message group IDs when order matters (concurrency limited per group), and alarm on DLQ depth and `ApproximateAgeOfOldestMessage`.

**Q5. How do you deploy Lambda safely with canary releases and rollback?**
**A:** Publish an immutable **version** per deployment and always invoke through an **alias** (`prod`). Use **SAM/CloudFormation `AutoPublishAlias` + `DeploymentPreference: Canary10Percent5Minutes`** (CodeDeploy), with **PreTraffic/PostTraffic hook Lambdas** for smoke tests and **CloudWatch alarms** (Errors, p99 Duration, 5XX) that trigger an automatic rollback. Manually in the console: **Aliases → prod → Edit → Weighted alias → add the new version at 10%** and watch the metrics, then move it to 100%. Keep config/env vars in the version, and use IaC with PR reviews.

**Q6. Lambda in a VPC can't reach the internet or AWS APIs. Why?**
**A:** A VPC-attached Lambda uses ENIs in your subnets and **doesn't get a public IP** (even in a public subnet), so internet access needs a **NAT Gateway** route from a **private subnet**. For AWS APIs create **VPC endpoints** (gateway for S3/DynamoDB, interface for SQS, Secrets Manager, STS, KMS, etc.). Check the **SG outbound rules**, the **NACL**, the subnet route tables, DNS support, and timeouts (the function times out silently). Only use VPC config when the function needs private resources (RDS, ElastiCache), and keep the others outside the VPC.

**Q7. How do you handle errors and retries in async invocations (S3/SNS/EventBridge)?**
**A:** Lambda retries async events **2 more times** (configurable 0–2) over up to 6 hours (**maximum event age**), and then drops or sends them to an **On-failure destination** (SQS, SNS, EventBridge, Lambda) or a DLQ. Configure it in **Configuration → Asynchronous invocation → Edit** (retry attempts, event age, destinations: On success/On failure). Use **destinations** over DLQ (they include the request/response context and error), alarm on `AsyncEventsDropped`/`DeadLetterErrors`, make the handler idempotent, and build a **replay tool** that redrives from the failure queue.

**Q8. How do you manage secrets and configuration in Lambda?**
**A:** Don't hardcode secrets or put them in plain env vars. Store them in **Secrets Manager** (rotation) or **SSM Parameter Store**, and fetch with the SDK at init (outside the handler) with caching, or use the **AWS Parameters and Secrets Lambda Extension** (a local HTTP cache). The execution role gets `secretsmanager:GetSecretValue` on that secret ARN (+ `kms:Decrypt`). Non-secret config (feature flags) goes in env vars or **AppConfig** (with the Lambda extension and gradual rollout). Encrypt env vars with a **CMK** if required, and audit via CloudTrail.

**Q9. How do you decide between Lambda, Fargate and EC2 for a workload? Think about cost and limits.**
**A:** **Lambda**: spiky/unpredictable or low-volume event-driven work, short tasks (< 15 min), zero ops, scale to zero, and pay only per use. **Fargate/ECS/EKS**: long-running, steady high traffic, custom runtimes, large memory/CPU, WebSockets, predictable cost and no cold starts. **EC2**: GPU/special hardware, licensing, extreme price-performance at steady high utilization. Compute the **break-even**: `requests × duration × memory` vs the container cost at expected utilization. Mixed architectures are common (API on containers, event glue on Lambda).

**Q10. A Lambda function costs too much or runs slowly. How do you optimize?**
**A:** Run **AWS Lambda Power Tuning** (a Step Functions state machine) to find the memory setting with the best cost/performance (higher memory gives more CPU and often cheaper total). Move to **arm64**, reuse SDK clients/connections (HTTP keep-alive), trim the package/layers and lazy-load, avoid unnecessary calls (cache), parallelize I/O (async), batch SQS/Kinesis records, add **event filters** to skip irrelevant events, use **Compute Savings Plans**, cut log volume/retention, and fix **retry storms/recursive loops**. Use `Duration`, `MaxMemoryUsed` (REPORT line) and X-Ray to find the slow downstream calls.

**Q11. How do you secure a Lambda function and its invocation path?**
**A:** Least-privilege **execution role** per function (no `*`), a scoped **resource policy** (`SourceArn` and `SourceAccount` to prevent confused-deputy), **Function URL with `AWS_IAM`** (or API Gateway with authorizers/WAF), **code signing** for trusted artifacts, dependency scanning (**Inspector for Lambda**), no secrets in env vars, VPC/SG controls for private data, **KMS** encryption, **reserved concurrency** as a blast-radius limiter, and **GuardDuty Lambda Network Activity Monitoring**. Use a permission boundary/SCP for who can create or modify functions and layers.

**Q12. How do you make a Lambda-based pipeline observable and meet an SLO?**
**A:** Emit **structured JSON logs** with a correlation ID (Powertools Logger), **EMF custom metrics** (business metrics), enable **X-Ray** tracing, and build dashboards: `Invocations`, `Errors`, `Throttles`, p95/p99 `Duration`, `IteratorAge`, `ConcurrentExecutions`, and DLQ depth. SLIs: success rate (`1 − Errors/Invocations`) and latency. Create **CloudWatch alarms with burn-rate alerting** → SNS/PagerDuty, and use **Logs Insights** queries (`filter @type="REPORT" | stats max(@maxMemoryUsed), pct(@duration, 95)`). Set log retention, run **game days** (inject failures with FIS/throttles) and keep runbooks for DLQ replay.
