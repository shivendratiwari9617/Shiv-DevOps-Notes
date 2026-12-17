# 19. Amazon ElastiCache

## Main Service – Amazon ElastiCache
ElastiCache is a **fully managed in-memory data store and cache** service supporting **Valkey, Redis OSS and Memcached**, giving **sub-millisecond latency** and very high throughput by keeping data in RAM. It runs **inside your VPC** (no public endpoints), as either **serverless** (auto-scaling) or **node-based clusters** (you choose node types, shards and replicas), with **Multi-AZ failover, encryption, backups and monitoring** managed by AWS. It is used to **offload databases, speed up APIs, store sessions, rate limit, queue and rank (leaderboards)**, and it is not a primary durable database (use **MemoryDB** for that).

---

## Entities and Sub-Entities

### 1. Engines: Valkey, Redis OSS and Memcached
- **Valkey** (open-source, Linux Foundation fork of Redis, API-compatible, **lower price than Redis OSS on ElastiCache**, the recommended default for new caches) and **Redis OSS** (older versions) support rich data structures, replication, persistence snapshots, Pub/Sub, Lua, and transactions.
- **Memcached**: simple, **multi-threaded** key-value cache, no replication/persistence/rich structures, horizontal scale by adding nodes (client-side sharding with auto discovery). Choose it for simple, very high-throughput object caching that can be lost.

### 2. ElastiCache Serverless vs Node-Based Clusters
- **Serverless**: you create a cache with just a name (and optional limits), and it **scales compute and memory automatically**, with a **single endpoint**, Multi-AZ, billed by **data stored (GB-hours) + ECPUs**. Best for spiky/unknown workloads and low operational effort.
- **Node-based ("Design your own")**: you pick **node type** (`cache.r7g` memory-optimized, `m7g`, `t4g` burstable for dev), **shards, replicas, AZ placement**, parameter groups and maintenance windows, with more control and often lower cost for **steady, predictable** heavy workloads (**Reserved Nodes** available). Optional **data tiering** (`r6gd` nodes move cold values to NVMe SSD).

### 3. Replication Group, Shards and Replicas (Valkey/Redis)
- A **replication group** has **one primary and up to 5 read replicas** per shard, replicating **asynchronously**, in different AZs. **Multi-AZ with automatic failover** promotes a replica if the primary fails (typically tens of seconds), and the primary endpoint DNS is updated.
- **Cluster mode disabled**: one shard (all data on one primary, vertical scale only, **primary endpoint + reader endpoint**). **Cluster mode enabled**: data split across **up to 500 shards** using **16,384 hash slots** (key hash → slot), with a **configuration endpoint**, **online resharding** and horizontal scale of both reads and writes (multi-key operations must stay within one slot using `{hashtags}`).

### 4. Endpoints and Client Behaviour
- **Primary endpoint** (always the writer), **reader endpoint** (load balances across replicas), **configuration/cluster endpoint** (cluster mode enabled, clients discover shards with `CLUSTER SLOTS`), **node endpoints** (specific nodes), and the **serverless endpoint** (single DNS name).
- Use **cluster-aware clients** (redis-py-cluster, Lettuce, ioredis, `valkey-glide`) with **connection pooling, timeouts, retries with backoff/jitter and TLS**. Beware of **DNS caching** (JVM) so clients reconnect after failover, and the **thundering reconnects** after a failover.

### 5. Data Structures and Use Cases
- **Strings** (cache objects, counters), **Hashes** (objects/sessions), **Lists** (queues), **Sets** (unique members, tags), **Sorted sets** (leaderboards, rate-limit windows, scheduling), **Streams** (event log, consumer groups), **Bitmaps/HyperLogLog** (analytics, unique counts), **Geospatial** (nearby search), **Pub/Sub** and **Lua scripts** (atomic operations).
- Common solutions: **session store**, **API/DB result cache**, **rate limiting** (`INCR` + `EXPIRE` or token bucket in Lua), **leaderboards**, **distributed locks** (`SET key val NX PX ttl`, with caveats), **real-time counters**, **feature flags/config cache**, and **job queues**.

### 6. Caching Patterns and Consistency
- **Cache-aside (lazy loading)**: app checks the cache, on a miss reads the DB and populates the cache (most common, tolerant of cache failure, risks stale data). **Write-through**: write to the cache and DB together (fresh, but extra write latency and cache churn). **Write-behind**: write to the cache and flush to the DB asynchronously (fast, risk of data loss).
- Always set a **TTL with jitter** (randomization avoids synchronized expiry), define **invalidation** (delete on update, event-driven through Streams/EventBridge) and decide the **staleness tolerance** per data type. Cache **negative results** briefly (to avoid repeated DB misses for non-existent keys).

### 7. Cache Stampede (Thundering Herd) and Hot Keys
- When a popular key expires, many requests hit the DB simultaneously. Mitigations: **request coalescing/single-flight** (a lock `SET NX` so one caller rebuilds), **probabilistic early refresh/stale-while-revalidate**, **TTL jitter**, **pre-warming**, and **never-expire + background refresh** for critical keys.
- **Hot keys/big keys** overload a single shard/CPU. Mitigate with **key splitting** (`key:{0..N}` replicas), **local in-process caching** for ultra-hot reads, and by avoiding huge values/collections (find them with `--bigkeys`/`MEMORY USAGE`, and avoid `KEYS *`, using `SCAN` instead).

### 8. Eviction, Memory and Persistence
- **maxmemory-policy** (parameter group): `volatile-lru` (default), `allkeys-lru`, `allkeys-lfu`, `volatile-ttl`, `allkeys-random`, `noeviction` (writes fail when full, which suits stores like queues/locks where eviction is unacceptable). Monitor **`Evictions`** and **`DatabaseMemoryUsagePercentage`**, and reserve memory (`reserved-memory-percent`) for replication/snapshots (fork overhead).
- **Persistence**: ElastiCache supports **RDB snapshots (backups)** to S3 (a daily automatic snapshot with retention up to 35 days, plus manual) but is **not designed as a durable database**, and a restore creates a **new cluster**. For a durable, Redis-compatible primary database use **Amazon MemoryDB** (Multi-AZ transaction log, no data loss).

### 9. Global Datastore, Scaling and Maintenance
- **Global Datastore**: cross-region **replication (typically < 1 s)** with one primary region and up to **2 secondary read-only regions** for **DR and local reads**, with a manual promotion of a secondary to primary.
- **Scaling**: vertical (change node type), horizontal (add/remove **shards** and **replicas**, with online resharding in cluster mode), and **auto scaling** (Application Auto Scaling target tracking on CPU/data usage for shards/replicas). **Maintenance**: engine upgrades and OS patching in the maintenance window (failover-based, minimal downtime with Multi-AZ).

### 10. Networking and Security
- Deployed into a **subnet group** (private subnets in multiple AZs) with **security groups** (allow 6379/11211 only from app SGs). **No public access**, reach it from the VPC, VPN/DX or peering. **Encryption in transit (TLS)** and **at rest (KMS)** should be enabled at creation.
- Authentication: **AUTH token** (password), **RBAC (users + user groups with ACL permissions)**, and **IAM authentication** (token-based, for Valkey/Redis) so there are no static passwords. Disable dangerous commands via ACLs (`FLUSHALL`, `KEYS`, `CONFIG`), and use **Secrets Manager** for credentials.

### 11. Monitoring and Alarms
- **CloudWatch metrics**: `CPUUtilization`, **`EngineCPUUtilization`** (Redis main thread, the better saturation signal), `DatabaseMemoryUsagePercentage`, `Evictions`, `CacheHitRate` (`CacheHits/(CacheHits+CacheMisses)`), `CurrConnections`/`NewConnections`, `ReplicationLag`, `SwapUsage`, `NetworkBandwidthIn/OutAllowanceExceeded`, `CommandLatency` metrics per command type, and `ReplicationBytes`.
- Enable the **slow log** and **engine log** delivery to CloudWatch Logs/Firehose, **ElastiCache events** (SNS: failover, node replacement), and alarms on memory, evictions, CPU, replication lag and hit rate (an SLI for cache effectiveness).

### 12. Related Services (for comparison)
- **DAX** (DynamoDB-only write-through cache), **MemoryDB** (durable Redis-compatible primary database with Multi-AZ transactional log, microsecond reads, single-digit ms writes), **CloudFront** (edge HTTP cache), **API Gateway caching** (response cache), and **local in-process caches** (Caffeine) combined with ElastiCache as the second level.
- Choose ElastiCache when the **source of truth is elsewhere** and you can rebuild the cache, MemoryDB when Redis **is** the database.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Multi-AZ Valkey/Redis cluster from the console? Step by step.**
**A:** **ElastiCache → Valkey caches (or Redis OSS caches) → Create cache** → **Deployment: Design your own cache → Cluster cache** → **Cluster mode: Enabled** (if horizontal scale needed), **Name**, **Engine version**, **Node type** `cache.r7g.large`, **Number of shards** (e.g., 3) and **Replicas per shard** (2, in different AZs) → **Multi-AZ + Auto-failover: On** → **Connectivity**: create/choose a **Subnet group** (private subnets in 3 AZs), **Security group** (6379 from app SG) → **Security**: **Encryption at rest (KMS)** and **in transit** on, **Access control: RBAC user group** or AUTH token → **Backup**: retention 7–14 days, snapshot window → **Maintenance window** and SNS topic → **Create**. Test from an app instance: `redis-cli -h <config-endpoint> --tls -p 6379 -c`.

**Q2. Cluster mode enabled vs disabled: how do you choose?**
**A:** **Disabled**: one shard (a primary plus up to 5 replicas), simple client logic, multi-key ops work freely, but **writes and memory are limited to one node** (scale up only), and good for small to medium datasets with read scaling. **Enabled**: data sharded across **up to 500 shards**, scaling **both writes and memory horizontally** with **online resharding**, at the cost of cluster-aware clients and **multi-key operations restricted to one hash slot** (`{tag}`). Product companies expecting growth choose **cluster mode enabled** (or **Serverless**) from the start, since migrating from disabled to enabled later requires an app change.

**Q3. Design a caching layer for a read-heavy product catalog API. What patterns do you use?**
**A:** **Cache-aside** with Valkey: `GET product:{id}` → on a miss read from Aurora/DynamoDB, store with **TTL 5–15 min + jitter**, and serialize compactly (JSON/MessagePack). Invalidate on writes by **deleting the key** (or publish an event from the write path/DynamoDB Streams). Add **single-flight locking** to prevent stampedes, **negative caching** for not-found IDs, and a short **local in-process cache** for the hottest items. Put **CloudFront/API Gateway cache** in front for public GETs, track **cache hit rate (target > 90%)**, DB load and p99 latency, and ensure the app **degrades gracefully** (serves from the DB with timeouts/circuit breaker) if the cache is down.

**Q4. A popular key expires and your database spikes. How do you prevent a cache stampede?**
**A:** Use layered protection: **TTL jitter** (`ttl = base + random(0..10%)`), a **distributed lock/single-flight** (`SET lock:{key} 1 NX PX 5000` so only one request rebuilds while others wait briefly or serve stale data), **stale-while-revalidate** (store a soft expiry inside the value and refresh in the background), **probabilistic early expiration**, pre-warming for known hot keys (scheduled job), and **rate-limited DB access/bulkheads**. In the console, watch `CacheMisses` and DB connections to confirm the fix. Avoid relying on synchronized expiry like "everything expires at midnight".

**Q5. Redis (Valkey) vs Memcached: when do you choose each?**
**A:** **Valkey/Redis**: rich data structures, replication and **Multi-AZ failover**, snapshots, Pub/Sub, streams, Lua, sorted sets (leaderboards), rate limiting, locks, and sessions, so it's the default. **Memcached**: simple key-value, **multi-threaded** (uses many cores per node), horizontal scaling via client-side sharding, no replication/persistence, and suitable for a pure, disposable object cache where simplicity and raw throughput per node matter. In most product architectures we choose **Valkey** (or Serverless) because the high availability and features outweigh Memcached's simplicity.

**Q6. Your cache cluster has high latency and `EngineCPUUtilization` is near 100%. What do you do?**
**A:** Redis/Valkey runs commands on a **single main thread**, so check `EngineCPUUtilization` (not just CPU), **slow log** (`SLOWLOG GET`) and command latency metrics. Common causes: **O(N) commands** (`KEYS`, `SMEMBERS`/`HGETALL` on huge collections, `LRANGE 0 -1`, Lua scripts), **big keys**, **hot keys**, many connections/TLS handshakes (use pooling), and an expensive background fork for snapshots. Fixes: replace with `SCAN`/pagination, split big keys, **shard** (cluster mode), add **read replicas** for read traffic, use pipelining, scale the node type, and move hot keys to local caches. Add alarms on `EngineCPUUtilization` > 80%.

**Q7. How do you handle failover and make the app resilient?**
**A:** Enable **Multi-AZ with automatic failover** (a replica is promoted within tens of seconds, the endpoint DNS updates). In the app: use the **primary/configuration endpoint** (not node IPs), **short DNS TTL/no infinite JVM DNS caching**, **cluster-aware client with reconnect/retry (exponential backoff + jitter)**, short **timeouts**, and **fallback to the database** (circuit breaker) so a cache outage doesn't become a site outage. Test with **ElastiCache → select the cluster → Actions → Failover primary** (or the API `TestFailover`) in staging, and measure the error rate/recovery time. Alarm on `ReplicationLag` and ElastiCache failover events (SNS).

**Q8. How do you handle memory pressure and evictions?**
**A:** Watch `DatabaseMemoryUsagePercentage`, `Evictions` and `CurrItems`. Decide the **eviction policy** per use case: `allkeys-lru`/`allkeys-lfu` for a pure cache (all keys can be evicted), `volatile-lru` when only keys with TTL may be evicted (a mix of cache + persistent keys), and `noeviction` for queues/locks (so writes fail rather than lose data, which needs alarms). Fixes: right-size the node type, **add shards** (cluster mode), set **TTLs** on everything cache-like, compress/shrink values, remove big keys, use **data tiering (r6gd)** for large cold datasets, and keep **`reserved-memory-percent`** (25%+) so snapshots/replication don't cause swap/OOM.

**Q9. How do you implement a distributed rate limiter or a session store using ElastiCache?**
**A:** **Rate limiter**: fixed window = `INCR rl:{user}:{minute}` + `EXPIRE 60` (atomic in a Lua script), or a **sliding window with a sorted set** (add the timestamp, remove old entries with `ZREMRANGEBYSCORE`, check `ZCARD`), or a **token bucket in Lua** for burst control, returning HTTP 429 with `Retry-After`. **Sessions**: store a session ID → hash/JSON with a **TTL** (sliding expiry on activity), the cookie only has an opaque ID, replicate across AZs with Multi-AZ, and encrypt/ACL the cluster. Keep the keys small, use cluster hash tags if multiple keys must be updated atomically, and alarm on latency and evictions (evicting sessions logs users out).

**Q10. How would you use Global Datastore for DR, and what are its limits?**
**A:** Create it from an existing primary cluster: **ElastiCache → Global Datastores → Create global datastore** → select the primary and **Add region** (secondary cluster configuration, node type, subnet group). Replication is asynchronous (typically sub-second), secondaries are read-only (local reads for users in that region). In a regional failure **Promote secondary** to primary (**Failover global datastore**), and repoint the application (Route 53 / config). Limits: **up to 2 secondary regions**, writes only in the primary, asynchronous (small RPO), and app-level endpoint switching is yours to build and test. For critical durability use **MemoryDB multi-Region** or keep the source-of-truth DB replicated.

**Q11. How do you secure ElastiCache?**
**A:** Private subnets and **SG-to-SG** access only, **no public exposure**; **TLS in transit** and **KMS at rest** enabled at creation; authentication with **RBAC users/user groups (least-privilege command and key patterns)** or **IAM authentication** (short-lived tokens), with the credentials in **Secrets Manager** if passwords are used; disable dangerous commands for app users; **CloudTrail** for API calls, **Config** rules for encryption, and a regular **patching/engine upgrade** cadence. Don't put sensitive data without a TTL, and consider application-layer encryption for highly sensitive values.

**Q12. How do you control ElastiCache cost?**
**A:** Pick **Serverless** for variable/low traffic and **node-based with Reserved Nodes** for steady heavy load, use **Graviton (r7g/m7g)** and Valkey (lower price than Redis OSS), right-size nodes with **memory and engine CPU metrics**, reduce replicas in non-prod (and use `t4g` there), use **data tiering** for large mostly-cold datasets, set **TTLs/compression** to shrink memory, avoid cross-AZ traffic for reads where possible (AZ-aware reader selection), limit snapshot retention, and delete unused caches. Track cost per cache and **hit rate**, because a low hit rate means paying for a cache that doesn't help.
