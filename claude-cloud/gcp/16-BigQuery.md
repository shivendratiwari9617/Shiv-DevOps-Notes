# 16. BigQuery

## Main Service – BigQuery
BigQuery is Google's **serverless, petabyte-scale data warehouse**. It **separates storage and compute**: data is stored in **Capacitor columnar format on Colossus**, and queries run on **Dremel**, a massively parallel execution engine that spreads work across thousands of **slots** over Google's **Jupiter** petabit network. There are no servers or indexes to manage. You pay for **storage + compute (on-demand bytes scanned, or capacity slots through Editions)**. Built-in features include **streaming ingestion, BigQuery ML, BI Engine, federated queries, data governance and Omni** (multicloud).

---

## Entities and Sub-Entities

### 1. Project (Compute vs Storage Project)
- The **query (compute) project** is billed for the job/slots. The **storage project** owns the datasets and is billed for storage. They can be different, a common product-company pattern (central data project, team compute projects).

### 2. Dataset
- A top-level container of tables/views/routines/models in a **location (region or multi-region `US`/`EU`)** that **cannot be changed**. Queries can't join datasets across locations (copy or replicate data first).
- The unit of **access control** (dataset IAM), **default table expiration**, **default CMEK**, **time travel window (2–7 days)** and **storage billing model (logical vs physical/compressed)**.
- **Cross-region dataset replication**: a managed secondary replica for DR and read locality.

### 3. Tables
- **Native (managed) tables**: columnar storage with a schema (nested/repeated `STRUCT`/`ARRAY` fields, which **denormalize** data and avoid joins).
- **External tables**: query data in **GCS (Parquet/ORC/Avro/CSV/JSON)**, Bigtable or Drive without loading it. **BigLake tables** add fine-grained security and caching over open formats (**Apache Iceberg**).
- **Table snapshots** (read-only, point-in-time, cheap; only stores deltas) and **table clones** (writable, copy-on-write).
- **Time travel** (query `FOR SYSTEM_TIME AS OF` up to 7 days back) + **fail-safe** (7 more days, recoverable only through support).

### 4. Partitioning
- Splits a table into **segments** so queries **scan only the relevant partitions (partition pruning)**, cutting cost and latency.
- **Time-unit column** (DATE/TIMESTAMP/DATETIME by hour/day/month/year), **ingestion time** (`_PARTITIONTIME`), **integer range**. Limit: **10,000 partitions per table**.
- **`require_partition_filter = true`**: forces queries to filter on the partition column. This **prevents accidental full-table scans** that can cost thousands of dollars.
- **Partition expiration**: automatically deletes old partitions (data retention).

### 5. Clustering
- **Sorts data within partitions** by up to **4 columns** (e.g., `customer_id, country`). Filters and aggregations on those columns **skip blocks (block pruning)**.
- BigQuery **re-clusters automatically** in the background for free. Best for **high-cardinality filter columns**. Use together with partitioning.

### 6. Views
- **Logical view**: a saved SQL query, executed every time it's read. **Authorized view**: lets users query a view **without access to the underlying tables** (row/column sharing across datasets).
- **Materialized view**: precomputed and **incrementally refreshed** results. BigQuery **automatically rewrites queries** to use them. Great for repeated dashboard aggregates.
- **Authorized datasets / authorized routines**: share all views in a dataset, or UDFs/procedures, without exposing source data.

### 7. Slots and Compute Pricing
- **Slot**: a unit of compute (CPU, RAM, network) used during query execution. Queries are broken into **stages** that run in parallel across slots, with a **shuffle** tier between stages.
- **On-demand pricing**: billed **per TiB scanned** (first 1 TiB/month free), with a fair-share pool of up to ~2,000 slots per project. Simple, but **costs are unpredictable** at scale.
- **Capacity pricing (BigQuery Editions: Standard / Enterprise / Enterprise Plus)**: pay for **slot-hours** with **autoscaling** (baseline + max slots) and **commitments (1/3-year)** for discounts. Enterprise adds features like BigQuery ML, BI Engine, CMEK, VPC-SC and Omni.

### 8. Reservations, Commitments and Assignments
- **Reservation**: a named pool of slots (e.g., `etl`, `bi`, `adhoc`) with a **baseline + autoscale max**. **Idle slot sharing** lets unused capacity be borrowed by other reservations.
- **Assignment**: maps a **project/folder/org** to a reservation with a job type (`QUERY`, `PIPELINE`, `ML_EXTERNAL`, `BACKGROUND`). This **isolates workloads** so ad-hoc queries don't starve ETL or dashboards.
- **Capacity commitment**: a 1- or 3-year slot purchase at a lower price, attached to an admin project.

### 9. Jobs
- Every action runs as a **job**: **query, load, extract (export), copy**. Each job has an ID, location, and statistics (bytes processed, slot-ms, stages).
- **Query priority**: **INTERACTIVE** (runs immediately) vs **BATCH** (queued until slots are free). **Dry run** estimates bytes before you run anything. **Maximum bytes billed** caps a query's cost.
- **INFORMATION_SCHEMA.JOBS**: metadata on every job (user, bytes, slots, cost). The main source for **cost and performance analysis**.

### 10. Data Ingestion
- **Batch load jobs** from GCS (free, using the shared slot pool): Avro/Parquet/ORC recommended (self-describing, fast, compressed).
- **Storage Write API**: high-throughput **streaming ingestion with exactly-once semantics** (committed type), cheaper than the legacy `insertAll` streaming API. Data becomes queryable within seconds.
- **BigQuery Data Transfer Service**: managed scheduled imports (GA4, Google Ads, YouTube, S3, Redshift, Teradata migration, scheduled queries).
- **Pub/Sub BigQuery subscription** (writes messages directly into tables with no pipeline), **Dataflow** (complex streaming ETL), **Datastream** (CDC from MySQL/Postgres/Oracle into BigQuery).

### 11. Security and Governance
- **IAM roles**: `bigquery.dataViewer`, `dataEditor`, `dataOwner`, `jobUser` (run jobs in a project), `user`, `admin`. Assign at **project/dataset/table** level. **Separate `jobUser` (compute) from data access.**
- **Column-level security**: **policy tags** (Data Catalog / Dataplex taxonomy) on PII columns, so only users with `Fine-Grained Reader` can see them. **Dynamic data masking** (hash/nullify/default per role).
- **Row-level security**: **row access policies** (`CREATE ROW ACCESS POLICY ... FILTER USING (region = 'IN')`) by user/group.
- **Encryption**: default or **CMEK**, **VPC-SC** perimeter for exfiltration protection, **Audit logs** (data access logs for BigQuery are on by default).
- **Dataplex / Data Catalog**: discovery, lineage, data quality and governance of BigQuery assets.

### 12. Advanced Features
- **BI Engine**: in-memory acceleration for BI dashboards (Looker/Looker Studio) with sub-second responses.
- **BigQuery ML**: train and serve ML models with **SQL** (`CREATE MODEL`: linear/logistic regression, XGBoost, ARIMA_PLUS forecasting, K-means, imported TensorFlow/ONNX, remote Vertex AI/Gemini models).
- **Federated queries**: query **Cloud SQL/Spanner/AlloyDB** live through `EXTERNAL_QUERY`. **BigQuery Omni**: query data in **AWS S3/Azure** in place.
- **Scheduled queries**, **routines (UDFs in SQL/JavaScript, stored procedures)**, **search indexes**, **vector search** and **continuous queries** (real-time SQL on streams).
- **Analytics Hub**: secure **data sharing/exchange** across orgs without copying data.

### 13. Storage Pricing
- **Active storage** (modified in the last 90 days) vs **long-term storage** (unchanged for 90 days, automatically **~50% cheaper**, with no performance difference).
- **Logical vs physical (compressed) storage billing** per dataset. Physical billing is often **cheaper for highly compressible data**, but it includes time travel/fail-safe bytes.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a dataset and a partitioned, clustered table from the Console? Step by step.**
**A:** ☰ **BigQuery → BigQuery Studio** → in the **Explorer**, click ⋮ next to the project → **Create dataset** → **Dataset ID**, **Location type: Region** (`asia-south1`), set **default table expiration** and **encryption (CMEK)** if needed → **CREATE DATASET**. Then ⋮ on the dataset → **Create table** → **Source** (Empty/GCS/Upload) → table name → **Schema** (Edit as text or auto-detect) → **Partitioning: Partition by field** `event_date` (DAY), check **Require WHERE clause to query data** → **Clustering order**: `customer_id, country` → **CREATE TABLE**.

**Q2. A single analyst query cost $5,000. How do you prevent it from happening again?**
**A:** **Technical guardrails**: `require_partition_filter` on large tables, **custom quotas** (query usage per day per user/project, ☰ **IAM & Admin → Quotas**), **maximum bytes billed** defaults in tools, and train people to use **dry runs** and **table previews instead of `SELECT *`**. **Structural fixes**: move from on-demand to **Editions reservations** (cost capped by slot max), put ad-hoc users in a **separate reservation with autoscale limits**, and add **materialized views/aggregated tables** for common questions. **Monitoring**: alert from **INFORMATION_SCHEMA.JOBS** on expensive queries, and publish a weekly cost-by-user report.

**Q3. On-demand vs Editions (capacity) pricing – how do you decide?**
**A:** **On-demand** ($/TiB scanned): good for **small or spiky usage** and early-stage teams, but you can't predict costs, and heavy scanners get expensive. **Editions** (slot-hours with autoscaling + commitments): **predictable cost**, better for **steady heavy workloads**, with workload isolation and Enterprise features (CMEK, VPC-SC, BQML). Approach: analyze **`total_slot_ms`** in INFORMATION_SCHEMA.JOBS to estimate the needed baseline slots. If the slot cost is lower than the on-demand bill, move steady ETL/BI to **reservations with a baseline + autoscale**, and keep sandbox projects on-demand with quotas.

**Q4. How do you optimize a slow and expensive BigQuery query?**
**A:** 1) **Select only the needed columns** (columnar storage, so `SELECT *` scans everything). 2) **Filter on partition and cluster columns** early. 3) **Reduce data before JOINs** (filter/aggregate in CTEs) and put the **largest table first**. Avoid **cross joins / exploding joins**. 4) Use **approximate functions** (`APPROX_COUNT_DISTINCT`). 5) Use **materialized views/BI Engine** for repeated queries. 6) Check the **Execution details** tab (slot time, shuffle bytes, skew) and fix **data skew** (hot keys). 7) Prefer **nested/repeated fields** over joins for denormalized data.

**Q5. How do you implement PII protection so analysts can't see emails/phone numbers but the fraud team can?**
**A:** Create a **policy tag taxonomy** (☰ **Dataplex/Data Catalog → Policy tags → CREATE TAXONOMY** → tags like `PII_High`) and **enable access control**. Attach the tags to the `email`/`phone` columns (table → **Schema → EDIT SCHEMA → ADD POLICY TAG**). Grant **`Fine-Grained Reader`** on the tag only to the **fraud group**. Set up **dynamic data masking** rules (e.g., SHA256 for analysts). Add **row access policies** for region-based access. Audit with Data Access logs, and use **VPC-SC** to prevent exfiltration.

**Q6. How do you ingest real-time events (100K events/s) into BigQuery?**
**A:** **Simple path**: Pub/Sub → **BigQuery subscription** (writes directly with schema mapping, no code). **Transform path**: Pub/Sub → **Dataflow (streaming, windowing, dedup, enrichment)** → **Storage Write API** (exactly-once, high throughput, cheaper than legacy streaming). Target a **time-partitioned + clustered** table and handle **schema evolution** (add nullable columns). Monitor **Pub/Sub backlog/oldest unacked message age** and Dataflow lag. For CDC from operational DBs, use **Datastream**.

**Q7. How do you prevent ad-hoc analyst queries from slowing down production ETL and dashboards?**
**A:** Use **workload isolation with reservations**: create `etl` (baseline 500 slots), `bi` (baseline 200 + BI Engine) and `adhoc` (baseline 0, **autoscale max 300**) reservations. **Assign** the ETL project to `etl`, Looker's project to `bi`, and analyst projects to `adhoc`. **Idle slot sharing** lets unused capacity flow where it's needed, while baselines guarantee SLOs for critical pipelines. Run low-priority jobs as **BATCH priority**. Monitor slot utilization and queueing per reservation.

**Q8. Someone ran `DELETE` without a WHERE clause on a production table. How do you recover?**
**A:** Use **time travel**: `CREATE TABLE ds.orders_restored AS SELECT * FROM ds.orders FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR);`. Check it, then swap or `INSERT` it back. If the table was **dropped**, restore it with `bq cp ds.orders@<epoch_ms> ds.orders` within the time travel window (up to 7 days). After that, there is **fail-safe** (7 days, through support). **Prevention**: least-privilege `dataEditor`, **scheduled table snapshots** for critical tables, separate prod/analyst projects, and IAM Deny policies for `tables.delete` on key datasets.

**Q9. How do you design a BigQuery data platform for a product company with many teams (data mesh)?**
**A:** Use **separate projects per domain** (storage) with **datasets per layer**: `raw` → `staging` → `curated` (gold). Run compute in team projects assigned to **reservations**. Share data through **authorized views/datasets** or **Analytics Hub** listings, and govern it with **Dataplex** (catalog, lineage, data quality scans, policy tags). Ingestion: **Datastream/Pub/Sub/DTS**. Transformations: **Dataform/dbt** in CI with tests. Cost visibility through **labels on jobs** and INFORMATION_SCHEMA. Use **VPC-SC around sensitive datasets**. Data contracts and SLAs per domain.

**Q10. How do you monitor BigQuery cost and performance as an SRE/FinOps owner?**
**A:** Query **`region-xx.INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION`** for **bytes billed, total_slot_ms, top users/queries, failed jobs and queue time**. Build a **Looker Studio cost dashboard**. Use the **Billing export to BigQuery** with job/dataset **labels** for chargeback. Use **Cloud Monitoring metrics** (slots allocated/used per reservation, query execution times) with alerts on **slot saturation** and expensive queries. Review **recommendations** (partitioning/clustering suggestions, materialized view candidates) and the **storage billing model** regularly.
