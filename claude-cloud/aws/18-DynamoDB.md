# 18. Amazon DynamoDB

## Main Service – Amazon DynamoDB
DynamoDB is AWS's **fully managed, serverless NoSQL key-value and document database** that delivers **consistent single-digit-millisecond latency at any scale**. Data is automatically **partitioned by hash of the partition key** and replicated across **3 AZs** in a region, with no servers, patching or capacity planning (choose **on-demand** or **provisioned** capacity). It excels at **known access patterns** (key lookups, range queries within a partition) and is the default for high-scale, low-latency workloads (carts, sessions, orders, IoT, gaming, metadata), but it is **not** suited for ad-hoc joins or complex analytics.

---

## Entities and Sub-Entities

### 1. Table, Items and Attributes
- A **table** holds **items** (rows) with **attributes** (columns) with no fixed schema except the primary key. **Item size limit = 400 KB** (including attribute names, so keep names short and store large blobs in S3 with a pointer).
- Types: scalar (String, Number, Binary, Boolean, Null), **document** (List, Map) and **sets** (String/Number/Binary set). Tables are **regional**, with names unique per account/region.

### 2. Primary Key: Partition Key and Sort Key
- **Simple key** = partition key (PK) only. **Composite key** = PK + **sort key (SK)**. The PK is hashed to choose the **physical partition**, and items with the same PK are stored together **ordered by SK**, which allows range queries (`begins_with`, `between`, `>`, `<`).
- A good PK has **high cardinality and uniform access** (e.g., `userId`, `orderId`), so avoid low-cardinality keys (`status`, `date`) that cause **hot partitions**. Partition limits: **3,000 RCU / 1,000 WCU per partition**, and **adaptive capacity** rebalances throughput, but it can't fix a single hot key beyond those limits.

### 3. Read/Write Capacity Modes
- **On-demand**: pay per request (RRU/WRU), no capacity planning, instantly handles up to **2× the previous peak** (and more over time), best for **spiky/unknown** traffic and new apps. **Provisioned**: you set **RCU/WCU** (with **Auto Scaling** via Application Auto Scaling target tracking, optional **reserved capacity** discount), cheaper for **steady, predictable** traffic.
- Units: **1 RCU** = one strongly consistent read of up to **4 KB**/s (two eventually consistent reads, **transactional read = 2 RCU**). **1 WCU** = one write of up to **1 KB**/s (**transactional write = 2 WCU**). You can switch modes (once every 24 hours).

### 4. Consistency Models
- **Eventually consistent reads** (default, half the cost) and **strongly consistent reads** (`ConsistentRead=true`, latest committed, not available on GSIs or on global table replicas in other regions, higher latency). **Transactional** reads/writes are serializable and ACID.
- Cross-region **Global Tables** use **last-writer-wins** conflict resolution (by default, with an option of multi-region strong consistency in newer releases), so design for **idempotency and region-affinity** of writes.

### 5. Secondary Indexes (GSI and LSI)
- **GSI (Global Secondary Index)**: a **different PK/SK** (alternative access pattern), has its **own provisioned/on-demand capacity**, replicated **asynchronously (eventually consistent)**, can be added/removed anytime (up to 20 by default), and has **projection** (`KEYS_ONLY`, `INCLUDE`, `ALL`). Writes to the base table consume WCU on each affected GSI, and **GSI throttling can throttle the base table writes**.
- **LSI (Local Secondary Index)**: **same PK, different SK**, must be created **at table creation**, supports **strongly consistent reads**, shares the table's capacity, and imposes a **10 GB limit per partition key** (item collection). Max 5 per table. Prefer GSIs unless you need LSI's strong consistency.

### 6. Query vs Scan, Pagination and Expressions
- **GetItem/BatchGetItem** (key lookup, up to 100 items/16 MB), **Query** (all items with a given PK, optionally a SK condition, efficient), **Scan** (reads the **whole table**, expensive, avoid in production paths or use parallel scan for batch jobs). A **FilterExpression applies after the read** (you still pay for the scanned items).
- Responses are capped at **1 MB**, with `LastEvaluatedKey` for pagination. **Projection expressions** limit returned attributes, **ConditionExpressions** guard writes, **UpdateExpression** modifies attributes atomically (`SET counter = counter + :inc`). **PartiQL** gives SQL-like syntax over the same engine.

### 7. Conditional Writes, Transactions and Batch Operations
- **Conditional writes** (`attribute_not_exists(pk)`, a `version = :v` check) give **optimistic locking and idempotency** (e.g., "create if not exists", dedupe by request ID). **TransactWriteItems / TransactGetItems**: all-or-nothing across **up to 100 items** and multiple tables (2× capacity cost).
- **BatchWriteItem** (25 items) / **BatchGetItem** are not transactional and can partially fail (handle `UnprocessedItems` with exponential backoff and jitter).

### 8. Data Modeling and Single-Table Design
- Model **from access patterns, not entities**: list queries, then design PK/SK (and GSIs) to satisfy them. **Single-table design** stores multiple entity types in one table with overloaded keys (`PK=USER#123`, `SK=ORDER#2025-01-05#987`) so that a single `Query` fetches a user and their orders (no joins).
- Techniques: **composite sort keys**, **GSI overloading**, **sparse indexes** (only items with the attribute appear in the index), **write sharding** (`PK#0..N` suffix for hot keys), **adjacency lists** for many-to-many, and **versioned items**. Trade-off: the model is rigid, and new access patterns may require new indexes/backfills.

### 9. DynamoDB Streams and Event-Driven Patterns
- **Streams** capture item-level changes (insert/modify/delete) in order **per item/partition** with **24-hour retention**, with view types `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, `NEW_AND_OLD_IMAGES`. **Lambda event source mapping** processes them (batching, bisect-on-error, DLQ/destination), and **EventBridge Pipes** can filter/route them.
- Uses: CDC to search (OpenSearch), materialized views/aggregations, audit trails, cache invalidation, cross-service replication. Alternative: **Kinesis Data Streams for DynamoDB** (longer retention, multiple consumers).

### 10. Time to Live (TTL)
- Mark an attribute (epoch seconds) as the TTL, and DynamoDB **deletes expired items in the background at no cost (no WCU)**, usually within **a few days (up to ~48 h) after expiry**, and so filter expired items in queries if strict semantics are needed. Deletions appear in Streams (tagged as system deletes), which can **archive to S3**.
- Use for sessions, temporary tokens, caches, and event data retention.

### 11. Global Tables (Multi-Region, Multi-Active)
- A **multi-region, multi-active replicated table**: you can read and write in any replica region, with typically **sub-second replication**, **99.999% availability SLA**, and **conflict resolution by last-writer-wins** (timestamp-based). Requires streams, and the capacity settings (e.g., on-demand or equal write capacity) on all replicas.
- Used for **global low-latency access and regional DR/active-active**. Design: region-affine writes (home region per user), idempotent operations, and watch `ReplicationLatency`.

### 12. DAX (DynamoDB Accelerator)
- A **fully managed, in-memory, write-through cache** (cluster of nodes in your VPC) providing **microsecond read latency** for eventually consistent reads, with **item cache** (GetItem/BatchGetItem) and **query cache** (Query/Scan results, TTL-based). The API is **compatible with the DynamoDB SDK** (change the client/endpoint).
- Good for **read-heavy, hot-key** workloads. Not for strongly consistent or write-heavy loads, and it's a VPC-only cluster (needs an SG/port 8111/9111, an IAM role).

### 13. Backup, Restore and Import/Export
- **Point-in-time recovery (PITR)**: continuous backups with **per-second restore within the last 35 days** (restore to a **new table**). **On-demand backups** (full, no performance impact, kept until deleted) and **AWS Backup** (cross-region/account copies, Vault Lock).
- **Export to S3** (DynamoDB JSON/Ion, from PITR, **no RCU consumed**) for analytics with Athena, and **Import from S3** (CSV/JSON/Ion) into a new table. Also **deletion protection** to stop accidental table deletion.

### 14. Security and Access Control
- **Encryption at rest is always on** (AWS-owned key by default, AWS-managed key or **customer-managed KMS CMK**), TLS in transit. **IAM** controls access, with **fine-grained** conditions: `dynamodb:LeadingKeys` (row-level by partition key = `${aws:userid}`/cognito identity), `dynamodb:Attributes` (attribute-level), and `dynamodb:Select`.
- Private access via a **gateway VPC endpoint** (free, with an endpoint policy), **resource-based policies** for cross-account access, and **CloudTrail** data events. Use **least-privilege roles** per service (Pod Identity/task role/Lambda role).

### 15. Monitoring and Troubleshooting
- **CloudWatch metrics**: `ConsumedReadCapacityUnits/WriteCapacityUnits`, `ThrottledRequests`, `ReadThrottleEvents/WriteThrottleEvents`, `SuccessfulRequestLatency`, `SystemErrors` (5xx), `UserErrors` (4xx), `ConditionalCheckFailedRequests`, `ReplicationLatency`, `ReturnedItemCount`, `TimeToLiveDeletedItemCount`.
- **CloudWatch Contributor Insights** shows the **most accessed/throttled keys** (finding hot keys). Throttling errors: `ProvisionedThroughputExceededException` (SDKs retry with backoff automatically), `ThrottlingException`, `RequestLimitExceeded`. Use alarms on throttles and on auto-scaling limits.

### 16. Table Classes and Cost Model
- **Standard** vs **Standard-IA** (about 60% lower storage cost, higher read/write cost) for tables with rarely accessed data (logs, audit, history). Costs: **RRU/WRU or RCU/WCU, storage, GSIs, streams reads, backups/PITR, global tables replicated writes, DAX nodes**, data transfer.
- Levers: batch/eventually consistent reads, small items and short attribute names, avoid scans, projection minimization, TTL for old data, reserved capacity for provisioned, and on-demand→provisioned switch when traffic stabilizes.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a DynamoDB table and a GSI from the console? Step by step.**
**A:** **DynamoDB → Tables → Create table** → **Table name** `Orders`, **Partition key** `customerId` (String), **Sort key** `orderTs#orderId` (String) → **Table settings: Customize settings** → **Table class: Standard**, **Capacity mode: On-demand** (or Provisioned with auto scaling), **Encryption: AWS KMS (customer managed)**, **Enable deletion protection**, tags → **Create table**. Open the table → **Indexes tab → Create index** → **Partition key** `status`, **Sort key** `orderTs`, **Attribute projections: Include** (choose attributes) → **Create index** (it backfills). Then enable **PITR** (**Backups tab → Edit → Turn on**), **TTL** (**Additional settings → Time to Live → Turn on**) and **Streams** (**Exports and streams → Turn on**) as needed.

**Q2. Design a DynamoDB model for an e-commerce app (customers, orders, order items) with access patterns.**
**A:** First list the patterns: get a customer, list a customer's orders (latest first), get an order with its items, list orders by status for fulfilment. Single-table: `PK=CUSTOMER#<id>` / `SK=PROFILE`, `PK=CUSTOMER#<id>` / `SK=ORDER#<ts>#<orderId>`, `PK=ORDER#<orderId>` / `SK=ITEM#<n>`, and a **GSI1** (`GSI1PK=STATUS#<status>`, `GSI1SK=<ts>`) for fulfilment queues (with write sharding if one status is hot). One `Query` gives a customer's orders and another gives an order and all its items, without joins. Keep items < 400 KB, avoid scans, and document the patterns because they drive the key design.

**Q3. You get `ProvisionedThroughputExceededException`/throttling even though the table has spare capacity. Why?**
**A:** Usually a **hot partition/hot key**: one PK exceeds **1,000 WCU / 3,000 RCU** per partition, or a **GSI is throttled** (its low capacity back-pressures the base-table writes). Find it with **Contributor Insights** (most accessed keys) and the table/GSI throttle metrics. Fixes: redesign the key for uniform distribution, **write sharding** (`PK#shard`), caching hot reads with **DAX**, increasing GSI capacity (or on-demand mode), batching/retrying with **exponential backoff and jitter**, and spreading the load over time (queue-based load leveling with SQS).

**Q4. On-demand vs provisioned capacity: how do you choose and optimize cost?**
**A:** **On-demand** for new, spiky, unpredictable or low-utilization tables (no capacity planning and no throttling for typical growth). **Provisioned + Auto Scaling** for steady, predictable traffic, which is usually **cheaper** (and add **reserved capacity** for the baseline). Compare monthly cost with the real metrics (`ConsumedRead/WriteCapacityUnits`), and switch when utilization is stable (limited to one switch every 24 hours). Other levers: **Standard-IA table class** for cold data, **TTL** for expiring data, eventually consistent reads, smaller items, and no unneeded GSIs/streams.

**Q5. GSI vs LSI vs a separate table: how do you decide?**
**A:** Use a **GSI** for most extra access patterns (a different PK/SK, can be added later, own capacity, eventually consistent, may throttle the base writes if underprovisioned). Use an **LSI** only when you need the **same partition key with another sort order and strongly consistent reads**, but it must be created with the table and carries the **10 GB per PK collection** limit. A **separate table** (or a **Streams-driven materialized view**) suits a very different access pattern or different scaling/retention needs. Always reason from the access patterns and the write amplification cost.

**Q6. How do you implement idempotency and prevent lost updates?**
**A:** For idempotent creates use a **conditional put**: `PutItem` with `ConditionExpression: attribute_not_exists(PK)` keyed by the client's idempotency key/request ID (and store the response for replays, with TTL). For lost updates use **optimistic locking**: include a `version` attribute and `ConditionExpression: version = :expected`, increment on each update, and retry on `ConditionalCheckFailedException`. For multi-item invariants (transfer money, reserve inventory + create order) use **TransactWriteItems** with conditions. Use **atomic counters** (`ADD`/`SET x = x + :n`) for counters, but remember that retries can double-count (so use conditional/idempotent logic for exact counts).

**Q7. How do you build an event-driven flow from DynamoDB changes?**
**A:** Enable **Streams** (**Exports and streams → DynamoDB stream details → Turn on → NEW_AND_OLD_IMAGES**) and create a **Lambda trigger** (**Triggers → Create trigger**, or an event source mapping with batch size, **bisect batch on error**, maximum retry attempts, **on-failure destination (SQS)**, and filter criteria). The function writes to OpenSearch, publishes to **EventBridge/SNS**, updates aggregates or invalidates caches. Streams give **ordering per item**, **at-least-once** delivery and **24-hour retention**, so make the consumers idempotent and alarm on the iterator age. Use **EventBridge Pipes** for filtering/enrichment without code.

**Q8. How do you design a multi-region active-active setup with Global Tables?**
**A:** Create the table in the primary region, then **Global tables tab → Create replica** and choose the regions (streams are on automatically). Route users to the nearest region (Route 53 latency/Global Accelerator), and apps write to the local replica. Since the **conflict resolution is last-writer-wins**, avoid concurrent writes to the same item across regions (a **home region per user/tenant**, or idempotent commutative operations), and don't rely on cross-region strong consistency or transactions across regions. Monitor `ReplicationLatency`, handle regional failover at the app/DNS layer, and keep PITR and backups for logical corruption (replication copies deletes/bad data as well).

**Q9. When do you add DAX, and how does it differ from ElastiCache?**
**A:** Add **DAX** when you have **read-heavy, repeated reads of hot items with microsecond latency needs** and eventually consistent reads are acceptable: it's an API-compatible, **write-through** cache (no cache-aside code, automatic invalidation on writes through DAX), created in **DynamoDB → DAX → Create cluster** (node type, 3 nodes across AZs, subnet group, SG, IAM role). **ElastiCache** is a general-purpose cache (Redis/Memcached) for any data/computed results, with custom keys/TTL, data structures and cross-service use, but needs cache-aside code. Don't use DAX for write-heavy, strongly consistent, or scan-heavy workloads.

**Q10. How do you back up and restore a DynamoDB table, and handle an accidental bulk delete or bad deployment?**
**A:** Enable **PITR** (**table → Backups → Edit PITR → Turn on**) for per-second recovery within 35 days, plus **AWS Backup** (daily/cross-region/account copy with Vault Lock) for long retention. Restore (**Backups → Restore to point in time → choose the time and a new table name, optionally set indexes, encryption, capacity**) always creates a **new table**, so you then compare or copy back the lost items, or switch the app (table name via config/parameter). Protect with **deletion protection**, IAM/SCP limits on `DeleteTable`/`BatchWriteItem` patterns, and Global Tables is **not** a backup. Practise the restore and measure the time (restore time depends on table size).

**Q11. How would you migrate from a relational database (RDS) to DynamoDB?**
**A:** First analyze the **query patterns** (not the schema), decide whether DynamoDB fits (key-based access, huge scale, low latency) or whether Aurora is better (joins, ad-hoc queries, reporting). Design the single-table/multi-table model, then migrate with **AWS DMS** (full load + CDC, with transformation rules mapping tables to composite keys), or custom ETL (Glue) and **dual-write/shadow-read** to validate. Cut over gradually (feature flag, percentage traffic), keep the RDS in sync for rollback until stable, and keep analytics via **export to S3 + Athena** or a zero-ETL integration with OpenSearch/Redshift.

**Q12. How do you secure and monitor DynamoDB in a multi-tenant SaaS?**
**A:** Isolate tenants with **partition key prefixes** (`TENANT#id`) enforced by **IAM fine-grained access** (`dynamodb:LeadingKeys` condition with a tenant-scoped role via STS session tags/Cognito identity) or a **table per tenant/silo** for high-isolation tiers. Encrypt with a CMK, use a **gateway VPC endpoint** with an endpoint policy, least-privilege per-service roles, CloudTrail data events for audit. Monitor throttles, latency, `SystemErrors`, consumed capacity per tenant (Contributor Insights, per-tenant metrics through app EMF), and prevent **noisy neighbors** with per-tenant rate limits (API Gateway usage plans) and on-demand **max throughput limits** per table/index.
