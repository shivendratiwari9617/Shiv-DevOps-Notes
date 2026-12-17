# 9. Compute Engine (GCE)

## Main Service – Compute Engine
Compute Engine is GCP's **IaaS service for VMs**. Its KVM-based VMs run on Google's custom infrastructure, with the **Titanium** offload system for networking and storage I/O. Each VM is a **zonal** resource with configurable vCPU/memory, attached **block storage (Persistent Disk/Hyperdisk)**, VPC NICs and an attached **service account** identity. It supports **live migration** during host maintenance (no reboot), per-second billing, **Spot VMs**, GPUs/TPUs, and fleet management through **Instance Templates + Managed Instance Groups** with autoscaling and autohealing.

---

## Entities and Sub-Entities

### 1. VM Instance
- A zonal virtual machine defined by **machine type, boot disk/image, NICs, service account + access scopes, metadata, labels and tags**. Its lifecycle states are PROVISIONING → STAGING → RUNNING → STOPPING → TERMINATED (plus SUSPENDED).
- **Host maintenance policy**: `MIGRATE` (live migration, the default) or `TERMINATE` (required for some GPU VMs). **Automatic restart** brings a crashed VM back up.
- **Deletion protection**: a flag that blocks accidental deletion of critical VMs.

### 2. Machine Families and Types
- **General purpose**: **E2** (cheapest, shared-core options), **N2/N2D/N4** (balanced), **C3/C4** (high performance, Titanium), **T2D/T2A/C4A Axion (Arm)** (scale-out, good price-performance).
- **Compute optimized (C2/C2D/H3)**: high per-core performance for HPC and gaming. **Memory optimized (M1/M2/M3)**: up to 12+ TB RAM for SAP HANA and in-memory DBs.
- **Accelerator optimized (A2/A3/G2)**: NVIDIA GPUs for AI/ML training and inference. **Custom machine types**: choose vCPU/memory yourself, with an optional extended memory ratio.

### 3. Provisioning Models
- **Standard (on-demand)**: per-second billing with automatic **Sustained Use Discounts** on N1/N2 and similar.
- **Spot VMs**: **60–91% cheaper**, but Google can **preempt them at any time with 30s notice**. No max runtime (unlike legacy preemptible, which had 24h). Used for batch, CI runners and stateless fault-tolerant workloads.
- **Committed Use Discounts (CUDs)**: 1- or 3-year **resource-based or spend-based** commitments for up to 57–70% off. Used for steady baseline capacity.
- **Reservations**: guarantee zonal capacity (e.g., GPUs for a launch event). They can be combined with CUDs and shared across projects.

### 4. Boot Disk and Images
- **Public images**: Google-maintained OS images (Debian, Ubuntu, RHEL, Windows, **Container-Optimized OS**) from **image families**, which always point to the latest version.
- **Custom images**: your **golden images** (hardened, agents pre-installed), built with **Packer** or the image import tool and shared across projects. Group them into image families for controlled rollouts.
- **Shielded VM**: **Secure Boot, vTPM, Integrity Monitoring** to guard against rootkits and boot-level malware. **Confidential VM**: encrypts memory in use (AMD SEV/SEV-SNP, Intel TDX).

### 5. Persistent Disk (PD)
- **Network-attached, durable block storage** that is separate from the VM lifecycle and replicated within the zone. **Regional PD** replicates synchronously across **2 zones** for HA failover.
- **Types**: `pd-standard` (HDD), `pd-balanced` (SSD, the default), `pd-ssd` (high IOPS), `pd-extreme`. **Performance scales with disk size and vCPU count.**
- Disks can be **resized online** (grow only, then extend the filesystem). **Multi-writer mode** is limited, and read-only attachment to many VMs is possible.

### 6. Hyperdisk
- Next-gen block storage where **IOPS and throughput are provisioned independently of capacity** (`hyperdisk-balanced`, `-extreme`, `-throughput`, `-ml`). It is the **default for C3/C4/N4 and newer**.
- **Hyperdisk Storage Pools**: buy capacity/performance in bulk and **thin-provision** across many disks, which lowers TCO.

### 7. Local SSD
- **Physically attached NVMe SSDs** with very high IOPS and low latency, but data is **ephemeral**: it is lost when the VM stops or is deleted. Used for caches, scratch space and replicated DB nodes (e.g., Cassandra).

### 8. Snapshots and Machine Images
- **Snapshots**: **incremental, compressed** backups of PDs stored multi-regionally or regionally. Use **snapshot schedules** (resource policies) with retention for automated backups. They can be restored to any zone.
- **Instant snapshots**: fast in-place point-in-time copies for quick rollback before risky changes.
- **Machine images**: capture the **whole VM** (config, metadata, permissions, all disks) for cloning or backup/DR.
- **Backup and DR Service**: centrally managed, application-consistent VM backups with **immutable vaults** (ransomware protection).

### 9. Instance Template
- An **immutable** VM configuration (machine type, image, disks, network, SA, metadata/startup script, labels) used to create VMs and MIGs. Changes mean **creating a new template version**.
- **Regional vs global templates**. Templates are the unit of **rolling updates** in a MIG.

### 10. Managed Instance Group (MIG)
- A group of identical VMs created from a template. Google manages it with **autoscaling, autohealing, rolling updates and multi-zone distribution**.
- **Zonal vs Regional MIG**: regional MIGs spread VMs across **up to 3 zones** for zone-failure resilience (the production default). **Target distribution shape**: EVEN, BALANCED or ANY.
- **Stateful MIG**: keeps per-instance **disks, IPs and metadata** across recreation. Used for databases, Kafka and other stateful apps.
- **Unmanaged instance group**: a collection of different VMs with no autoscaling or autohealing, only for LB grouping.

### 11. Autoscaler
- Scales MIG size between **min and max replicas** based on **CPU utilization, LB serving capacity, Cloud Monitoring metrics (e.g., Pub/Sub backlog)** or **schedules**.
- **Cool-down / initialization period** (wait until the app is warm before using its metrics), **scale-in controls** (limit how many VMs are removed per window), and **predictive autoscaling** (forecasts load from history to scale out ahead of time).

### 12. Autohealing and Updates
- **Autohealing**: a **health check** on the MIG **recreates** instances that fail it. Use an **initial delay** to avoid recreate loops during boot.
- **Rolling update (Update VMs)**: change the template with **maxSurge/maxUnavailable**, **proactive vs opportunistic**, and **canary** (send a target size to a new template version).

### 13. Metadata and Startup Scripts
- **Metadata server** (`169.254.169.254` / `metadata.google.internal`): gives VMs their identity tokens, project/instance attributes and SA credentials.
- **startup-script / shutdown-script**: run at boot or before shutdown (keep it under 90s for best effort). **Avoid secrets in metadata**: use Secret Manager.

### 14. Service Account and Access Scopes
- The VM's identity for calling Google APIs. **Best practice**: use a **dedicated, least-privilege SA** with scope `cloud-platform` and control access through IAM. Avoid the default Compute SA, which has Editor.

### 15. Access and OS Management
- **OS Login**: controls SSH access through **IAM roles** (`roles/compute.osLogin` / `osAdminLogin`) linked to Google identities, with 2FA support. Enforce it with org policy `compute.requireOsLogin`, instead of metadata SSH keys.
- **IAP TCP forwarding**: SSH/RDP to private VMs without public IPs or bastions.
- **VM Manager (OS Config)**: **patch management**, OS inventory and policy-based config across fleets. Combine with the **Ops Agent** for logs and metrics.

### 16. Sole-tenant Nodes and Placement Policies
- **Sole-tenant nodes**: dedicated physical servers for **BYOL licensing** (Windows/SQL Server) and compliance isolation.
- **Placement policies**: **spread** (VMs on different hardware for HA) or **compact** (low-latency placement for HPC/ML clusters).

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a production-ready VM from the Console? Step by step.**
**A:** ☰ **Compute Engine → VM instances** → **+ CREATE INSTANCE**. Enter a **Name**, **Region/Zone**, **Machine configuration** (e.g., `E2/N2` → `n2-standard-4`). **OS and storage** → **CHANGE** → choose the image (or custom golden image), disk type `Balanced`, size → **SELECT**. **Networking** → **Network interfaces**: pick the VPC/subnet, **External IPv4: None**. **Security** → **Service account**: choose the dedicated SA, enable **Shielded VM** options. **Advanced** → add labels/startup script, check **Enable deletion protection** → **CREATE**. Connect with **SSH (IAP)**.

**Q2. How do you create an autoscaled, self-healing MIG from the Console?**
**A:** First, **Instance templates → + CREATE INSTANCE TEMPLATE** (machine, image, no external IP, SA, startup script) → **CREATE**. Then **Compute Engine → Instance groups → + CREATE INSTANCE GROUP** → **New managed instance group (stateless)** → pick the template → **Location: Multiple zones (regional)**. **Autoscaling**: mode **On**, min 3 / max 20, signal **CPU 60%** or **HTTP LB utilization**, initialization period 120s. **Autohealing** → **CREATE A HEALTH CHECK** (`/healthz`), **initial delay 300s**. Set the **named port** for the LB → **CREATE**.

**Q3. How do you deploy a new app version to a MIG with zero downtime?**
**A:** Create a **new instance template** (new image/version). MIG → **UPDATE VMS** → choose the new template. Optionally do a **canary**: add a second template with **Target size 10%** → **Update type: Automatic (proactive)**, **Max surge 3, Max unavailable 0**, **Replacement method: Substitute** → **UPDATE VMS**. With connection draining on the LB backend and health checks, traffic shifts only to healthy new VMs. **Roll back** by updating back to the previous template.

**Q4. A VM is unresponsive and SSH fails. How do you troubleshoot?**
**A:** 1) Check the **Serial port output** (VM details → **Logs → Serial port 1 (console)**) for kernel panics, a full disk or fsck failures. 2) Use the **interactive serial console** (enable `serial-port-enable=TRUE`) for emergency login. 3) Check **Observability/monitoring**: CPU at 100%, memory/OOM, **disk full**. 4) Check **firewall/IAP rules** and the guest OS sshd/OS Login. 5) Last resort: **snapshot → attach the boot disk to a rescue VM** and fix fstab/disk space. Prevention: use the Ops Agent, alerts and immutable MIGs.

**Q5. How do you cut Compute Engine cost by 40% without hurting reliability?**
**A:** 1) Follow **rightsizing recommendations** (Recommender) to shrink over-provisioned VMs. 2) Buy **CUDs** for steady baseline capacity (resource/spend-based). 3) Move **batch/CI/stateless workers to Spot VMs** with checkpointing and MIG retries. 4) Use **autoscaling** and **schedules** (stop dev/test VMs at night). 5) Switch to **E2/Arm (T2A/C4A)** for better price-performance. 6) Delete **idle disks, unattached IPs and old snapshots**. 7) Track it with **billing export + labels** in FinOps reviews.

**Q6. How do you build and manage golden images at scale?**
**A:** Use a **Packer pipeline in Cloud Build**: base image → CIS hardening → agents (Ops Agent, security) → tests → publish to an **image family** (`app-base`) in a central **images project**. Share it through `roles/compute.imageUser`. Use org policy **`compute.trustedImageProjects`** so only approved images can be used. Rebuild **monthly or on CVE**, roll out by updating MIG templates (canary first), and **deprecate** old images. Scan with VM Manager vulnerability reports.

**Q7. How do you design a highly available stateful application on Compute Engine?**
**A:** Use a **Regional MIG** (multi-zone) with **stateful configuration** (preserved disks/IPs), **or** primary/standby VMs in two zones with a **Regional Persistent Disk** (synchronous replication) and **failover through `force-attach`** behind an ILB with health checks. Add **snapshot schedules** plus **cross-region snapshots** for DR, and app-level replication (e.g., DB replicas). Test failover regularly. Usually prefer managed services (Cloud SQL/AlloyDB) over self-managed state.

**Q8. How do you set up automated backups for VM disks?**
**A:** ☰ **Compute Engine → Snapshots → SNAPSHOT SCHEDULES** tab → **+ CREATE SNAPSHOT SCHEDULE**. Set Name, **Region**, **Snapshot location** (multi-regional for DR), **Schedule frequency** (daily at 02:00), **Auto-delete snapshots older than** 14 days, and optionally **application consistency (VSS)** → **CREATE**. Then attach it: **Disks** → select the disk → **EDIT** → **Snapshot schedule** → select it → **SAVE**. For enterprise needs, use **Backup and DR Service** with immutable vaults.

**Q9. Spot VMs keep getting preempted and batch jobs fail. How do you design around this?**
**A:** Make jobs **idempotent and checkpointed** (save progress to GCS) so they can resume. Run them through a **MIG** (which recreates preempted VMs) or **Batch/GKE with Spot node pools** and retries. **Spread across multiple zones and machine types** to improve capacity. Handle the **30s preemption notice** with a shutdown script that flushes state. Keep a **small on-demand baseline** for SLA-critical work and **fall back to on-demand** if Spot capacity is unavailable.

**Q10. How do you secure SSH access to a fleet of VMs in a product company?**
**A:** Enforce **OS Login** (org policy `compute.requireOsLogin`) so access is tied to **IAM groups** (`roles/compute.osLogin`, `osAdminLogin` only for SRE), with **2FA**. Block project-wide metadata SSH keys. Use **no public IPs** and **IAP TCP forwarding** (`roles/iap.tunnelResourceAccessor`) with a firewall rule only from `35.235.240.0/20`. Use **Privileged Access Manager** for just-in-time admin access. All access is logged in **Audit Logs**. Long term, move to **immutable infrastructure** so nobody needs SSH at all.
