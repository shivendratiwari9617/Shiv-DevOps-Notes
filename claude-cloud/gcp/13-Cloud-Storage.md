# 13. Cloud Storage (GCS)

## Main Service – Cloud Storage
Cloud Storage is GCP's **globally available object storage** for unstructured data. It stores immutable **objects** in **buckets** behind a **single unified API** (JSON/XML, S3-interoperable), with **11 nines (99.999999999%) annual durability** through erasure coding across zones or regions. It offers **strong global consistency** (read-after-write, list-after-write) for all operations. Storage classes and **location types** (region, dual-region, multi-region) balance cost, latency and availability. It is the backbone for data lakes, backups, static assets, ML datasets, logs and Terraform state.

---

## Entities and Sub-Entities

### 1. Bucket
- A **globally uniquely named container** for objects, belonging to one project. It is created with a **location** and **default storage class**, and the **location cannot be changed** after creation (you must copy data to migrate).
- It is the unit of **IAM, lifecycle, versioning, retention, encryption, logging and public access prevention**. Naming: use DNS-compliant names and **avoid sensitive info**, because names are publicly discoverable.

### 2. Objects
- **Immutable** blobs (up to **5 TiB** each) identified by a **name** (a flat namespace; `/` only simulates folders) plus a **generation number** (changes on each overwrite) and a **metageneration** (changes on metadata updates).
- **Object metadata**: `Content-Type`, `Cache-Control`, `Content-Encoding`, custom metadata (`x-goog-meta-*`), CRC32C/MD5 hashes for integrity checks.
- **Preconditions** (`ifGenerationMatch`): optimistic concurrency control that prevents race-condition overwrites. `ifGenerationMatch=0` means **create only if the object doesn't exist**.

### 3. Hierarchical Namespace (HNS)
- An optional bucket mode with **real folders** (atomic folder rename/move, folder-level operations). Faster for **analytics/AI workloads** (Hadoop/Spark, checkpoints). It must be enabled at bucket creation.

### 4. Location Types
- **Region** (e.g., `asia-south1`): lowest latency for compute in the same region and the cheapest. Data is replicated across zones in that region.
- **Dual-region** (e.g., `asia1` = Mumbai + Delhi, or custom pairs): **geo-redundant** with an RPO of zero for metadata. **Turbo replication** gives an **RPO of 15 min** for object data (SLA-backed). Good for **DR and active-active analytics**.
- **Multi-region** (`US`, `EU`, `ASIA`): highest availability across a large geography, good for content serving. You can't control the exact regions.

### 5. Storage Classes
- **Standard**: hot, frequently accessed data. No minimum storage duration and no retrieval fee.
- **Nearline** (30-day minimum): accessed about **once a month** (backups). **Coldline** (90-day minimum): about **once a quarter** (DR). **Archive** (365-day minimum): **less than once a year** (compliance archives). Lower storage cost, but **retrieval fees and early deletion charges** apply.
- **All classes give millisecond access latency** (unlike tape-style archives). The class is set **per object**, with a bucket default.
- **Autoclass**: **automatically moves objects** between classes based on access patterns (no retrieval or early deletion fees). Good for unpredictable access.

### 6. Access Control
- **Uniform bucket-level access (UBLA)**: **IAM only**, ACLs disabled. The **recommended default** (enforce with org policy `storage.uniformBucketLevelAccess`).
- **IAM roles**: `roles/storage.objectViewer`, `objectCreator`, `objectUser`, `objectAdmin`, `storage.admin`. Grant at **bucket level** (or project level for broad access). **IAM Conditions** can restrict by **object prefix** (`resource.name.startsWith(...)`).
- **ACLs (fine-grained, legacy)**: per-object permissions. Hard to audit and error-prone, so avoid them.
- **Public Access Prevention (PAP)**: blocks `allUsers`/`allAuthenticatedUsers` on the bucket. Enforce it org-wide with `storage.publicAccessPrevention`.

### 7. Signed URLs and Signed Policy Documents
- **Signed URL**: **time-limited access** (max 7 days with V4 signing) to a specific object for users without Google credentials, e.g. direct browser upload or download. Signed by an SA (use **`signBlob` through IAM Credentials**, not keys).
- **Signed POST policy document**: controls browser **HTML form uploads** with conditions (content-type, size limits, key prefix).

### 8. Object Versioning and Soft Delete
- **Object Versioning**: keeps **noncurrent versions** when objects are overwritten or deleted. Restore by copying an old generation. Use it with lifecycle rules to **limit the number of noncurrent versions** (cost control).
- **Soft delete** (default 7 days, configurable up to 90): deleted objects can be restored during the retention window, which protects against accidental deletion and ransomware even without versioning.

### 9. Lifecycle Management
- Rules with **conditions** (`age`, `createdBefore`, `numNewerVersions`, `isLive`, `matchesStorageClass`, `matchesPrefix/Suffix`, `daysSinceNoncurrentTime`) and **actions**: `SetStorageClass`, `Delete`, `AbortIncompleteMultipartUpload`.
- Example: Standard → Nearline at 30d → Coldline at 90d → **delete at 365d**, and **delete noncurrent versions after 30 days**. This is the main cost-optimization lever.

### 10. Retention Policies and Holds (WORM)
- **Bucket retention policy**: objects **cannot be deleted or overwritten** until they reach the retention period. **Bucket Lock** makes the policy **permanent and irreversible**, for regulatory compliance (SEC 17a-4, FINRA, HIPAA).
- **Object Retention Lock**: per-object retention configuration. **Holds**: an **event-based hold** (retention starts on an event, e.g. account closure) or a **temporary hold** (legal hold during litigation).

### 11. Encryption
- **Google-managed encryption** (AES-256, on by default). **CMEK** (Cloud KMS keys you control: rotation, disable/destroy, audit; enforce with org policy `gcp.restrictNonCmekServices`). **CSEK** (you supply the key per request; Google doesn't store it, and if you lose the key you lose the data).

### 12. Data Transfer and Performance
- **gcloud storage** (the fast successor to `gsutil`, with parallel composite uploads). **Resumable uploads** for large or unreliable transfers. **Parallel composite uploads** for multi-GB objects.
- **Storage Transfer Service**: managed, scheduled transfers from **AWS S3/Azure/HTTP/on-prem (agents)/GCS** with integrity checks. **Transfer Appliance**: offline physical shipping for petabytes.
- **Request rate**: each bucket starts at about **1,000 writes/s and 5,000 reads/s** and **scales automatically** (ramp up gradually and avoid **sequential object name prefixes** like timestamps for hot write paths).
- **Anywhere Cache**: an SSD-backed zonal read cache co-located with compute, for **AI/ML training and analytics** read throughput (lower latency, no multi-region egress).

### 13. Event Notifications
- **Pub/Sub notifications**: object finalize/delete/archive/metadataUpdate events published to a topic. Used to trigger pipelines (Eventarc → Cloud Run/Functions, Dataflow).

### 14. Monitoring, Logging and Insights
- **Cloud Audit Logs**: Admin Activity (bucket config/IAM changes) is always on. **Data Access logs** (object reads/writes) must be **enabled explicitly** for sensitive buckets (they cost money at volume).
- **Storage Insights / Storage Intelligence**: inventory reports and a **dataset view in BigQuery** for analyzing storage usage, public access, and lifecycle opportunities at scale.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a secure GCS bucket from the Console? Step by step.**
**A:** ☰ **Cloud Storage → Buckets** → **+ CREATE**. **Name** (globally unique) → **CONTINUE**. **Location type: Region** (`asia-south1`) or **Dual-region** for DR → **CONTINUE**. **Storage class: Standard** (or **Autoclass**) → **CONTINUE**. **Access control**: check **Enforce public access prevention**, choose **Uniform** → **CONTINUE**. **Protect object data**: **Soft delete** (7–30 days), **Object versioning** (+ max noncurrent versions), optionally a **Retention policy**. **Data encryption: Cloud KMS key (CMEK)** if required → **CREATE**. Then grant IAM on the bucket: **PERMISSIONS → GRANT ACCESS**.

**Q2. How do you set up a lifecycle policy to cut storage cost?**
**A:** Bucket → **LIFECYCLE** tab → **+ ADD A RULE**. **Select an action: Set storage class to Nearline** → **CONTINUE** → **Select object conditions: Age = 30 days** (optionally a prefix like `logs/`) → **CREATE**. Add more rules: **Coldline at 90 days**, **Delete at 365 days**, **Delete noncurrent versions** with **Days since becoming noncurrent = 30**, and **Abort incomplete multipart uploads after 7 days**. Remember the minimum storage durations (Nearline 30d, Coldline 90d, Archive 365d), or early deletion fees apply. Consider **Autoclass** when access patterns are unknown.

**Q3. How do you let users upload files directly from a browser without exposing credentials?**
**A:** The app backend authenticates the user and generates a **V4 signed URL** (`PUT`, short expiry like 15 min, with fixed `Content-Type` and object name like `uploads/{userId}/{uuid}`), signing with an SA through the **IAM `signBlob` API** (keyless). The browser uploads **directly to GCS**, so the backend doesn't carry the bytes. Configure **CORS** on the bucket for your domain. A **GCS finalize event** then triggers a function to **scan/validate** the file (malware, type, size) before moving it to the "clean" bucket.

**Q4. How do you protect critical data (backups/compliance) from accidental or malicious deletion, including ransomware?**
**A:** Use **soft delete** (up to 90 days) + **Object Versioning** + a **retention policy** with **Bucket Lock** (WORM), so even admins can't delete before expiry. Store backups in a **separate project** with **tightly restricted IAM** (no humans with delete rights; break-glass only). Use **CMEK in a separate KMS project**, **VPC-SC perimeters**, and **dual-region** location. Turn on **Data Access audit logs** and alerts on bulk deletes. Test restores regularly.

**Q5. How do you migrate 500 TB from AWS S3 to GCS?**
**A:** Use **Storage Transfer Service** (☰ **Data Transfer → Storage Transfer Service → + CREATE TRANSFER JOB**) → **Source: Amazon S3** (with **federated identity**/role ARN instead of access keys) → **Destination: GCS bucket** → filters/prefixes → **schedule** (one-time bulk + incremental syncs) → options (overwrite rules, preserve metadata, delete settings) → **CREATE**. Plan **egress costs from AWS** and transfer time (use multiple jobs by prefix for parallelism). For limited bandwidth, use **Transfer Appliance**. Validate with checksums, then cut over after a final delta sync.

**Q6. A bucket was accidentally made public. How do you respond and prevent it from happening again?**
**A:** **Respond**: immediately remove `allUsers`/`allAuthenticatedUsers` (bucket → **PERMISSIONS**) and enable **Public Access Prevention**. Review **Data Access logs / LB logs** for what was accessed and assess the exposure (PII → incident process, legal/compliance). **Prevent**: org policy **`storage.publicAccessPrevention` enforced** + **Domain Restricted Sharing** + **UBLA enforcement**. Add **SCC findings/alerts** for public buckets, Terraform policy checks in CI, and a remediation function on `setIamPermissions` audit events. Public content should be served through **LB + Cloud CDN with a backend bucket** or signed URLs.

**Q7. How do you choose between Region, Dual-region and Multi-region?**
**A:** **Region**: data processed by compute in the same region (analytics, GKE apps), lowest cost and latency, and **data residency** compliance. **Dual-region**: **business-critical data needing regional DR** with a known pair of regions (Mumbai+Delhi), **turbo replication (15-min RPO SLA)**, and active-active compute in both regions without egress charges. **Multi-region**: **content serving to wide geographies** and highest availability when exact location doesn't matter. Note that multi-region adds inter-region egress when compute reads from it.

**Q8. Your application gets 429/503 errors writing to GCS at high throughput. How do you fix it?**
**A:** GCS **auto-scales request capacity per key range**, but **sequential names** (timestamps, incrementing IDs) concentrate writes on one shard. Fixes: **randomize or hash object name prefixes** (e.g., `hash(id)[0:4]/...`), **ramp traffic up gradually** (doubling about every 20 min), and use **exponential backoff with jitter** (the client libraries do this). Avoid **frequent overwrites of the same object** (limited to about 1 write per second per object name). For read-heavy ML workloads, add **Anywhere Cache** or GCS FUSE caching.

**Q9. How do you store Terraform state in GCS securely?**
**A:** Create a dedicated **state bucket** in a **separate admin/bootstrap project**. Enable **Object Versioning** (so you can roll back corrupted state), **UBLA + PAP**, and **CMEK**. Restrict IAM to the CI service account (`objectAdmin`) and a break-glass group. Configure `backend "gcs" { bucket = "...", prefix = "env/prod/network" }`. GCS provides **native state locking**. Use separate prefixes or buckets per environment/stack to reduce blast radius, and never commit state to Git (it contains secrets).

**Q10. How do you analyze and optimize storage costs across hundreds of buckets?**
**A:** Turn on **Storage Insights inventory reports / Storage Intelligence dataset** → BigQuery: find **large buckets, old objects, storage class distribution, noncurrent version bloat, and buckets without lifecycle rules**. Use the **billing export** with **labels** (team/env) for chargeback. Actions: apply **lifecycle/Autoclass**, **cap noncurrent versions**, **delete incomplete multipart uploads**, move logs to cheaper classes, and look at **egress patterns** (co-locate compute, use CDN). Use a **Terraform module** that enforces lifecycle defaults on every new bucket.
