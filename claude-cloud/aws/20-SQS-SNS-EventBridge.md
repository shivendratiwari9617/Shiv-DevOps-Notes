# 20. Amazon SQS, SNS and EventBridge (Messaging and Event Integration)

## Main Service – Decoupled Messaging on AWS
**SQS** is a **managed message queue** (a pull model: producers send, consumers poll and delete), used to **buffer and decouple** services with at-least-once delivery. **SNS** is a **pub/sub topic service** (a push model) that **fans out** one message to many subscribers (SQS, Lambda, HTTP, email/SMS, Firehose). **EventBridge** is a **serverless event bus** that **routes events by content-based rules** from AWS services, SaaS partners and your apps to 20+ target types, with schedules, pipes, archive and replay. Together they build resilient, loosely coupled, event-driven architectures (**SNS → SQS fan-out, EventBridge → targets, SQS → Lambda/ECS workers**).

---

## Entities and Sub-Entities

### Amazon SQS

#### 1. Queue Types: Standard and FIFO
- **Standard**: virtually unlimited throughput, **at-least-once delivery** (duplicates possible) and **best-effort ordering**. **FIFO**: **strict ordering per MessageGroupId** and **exactly-once processing** within the 5-minute deduplication window (via `MessageDeduplicationId` or content-based dedup), queue name must end in **`.fifo`**; throughput is limited per API (higher with **batching** and **high-throughput mode** that partitions by message group).
- Choose Standard unless ordering/dedup is essential, because FIFO has lower throughput and a head-of-line blocking risk within a message group (one failing message blocks its group).

#### 2. Message Lifecycle: Visibility Timeout, Retention and Delay
- A consumer **receives** a message, which becomes **invisible for the visibility timeout** (default 30 s, up to 12 h). If the consumer **deletes** it, it's done, but if not deleted before the timeout, the message **reappears** (another delivery). Set the timeout **> the processing time** (and extend with `ChangeMessageVisibility` for long jobs).
- **Retention**: 60 s–**14 days** (default 4 days). **Delay queue / message timer**: 0–15 min before the message is visible. **Max message size** is **1 MiB** in current regions (older 256 KB limit, so check), and the **Extended Client Library** stores large payloads in S3 with a pointer. Batch up to 10 messages per call.

#### 3. Polling: Short vs Long
- **Long polling** (`ReceiveMessageWaitTimeSeconds` up to **20 s**) waits for messages, reducing empty receives, cost and latency, so use it by default. **Short polling** (0) returns immediately and may query only a subset of servers.
- Consumers should receive in **batches (up to 10)**, process concurrently, and **delete in batch**. Scale consumers by **queue depth** (backlog per consumer).

#### 4. Dead-Letter Queues (DLQ) and Redrive
- A **redrive policy** moves a message to a **DLQ after `maxReceiveCount` failed receives** (the DLQ must be the same type and in the same account/region). DLQ retention should be **longer** than the source queue (the retention clock starts from the original enqueue time).
- **DLQ redrive** (console/API **Start DLQ redrive**) moves messages back to the source queue (or a custom destination) after the bug is fixed. Alarm on DLQ `ApproximateNumberOfMessagesVisible > 0`.

#### 5. SQS Security and Access
- **Queue (resource) policy** for cross-account and service principals (e.g., allow `sns.amazonaws.com` or `events.amazonaws.com` with `aws:SourceArn`), plus IAM policies. **Encryption at rest**: **SSE-SQS** (default, free) or **SSE-KMS** (CMK; the producers/consumers and the service principals need KMS permissions), **TLS** in transit, and a **VPC interface endpoint** for private access.
- Metrics: `ApproximateNumberOfMessagesVisible`, `ApproximateNumberOfMessagesNotVisible`, **`ApproximateAgeOfOldestMessage`** (the best SLI for backlog), `NumberOfMessagesSent/Deleted`, `NumberOfEmptyReceives`.

### Amazon SNS

#### 6. Topics (Standard and FIFO) and Subscriptions
- A **topic** receives published messages and delivers copies to all **subscriptions**. **Standard topics**: very high throughput, at-least-once, best-effort ordering. **FIFO topics**: strict order and dedup (with **FIFO SQS queue** subscribers only), plus **message archiving and replay**.
- **Protocols**: **SQS, Lambda, HTTP/HTTPS, Email, SMS, Mobile push, Kinesis Data Firehose** (and **AWS Lambda/Event** targets). Subscriptions in other accounts require **topic policy** permission and confirmation (SQS/Lambda can be auto-confirmed with proper policies).

#### 7. Message Filtering, Raw Delivery and Fan-Out
- **Subscription filter policy** (on message attributes or the message **payload**, with exact, prefix, numeric, `anything-but`, `exists`) lets each subscriber receive only relevant messages, so no producer-side routing logic. **Raw message delivery** removes the SNS JSON envelope for SQS/HTTP subscribers.
- **Fan-out pattern**: `Order service → SNS topic → SQS queues (billing, inventory, email)`, where each consumer has its **own durable queue**, scales and fails independently and has its own DLQ.

#### 8. SNS Delivery, Retries and DLQ
- SNS retries failed deliveries per protocol (**delivery retry policy**, for HTTP it's configurable with backoff), and unsuccessfully delivered messages go to a **subscription-level DLQ (an SQS queue)** after the policy is exhausted. Lambda/SQS deliveries are highly reliable, while HTTP endpoints, email and SMS are less so.
- **Security**: topic policy, **SSE-KMS** (KMS key policy must allow the publisher services), **message data protection** (detect/mask PII), VPC endpoint. Metrics: `NumberOfMessagesPublished`, `NumberOfNotificationsFailed`, `NumberOfNotificationsFilteredOut`.

### Amazon EventBridge

#### 9. Event Buses (Default, Custom, Partner) and Events
- The **default bus** receives events from AWS services (EC2 state change, GuardDuty finding, S3 via EventBridge, CloudTrail API calls, ECS/CodePipeline state changes). **Custom buses** are for your applications, and **partner buses** receive events from SaaS (Zendesk, Datadog, Shopify). **Resource policies** allow **cross-account and cross-region** event delivery (bus → bus).
- An **event** is JSON (`source`, `detail-type`, `detail`, `account`, `region`, `time`, `resources`) up to **256 KB**. Delivery is **at-least-once**, so make targets idempotent.

#### 10. Rules, Event Patterns and Targets
- A **rule** matches events by **event pattern** (content filtering: exact match, **prefix, suffix, numeric ranges, `exists`, `anything-but`, `$or`**, IP matching) or runs on a **schedule** (cron/rate). Each rule has up to **5 targets**: Lambda, SQS, SNS, Step Functions, Kinesis/Firehose, ECS task, CodeBuild/CodePipeline, SSM Run Command/Automation, API destinations, another event bus, and more.
- **Input transformer** reshapes the event for the target, and each target has a **retry policy** (default up to 24 h/185 attempts with backoff) and a **DLQ (SQS)** for undeliverable events. Use `FailedInvocations` and `ThrottledRules` metrics for monitoring.

#### 11. Schema Registry, Archive and Replay
- **Schema registry** discovers and stores event schemas (OpenAPI/JSONSchema) and generates **code bindings** for the SDK. **Archive** stores events (with a retention and optional filter), and **Replay** re-sends archived events to the bus for **recovery, debugging or backfilling a new consumer**.
- This enables **event sourcing-lite** replays without custom infrastructure, though ordering is not guaranteed.

#### 12. EventBridge Scheduler
- A serverless scheduler for **one-time and recurring schedules** (cron/rate) with **time-zone support, flexible time windows, retries and DLQ**, scaling to **millions of schedules** and invoking 270+ AWS service APIs directly (Lambda, ECS RunTask, Step Functions, SQS, SSM).
- Replaces cron servers and per-schedule rules (e.g., "send a reminder 24 h before each appointment", "run the nightly job at 02:00 IST"). Use **groups** to organize schedules, and IAM execution roles per schedule.

#### 13. EventBridge Pipes and API Destinations
- **Pipes**: point-to-point integration **source → (filter) → (enrichment) → target** with no glue code. **Sources**: SQS, Kinesis, DynamoDB Streams, MSK/Kafka, MQ. **Enrichment**: Lambda, Step Functions, API Gateway, API destination. It supports **batching and DLQ**, ideal for DynamoDB Stream → filter → Lambda/EventBridge.
- **API destinations**: call **external HTTP(S) endpoints** (SaaS webhooks) as targets with managed **connections (API key/OAuth/basic auth stored in Secrets Manager)** and a **rate limit** (invocations/second) to protect third-party APIs.

#### 14. Global Endpoints and Reliability
- **Global endpoints** (with a Route 53 health check) fail event ingestion over to a secondary region's bus and replicate events, for **multi-region resilience** of event producers.
- Quotas/behaviours to know: invocation rate limits per account/region, 5 targets/rule, event size 256 KB, and at-least-once delivery with no strict ordering.

### Choosing the Right Service

#### 15. SQS vs SNS vs EventBridge vs Kinesis/MSK
- **SQS**: work queue, buffering, one consumer group processes each message, retry/DLQ, rate control. **SNS**: broadcast to many subscribers with high throughput and simple filtering. **EventBridge**: **content-based routing**, many AWS/SaaS sources, schedules, cross-account buses, replay, at moderate throughput.
- **Kinesis/MSK** (note #22): **ordered, replayable streams** with multiple consumers and high-volume ingestion. A common pattern: **EventBridge/SNS for fan-out/routing, SQS for each consumer's buffering**, and Kinesis/Kafka for streaming analytics.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an SQS queue with a DLQ and process it with Lambda? Step by step.**
**A:** First create the **DLQ**: **SQS → Create queue** → Type **Standard**, name `orders-dlq`, retention **14 days** → **Create**. Then create the main queue: **Create queue** → name `orders`, **Visibility timeout** (≥ 6× the Lambda timeout, e.g., 180 s), **Receive message wait time 20 s**, retention 4 days, **Encryption: SSE-SQS (or KMS)** → **Dead-letter queue: Enabled** → choose `orders-dlq`, **Maximum receives 5** → **Create queue**. Add the consumer: **queue → Lambda triggers → Configure Lambda function trigger** (or Lambda → Add trigger → SQS), set **Batch size 10**, **Batch window**, **Report batch item failures**, **Maximum concurrency**. Add CloudWatch alarms on DLQ visible messages and `ApproximateAgeOfOldestMessage`.

**Q2. Standard vs FIFO queue: how do you decide, and what are the gotchas?**
**A:** **Standard** when high throughput matters and consumers are idempotent (the vast majority). **FIFO** when **order and no duplicates** matter (payments per account, state machines per entity), by using **MessageGroupId** = the entity ID (parallelism across groups, order within a group) and **MessageDeduplicationId**/content-based dedup (5-minute window). Gotchas: lower per-API throughput (use batching/high-throughput mode), a **failing message blocks its group** (use DLQ + `maxReceiveCount`), you can't mix a FIFO queue with standard topics, and exactly-once applies to the queue's dedup window, not to your downstream side effects (still make handlers idempotent).

**Q3. Messages are processed twice or are stuck. How do you troubleshoot visibility timeout issues?**
**A:** Duplicates happen when **processing takes longer than the visibility timeout** (the message reappears while still being processed) or the consumer crashes before deleting, and standard queues are at-least-once anyway. Fixes: set the visibility timeout **> max processing time** (for Lambda ≥ 6× function timeout), extend with `ChangeMessageVisibility` heartbeat for long tasks, **delete only after success**, and make handlers **idempotent** (dedupe by message/business ID in DynamoDB with conditional writes, TTL). "Stuck" messages are usually in-flight (`NotVisible`), poison messages looping until `maxReceiveCount` (check the DLQ), or FIFO group blocking.

**Q4. Design a fan-out for an `OrderPlaced` event consumed by billing, inventory and notification services.**
**A:** Publish to an **SNS topic** (`order-events`), then each service has its **own SQS queue + DLQ** subscribed to the topic with a **filter policy** (e.g., `eventType = ["OrderPlaced"]`, `region = ["IN"]`) and **raw message delivery**. Create it in **SNS → Topics → Create topic** → **Create subscription** (Protocol **Amazon SQS**, endpoint = queue ARN, **Subscription filter policy**, **Redrive policy (DLQ)**), and add the **SQS access policy** allowing `sns.amazonaws.com` with `aws:SourceArn` = the topic ARN. Each consumer scales independently, retries safely, and new consumers can be added without changing the producer. Use **FIFO topic + FIFO queues** if per-order ordering is needed.

**Q5. EventBridge vs SNS: when would you pick EventBridge?**
**A:** Pick **EventBridge** for **content-based routing with rich patterns** to many target types, consuming **AWS service events** and **SaaS partner events**, **cross-account/region buses**, **schedules**, schema discovery, **archive/replay** and input transformation, at moderate throughput. Pick **SNS** for **very high-throughput** simple fan-out, push to mobile/SMS/email, and FIFO ordered fan-out into SQS. Often combined: producers publish domain events to a **custom EventBridge bus**, rules route them to **SQS queues** (for buffering) or Lambdas/Step Functions, and SNS handles notifications.

**Q6. How do you react to AWS events automatically, e.g., a GuardDuty finding or an EC2 state change? Click by click.**
**A:** **EventBridge → Rules → Create rule** → name, **Event bus: default**, **Rule type: Rule with an event pattern** → **Event source: AWS events** → **Creation method: Use pattern form** → **AWS service: GuardDuty**, **Event type: GuardDuty Finding** → refine with `detail.severity` numeric `>= 7` in the **Custom pattern (JSON)** → **Next → Target: SNS topic / Lambda / SSM Automation / Step Functions** (add an **input transformer** to format) → set **retry policy and DLQ** → **Create rule**. Use the same for S3 events (enable EventBridge notifications on the bucket), CodePipeline failures and Config non-compliance, and deploy rules through IaC across all accounts (cross-account bus to a central account).

**Q7. How do you schedule jobs reliably without a cron server?**
**A:** Use **EventBridge Scheduler**: **EventBridge → Scheduler → Create schedule** → name and group → **Schedule pattern: Recurring** (`cron(0 2 * * ? *)`, **time zone Asia/Kolkata**) or **One-time** (e.g., a reminder), optional **flexible time window** → **Target**: templated (Lambda, ECS RunTask, Step Functions, SQS) or universal (any API) → **execution role** → **Retry policy and DLQ** → **Create**. It scales to millions of schedules (per-user timers), supports time zones and DST. Make jobs **idempotent** and add alarms on `TargetErrorCount` and the DLQ, and for long tasks trigger a **Step Function/ECS task** rather than Lambda.

**Q8. How do you build backpressure and queue-based load leveling for a traffic spike?**
**A:** Put **SQS between the API and the workers**: the API enqueues (fast, 202 Accepted) and workers process at a controlled rate, so DB/third-party limits are protected. Scale the workers on **backlog per instance/task** (target tracking on a custom metric, or KEDA for EKS, or Lambda **maximum concurrency** on the event source mapping), use **long polling and batching**, set **DLQ + alarms**, and monitor **`ApproximateAgeOfOldestMessage`** as the SLI (e.g., 99% processed within 60 s). Reject/shed load at the edge (API Gateway throttling), and use **reserved concurrency** to cap downstream pressure.

**Q9. How do you handle poison messages and replay failed events?**
**A:** Use `maxReceiveCount` (3–5) with a **DLQ** and alarms (DLQ depth > 0 → page/ticket), log the message ID, correlation ID and error details, and keep DLQ retention at 14 days. After fixing the bug, run **SQS → DLQ → Start DLQ redrive** (to the source queue, with a velocity control) or a custom script. For EventBridge, configure the **target DLQ** and use **Archive & Replay** to re-send a time window of events to a rule. Ensure consumers are **idempotent**, so a replay doesn't double-charge or double-send.

**Q10. How do you secure messaging between accounts and services?**
**A:** Use **resource policies** with least privilege and conditions: SQS queue policy allowing `sns.amazonaws.com`/`events.amazonaws.com` only with `aws:SourceArn`/`aws:SourceAccount` (prevents the confused deputy), cross-account producers via `aws:PrincipalOrgID`, **SSE-KMS with CMK** (key policy granting the services/roles), **TLS-only** (`aws:SecureTransport`), **VPC interface endpoints** with endpoint policies for private access, separate IAM roles for publishers vs consumers, **CloudTrail** for API audit, and SNS **message data protection** for PII. For EventBridge cross-account, the target bus's **resource policy** allows specific accounts/org.

**Q11. How do you transport large payloads and keep the messages small?**
**A:** Messages carry **metadata/pointers**, and the payload goes in **S3** (the claim-check pattern), using the **SQS Extended Client Library** or a custom pointer (`s3://bucket/key`, version ID) in the message, with an S3 lifecycle to clean up. This keeps messages under the 256 KB (EventBridge/SNS) or 1 MiB (SQS) limit, reduces cost, and avoids serialization overhead. Secure the S3 object with presigned URLs/IAM, include a checksum, and make the consumer delete the object after successful processing (or rely on lifecycle expiry).

**Q12. What do you monitor for messaging SLOs and what alarms would you set?**
**A:** SQS: **`ApproximateAgeOfOldestMessage`** (backlog latency SLI), `ApproximateNumberOfMessagesVisible` (depth), **DLQ depth > 0**, `NumberOfEmptyReceives` (cost/inefficient polling). SNS: `NumberOfNotificationsFailed`, DLQ for subscriptions, and `NumberOfNotificationsFilteredOut` for filter mistakes. EventBridge: **`FailedInvocations`, `ThrottledRules`, `InvocationsFailedToBeSentToDlq`**, and rule match counts. Use CloudWatch alarms → SNS/PagerDuty, **burn-rate alerts** on the processing-latency SLO, dashboards for end-to-end lag, and X-Ray/correlation IDs to trace events across services.
