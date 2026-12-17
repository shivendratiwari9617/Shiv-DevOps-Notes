# 17. Pub/Sub

## Main Service – Pub/Sub
Pub/Sub is GCP's **fully managed, global, asynchronous messaging service**. It **decouples publishers from subscribers**, supporting **at-least-once delivery** (and **exactly-once** for pull subscriptions), **automatic horizontal scaling** to millions of messages per second, and **synchronous cross-zone replication** of messages for durability. It is a **global service**: publish in any region and consume anywhere, with **message storage policies** for data residency. It is the backbone for **event-driven microservices, streaming ingestion (Dataflow/BigQuery), fan-out and async work queues**. **Pub/Sub Lite** (zonal/regional, cheaper, capacity-provisioned) is deprecated.

---

## Entities and Sub-Entities

### 1. Topic
- A named resource (`projects/P/topics/T`) that publishers send messages to. A topic **fans out** every message to **all of its subscriptions** (each subscription gets its own copy).
- **Message retention on the topic** (up to 31 days): keeps messages even after they are acked, so **new subscriptions can seek/replay** past data.
- **Message storage policy**: restricts which regions store message data (compliance/residency). **CMEK** encryption is supported.
- **Schema**: an attached **Avro or Protocol Buffer** schema (with revisions) that **validates messages at publish time**. Prevents bad payloads from breaking consumers.
- **Ingestion topics**: managed import from **Amazon Kinesis, MSK/Kafka, Azure Event Hubs, Cloud Storage** into the topic.

### 2. Message
- **Data payload** (up to **10 MB**) + **attributes** (key-value metadata used for filtering and routing) + server-assigned **message ID** and **publish time**.
- **Ordering key** (optional): messages with the same key are delivered **in publish order** to subscribers with ordering enabled.

### 3. Publisher
- Clients that call `Publish`. Client libraries **batch** messages (by count/bytes/latency), **retry** with backoff, and support **flow control** (limit outstanding messages/bytes to avoid running out of memory).
- **Publish-side idempotency** isn't guaranteed, because retries can create duplicates. Consumers must deduplicate (or use exactly-once subscriptions).

### 4. Subscription
- A named resource attached to **one topic** that represents a **stream of messages for one consumer group**. Multiple subscriber instances on the **same subscription share the load** (competing consumers). **Different subscriptions get separate copies** (fan-out).
- **Message retention on the subscription** (10 min–7 days, default 7 days): how long **unacked** messages are kept. Optionally **retain acked messages** too, for replay.
- **Expiration policy**: subscriptions with no activity **are deleted after 31 days by default**. **Set it to "never expire" for production.**

### 5. Subscription Delivery Types
- **Pull (StreamingPull)**: subscribers open **long-lived gRPC streams** and receive messages with flow control. Gives the **highest throughput, full control and exactly-once support**. Used by GKE/VM workers.
- **Push**: Pub/Sub **sends HTTPS POST requests** to an endpoint (Cloud Run/Functions/any HTTPS URL) with an **OIDC token** for authentication. The endpoint acks with a 2xx response. Throughput is adjusted with **slow start/push backoff** based on endpoint success.
- **BigQuery subscription**: writes messages **directly into a BigQuery table** (using a topic schema or a raw `data` column). No Dataflow needed for simple ingestion.
- **Cloud Storage subscription**: writes batches of messages as **files to a GCS bucket** (Avro/text), for archival or data lake ingestion.

### 6. Acknowledgement and Ack Deadline
- The subscriber **must ack** each message after processing it. Unacked messages are **redelivered** after the **ack deadline** (10–600s, default 10s).
- **Lease management**: client libraries **automatically extend (modAckDeadline)** deadlines for messages still in progress, up to the max extension period. **Nack** means redeliver immediately (or after the retry policy backoff).

### 7. Retry Policy
- **Immediate redelivery** (default) or **exponential backoff** (min/max backoff 0–600s) for nacked or expired messages. Prevents tight retry loops hammering failing downstream systems.

### 8. Dead Letter Topic (DLT)
- After **max delivery attempts** (5–100), messages are **forwarded to a dead-letter topic** instead of retrying forever. This **isolates poison messages**.
- Requires the **Pub/Sub service agent** to have `roles/pubsub.publisher` on the DLT and `roles/pubsub.subscriber` on the source subscription. **You must have a subscription on the DLT**, or dead-lettered messages are lost.

### 9. Message Ordering
- Enable **message ordering on the subscription** + publish with an **ordering key**. Messages for the same key are delivered **in order, one batch at a time**, and **parallelism happens across keys**.
- **Publish failure for a key pauses that key** (the publisher must call `resumePublish`). Ordering is per region, and it **reduces throughput per key** (~1 MB/s per ordering key).

### 10. Exactly-once Delivery
- A subscription setting (**pull only**, regional guarantee) where an **acked message is never redelivered**, and ack results are returned (success/failure) so the subscriber knows the ack actually committed.
- It is still **"exactly-once delivery" rather than end-to-end exactly-once processing**, so side effects in external systems still need idempotency.

### 11. Filtering
- **Subscription filters** on **message attributes** (`attributes.eventType = "order.created"`). Messages that don't match are **automatically acked and not delivered** (no compute cost; delivery charges still apply to filtered messages in some cases).
- The filter is **set at creation and immutable**. Lets each service subscribe to only the events it needs from a shared topic.

### 12. Seek and Replay
- **Seek to timestamp**: rewinds or fast-forwards a subscription to redeliver messages (needs **retain acked messages** or topic retention). **Seek to snapshot**: restores the ack state captured in a **snapshot**.
- **Snapshot**: captures a subscription's unacked/acked state **before a risky deploy**. If the new consumer version corrupts processing, **seek back to the snapshot** and reprocess.

### 13. Flow Control and Scaling
- **Subscriber flow control**: `maxOutstandingMessages`/`maxOutstandingBytes` per client stop consumers from being overwhelmed and from hitting out-of-memory errors.
- **Autoscaling consumers**: GKE **HPA on the external metric `num_undelivered_messages`** (backlog), Cloud Run push scaling, or **KEDA**. Dataflow autoscaling for streaming pipelines.

### 14. Monitoring Metrics
- **`subscription/num_undelivered_messages`** (backlog), **`subscription/oldest_unacked_message_age`** (**the key SLI**: consumers falling behind), `ack_message_count`, `dead_letter_message_count`, push request latencies and error codes, `topic/send_request_count`.
- Alert on **oldest unacked age > SLO** (e.g., 5 min) and on **DLT message count > 0**.

### 15. Security
- **IAM**: `roles/pubsub.publisher` (on the topic), `roles/pubsub.subscriber` (on the subscription), `viewer`, `editor`, `admin`. **Grant at the topic/subscription level** for least privilege. Topics can be **cross-project** (publisher in project A, subscriber in project B).
- **CMEK**, **VPC-SC**, **message storage policy**, and **authenticated push** (OIDC tokens with audience validation).

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a topic and a pull subscription with a dead-letter topic from the Console? Step by step.**
**A:** ☰ **Pub/Sub → Topics** → **+ CREATE TOPIC** → **Topic ID** (`orders`) → keep **Add a default subscription** checked or uncheck it → optionally **Use a schema**, **Set message retention duration**, **Customer-managed encryption key** → **CREATE**. Create the DLT topic `orders-dlq` (+ a subscription on it). Then **Subscriptions → + CREATE SUBSCRIPTION** → ID `orders-worker` → select the topic → **Delivery type: Pull** → **Message retention**, **Expiration: Never expire**, **Acknowledgement deadline 60s** → check **Enable dead lettering** → DLT `orders-dlq`, **max delivery attempts 10** → **Retry policy: exponential backoff** → optionally **Exactly once delivery** → **CREATE**. Grant the Pub/Sub service agent the DLT permissions shown in the Console.

**Q2. Pub/Sub delivers duplicate messages. Why, and how do you build an idempotent consumer?**
**A:** Pub/Sub is **at-least-once**: duplicates happen with **publisher retries**, **ack deadline expiry** (slow processing), lost acks, or redelivery after a subscriber crash. Fix: **dedupe with a business key/message ID** in a store (Redis `SETNX` with TTL, a DB **unique constraint**, Spanner/Firestore transactions), and make writes **upserts**. Keep processing time **shorter than the ack deadline** (or let the client libraries extend leases). For pull workers, use **exactly-once delivery**. Make downstream API calls with **idempotency keys**.

**Q3. Subscription backlog is growing and `oldest_unacked_message_age` is rising. How do you troubleshoot?**
**A:** 1) **Are consumers healthy and scaled?** Check pod/instance count, CPU and errors. Scale out with **HPA on `num_undelivered_messages`**. 2) **Are messages being nacked or retried?** Check **error logs**, DLT counts, and **poison messages** blocking ordered keys. 3) **Is a downstream dependency slow?** DB/API latency means processing takes longer than the ack deadline, which causes **redelivery storms**. 4) **Is flow control too restrictive?** Tune `maxOutstandingMessages`. 5) With ordering enabled, a **single hot key** limits throughput. Alert on the age SLO before it breaches.

**Q4. When do you use Push vs Pull subscriptions?**
**A:** **Push**: serverless consumers (**Cloud Run/Functions**), **low-to-medium throughput**, no long-running worker processes. Pub/Sub manages delivery rate, and authentication uses **OIDC**. **Pull (StreamingPull)**: **high throughput**, **batch processing**, **flow control**, **exactly-once delivery**, workers behind private networks without a public HTTPS endpoint (GKE/VMs/Dataflow). **BigQuery/GCS subscriptions**: **direct sink ingestion without code**. Product pattern: pull for core high-volume pipelines, push for event-driven serverless glue.

**Q5. How do you guarantee ordered processing for events of the same entity (e.g., per order ID)?**
**A:** Publish with **`ordering_key = order_id`** (with ordering enabled in the publisher client) and enable **message ordering on the subscription**. Pub/Sub then delivers messages for the same key **in publish order**, while **different keys are processed in parallel**. Handle **publish failures** (call `resumePublish` for that key). Account for **lower per-key throughput** and **redelivery of the entire batch** after a nack. Keep consumers idempotent and use **sequence numbers** in the payload for defensive ordering checks.

**Q6. How do you safely deploy a new consumer version and be able to reprocess if it corrupts data?**
**A:** Before the deploy, create a **snapshot**: ☰ **Pub/Sub → Snapshots → + CREATE SNAPSHOT** (select the subscription), or `gcloud pubsub snapshots create pre-v2 --subscription=orders-worker`. Deploy v2 (canary first). If v2 processes messages incorrectly, **roll back the code** and **seek** the subscription: Subscription → **REPLAY MESSAGES** (seek) → **To a snapshot** `pre-v2` → **SEEK**. Messages processed since the snapshot are redelivered. You need **retain acked messages** or topic retention for timestamp seeks. Consumers must be idempotent.

**Q7. Design an event-driven order processing system on GCP using Pub/Sub.**
**A:** The `orders-api` (Cloud Run) writes the order to **Spanner/Cloud SQL** and publishes an `order.created` event to the **`orders` topic**, using the **transactional outbox pattern** (an outbox table + CDC/relay) so the DB commit and event publish stay consistent. **Fan-out subscriptions** with **attribute filters**: `payment-svc`, `inventory-svc`, `notification-svc` (push to Cloud Run), and a **BigQuery subscription** for analytics. Each subscription has a **DLT + exponential backoff** and **ordering by order_id** where needed. Consumers are idempotent. Alert on **oldest unacked age per subscription** and DLT > 0. Use **schemas (protobuf)** for contracts between teams.

**Q8. How do you handle poison messages without blocking the pipeline?**
**A:** Configure a **dead-letter topic** with **max delivery attempts** (e.g., 5–10) + an **exponential backoff retry policy**. The consumer should **classify errors**: **non-retryable** (schema/validation errors) → **ack and log**, or explicitly publish to the DLQ with error metadata. **Transient** errors → **nack** to retry. Monitor **DLT message counts**, give the owning team a **DLQ dashboard/runbook**, and build a **redrive tool** that republishes fixed messages from the DLQ subscription back to the main topic. **Schema validation at publish** stops bad messages at the source.

**Q9. How do you autoscale GKE consumers based on Pub/Sub backlog?**
**A:** Use an **HPA with an External metric** through the **Custom Metrics Stackdriver Adapter** (or **KEDA's GCP Pub/Sub scaler**): metric `pubsub.googleapis.com|subscription|num_undelivered_messages` filtered by `resource.labels.subscription_id`, with a target like **AverageValue 100 messages per pod**. Set **min/max replicas** (max limited by downstream DB capacity). Combine with **cluster autoscaler** for node capacity. Tune **flow control** per pod. Validate with load tests, so latency SLO stays within target at peak backlog.

**Q10. How do you secure Pub/Sub in a multi-project product company?**
**A:** **Least privilege at the resource level**: the publisher SA gets `pubsub.publisher` **only on its topic**, the consumer SA gets `pubsub.subscriber` **only on its subscription**, with no project-wide editor. Use **cross-project topics** with explicit IAM for domain ownership. **Authenticated push** with OIDC (validate the audience). Use **CMEK**, a **message storage policy** for residency, and a **VPC-SC perimeter** around sensitive data. Use **schemas** for contract enforcement. Disable subscription expiration for production subscriptions. Manage everything through **Terraform** with naming conventions and labels.
