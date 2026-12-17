# 16. Azure Cosmos DB and Azure Cache for Redis

## Main Service – Cosmos DB (globally distributed NoSQL) and Redis (in-memory cache)
**Azure Cosmos DB** is a fully managed, **globally distributed, multi-model database** with single-digit-millisecond latency at the 99th percentile, elastic scale by **partitioning**, **tunable consistency** and a financially backed SLA of up to **99.999%**. You model data around the partition key and pay for **Request Units (RU/s)** and storage. **Azure Cache for Redis** is a managed in-memory data store (open-source Redis) used for **caching, sessions, rate limiting, queues and pub/sub** to cut latency and database load. Typical product design: **Cosmos DB (or SQL) as the system of record, Redis in front for hot reads**. Note that Microsoft is positioning **Azure Managed Redis** as the successor to Azure Cache for Redis tiers, so check the current retirement dates and tier names.

---

## Entities and Sub-Entities – Cosmos DB

### 1. Account, Database, Container, Item
- **Account** (`<name>.documents.azure.com`): the unit of **global distribution, consistency, networking, backup policy and security**. **APIs**: **NoSQL (native, recommended)**, MongoDB (RU and vCore), Cassandra, Gremlin (graph), Table and PostgreSQL. The API is chosen at creation.
- **Database** → **Container** (a collection/table/graph; the unit of **scale, partitioning, throughput, indexing and TTL**) → **Items** (JSON documents). Item ID plus partition key value uniquely identifies an item.

### 2. Partitioning (the key design decision)
- The **partition key** (e.g., `/tenantId`) groups items into **logical partitions** (max **20 GB** each, and all items with the same key live together). The system maps logical partitions to **physical partitions** (up to 50 GB and 10,000 RU/s each) and splits them automatically.
- A good key has **high cardinality, even request/storage distribution, and appears in most queries** (so queries are single-partition). A bad key creates **hot partitions** and cross-partition fan-out. **Hierarchical partition keys** (up to 3 levels, e.g., `tenantId/userId`) avoid the 20 GB logical limit for large tenants.

### 3. Request Units and Throughput Modes
- **RU** is the normalized cost of an operation (a 1 KB point read ≈ 1 RU, a write ≈ 5+ RU, queries vary with indexing, result size and cross-partition fan-out). Exceeding the provisioned RU/s returns **HTTP 429** with `x-ms-retry-after-ms`.
- **Provisioned throughput (manual)**, **Autoscale** (scales between 10% and 100% of the max RU/s, billed on the highest RU/s used each hour), **Serverless** (pay per request, for dev/test and spiky small apps). Throughput can be set **per container (dedicated)** or **shared at the database level**. **Burst capacity** absorbs short spikes.

### 4. Consistency Levels
- Five levels from strongest to weakest: **Strong** (linearizable, not available with multi-region writes), **Bounded Staleness** (lag by K versions or T time), **Session** (default; read-your-writes within a session), **Consistent Prefix**, **Eventual**.
- Trade-off is **latency/availability/RU cost vs correctness**. Most apps use **Session**. The level is set at the account (and can be relaxed per request), and Strong/Bounded read costs are higher.

### 5. Global Distribution and Availability
- **Add regions with a click**: multi-region **reads** with a single write region (automatic or manual failover with priorities), or **multi-region writes** (multi-master, conflict resolution via **Last-Writer-Wins** or custom policy). **Availability Zones** per region give in-region HA.
- SLA up to **99.999%** (multi-region configurations). Client SDKs choose regions with **preferred regions** and fail over automatically. Under multi-write, design for conflicts (idempotent, CRDT-friendly data).

### 6. Indexing, TTL, Unique Keys and Server-Side Programming
- **Automatic indexing** of all paths by default (range indexes). Tune the **indexing policy** (include/exclude paths, **composite indexes** for ORDER BY and filters, spatial and vector indexes) to cut write RU cost. **TTL** (per container/item) expires data automatically. **Unique keys** are scoped per logical partition.
- **Stored procedures, triggers and UDFs** (JavaScript, transactional within a single logical partition), and **transactional batch** in SDKs for multi-item atomic writes in one partition.

### 7. Change Feed
- A persistent, ordered (per partition key) log of **inserts and updates** (latest-version mode, and all-versions-and-deletes mode in newer features). Used for **event-driven architectures, materialized views, search indexing, cache invalidation, replication and migrations**.
- Consumers: **Azure Functions Cosmos DB trigger**, the **Change Feed Processor** (SDK, lease container for checkpoints, scales out across workers), and Spark.

### 8. Backup, Restore and Analytics
- **Periodic backup** (default, snapshots every 4 hours with limited retention, restore through support) or **Continuous backup** (**PITR** with 7-day or 30-day windows, self-service restore to a **new account**, granular to second). Choose continuous for production.
- **Azure Synapse Link / Fabric mirroring** (analytical store): a column store for no-ETL analytics without consuming RUs. **Integrated cache** (dedicated gateway) provides cached point reads/queries at no RU cost. **Vector search** (DiskANN) supports AI apps.

### 9. Security and Networking
- **Data-plane RBAC with Entra ID** (built-in *Cosmos DB Built-in Data Reader/Contributor*) and **managed identities**. **Disable key-based (local) authentication** (`disableLocalAuth=true`). Control-plane RBAC is separate.
- **Private Endpoint** (per API/sub-resource), **firewall IP rules/VNet service endpoints**, **CMK encryption**, **Always Encrypted** (client-side), **Defender for Cosmos DB**, and Azure Policy to enforce these.

### 10. Monitoring and SDK Practices
- **Metrics**: Normalized RU Consumption (per partition, shows hot partitions), Total Requests by status (429s), **Server-side latency**, Provisioned throughput, Data and index usage. **Diagnostic logs**: `DataPlaneRequests`, `QueryRuntimeStatistics`, `PartitionKeyRUConsumption`, plus **Insights** workbooks.
- SDK best practice: **one `CosmosClient` singleton**, **Direct mode**, set **preferred regions**, handle 429 with built-in retry, use point reads (`ReadItem`) over queries, paginate with continuation tokens, and log the **RU charge** (`x-ms-request-charge`).

---

## Entities and Sub-Entities – Azure Cache for Redis

### 11. Cache Instance, Tiers and Sizing
- **Tiers**: **Basic** (single node, no SLA, dev/test), **Standard** (primary + replica, 99.9% SLA), **Premium** (clustering/sharding, persistence, VNet/private link, passive geo-replication, zone redundancy, more throughput) and **Enterprise/Enterprise Flash** (Redis Enterprise: modules like RediSearch, RedisJSON, RedisBloom, TimeSeries; **active geo-replication**; 99.999%). **Azure Managed Redis** is the newer successor offering.
- Size by **memory (working set + overhead, keep 20–30% headroom)**, throughput and connections. **Clustering** shards the keyspace across nodes for scale out.

### 12. Data Features and Configuration
- Data structures: **strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLog, pub/sub**. **Eviction policy** (`volatile-lru`, `allkeys-lru`, `noeviction`, and so on) decides what happens at `maxmemory`, and `maxmemory-reserved` leaves room for fragmentation and replication buffers.
- **Persistence** (RDB snapshots or AOF) on Premium+ to restore after failure. **Import/Export** of RDB files via Storage. **Patching schedule** (maintenance window) and **zone redundancy** for resilience.

### 13. Access, Security and Connectivity
- **TLS only** (port **6380**, keep the non-TLS port disabled). **Microsoft Entra authentication** (recommended) in place of access keys. **Private Endpoint** (or VNet injection in older Premium), and a firewall (Premium).
- **Client connection pattern**: a **single shared multiplexed connection** (e.g., StackExchange.Redis `ConnectionMultiplexer`, `abortConnect=false`), retry with backoff, sensible timeouts, and automatic reconnect for failovers and patching events.

### 14. Common Usage Patterns
- **Cache-aside** (read through the app: check cache, then DB, then populate with **TTL**), **write-through/write-behind**, **session store**, **distributed rate limiting** (counters with expiry), **leaderboards** (sorted sets), **pub/sub and streams** for light messaging, and **distributed locks** (use carefully, with fencing tokens).
- **Cache invalidation** (TTL + explicit delete or change-feed-driven), **stampede protection** (single-flight locks, jittered TTLs, request coalescing), and **negative caching** for misses.

### 15. Monitoring
- Metrics: **Server Load, CPU, Used Memory (and %), Evicted Keys, Cache Hits/Misses, Connected Clients, Operations per second, Network bandwidth, Cache latency, Errors**. Alert on **server load > 80%, memory > 85–90%, evictions > 0 unexpectedly, hit ratio drops, and failover events**.

---

## Interview Questions – Product-Company Mindset

**Q1. When do you choose Cosmos DB, Azure SQL, or Redis?**
**A:** **Cosmos DB** for massive scale, low-latency, **globally distributed** access with flexible schema (user profiles, catalogs, IoT, multi-tenant SaaS) where access patterns are known (key-based and single-partition queries). **Azure SQL** for relational integrity, complex joins/transactions and reporting. **Redis** is **not a primary store**, it is a cache/ephemeral store in front of either to cut latency and load. A good product answer: **model around access patterns first**, accept denormalization and eventual cross-document consistency in Cosmos, and keep relational needs in SQL (polyglot persistence, joined via events/change feed).

**Q2. How do you create a Cosmos DB account and container from the Portal? Step by step.**
**A:** Search **"Azure Cosmos DB" → + Create → Azure Cosmos DB for NoSQL → Create**. **Basics**: Subscription, RG, **Account name**, **Availability Zones: Enable**, Location, **Capacity mode: Provisioned throughput** (or Serverless). **Global distribution**: enable **Geo-redundancy** (and Multi-region writes only if designed for it). **Networking**: **Private endpoint → + Add**. **Backup policy: Continuous (30 days)**. **Encryption**: CMK if required → **Review + create**. Then **Data Explorer → New Container**: **Database id** (create new), **Container id**, **Partition key** `/tenantId`, **Container throughput: Autoscale**, **Max RU/s 4000** → **OK**. Afterwards set RBAC and disable keys.

**Q3. How do you choose a partition key, and what happens when you choose badly?**
**A:** Pick a property that is **in most queries' filters, has high cardinality and spreads reads/writes and storage evenly** (e.g., `tenantId` plus `userId` as a hierarchical key, or `deviceId`). A bad key (`country`, `status`, a timestamp, a low-cardinality field) causes **hot partitions** (429s even though total RU/s is available), **cross-partition queries** (high RU cost, latency) and the **20 GB logical partition limit** being reached. Diagnose with **Normalized RU Consumption per partition** and the `PartitionKeyRUConsumption` logs. The key **cannot be changed in place** (you migrate to a new container, often with the change feed or container copy), so validate the design with realistic load before launch.

**Q4. Provisioned vs autoscale vs serverless: how do you control RU cost and handle 429s?**
**A:** **Autoscale** for variable production traffic (it scales 10–100% of max, and costs about 1.5× per RU/s but avoids over-provisioning), **manual provisioned** for steady, predictable load (cheapest per RU, can use reservations), **serverless** for dev/test and low, spiky traffic. Reduce RU cost by **point reads**, single-partition queries, **tuning the indexing policy** (exclude unused paths), smaller documents, projections, and caching hot reads (**integrated cache or Redis**). For 429s: rely on SDK retries, add **backoff**, increase max RU/s or fix the hot partition, and alert when **Normalized RU consumption stays near 100%**. Throughput changes in the Portal under **Data Explorer → container → Scale & Settings**.

**Q5. Explain the consistency levels and how you choose one.**
**A:** **Strong**: always the latest write (higher latency, limited with multi-region writes), for financial-like invariants. **Bounded staleness**: reads lag by at most K versions/T seconds, giving a predictable lag with ordering guarantees. **Session** (default): a client sees its own writes and monotonic reads, the best trade-off for most apps. **Consistent prefix**: reads never see out-of-order writes. **Eventual**: fastest and cheapest, for non-critical counters/feeds. Set the account default in **Settings → Default consistency**, and relax per request if needed. Weaker levels mean lower latency and RU cost and higher availability during regional failures, and in multi-region writes the options are limited (no Strong).

**Q6. Design a multi-region Cosmos DB deployment. Step by step.**
**A:** Open the account → **Settings → Replicate data globally → + Add region** (choose regions near users, ideally with Availability Zones). Decide **single-write + multi-read** (simplest, automatic failover) or **multi-region writes** (lowest write latency everywhere, needs conflict-resolution design). Enable **Service-managed (automatic) failover** and set **failover priorities** by dragging regions → **Save**. In the SDK set **preferred regions** (nearest first). Test with **Manual failover** in the Portal and chaos drills. Combine with **Front Door** for app-tier routing, ensure the **RU/s budget is provisioned per region** (billed per region), and monitor replication latency.

**Q7. How do you secure Cosmos DB so no keys exist? Step by step.**
**A:** Enable the **managed identity** on the app, then assign a **data-plane role** (control-plane RBAC does not grant data access): `az cosmosdb sql role assignment create --account-name <acct> --resource-group <rg> --scope "/" --principal-id <identity-objectId> --role-definition-id 00000000-0000-0000-0000-000000000002` (Built-in Data Contributor, use `...0001` for Reader). In code use `DefaultAzureCredential` with the `CosmosClient`. Then **disable key-based authentication** by setting `properties.disableLocalAuth=true` (for example `az resource update --ids <cosmos-account-resource-id> --set properties.disableLocalAuth=true`, or in Bicep/Terraform, and enforce it with Azure Policy). Add a **Private Endpoint** (Networking → Private access) with public access disabled, CMK if required, and Defender for Cosmos DB.

**Q8. What is the change feed and how do you use it in a production design?**
**A:** It is an **ordered log of changes per partition key** that you can consume reliably with checkpoints. Use cases: **event-driven microservices** (publish domain events to Service Bus/Event Hubs), **materialized views and denormalized read models**, **search index/cache updates** (invalidate Redis), data pipelines to the lake, and **zero-downtime container migrations**. The easiest consumer is an **Azure Functions Cosmos DB trigger** (with a lease container), and for custom services the **Change Feed Processor**. Make consumers **idempotent** (at-least-once), watch the **lag/estimator**, and remember that deletes need soft-delete markers (or all-versions-and-deletes mode).

**Q9. How do you back up and restore Cosmos DB? Step by step.**
**A:** For production choose **Continuous backup** (7 or 30 days PITR) when creating the account (or migrate from periodic through **Settings → Backup & Restore → Change**). To restore: **Account → Settings → Point In Time Restore → Restore**, select the **Restore point (date/time in UTC)**, **Location**, the **database/containers to restore**, and a **new account name** → **Submit**. The data lands in a **new account**, which you validate and then switch the app to (or copy the needed data back). Plan for the restore time, the RU/storage cost of the new account, and keep **IaC for accounts** so the restored account's networking/RBAC can be recreated quickly.

**Q10. Explain cache-aside with Redis in front of a database, including invalidation and stampedes.**
**A:** On a read: **check Redis**, on a miss read the DB, **write to Redis with a TTL** (with random jitter) and return. On a write: update the DB and **delete (or update) the cache key**, or use change-feed/CDC events to invalidate. To prevent a **cache stampede** on hot keys, use a **single-flight lock** per key, request coalescing, stale-while-revalidate, and staggered TTLs. Cache **negative results** briefly, cap value sizes, namespace keys (`app:v2:user:42`), and treat Redis as **loss-tolerant** (the app must work, slower, if the cache is empty or down), with metrics for hit ratio and evictions.

**Q11. How do you create Azure Cache for Redis from the Portal and choose the tier? Step by step.**
**A:** Search **"Azure Cache for Redis" → + Create** (or **Azure Managed Redis**). **Basics**: Subscription, RG, **DNS name**, Region, **Cache SKU: Premium** (or Standard for simple HA, Enterprise/Managed Redis for modules and active geo-replication), **Cache size** (e.g., P1 6 GB), and **zone redundancy**. **Networking**: **Private Endpoint**. **Advanced**: **Microsoft Entra Authentication: Enable**, **Access keys authentication: Disable**, non-TLS port off, enable **Clustering** (shard count) and **Data persistence** (RDB/AOF) if you need it. **Review + create**. After creation configure **Administration → Schedule updates** (patch window) and **geo-replication** if required. Choose Standard for HA at low cost, Premium for clustering/persistence/VNet and Enterprise/Managed Redis for modules and 99.999%.

**Q12. Redis is timing out or evicting keys under load. How do you troubleshoot?**
**A:** Check **Server Load, CPU, memory %, Evicted Keys, Connected Clients and Operations/sec**. **High server load** often comes from slow commands (`KEYS *`, large `SMEMBERS`/`HGETALL`, big Lua scripts), huge keys/values (> 100 KB), or too few shards (scale up or **add shards**). **Memory pressure** (used memory near max, evictions) needs a bigger size, shorter TTLs, smaller values, or a better `maxmemory-policy`. On the client: a **single shared multiplexer**, thread-pool starvation (increase minimum threads), proper timeouts/retries, and reconnect logic for **patch or failover** events. Use `SLOWLOG`, `INFO`, the **Diagnose and solve problems** blade, and load-test with `redis-benchmark`.
