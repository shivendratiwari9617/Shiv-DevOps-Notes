# 22. AWS Step Functions and Amazon Kinesis

## Main Service – Step Functions (Workflow Orchestration) and Kinesis (Real-Time Streaming)
**Step Functions** is a **serverless workflow orchestrator**: you define a **state machine** in Amazon States Language (JSON) or visually, and it coordinates Lambda, ECS, Batch, Glue, SQS, DynamoDB and 200+ AWS services (via **SDK integrations**) with **built-in retries, error handling, parallelism, waits and human-approval callbacks**, keeping state durable for you. **Kinesis** is the family for **real-time streaming data**: **Kinesis Data Streams (KDS)** is a durable, ordered, replayable stream partitioned into **shards** with multiple consumers, **Amazon Data Firehose** is a managed delivery pipeline to S3/Redshift/OpenSearch/Splunk/Iceberg, and **Managed Service for Apache Flink** does stream processing. Use Step Functions for **business process orchestration** and Kinesis for **high-volume event streams**.

---

## Entities and Sub-Entities

### Step Functions

#### 1. State Machine, Execution and Workflow Types
- A **state machine** is the workflow definition (ASL), and an **execution** is one run with its JSON input/output. **Standard workflows**: up to **1 year**, **exactly-once workflow execution**, full execution history (90 days) with a visual debugger, billed **per state transition**. **Express workflows**: up to **5 minutes**, very high rate (100,000+/s), **at-least-once** (async) or **at-most-once** (sync), billed by **requests + duration/memory**, logs go to CloudWatch.
- Use Standard for **long-running, auditable, non-idempotent** business flows (orders, approvals, ETL) and Express for **high-volume, short, idempotent** event processing (stream/IoT, microservice orchestration), and often nest Express inside Standard.

#### 2. State Types
- **Task** (do work: Lambda, service API, activity), **Choice** (branching with conditions), **Wait** (delay/until timestamp), **Parallel** (run branches concurrently), **Map** (iterate over an array, **Inline** mode or **Distributed Map** for massive scale), **Pass** (transform/inject data), **Succeed**, **Fail**.
- **Distributed Map** processes **millions of items from S3 (CSV/JSON/prefix listing)** by launching up to **10,000 parallel child workflow executions**, with batching, concurrency limits and **tolerated failure thresholds** (ideal for large-scale batch/ETL/media processing).

#### 3. Service Integration Patterns
- **Request-Response** (call and move on), **Run a Job (`.sync`)** (wait until the job such as ECS task, Batch, Glue, CodeBuild or a child state machine completes), **Wait for Callback (`.waitForTaskToken`)** (pause until an external system or a human returns the token with `SendTaskSuccess/Failure`, with `HeartbeatSeconds` to detect stalls).
- **Optimized integrations** (Lambda, SQS, SNS, DynamoDB, ECS, Batch, Glue, EventBridge, Bedrock, SageMaker...) and **AWS SDK integrations** (call almost any AWS API directly, so no glue Lambda needed), plus **HTTP Task** (call third-party APIs with EventBridge connections).

#### 4. Error Handling: Retry, Catch and Timeouts
- **Retry**: `ErrorEquals` (specific errors or `States.ALL`/`States.TaskFailed`/`States.Timeout`), `IntervalSeconds`, `BackoffRate`, `MaxAttempts`, `MaxDelaySeconds`, **`JitterStrategy: FULL`**. **Catch**: route to a fallback/compensation state with the error info (`ResultPath: $.error`). **`TimeoutSeconds`** and **`HeartbeatSeconds`** on tasks prevent hung workflows.
- **Redrive** restarts a failed Standard execution from the point of failure (no need to rerun the successful steps), and the **Saga pattern** uses Catch + compensating tasks (refund/cancel) for distributed transactions.

#### 5. Data Flow: Input/Output Processing and JSONata
- With JSONPath: **`InputPath` → `Parameters` → (task) → `ResultSelector` → `ResultPath` → `OutputPath`**, intrinsic functions (`States.Format`, `States.JsonMerge`, `States.ArrayContains`, `States.UUID`), and **JSONata** (a newer query/transform language option that simplifies expressions and variables with `Assign`/`Output`).
- **Payload limit 256 KB** per state input/output. For larger data pass **S3 object references** (a claim-check pattern), and use Distributed Map to read from S3 directly.

#### 6. Operations: IAM, Logging, Tracing and Triggers
- **Execution role** (least privilege per state machine for the services it calls), **logging** (Express to CloudWatch Logs levels ALL/ERROR/FATAL; Standard has built-in history), **X-Ray** tracing, **CloudWatch metrics** (`ExecutionsStarted/Succeeded/Failed/TimedOut`, `ExecutionThrottled`, `ExecutionTime`).
- **Triggers**: EventBridge rules/Scheduler, API Gateway, S3 events, Lambda/SDK `StartExecution`, and **Versions and aliases** of state machines for safe deployment with **weighted alias routing (canary)**. **Workflow Studio** (drag-and-drop) and **Test State** help development, and manage as code with SAM/CDK/Terraform.

### Kinesis

#### 7. Kinesis Data Streams: Shards, Partition Keys and Records
- A **stream** is split into **shards**, each providing **1 MB/s or 1,000 records/s write** and **2 MB/s read** (shared by classic consumers). A **record** (data blob up to **1 MB**) has a **partition key** (hashed with MD5 to choose the shard) and a **sequence number**. **Ordering is guaranteed per shard (per partition key)**, not across shards.
- **Capacity modes**: **On-demand** (auto scales with traffic, per GB pricing, no capacity planning) and **Provisioned** (you set the shard count, with per-shard-hour pricing and manual/auto resharding via `UpdateShardCount`, split/merge). **Retention**: 24 hours by default, extendable to **365 days**, and **replay from any point** (timestamp/sequence number) is a key feature.

#### 8. Producers
- **SDK `PutRecord/PutRecords`** (batches up to 500 records/5 MB), the **Kinesis Producer Library (KPL)** (aggregation, batching, retries, async), the **Kinesis Agent** (files/logs), plus integrations (CloudWatch Logs subscription filters, IoT Core, DynamoDB Streams, AWS DMS, EventBridge Pipes).
- Watch for **`WriteProvisionedThroughputExceeded`** (a hot shard or too little capacity), choose partition keys with **high cardinality**, and handle partial failures in `PutRecords` (retry only the failed entries with backoff).

#### 9. Consumers: KCL, Lambda, Enhanced Fan-Out
- **Shared throughput consumers** (polling `GetRecords`) share 2 MB/s/shard across all consumers. **Enhanced Fan-Out (EFO)** gives **each registered consumer a dedicated 2 MB/s per shard** via HTTP/2 push (~70 ms latency), which is necessary with many consumers.
- **KCL (Kinesis Client Library)** handles shard leases, checkpoints (in **DynamoDB**), rebalancing and resharding. **Lambda** consumes via an **event source mapping** (batch size, batch window, **parallelization factor 1–10 per shard**, **bisect on error**, max retry attempts, max record age, on-failure destination), and **Firehose/Flink** also consume streams.

#### 10. Amazon Data Firehose (formerly Kinesis Data Firehose)
- A **fully managed, no-shard delivery stream** from **Direct PUT** or a KDS source to **S3, Redshift, OpenSearch, Splunk, Apache Iceberg tables, HTTP endpoints and partner destinations**, with **buffering** (size 1–128 MB / interval up to 900 s, near real-time, not real-time), **Lambda transformation**, **dynamic partitioning** (S3 prefixes by key), **format conversion to Parquet/ORC**, compression, and backup of failed records to S3.
- Use for **log/event ingestion into a data lake** with zero ops. Use KDS when you need **custom consumers, replay, multiple consumers or sub-second processing**.

#### 11. Managed Service for Apache Flink (stream processing)
- Runs **Apache Flink** applications for **stateful stream processing** (windowed aggregations, joins, anomaly detection, CEP) reading from KDS/MSK and writing to S3/OpenSearch/Kinesis/DynamoDB, with **autoscaling, checkpoints/snapshots, exactly-once semantics** and serverless management (Studio notebooks for SQL/Python).
- Use for real-time analytics beyond what Lambda per-record processing can do (sliding windows, large state).

#### 12. Security, Monitoring and Operations (Kinesis)
- **Encryption**: server-side with **KMS**, TLS in transit, **VPC interface endpoints**, IAM policies per stream/consumer. **Resource policies** for cross-account producers/consumers.
- **Metrics**: `IncomingBytes/Records`, `WriteProvisionedThroughputExceeded`, `ReadProvisionedThroughputExceeded`, **`GetRecords.IteratorAgeMilliseconds`** (consumer lag, the key SLI), `GetRecords.Success`, and **enhanced shard-level metrics** (for hot shard detection). Resharding: split hot shards, merge cold ones (or switch to on-demand).

#### 13. Related Streaming and Choosing the Right Service
- **SQS** (queue, one consumer processes each message, no replay), **KDS** (ordered, replayable, multiple consumers, shard-based), **MSK (Managed Kafka)** (Kafka ecosystem/protocol, topics/partitions, longer retention, higher control and complexity), **EventBridge/SNS** (event routing/fan-out).
- Rule of thumb: **business workflow → Step Functions**, **buffer/work queue → SQS**, **high-volume ordered/replayable analytics stream → Kinesis**, **Kafka compatibility/ecosystem → MSK**, **event routing → EventBridge**.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a state machine from the console and run it? Step by step.**
**A:** **Step Functions → State machines → Create state machine** → choose **Design your workflow visually** (Workflow Studio) or **Write your workflow in code** → **Type: Standard** (or Express) → drag **Lambda Invoke**, **Choice** and **DynamoDB PutItem** states (or paste ASL with `Retry`/`Catch`) → **Next** → **Name**, **Permissions: Create new role** (review the generated policy), **Logging: ALL (for Express)**, **Enable X-Ray tracing** → **Create state machine**. Click **Start execution**, paste the **input JSON** (e.g., `{"orderId":"123"}`) → **Start execution** and watch the **Graph view**, the **Events** table and each state's input/output. Test failures to see retries/catches.

**Q2. Standard vs Express workflows: how do you choose?**
**A:** **Standard**: up to 1 year, **exactly-once** execution semantics, 90-day history and visual debugging, priced per **state transition**, for long-running and auditable business processes (payments, onboarding, human approvals, ETL). **Express**: up to 5 minutes, **very high throughput**, at-least-once (async)/at-most-once (sync), logs via CloudWatch, priced by requests and duration, cheap for high-volume short workflows (stream processing, API orchestration, data transformation), so tasks must be **idempotent**. A common design: **Standard parent** orchestrating the business flow with **Express children** for high-volume bursts.

**Q3. Design an order-processing saga (payment → inventory → shipping) with compensation.**
**A:** State machine: `ReserveInventory` (DynamoDB/Lambda) → `ChargePayment` → `CreateShipment` → `Succeed`. Each task has **Retry** (backoff + jitter, for transient errors like `Lambda.ServiceException`) and a **Catch** that routes to **compensation states**: failure in payment → `ReleaseInventory`; failure in shipping → `RefundPayment` then `ReleaseInventory` → `Fail` with an error code. Use **idempotency keys** in each service call, store the saga state in DynamoDB, emit **EventBridge events** for visibility, and use **Redrive** for operationally-fixed failures. Standard workflow with an `OrderId` execution name gives dedupe and a full audit trail.

**Q4. How do you handle errors, timeouts and retries properly in Step Functions?**
**A:** Define **`Retry`** for transient errors (`ErrorEquals: ["Lambda.ServiceException","Lambda.TooManyRequestsException","States.Timeout"]`, `IntervalSeconds: 2`, `BackoffRate: 2`, `MaxAttempts: 5`, `JitterStrategy: FULL`) and **`Catch`** for business/terminal errors to a handler state (notify, compensate, DLQ to SQS) with `ResultPath` to keep the original input plus `$.error`. Always set **`TimeoutSeconds`** on tasks (a hung task can hold a Standard execution for up to a year) and **`HeartbeatSeconds`** for long callbacks. Don't retry non-idempotent actions without idempotency keys, and alarm on `ExecutionsFailed`/`ExecutionsTimedOut` and use **Redrive** for recoveries.

**Q5. How do you process millions of S3 objects or rows in parallel with Step Functions?**
**A:** Use a **Distributed Map** state with an **ItemReader** reading the S3 prefix listing or a **CSV/JSON** file, **ItemBatcher** (e.g., 1,000 rows per batch), **MaxConcurrency** (e.g., 1,000 to protect downstream systems), and a child workflow of type **Express** (Lambda/Glue/ECS per batch) writing results to S3 via **ResultWriter**. Set **ToleratedFailurePercentage** and a **Catch** to handle partial failures, and use **retries**. This replaces custom fan-out code (SQS + workers) for ETL, media processing and backfills, and the 256 KB payload limit is avoided since items are read from S3 directly.

**Q6. How do you build a human approval step or wait for an external system?**
**A:** Use the **callback pattern**: a task with `Resource: arn:aws:states:::sqs:sendMessage.waitForTaskToken` (or `lambda:invoke.waitForTaskToken`) passes the **`$$.Task.Token`** in the message (email link/Slack/approval service). The workflow **pauses** (Standard, no cost while waiting) until the approver's backend calls **`SendTaskSuccess`/`SendTaskFailure`** with that token (e.g., through API Gateway → Lambda). Add **`TimeoutSeconds`** (escalate on timeout via Catch), store the token securely (DynamoDB), and secure the callback endpoint with auth and token expiry.

**Q7. Step Functions vs Lambda orchestration vs SQS vs Airflow (MWAA): when do you choose each?**
**A:** **Step Functions** for stateful, multi-step workflows with retries, branching, parallelism, waits and human approval, with visual observability and no servers. **Lambda calling Lambda** hides state and costs double (waiting), so avoid it for orchestration. **SQS** is for decoupling/buffering a single step with workers, not multi-step coordination. **MWAA (Airflow)** for **data-engineering DAGs** (scheduled batch pipelines, many operators, backfills, Python ecosystem), whereas Step Functions suits event-driven application and microservice workflows. Choose by workflow nature and team skills.

**Q8. How do you create a Kinesis data stream and decide the number of shards? Step by step.**
**A:** **Kinesis → Data streams → Create data stream** → **Name**, **Capacity mode: On-demand** (unknown/spiky traffic) or **Provisioned** with the **shard count** → **Create data stream**. Sizing for provisioned: shards = max(`incoming MB/s ÷ 1`, `records/s ÷ 1,000`, `outgoing MB/s ÷ 2` for shared consumers) plus 20–30% headroom, and use **Enhanced Fan-Out** when there are several consumers. Set **retention** (24 h → up to 365 days), **encryption (KMS)**, and enable **enhanced shard-level metrics**. Choose a partition key with high cardinality (e.g., `deviceId`), and monitor `WriteProvisionedThroughputExceeded` and **IteratorAge**.

**Q9. You see `WriteProvisionedThroughputExceeded` and a growing `IteratorAgeMilliseconds`. How do you fix it?**
**A:** **Producer side**: a **hot shard** (a skewed partition key such as a tenant ID/constant), so use **higher-cardinality keys** or a random suffix, **batch with `PutRecords`/KPL aggregation**, retry with **exponential backoff + jitter**, and **split hot shards or switch to on-demand**. **Consumer side**: slow processing (Lambda duration, a downstream DB bottleneck, poison record blocking the shard), so increase the Lambda **parallelization factor**, **batch size**, use **bisect on error + max retry + on-failure destination (SQS)**, enable **Enhanced Fan-Out** if consumers compete, scale the KCL workers/shards, and optimize the downstream. Alarm on `IteratorAge` (e.g., > 1 minute) as the SLI.

**Q10. Kinesis Data Streams vs SQS vs MSK: how do you choose?**
**A:** **KDS**: ordered per shard, **replayable** (up to 365 days), multiple independent consumers, high throughput, AWS-native with Lambda/Firehose/Flink, capacity per shard or on-demand. **SQS**: simple work queue, no ordering (except FIFO), no replay, per-message deletion, perfect for task distribution. **MSK**: Kafka API/ecosystem (Kafka Connect, Streams, schema registry), more control and tooling, but more operational/design complexity and cost. Choose **SQS** for jobs, **KDS** for AWS-native event streams/analytics, **MSK** when you need Kafka compatibility or migrations from existing Kafka.

**Q11. How do you build a real-time pipeline from app events to an S3 data lake?**
**A:** Producers → **Kinesis Data Streams** (or direct to Firehose) → **Amazon Data Firehose** (**Create Firehose stream → Source: Kinesis Data Streams → Destination: Amazon S3**) with **Lambda transformation** (validate/enrich), **buffer 64 MB/60 s**, **dynamic partitioning** (`year=/month=/day=/tenant=`), **convert to Parquet** with a Glue table schema, **GZIP/Snappy**, and **error output prefix** + S3 backup for failed records. Query with **Athena/Redshift Spectrum** through the Glue Data Catalog, and add a **Flink** application for real-time aggregations/alerts to OpenSearch or DynamoDB. Monitor Firehose `DeliveryToS3.DataFreshness`, failure counts and the stream's IteratorAge.

**Q12. How do you secure and operate these services in production?**
**A:** **Step Functions**: least-privilege execution roles per state machine (scoped resource ARNs), KMS encryption of the execution data where required, logging (Express) with sensitive data excluded, alarms on failed/timed-out executions and throttles, versions/aliases with canary deployment, and IaC with CI/CD tests (Step Functions Local/`TestState`). **Kinesis**: KMS encryption, TLS, VPC endpoints, per-producer/consumer IAM roles and stream policies, cross-account via resource policies, alarms on throughput exceeded and `IteratorAge`, retention matched to recovery needs (replay), idempotent consumers (at-least-once delivery), and cost controls (on-demand vs provisioned, Firehose buffering, aggregation).
