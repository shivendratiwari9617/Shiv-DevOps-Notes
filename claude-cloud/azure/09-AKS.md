# 9. Azure Kubernetes Service (AKS)

## Main Service – Azure Kubernetes Service
AKS is Azure's **managed Kubernetes**: Microsoft runs the **control plane** (API server, etcd, scheduler, controller-manager) for you, with HA and patching, while you manage **node pools** (VMSS-backed worker nodes) and workloads. It integrates natively with Azure networking (VNet/CNI), Entra ID (authN/Z), ACR, Key Vault, Azure Monitor/Managed Prometheus and Azure Policy. Shared responsibility: Azure owns the control plane and the platform. You own the Kubernetes version cadence, node-pool sizing, networking design, workload security and the app.

---

## Entities and Sub-Entities

### 1. Cluster, Pricing Tier and Resource Groups
- **Tiers**: **Free** (no SLA, dev/test), **Standard** (financially backed **uptime SLA**: 99.95% with Availability Zones, 99.9% without, plus a larger control plane) and **Premium** (adds **Long-Term Support**, 2 years). Use Standard or higher for production. **AKS Automatic** is an opinionated SKU with best-practice defaults (managed networking, autoscaling, upgrades, security).
- Two resource groups: your **cluster RG** (the AKS resource) and the **node resource group `MC_<rg>_<cluster>_<region>`** (VMSS, LB, disks, NSG, public IPs). **Do not edit the MC_ group manually**, because AKS reconciles it.
- Key settings are fixed at creation and need a rebuild to change (network plugin/mode, VNet, zones, outbound type), so plan carefully.

### 2. Control Plane
- Managed and hidden: **kube-apiserver, etcd, scheduler, controller-manager, cloud-controller-manager**, spread across zones in Standard tier. You reach it via the **API server FQDN** (public or private endpoint).
- **Control plane logs** (`kube-apiserver`, `kube-audit`, `kube-audit-admin`, `kube-controller-manager`, `kube-scheduler`, `cluster-autoscaler`, `guard`) are exported by **Diagnostic settings** to Log Analytics.
- **API server access**: *authorized IP ranges*, **private cluster** (Private Link endpoint with a private DNS zone), or **API Server VNet Integration** (the API server is projected into your subnet through an internal LB, with no Private Link).

### 3. Node Pools
- **System node pool**: runs critical add-ons (CoreDNS, metrics-server, konnectivity). Taint it with `CriticalAddonsOnly=true:NoSchedule` and keep **at least 3 nodes across zones** for production. **User node pools**: run applications, which can scale to zero (except system pools).
- Each pool is a **VMSS** with its own VM size, OS (Ubuntu, **Azure Linux**, Windows), zones, labels, taints, max pods, **autoscaler min/max**, optionally **Spot** and **ephemeral OS disks**. Separate pools by workload type (GPU, memory-heavy, Spot batch, Windows).
- **Node image** (OS and kubelet) is upgraded independently of Kubernetes versions. **Max surge** controls how many extra nodes are created during upgrades.

### 4. Kubernetes Objects Commonly Asked About
- **Pod** (smallest unit), **Deployment/ReplicaSet** (stateless rollouts), **StatefulSet** (stable identity and storage), **DaemonSet** (per-node agents), **Job/CronJob**, **Service** (ClusterIP/NodePort/LoadBalancer), **Ingress/Gateway API**, **ConfigMap/Secret**, **Namespace**, **ResourceQuota/LimitRange**, **PodDisruptionBudget**, **NetworkPolicy**, **ServiceAccount**, **RBAC** (Role/ClusterRole/Bindings).
- **Scheduling**: requests/limits, node selectors, affinity/anti-affinity, **taints/tolerations**, **topology spread constraints** (spread across zones/nodes) and priority classes.

### 5. Networking Models
- **Azure CNI Overlay** (recommended default): nodes get VNet IPs, **pods get IPs from a private overlay CIDR** (not routable outside the cluster), which saves VNet IPs and scales to large clusters. **Azure CNI (node subnet / pod subnet)**: pods get real VNet IPs (directly routable, needed for some legacy cases, higher IP use). **kubenet** is legacy and scheduled for retirement.
- **Azure CNI Powered by Cilium**: eBPF dataplane, high-performance NetworkPolicy and observability (Hubble). Network policy engines: **Cilium, Azure NPM, Calico**. **Service CIDR** and **DNS service IP** must not overlap with the VNet or on-prem ranges.
- **Outbound types**: `loadBalancer` (default, SNAT through the Standard LB), `managedNATGateway`/`userAssignedNATGateway` (static IPs, no SNAT exhaustion), and `userDefinedRouting` (through Azure Firewall/NVA). **Egress lockdown** requires the firewall to allow the AKS FQDN tag.

### 6. Ingress and Service Exposure
- **Service type LoadBalancer** creates an Azure Standard LB rule (public or **internal** with the annotation `service.beta.kubernetes.io/azure-load-balancer-internal: "true"`). **Ingress controllers**: **App Routing add-on** (managed NGINX, with Key Vault TLS and DNS integration), **Application Gateway for Containers (AGC)** (Gateway API, L7, WAF), AGIC (older), **Istio add-on** (service mesh and gateway), or a self-managed controller.
- Typical product pattern: Front Door/App Gateway WAF → **Private Link** → internal ingress → services. Use **cert-manager** or Key Vault certificates for TLS.

### 7. Identity and Access
- **Cluster identity** (managed identity for the control plane and cloud-controller) and **kubelet identity** (pulls images from ACR: `az aks update --attach-acr`).
- **Authentication**: **Entra ID integration** (managed), **Azure RBAC for Kubernetes authorization** (built-in roles such as *Azure Kubernetes Service RBAC Reader/Writer/Admin/Cluster Admin*), or Kubernetes RBAC with Entra group bindings. **Disable local accounts** (`--disable-local-accounts`) and use `kubelogin`.
- **Workload Identity**: OIDC issuer + **user-assigned managed identity** + **federated credential** (subject `system:serviceaccount:<ns>:<sa>`) + annotated ServiceAccount. It replaces the deprecated pod-managed identity (note #2).

### 8. Secrets and Configuration
- **Secrets Store CSI Driver with the Azure Key Vault provider**: mounts Key Vault secrets/certs as volumes (and can sync them to Kubernetes Secrets), authenticated with Workload Identity. It supports auto-rotation.
- **Encryption of etcd Secrets** is on by default with platform keys, and **KMS etcd encryption with a Key Vault key** is available. Prefer external secret stores to keeping credentials in manifests or Git.

### 9. Storage
- **CSI drivers**: **Azure Disk** (RWO, zonal or **ZRS** Premium/Premium v2), **Azure Files** (RWX, SMB/NFS), **Blob** (blobfuse2/NFS) and **Azure Container Storage** (local NVMe/ephemeral pools). Built-in StorageClasses: `managed-csi`, `managed-csi-premium`, `azurefile-csi`.
- **PV/PVC**, `volumeBindingMode: WaitForFirstConsumer` (so a disk is created in the same zone as the pod), **VolumeSnapshots** and online expansion. A zonal disk can only attach to nodes in its own zone, so a pod is stuck `Pending` if no node is available there (use ZRS disks).

### 10. Scaling
- **HPA** (CPU/memory/custom metrics), **KEDA add-on** (event-driven: Service Bus, Event Hubs, Storage Queue, Prometheus, scales to zero), **VPA** add-on (recommends or sets requests).
- **Cluster Autoscaler** per node pool (min/max, scale-down delay and utilization threshold) adds nodes for **Pending** pods. **Node Auto Provisioning (NAP, Karpenter-based)** picks VM sizes dynamically per pod requirements. Always set accurate **resource requests**, because the scheduler and autoscaler depend on them.

### 11. Upgrades and Maintenance
- **Cluster auto-upgrade channels**: `none`, `patch`, `stable`, `rapid`, `node-image`. **Node OS upgrade channels**: `None`, `Unmanaged`, `SecurityPatch`, `NodeImage`. AKS supports roughly the **latest 3 minor Kubernetes versions** (N-2), so you must upgrade at least about once a year, or buy **LTS** (Premium).
- **Planned maintenance windows** (`aksManagedAutoUpgradeSchedule`, `aksManagedNodeOSUpgradeSchedule`), **max surge** and **PodDisruptionBudgets** make upgrades safe: AKS cordons and drains nodes, honoring PDBs, and creates surge nodes. Upgrade the control plane first, then each node pool.
- **AKS Fleet Manager** orchestrates upgrades and workload placement across many clusters (staged rollouts by update runs).

### 12. Security Add-ons and Governance
- **Azure Policy add-on** (Gatekeeper/OPA): e.g., deny privileged containers, require resource limits, only allowed registries. **Pod Security Admission** (Baseline/Restricted labels per namespace). **Defender for Containers** (runtime threat detection, image scanning in ACR, posture). **Image Cleaner**, **Image Integrity** (verify signed images, Notation/Ratify), **Deployment Safeguards**.
- **Network isolation**: private cluster, NetworkPolicies, egress through Firewall, Private Endpoints for dependencies. **Confidential node pools** and **host encryption** for sensitive data.

### 13. Observability
- **Container Insights** (Log Analytics: ContainerLogV2, KubePodInventory, Perf), **Azure Managed Prometheus** (metrics scrape, recording and alert rules, PodMonitor/ServiceMonitor CRDs) and **Azure Managed Grafana** dashboards. **Application Insights/OpenTelemetry** gives app traces. Control-plane logs go through Diagnostic settings.
- **Alerts**: node NotReady, pod restarts, Pending pods, OOMKills, CPU/memory saturation, API server latency and 5xx. These feed SLO-based alerting (note #28).

### 14. GitOps, Backup and Add-ons
- **GitOps with Flux** (`Microsoft.KubernetesConfiguration` extension) or Argo CD: the cluster pulls desired state from Git. **Azure Backup for AKS** (volume snapshots and cluster resources to a Backup vault) provides restore and cross-cluster recovery.
- **Add-ons/extensions**: Dapr, KEDA, Istio, App Routing, Key Vault CSI, Azure Policy, Workload Identity, Container Insights, cost analysis. Prefer managed add-ons for lifecycle and support.

---

## Interview Questions – Product-Company Mindset

**Q1. Explain AKS architecture and the shared-responsibility model.**
**A:** AKS runs a **managed, zone-resilient control plane** (API server, etcd, scheduler, controllers) in Microsoft's subscription, free in the Free tier or SLA-backed in Standard. Your subscription holds the **node resource group** with VMSS nodes, LB, disks and NSGs, joined to your VNet via CNI. Microsoft handles control-plane HA, patching and certificates. You handle **version upgrades, node pool sizing, networking, RBAC, workload security, scaling and observability**. A strong addition: we define the cluster as **Terraform/Bicep**, deploy apps through **GitOps**, and treat clusters as cattle that can be rebuilt.

**Q2. How do you create a production AKS cluster from the Azure Portal? Step by step.**
**A:** Search **"Kubernetes services" → + Create → Kubernetes cluster**. **Basics**: Subscription, RG, **Cluster preset: Production Standard**, Cluster name, Region, **Availability zones 1,2,3**, **Pricing tier: Standard**, K8s version, **Automatic upgrade: patch**, **Authentication: Microsoft Entra ID with Azure RBAC** (local accounts disabled). **Node pools**: edit `agentpool` (system, `Standard_D4ds_v5`, **Autoscale** min 3, max 5) and **+ Add node pool** for the user pool. **Networking**: **Azure CNI Overlay**, bring your own VNet/subnet, **Network policy: Cilium**, tick **Enable private cluster**. **Integrations**: attach **ACR**, enable **Container Insights, Managed Prometheus and Grafana**, **Azure Policy**. Enable **Workload identity** and the **Key Vault secrets provider** (Security/Advanced tab; labels vary a bit by Portal version) → **Review + create → Create**. Connect with `az aks get-credentials` and `kubelogin`.

**Q3. System vs user node pools: how do you design pools for a production cluster?**
**A:** Keep a **dedicated system pool** (3 nodes across 3 zones, `CriticalAddonsOnly` taint) so add-ons are not starved by app load, and put all workloads in **user pools**. Split user pools by need: general (D-series), memory (E), **GPU** (N), **Spot** for batch/CI (tolerate eviction), and **Windows** if required. Each has its own autoscaler limits, labels and taints, and apps use `nodeSelector`/affinity. To add a pool: **Cluster → Settings → Node pools → + Add node pool** → Name, **Mode: User**, OS SKU, Zones, Size, Scale method **Autoscale (min/max)**, Max pods → **Add**.

**Q4. Which AKS network plugin do you choose, and how do you plan IPs?**
**A:** Default to **Azure CNI Overlay** (with Cilium): only nodes consume VNet IPs, pods use a private overlay CIDR (e.g., `10.244.0.0/16`), which avoids IP exhaustion and scales to large clusters. Pick **Azure CNI pod subnet / node subnet** only when pods must be directly routable from outside (on-prem to pod IPs) or for specific integrations. Plan **non-overlapping** VNet, pod, service and on-prem CIDRs, reserve subnet space for surge nodes during upgrades, and choose the **outbound type** (NAT Gateway for stable egress IPs, UDR + Firewall for control). Avoid kubenet, which is being retired.

**Q5. How do you build a private AKS cluster and still operate it (kubectl, CI/CD, egress)?**
**A:** Enable **private cluster** (or API Server VNet Integration): the API server gets a **private endpoint** and a private DNS zone (`privatelink.<region>.azmk8s.io`). Reach it from the hub through VPN/ExpressRoute, **Bastion/jump host**, a **private self-hosted agent pool** in the VNet (GitHub runners/ADO agents), or `az aks command invoke` for ad-hoc commands. Ensure DNS resolution of the private zone from those networks (Private Resolver, note #5). For egress use **UDR → Azure Firewall** with the **AzureKubernetesService FQDN tag** and ACR/Key Vault via Private Endpoints.

**Q6. How do you secure AKS access and workloads end to end?**
**A:** **Identity**: Entra ID + **Azure RBAC for Kubernetes**, groups bound at namespace scope, **local accounts disabled**, PIM for admin. **Workloads**: **Workload Identity** to reach Azure services and the **Key Vault CSI driver** for secrets, so no credentials sit in manifests. **Policy**: Azure Policy/Gatekeeper and **Pod Security Admission (Restricted)**, with signed-image verification and ACR vulnerability scanning in CI. **Network**: private cluster, **NetworkPolicy default-deny**, egress through Firewall. **Runtime**: Defender for Containers and audit logs to Log Analytics/Sentinel. Run containers as non-root with read-only root filesystems and drop capabilities.

**Q7. How do you upgrade an AKS cluster with zero downtime?**
**A:** Pre-checks: read the release notes for removed APIs (use `kubent`/Pluto and Azure Advisor), confirm **PDBs, multiple replicas, readiness probes** and enough IP/quota for **max surge** (e.g., 33%). Upgrade **non-prod first**: **Cluster → Settings → Cluster configuration → Kubernetes version → Upgrade version** → pick the next minor → **Save** (control plane first, then node pools one at a time, or use **Node pools → Upgrade**). AKS cordons, drains and replaces nodes honoring PDBs. Use **planned maintenance windows**, the **`stable`** auto-upgrade channel for non-critical clusters, and **Fleet Manager** for staged multi-cluster rollouts. Keep a rollback plan: for prod, a blue-green cluster behind Front Door for risky jumps.

**Q8. Pods are Pending and traffic is growing. Explain how autoscaling works in AKS and how you tune it.**
**A:** **HPA** adds pod replicas from metrics (CPU or custom/KEDA events). When pods cannot be scheduled, the **Cluster Autoscaler** (or **NAP**) adds nodes in the node pool, up to the pool's max, and removes underused nodes after a scale-down delay. Tune it by setting correct **requests/limits**, a **min replica count** across zones, **topology spread**, `scale-down-unneeded-time`, pod priority classes (so critical pods preempt), and **over-provisioning** with low-priority placeholder pods for fast scale-out. Check events with `kubectl describe pod` and the **cluster-autoscaler logs**. Common blockers are quota limits, a max node count reached, and IP exhaustion.

**Q9. How do you expose an application securely to the internet from AKS?**
**A:** Preferred pattern: **Front Door Premium (WAF) → Private Link → internal LB → ingress controller** (App Routing add-on/NGINX, or **AGC** with the Gateway API) → ClusterIP services. TLS certificates come from **Key Vault** (App Routing integration or cert-manager), DNS records in Azure DNS (ExternalDNS or the add-on). Create an internal Service with `azure-load-balancer-internal: "true"`, and an Ingress with the `ingressClassName: webapprouting.kubernetes.azure.com`. Add NetworkPolicies, rate limiting at the edge and `X-Forwarded-For` handling. Avoid one public LB per service, because it costs more and widens the attack surface.

**Q10. Troubleshoot: a pod is in `ImagePullBackOff`, another is `Pending`, and a node is `NotReady`.**
**A:** **ImagePullBackOff**: check `kubectl describe pod` for the exact error. Usually the **kubelet identity lacks `AcrPull`** (`az aks update -g rg -n aks --attach-acr myacr`), a wrong tag, or a blocked network to ACR (firewall, private endpoint DNS). **Pending**: the events show insufficient CPU/memory, taints with no tolerations, **zone-bound PVC** with no node in that zone, or autoscaler max reached. **NotReady**: `kubectl describe node` for conditions (disk/memory pressure, kubelet issue, VMSS instance unhealthy), view the node in VMSS (**boot diagnostics, Run Command**), and cordon/drain or **reimage** the node. Use **Container Insights** and the AKS **Diagnose and solve problems** blade as well.

**Q11. How do you monitor AKS and tie it to SLOs?**
**A:** Enable **Container Insights** (logs, inventory) and **Managed Prometheus + Grafana** (metrics, with scraped app `/metrics` through PodMonitors), with **control-plane logs** in Log Analytics. Alert on symptoms first (request error rate and latency SLO burn from the ingress/app metrics), then on causes (Pending pods, restart loops, OOMKilled, node pressure, PVC near full, API server latency). Route alerts through **Action Groups** to PagerDuty/Teams with runbooks. Use **Application Insights/OpenTelemetry** for distributed traces, and the **cost analysis add-on** plus namespace labels for cost visibility.

**Q12. How do you design DR/multi-region for AKS and control cost?**
**A:** **DR**: two AKS clusters in paired or chosen regions, deployed from the same **IaC + GitOps repo**, behind **Front Door** with health probes (active-active, or active-passive with warm standby). Data tier uses geo-replication (Cosmos DB multi-region, SQL failover group, GRS/RA-GZRS storage), images in a **geo-replicated ACR**, and **Azure Backup for AKS** for PV and resources. Test failover quarterly and record RTO/RPO. **Cost**: Standard tier only for prod, right-size requests (VPA), **Spot pools** for batch, autoscale to a minimum overnight, **Savings Plans**, shut down non-prod clusters out of hours (`az aks stop`), and consolidate many small clusters into **namespaces with quotas** where isolation allows.
