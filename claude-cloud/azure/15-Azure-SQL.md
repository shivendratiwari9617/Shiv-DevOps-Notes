# 15. Azure SQL Database and SQL Managed Instance

## Main Service – Azure SQL (PaaS SQL Server engine)
**Azure SQL Database** is a fully managed relational database service built on the latest stable SQL Server engine, with built-in HA, automated backups, patching, intelligent tuning and elastic scaling. **Azure SQL Managed Instance (MI)** is the **near 100% SQL Server-compatible** PaaS option, deployed inside your VNet, for lift-and-shift of apps that need instance-level features (SQL Agent, cross-database queries, linked servers, CLR). **SQL Server on VMs** is IaaS, used only when you need OS-level control. You manage schema, queries, indexing, security design and app resilience, and Azure runs the infrastructure, patching, backups and failover.

---

## Entities and Sub-Entities

### 1. Logical Server (Azure SQL Database)
- A **logical administrative container** (`<name>.database.windows.net`), not a physical VM. It holds databases and elastic pools, the **admin login**, **Microsoft Entra admin**, **firewall rules**, **auditing**, **Defender for SQL**, **TDE key (CMK)**, **failover groups** and **networking settings**.
- Choose **Microsoft Entra-only authentication** (disables SQL logins). Server-level settings apply to all its databases. Use one server per environment/app group in line with the failover-group design.

### 2. Purchasing Models and Service Tiers
- **vCore model** (recommended): **General Purpose** (remote storage, balanced), **Business Critical** (local SSD, Always On AG with multiple replicas, lowest latency, one built-in **readable secondary**) and **Hyperscale** (up to 128 TiB, decoupled compute and storage, fast backups/restores, up to 4 HA replicas and **named replicas**). **DTU model** (Basic/Standard/Premium) is a legacy bundled model.
- **Hardware**: standard-series (Gen5), premium-series, memory-optimized. **Zone redundancy** is available for GP, BC and Hyperscale, giving **99.995%** SLA (99.99% for others).

### 3. Compute Options: Provisioned, Serverless, Elastic Pools
- **Provisioned**: fixed vCores billed per hour. **Serverless** (GP and Hyperscale): auto-scales between **min and max vCores**, **auto-pauses** after an idle delay (billed only for storage while paused, with a resume delay), suited for dev/test and intermittent workloads.
- **Elastic pool**: a set of databases **sharing a vCore/eDTU budget** with per-database min/max, which is cost-effective for many databases with varied peaks (the multi-tenant SaaS pattern).

### 4. Backups and Restore
- **Automated backups**: full weekly, differential every 12–24 hours and log every 5–10 minutes. **PITR** retention is 1–35 days (default 7). A restore always creates a **new database** (rename or swap afterwards).
- **Long-term retention (LTR)**: weekly/monthly/yearly backups kept up to **10 years** (compliance). **Backup storage redundancy**: LRS, ZRS, GRS (default) or GZRS. **Geo-restore** from geo-redundant backups handles a regional loss (higher RPO/RTO than failover groups).

### 5. High Availability and Disaster Recovery
- **Built-in HA**: GP uses remote storage with failover to another node. BC and Hyperscale use replicas (Always On-style), with failovers typically completing in under a minute. **Zone-redundant** configuration spreads replicas across zones.
- **Active geo-replication**: up to 4 **readable secondary** databases in any region (async, RPO in seconds), with manual failover per database. **Auto-failover groups**: a named group of databases (or all MI databases) with **read-write and read-only listener endpoints** (`<fog>.database.windows.net`, `<fog>.secondary.database.windows.net`) and an optional **automatic failover policy** with a grace period, so apps never change connection strings.

### 6. Authentication and Authorization
- **Microsoft Entra ID** (users, groups, service principals, **managed identities**) is preferred with MFA/Conditional Access. In the database: `CREATE USER [app-identity] FROM EXTERNAL PROVIDER; ALTER ROLE db_datareader ADD MEMBER [app-identity];`. **SQL authentication** only if legacy apps force it (store passwords in Key Vault).
- **Contained database users** and database roles/permissions give least privilege. Do not use the server admin for applications.

### 7. Network Security
- **Server firewall**: IP rules and VNet rules (service endpoints), **Allow Azure services** toggle (avoid, it is very broad), and **Deny public network access**. **Private Endpoint** (`privatelink.database.windows.net`) gives a private IP, which works with **Proxy** connection policy. **Redirect** mode (needs ports 11000–11999) gives lower latency over public/service endpoint paths.
- **MI**: deployed **inside your VNet** in a dedicated, delegated subnet (`Microsoft.Sql/managedInstances`) with a route table and NSG managed by the service. Public endpoint (port 3342) is optional and off by default.

### 8. Data Protection and Compliance
- **TDE** (transparent data encryption) is on by default with service-managed keys, or **customer-managed keys** in Key Vault. **Always Encrypted** (client-side, with secure enclaves for rich queries), **Dynamic Data Masking**, **Row-Level Security**, **Ledger** (tamper-evident tables), and **Data Discovery and Classification**.
- **Auditing** to Log Analytics/Storage/Event Hubs, and **Microsoft Defender for SQL** (vulnerability assessment, advanced threat protection for SQL injection and anomalous access). **TLS 1.2** minimum.

### 9. Performance and Intelligent Features
- **Query Store** (on by default: query plans and runtime stats), **Automatic tuning** (force last good plan, create/drop indexes), **Intelligent Insights**, **Query Performance Insight** and DMVs/wait stats. Key metrics: **CPU %, Data IO %, Log IO %, workers %, sessions %, tempdb**, deadlocks, storage.
- **Read scale-out** (BC, Hyperscale, Premium): connect with `ApplicationIntent=ReadOnly` to offload reporting to a secondary. **Hyperscale named replicas** give separate read workloads with their own compute.

### 10. Azure SQL Managed Instance Specifics
- Instance-scoped features: **SQL Agent**, cross-database queries and transactions, **Service Broker**, **CLR**, linked servers, Database Mail, **native `RESTORE FROM URL`**, server-level collation and time zone. Tiers: **General Purpose (including next-gen)** and **Business Critical**, plus **instance pools** for small instances.
- **Managed Instance link** replicates from SQL Server (distributed availability groups) to MI for **near real-time migration and hybrid DR**. MI **failover groups** are instance-level and need subnets in both regions with connectivity (peering/gateway). The first deployment in a subnet can take hours.

### 11. Migration and Data Movement Tools
- **Azure Database Migration Service**, **Azure Data Studio Azure SQL migration extension** and **DMA** for assessment and migration, **BACPAC** import/export (logical, downtime), **transactional replication**, **MI link**, native backup/restore (MI) and **Data Factory** for ETL. Application deployment uses **DACPAC/SqlPackage**, Flyway/Liquibase or EF migrations in CI/CD.

### 12. Operations and Cost Controls
- **Maintenance windows** (choose a predictable patching window), **Resource health** and service notifications, **Azure Monitor metrics/alerts**, **Database Watcher** for deep monitoring, and **Azure Policy** for guardrails (require Entra-only auth, deny public access, enforce TDE/auditing).
- **Cost levers**: serverless auto-pause, elastic pools, **Reserved capacity**, **Azure Hybrid Benefit** (reuse SQL Server licenses), dev/test pricing, right-sizing, and an LTR retention that matches compliance (not more). A **free offer** exists for small General Purpose serverless databases (limits apply).

---

## Interview Questions – Product-Company Mindset

**Q1. Azure SQL Database vs Managed Instance vs SQL Server on a VM: how do you choose?**
**A:** **SQL Database** for new cloud-native apps and SaaS (best PaaS economics, elastic pools, serverless, Hyperscale, simplest ops). **Managed Instance** for lift-and-shift of existing apps that need **instance-level features** (SQL Agent jobs, cross-database queries, linked servers, CLR) with minimal code changes, inside your VNet. **SQL Server on VM** only when you need OS access, unsupported features/versions, or third-party agents, accepting patching, HA and backup duty. A strong answer adds migration effort, compliance and cost (Hybrid Benefit and reservations) as decision factors, plus a **DMA/Azure SQL migration assessment** to confirm compatibility.

**Q2. How do you create a production Azure SQL Database from the Portal? Step by step.**
**A:** Search **"Azure SQL" → + Create → SQL databases (Single database) → Create**. **Basics**: Subscription, RG, **Database name**, **Server: Create new** (unique name, region, **Authentication method: Use Microsoft Entra-only authentication**, **Set admin** → choose an Entra **group**) → **Workload environment: Production**. Click **Configure database**: **General Purpose or Business Critical, Provisioned, vCores**, and **Zone redundant: Yes** → **Apply**. Set **Backup storage redundancy: Geo/Zone-redundant**. **Networking**: **Connectivity method: Private endpoint → + Add private endpoint** (and public access disabled). **Security**: enable **Defender for SQL**. **Additional settings**: collation, **maintenance window** → **Review + create → Create**. Then enable **Auditing** and add the app's managed identity as a DB user.

**Q3. How do you choose a service tier, serverless vs provisioned, and elastic pools?**
**A:** **General Purpose** for most apps (5–10 ms storage latency), **Business Critical** for low-latency/high-IOPS OLTP and the free readable replica, **Hyperscale** for very large databases (multi-TB), fast scale and restore, or heavy read scale-out. **Serverless** for dev/test, intermittent or unpredictable workloads (auto-pause saves cost, but the resume adds latency), **provisioned** for steady production traffic. **Elastic pools** when you have many databases with non-overlapping peaks (SaaS tenant-per-database). Validate by load testing and watching **CPU %, IO % and workers %**, then right-size monthly.

**Q4. How do you design HA/DR and set up a failover group? Step by step.**
**A:** In-region: **zone-redundant** GP/BC/Hyperscale (RPO 0, RTO under a minute typical). Cross-region: an **auto-failover group** to the paired region. Portal: **SQL server → Data management → Failover groups → + Add group**: **Failover group name**, **Secondary server** (create new in the secondary region), **Failover policy: Automatic** (or Manual) with a **grace period (≥ 1 hour)**, **Databases within the group → + Add** → **Create**. The app connects to **`<fog>.database.windows.net`** (read/write) and `<fog>.secondary.database.windows.net` (read-only), so no connection string change is needed. Test with **Failover** in the Portal, and plan for RPO of seconds (async) and for private endpoints/DNS in both regions.

**Q5. Someone dropped a table or the whole database. How do you recover? Step by step.**
**A:** Use **Point-in-time restore (PITR)**: **SQL database → Overview → Restore**: **Source: Point-in-time**, **Database name** (new, e.g., `appdb_restore`), choose the **restore point** just before the incident, the target server and compute tier → **Review + create**. Then **copy the lost table/data back** (or rename the databases to swap). For a **dropped database**, go to **SQL server → Data management → Deleted databases → Restore**. For compliance restores beyond 35 days use **LTR**: **SQL server → Backups → Retention policies → Configure policies** (weekly/monthly/yearly) and restore from **Available backups**. Restore needs time proportional to size, so set the RTO accordingly and test restores regularly.

**Q6. How do you secure Azure SQL end to end, and connect an app without passwords? Step by step.**
**A:** **Identity**: Entra-only auth, admins as an Entra **group** with PIM, and the app uses a **managed identity**. Enable the identity on the app (App Service → Identity), then in the database run `CREATE USER [my-app] FROM EXTERNAL PROVIDER; ALTER ROLE db_datareader ADD MEMBER [my-app]; ALTER ROLE db_datawriter ADD MEMBER [my-app];` (connect as the Entra admin). The connection string uses `Authentication=Active Directory Default` (no password). **Network**: private endpoint, **public network access disabled** and private DNS. **Data**: TDE (CMK if required), Always Encrypted for sensitive columns, masking/RLS where needed. **Detection**: auditing to Log Analytics and Defender for SQL.

**Q7. The database CPU is at 100% and queries time out. How do you troubleshoot?**
**A:** Check the **metrics** (CPU %, Data IO %, Log IO %, workers %) and **Query Performance Insight / Query Store** for top CPU and duration queries, and regressions after a deployment (forced plan). Look at **blocking and waits** (`sys.dm_exec_requests`, `sys.dm_os_wait_stats`), **missing/unused index** recommendations, parameter sniffing, and N+1 or chatty app patterns. Quick relief: **force the last good plan** (Automatic tuning), add the right index, kill the runaway session, or **scale up temporarily** (Compute + storage). Longer term: fix queries/indexes, add **read scale-out** for reporting, cache hot reads, and add alerts and a performance baseline.

**Q8. The application gets intermittent connection errors to Azure SQL. What do you check?**
**A:** First, the app must handle **transient faults** (errors such as 40613, 40501, 49918, 10928/10929 during failovers and scale operations) with **retry logic and exponential backoff** (SqlClient built-in retry, Polly) and connection pooling. Then verify **network paths**: private endpoint DNS resolution, firewall rules, NSG/UDR, **connection policy** (Redirect needs ports 11000–11999, Proxy for private endpoints), and **SNAT exhaustion** if the app is on App Service without private endpoints. Check **resource limits** (workers, sessions, log rate) and failover events in **Resource health / Activity log**, and use **Connection Monitor** or `Test-NetConnection` on port 1433.

**Q9. How do you migrate a 2 TB on-prem SQL Server to Azure with near-zero downtime?**
**A:** First **assess** with the Azure SQL migration extension (Azure Data Studio) or DMA to pick SQL DB vs MI and fix incompatibilities. For **MI**, use the **Managed Instance link** (distributed availability group) or **Log Replay Service/DMS online migration** from backups in Blob Storage, continuously restoring logs until cutover. For SQL Database use DMS online (continuous sync) or transactional replication, then cut over with a short freeze. Prepare **networking** (ExpressRoute/VPN), validate data (row counts/checksums), test application performance, and rehearse the cutover and rollback plan (reverse replication). Cut over DNS or connection strings in a maintenance window.

**Q10. How do you reduce Azure SQL cost without hurting reliability?**
**A:** **Right-size** using metrics (vCores/storage), move dev/test to **serverless with auto-pause**, consolidate many small databases into **elastic pools**, use **Reserved capacity** (1/3 years) and **Azure Hybrid Benefit** for steady production, and use zone redundancy only where the SLO needs it. Reduce **backup storage** costs with appropriate LTR retention and storage redundancy for non-prod (LRS), and review PITR days. Tune queries/indexes before scaling up (cheapest performance gain), and use read replicas/caching instead of upgrading the primary. Tag databases and review cost weekly per team.

**Q11. How do you offload reporting and analytics queries from the primary database?**
**A:** Use **read scale-out** on BC/Hyperscale/Premium: add `ApplicationIntent=ReadOnly` to the connection string so reporting connections land on the built-in readable secondary at no extra cost. For heavier or isolated reads use **Hyperscale named replicas** (own compute, scale independently) or **active geo-replication secondaries**. For analytical workloads replicate to a warehouse/lakehouse (**Fabric mirroring, Synapse Link, or Data Factory**) instead of hitting OLTP. Remember the secondary is **eventually consistent** (slight lag), so do not use it for read-after-write flows.

**Q12. How do you manage schema changes and operate Azure SQL in CI/CD?**
**A:** Treat the database as code: **SQL projects (DACPAC) with `SqlPackage`** or migration tools (Flyway, Liquibase, EF Core migrations) run from the pipeline with an identity that has **only the needed rights** (not server admin), after a **what-if/drift report**. Use **expand/contract** (backward-compatible) changes so the app and database can deploy independently with zero downtime, take a **PITR marker** before risky releases, and test migrations on a restored copy of production. Infrastructure (servers, pools, firewall, failover groups) lives in Bicep/Terraform, with **maintenance windows**, alerts (CPU, storage, deadlocks, failed connections) and runbooks for failover and restore.
