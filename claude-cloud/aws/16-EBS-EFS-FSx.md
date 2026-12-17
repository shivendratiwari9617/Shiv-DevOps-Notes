# 16. Amazon EBS, EFS and FSx (Block and File Storage)

## Main Service – EBS, EFS and FSx
**EBS (Elastic Block Store)** provides **network-attached block volumes** for a single EC2 instance (**AZ-scoped, replicated within the AZ, snapshot to S3**) for OS disks, databases and low-latency apps. **EFS (Elastic File System)** is a **serverless, elastic, shared NFS file system** (multi-AZ) that thousands of Linux clients can mount at the same time. **FSx** offers **managed third-party/specialized file systems** (Windows File Server, Lustre, NetApp ONTAP, OpenZFS) for SMB, HPC/ML and enterprise NAS workloads. Choose by **access protocol (block/NFS/SMB), sharing needs, performance profile and AZ resilience**.

---

## Entities and Sub-Entities

### 1. EBS Volume and Its Behaviour
- A volume lives in **one AZ** and attaches to **instances in the same AZ** (one at a time, unless Multi-Attach), as a block device (`/dev/nvme1n1` on Nitro, the name differs from the console device name). It is replicated **within the AZ**, giving 99.8–99.999% durability depending on type.
- Attributes: **size, type, IOPS, throughput, encryption, "Delete on termination"** (root volume default = yes, data volumes default = no). **Elastic Volumes** let you change type/size/IOPS/throughput **online**, and after growth you must extend the partition and filesystem (`growpart`, `xfs_growfs` / `resize2fs`). There is a cooldown of **6 hours** between modifications.

### 2. EBS Volume Types
- **SSD**: **gp3** (default choice: **3,000 IOPS and 125 MiB/s baseline**, independently provision up to **16,000 IOPS / 1,000 MiB/s**, ~20% cheaper than gp2), **gp2** (legacy, 3 IOPS/GiB with burst credits), **io2 / io2 Block Express** (provisioned IOPS up to 256,000, sub-ms latency, **99.999% durability, Multi-Attach**) and **io1** (legacy).
- **HDD**: **st1** (throughput-optimized: big sequential reads like logs/Kafka/data warehouses) and **sc1** (cold). HDD types **cannot be boot volumes**. The instance type also caps EBS bandwidth/IOPS (check the **EBS-optimized limits**), so a fast volume on a small instance is throttled.

### 3. Snapshots and Fast Snapshot Restore
- A **snapshot** is a **point-in-time, incremental, block-level backup stored in S3** (managed by AWS). It is **regional**, so it can be **copied cross-region/account, shared and encrypted**, and the first snapshot is full and later ones store only the changed blocks. Deleting an older snapshot doesn't break newer ones.
- **Fast Snapshot Restore (FSR)** removes the **lazy-loading penalty** (volumes created from snapshots are slow on first-read) for chosen AZs (extra cost). **Snapshot Archive tier** (up to ~75% cheaper, 24–72 h restore) for long retention, and the **Recycle Bin** retains deleted snapshots/AMIs for a configurable period to recover from mistakes.

### 4. Automation: Data Lifecycle Manager (DLM) and AWS Backup
- **DLM** creates/retains/deletes snapshots and AMIs by **tag-targeted schedules** (e.g., daily at 02:00, keep 14, cross-region copy to DR, fast restore). **AWS Backup** gives centralized, policy-based backup across EBS, EFS, RDS, DynamoDB, S3 and more, with **vaults, Vault Lock (WORM), cross-account/cross-region copy** and compliance reporting.
- Backups provide **crash-consistent** snapshots. For application consistency (databases) quiesce/flush (e.g., `fsfreeze`, DB backup mode, SSM pre/post scripts), and use native DB backups for point-in-time recovery.

### 5. EBS Encryption
- **KMS-based, transparent** (AES-256), covers data at rest, **data in transit between instance and volume, snapshots and volumes created from them**, with minimal performance impact. Turn on **EBS encryption by default** (per region, account setting) and define the default KMS CMK.
- **Encrypting an existing unencrypted volume**: snapshot → **Copy snapshot with encryption enabled** → create a new volume → swap. Sharing encrypted snapshots cross-account requires a **customer-managed key** shared with the target account (the AWS-managed `aws/ebs` key can't be shared).

### 6. Multi-Attach and Instance Store (for comparison)
- **Multi-Attach** (io1/io2 only): one volume attached to up to **16 Nitro instances in the same AZ**, and requires a **cluster-aware file system** (not ext4/XFS) or app-level coordination, for clustered apps needing shared block storage.
- **Instance store** is ephemeral local storage on the host (note #8), with the highest IOPS but no persistence. EBS = persistent and detachable.

### 7. Monitoring and Troubleshooting EBS
- **CloudWatch metrics**: `VolumeReadOps/WriteOps`, `VolumeReadBytes`, `VolumeQueueLength` (sustained high = I/O saturation), `VolumeThroughputPercentage`, `VolumeIdleTime`, `BurstBalance` (gp2/st1/sc1), and `VolumeStalledIOCheck`. OS-level: `iostat -x`, `nvme list`, filesystem usage needs the CloudWatch Agent (disk used %).
- Typical issues: **volume full** (grow online), **IOPS/throughput throttling** (raise gp3 settings or move to io2, or the instance limit), a **stuck "attaching/busy"** state (unmount, then force detach), and the **`fstab` mistake** that stops boot (use UUIDs and `nofail`).

### 8. Amazon EFS Basics
- **EFS** is a managed **NFSv4.1/4.0** file system that **grows and shrinks automatically** (no provisioning), accessible by **EC2, ECS/Fargate, EKS, Lambda** and on-prem (via DX/VPN). **Regional (multi-AZ)** (default, 11 nines, data in multiple AZs) or **One Zone** (cheaper, single AZ). **Linux only** (no Windows clients).
- **Mount targets**: one ENI per AZ/subnet (with a private IP and **SG allowing TCP 2049** from clients). Mount via DNS `fs-xxxx.efs.<region>.amazonaws.com` using the **efs-utils** helper (`mount -t efs -o tls fs-xxxx:/ /mnt/efs`) to get TLS encryption in transit.

### 9. EFS Performance, Throughput and Storage Classes
- **Performance modes**: **General Purpose** (default, low latency, recommended) and Max I/O (legacy for highly parallel). **Throughput modes**: **Elastic** (auto scales up/down with workload, pay per use, best default), **Provisioned** (fixed MiB/s independent of size), **Bursting** (scales with the stored size).
- **Storage classes**: **Standard**, **Infrequent Access (IA)**, **Archive**, with **lifecycle management** that moves files untouched for N days to IA/Archive (and back on access with Intelligent-Tiering). Metrics: `PercentIOLimit`, `PermittedThroughput`, `BurstCreditBalance`, `ClientConnections`.

### 10. EFS Access Points, Security and Replication
- **Access points** are application-specific entry points that **enforce a POSIX user/group and a root directory** (multi-tenancy; each pod/app sees only its own directory). **File system policy** (resource-based) can enforce encryption in transit (`aws:SecureTransport`) and IAM-authorized mounts (`elasticfilesystem:ClientMount/ClientWrite`).
- **Encryption at rest (KMS)** is chosen at creation time and can't be changed afterwards. **EFS Replication** (cross-region/same-region, async, RPO in minutes, read-only replica) and **AWS Backup** for DR. In **EKS**, use the **EFS CSI driver** (ReadWriteMany PVs, dynamic provisioning via access points).

### 11. Amazon FSx Family
- **FSx for Windows File Server**: SMB, **Active Directory** integration, NTFS ACLs, DFS, Multi-AZ, shadow copies (Windows apps, user shares). **FSx for Lustre**: high-performance parallel file system (hundreds of GB/s, sub-ms) for **HPC/ML/media**, with **S3 data repository integration** (lazy load from S3, export results), scratch (temporary) vs persistent deployment.
- **FSx for NetApp ONTAP**: multi-protocol (**NFS, SMB, iSCSI**), snapshots, **FlexClone**, SnapMirror, data tiering to capacity pool, multi-AZ (enterprise NAS lift-and-shift). **FSx for OpenZFS**: NFS, snapshots, clones, low-latency (Linux/ZFS workloads, migration from on-prem ZFS).

### 12. Choosing Storage: EBS vs EFS vs S3 vs Instance Store vs FSx
- **EBS**: single-instance block, low latency, boot/DB. **EFS**: shared POSIX files across many instances/pods. **S3**: object storage, unlimited, cheap and durable (no POSIX). **Instance store**: scratch/cache. **FSx**: SMB/Windows, HPC (Lustre), or enterprise NAS features (ONTAP/OpenZFS).
- For stateful apps on Kubernetes: **EBS CSI** (RWO, AZ-bound) for databases/single writers, **EFS CSI** (RWX) for shared content, and managed services (RDS/DynamoDB) for production databases whenever possible.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create and attach an EBS volume to an EC2 instance from the console, and make it usable? Step by step.**
**A:** **EC2 → Elastic Block Store → Volumes → Create volume** → **Volume type: gp3**, **Size**, **IOPS/Throughput** (optional), **Availability Zone = the same AZ as the instance**, **Encryption: Enable (KMS key)**, tags → **Create volume**. Select it → **Actions → Attach volume** → choose the **instance** and **device name** → **Attach**. In the OS: `lsblk` to find it (e.g., `nvme1n1`), `sudo mkfs -t xfs /dev/nvme1n1`, `sudo mkdir /data && sudo mount /dev/nvme1n1 /data`, and add the **UUID** (`blkid`) to `/etc/fstab` with `defaults,nofail`, then `mount -a` to verify.

**Q2. The disk is 95% full on a production instance. How do you extend it without downtime?**
**A:** **EC2 → Volumes → select the volume → Actions → Modify volume** → increase the **Size** (and IOPS/throughput if needed) → **Modify** (wait for the state `optimizing`/`in-use`, no detach or reboot). On the instance: `lsblk` → `sudo growpart /dev/nvme0n1 1` (if partitioned) → extend the file system: `sudo xfs_growfs -d /` (XFS) or `sudo resize2fs /dev/nvme0n1p1` (ext4). Verify with `df -h`. Remember that there's a **6-hour cooldown** before the next modification and **you can't shrink** an EBS volume (create a new smaller one and copy). Prevent this with a CloudWatch Agent disk alarm at 80%.

**Q3. gp2 vs gp3 vs io2: how do you choose, and how do you cut EBS cost?**
**A:** **gp3** is the default (baseline 3,000 IOPS/125 MiB/s, independently scalable, cheaper than gp2). **io2/io2 Block Express** for latency-sensitive, high-IOPS databases (provisioned IOPS, 99.999% durability, Multi-Attach). **st1/sc1** for throughput-heavy or cold sequential data. Cost cuts: **migrate gp2 → gp3** online (Modify volume → type gp3, often −20% with no downtime), delete unattached volumes and old snapshots, right-size provisioned IOPS, use **DLM retention**, move old snapshots to the **Archive tier**, and track with Cost Explorer/Compute Optimizer volume recommendations.

**Q4. How do you design a snapshot/backup and DR strategy for EBS-backed servers?**
**A:** Tag the volumes (`backup=daily`) and create a **DLM policy** (**EC2 → Lifecycle Manager → Create lifecycle policy** → target tag, schedule daily 02:00, retain 14, **cross-region copy** to the DR region (encrypted with the DR KMS key), optional cross-account sharing, fast snapshot restore for critical AZs). For centralized/compliance use **AWS Backup** plans with a **Vault Lock** and cross-account copy to a backup account. For databases take **app-consistent** backups (native DB tools/PITR) and test restores regularly (RTO/RPO drills). Enable the **Recycle Bin** for snapshots to guard against accidental deletion.

**Q5. How do you encrypt an existing unencrypted volume with minimal downtime?**
**A:** First enable **EBS encryption by default** for the region so that new volumes are encrypted. For an existing volume: create a **snapshot** → **Snapshots → Actions → Copy snapshot → Encrypt this snapshot (choose a KMS CMK)** → **Create volume from the encrypted snapshot** (same AZ) → stop the instance, **detach the old volume, attach the new one with the same device name** (for the root: `/dev/xvda`) → start. For no-downtime data volumes, attach the new volume, `rsync` the data and cut over during a maintenance window. For fleets, rebuild from an **encrypted AMI** in the ASG (**copy AMI with encryption**).

**Q6. EBS volume performance is poor: what do you check?**
**A:** Look at CloudWatch: `VolumeQueueLength` (high = saturation), IOPS and throughput vs the **volume's provisioned limits** (gp3: raise IOPS/throughput; gp2: `BurstBalance` exhausted → move to gp3), and the **instance's EBS bandwidth limit** (a small instance caps a fast volume, so choose an EBS-optimized larger type). On the OS use `iostat -x 1` (await, %util), check the **block size/IO pattern** (random vs sequential, so st1 is bad for random I/O), a **volume restored from a snapshot** (lazy loading, so initialize with `fio/dd` or use FSR), a **noisy filesystem** (journal/mount options) and **application-level** issues (fsync, the DB cache).

**Q7. How do you create an EFS file system and mount it on EC2 and EKS? Step by step.**
**A:** **EFS → Create file system → Customize** → **Name**, **Regional**, enable **automatic backups**, **Lifecycle management (Transition to IA after 30 days)**, **Performance mode: General Purpose**, **Throughput mode: Elastic**, **Encryption: on (KMS)** → **Next → Network**: select the **VPC**, one **mount target per AZ in private subnets** with a **SG allowing TCP 2049** from the clients → optionally add a **file system policy** (enforce TLS) → **Create**. On EC2: install `amazon-efs-utils`, then `sudo mount -t efs -o tls fs-xxxx:/ /mnt/efs` (or use the **Attach** button for the exact command) and add it to `/etc/fstab`. On EKS: install the **EFS CSI driver add-on** (IAM role), create a `StorageClass` (`provisioningMode: efs-ap`, `fileSystemId`) and a **RWX PVC** for the pods.

**Q8. When would you choose EFS over EBS or S3, and what are the EFS gotchas?**
**A:** Choose **EFS** when **many instances/pods need shared POSIX file access** (CMS uploads, shared configs, ML datasets, build caches) across AZs. **EBS** for single-instance low-latency block storage (databases), **S3** for object storage (cheapest, huge scale, no POSIX). Gotchas: **higher latency than EBS**, so it isn't suitable for databases or small-file-heavy metadata workloads, **costs more per GB** than EBS/S3 (use IA/Archive lifecycle), throughput modes affect performance (use **Elastic**), Linux-only, NFS port 2049/SG/DNS issues, and **per-AZ mount target** requirements. Lambda and Fargate can mount via an **access point**.

**Q9. How do you run a stateful application (a database or Kafka) on EKS with EBS properly?**
**A:** Use a **StatefulSet** with `volumeClaimTemplates` and the **EBS CSI driver** (gp3/io2 `StorageClass` with `volumeBindingMode: WaitForFirstConsumer`, `allowVolumeExpansion: true`, `encrypted: "true"`), because EBS volumes are **AZ-bound**, the pod can only be rescheduled to nodes in the **same AZ** as its volume. Spread replicas across AZs with **topology spread constraints**, so an AZ failure loses only one replica. Take **VolumeSnapshots** (or AWS Backup) for backup, use **PodDisruptionBudgets**, and prefer managed services (RDS/MSK/ElastiCache) unless there is a strong reason.

**Q10. A shared-storage workload needs very high throughput for ML training. Which service and why?**
**A:** **FSx for Lustre** linked to an **S3 data repository**: the dataset in S3 is lazily loaded into a **parallel file system** giving hundreds of GB/s and sub-ms latency to thousands of GPU instances (EC2/EKS via the Lustre CSI driver), and the results export back to S3. Use **scratch** deployments for temporary jobs (cheapest) or **persistent** for longer-lived data, sized by throughput per TiB, deployed in the same AZ as the GPU nodes (and EFA for network performance). EFS is simpler but much lower throughput/higher cost for this use, and S3 alone has no POSIX interface (Mountpoint for S3 is an option for read-heavy workloads).

**Q11. How do you recover from an accidentally deleted volume/snapshot or a corrupted file system?**
**A:** For snapshots/AMIs: **Recycle Bin → Resources → select → Recover** (if a retention rule was configured, which is why you should enable it up front). For a deleted volume: restore from the latest **snapshot/AWS Backup recovery point** (**Snapshots → Create volume from snapshot** in the same AZ, then attach). For a corrupted file system: stop the instance, **attach the volume to a rescue instance** as a secondary disk, and run `fsck`/`xfs_repair`, or restore from backup. Protect with **IAM/SCP denies on `DeleteVolume/DeleteSnapshot`** for non-admin roles, **termination protection**, **delete-on-termination = false** for critical data volumes, and regular **restore tests** against RTO/RPO.

**Q12. How would you design storage for a lift-and-shift of a Windows file server and a Linux NFS shared app?**
**A:** **Windows**: **FSx for Windows File Server** (Multi-AZ, joined to AWS Managed Microsoft AD or self-managed AD, SMB, DFS namespaces, shadow copies, daily backups to S3 with cross-region copy, **Data Deduplication** and quotas), migrated with **AWS DataSync**. **Linux NFS**: **EFS Regional with Elastic throughput + lifecycle IA/Archive**, access points per application, TLS enforced by a file system policy, **EFS Replication** to a DR region and AWS Backup. If enterprise NAS features are needed (multi-protocol, SnapMirror, FlexClone), choose **FSx for NetApp ONTAP**. Control access with SGs/NACLs, KMS and CloudWatch alarms on throughput and burst credits.
