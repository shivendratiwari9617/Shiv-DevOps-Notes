# 17. Amazon RDS and Amazon Aurora

## Main Service – Amazon RDS and Aurora
**RDS** is a managed relational database service (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2) that automates provisioning, patching, backups, Multi-AZ failover and monitoring, while you still own schema, queries, parameters and sizing (no OS access except RDS Custom). **Aurora** is AWS's cloud-native MySQL/PostgreSQL-compatible engine that **separates compute from a shared, distributed storage layer** (6 copies across 3 AZs, self-healing, auto-growing up to 128 TiB), giving faster failover, up to 15 low-lag read replicas, and features such as **Serverless v2, Global Database and fast clones**. Both run inside your **VPC** (private subnets), with encryption and IAM/Secrets Manager integration.

---

## Entities and Sub-Entities

### 1. DB Instance, Instance Classes and Engines
- A **DB instance** is the isolated compute environment (engine + instance class + storage). Classes: **`db.t4g/t3`** (burstable), **`db.m7g/m6i`** (general), **`db.r7g/r6i`** (memory-optimized, the usual DB choice), **`db.x2g`**. **Graviton (g)** classes give better price/performance.
- Engines/versions have **end-of-standard-support dates**, and after them **RDS Extended Support** charges extra per vCPU-hour, so plan major version upgrades.

### 2. Storage Types and Autoscaling (RDS)
- **gp3** (default; baseline IOPS/throughput, scalable for larger sizes), **io1/io2 Block Express** (provisioned IOPS for latency-critical OLTP), magnetic (legacy). **Storage autoscaling** grows storage automatically up to a maximum threshold (you can't shrink).
- Max size up to **64 TiB** (engine-dependent). Watch `FreeStorageSpace`, and use **Optimized Reads/Writes** (instance-store NVMe cache) for the supported engines.

### 3. DB Subnet Group, Networking and Security Groups
- A **DB subnet group** is a set of **private subnets in ≥2 AZs** where RDS can place instances. Use **Public access = No**, and attach an **SG** that allows the DB port (3306/5432/1433) **only from the app SGs** (SG-to-SG). Reach it via bastion/SSM port forwarding, a VPN, or Session Manager, not public IPs.
- Each instance has a **DNS endpoint** (`mydb.xxxx.region.rds.amazonaws.com`), which always points to the current primary, so apps must handle **DNS TTL/reconnects** on failover.

### 4. Parameter Groups and Option Groups
- **DB parameter group**: engine configuration (`max_connections`, `work_mem`, `innodb_buffer_pool_size`, `rds.force_ssl`, `log_min_duration_statement`). **Static** parameters need a **reboot**, **dynamic** apply immediately. You can't edit the default group, so create a **custom one** (and a cluster parameter group for Aurora).
- **Option groups** (Oracle/SQL Server/MySQL add-ons such as TDE, SQL Server Audit, native backup). Keep parameter groups in IaC and per-environment.

### 5. High Availability: Multi-AZ (RDS)
- **Multi-AZ DB instance**: a **synchronous standby in another AZ** (not readable), with **automatic failover in ~60–120 s** (DNS flip) on AZ/host/storage failure, patching or reboot-with-failover. **Multi-AZ DB cluster** (MySQL/PostgreSQL): **1 writer + 2 readable standbys** in 3 AZs with semi-synchronous replication, giving **~35 s failover** and read scaling.
- Multi-AZ is **HA, not a backup or read scaling** (instance deployment), and not for DR across regions (use cross-region replicas/snapshots).

### 6. Read Replicas (RDS)
- **Asynchronous replicas** (up to 15 for MySQL/PostgreSQL/MariaDB) in the same or **different regions** (cross-region for DR and local reads), each with its own endpoint, and **replica lag** is a key metric (`ReplicaLag`). They can be **promoted** to standalone primaries (manual DR step), and can be Multi-AZ themselves.
- Application must route reads to replicas (a reader endpoint isn't automatic for RDS, so use RDS Proxy reader endpoints or app-level/driver routing) and tolerate **eventual consistency**.

### 7. Backups, Snapshots and Point-in-Time Recovery
- **Automated backups**: daily snapshot + transaction logs to S3, **retention 0–35 days**, enabling **PITR to any second** (typically up to the last ~5 minutes). **Manual snapshots** stay until deleted, and can be **copied cross-region/shared cross-account** (encrypted ones require sharing the CMK).
- A restore **always creates a new DB instance/cluster** (new endpoint), so plan a cutover. **AWS Backup** adds centralized policies, Vault Lock and cross-account copies. Enable **deletion protection** and a **final snapshot**.

### 8. Maintenance, Upgrades and Blue/Green Deployments
- **Maintenance window** for OS/engine patches (minor version upgrades can be automatic). **Major upgrades** need testing (parameter group family change, extensions, query plans), and a pre-check/`pg_upgrade`-style process.
- **RDS/Aurora Blue/Green Deployments**: creates a **synchronized staging (green) copy** of production, where you apply the upgrade/schema/parameter changes and test, then **switchover typically in under a minute** (endpoints/names swap, with guardrails and a rollback path), with a minimal-downtime method for major upgrades.

### 9. Encryption, IAM Authentication and Secrets
- **At rest (KMS)** must be chosen **at creation** (to encrypt an existing DB: snapshot → copy with encryption → restore), and replicas/snapshots inherit it. **In transit**: enforce TLS (`rds.force_ssl=1` for PostgreSQL, `require_secure_transport` for MySQL) with the RDS CA bundle.
- **IAM database authentication** (15-minute auth tokens, MySQL/PostgreSQL) removes static passwords. **Secrets Manager**: **managed master user password** (`ManageMasterUserPassword`) with **automatic rotation**. Audit with **database activity streams**, `pgaudit`/MariaDB audit plugin and CloudTrail.

### 10. Monitoring and Performance
- **CloudWatch metrics**: `CPUUtilization`, `FreeableMemory`, `DatabaseConnections`, `FreeStorageSpace`, `ReadIOPS/WriteIOPS`, `ReadLatency/WriteLatency`, `DiskQueueDepth`, `ReplicaLag`, `BurstBalance` (older gp2), `AuroraReplicaLag`. **Enhanced Monitoring** (OS metrics at 1–60 s).
- **Performance Insights / CloudWatch Database Insights**: DB load (**average active sessions**) by wait event, SQL, host and user, so you find the top SQL and locks. Also **Slow query logs/Postgres logs** exported to CloudWatch, **RDS events** (SNS), and **DevOps Guru for RDS**. (AWS has been consolidating Performance Insights into Database Insights, so verify the current console naming.)

### 11. RDS Proxy
- A managed, highly available **connection pooler** between apps and the DB (RDS/Aurora). It **multiplexes** thousands of app connections into fewer DB connections, reduces **failover time (up to ~66% faster)** by keeping app connections alive and retargeting, supports **IAM auth** and **Secrets Manager** credentials, and offers read-only endpoints.
- Essential for **Lambda** and bursty microservices (otherwise `too many connections`). **Pinning** (session state, prepared statements/temp tables) reduces multiplexing efficiency.

### 12. Aurora Cluster Architecture
- A **cluster** = **one writer** + up to **15 Aurora Replicas** sharing one **cluster volume** (6 copies across 3 AZs, quorum writes of 4/6 and reads 3/6, 10 GB segments, self-healing, up to 128 TiB). Replicas read from the same storage, so **replica lag is typically <100 ms** and there's **no data copy on failover (typically <30 s)**.
- Backups are **continuous to S3** (retention 1–35 days) with no performance impact, **restore creates a new cluster**. **Failover priority tiers** (0–15) choose which replica gets promoted.

### 13. Aurora Endpoints
- **Cluster (writer) endpoint** → always the current writer. **Reader endpoint** → load-balances connections across replicas (DNS round-robin at the connection level, not per query). **Custom endpoints** → groups of instances (e.g., analytics replicas with a bigger class). **Instance endpoints** → a specific instance (for diagnostics).
- Use the **AWS Advanced JDBC Wrapper/PostgreSQL driver** with **failover-aware** features and short DNS TTL (JVM caching!) for fast reconnects.

### 14. Aurora Serverless v2, Global Database and Special Features
- **Serverless v2**: capacity measured in **ACUs** (0.5 ACU granularity), scales in sub-second steps within a configured **min–max** (and can auto-pause to zero in recent versions), mixing with provisioned instances in one cluster. For variable/unpredictable or dev/test workloads.
- **Global Database**: one primary region + up to **5 secondary read-only regions** with **storage-level replication (typically <1 s lag)**, **RPO ~1 s, RTO ~1 minute** for managed failover/switchover, and local reads in the secondary regions. Others: **Fast cloning** (copy-on-write, minutes for TB-sized DBs), **Backtrack** (MySQL, rewind in place), **Parallel query**, **I/O-Optimized** storage configuration (no I/O charges, better for I/O-heavy), **zero-ETL to Redshift**, **Babelfish**, **Aurora Limitless Database** (horizontal write sharding).

### 15. RDS vs Aurora vs DynamoDB (selection guidance)
- **RDS** for standard engines, lift-and-shift, Oracle/SQL Server licensing and predictable workloads. **Aurora** for high availability/read scaling/low failover/global needs on MySQL/PostgreSQL. **DynamoDB** (note #18) for key-value/massive-scale/single-digit-ms with no relational needs.
- Cost: Aurora instance + I/O (Standard) or I/O-Optimized; Multi-AZ doubles RDS instance cost; read replicas and cross-region transfer add up.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a production Aurora PostgreSQL cluster from the console? Step by step.**
**A:** **RDS → Create database → Standard create → Engine: Aurora (PostgreSQL-Compatible)** → **Templates: Production** → **DB cluster identifier**, **Credentials: Managed in AWS Secrets Manager** → **Instance configuration**: `db.r7g.large` (or Serverless v2 min/max ACU) → **Availability: Create an Aurora Replica in a different AZ** → **Connectivity**: VPC, **DB subnet group**, **Public access: No**, choose the **SG** (app SG as source) → **Database authentication**: password + IAM → **Monitoring**: Enhanced Monitoring and **Performance Insights/Database Insights** → **Additional configuration**: initial DB name, **backup retention 14–35 days**, **Encryption (KMS CMK)**, **Enable deletion protection**, **log exports (postgresql)**, a custom **cluster parameter group** → **Create database**. Then create **RDS Proxy** if apps are Lambda/microservices.

**Q2. Multi-AZ vs read replica: what is the difference, and which do you use for what?**
**A:** **Multi-AZ** = **synchronous standby** for **HA/automatic failover** (RDS instance standby is not readable, and the same endpoint after failover). **Read replica** = **asynchronous copy for read scaling/reporting/cross-region DR**, with its own endpoint and **replica lag**, and a manual promotion. Production uses **Multi-AZ for the primary** (mandatory) **plus replicas** for read-heavy traffic or a DR region. In Aurora both are the same concept, since replicas share storage and also serve as failover targets (priority tiers).

**Q3. What happens during a failover, and how do you make the application survive it?**
**A:** RDS detects the failure and promotes the standby (Multi-AZ instance ~60–120 s, Multi-AZ cluster ~35 s, **Aurora typically < 30 s**), then updates the **DNS** record of the endpoint. In-flight connections break. Make the app resilient: use the **cluster/instance endpoint (not the IP)**, **short DNS TTL and no JVM DNS caching**, **connection retry with exponential backoff**, idempotent writes, **pool validation (`testOnBorrow`)**, and a **failover-aware driver/RDS Proxy**. Test it regularly: **RDS → select instance/cluster → Actions → Failover**, while watching the error rate and recovery time in staging (and chaos/game days in production).

**Q4. How do you restore the DB to a point in time (e.g., a bad `DELETE` at 14:05)? Click by click.**
**A:** **RDS → Databases → select the DB/cluster → Actions → Restore to point in time** → choose **Custom date and time** (e.g., 14:04:30 UTC) → give a **new DB identifier**, instance class, VPC/subnet group, SG, parameter group → **Restore DB instance**. A **new endpoint** is created, so validate the data there, then either **copy the lost rows back** into production (`pg_dump`/`INSERT ... SELECT` via a foreign table/DMS) or **cut over** the application (swap the CNAME/Secrets Manager endpoint). For Aurora MySQL you could also use **Backtrack** (rewind in place) or a **fast clone** at a point in time. Keep the retention ≥ 14 days, and run restore drills to measure the real RTO.

**Q5. How do you do a major version upgrade (e.g., PostgreSQL 14 → 16) with minimal downtime?**
**A:** Use **Blue/Green Deployment**: **RDS → select the DB → Actions → Create Blue/Green Deployment** → pick the **target engine version** and a new **parameter group** → create. AWS builds a **green staging environment** kept in sync by logical replication, and you run regression/performance tests against the green endpoint (extensions, query plans with `ANALYZE`). When ready: **Actions → Switch over** (typically < 1 minute, with guardrails on replica lag), and keep the old blue environment for a rollback window, then delete it. Before this, check the **pre-upgrade report**, extension compatibility and deprecated features, and take a manual snapshot.

**Q6. Your app gets `too many connections` errors, especially with Lambda or after a failover. What do you do?**
**A:** Connections are bounded by `max_connections` (derived from instance memory). Use **RDS Proxy** (**RDS → Proxies → Create proxy** → engine, target group (the DB/cluster), **Secrets Manager secret**, IAM role, subnets/SG, **idle client timeout**, require TLS) and point apps (Lambda) to the **proxy endpoint** so that connections are pooled/multiplexed and failover is faster. Also tune app pool sizes (total pods × pool size ≤ DB limit), close idle connections, avoid **pinning** (session-level state), and add a **read replica** for read traffic. Monitor `DatabaseConnections` and Proxy metrics (`ClientConnections`, `DatabaseConnectionsBorrowLatency`).

**Q7. How do you diagnose a slow database or a CPU spike?**
**A:** Open **Performance Insights/Database Insights**: look at **DB load (Average Active Sessions)** vs vCPU, then break down by **wait events** (CPU, `IO:DataFileRead`, `Lock:transactionid`), **top SQL**, user and host. Then check `EXPLAIN (ANALYZE, BUFFERS)` for missing indexes, `pg_stat_statements`, **long-running/blocked queries** (`pg_stat_activity`, `pg_locks`), autovacuum/bloat, connection storms, and **slow query logs**. Mitigate: add indexes/fix queries, increase memory (`work_mem`/shared buffers via parameter group), scale up or add read replicas, cache with ElastiCache, and use RDS Proxy. Set alarms on CPU, `DiskQueueDepth`, `FreeableMemory` and replica lag.

**Q8. How do you design cross-region DR for a critical database? RPO/RTO?**
**A:** **Aurora Global Database**: primary region + secondary region(s) with storage-based replication (**lag typically < 1 s → RPO ≈ 1 s**), and a **managed failover/switchover** in about a minute (**RTO of minutes**) with an app-layer endpoint switch (Route 53/Global Accelerator/Secrets update). Create it via **RDS → select the cluster → Actions → Add AWS Region**. For plain RDS: **cross-region read replica** (promote on disaster, RPO = replica lag) plus **cross-region snapshot copy/AWS Backup**. Pair with infrastructure in the DR region (pilot light/warm standby), a runbook, regular **DR game days**, and monitoring of `AuroraGlobalDBReplicationLag`.

**Q9. Aurora Serverless v2 vs provisioned: when do you pick each?**
**A:** **Serverless v2** for **variable/spiky or unpredictable** workloads, dev/test and multi-tenant (scale ACUs within seconds, pay per ACU-second, set min/max ACU, the min keeps buffer cache warm), and it can be mixed with provisioned instances in one cluster (e.g., a provisioned writer plus Serverless readers). **Provisioned** for steady, high-utilization production (cheaper per unit with **Reserved Instances/Savings Plans**), with predictable performance. Watch for the scale-up lag with sudden spikes, the minimum ACU sizing for the buffer cache and the max ACU cost cap.

**Q10. How do you secure an RDS/Aurora database end to end?**
**A:** **Network**: private subnets, no public access, SG-to-SG only, SSM/VPN for admin access. **Identity**: IAM database auth or Secrets Manager with **automatic rotation**, least-privilege DB roles per app (no superuser use), IAM policies limiting `rds:*` (deny delete/public). **Data**: **KMS encryption at rest**, TLS enforcement, snapshot sharing controls, column-level/app encryption for PII. **Audit**: `pgaudit`/audit plugin logs to CloudWatch, **Database Activity Streams**, CloudTrail, Config rules (`rds-instance-public-access-check`, `rds-storage-encrypted`), **GuardDuty RDS Protection**. **Resilience**: Multi-AZ, deletion protection, backups with Vault Lock, tested restores.

**Q11. How do you reduce RDS/Aurora cost?**
**A:** Right-size using **CloudWatch/Performance Insights** (CPU/memory/connections) and move to **Graviton (db.r7g)**, buy **Reserved Instances/Database Savings Plans** for steady instances, use **Aurora Serverless v2** for variable load, **stop non-prod** (RDS can be stopped up to 7 days) or schedule it, delete old manual snapshots and shorten retention where acceptable, **gp3** instead of io1 where possible, choose **Aurora I/O-Optimized** if I/O is >25% of the bill (otherwise Standard), reduce replicas not needed, avoid cross-AZ/cross-region traffic, and stay off **Extended Support** by upgrading engines on time.

**Q12. How do you handle schema migrations safely in CI/CD against a production database?**
**A:** Use versioned migrations (**Flyway/Liquibase/Alembic**) run from the pipeline with a privileged migration role (not the app role), applied via a **backward-compatible expand → migrate → contract** pattern (add nullable columns/indexes with `CONCURRENTLY`, dual-write/backfill, switch reads, drop later) so old and new app versions work on the same schema during rolling deployments. Take a **snapshot** before risky changes, test on a **fast clone** (Aurora) or a restored snapshot with production-like data, set lock/statement timeouts to avoid blocking, run during low traffic, monitor locks and replica lag, and keep a tested rollback (or roll-forward) plan. Use **Blue/Green** for engine-level changes.
