# 10. Amazon EKS (Elastic Kubernetes Service)

## Main Service – Amazon EKS
EKS is a **managed Kubernetes control plane** (API servers + etcd spread across **3 AZs**, auto-scaled, patched and backed by a **99.95% SLA**), certified Kubernetes-conformant, while **you** choose and run the **data plane** (managed node groups, Karpenter, Fargate, EKS Auto Mode, self-managed or hybrid nodes). The control plane reaches your VPC through **cross-account ENIs**, and integrates deeply with **IAM** (access entries, IRSA/Pod Identity), **VPC** (VPC CNI gives pods real VPC IPs), **ELB**, **EBS/EFS**, **CloudWatch** and **ECR**. You are responsible for node lifecycle, add-ons, workloads and security hygiene.

---

## Entities and Sub-Entities

### 1. Control Plane
- Managed **kube-apiserver, etcd, scheduler, controller-manager** (not visible to you), running in an AWS-owned VPC across 3 AZs, with at least 2 API server instances and 3 etcd nodes, auto-healing and auto-scaling. You can't SSH to it.
- **Versions and support**: one Kubernetes minor release roughly every 4 months. **Standard support is 14 months**, then optional **extended support (12 months, extra cost)**, after which the cluster is auto-upgraded. You must plan regular upgrades.
- **Control plane logging** (API, audit, authenticator, controllerManager, scheduler) can be sent to CloudWatch Logs (off by default). **Audit logs** are essential for security investigations.

### 2. Cluster Networking: Subnets, Endpoint Access, Security Groups
- At cluster creation you supply **at least 2 subnets in 2 AZs** (best practice: private subnets in 3 AZs). EKS creates **cross-account ENIs (X-ENIs)** there for control-plane-to-node communication, and a **cluster security group** that is attached to those ENIs and managed node groups.
- **API server endpoint access**: *Public*, *Public + Private* (restrict with `publicAccessCidrs`) or **Private only** (kubectl reachable from the VPC/VPN/DX/bastion/SSM only). Production usually uses **private** (or public limited to corporate CIDRs).
- Tag subnets for load balancers (`kubernetes.io/role/elb=1`, `kubernetes.io/role/internal-elb=1`). Plan **IP space** since each pod gets a VPC IP (see VPC CNI).

### 3. IAM Roles for the Cluster and Nodes
- **Cluster IAM role** (trusts `eks.amazonaws.com`, policy `AmazonEKSClusterPolicy`) lets EKS manage ENIs, LBs and so on. **Node IAM role** (trusts `ec2.amazonaws.com`) has `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly` and `AmazonEKS_CNI_Policy` (prefer to give the CNI policy to the CNI add-on's own role).
- Don't give workload permissions to the node role (every pod could use them). Use **IRSA/Pod Identity** per ServiceAccount, and block pod access to IMDS (hop limit 1) where possible.

### 4. Managed Node Groups (MNG)
- EKS-managed **ASG-backed EC2 nodes** with automated provisioning and **rolling updates** (`maxUnavailable`/`updateConfig`, cordon + drain respecting PDBs). Options: **AMI type** (AL2023, Bottlerocket, GPU), **capacity type** (On-Demand/Spot), instance types, disk, labels, **taints**, custom launch template.
- Node group **scaling config** (min/desired/max) is managed by the ASG, and driven by **Cluster Autoscaler** or fixed. Upgrading a group = new AMI/version with a rolling replacement.
- Use a **small dedicated "system" node group** (CoreDNS, Karpenter controller, ingress) so critical add-ons don't depend on the nodes they autoscale.

### 5. Self-Managed Nodes, Fargate and Hybrid Nodes
- **Self-managed nodes**: your own ASG and AMI (custom OS, special kernels, Windows, full control), but you handle upgrades and bootstrap (`nodeadm` / `bootstrap.sh`) and join permissions (access entry type `EC2_LINUX`).
- **Fargate profiles**: select pods by **namespace + labels** to run each pod in its own **isolated microVM** (no node management, per-pod billing). Limits: no DaemonSets, no privileged pods, no GPUs, EBS volumes unsupported (EFS is supported), and pod-level startup is slower.
- **EKS Hybrid Nodes** run on-prem servers as EKS workers under the same control plane.

### 6. Karpenter and EKS Auto Mode
- **Karpenter**: node provisioner that watches unschedulable pods and **launches right-sized instances directly** (EC2 Fleet API) in seconds. Objects: **NodePool** (requirements: instance family/size, arch, capacity type, AZ, taints, limits, **disruption** policy/budgets), **EC2NodeClass** (AMI family, subnets and SGs by tag selectors, IAM role, block devices) and **NodeClaim**. It does **consolidation** (bin-packing, delete/replace underused nodes), **drift** handling and Spot interruption handling.
- **EKS Auto Mode**: AWS manages the data plane for you (Karpenter-based compute, networking, load balancing, storage drivers, CoreDNS, node OS Bottlerocket, automatic patching and a **max node lifetime of 21 days**). It is less control, but low operational burden.

### 7. Worker Node AMI and OS
- **EKS-optimized AMIs**: **Amazon Linux 2023** (AL2 is end-of-life), **Bottlerocket** (a minimal, container-optimized, immutable OS with atomic updates), Ubuntu, Windows. Resolve the latest AMI via the **SSM parameter** `/aws/service/eks/optimized-ami/...`.
- Patch by **replacing nodes with new AMIs** (immutable) instead of in-place patching, automated with MNG updates, Karpenter drift/expiry (`expireAfter`) or Auto Mode.

### 8. Amazon VPC CNI (Pod Networking)
- Each pod gets a **real VPC IP** (secondary IPs on the node's ENIs), so pods are directly routable and work with SGs, Flow Logs and on-prem. **Max pods per node** = `ENIs × (IPs per ENI − 1) + 2` (depends on instance type).
- Features: **prefix delegation** (assign `/28` blocks, 16× more pods per node), **custom networking** (pods use secondary CIDR such as `100.64.0.0/10`), **Security Groups for Pods**, **network policy** enforcement (eBPF-based), **IPv6** (removes IP exhaustion) and `ENABLE_POD_ENI`. Watch for **subnet IP exhaustion**.
- Alternatives: **Cilium** (CNI chaining or replacement, eBPF, richer policies/observability).

### 9. EKS Add-ons
- AWS-managed lifecycle (install, version-compatible update, config schema) for **vpc-cni, CoreDNS, kube-proxy, aws-ebs-csi-driver, aws-efs-csi-driver, eks-pod-identity-agent, amazon-cloudwatch-observability, adot, guardduty-agent, metrics-server, snapshot-controller** and more. Update them **after the control plane** upgrade.
- Self-managed add-ons are commonly installed with Helm/GitOps (AWS Load Balancer Controller, external-dns, cert-manager, Karpenter, ingress-nginx, Argo CD, Prometheus stack).

### 10. Authentication and Authorization (Access Entries and RBAC)
- **Authentication** is by IAM (`aws eks get-token`, via `aws eks update-kubeconfig`), and **authorization** by Kubernetes RBAC. **Access Entries** (the current approach, API-based) map IAM principals to **EKS access policies** (`AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`) with namespace scope, or to Kubernetes groups for custom RBAC.
- **Cluster authentication mode**: `API` (recommended), `API_AND_CONFIG_MAP` or the legacy `CONFIG_MAP` (**`aws-auth` ConfigMap**, error-prone: a bad edit can lock you out). The cluster creator no longer gets hidden admin if you disable the bootstrap permission.
- Kubernetes objects: **Role/ClusterRole, RoleBinding/ClusterRoleBinding, ServiceAccount**. Give humans SSO roles (Identity Center permission sets) mapped through access entries.

### 11. Workload Identity: IRSA and EKS Pod Identity
- **IRSA**: cluster **OIDC provider** + role trust policy `sts:AssumeRoleWithWebIdentity` on `system:serviceaccount:<ns>:<sa>` + annotation `eks.amazonaws.com/role-arn` on the ServiceAccount. Pods get a projected web-identity token.
- **EKS Pod Identity**: install the **`eks-pod-identity-agent`** add-on, create a **Pod Identity association** (cluster, namespace, ServiceAccount, IAM role trusting `pods.eks.amazonaws.com`). It needs no OIDC provider per cluster, role reuse is simple, and it supports session tags (ABAC). Pods get short-lived credentials via a link-local agent.

### 12. Ingress and Load Balancing (AWS Load Balancer Controller)
- Controller (Helm + IAM role) reconciles **`Ingress` → ALB** (L7; `ingressClassName: alb`, `target-type: ip`, `group.name` to share one ALB, `certificate-arn`, WAF annotations) and **`Service type=LoadBalancer` (`loadBalancerClass: service.k8s.aws/nlb`) → NLB** (L4). **TargetGroupBinding** attaches pods to an existing target group.
- Use the **pod readiness gate** (namespace label `elbv2.k8s.aws/pod-readiness-gate-inject=enabled`) for zero-downtime deploys. Alternatives: **ingress-nginx/Traefik/Envoy Gateway/Gateway API** and **VPC Lattice** for service-to-service networking.

### 13. Storage: EBS CSI, EFS CSI, FSx and Snapshots
- **EBS CSI driver**: dynamic `PersistentVolumeClaim` → EBS (gp3/io2), **ReadWriteOnce, AZ-bound** (use `volumeBindingMode: WaitForFirstConsumer` so the volume is created in the pod's AZ). Supports **volume expansion** and **VolumeSnapshots**. Needs an IAM role (via IRSA/Pod Identity).
- **EFS CSI**: shared **ReadWriteMany** NFS across AZs (access points per workload). **FSx for Lustre/NetApp ONTAP** for HPC/ML. Use **StatefulSets** for stateful apps, but prefer managed data stores (RDS, DynamoDB, ElastiCache) for databases.

### 14. Autoscaling Layers
- **Pods**: **HPA** (CPU/memory/custom metrics, via metrics-server or Prometheus adapter), **VPA** (right-sizing recommendations), **KEDA** (event-driven: SQS depth, Kafka lag, cron, scale to zero).
- **Nodes**: **Karpenter** or **Cluster Autoscaler** (ASG-based). Also **PodDisruptionBudgets**, **topology spread constraints**, resource **requests/limits** (the basis for scheduling and bin-packing), **PriorityClasses** and **overprovisioning** pause pods for spikes.

### 15. Observability and Logging
- **Control plane logs** → CloudWatch. **Container Insights** (CloudWatch Observability add-on with the CloudWatch agent + Fluent Bit) for node/pod metrics and logs. **Amazon Managed Service for Prometheus (AMP)** + **Amazon Managed Grafana (AMG)**, with **ADOT/OpenTelemetry** for metrics and traces (**X-Ray**), and `kube-state-metrics` / `node-exporter`.
- Log pipeline: **Fluent Bit** DaemonSet → CloudWatch Logs/OpenSearch/S3/Datadog. Key SLIs: API server latency/error rate, pod restarts/OOMKills, node `Ready` state, pending pods, CPU throttling, DNS latency (CoreDNS), plus app golden signals. More in notes #28–29.

### 16. Security Controls
- **Secrets**: encrypt in etcd with **KMS envelope encryption** (your CMK), prefer **External Secrets Operator / Secrets Store CSI Driver (ASCP)** to sync from **Secrets Manager/Parameter Store**. **Pod Security Standards** (Baseline/Restricted via Pod Security Admission), **Kyverno/OPA Gatekeeper** policies (no privileged, trusted registries only, required limits).
- **Network**: private endpoint, **NetworkPolicies** (default deny), SG for pods, WAF at ALB, **IMDSv2 + hop limit 1**. **Image security**: ECR scan on push + **Inspector**, signed images (Sigstore/cosign, Notation), minimal base images, no `latest` tags.
- **Detection**: **GuardDuty EKS Protection** (audit log analysis, **Runtime Monitoring**), Security Hub, CloudTrail, Falco. **RBAC least privilege**, no `cluster-admin` for humans permanently, and short-lived access via SSO.

### 17. Upgrades and Lifecycle Management
- Control-plane upgrade is **in place, one minor version at a time**, with no downtime for the API server (rolling). Then upgrade **add-ons**, then **nodes** (kubelet may be up to 3 minor versions behind the control plane for 1.28+, but keep them close). **Downgrades are impossible**.
- Process: read release notes, check **EKS Upgrade Insights** (deprecated API usage), scan with `kubent`/`pluto`, update manifests/Helm charts, test in non-prod, ensure **PDBs**, back up (Velero/GitOps), upgrade control plane → add-ons → nodes. Alternative: **blue/green cluster** migration for risky jumps.

### 18. Core Kubernetes Objects (what you must be able to explain)
- **Pod**, **ReplicaSet/Deployment** (rolling update, `maxSurge/maxUnavailable`), **StatefulSet** (stable identity/storage), **DaemonSet** (per-node agents), **Job/CronJob**, **Service** (ClusterIP/NodePort/LoadBalancer), **Ingress/Gateway**, **ConfigMap/Secret**, **PV/PVC/StorageClass**, **Namespace**, **ResourceQuota/LimitRange**, **HPA/PDB**, **NetworkPolicy**, **ServiceAccount/RBAC**, **Taints/Tolerations, affinity/anti-affinity, topologySpreadConstraints**.
- **Probes**: **liveness** (restart), **readiness** (remove from endpoints), **startup** (slow starters). Always set **requests/limits**, and a **preStop hook + terminationGracePeriodSeconds** for graceful shutdown.

### 19. CI/CD, GitOps and Registry Integration
- Images in **ECR** (note #11) with the node role or Pod Identity pulling. **GitOps** with **Argo CD / Flux** (Git is the source of truth, auto-sync, drift correction) and **Helm/Kustomize**. CI (GitHub Actions/CodeBuild) builds, scans and pushes the image, then updates the manifest repo. **Argo Rollouts/Flagger** provide canary and blue/green.
- **Infrastructure as Code**: Terraform (`terraform-aws-modules/eks`) or `eksctl`/CDK. Cluster add-ons and platform components are also managed as code.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an EKS cluster from the AWS Console? Step by step.**
**A:** Prerequisite: a VPC with private subnets in at least 2–3 AZs, and the **cluster IAM role** (**IAM → Roles → Create role → AWS service → EKS – Cluster**). Go to **EKS → Clusters → Create cluster → Custom configuration**. On *Configure cluster* enter the **Name**, **Kubernetes version**, choose the **Cluster IAM role**, set the **Cluster access** (authentication mode *EKS API*) and tick **Envelope encryption (KMS key)** → **Next**. On *Specify networking* pick the **VPC, subnets, security group** and **Cluster endpoint access: Private (or Public and private)** → **Next**. Enable **control plane logging** (audit, authenticator) → **Next → Add-ons** (keep VPC CNI, CoreDNS, kube-proxy, add EBS CSI and Pod Identity Agent) → **Review → Create**. It takes about 10–15 minutes, and then use **Compute → Add node group** (Q2) and `aws eks update-kubeconfig --name <cluster> --region <region>`.

**Q2. How do you add a managed node group from the console?**
**A:** First create the **node IAM role** (**IAM → Create role → EC2** with `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly`, and `AmazonEKS_CNI_Policy` or the SSM core policy). In **EKS → Clusters → select cluster → Compute tab → Add node group**: enter **Name** and the **Node IAM role** → **Next**. Choose the **AMI type (AL2023 / Bottlerocket)**, **Capacity type (On-Demand/Spot)**, **Instance types** (several for Spot), **Disk size**, and **Scaling config (min/desired/max)** and **Update config (max unavailable 33%)** → **Next**. Pick the **private subnets** (3 AZs) → **Next → Create**. Add labels/taints for workload isolation.

**Q3. Explain the EKS architecture: what does AWS manage and what do you manage?**
**A:** AWS manages the **control plane** (API server, etcd, scheduler, controllers across 3 AZs, patching, scaling, 99.95% SLA), and the **X-ENIs** connect it to your VPC. You manage the **data plane** (nodes: AMI, patching, scaling, sizing, unless you use Fargate/Auto Mode), **add-ons** (CNI, CoreDNS, kube-proxy, CSI), **workloads**, **IAM/RBAC**, network policies, observability and upgrades. This is the **shared responsibility model**, and the more you move to Auto Mode/Fargate, the more AWS takes over, at the cost of control.

**Q4. A pod can't be scheduled, or the node can't take more pods. What do you check, especially regarding IPs?**
**A:** `kubectl describe pod` shows the Events: `Insufficient cpu/memory` (requests too large/no capacity → Karpenter/CA), `Too many pods` (VPC CNI max pods per instance type), `didn't match node affinity/taints`, `volume node affinity conflict` (EBS in another AZ), or `failed to assign an IP address` (**subnet IP exhaustion**). Fixes: enable **prefix delegation**, use **custom networking with a secondary CIDR (100.64.0.0/10)** or an **IPv6 cluster**, bigger subnets (`/19–/20`), larger instance types, and monitor `awscni` metrics and free IPs per subnet.

**Q5. How do you give a pod access to AWS (S3/DynamoDB) securely? IRSA vs Pod Identity.**
**A:** Never use the node role or static keys. **Pod Identity** (preferred): enable the **Pod Identity Agent add-on**, create an IAM role trusting `pods.eks.amazonaws.com`, then **EKS → cluster → Access tab → Pod Identity associations → Create** (namespace, ServiceAccount, role). **IRSA**: create the cluster OIDC provider (**IAM → Identity providers**), a role trusting `sts:AssumeRoleWithWebIdentity` with `sub = system:serviceaccount:ns:sa`, and annotate the ServiceAccount. Pod Identity avoids per-cluster trust-policy edits, supports role reuse and session tags, while IRSA is still needed for Fargate (older) and non-EKS clusters. Apply least privilege and a dedicated ServiceAccount per app.

**Q6. How do you manage access of engineers to the cluster? (Access entries vs aws-auth)**
**A:** Use **Access Entries**: **EKS → cluster → Access tab → Create access entry** → choose the **IAM principal (an SSO role)**, type *Standard* → add **access policy** (`AmazonEKSViewPolicy` for devs scoped to namespaces, `AmazonEKSAdminPolicy` for the team leads, `ClusterAdmin` only for platform) → **Create**. Engineers run `aws sso login` then `aws eks update-kubeconfig`. Compared with **aws-auth ConfigMap**, access entries are API-managed, auditable in CloudTrail, IaC-friendly, can't lock you out via a bad YAML, and support migration through `API_AND_CONFIG_MAP` mode. For finer permissions, map to Kubernetes groups and use RBAC.

**Q7. How do you upgrade EKS from 1.xx to 1.xx+1 with zero downtime? Walk through it.**
**A:** (1) Check **Upgrade Insights** and `kubent/pluto` for removed APIs, the add-on compatibility and release notes. (2) Test in a lower environment with the same add-ons. (3) Ensure **PDBs, ≥2 replicas, topology spread**, and recent backups/GitOps state. (4) **EKS → cluster → Upgrade now** (one minor version only) and wait for `Active`. (5) Update **add-ons** (VPC CNI, CoreDNS, kube-proxy, CSI) and controllers (LB controller, Karpenter). (6) Upgrade nodes: **MNG → Update version** (rolling, respects PDBs), or Karpenter drift on the new AMI, or Auto Mode. (7) Validate (SLO dashboards, smoke tests). Rollback isn't possible for the control plane, hence blue/green clusters for risky upgrades.

**Q8. Karpenter vs Cluster Autoscaler: why did you choose Karpenter and how do you configure it safely?**
**A:** Karpenter provisions nodes **directly from pending pod requirements** (no per-type node groups), picks the cheapest fitting instance (including Spot and Graviton), starts in **tens of seconds** and **consolidates** underutilized nodes. Setup: install via Helm with an IAM role (Pod Identity), tag subnets/SGs with `karpenter.sh/discovery`, create an **EC2NodeClass** (AMI alias `al2023@latest` or pinned, role) and **NodePool** (requirements: `instance-category in [c,m,r]`, `capacity-type in [spot,on-demand]`, `limits.cpu`, `expireAfter: 336h`, **disruption budgets** such as `nodes: 10%` and no disruption in business hours). Run the Karpenter controller on a small managed node group or Fargate, and use **PDBs** to protect the workloads.

**Q9. How do you secure an EKS cluster end to end? Give a layered answer.**
**A:** **Identity**: SSO + access entries with least privilege, Pod Identity per ServiceAccount, IMDS hop limit 1. **Network**: private API endpoint, private nodes, **default-deny NetworkPolicies**, SGs for pods, WAF on the ALB, TLS everywhere (cert-manager/ACM). **Workload**: Pod Security Standards (restricted), **Kyverno/Gatekeeper** (no privileged, only trusted registries, required resource limits and signed images), read-only root FS, non-root. **Supply chain**: ECR scan + Inspector, cosign signatures, minimal images. **Data**: KMS envelope encryption, External Secrets/CSI driver from Secrets Manager. **Detection**: audit logs → CloudWatch, **GuardDuty EKS Runtime Monitoring**, Falco, Security Hub, alerts to on-call.

**Q10. How do you expose a service on EKS with ALB and HTTPS, and what are common failures?**
**A:** Install the **AWS Load Balancer Controller** with a Pod Identity/IRSA role (IAM policy from the AWS repo). Tag the subnets, then apply an `Ingress` with `ingressClassName: alb`, annotations `scheme: internet-facing`, `target-type: ip`, `listen-ports`, `certificate-arn` (ACM), `ssl-redirect: '443'`, `healthcheck-path`, and `group.name`. Failures: the **controller IAM permission errors** (check the controller logs), **missing subnet tags**, **targets unhealthy** (SG from ALB to pod/node ports, wrong health path, readiness probe), and the **ALB created but DNS not mapped** (use ExternalDNS). Verify with `kubectl describe ingress` and the target group health in the console.

**Q11. A node is `NotReady` or pods are crash looping/OOMKilled in production. How do you troubleshoot?**
**A:** For **NotReady**: `kubectl describe node` (conditions: `MemoryPressure`, `DiskPressure`, `NetworkUnavailable`), check kubelet/containerd logs through **SSM Session Manager**, the **VPC CNI** (`aws-node` pods, IP exhaustion), EC2 status checks and the node IAM/join permissions. Cordon/drain it and let Karpenter/ASG replace it. For **CrashLoopBackOff/OOMKilled**: `kubectl logs --previous`, `kubectl describe pod` (exit code 137 = OOM), compare **memory limit vs usage** in Prometheus, check probes that are too aggressive, config/secret errors, and recent deploys (`kubectl rollout undo`). Use dashboards on restarts, throttling and saturation, and add alerts and runbooks.

**Q12. How do you design a multi-tenant EKS platform for many product teams?**
**A:** Use **namespaces per team/environment** with **ResourceQuota/LimitRange**, **RBAC via access entries/groups**, **default-deny NetworkPolicies**, dedicated **NodePools with taints** for noisy/regulated workloads, and separate **Pod Identity roles** per team. Provide **golden paths**: Helm/Kustomize templates, Argo CD ApplicationSets, a policy set (Kyverno), standard observability (Prometheus, Grafana, logs) and cost allocation (**Kubecost/OpenCost**, labels, Split Cost Allocation). Strong isolation needs (e.g., regulated or hostile tenants) go to **separate clusters/accounts**. Define **SLOs and an upgrade cadence** that teams agree on.

**Q13. How do you reduce EKS cost without hurting reliability?**
**A:** Right-size **requests/limits** (VPA recommendations, Goldilocks), use **Karpenter consolidation** and Spot for stateless/batch workloads (with PDBs and multiple instance types), **Graviton** images (multi-arch builds), Savings Plans for the baseline, **scale non-prod to zero off-hours** (KEDA cron/Karpenter limits), single shared ALB per group, **VPC endpoints** (reduce NAT cost: ECR, S3, STS), topology-aware routing to cut cross-AZ traffic, log/metric retention and sampling, and **EKS extended support** avoidance by staying on supported versions. Track with **OpenCost/Kubecost** and a **cost per request/tenant** KPI.

**Q14. Explain how a request flows from the internet to a pod, and how a pod resolves DNS and reaches AWS APIs.**
**A:** Client → Route 53 (alias) → **CloudFront/WAF** (optional) → **ALB** in public subnets → target group with **pod IPs** (`target-type: ip`) → pod ENI/IP in private subnets (VPC CNI) → app. Inside the cluster, pods resolve names via **CoreDNS** (`svc.namespace.svc.cluster.local`, ClusterIP through kube-proxy iptables/IPVS) and the external names through the VPC resolver. To call AWS APIs, the pod uses the **Pod Identity/IRSA credentials** (temporary), and the traffic goes through **VPC endpoints** (private) or the NAT Gateway. Each hop has its own metrics/logs: ALB access logs, Flow Logs, CoreDNS metrics and app traces.
