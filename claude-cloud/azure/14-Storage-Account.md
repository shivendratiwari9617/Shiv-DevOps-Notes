# 14. Azure Storage Account

## Main Service – Azure Storage Account
A Storage Account is the top-level **namespace and management boundary** for Azure's durable, highly available storage services: **Blob** (object), **Data Lake Storage Gen2** (hierarchical blob), **Files** (SMB/NFS shares), **Queues** and **Tables**. It provides a unique endpoint per service (`<account>.blob.core.windows.net`), a chosen **redundancy** level, **encryption at rest** by default, and shared **network and identity controls**. It is one of the most widely used building blocks: application data, backups, logs, data lakes, Terraform state, static sites and file shares. Production design is mostly about **redundancy, access control (Entra ID, not keys), network isolation, data protection and cost tiering**.

---

## Entities and Sub-Entities

### 1. Account Type, Name and Endpoints
- **Standard general-purpose v2 (GPv2)**: the default for most workloads (blob, files, queues, tables). **Premium** accounts: **block blobs** (low latency, high transaction rates), **file shares** (SSD, SMB/NFS) and **page blobs**.
- The name is **globally unique, 3–24 lowercase letters and digits**, and it forms DNS names (`.blob`, `.dfs`, `.file`, `.queue`, `.table`, `.web`). Region and many settings (HNS, some redundancy changes) are hard to change later.
- **Hierarchical namespace (HNS)** turns the account into **Data Lake Storage Gen2**: real directories, **POSIX-style ACLs**, atomic rename, `abfss://` access for analytics (Databricks, Synapse, Fabric). It must be chosen **at creation**.

### 2. Redundancy Options
- **LRS**: 3 copies in one datacenter (11 nines). **ZRS**: 3 copies across 3 availability zones (survives a zone loss). **GRS**: LRS plus async copy to the **paired region**. **GZRS**: ZRS in the primary plus async copy to the secondary (the usual production choice for critical data).
- **RA-GRS / RA-GZRS**: the secondary endpoint (`-secondary`) is **readable** at all times. Geo-replication is **asynchronous** (RPO is typically under 15 minutes, with no SLA), so an account failover can **lose recent writes**.
- **Customer-managed account failover** promotes the secondary to primary. The account then becomes LRS in the new region, so you must reconfigure geo-redundancy.

### 3. Blob Storage: Containers and Blobs
- **Container** (flat grouping with an access level) → **blobs**: **block** (files, up to ~190 TiB), **append** (logs), **page** (random access, legacy disks). Blobs have **metadata**, system properties, **index tags** (queryable key/value pairs), **snapshots**, **versions** and **leases** (exclusive lock, used by Terraform state).
- Feature set: **static website** (`$web`), **SFTP** and **NFS 3.0** support (HNS), **blob inventory** reports, **Event Grid events** (`BlobCreated`), **object replication** (async copy between accounts/regions, requires versioning), and **change feed**.

### 4. Access Tiers and Lifecycle Management
- **Hot** (frequent access), **Cool** (≥ 30 days), **Cold** (≥ 90 days), **Archive** (≥ 180 days, **offline**, needs **rehydration** that takes hours). Tiers differ in storage cost vs access/transaction cost, and **early deletion fees** apply when you move or delete before the minimum days.
- **Lifecycle management policy**: JSON rules (filters by prefix/blob type/tags; conditions on days since **modification, creation or last access**) that **tier or delete** blobs, snapshots and versions automatically. Enable **last access time tracking** for access-based rules.

### 5. Azure Files and File Sync
- **File shares** (SMB 3.x, NFS 4.1 on Premium) with **tiers** (Premium SSD, Transaction optimized, Hot, Cool), **snapshots**, up to 100 TiB per share, and **identity-based auth** over SMB (AD DS, Entra Domain Services, Entra Kerberos). **Azure Backup** protects shares.
- **Azure File Sync** caches shares on Windows Servers on-prem (cloud tiering). Used for lift-and-shift file servers and shared storage for AKS/VMs (Azure Files CSI, note #9).

### 6. Queues and Tables
- **Queue Storage**: simple message queue (messages up to 64 KB, configurable TTL, visibility timeout, at-least-once, billions of messages). Use Service Bus when you need ordering, sessions, topics or DLQ features.
- **Table Storage**: schemaless NoSQL key-attribute store addressed by **PartitionKey + RowKey** (cheap, simple). Cosmos DB Table API for global distribution and SLAs.

### 7. Authorization and Authentication
- **Microsoft Entra ID + RBAC data roles** (**Storage Blob Data Reader/Contributor/Owner**, Queue/Table/File data roles) is the recommended model, with **ABAC conditions** (e.g., by blob index tag or container). Managed identities need no secrets.
- **Shared Key** (account access keys) gives full control of the account: **disable it** (`allowSharedKeyAccess=false`). **SAS tokens**: **user delegation SAS** (signed with Entra credentials, can be revoked and short-lived, the best form), service SAS and account SAS (signed with the key), with **stored access policies** for revocation. **Anonymous public access** should be disabled at the account level.

### 8. Network Security
- **Storage firewall**: public access enabled for all, **selected VNets/IPs**, or **disabled**. **Service endpoints** (subnet-level) and **Private Endpoints per sub-resource** (`blob`, `dfs`, `file`, `queue`, `table`, `web`), with **Private DNS zones** (`privatelink.blob.core.windows.net`, `privatelink.dfs...`) as covered in notes #3 and #5.
- **Resource instance rules / trusted service exceptions** let selected Azure services in (Backup, Event Grid, specific resources). **Minimum TLS 1.2**, **secure transfer required**, and **Network Security Perimeter** for PaaS-level perimeters.

### 9. Data Protection
- **Soft delete** (blobs, containers, file shares: recover for 1–365 days), **blob versioning** (every overwrite keeps the old version), **change feed**, and **point-in-time restore** for block blobs (needs soft delete, versioning and change feed).
- **Immutability (WORM)**: **time-based retention** and **legal hold** at container or version level, with **locked** policies for SEC 17a-4 / compliance. A **resource lock (CanNotDelete)** on the account stops accidental deletion of the whole account. **Azure Backup** (vaulted backups) and **object replication** add recovery and isolation.

### 10. Encryption
- **Server-side encryption (AES-256)** is always on, with **Microsoft-managed keys** by default or **customer-managed keys** in Key Vault/Managed HSM (via a managed identity, with key rotation). **Encryption scopes** use different keys per container or blob, and **infrastructure encryption** adds a second layer.
- **Encryption in transit**: HTTPS/SMB encryption, minimum TLS version enforced.

### 11. Data Movement Tools
- **AzCopy** (fast parallel copy/sync, supports Entra login and server-to-server copy), **Storage Explorer**, **Azure Storage Mover** (migration service), **Azure Data Box** (offline bulk transfer), **Azure Import/Export**, **Data Factory/Synapse** pipelines, **object replication** and **blob inventory** for audits.

### 12. Monitoring, Governance and Defender
- **Metrics** (Availability, Transactions, Success E2E latency, Used capacity, Ingress/Egress), **Diagnostic settings → Log Analytics/Storage/Event Hubs** for resource logs (`StorageRead/Write/Delete`, with the authentication type and caller IP), **Storage Insights**, and alerts on throttling (`ServerBusy`) and latency.
- **Microsoft Defender for Storage**: threat detection (anomalous access, data exfiltration), **malware scanning** on upload and sensitive-data classification. **Azure Policy** to enforce `allowBlobPublicAccess=false`, TLS 1.2, private endpoints and CMK, and Resource Graph to find non-compliant accounts.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you choose storage account type and redundancy for different data?**
**A:** Start from **RPO/RTO and compliance**. Critical production data → **GZRS** (zone failure protected, plus a paired-region copy, **RA-GZRS** if the app needs read-only access during a regional outage). Zone-resilient data where data residency prevents geo-copy → **ZRS**. Non-critical, re-creatable data (logs, build caches, dev) → **LRS**. Use **GPv2 Standard** for most things, **Premium block blob** for low-latency/high-transaction workloads (AI features, ML datasets), **Premium file shares** for databases and shared app storage, and **HNS (ADLS Gen2)** for analytics. Remember that geo-replication is async, so the answer to "can we lose data?" is "up to the last ~15 min on failover".

**Q2. How do you create a secure storage account from the Portal? Step by step.**
**A:** Search **"Storage accounts" → + Create**. **Basics**: Subscription, RG, unique **Name**, Region, **Performance: Standard**, **Redundancy: GZRS**, and **Primary service** (or enable **HNS** in Advanced for data lake). **Advanced**: **Require secure transfer** on, **Minimum TLS 1.2**, **untick** *Allow enabling anonymous access* and *Enable storage account key access*, tick *Default to Microsoft Entra authorization in the Azure portal*. **Networking**: **Public network access: Disabled** (or selected networks) and **+ Add private endpoint** (sub-resource `blob`, integrate with Private DNS). **Data protection**: enable **soft delete (7–30 days)** for blobs/containers, **versioning**, **change feed**. **Encryption**: CMK if required → **Review + create → Create**. Add a **CanNotDelete lock** afterwards.

**Q3. Entra ID vs SAS vs account keys: how do you grant access securely? Show a SAS generation.**
**A:** **Entra ID + RBAC** for apps and people (managed identity, `Storage Blob Data Contributor`), because it is auditable and revocable, with no secrets. **Disable shared key access** and anonymous access. Use a **user delegation SAS** only for delegating limited access to external parties or browsers. To create one: open the **container → Shared access tokens** (or **Security + networking → Shared access signature** for account SAS) → **Signing method: User delegation key** → choose **Permissions** (Read/List), **Start/Expiry** (short, hours), **Allowed IP addresses**, **HTTPS only** → **Generate SAS token and URL**. Keep expiry short and use a stored access policy where you need revocation.

**Q4. How do you make a storage account private and reachable from AKS, on-prem and Azure services?**
**A:** Create **Private Endpoints** for each used sub-resource (`blob`, `dfs`, `file`...) in the hub or spoke, and link the **Private DNS zones** (`privatelink.blob.core.windows.net`) to every VNet that needs resolution, with **conditional forwarding** from on-prem to the Private Resolver (note #5). Set **public network access: Disabled**. For Azure services that cannot use private endpoints, allow **trusted service exceptions** or **resource instance rules** (a specific Backup vault, Event Grid or Synapse workspace). Use **Azure Policy** to deny public access on all new accounts. Troubleshoot with `nslookup account.blob.core.windows.net` (it must return a private IP).

**Q5. How do you protect against accidental deletion, corruption and ransomware? Step by step.**
**A:** Layer the controls. Open **Storage account → Data management → Data protection**: enable **Soft delete for blobs and containers** (e.g., 30 days), **Enable versioning**, **Enable blob change feed** and **Point-in-time restore** (e.g., 14 days) → **Save**. For regulated or backup data set **immutability**: **Container → Access policy → + Add policy → Time-based retention (e.g., 365 days) → Save → Lock policy**. Add a **CanNotDelete resource lock**, restrict `delete` and `Microsoft.Storage/*/write` with RBAC/PIM, use **object replication** to a separate subscription account, and monitor for mass deletions. Test restores regularly.

**Q6. How do you cut storage cost with tiers and lifecycle policies? Step by step.**
**A:** Open **Storage account → Data management → Lifecycle management → + Add a rule**: name, **Rule scope: Limit blobs with filters** (prefix `logs/`), **Blob type: Block blobs**, **Subtype: Base blobs, versions** → **Base blobs** tab: *last modified > 30 days → Move to cool*, *> 90 days → Move to cold*, *> 365 days → Move to archive*, *> 2,555 days → Delete* → **Add**. Remember the **early deletion penalties**, the **archive rehydration time** (hours, Standard or High priority) and higher read costs in cool/cold tiers. Use **last access time tracking** for access-based rules, **blob inventory** to analyze what is stored, and **reserved capacity** for predictable volumes.

**Q7. Your app gets `503 ServerBusy` or slow throughput from Blob Storage. What do you do?**
**A:** It is **throttling** from the account or partition scalability targets. Check metrics (**Transactions by `ResponseType`, E2E latency, Availability**) and diagnostic logs for hot prefixes. Fixes: **retry with exponential backoff** (SDK defaults), **spread load across different blob name prefixes** and containers, use **larger blocks and parallelism** (AzCopy tuning `AZCOPY_CONCURRENCY_VALUE`), cache or CDN/Front Door for read-heavy content, split into **multiple storage accounts** if you hit account limits, and move latency-critical or high-IOPS workloads to **Premium block blob**. Keep the client in the same region to cut latency and egress.

**Q8. How do you use a storage account as a secure Terraform remote state backend?**
**A:** Create a dedicated account in a platform subscription (GZRS or ZRS) with **a private endpoint, no public access, shared key disabled**, a **`tfstate` container**, **blob versioning + soft delete + immutability or lock** to recover from corrupt or deleted state. Configure the backend `azurerm` with `use_azuread_auth = true` (or OIDC `use_oidc = true` in CI), and give the pipeline identity `Storage Blob Data Contributor` on that container only. **State locking uses blob leases** automatically. Separate state per environment/stack, and restrict who can read it (state may contain secrets). Back it up through object replication.

**Q9. How do you perform a regional failover for a GRS/GZRS account, and what are the consequences?**
**A:** Open **Storage account → Data management → Redundancy → Prepare for failover** (or `az storage account failover`), confirm the warning, and wait (about an hour). The secondary becomes the **new primary**, DNS endpoints remain the same, and the account becomes **LRS** in the new region (re-enable geo-redundancy afterwards, which takes time to resync). **Consequences**: unreplicated writes (the "last sync time" gap) are **lost**, and it is an account-wide, disruptive action, so use it for a real regional outage only. Build apps to read from RA-GZRS secondary during outages and test the runbook. Microsoft-managed failover happens only in rare disasters.

**Q10. Blob vs Files vs Managed Disks vs NetApp Files: how do you choose?**
**A:** **Blob**: unstructured objects at massive scale (media, backups, logs, data lake), HTTP/SDK access, tiering. **Azure Files**: **shared file system** (SMB/NFS) for lift-and-shift apps, home directories and AKS RWX volumes. **Managed Disks**: block storage attached to **one VM** (OS and database data disks, low latency). **Azure NetApp Files**: enterprise NFS/SMB with very high performance and low latency (SAP, HPC, databases) at higher cost. Choosing correctly shows an understanding of access protocol, latency, sharing and price.

**Q11. How do you migrate 200 TB from on-prem or another cloud into Azure Storage?**
**A:** Size the network first. If bandwidth allows (ExpressRoute or good internet), use **AzCopy** (`azcopy copy/sync` with SAS or Entra login, parallelism tuned, resumable) or **Azure Storage Mover** for managed jobs and Data Factory for scheduled or transformation-heavy copies. If the transfer would take too long, use **Azure Data Box** (offline appliance, ordered in the Portal under **Data Box**). For continuous replication from S3 use AzCopy server-to-server or Data Factory. Validate with checksums/inventory, do a final delta sync at cutover, and keep the source until validated.

**Q12. How do you audit and govern thousands of storage accounts?**
**A:** **Azure Policy** at the management group: deny `allowBlobPublicAccess`, require **TLS 1.2**, **HTTPS only**, **private endpoints** or disabled public network access, **shared key access disabled**, and diagnostic settings (DeployIfNotExists to Log Analytics). Use **Azure Resource Graph** for inventory (`resources | where type =~ 'microsoft.storage/storageaccounts' | where properties.allowBlobPublicAccess == true`), **Defender for Storage** for malware and anomaly alerts, resource logs for who-accessed-what (auth type, caller IP), and **tags + Cost Analysis** for chargeback. Review SAS usage (alert on account-key authentication in logs) and rotate/disable keys.
