# 8. Azure Virtual Machines and VM Scale Sets (VMSS)

## Main Service – Azure Virtual Machines and VMSS
Azure VMs are **IaaS compute** running on Hyper-V hosts managed by Azure. You choose the size (vCPU/RAM/network/IOPS), OS image, disks and networking, and you own the OS and everything above it. **VM Scale Sets** manage a group of VMs from one model with **autoscaling, zone spreading, rolling upgrades and self-healing**, and they are the building block for stateless fleets behind a Load Balancer or Application Gateway. Use VMs when you need OS-level control, legacy lift-and-shift, or special hardware (GPU/HPC). Use PaaS (AKS, App Service, Container Apps) when you do not.

---

## Entities and Sub-Entities

### 1. Virtual Machine and VM Size
- A VM is defined by **size, image, OS disk, NIC(s), and optional data disks and extensions**. Billing is per second for compute while **allocated** (Stopped-deallocated stops compute billing, but disks and public IPs still cost money).
- **Size families**: **B** (burstable), **D** (general purpose), **E** (memory-optimized), **F** (compute-optimized), **L** (storage-optimized, local NVMe), **N** (GPU), **M** (very large memory), **H** (HPC). Name decoding: `Standard_D4ds_v5` = D family, 4 vCPU, `d` local temp disk, `s` Premium storage capable, version 5. `p` means **Arm64** (Cobalt/Ampere), usually with the best price-performance.
- **Generation 2 VMs**, **Trusted Launch** (secure boot, vTPM, boot integrity monitoring) and **Confidential VMs** (hardware-encrypted memory, AMD SEV-SNP/Intel TDX) are the secure defaults.

### 2. Purchase Models
- **Pay-as-you-go**, **Reservations (1/3 year)** and **Savings Plans** (up to roughly 40–70% discount for steady usage), **Spot VMs** (up to ~90% off, can be evicted with a ~30 s notice) and **Azure Hybrid Benefit** (bring Windows Server/SQL/RHEL/SUSE licenses).
- **Capacity Reservations** guarantee capacity in a zone. **Dedicated Hosts** give a single-tenant physical server for compliance or licensing.

### 3. Managed Disks
- Types: **Standard HDD**, **Standard SSD**, **Premium SSD** (provisioned by size tier), **Premium SSD v2** (IOPS, throughput and capacity set independently, no tier lock-in), and **Ultra Disk** (sub-ms latency, highest IOPS). Disks are **zonal or zone-redundant (ZRS)**.
- **OS disk**, **data disks** and the **temporary disk** (local, ephemeral, lost on redeploy, so use it only for swap or cache). **Ephemeral OS disks** (on cache or temp) give faster reimage and no OS-disk cost, which suits stateless nodes (AKS and VMSS).
- **Snapshots** (incremental) and **Shared disks** (multi-attach for clusters). **Bursting** gives short IOPS spikes on small disks.
- **Encryption**: SSE with platform-managed keys (default), **customer-managed keys via a Disk Encryption Set** (Key Vault), **Encryption at host** (end-to-end including temp disk and caches), and Azure Disk Encryption (BitLocker/dm-crypt, in the OS).

### 4. Images and Azure Compute Gallery
- **Marketplace images**, custom images and **Azure Compute Gallery** (the standard): **Gallery → Image definition (OS type, publisher/offer/SKU, generation) → Image versions** (semantic versions, replicated to multiple regions, zone-redundant storage, shareable across subscriptions and tenants).
- **Azure Image Builder** (managed Packer) or Packer in the pipeline builds **golden images** (hardened OS + agents), so VMSS rollouts use immutable images instead of configuring VMs after boot.

### 5. Availability Options
- **Availability Zones**: physically separate datacenters within a region (independent power, cooling, network). Zonal deployment gives a **99.99%** VM SLA when you use two or more zones.
- **Availability Sets**: spread VMs across **fault domains** (racks) and **update domains** within one datacenter (99.95% SLA), used where zones are unavailable. **Proximity Placement Groups** reduce latency between VMs (and reduce resilience, so use them sparingly).
- **Scheduled Events** (via IMDS `169.254.169.254`) warn the VM of reboots, redeploys and Spot evictions. **Maintenance configurations** control when platform updates apply.

### 6. VM Extensions and Customization
- **Custom Script Extension**, **cloud-init** (`custom data`, Linux), **Run Command**, **VM Applications**, **Azure Monitor Agent**, **Dependency Agent**, **Guest Configuration**, Defender for Endpoint, and **Application Health extension** (for VMSS). Extensions run under the VM agent (`waagent`) with a managed identity where needed.
- **Managed identity** gives the VM a token for Key Vault, Storage and ACR (see note #2). Prefer immutable images over runtime configuration.

### 7. Networking for VMs
- A VM has one or more **NICs** (limit depends on size) in a subnet, with private IPs (static/dynamic), an optional public IP, an **NSG** and **Accelerated Networking** (SR-IOV; lower latency and CPU use, recommended). **Bastion/JIT** replace public SSH/RDP (note #7).
- **Outbound access**: use NAT Gateway or Firewall (default outbound access is being retired for new subnets).

### 8. Operations: Backup, DR, Patching, Monitoring
- **Azure Backup** (Recovery Services vault or Backup vault, policy, app-consistent snapshots, instant restore, immutable vaults). **Azure Site Recovery (ASR)** replicates VMs cross-region (RPO of seconds to minutes) for DR, with recovery plans and test failover.
- **Azure Update Manager**: schedule patching and assessments (including Arc servers), using maintenance configurations and pre/post events. **Boot diagnostics**, **Serial Console** and **VM Insights** (Azure Monitor) help with troubleshooting.

### 9. VM Scale Sets – Orchestration Modes
- **Flexible orchestration** (default and recommended): instances are regular VMs (own NIC/disk resources), you can **mix VM sizes and Spot/On-demand** (instance mix, Spot priority mix), spread across **zones and fault domains** (max spreading), and attach existing VMs. Scale to about 1,000 instances.
- **Uniform orchestration** (legacy): identical instances controlled only by the scale set model (large-scale stateless, up to 1,000 VMs). Choose Flexible for new builds.

### 10. VMSS Autoscale and Instance Management
- **Autoscale profiles**: metric rules (CPU, memory via the Azure Monitor Agent, queue depth, custom metrics), **schedule-based** profiles, and **predictive autoscale** (ML on CPU history to scale out ahead of load). Set min/max/default, cool-down and **scale-in** at a lower threshold (avoid flapping).
- **Scale-in policy**: Default (balance zones, then newest), NewestVM, OldestVM. **Instance protection** shields specific instances from scale-in or model updates.
- **Automatic instance repairs** use the Application Health extension or LB probe to replace unhealthy instances after a grace period.

### 11. VMSS Upgrade and Rollout Policies
- **Upgrade policy**: *Manual*, *Automatic* or **Rolling** (batches by percentage, with max unhealthy thresholds and a pause between batches, using health signals).
- **Automatic OS image upgrade** rolls out new platform or gallery image versions in a rolling fashion. The *model* is the desired state, and instances are checked against the **latest model**. Use a **canary scale set** first to reduce risk.
- **Terminate notification** (graceful drain), **overprovisioning** (Uniform only), and integration with **Azure Load Balancer / Application Gateway** backend pools.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you pick the VM size and purchase option for a new service?**
**A:** First **characterize the workload** (CPU-, memory-, I/O- or network-bound) with load tests or existing metrics. Start with **D-series v5/v6 (or Arm `Dpsv5/v6` if the software supports it)**, E for memory-heavy, F for compute-heavy, L for local NVMe and N for GPU. Verify **max disk IOPS/throughput and NIC bandwidth** of the size, not just vCPU/RAM. Then buy: **Savings Plan/Reservations** for steady baseline, **Spot** for fault-tolerant batch or stateless pools, and pay-as-you-go for spikes. Review **Advisor** rightsizing monthly.

**Q2. How do you create a secure Linux VM from the Portal? Step by step.**
**A:** Search **"Virtual machines" → Create → Azure virtual machine**. **Basics**: Subscription, RG, Name, Region, **Availability options: Availability zone** (select 1), **Security type: Trusted launch**, Image (Ubuntu 22.04 Gen2), Size, **Authentication: SSH public key**, **Public inbound ports: None**. **Disks**: Premium SSD, tick **Encryption at host**, set **Delete with VM**. **Networking**: VNet/subnet, **Public IP: None**, NSG basic, **Accelerated networking**. **Management**: enable system-assigned identity, auto-shutdown for dev, Backup. **Monitoring**: boot diagnostics → **Review + create → Create**. Access it via **Bastion**.

**Q3. Availability Zones vs Availability Sets: how do you design HA for a VM-based service?**
**A:** Use **Availability Zones** by default: deploy at least 2–3 instances (or a Flexible VMSS with zones 1,2,3) behind a **zone-redundant Standard Load Balancer or Application Gateway**, with **ZRS disks** and a zone-redundant data tier. That gives a **99.99% SLA** and protection from a datacenter failure. **Availability Sets** protect only against rack and maintenance events inside one datacenter (99.95%), so use them only in regions without zones or for specific legacy limits. Add **cross-region DR** (ASR or a second region with Front Door) when the RTO/RPO demands it.

**Q4. How do you create a VMSS with autoscale behind a Load Balancer? Step by step.**
**A:** Search **"Virtual machine scale sets" → + Create**. On **Basics**: Name, Region, **Availability zones** (1,2,3), **Orchestration mode: Flexible**, Image (your Compute Gallery version), Size, SSH key. **Scaling**: choose **Autoscaling → Configure**: min 3, max 20, **Scale out when CPU > 70% for 10 min, +2 instances**, **Scale in when CPU < 30%, -1**, with a cool-down. **Networking → Load balancing options: Azure load balancer → Create new** (rule, probe). **Health**: enable **Application health monitoring** and **automatic repairs**. **Management/Upgrade**: policy **Rolling** → **Review + create**. Load-test to validate thresholds.

**Q5. How do you roll out a new OS or application image to a fleet with zero downtime?**
**A:** Treat images as **immutable**: build a golden image in a pipeline (Packer/Azure Image Builder), publish as a **new Compute Gallery image version** (replicated to target regions), and test it in a canary scale set. Then update the VMSS model to the new version with a **Rolling upgrade policy** (e.g., 20% batches, 5% max unhealthy, 30 s pause) gated by the **Application Health extension** (or LB probe). The rollback is pointing the model back to the previous version. Combine with **Automatic OS image upgrades** for platform images, and **instance protection** for special nodes.

**Q6. How do you choose a disk type, and how do you add a data disk? Step by step.**
**A:** **Premium SSD** for production databases and general workloads. **Premium SSD v2** when you need to tune IOPS and throughput independently (cheaper at scale, zonal-only, no host caching). **Ultra** for sub-ms, very high IOPS. **Standard SSD/HDD** for dev, backups and cold data. To add a disk: **VM → Settings → Disks → + Create and attach a new disk** → Name, Source type **None (empty disk)**, Size/Disk type, Encryption (CMK optional), **Host caching** (ReadOnly for data reads, None for logs) → **Apply**. Then initialize and mount it in the OS (`fdisk/mkfs/mount` with `UUID` in `fstab`).

**Q7. You cannot SSH or RDP to a VM. How do you troubleshoot?**
**A:** Work from the network inward. **Network Watcher → IP flow verify** (NSG rules), **Next hop**, and **Effective security rules** on the NIC. Check **boot diagnostics** (screenshot and serial log) and **Serial Console**, which works without networking. Use **Run Command** to test sshd/RDP service and OS firewall, and **Reset password** (VMAccess extension) when credentials are the problem. Also check the Bastion subnet NSG, a **UDR sending traffic to a firewall** (asymmetric routing), a full disk or a kernel panic, and **JIT** being closed. Redeploy the VM only as a last resort.

**Q8. What are the disk encryption options, and which do you use?**
**A:** Disks are always encrypted at rest by **SSE with platform-managed keys**. For compliance use **customer-managed keys**: create a **Disk Encryption Set** linked to a Key Vault/Managed HSM key (with purge protection) and attach it to the disks. **Encryption at host** also encrypts the temp disk and caches and the data flow to Storage, with no OS agent. **Azure Disk Encryption** (BitLocker/dm-crypt) is OS-level and is being superseded by encryption at host. For the highest assurance use **Confidential disk encryption** with Confidential VMs. Policy enforces it (Azure Policy audit/deny).

**Q9. How do you patch hundreds of VMs without surprises?**
**A:** Use **Azure Update Manager** with **maintenance configurations**: assess patches regularly, schedule per environment/tag (dev first, prod later, per-zone windows), and run pre/post tasks (drain from the LB and run smoke tests). For stateless fleets prefer **replacing instances with a new image** (VMSS rolling upgrade) instead of in-place patching. Define **maintenance windows** with rollback plans, keep **backups** before changes, and report compliance in a workbook. Use Azure Policy to enforce the periodic assessment mode.

**Q10. How do you cut VM cost by 30–40% without hurting reliability?**
**A:** (1) **Rightsize** from Advisor and metrics (CPU/memory p95 under 40%). (2) **Savings Plan/Reservations** for the steady baseline. (3) **Spot** for stateless workers, CI agents and batch (mixed with on-demand through VMSS Flexible instance mix, and handle `Preempt` Scheduled Events). (4) **Auto-shutdown/start-stop** for dev and test. (5) **Arm64** sizes where supported. (6) **Hybrid Benefit** for Windows/SQL. (7) Delete orphan disks, snapshots and public IPs. (8) Move to **PaaS/containers** where it makes sense. Track savings with tag-based Cost Analysis.

**Q11. How do you set up backup and disaster recovery for a VM? Step by step.**
**A:** **Backup**: VM → **Backup + disaster recovery → Backup** → choose or create a **Recovery Services vault**, select a **Backup policy** (daily, retention 30 days, instant-restore snapshots 2–5 days) → **Enable backup**. Use **immutability and soft delete** on the vault. **DR**: VM → **Disaster recovery** → Target region, target RG/VNet/availability zone, replication policy (RPO and app-consistent frequency) → **Review + Start replication**. Create a **recovery plan** (ordering, scripts, public IP changes) and run a **test failover** every quarter. Backup protects against data corruption and deletion, while ASR protects against a regional outage.

**Q12. A VMSS deployment fails with `QuotaExceeded` or `SkuNotAvailable`. What do you do?**
**A:** For **QuotaExceeded**, check **Subscription → Usage + quotas** (vCPU per family and region total) and raise a quota request (portal **Request increase**) well before a launch, since approvals can take time. For **SkuNotAvailable / AllocationFailed**, the size is restricted or capacity is lacking in that zone/region: list availability with `az vm list-skus --location <region> --size Standard_D --zone`, use another size or zone, **mix sizes (instance mix)** in Flexible VMSS, or buy a **Capacity Reservation** for critical services. Design capacity-sensitive services to be **size-agnostic and multi-zone** from the start.
