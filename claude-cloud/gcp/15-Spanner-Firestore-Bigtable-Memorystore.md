# 15. Cloud Spanner, Firestore, Bigtable and Memorystore

> Interviewers mainly test **"which database for which use case"** plus the core internals of each. These notes cover each one technically, then compare them.

---

## A. Cloud Spanner

### Main Service – Cloud Spanner
Spanner is Google's **globally distributed, horizontally scalable relational database**. It offers **strong external consistency (serializable ACID transactions)** across regions, which it achieves with **TrueTime** (GPS + atomic clocks bounding clock uncertainty). Data is automatically **sharded into splits** and **synchronously replicated with Paxos**. It supports **GoogleSQL and PostgreSQL dialects**, and gives **99.999% availability** in multi-region configs. Use it when you need **relational + unlimited scale + global consistency** (payments, inventory, gaming, ledgers).

### Entities and Sub-Entities
- **Instance**: an allocation of compute capacity in an **instance configuration**, measured in **nodes or processing units (1 node = 1000 PU)**. Storage is billed separately. **Editions**: Standard, Enterprise, Enterprise Plus.
- **Instance Configuration**: **Regional** (3 read-write replicas across zones, 99.99%) or **Multi-region** (e.g., `nam-eur-asia1`, read-write replicas in 2 regions + a **witness** region, 99.999%). **Dual-region** configs are also available for in-country residency.
- **Replica types**: **Read-write** (votes and serves writes, can be leader), **Read-only** (serves stale/strong reads and doesn't vote, adds read capacity far from the leader), **Witness** (votes for quorum and stores no full data).
- **Database**: holds tables, indexes and schema. Supports **PITR (up to 7 days of version retention)**, backups and CMEK. Databases share instance compute.
- **Splits**: contiguous **key ranges** that Spanner **automatically splits/merges and moves** across servers by load and size. This is the unit of horizontal scaling.
- **Primary key design**: **avoid monotonically increasing keys** (timestamps/sequences), which **create hotspots** on one split. Use **UUIDv4, bit-reversed sequences, or hashed prefixes**.
- **Interleaved tables**: **parent-child co-location** (`INTERLEAVE IN PARENT`), which stores child rows physically with the parent row for fast joins (e.g., Customers → Orders).
- **Secondary indexes**: global indexes with `STORING` columns (covering indexes). **Interleaved indexes** for parent-scoped lookups.
- **Transactions**: **Read-write** (locking, ACID, commit timestamps), **Read-only** (lock-free snapshot reads at a timestamp), **Partitioned DML** (bulk updates/deletes at scale). **Stale reads** (e.g., 15s bounded staleness) give low-latency reads from the nearest replica.
- **Change Streams**: CDC of data changes to **Dataflow/Pub/Sub/BigQuery** for event-driven architectures.
- **Autoscaling**: **managed autoscaler** (min/max nodes or PU by **CPU utilization target ~65% for high-priority work** and storage). Keep CPU under the recommended thresholds for latency SLOs.
- **Key Visualizer**: a heatmap of key-range access patterns to **find hotspots**.

---

## B. Firestore

### Main Service – Firestore
Firestore is a **serverless, NoSQL document database** with **automatic scaling, strong consistency, ACID transactions**, **real-time listeners** and **offline sync** for mobile/web SDKs. It is built on Spanner-class infrastructure and offers **99.999% SLA (multi-region)**. Billing is **per document read/write/delete plus storage**, with no capacity provisioning. Best for **user profiles, app state, catalogs, chat and mobile/web backends**. **Native mode** is the default; **Datastore mode** is for server-side legacy Datastore apps.

### Entities and Sub-Entities
- **Database**: Firestore now supports **multiple named databases per project** (plus `(default)`), each in **Native or Datastore mode** and a **regional or multi-region location** (location is permanent).
- **Collection**: a container of documents (schemaless). **Subcollections** are nested under documents for hierarchical data (`users/{uid}/orders/{orderId}`).
- **Document**: a JSON-like record (fields: strings, numbers, maps, arrays, geopoints, references, timestamps), **max 1 MiB**, identified by a path. Writes to a single document are limited to about **1 sustained write per second**.
- **Indexes**: **single-field indexes are created automatically** for every field. **Composite indexes** must be defined for multi-field queries (the error message gives a creation link). **Index exemptions** reduce cost and write latency for large or unqueried fields.
- **Queries**: always **index-backed**, so performance scales with the result set size, not the dataset size. Support filters, `OR`, `IN`, range on multiple fields, aggregation (`count`, `sum`, `avg`) and **vector search (KNN)** for AI apps.
- **Transactions and batched writes**: ACID, serializable across documents (up to 500 operations per batch). The server SDK uses pessimistic locking; mobile SDKs use optimistic concurrency with retries.
- **Real-time listeners**: clients subscribe to documents/queries and get **push updates**. **Offline persistence** caches data on the device and syncs on reconnect.
- **Security Rules**: declarative access rules for **client SDK access** (mobile/web direct access with Firebase Auth). **Server-side access uses IAM** (rules don't apply to server client libraries).
- **TTL policies** (auto-delete expired docs), **PITR (7 days)**, **scheduled backups**, **managed export/import** to GCS/BigQuery, and **delete protection**.
- **Hotspotting / "500/50/5 rule"**: ramp new collections from **500 ops/s, +50% every 5 min**. **Avoid monotonically increasing document IDs** and indexed timestamp fields on high-write collections.

---

## C. Cloud Bigtable

### Main Service – Cloud Bigtable
Bigtable is a **fully managed, wide-column NoSQL database** for **massive throughput (millions of ops/s) with single-digit millisecond latency** on **petabytes** of data. It is HBase API compatible and powers Google Search, Maps and Analytics. Data is stored **sorted by a single row key**, and storage on **Colossus** is separated from compute nodes, so **nodes can scale in seconds without data movement**. Best for **time-series, IoT, ad tech, fraud signals, personalization/feature stores and financial tick data**. It is not for relational joins or multi-row transactions.

### Entities and Sub-Entities
- **Instance**: a container of clusters. You pay for **nodes + storage (SSD or HDD) + network** (inter-cluster replication).
- **Cluster**: a set of nodes in **one zone**. **Multiple clusters (up to 8 regions)** give **replication**: eventually consistent and multi-primary. Each node gives roughly **10K ops/s** (workload dependent).
- **Nodes and autoscaling**: compute that serves tablets. **Autoscaling** on CPU target (e.g., 60%) and storage utilization. Scales up or down quickly because data lives in Colossus.
- **Table**: a sparse, sorted map. **Row key** is the **only index**, rows are sorted lexicographically, and **scans by key prefix/range** are very efficient.
- **Row key design (MOST IMPORTANT)**: avoid **hotspots** from sequential keys (timestamps first, sequential IDs). Use **field promotion, salting/hashing, reversed domain names, and reverse timestamps** (`deviceId#reverse_ts`). Design keys around your **read patterns**.
- **Column families**: groups of columns stored together, with **garbage collection policies** (max versions, max age). **Columns (qualifiers)** are dynamic and sparse, and empty cells take no space.
- **Cells and timestamps**: each cell can hold **multiple timestamped versions**. GC policies decide how many are kept (data retention).
- **Tablets**: contiguous row ranges assigned to nodes and **automatically rebalanced** by load.
- **App Profiles**: routing policy per application. **Single-cluster routing** (strong read-your-writes, single-row transactions) vs **Multi-cluster routing** (automatic failover to the nearest available cluster, high availability, eventual consistency). Use **separate app profiles for batch vs serving** with priority (request priorities isolate batch from latency-sensitive traffic).
- **Data Boost**: serverless compute for **analytics/batch reads** that doesn't touch the serving nodes, isolating OLAP from OLTP.
- **Backups, change streams, Key Visualizer** (hotspot heatmap), and **materialized views/SQL support** for newer query patterns.

---

## D. Memorystore

### Main Service – Memorystore
Memorystore is a **fully managed in-memory data store** for **Redis, Valkey and Memcached**. It gives **sub-millisecond latency** for **caching, session stores, leaderboards, rate limiting, pub/sub and queues**. Google handles **provisioning, replication, failover, patching and monitoring**. Instances are reached over **private IP only** (PSA or PSC). **Memorystore for Redis Cluster / Valkey** gives horizontally scalable, **zero-downtime scaling with 99.99% SLA**.

### Entities and Sub-Entities
- **Memorystore for Redis (instance)**: **Basic tier** (single node, no replication; dev/cache only, data lost on failure) vs **Standard tier** (primary + **replica in another zone**, **automatic failover**, 99.9% SLA). **Read replicas** (up to 5) scale reads through a read endpoint.
- **Memorystore for Redis Cluster / Valkey**: **sharded cluster mode** (data partitioned across **shards**, each with replicas) for **TBs of memory and millions of ops/s**. Scale shards **in/out online**, connect through **PSC endpoints**, 99.99% SLA with replicas. **Valkey** is the open-source Redis fork (BSD license) and the forward-looking choice.
- **Memorystore for Memcached**: a multi-node, **simple key-value cache** (no persistence or replication) with **auto-discovery**. Good for straightforward, horizontally scaled caching.
- **Persistence**: **RDB snapshots** (point-in-time) or **AOF** (append-only file, more durable). Without persistence, data is lost on full failure. **Treat caches as rebuildable.**
- **Eviction policies (`maxmemory-policy`)**: `volatile-lru` (default, evicts keys that have a TTL), `allkeys-lru`, `allkeys-lfu`, `noeviction` (writes fail when full). Choose based on the cache vs store use case.
- **Security**: **AUTH** (password string) or **IAM authentication** (Cluster), **in-transit encryption (TLS)**, CMEK, private connectivity only.
- **Maintenance window** (with Standard tier failover during updates). The client must handle reconnection and retry.
- **Key metrics**: **memory usage ratio** (alert above 80%), **evicted keys**, **cache hit ratio**, connected clients, CPU (Redis is single-threaded per shard), replication lag.

---

## E. Which Database When – Quick Decision Table

| Need | Choose |
|---|---|
| Relational, regional, standard OLTP (≤ ~64 TB), MySQL/Postgres/SQL Server compatibility | **Cloud SQL** (or **AlloyDB** for high-performance Postgres + analytics) |
| Relational + horizontal scale + global strong consistency + 99.999% | **Spanner** |
| Serverless document DB, mobile/web real-time sync, flexible schema | **Firestore** |
| Massive throughput, time-series/IoT/ad tech, single-key lookups and range scans, PB scale | **Bigtable** |
| Sub-ms caching, sessions, leaderboards, rate limiting | **Memorystore (Redis/Valkey)** |
| Analytics/data warehouse (OLAP) | **BigQuery** (next service) |

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Spanner instance and database from the Console? Step by step.**
**A:** ☰ **Spanner** → **CREATE A PROVISIONED INSTANCE** → choose the **Edition** → enter the **Instance name/ID** → **Choose a configuration**: **Regional** (`asia-south1`) or **Multi-region** → **Allocate compute capacity**: **Processing units** (e.g., 1000) or **Autoscaling** (min/max, CPU target 65%) → **CREATE**. Then instance → **+ CREATE DATABASE** → name, **dialect (GoogleSQL/PostgreSQL)** → define the schema (DDL) with **non-sequential primary keys** → **CREATE**. Set **version retention (PITR)** and a **backup schedule**.

**Q2. When would you choose Spanner over Cloud SQL? Justify it the way a product company would.**
**A:** Choose **Spanner** when you need **horizontal write scaling beyond a single machine**, **multi-region active-active with strong consistency**, **99.999% availability**, and **no maintenance downtime**, e.g. global payments ledgers, inventory, gaming state, or a multi-tenant SaaS core that is growing quickly. Choose **Cloud SQL** for **regional workloads that fit in one primary**, need full engine compatibility (extensions, stored procs) and have a lower cost floor. The cost/complexity trade-off: Spanner has a higher minimum cost and needs **schema/key design discipline**. Start with Spanner if you can predict hypergrowth, because migrating later is expensive.

**Q3. Spanner latency spikes and one node is hot. What's wrong and how do you fix it?**
**A:** It is most likely a **hotspot** caused by a **monotonically increasing primary key** (timestamp/sequence), so all inserts land on the **last split**. Confirm with **Key Visualizer** (bright horizontal bands). Fix: change the key to **UUIDv4 / bit-reversed sequence** or **hash-prefix** the key. Use **interleaving** for parent-child locality. Avoid large read-write transactions holding locks, and use **stale reads** for read-heavy paths. Also check **CPU > 65%** (scale with the autoscaler) and long-running queries in **Query Insights / lock statistics**.

**Q4. How do you create a Firestore database and design it for a high-write app?**
**A:** ☰ **Firestore** → **CREATE DATABASE** → **Database ID** (`(default)` or named) → **Native mode** → **Location: Region or Multi-region** (permanent) → **Security rules: Production (locked)** → **CREATE DATABASE**. Design: **avoid sequential doc IDs** (use auto-IDs), avoid indexing **monotonic timestamp fields** on high-write collections (or use **index exemptions**), **shard counters** (distributed counters) because each document has a limit of about 1 write per second, and follow the **500/50/5 ramp-up rule**. Define composite indexes in **`firestore.indexes.json`** through CI.

**Q5. How do you design a Bigtable row key for an IoT time-series workload?**
**A:** The read pattern is "get the latest readings for device X" and "range scan device X between t1–t2". Key = **`deviceId#reverseTimestamp`** (`Long.MAX - ts`), so the **latest data comes first** and writes **spread across devices** (no timestamp-first hotspot). For a small number of very hot devices, add a **salt/bucket prefix**. Keep related data in **one column family** with a **GC policy** (e.g., max age 90 days). Use **multi-cluster routing** for HA serving and a **separate app profile/Data Boost** for batch analytics.

**Q6. How do you create a Bigtable instance with replication from the Console?**
**A:** ☰ **Bigtable** → **+ CREATE INSTANCE** → **Instance name/ID** → **Storage type: SSD** (latency-sensitive) or HDD (large cold data, **permanent choice**) → **Configure your first cluster**: Cluster ID, **Region/Zone**, **Node scaling mode: Autoscaling** (min/max, CPU target) → **+ ADD CLUSTER** in another region for replication → **CREATE**. Then **App profiles → CREATE APP PROFILE** → **Multi-cluster routing** (HA serving) or **Single-cluster** (batch/transactions) → create the table and **column families with GC policies**.

**Q7. How do you create a Memorystore Redis instance and connect GKE to it?**
**A:** ☰ **Memorystore → Redis** (or **Redis Cluster/Valkey**) → **+ CREATE INSTANCE** → Instance ID, **Tier: Standard** (HA with replica) → **Capacity (GB)** → **Region/Zone** → **Set up connection**: **Authorized VPC network** (same VPC/Shared VPC as GKE), **Connection mode: Private service access** → enable **AUTH** and **In-transit encryption** → **Read replicas** if read-heavy → **Maintenance window** → **CREATE INSTANCE**. Pods connect to the **primary/read endpoint IP:6379** with the AUTH string from **Secret Manager** and TLS. Clients must handle **failover reconnects**.

**Q8. Cache hit ratio dropped and the database is overloaded. How do you troubleshoot?**
**A:** Check the Memorystore metrics: **memory usage near max → evictions** (`evicted_keys` rising) → **scale capacity**/cluster shards or fix **TTLs and key bloat**. Check for **cache stampede/thundering herd** after a mass TTL expiry or a restart/failover (cold cache): add **TTL jitter**, **request coalescing/locking**, and stale-while-revalidate. Check **key naming changes** from a recent deploy (cache keys versioned by mistake). Check the **eviction policy** (`noeviction` causes write errors). Add **alerts on hit ratio and memory > 80%**, and **protect the DB** with rate limits/circuit breakers.

**Q9. How do you guarantee "exactly once" stock deduction for a flash sale across regions?**
**A:** Use **Spanner read-write transactions** (serializable, externally consistent) on the inventory row: read stock → check > 0 → decrement → insert an order with an **idempotency key** (unique index) in **one transaction**. Spanner **retries aborted transactions** automatically. For extreme hot SKUs, **shard the inventory** into N sub-rows to spread lock contention. Use **Redis** only as a **fast pre-check/rate limiter**, never as the source of truth. Use **change streams** to publish order events downstream.

**Q10. Compare consistency models: Spanner vs Firestore vs Bigtable replication vs Redis replicas.**
**A:** **Spanner**: **external consistency** (strongest; globally ordered transactions using TrueTime), and stale reads are optional. **Firestore**: **strongly consistent** reads and queries with ACID transactions. **Bigtable**: **strong within a single cluster** with single-cluster routing. **Replication across clusters is eventually consistent** (multi-cluster routing gives HA with possible stale reads). **Memorystore replicas**: **asynchronous**, so reads from replicas can be stale and **failover can lose recent writes**. That's why Redis holds rebuildable cache data or is paired with persistence.
