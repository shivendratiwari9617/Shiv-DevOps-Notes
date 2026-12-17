# 18. Service Bus, Event Hubs and Event Grid

## Main Service – Azure Messaging Services
Azure offers three complementary messaging services, chosen by the **type of data**.
- **Service Bus** is an **enterprise message broker** for **commands and business messages** (queues and topics, transactions, ordering, dead-lettering).
- **Event Hubs** is a **high-throughput, partitioned event streaming platform** (Kafka-compatible) for **telemetry, logs and clickstreams**.
- **Event Grid** is a **serverless event router** for **discrete, reactive events** ("a blob was created") delivered to handlers, push or pull.

A good rule: **message = "do this" (Service Bus), event stream = "this happened, a lot" (Event Hubs), event notification = "this happened, react" (Event Grid).** **Storage Queues** remain a cheap, simple option for basic queueing at very large scale.

---

## Entities and Sub-Entities – Service Bus

### 1. Namespace and Tiers
- A **namespace** (`<name>.servicebus.windows.net`) is the container for queues and topics, and the unit for networking, auth and DR. **Tiers**: **Basic** (queues only), **Standard** (topics, shared capacity, 256 KB messages) and **Premium** (**dedicated Messaging Units** for predictable throughput and latency, up to **100 MB messages**, VNet/Private Link, zone redundancy, CMK, Geo-DR, JMS 2.0).
- Use **Premium for production**: it isolates you from noisy neighbours and supports the enterprise network and DR features.

### 2. Queues and Topics/Subscriptions
- **Queue**: point-to-point, **competing consumers** share the load. **Topic**: pub/sub, each **subscription** gets its own copy of matching messages (a virtual queue per subscriber) and has its own lock, delivery count and DLQ.
- **Subscription rules** filter and transform: **SQL filters** (`region = 'IN' AND amount > 1000`), **correlation filters** (fast equality on properties) and actions. Auto-forwarding chains entities (topic → queue).

### 3. Message Anatomy and Settlement
- A message has a **body**, **system properties** (`MessageId`, `SessionId`, `CorrelationId`, `TimeToLive`, `ScheduledEnqueueTime`, `DeliveryCount`) and **custom properties**. Use `MessageId` for duplicate detection and `CorrelationId` for tracing.
- **Receive modes**: **PeekLock** (default; message is locked, then **Complete / Abandon / Defer / Dead-letter**; if the lock expires, it is redelivered) and **ReceiveAndDelete** (at-most-once). The **lock duration** (default 1 min, max 5) must exceed processing time, or you must renew the lock.

### 4. Dead-Letter Queue (DLQ)
- Every queue and subscription has a **sub-queue** (`<entity>/$deadletterqueue`). Messages move there when **MaxDeliveryCount** (default 10) is exceeded, when the TTL expires (if dead-lettering on expiry is enabled), on **filter-evaluation errors**, or when the app dead-letters explicitly with a reason.
- DLQ messages carry `DeadLetterReason` and `DeadLetterErrorDescription`. Build **monitoring and a reprocessing tool**, because DLQs are not automatically drained.

### 5. Sessions, Ordering, Duplicate Detection and Transactions
- **Sessions** give **FIFO per session ID** (e.g., all messages for one order) with exclusive consumer ownership and session state, which is the way to get ordering with parallelism. Without sessions there is no ordering guarantee under competing consumers.
- **Duplicate detection** (a window up to 7 days, by `MessageId`) and **transactions** (send/complete atomically across entities within a namespace) enable safe producer retries. **Scheduled messages**, **deferral**, **TTL** and **partitioning** (Standard) are other features.

### 6. Security and DR
- **Microsoft Entra RBAC** (`Azure Service Bus Data Sender/Receiver/Owner`) with managed identities, and **disable SAS/local auth**. **Private Endpoints**, IP/VNet rules, TLS 1.2 and CMK (Premium).
- **Geo-Disaster Recovery** (Premium) pairs two namespaces with an **alias**: **metadata only** (entities, config) is replicated and failover switches the alias. **Messages in flight are not replicated**, so plan for loss or use **Geo-Replication** (data replication) where available.

---

## Entities and Sub-Entities – Event Hubs

### 7. Namespace, Event Hub and Partitions
- **Namespace** (tiers **Basic, Standard, Premium, Dedicated**) → **Event Hub** (like a Kafka topic) → **Partitions** (ordered, append-only logs; **ordering is guaranteed only within a partition**). Events are routed to partitions by a **partition key** (hash) or round-robin.
- **Partition count** sets the **maximum consumer parallelism** and is fixed at creation for Basic/Standard (it can increase on Premium/Dedicated). Plan for peak consumers and throughput up front.

### 8. Throughput, Retention and Tiers
- **Throughput Units (TU)** in Standard (1 TU ≈ 1 MB/s or 1,000 events/s ingress, 2 MB/s egress) with **Auto-Inflate**, **Processing Units (PU)** in Premium, **Capacity Units** in Dedicated. Exceeding capacity gives **ServerBusy/throttling**.
- **Retention**: 1 day (Basic), up to 7 days (Standard), up to 90 days (Premium/Dedicated). It is a **replayable log**, not a queue: events are not deleted on read.

### 9. Consumer Groups, Checkpointing and Offsets
- A **consumer group** is an independent view of the stream (one per downstream application: analytics, alerts, archive). Each reader tracks an **offset/sequence number**, and the **EventProcessor** libraries store **checkpoints** in Blob Storage and balance partitions across instances.
- Delivery is **at-least-once**: after a crash a batch may be reprocessed, so consumers must be **idempotent**. Checkpoint **after** successful processing (not every event, to limit storage calls).

### 10. Capture, Kafka and Schema Registry
- **Capture** automatically archives the stream to **Blob/ADLS Gen2** (Avro or Parquet, with time/size windows) for the data lake, with no code. **Kafka endpoint** (`:9093`, Standard and above) lets existing Kafka producers and consumers connect with a config change (SASL with Entra OAuth or connection string).
- **Schema Registry** stores Avro/JSON schemas for compatibility. Consumers: **Azure Functions, Stream Analytics, Databricks/Spark, Fabric Eventstreams, Data Explorer**. Security: Entra RBAC (`Azure Event Hubs Data Sender/Receiver`), Private Link and Geo-DR (alias, metadata pairing).

---

## Entities and Sub-Entities – Event Grid

### 11. Topics, Event Subscriptions and Handlers
- **Event sources** publish to **topics**: **System topics** (built-in events from Azure services: Blob, Resource Groups/Subscriptions, Key Vault, Container Registry, App Configuration...), **Custom topics** (your apps), **Domains** (thousands of topics for multi-tenant) and **Partner topics**. **Event Grid namespaces** add an **MQTT broker** and **pull delivery**.
- An **event subscription** binds a topic to a **handler** (Functions, Logic Apps, Webhook, Service Bus, Event Hubs, Storage Queue, Hybrid Connections) with **filters** (event types, **subject prefix/suffix**, advanced filters on data fields). Schemas: **CloudEvents v1.0** (recommended) or the Event Grid schema.

### 12. Delivery, Retry and Dead-Lettering
- **Push delivery** with **at-least-once** semantics and **no ordering guarantee**. **Retry** uses exponential backoff for up to 24 hours (configurable attempts and event TTL), and undeliverable events can go to a **dead-letter Blob container**. Webhook endpoints require a **validation handshake**.
- **Managed identity delivery** to Service Bus/Event Hubs/Storage so no keys exist. Event Grid is for **notifications** (small payloads, reference data), not for high-volume streaming or guaranteed order (use Service Bus/Event Hubs).

---

## Interview Questions – Product-Company Mindset

**Q1. Service Bus vs Event Hubs vs Event Grid vs Storage Queue: how do you choose?**
**A:** **Service Bus**: business messages that must be processed reliably (orders, payments) with **transactions, sessions (ordering), DLQ, duplicate detection and pub/sub filters**. **Event Hubs**: **millions of events per second** (telemetry, logs, clickstream) where consumers **replay** and scale by partitions, and Kafka compatibility matters. **Event Grid**: **reactive, discrete notifications** from Azure services or apps with filtering and fan-out to handlers (e.g., blob uploaded → function). **Storage Queue**: simple, huge, cheap queues with no advanced features. Product-company answer: often combined, e.g., **Event Grid (blob created) → Service Bus queue → worker**, and **Event Hubs → Stream Analytics/Databricks** for analytics.

**Q2. How do you create a Service Bus namespace and queue with production settings? Step by step.**
**A:** Search **"Service Bus" → + Create**. **Basics**: Subscription, RG, **Namespace name**, Location, **Pricing tier: Premium**, **Messaging units: 1** (scale later), zone redundancy. **Networking**: **Public network access: Disabled**, **+ Private endpoint**, min TLS 1.2 → **Review + create**. Open the namespace → **Entities → Queues → + Queue**: Name `orders`, **Max delivery count 5–10**, **Message time to live**, **Lock duration 1–5 min** (above processing time), **Enable duplicate detection** (10 min), **Dead lettering on message expiration**, and **Enable sessions** only if you need ordering → **Create**. Then **Access control (IAM)**: give apps **Azure Service Bus Data Sender/Receiver**, and **Settings → Properties → Local authentication: Disabled**.

**Q3. How do you make a Service Bus consumer reliable (retries, poison messages, duplicates)?**
**A:** Use **PeekLock**: complete only after the work is committed. Make the handler **idempotent** (idempotency key = `MessageId` or business key, upsert, or a processed-messages table), because delivery is at-least-once. Set **MaxDeliveryCount** (about 5) so poison messages go to the **DLQ** with a reason, and apply **exponential backoff** for transient errors (abandon, or schedule a retry). **Renew locks** for long jobs or use short work units. **Monitor the DLQ count** and have a runbook: open **Service Bus Explorer** (queue → **Service Bus Explorer → Dead-letter tab → Peek from start**), inspect `DeadLetterReason`, fix the cause, then **Resend** (repair and resubmit) after the fix.

**Q4. How do you implement pub/sub with filtering and ordered processing? Step by step.**
**A:** Create a **topic**: **Entities → Topics → + Topic** (`order-events`) → open it → **+ Subscription** per consumer (`billing`, `shipping-india`) with its own max delivery count and lock duration. For filtering: subscription → **Rules → + Add rule** (delete the default `$Default` true-rule), **Filter type: SQL filter** `region = 'IN' AND priority = 'high'` (or a correlation filter for speed) → **Save**. For ordering, enable **Sessions** on the subscription and have producers set **`SessionId` = order ID**, so all messages of an order are processed in order by one consumer at a time, while different orders run in parallel. Note that sessions reduce parallelism per session, and hot sessions can bottleneck.

**Q5. How do you design an Event Hubs pipeline (partitions, consumer groups, ordering)? Step by step.**
**A:** Create the namespace (**Event Hubs → + Create**, Standard/Premium, TUs/PUs and **Auto-Inflate**), then **Entities → Event Hubs → + Event Hub**: Name, **Partition count** (e.g., 16, sized for peak consumer parallelism), **Retention** (e.g., 3–7 days), and enable **Capture** (Storage account/container, Avro, 5-minute/300 MB windows) → **Create**. Under **Consumer groups → + Consumer group** create one per consumer app (`$Default` is for testing). Producers set a **partition key** (e.g., `deviceId`) so related events stay **ordered within a partition**. Consumers use the **EventProcessorClient** with Blob checkpointing, and are idempotent. Remember partition count is hard to change later.

**Q6. Producers see `ServerBusy` throttling and consumers lag behind. How do you troubleshoot Event Hubs?**
**A:** **Throttling**: check **Incoming/Outgoing MB and Throttled Requests** metrics against your TU/PU capacity, and enable **Auto-Inflate** (or add PUs/move to Premium/Dedicated). Also look for a **hot partition** (skewed partition key) and use batching and AMQP connection reuse in producers. **Consumer lag**: compare the latest sequence number vs the checkpoint (or Kafka consumer-lag metrics), check that the number of consumer instances matches the partitions (extra instances sit idle), the processing time per batch, frequent checkpoint overhead, and the downstream DB's limits. Fix with more consumer instances (up to the partition count), larger batches, parallel processing per partition, and a better key.

**Q7. How do you trigger a Function when a blob is uploaded, using Event Grid? Step by step.**
**A:** Open the **Storage account → Events → + Event Subscription**. **Name**, **Event schema: Cloud Events Schema v1.0**, **Topic type** = Storage account (system topic), **Filter to event types: Blob Created**, **Endpoint type: Azure Function** → **Select an endpoint** (the function app and function). On the **Filters** tab add **Subject begins with** `/blobServices/default/containers/uploads/` (and optionally **ends with** `.csv`). On **Additional features** set **Dead-lettering** to a Storage container, a **Retry policy** (max attempts 30, TTL 1440 min) and **Managed identity for delivery** → **Create**. Because delivery is at-least-once, make the function idempotent. For heavy processing, route to **Service Bus** instead and process with workers.

**Q8. How do you secure the messaging layer?**
**A:** Use **Entra ID RBAC with managed identities** (Sender/Receiver data roles per queue or per namespace) and **disable SAS/local auth** on Service Bus and Event Hubs (Event Grid delivery through managed identity). Put namespaces on **Private Endpoints** with public access disabled, require TLS 1.2, use **CMK** if required, and keep diagnostic logs (operational/runtime audit logs) in Log Analytics. Apply **least-privilege per entity**, rotate any remaining SAS keys (separate keys for sender and listener), and enforce all of it with **Azure Policy**. Do not put secrets or PII in message bodies unless encrypted, and validate/sanitize consumer input.

**Q9. How do you design DR for Service Bus and Event Hubs?**
**A:** Use **Geo-Disaster Recovery** (Premium Service Bus, Event Hubs Standard+/Dedicated): pair a primary and secondary namespace with an **alias** connection string, and on failover the alias points to the secondary (metadata only). **In-flight messages and events are not replicated**, so RPO is not zero. Use Geo-Replication (data replication) where available for lower RPO, or design **active-active** (producers write to both regions, consumers idempotent). Make clients use the alias, practise failover/failback with the runbook, replicate dependent data stores, and for Event Hubs archive via **Capture** to GRS storage as the replay source.

**Q10. How do you achieve "exactly-once" effects across a database and a message broker?**
**A:** True exactly-once delivery doesn't exist across systems, so combine **at-least-once delivery with idempotent processing**. Use the **transactional outbox pattern**: write the business change and an outbox row in the **same DB transaction**, then a relay publishes to Service Bus (and marks the row as sent), using a stable `MessageId` so **duplicate detection** removes retries. On the consumer side store processed message IDs (or use natural upserts/version checks) and complete the message after the DB commit. Use Service Bus **transactions** to atomically complete one message and send follow-ups, and sagas/compensation for multi-service workflows.

**Q11. How do you size and control cost for these services?**
**A:** **Service Bus**: Standard for low-volume/dev (pay per operation + base charge), **Premium** for production (cost per Messaging Unit, scale MUs with CPU/memory metrics, use batching and prefetch to lower operations). **Event Hubs**: size TUs/PUs to peak MB/s, enable **Auto-Inflate** with a cap, right-size partitions, use **Capture** instead of custom archivers, pick retention you really need, and consider **Reserved capacity** for steady Dedicated/Premium. **Event Grid**: pay per operation, so filter at the subscription to avoid delivering unneeded events. Review the actual message volumes monthly and tag namespaces per team.

**Q12. What do you monitor and alert on for messaging systems?**
**A:** **Service Bus**: **Active messages** (backlog growth), **Dead-lettered messages** (any increase), scheduled messages, **Server errors**, **Throttled requests**, and Premium CPU/memory %. **Event Hubs**: Incoming/Outgoing requests and bytes, **Throttled requests**, **Server errors**, and **consumer lag** (checkpoint vs latest sequence, or Kafka lag exporters). **Event Grid**: **Delivery failures, dropped events, dead-letter count, delivery latency**. Alert on symptoms (processing latency SLO, backlog age) as well as on resource metrics, ship diagnostic logs to Log Analytics, and create dashboards and runbooks for DLQ draining and consumer scaling (KEDA scaling from queue length).
