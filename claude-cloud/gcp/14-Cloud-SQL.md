# 14. Cloud SQL

## Main Service – Cloud SQL
Cloud SQL is GCP's **fully managed relational database service** for **MySQL, PostgreSQL and SQL Server**. Google handles **provisioning, patching, backups, replication, failover, encryption and monitoring**. Each instance is a Google-managed VM (in a Google-owned tenant project) with **Persistent Disk/Hyperdisk storage**, reachable through **private IP (PSA/PSC) or public IP**. **Regional HA** uses **synchronous replication** to a standby in another zone with automatic failover. **Enterprise Plus edition** adds a **99.99% SLA**, near-zero-downtime maintenance (under 1s), data cache and higher performance.

---

## Entities and Sub-Entities

### 1. Instance
- The database server resource, defined by **engine + version, edition, machine type (vCPU/RAM), storage, region/zone, connectivity and flags**. Each instance has a **connection name** `PROJECT:REGION:INSTANCE`, used by connectors.
- **Editions**: **Enterprise** (99.95% SLA, standard performance) vs **Enterprise Plus** (99.99% SLA, **data cache on local SSD**, faster machines, **sub-second planned maintenance downtime**, 35-day PITR).

### 2. Machine Types and Storage
- **Shared-core** (dev only, no SLA), **dedicated-core**, and performance-optimized machines (Enterprise Plus). **Scale vertically** (CPU/RAM changes need a restart, which is near-zero downtime on Enterprise Plus).
- **Storage**: SSD (recommended) or HDD, up to 64 TB. **Automatic storage increase** prevents disk-full outages. Storage **can grow but never shrink**. IOPS scale with disk size.

### 3. High Availability (Regional Instance)
- **Primary + standby in different zones** in one region, with **synchronous replication of the regional persistent disk**. On primary/zone failure, it **automatically fails over** (about 60s) to the standby with the **same IP**.
- The standby **does not serve reads**. Use read replicas for read scaling. **Always use HA for production.**

### 4. Read Replicas
- **Asynchronous** replicas (in-region or **cross-region**) to **offload reads** and analytics. They have **replication lag**, so the app must tolerate eventual consistency.
- A **cross-region replica** is also the **DR mechanism**: **promote** it to a standalone primary in a regional disaster (manual or scripted).
- **Cascading replicas** (replica of a replica) and **external replicas** (replicate to/from on-prem MySQL/PostgreSQL for migration).

### 5. Disaster Recovery (Enterprise Plus)
- **Advanced DR**: designate a **cross-region DR replica**. **Switchover** (planned, zero data loss, **roles reversed** and **replica topology preserved**) and **Replica failover** (unplanned).
- **Write endpoint (DNS)**: a stable DNS name that **automatically points to the current primary** after failover/switchover, so app connection strings don't change.

### 6. Backups and Point-in-Time Recovery
- **Automated backups**: daily, with a configurable window and retention (up to 365). They are **incremental snapshots** stored multi-regionally by default (location configurable). **On-demand backups** before risky changes.
- **PITR**: uses **binary logs (MySQL)/WAL (PostgreSQL)** to **restore to any second** within the retention window (7 days Enterprise, up to 35 days Enterprise Plus). A restore always **creates a new instance (clone)**, or overwrites a target instance.
- **Final backup / retained backups**: keep backups **after instance deletion** to protect against accidental deletes. Turn on **deletion protection** too.

### 7. Connectivity – Private IP
- **Private Services Access (PSA)**: VPC peering to Google's service producer network. You reserve an **allocated IP range** (e.g., /20). Non-transitive peering needs **custom route export** for on-prem and peered VPCs.
- **Private Service Connect (PSC)**: a **PSC endpoint** in your VPC (no peering, works with overlapping IPs, **cross-project/cross-org**). It is the more modern and flexible option.
- Production standard: **private IP only, no public IP** (org policy `sql.restrictPublicIp`).

### 8. Connectivity – Public IP and Authorized Networks
- A public IPv4 address with **Authorized networks** (CIDR allowlist). It is risky, so use it only with the **Auth Proxy** (no allowlist needed) and **enforced SSL**.
- **SSL/TLS mode**: `ENCRYPTED_ONLY` or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` (mTLS). **Server CA modes**: per-instance CA, shared CA, or customer-managed CA (CAS).

### 9. Cloud SQL Auth Proxy and Language Connectors
- **Auth Proxy**: a local binary/sidecar that creates **IAM-authorized, TLS 1.3–encrypted** tunnels to the instance using the **connection name**. No IP allowlists or SSL cert management needed.
- **Language connectors** (Java, Python, Go, Node): the same security as the proxy, built into the app. Cloud Run has a **built-in Unix socket connection**.
- Requires `roles/cloudsql.client` for the calling identity (SA/Workload Identity).

### 10. Database Authentication
- **Built-in DB users** (username/password; store passwords in **Secret Manager** and rotate them). **IAM database authentication**: users/SAs log in with **short-lived OAuth tokens** (no passwords). Use **automatic IAM authn** with the proxy/connectors.
- **IAM group authentication**: map Google Groups to DB roles for team access.

### 11. Databases, Users and Flags
- **Databases**: logical DBs within the instance. **Users**: DB-level accounts with grants (least privilege per app).
- **Database flags**: engine parameters (`max_connections`, `log_min_duration_statement`, `innodb_buffer_pool_size`, `cloudsql.iam_authentication`). Some flags **restart** the instance. Manage them through Terraform.

### 12. Maintenance
- Google applies OS/engine patches in a **maintenance window** (day/hour) with an **order** (`canary`/`stable`/`week5`) so non-prod gets updates first. **Deny maintenance periods** (up to 90 days) for business freezes.
- **Self-service maintenance**: apply pending updates when it suits you. Enterprise Plus keeps downtime **under 1s**. **Major version upgrade** is done in place (test on a **clone** first).

### 13. Managed Connection Pooling and Performance Tools
- **Managed Connection Pooling** (Enterprise Plus, PostgreSQL/MySQL): built-in pooling that handles connection storms from serverless and microservices.
- **Query Insights**: **top queries by load/latency, query plans, tags (ORM/app attribution), wait events**. Used for root-causing slow queries without extra tools.
- **Index Advisor / recommenders**: index suggestions, **idle/overprovisioned instance** recommendations, and **high transaction ID wraparound** warnings (Postgres).

### 14. Migration and Clones
- **Database Migration Service (DMS)**: **minimal-downtime continuous replication** from on-prem/AWS RDS/other clouds to Cloud SQL/AlloyDB. Full dump + CDC, then a promote cutover.
- **Clone**: a fast **copy-on-write** copy of an instance (optionally at a point in time). Used for testing upgrades, debugging production data issues and analytics sandboxes.

### 15. Security and Encryption
- Encryption at rest (default Google-managed or **CMEK**), in transit (TLS), **VPC-SC** support, **Audit logs** (admin always on, data access/pgAudit optional), and **deletion protection**.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a production-ready Cloud SQL PostgreSQL instance from the Console? Step by step.**
**A:** ☰ **SQL** → **+ CREATE INSTANCE** → **Choose PostgreSQL**. **Edition: Enterprise Plus** (or Enterprise), **Edition preset: Production**. Set **Instance ID**, **Password** (store it in Secret Manager), **Database version**. **Region** + **Zonal availability: Multiple zones (Highly available)**. Expand **SHOW CONFIGURATION OPTIONS**: **Machine** (vCPU/RAM), **Storage**: SSD + **Enable automatic storage increases**. **Connections**: check **Private IP** → select the VPC → **SET UP CONNECTION** (allocate the PSA range), uncheck **Public IP**. **Data protection**: automated backups + **PITR**, **deletion protection**. **Maintenance**: window + order. **Flags**: `cloudsql.iam_authentication=on`. **Query insights**: enable → **CREATE INSTANCE**.

**Q2. How do you connect a GKE app securely to Cloud SQL?**
**A:** Use **private IP** + the **Cloud SQL Auth Proxy as a sidecar** (or native sidecar container) or a **language connector**. Use **Workload Identity** with a KSA bound to an IAM principal that has `roles/cloudsql.client`. Enable **IAM database authentication** (`--auto-iam-authn`) so there are no passwords. The app connects to `127.0.0.1:5432`. Use **connection pooling** sized to `max_connections`. Prevention: org policies `sql.restrictPublicIp` and `sql.restrictAuthorizedNetworks`.

**Q3. Explain Cloud SQL HA vs Read Replica vs Cross-region DR.**
**A:** **HA (regional)**: a **synchronous standby in another zone**, **automatic failover (~60s)**, same IP, **no read traffic**. Protects against **zone failure** with RPO ≈ 0. **Read replica**: **asynchronous**, **serves reads**, scales read-heavy workloads, has lag. **Cross-region replica / Advanced DR**: an async replica in another region that you **promote or switch over** in a **regional disaster** (RPO = replication lag, RTO = minutes). The **write endpoint** DNS keeps connection strings stable. Production uses **HA + cross-region DR replica**.

**Q4. Someone accidentally deleted a critical table at 10:42 AM. How do you recover?**
**A:** Use **PITR**: ☰ SQL → instance → **Backups** → **POINT-IN-TIME RECOVERY** (or **Overview → Clone → Clone latest state/point in time**) → choose a timestamp **just before 10:42** (e.g., 10:41:30) → **new instance name** → **RESTORE/CLONE**. Then **export just the affected table** from the clone (`pg_dump -t table`) and **import it into production**, so you don't overwrite good data written after 10:42. Validate, communicate, delete the clone, and **postmortem**: tighter DB grants, no DDL rights for app users, change review.

**Q5. Your Cloud SQL CPU is at 95% and queries are slow. How do you troubleshoot?**
**A:** 1) **Query Insights**: find the **top queries by load**, look at **query plans** (seq scans, missing indexes) and **wait events** (locks, I/O). Tags point to the responsible app or endpoint. 2) Check **connections** (connection storm?), **replication lag**, and **disk IOPS throttling** (disk too small, since IOPS scale with size). 3) Fix: **add indexes** (Index Advisor), optimize ORM N+1 queries, **move reads to replicas**, add **caching (Memorystore)**, **connection pooling**, then **scale up** the machine (near-zero downtime on Enterprise Plus). 4) Alert on CPU > 80% and on slow query logs.

**Q6. How do you migrate an on-prem MySQL (2 TB) database to Cloud SQL with minimal downtime?**
**A:** Use **Database Migration Service**: ☰ **Database Migration** → **CREATE MIGRATION JOB** → source **MySQL** → create a **connection profile** (on-prem host, replication user, binlog enabled, GTID) → destination: create a **Cloud SQL instance** → connectivity: **VPN/Interconnect + private IP** or reverse SSH → **TEST JOB** → **CREATE & START**. DMS runs a **full dump + continuous CDC**. Monitor the **replication delay** until it's near zero, **freeze writes**, check the data, **PROMOTE**, and switch app connection strings. Keep the source for rollback for a set period.

**Q7. How do you handle Cloud SQL maintenance without impacting users?**
**A:** Set a **maintenance window** in a low-traffic time, with **order = stable/week5** for prod and **canary** for non-prod, so non-prod gets updates first. Use **deny maintenance periods** during peak events. Prefer **Enterprise Plus** (**sub-second** maintenance downtime). Apps must have **connection retry logic with exponential backoff** and short connection timeouts. Use **self-service maintenance** to apply updates proactively after testing on non-prod. Subscribe to **maintenance notifications**.

**Q8. Cloud Run/serverless apps exhaust Cloud SQL connections. How do you design around it?**
**A:** Serverless can scale to hundreds of instances, each with its own pool, which exceeds `max_connections`. Do this: **max instances × pool size < max_connections** (with headroom for admin and replicas), **small pools (2–5)** per instance, and **higher concurrency per instance**. Use **Managed Connection Pooling** (Enterprise Plus) or **PgBouncer**. Send reads to **read replicas**. Monitor `database/network/connections` and alert at 80%.

**Q9. How do you secure Cloud SQL in a product company (compliance-ready)?**
**A:** **Private IP only** (`sql.restrictPublicIp`), access through **Auth Proxy/connectors** with **IAM DB auth** (no static passwords) or Secret Manager rotation. Use **least-privilege DB roles** per service, **CMEK** encryption, **SSL enforced**, **VPC-SC** perimeter, and **deletion protection + retained backups**. Turn on **audit logs (pgAudit/data access)**. Restrict `roles/cloudsql.admin` to the platform team, and **never connect from laptops to prod directly** (use break-glass access through IAP bastion/PAM).

**Q10. How do you perform a major version upgrade (e.g., PostgreSQL 13 → 16) safely?**
**A:** 1) **Clone** the production instance and run the **in-place major version upgrade** on the clone (☰ SQL → clone → **EDIT** → **Database version** → upgrade). Run **pre-upgrade checks** (extensions, deprecated features). 2) Run the **app regression and performance tests** against the clone. 3) Take an **on-demand backup** of production. 4) Upgrade production in a **maintenance window**, expecting downtime during the upgrade. 5) **Run `ANALYZE`** afterwards to refresh statistics, then monitor Query Insights. For near-zero downtime, use **DMS** to replicate into a new-version instance and cut over.
