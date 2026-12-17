# 17. Azure Database for PostgreSQL / MySQL – Flexible Server

## Main Service – Azure Database for PostgreSQL and MySQL (Flexible Server)
**Flexible Server** is Azure's managed service for **open-source relational databases** (PostgreSQL and MySQL), running the community engine on dedicated Linux VMs with built-in **zone-redundant HA, automated backups with PITR, read replicas, VNet integration, managed patching and Entra authentication**. It gives more control than a pure PaaS (choose maintenance windows, server parameters, extensions, start/stop) at a lower price point than a self-managed VM. **Single Server is retired**, so all new designs use Flexible Server. Use it when teams need PostgreSQL or MySQL compatibility (open-source ecosystem, extensions such as PostGIS/pgvector, portability) rather than SQL Server.

---

## Entities and Sub-Entities

### 1. Server, Databases and Roles
- A **Flexible Server** is a single instance hosting multiple **databases** and **roles** (`<name>.postgres.database.azure.com:5432` or `<name>.mysql.database.azure.com:3306`). It is a real server resource (unlike the SQL Database logical server), with its own compute, storage, parameters and maintenance.
- An **administrator login** is created at provisioning (not a true superuser, an `azure_pg_admin` / limited-privilege role in PostgreSQL). Application users should be separate least-privilege roles, ideally **Entra-based**.

### 2. Compute Tiers and Storage
- **Burstable (B-series)**: dev/test and low-traffic workloads with CPU credits. **General Purpose (D-series)**: balanced production default. **Memory Optimized (E-series)**: large caches, analytics and high connection counts. Scaling compute causes a **restart** (brief downtime, shorter with HA).
- **Storage** (Premium SSD, or Premium SSD v2 for PostgreSQL where available): IOPS scales with the provisioned size (and can be tuned on v2). **Storage can only grow, never shrink**, and **storage autogrow** prevents running out of space. When storage fills the server may switch to read-only, which is a common production incident.

### 3. High Availability (HA)
- **Zone-redundant HA**: a **standby replica in another AZ** using synchronous replication (RPO ≈ 0), with automatic failover in roughly **60–120 seconds** and the same connection endpoint (DNS update). **Same-zone HA** protects against host/VM failure inside one zone. The standby **is not readable** for queries (it is not a read replica).
- SLA improves with zone-redundant HA (up to 99.99%). Planned maintenance on HA servers applies to the standby first to minimize downtime. **Forced failover** can be triggered to test.

### 4. Read Replicas and Virtual Endpoints
- **Asynchronous read replicas** (PostgreSQL up to 5, MySQL up to 10), same region or **cross-region**, for read scale-out and DR. A replica can be **promoted** to a standalone, writable server (RPO equals the replication lag, so some data may be lost on forced promotion).
- Replicas are separate servers with their own cost. PostgreSQL **virtual endpoints** provide a stable read-write/read-only DNS name that can follow a promotion.

### 5. Networking: Public vs Private
- **Public access** (selected networks): server **firewall rules** (IP ranges) and **Private Endpoint** support. **Private access (VNet integration)**: the server gets a private IP in a **delegated subnet** (`Microsoft.DBforPostgreSQL/flexibleServers` or `Microsoft.DBforMySQL/flexibleServers`) with a **private DNS zone** (`<server>.private.postgres.database.azure.com`). The access model is chosen at creation, so plan it first.
- **TLS** required (`require_secure_transport`, min TLS 1.2). Avoid "Allow public access from any Azure service". For hybrid access use VPN/ExpressRoute plus private DNS (note #5).

### 6. Authentication and Authorization
- **Microsoft Entra authentication**: users, groups and **managed identities** sign in with an access token as the password (`az account get-access-token --resource-type oss-rdbms`). Modes: PostgreSQL auth only, Entra + PostgreSQL, or **Entra-only**. For managed identities in PostgreSQL create the role with `pgaadauth_create_principal_with_oid(...)`.
- Database-level privileges remain **GRANT-based** (roles, schemas, default privileges). Use separate roles for migration, app read/write and read-only reporting. **Row-level security** is available in PostgreSQL.

### 7. Server Parameters and Extensions
- **Server parameters** (`max_connections`, `shared_buffers`, `work_mem`, `log_min_duration_statement`, `idle_in_transaction_session_timeout`, `autovacuum_*`), some **dynamic**, others **static** (restart needed). Defaults scale with the compute size.
- **Extensions** must be **allow-listed** (`azure.extensions` parameter) and then created per database: `pg_stat_statements`, `pgcrypto`, `pg_trgm`, **PostGIS**, **pgvector** (vector similarity search for AI), `pg_cron`, `pg_partman`, `pgaudit`, `azure_ai`, TimescaleDB and others. Some also require `shared_preload_libraries` and a restart.

### 8. Connection Pooling (PgBouncer)
- PostgreSQL uses **one process per connection**, so thousands of connections hurt performance. The **built-in PgBouncer** (enable with `pgbouncer.enabled=true`, connect on **port 6432**) pools connections in transaction mode.
- Use app-side pooling too (HikariCP, pgx pool, Npgsql). Mind features that break with transaction pooling (session-level state, prepared statements in some drivers, advisory locks).

### 9. Backup, Restore and DR
- **Automated backups**: daily snapshots plus continuous WAL/binlog archiving, **PITR to any second within 7–35 days**, always restored into a **new server**. **Backup redundancy**: locally, zone- or **geo-redundant** (enables **geo-restore** to another region).
- DR options: **cross-region read replica** promoted on disaster (lower RPO), **geo-restore** (higher RPO/RTO), plus logical backups (`pg_dump`) stored in Blob for portability. Test restores regularly.

### 10. Maintenance, Upgrades and Start/Stop
- **Managed maintenance window** (system-managed or **custom day/hour**) for OS and minor engine patches, with minor version upgrades applied automatically. **In-place major version upgrade** for PostgreSQL (test on a restored copy first, take a backup, and check extension compatibility).
- **Stop/Start** a server to save compute cost in dev/test (storage is still billed, and a stopped server is automatically restarted after about 7 days).

### 11. Security and Compliance
- **Encryption at rest** (service-managed or **customer-managed key** in Key Vault), TLS in transit, **Private Link/VNet integration**, **Defender for open-source relational databases**, **audit logging** (`pgaudit` for PostgreSQL, audit logs for MySQL), connection and slow-query logging to Log Analytics.
- Use **Azure Policy** to enforce private access, TLS, backup redundancy and diagnostic settings. Keep admin credentials in Key Vault, and prefer Entra-only auth for apps.

### 12. Monitoring and Performance Tools
- **Metrics**: CPU %, memory %, **storage %**, active connections, failed connections, IOPS %, read/write latency, **replication lag**, deadlocks, transaction ID age (wraparound risk), and network. **Diagnostic logs** to Log Analytics (`PostgreSQLLogs`, sessions, Query Store runtime/wait stats).
- **Query Store and Query Performance Insight**, **`pg_stat_statements`**, **Intelligent Tuning** (autovacuum tuning, index recommendations where available), **Enhanced metrics**, and for MySQL the **slow query log** and Performance Schema.

### 13. MySQL-Specific Notes
- InnoDB engine, **binary log** based replication (read replicas, **data-in replication** from external MySQL), `innodb_buffer_pool_size` and `max_connections` tied to the SKU, **slow query log** and `audit_log_enabled`, HA through zone-redundant standby, backup retention 1–35 days, and Entra authentication support.
- Migrations often rely on `mysqldump`/`mydumper`, **Azure DMS** or **data-in replication** for minimal downtime.

---

## Interview Questions – Product-Company Mindset

**Q1. PostgreSQL/MySQL Flexible Server vs Azure SQL Database vs Cosmos DB: how do you choose?**
**A:** Choose **PostgreSQL Flexible Server** when you need the **open-source ecosystem and portability** (extensions like PostGIS, pgvector, JSONB, the team's existing skills, avoiding SQL Server licensing/lock-in). **MySQL** for LAMP/WordPress-style stacks and existing MySQL apps. **Azure SQL** for SQL Server/.NET estates and its richer managed features (Hyperscale, elastic pools, Always Encrypted enclaves). **Cosmos DB** when you need global multi-write, massive scale and schemaless access patterns. A senior answer also covers **operational ownership**: Flexible Server leaves more tuning (vacuum, parameters, extensions, connection pooling) to the team.

**Q2. How do you create a production PostgreSQL Flexible Server from the Portal? Step by step.**
**A:** Search **"Azure Database for PostgreSQL flexible servers" → + Create**. **Basics**: Subscription, RG, **Server name**, Region, **PostgreSQL version (16)**, **Workload type: Production**. Click **Configure server**: **General Purpose (D4ds_v5)**, **Storage 256 GiB** with **autogrow**, **Backup retention 14–35 days**, **Backup redundancy: Geo-redundant** → **Save**. Set **High availability: Zone redundant** with primary/standby zones. **Authentication: PostgreSQL and Microsoft Entra** (or Entra-only) and **Set admin**. **Networking**: **Private access (VNet Integration)** → VNet, **delegated subnet**, **Private DNS zone**. **Security**: CMK if required → **Review + create → Create**. Afterwards allow-list extensions and enable **PgBouncer** in **Server parameters**.

**Q3. HA vs read replicas vs backups: what does each protect against?**
**A:** **HA (zone-redundant standby)** protects against **instance or zone failure** with RPO ≈ 0 and automatic failover (about 1–2 minutes), but the standby cannot serve reads and it does not protect against bad data. **Read replicas** are asynchronous: they scale reads and give **cross-region DR** (manual promotion, RPO = lag). **Backups/PITR** protect against **human error, corruption and logical mistakes** (restore to a new server before the bad change). A complete design uses **all three**: HA for availability, a replica in another region for regional DR/read scale, and PITR (plus periodic logical dumps) for data-level recovery.

**Q4. How do you design networking for a private PostgreSQL server reachable from AKS and on-prem?**
**A:** Use **Private access (VNet integration)** in a delegated subnet of the hub or data spoke (or **Private Endpoint** with public access disabled), and link the **private DNS zone** to all VNets that need to resolve the server. Peer VNets to the AKS spoke, and for on-prem add a **conditional forwarder to the Private Resolver inbound endpoint** (note #5). Restrict traffic with NSGs (allow 5432 from the app subnets only), require TLS, and keep **no public IP**. Remember the networking mode is chosen at creation, and cross-VNet resolution is the usual failure point (`nslookup <server>` must return the private IP).

**Q5. How do you connect an app with a managed identity and no password? Step by step.**
**A:** On the server open **Security → Authentication** and set the authentication method to **PostgreSQL and Microsoft Entra**, then **Add Microsoft Entra Admins** (an Entra group) → **Save**. Enable the managed identity on the app (App Service/AKS Workload Identity), connect as the Entra admin using a token, then create the database role: `select * from pgaadauth_create_principal_with_oid('my-app', '<identity-object-id>', 'service', false, false);` followed by `GRANT CONNECT ON DATABASE appdb TO "my-app"; GRANT USAGE ON SCHEMA public TO "my-app"; GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO "my-app";`. The app requests a token for `https://ossrdbms-aad.database.windows.net/.default` and uses it as the password. Tokens expire (about an hour), so refresh them in the connection pool.

**Q6. The app fails with "too many connections" or high latency under load. What do you do?**
**A:** PostgreSQL's `max_connections` is limited by memory, and each connection uses real memory. Fix with **connection pooling**: enable the **built-in PgBouncer** (Server parameters → `pgbouncer.enabled = true`, set pool mode and sizes, then connect on **port 6432**) and keep app-side pools small (about 2–4 × vCPUs in total). Check `pg_stat_activity` for **idle in transaction** sessions (set `idle_in_transaction_session_timeout`), connection leaks and scaled-out replica counts of the app (pods × pool size). Scale the compute only after pooling is fixed, and watch the **active connections** metric with alerts.

**Q7. Queries are slow and CPU/IO is high. How do you troubleshoot PostgreSQL on Flexible Server?**
**A:** Enable `pg_stat_statements` (allow-list the extension, add to `shared_preload_libraries`, restart, `CREATE EXTENSION`) and use **Query Performance Insight/Query Store** to find top queries by time and calls. Run `EXPLAIN (ANALYZE, BUFFERS)` for missing indexes, bad plans and sequential scans, and refresh statistics with `ANALYZE`. Check **autovacuum** (dead tuples, bloat, long-running transactions blocking vacuum, **transaction ID wraparound** age), lock waits (`pg_locks`), and **IOPS/throughput limits** of the storage size (bigger storage raises IOPS, or use Premium SSD v2). Add indexes or partitioning, tune `work_mem` carefully, and scale compute last.

**Q8. The server ran out of storage and became read-only. How do you prevent and recover?**
**A:** Prevention: enable **storage autogrow**, alert on **Storage percent > 80/90%**, monitor WAL growth (inactive replication slots and a stuck replica hold WAL), and limit log/temp growth (`log_min_duration_statement`, temp file settings). Recovery: **increase storage** (**Settings → Compute + storage → Storage size → Save**), which is online for most cases, then drop unused replication slots and clean data. Storage **cannot be reduced** later, so to shrink you **dump/restore into a new smaller server**. Review autovacuum and bloat afterwards, and run a runbook drill so on-call can act in minutes.

**Q9. How do you recover from accidental deletion, and how do you do cross-region DR? Step by step.**
**A:** **PITR**: server **Overview → Restore** → choose **Restore point** (latest, fastest or custom time before the incident), a **new server name**, networking and compute → **Review + create**. Then copy the lost rows back (or repoint the app). For **regional DR**: **Settings → Replication → + Create read replica** in the paired region, and during an outage use **Promote → Promote to primary server** (planned or forced), then repoint the app (virtual endpoints or DNS). With **geo-redundant backup** enabled you can also **geo-restore** into another region (higher RPO/RTO). Document RTO and RPO, test the runbook, and keep IaC ready to rebuild networking and parameters.

**Q10. How do you handle patching, maintenance windows and major version upgrades safely?**
**A:** Set a **custom maintenance window** (**Settings → Maintenance → Custom schedule**: day/hour in low traffic) so minor patches don't surprise you, run **HA** (patching the standby first and failing over shortens the downtime), and make clients **retry connections** with backoff. For a **major upgrade** (e.g., PG 14 → 16): read the release notes and extension compatibility, **restore a copy** (PITR) and run the in-place upgrade there, run regression and performance tests, take a fresh backup, and schedule the production upgrade in a window with a rollback plan (restore point). Prefer blue/green with logical replication for very large or critical databases.

**Q11. How do you migrate a database from on-prem or AWS RDS to Flexible Server with minimal downtime?**
**A:** **Assess** versions, extensions and sizes. Use the **Azure Database Migration Service / Flexible Server Migration (Portal: server → Migration)** for **online** migrations (initial copy plus continuous change replication), or **logical replication** (publication/subscription) for PostgreSQL and **data-in replication** for MySQL. For small databases `pg_dump -Fc` / `pg_restore -j` (or `mysqldump`) with a short downtime is fine. Pre-create the target (networking, extensions allow-list, parameters, roles), validate row counts and checksums, test app performance on the new server, then cut over (stop writes, drain lag, switch connection strings/DNS) and keep the source read-only for rollback.

**Q12. How do you harden and cost-optimize a Flexible Server fleet?**
**A:** **Hardening**: private access only, **Entra-only auth**, TLS 1.2, CMK where required, `pgaudit` and logs to Log Analytics, Defender for open-source databases, least-privilege roles, secrets in Key Vault and Azure Policy to deny public access. **Cost**: **Burstable** for dev/test with **scheduled stop/start**, right-size compute from CPU/memory/IOPS metrics, avoid over-provisioned storage (it cannot shrink), **Reserved capacity** (1/3 years) for steady production, choose HA only where the SLO requires it, limit the number of replicas, and tag servers for chargeback. Fix queries and indexes first, since that is cheaper than scaling the SKU.
