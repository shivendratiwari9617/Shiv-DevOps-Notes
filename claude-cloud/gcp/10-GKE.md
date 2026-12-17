# 10. Google Kubernetes Engine (GKE)

## Main Service – GKE
GKE is Google's **managed Kubernetes service**. Google runs, scales, patches and backs up the **control plane** (kube-apiserver, etcd, scheduler, controller-manager) at no extra cost to you. You run workloads on **Compute Engine–based worker nodes** (Standard mode) or on **Google-managed nodes with per-pod billing** (Autopilot). It integrates natively with VPC (VPC-native alias IPs), Cloud Load Balancing (container-native NEGs), IAM (Workload Identity), Cloud Operations, and **release channels** for automatic upgrades.

---

## Entities and Sub-Entities

### 1. Cluster Modes
- **Autopilot**: Google manages **nodes, scaling, security hardening and bin-packing**. You pay **per pod resource request**. Security best practices are enforced (no privileged pods, Workload Identity on by default, Shielded nodes). The recommended default for most workloads.
- **Standard**: you manage **node pools** (machine types, autoscaling, upgrades) and pay per node VM. Needed for full control: custom kernels/DaemonSets, special GPU/TPU setups, privileged workloads, fine-grained cost tuning.

### 2. Cluster Availability Type
- **Zonal cluster**: a **single control plane replica in one zone**. Control plane upgrades or zone failures cause **API downtime** (workloads keep running). Use for dev/test only.
- **Regional cluster**: the **control plane is replicated across 3 zones** and nodes are spread across zones. API stays available during upgrades and zone outages. **This is the production standard.**

### 3. Control Plane
- A Google-managed **kube-apiserver, etcd, scheduler, controller-manager and cloud-controller-manager** running in a Google-owned project. It has a **99.95% SLA** for regional clusters.
- **Control plane access**: **public endpoint** (with **Authorized Networks** CIDR allowlist), **private endpoint only**, or the newer **DNS-based endpoint** (IAM-authorized access from anywhere without VPN/bastion).
- **Maintenance windows and exclusions**: control when automatic upgrades can happen (e.g., weekends 2–6 AM) and block them during peak seasons (e.g., Black Friday freeze, up to 90 days for "no minor upgrades").

### 4. Release Channels and Versioning
- **Rapid / Regular (default) / Stable / Extended** channels: Google automatically upgrades the control plane and nodes to versions qualified for that channel. **Extended** gives up to 24 months of support for slow-moving enterprises.
- **Version skew**: nodes can lag up to **2 minor versions** behind the control plane. Watch for **deprecated API removal** (GKE shows deprecation insights and pauses automatic upgrades when deprecated APIs are still in use).

### 5. Node Pools
- A group of nodes with an **identical config**: machine type, disk, image, labels, taints, Spot/on-demand, GPUs, autoscaling limits and service account. A cluster can have many node pools for different workloads.
- **Node image**: **Container-Optimized OS with containerd (`COS_CONTAINERD`)** (hardened, read-only rootfs, the default) or Ubuntu (for kernel modules/specific drivers). Windows Server node pools are available for .NET Framework workloads.
- **Taints and labels**: dedicate pools to specific workloads (e.g., `gpu=true:NoSchedule`) with pod **tolerations + nodeSelector/affinity**.
- **Spot node pools**: much cheaper preemptible nodes for fault-tolerant workloads. Mix them with on-demand pools for resilience.
- **Node auto-provisioning (NAP)**: automatically **creates or deletes whole node pools** sized to pending pods' requirements (CPU/memory/GPU/Spot). With ComputeClasses, you get **priority fallback rules** (e.g., Spot → on-demand).

### 6. Nodes
- **Compute Engine VMs** running **kubelet, containerd, kube-proxy (or Dataplane V2 eBPF) and GKE agents**. Managed through MIGs behind the scenes.
- **Node auto-repair**: GKE recreates unhealthy nodes (NotReady, disk pressure for too long). **Node auto-upgrade**: keeps node versions aligned with the channel.
- **Shielded GKE Nodes** (Secure Boot, integrity monitoring) and a **least-privilege node SA**: grant it only `logging.logWriter`, `monitoring.metricWriter`, `artifactregistry.reader`, not the default Editor SA.

### 7. Node Upgrade Strategies
- **Surge upgrade**: create `maxSurge` new nodes, drain the old ones (respecting **PodDisruptionBudgets**), with at most `maxUnavailable` at once. Faster and cheaper.
- **Blue-green upgrade**: creates a full new (green) pool, cordons blue, drains it in batches with a **soak time**, and allows **fast rollback**. Safer for critical workloads.

### 8. Autoscaling (4 dimensions)
- **Horizontal Pod Autoscaler (HPA)**: scales **pod replicas** by CPU/memory or **custom/external metrics** (Pub/Sub backlog, RPS through Cloud Monitoring).
- **Vertical Pod Autoscaler (VPA)**: recommends or applies **right-sized CPU/memory requests**. Do not combine it with HPA on the same CPU/memory metric.
- **Cluster Autoscaler (CA)**: adds nodes when **pods are Pending** because resources are short, and removes underused nodes. Profiles: `balanced` or `optimize-utilization`.
- **Node auto-provisioning**: creates new node pools of the right shape (see Node Pools). **Multidimensional Pod Autoscaling** combines HPA on CPU with VPA on memory.

### 9. Cluster Networking
- **VPC-native (alias IP) cluster**: pods and services get IPs from **subnet secondary ranges**, routable within the VPC. Required for private clusters, NEGs and Shared VPC (the default mode).
- **IP ranges**: **Node range** (subnet primary), **Pod range** (secondary; each node gets a /24 by default for 110 pods), **Service range** (secondary, ClusterIPs). **Plan sizes carefully, because pod IP exhaustion is a very common production problem.**
- **Private cluster / private nodes**: nodes have **only internal IPs**. Egress goes through **Cloud NAT**, and the control plane is reached over a private endpoint or PSC.
- **GKE Dataplane V2**: an **eBPF/Cilium-based** dataplane that replaces kube-proxy/iptables. It has **built-in NetworkPolicy enforcement**, network policy logging and better scale and performance.
- **Network Policies**: L3/L4 pod-to-pod firewall rules (default deny per namespace, then allow specific flows). This is the basis of zero-trust in a cluster.
- **Multi-network / Multi-NIC pods**: extra pod interfaces for NFV or high-performance workloads.

### 10. Kubernetes Service Exposure and Load Balancing
- **Service types**: **ClusterIP** (internal), **NodePort**, **LoadBalancer** (creates an L4 passthrough NLB; use the annotation for an internal LB), **Headless** (direct pod DNS, for StatefulSets).
- **Ingress (GKE Ingress controller)**: creates an **External/Internal Application LB** with container-native NEGs. Configured with `BackendConfig` (Armor, CDN, IAP, timeouts) and `FrontendConfig` (HTTPS redirect, SSL policy).
- **Gateway API (recommended)**: role-oriented `GatewayClass` → `Gateway` (owned by the platform team) → `HTTPRoute` (owned by app teams), with traffic splitting and header matching. `gke-l7-global-external-managed` and multi-cluster gateway classes.
- **Container-native LB (NEGs)**: the LB targets **Pod IPs directly**. Fewer hops, accurate health checks and readiness gates.

### 11. Workload Identity Federation for GKE
- Lets pods **authenticate to Google APIs as IAM principals** through their **Kubernetes Service Account (KSA)** with **no JSON keys**. The GKE metadata server on each node intercepts token requests.
- Enabled at the cluster level (`--workload-pool=PROJECT.svc.id.goog`) and the node pool level (`GKE_METADATA`). Grant IAM directly to the KSA principal or **impersonate a GSA** (legacy annotation `iam.gke.io/gcp-service-account`).

### 12. Storage
- **PersistentVolume / PersistentVolumeClaim / StorageClass**: dynamic provisioning through **CSI drivers**. **Compute Engine PD CSI** (`standard-rwo`, `premium-rwo`, Hyperdisk), **Filestore CSI** (RWX NFS), **Cloud Storage FUSE CSI** (mount GCS buckets, good for ML datasets).
- **Regional PD StorageClass**: volumes replicated across 2 zones so stateful pods survive a zone failure. **VolumeSnapshots** provide CSI-based backups.
- **StatefulSets**: stable network identity and per-pod PVCs for databases, Kafka and similar.

### 13. Security Features
- **Binary Authorization**: an admission check that allows only **signed or attested images** (e.g., built by Cloud Build and vulnerability-scanned) to deploy.
- **GKE Sandbox (gVisor)**: kernel-level isolation for untrusted or multi-tenant workloads.
- **Shielded nodes, Confidential nodes, secrets encryption at the application layer (CMEK for etcd secrets with Cloud KMS)**.
- **RBAC + Google Groups for RBAC**: map Google Groups to Kubernetes Roles/ClusterRoles (`group:dev-team@company.com`). IAM controls *cluster* access; RBAC controls *in-cluster* permissions.
- **Pod Security Standards** (Privileged/Baseline/Restricted, enforced through Pod Security Admission labels), **Policy Controller** (OPA Gatekeeper-based constraints) and the **Security Posture dashboard** (workload config and vulnerability scanning).

### 14. Fleet and Enterprise Features (GKE Enterprise)
- **Fleet**: a logical grouping of clusters (GKE, on-prem, multicloud) managed as one unit. The basis for multi-cluster features.
- **Config Sync**: **GitOps**. Syncs Kubernetes manifests and policies from Git to every cluster in the fleet, with drift correction.
- **Cloud Service Mesh (managed Istio)**: mTLS, traffic management, retries/timeouts and service-level observability (golden signals, SLOs).
- **Multi-cluster Gateway / Multi-cluster Services**: global load balancing and service discovery across clusters and regions, for active-active HA.

### 15. Observability and Operations
- **Cloud Logging/Monitoring integration**: system and workload logs, **Managed Service for Prometheus (GMP)** for PromQL metrics, and control-plane metrics and logs.
- **Backup for GKE**: backs up and restores **cluster resources plus PV data** (per namespace or app), used for DR, migration and cloning.
- **GKE cost allocation**: shows cost **per namespace/label** in billing export, for team chargeback.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a production GKE Standard cluster from the Console? Step by step.**
**A:** ☰ **Kubernetes Engine → Clusters** → **+ CREATE** → in the top-right, click **SWITCH TO STANDARD CLUSTER** (the default is Autopilot). **Cluster basics**: Name, **Location type: Regional** (`asia-south1`), **Release channel: Regular**. **default-pool → Nodes**: machine type (`e2-standard-4`), disk `pd-balanced`. **Security**: a custom node SA. Turn on **Cluster autoscaler** (min/max per zone). **Networking**: select the VPC/subnet, the **Pods and Services secondary ranges**, check **Enable private nodes**, set **Control plane authorized networks**, choose **Dataplane V2**. **Security**: check **Enable Workload Identity**, **Shielded GKE Nodes** and **Binary Authorization**. **Automation**: maintenance window → **CREATE**. Connect with `gcloud container clusters get-credentials`.

**Q2. How do you create an Autopilot cluster, and when do you choose Autopilot vs Standard?**
**A:** **Kubernetes Engine → Clusters → + CREATE** → (Autopilot is the default) → Name, **Region**, **Networking**: VPC/subnet and **Private cluster** settings → **Advanced settings**: release channel, maintenance window → **CREATE**. Choose **Autopilot** for most stateless or general workloads: it needs no node operations, has hardened defaults, and **charges per pod request**, so bin-packing waste isn't your cost. Choose **Standard** for **privileged DaemonSets, custom kernels/node tuning, specific GPU/TPU topologies, very large steady workloads** where node-level CUDs are cheaper, or third-party agents Autopilot doesn't allow.

**Q3. How do you add a GPU or Spot node pool from the Console?**
**A:** Cluster → **NODES** tab → **+ ADD NODE POOL**. Name it (`spot-pool`), set node count and **Enable cluster autoscaler** (min 0, max 20). **Nodes**: machine type. For GPU, pick **GPUs → GPU type** (e.g., `nvidia-l4`) with **GPU driver installation: Google-managed**. Check **Enable nodes on Spot VMs**. **Metadata → + ADD TAINT**: `cloud.google.com/gke-spot=true:NoSchedule` → **CREATE**. Workloads opt in with a toleration + `nodeSelector: cloud.google.com/gke-spot: "true"`.

**Q4. How do you upgrade a production GKE cluster safely?**
**A:** Use **release channels** (Regular/Stable) with **maintenance windows**, and **exclusions** for business freezes. **Before**: check **deprecated API insights** (Clusters → **Upgrade insights**), upgrade **staging first** (staged rollout across environments with fleet rollout sequencing), and check that **PDBs, readiness probes and replicas ≥ 2** exist for critical apps. The **control plane** upgrades first (regional = no API downtime). **Nodes**: use **surge** (`maxSurge=1, maxUnavailable=0`), or **blue-green** for critical pools with a soak time and quick rollback. Watch SLO dashboards during the upgrade.

**Q5. Pods are stuck in `Pending`. How do you troubleshoot?**
**A:** `kubectl describe pod` → read the **Events**: 1) **Insufficient cpu/memory**: requests are too large, or the cluster autoscaler hit **max nodes** or **quota** (check CA events/logs in Cloud Logging, `noScaleUp` reasons). 2) **Taints/nodeSelector/affinity mismatch**. 3) **PVC unbound**: StorageClass/zone mismatch (use `WaitForFirstConsumer`). 4) **Pod IP exhaustion**: no IPs left in the pod range. 5) **Spot/GPU stockout** in the zone. Fix the root cause: right-size requests, raise CA limits/quota, add pod ranges or fallback pools.

**Q6. A pod is in `CrashLoopBackOff` or `OOMKilled`. What do you do?**
**A:** `kubectl logs <pod> --previous` for the crash output, and `kubectl describe pod` for **Last State: OOMKilled (exit code 137)**, probe failures or exit codes. **OOMKilled** means the memory **limit is too low** or there is a leak: check memory metrics, use **VPA recommendations** and raise the limit, profile the app. **Liveness probe killing a slow-starting app**: add a **startupProbe** or a longer `initialDelaySeconds`. Config errors (missing secret/env) show up in the logs. Prevent it with load tests and VPA right-sizing in staging.

**Q7. How do pods securely access Cloud SQL / GCS without keys?**
**A:** Enable **Workload Identity Federation for GKE** on the cluster and node pool. Create a **KSA** per app (`orders-sa` in namespace `orders`). Grant IAM directly: `principal://iam.googleapis.com/projects/NUM/locations/global/workloadIdentityPools/PROJECT.svc.id.goog/subject/ns/orders/sa/orders-sa` → `roles/cloudsql.client` / `roles/storage.objectViewer` on the specific resource. The deployment uses `serviceAccountName: orders-sa`. For Cloud SQL, run the **Cloud SQL Auth Proxy sidecar** (or a language connector) with IAM DB auth. No secrets are stored anywhere.

**Q8. How do you design a multi-tenant GKE platform for 30+ product teams?**
**A:** Use **Namespace-per-team** (per env) with **RBAC through Google Groups**, **ResourceQuotas + LimitRanges**, **default-deny NetworkPolicies** (Dataplane V2), **Workload Identity per KSA**, and **Pod Security Standards (restricted)** + **Policy Controller** guardrails (no privileged pods, required labels/requests, approved registries). **Config Sync GitOps** manages the baseline per cluster. Add **Binary Authorization**, **GKE cost allocation** for chargeback, and **Gateway API** so the platform team owns Gateways and teams own HTTPRoutes. Use **separate clusters** for hard isolation needs (PCI, untrusted code → GKE Sandbox).

**Q9. How do you run GKE active-active across regions for high availability?**
**A:** Deploy **regional clusters in two or more regions** registered in a **Fleet**. Use **Multi-cluster Gateway** (`gke-l7-global-external-managed-mc`) with a single anycast IP that routes users to the closest healthy cluster and **fails over automatically**. Use **Multi-cluster Services** for cross-cluster service discovery. **Config Sync** keeps manifests consistent across clusters. Data layer: **Spanner/AlloyDB cross-region**, Pub/Sub global. Run **regional evacuation drills** and track a **global availability SLO**. Back up with **Backup for GKE**.

**Q10. How do you reduce GKE cost in a product company?**
**A:** 1) **Right-size requests** with VPA recommendations / GKE cost-optimization insights (over-requesting is the biggest waste). 2) **Cluster autoscaler `optimize-utilization`** profile + **NAP** for bin-packing. 3) **Spot node pools** for stateless/batch with PDBs, and on-demand fallback through ComputeClasses. 4) **Autopilot** for spiky or small workloads (pay per pod). 5) **CUDs** for baseline nodes. 6) **HPA** with sensible min replicas and scale-to-zero for dev (or KEDA). 7) Show **namespace cost allocation** to teams for accountability.

**Q11. How do you implement zero-downtime deployments on GKE?**
**A:** Use a **RollingUpdate** strategy with `maxUnavailable: 0, maxSurge: 25%`. Add proper **readinessProbes** (traffic only when ready) and a **preStop hook + `terminationGracePeriodSeconds`** for graceful shutdown (drain in-flight requests; the NEG must deregister before the pod exits). Use **PodDisruptionBudgets** to protect against node drains, and **topologySpreadConstraints** across zones. For risky releases, use **canary through Gateway API weights** or **Cloud Deploy canary**, with automated rollback on SLO burn.
