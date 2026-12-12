# Sr Platform / DevOps Engineer – Real-Time Incident (Interview Guide)

> Companion to `SRE_Real_Time_Incident_Interview_Guide.md`. That one is an **application/SLO** incident. This one is a **platform / CI-CD / infrastructure** incident: the kind where the *platform itself* is the thing that broke, and many product teams are impacted at once.
>
> Stack: AWS EKS (primary), GKE + AKS (equivalents), Docker, Terraform, Jenkins, Prometheus, Grafana, Dynatrace, ECR/ACR/Artifact Registry.

---

## ISSUE WE ARE SOLVING (read this first)

### Issue Title
**SEV-1: Platform-wide failure during EKS 1.28 → 1.29 upgrade – pods stuck in ImagePullBackOff / ContainerCreating / Pending, and all Jenkins builds failing.**

### Problem Statement (one line)
A planned Kubernetes upgrade broke pod startup for many teams on the shared cluster and, at the same time, blocked CI/CD so hotfixes could not be shipped.

### What was broken (symptoms)
- ~35 % of pods not running (`ImagePullBackOff` ×420, `ContainerCreating` ×310, `Pending` ×140).
- Errors: `toomanyrequests: You have reached your pull rate limit` and `failed to assign an IP address to container`.
- Jenkins builds and agents failing for every team.
- 6 customer-facing services degraded.

### Business / Customer Impact
40 internal product teams blocked from deploying; customer-facing services degraded; no way to ship a fix because CI shared the same fault (circular dependency).

### Root Cause (short)
1. **Docker Hub anonymous rate limit** – new nodes with empty caches pulled everything through 3 shared NAT IPs.
2. **Subnet IP exhaustion** – small /24 subnets plus VPC CNI warm-IP behaviour while old and new nodes coexisted.
3. **Mass evictions** – no PodDisruptionBudgets and `max_unavailable_percentage = 33` drained too many nodes at once.
4. **CI on the same egress and registry** – Jenkins agents hit the same limit, so the pipeline needed to fix prod was also down.

### What we did to solve it
- **Immediate (mitigation):** froze the upgrade, protected tier-1 services, created an ECR pull-through cache + containerd mirror, freed IPs (`WARM_IP_TARGET`, delete orphan ENIs), resumed with `max_unavailable=1` – platform restored in ~90 min.
- **Short term:** Kyverno policies (approved registries, PDBs), Kaniko-based CI, break-glass Jenkins runners.
- **Long term (prevention):** all images via internal registry/cache, prefix delegation or secondary CIDR, blue/green node-group upgrades, IP-capacity and pull-failure alerts, upgrade windows based on global traffic.

### Result
Platform restored in ~90 min; next upgrades done with zero customer-visible incidents; 100 % of images from approved registries.

---

## 0. The 30-second Summary (say this first)

> "We run a **multi-tenant EKS platform** used by ~40 product teams. During a planned **EKS 1.28 → 1.29 upgrade** (Terraform-driven managed node group roll) at the start of a high-traffic week, pods across several namespaces got stuck in **ImagePullBackOff** and **ContainerCreating**, and at the same time **Jenkins builds started failing**, so teams couldn't even ship a hotfix. Root cause was a **chain**: (1) new nodes pulled base images from **Docker Hub anonymously** through a shared NAT IP and hit the **100-pulls/6h rate limit**; (2) the node roll drained too many nodes at once because several teams had **no PodDisruptionBudgets**, producing a pull/IP-allocation storm; (3) **/24 private subnets ran out of IPs** with the AWS VPC CNI warm-IP behaviour, giving `failed to assign an IP address to container`; (4) Jenkins agents pulled the same Docker Hub images through the same NAT, so **CI was blocked by the same root cause**. I paused the roll, cut over image pulls to an **ECR pull-through cache**, freed IPs, and resumed. Permanent fixes: registry mirroring + policy to block `docker.io`, prefix delegation / secondary CIDR, PDB enforcement via Kyverno, safer upgrade strategy, and IP-capacity alerts."

**Platform mindset phrase:** *"Our customers are internal engineers. A platform outage multiplies — one root cause, forty blast radii. So I optimise for blast-radius control, guardrails, and self-service, not heroics."*

---

## 1. Context & Why it mattered

| Item | Value |
|---|---|
| Platform | Shared EKS cluster `prod-use1-01`, 3 AZs, ~180 nodes, ~2,500 pods, 40 teams/namespaces |
| Change | Planned control plane + managed node group upgrade 1.28 → 1.29 (EKS 1.28 extended-support cost + CVE reasons) |
| Tooling | Terraform (`terraform-aws-modules/eks`), S3+DynamoDB state, Jenkins pipeline `platform-eks-upgrade` |
| Window | Tuesday 19:00 IST (considered "low" for India, but **US peak** for our product – wrong assumption) |
| Impact | ~35 % of pods in `Pending/ContainerCreating/ImagePullBackOff`, 6 customer-facing services degraded, **all CI pipelines failing** (can't deploy fixes) |
| Severity | SEV-1 (platform-wide, blocks recovery tooling) |

**Product-company points:**
- Internal platform = **product with internal customers**; its SLOs: cluster API availability 99.95 %, deploy pipeline success ≥ 98 %, pod scheduling latency p95 < 30 s.
- Change-management: we had a CAB approval, but our **window ignored the global traffic pattern**. Lesson: use traffic data, not office hours.
- **Blast radius**: shared cluster vs per-team clusters is a real design trade-off (cost vs isolation). Be ready to discuss.

---

## 2. Architecture

```
Developers → GitHub → Jenkins (K8s agents, Kaniko/Docker) → Registry (ECR) → ArgoCD/Helm → EKS
                                  │                              ▲
                                  └─ base images FROM docker.io ─┘ (the hidden dependency)

VPC 10.20.0.0/16
 ├─ private subnets (3 × /24 !)  ← pods use VPC-routable IPs (AWS VPC CNI)
 ├─ public subnets (NAT GW × 3, one EIP each)
 └─ Egress to Internet via NAT → Docker Hub (rate-limited per source IP)

IaC:      Terraform modules: vpc, eks, nodegroups, addons (vpc-cni, coredns, kube-proxy), karpenter
Observe:  Prometheus + Grafana (kube-state-metrics, node-exporter), Dynatrace Operator (OneAgent, ActiveGate)
```

Key concept: **the AWS VPC CNI gives every pod a real VPC IP (secondary ENI IPs)**. IP capacity of the subnet is therefore a *cluster capacity* limit — unlike overlay CNIs.

---

## 3. Timeline

| T (IST) | Event |
|---|---|
| 19:00 | Jenkins `platform-eks-upgrade` runs: control plane upgrade OK (~25 min, no data-plane impact). |
| 19:30 | Terraform applies new node group AMI/version. Managed node group rolling update, `max_unavailable_percentage = 33`. |
| 19:40 | Alert: `KubePodNotReady` and `KubeDeploymentReplicasMismatch` across many namespaces. Grafana "Cluster capacity" board red. |
| 19:45 | Slack: "my build failed: `toomanyrequests: You have reached your pull rate limit`". Multiple teams. |
| 19:48 | I declare **SEV-1**, become IC, platform on-call + 1 networking SME + comms lead. |
| 19:55 | Pause roll (suspend Jenkins job, set node group update to stop; cordon new nodes selectively). |
| 20:10 | Identify 3 concurrent causes (rate limit, IP exhaustion, no PDBs). |
| 20:25 | ECR pull-through cache for docker.io configured; critical workloads patched to ECR path. |
| 20:50 | Pending pods drain; IP pressure reduced by scaling down warm pool/clearing zombie ENIs. |
| 21:20 | Cluster stable, roll resumed with `max_unavailable=1` & surge. CI restored. |
| 22:30 | Upgrade complete. Incident closed. MTTR (platform restored): ~90 min; CI restored: ~85 min. |

---

## 4. Troubleshooting – step by step

### 4.1 Mindset: layered approach for platform issues
**Is it the control plane, data plane, network, registry, IaC, or the pipeline?** Use "what changed" (EKS upgrade), then check each layer from the symptom downward.

Symptoms bucketed first:
```bash
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded | wc -l
kubectl get pods -A -o json | jq -r '.items[] | select(.status.containerStatuses[]?.state.waiting != null) |
   .status.containerStatuses[].state.waiting.reason' | sort | uniq -c | sort -rn
```
Output: `ImagePullBackOff` ×420, `ContainerCreating` ×310, `Pending` ×140 — **three different failure modes** at once → don't assume one cause.

### 4.2 Symptom A – `ImagePullBackOff`
```bash
kubectl describe pod <pod> -n <ns> | sed -n '/Events/,$p'
# Failed to pull image "nginx:1.25": ... toomanyrequests: You have reached your pull rate limit.
```
Facts:
- Docker Hub anonymous limit: **100 pulls / 6 h per source IP** (200 for free authenticated, higher for paid). Our 3 NAT gateways = **3 source IPs** for the whole company.
- New nodes (fresh AMI) have **empty image cache** → every pod's image must be pulled → pull storm. Image caches were previously hiding that we depended on Docker Hub.
- `imagePullPolicy: Always` on many charts made it worse (pulls even if cached).
- Check manifest vs pull count (`HEAD` request on registry reports `ratelimit-remaining`):
```bash
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" | jq -r .token)
curl -s --head -H "Authorization: Bearer $TOKEN" https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest | grep -i ratelimit
# ratelimit-limit: 100;w=21600 / ratelimit-remaining: 0;w=21600
```
(A HEAD request doesn't count as a pull — good detail for interviewers.)

### 4.3 Symptom B – `ContainerCreating` (IP exhaustion)
```bash
kubectl describe pod <pod> | grep -A5 Events
# FailedCreatePodSandBox: ... plugin type="aws-cni" ... failed to assign an IP address to container
kubectl -n kube-system logs ds/aws-node -c aws-node | grep -i "no available ip\|InsufficientFreeAddressesInSubnet"
aws ec2 describe-subnets --subnet-ids <ids> --query 'Subnets[].[SubnetId,AvailabilityZone,AvailableIpAddressCount]'
```
Result: private subnets had `AvailableIpAddressCount` **< 15** in two AZs.

Why: /24 = 251 usable IPs. VPC CNI default `WARM_ENI_TARGET=1` keeps a **whole spare ENI's worth of IPs** (e.g., 10–30 IPs) attached to **every node**, whether or not used. During the roll: old + new nodes coexist (surge) → both hold IPs → subnet drained. Also **zombie ENIs** from terminated nodes held IPs for a while.

Also per-node pod limit: `max pods = ENIs × (IPs per ENI − 1) + 2` (e.g., m5.large: 3×(10−1)+2 = 29). Check `kubectl get node -o json | jq '.items[].status.allocatable.pods'`.

### 4.4 Symptom C – Pods Pending
```bash
kubectl describe pod <pod> | grep -A6 Events
# 0/180 nodes available: 60 Insufficient cpu, 40 node(s) had untolerated taint, 30 Too many pods
kubectl get nodes -o wide ; kubectl describe node <n> | grep -A10 "Allocated resources"
```
Causes: nodes being drained but new ones **NotReady** (can't get IPs / pull `aws-node`, `kube-proxy` images from public registry), `Too many pods`, evicted pods rescheduled all at once.

### 4.5 Why did the roll hurt so much? PDBs
```bash
kubectl get pdb -A | wc -l          # only 11 of ~110 deployments had a PDB
```
Without PDB, node drain **evicts all replicas of a service at once** if they share a node/AZ. With `max_unavailable_percentage=33` ≈ 60 nodes at once → lots of evictions → a thundering herd of image pulls + IP allocations.

### 4.6 Symptom D – Jenkins failures (same root cause)
```
#4 [internal] load metadata for docker.io/library/maven:3.9-eclipse-temurin-17
ERROR: toomanyrequests: You have reached your pull rate limit
```
- Jenkins agents were **K8s pods on the same cluster**, building Docker images with `FROM docker.io/...` → same NAT IPs, same rate limit.
- Subtle: Jenkins agent pods also themselves needed to pull `jenkins/inbound-agent` from Docker Hub → agents couldn't even start.
- This is the **"platform depends on itself" problem** (circular dependency): the tool to fix prod was broken by the same fault. Mitigation: **break-glass** path (pre-baked images in ECR, a separate small management cluster/EC2 Jenkins agent not subject to the issue).

### 4.7 Dynatrace / Grafana usage
- **Grafana** (Prometheus): `kube_pod_status_phase`, `kube_pod_container_status_waiting_reason{reason="ImagePullBackOff"}`, `kube_node_status_condition`, scheduler `scheduler_pending_pods`, `apiserver_request_duration_seconds`.
- **Dynatrace**: Kubernetes workloads view → "Pods not ready" + Davis problem listing **multiple impacted services with common root cause "Kubernetes cluster – node events"**; Smartscape showed services all on recycled nodes; deployment events show upgrade started 19:30. Helps answer *"which business services are affected"* quickly to prioritise (checkout > internal tools).
- **Prioritisation**: used Dynatrace service tiering/tags (`tier:1`) to **fix tier-1 workloads first** (manually patched their image paths and bumped priority via `PriorityClass`).

```promql
# Pods stuck due to image pull
sum(kube_pod_container_status_waiting_reason{reason=~"ImagePullBackOff|ErrImagePull"}) by (namespace)
# Pods pending > 5m
sum(kube_pod_status_phase{phase="Pending"}) by (namespace)
# Node readiness
sum(kube_node_status_condition{condition="Ready",status!="true"})
```

---

## 5. Mitigation (what I did, in order, and why)

1. **Stop making it worse** – Abort Jenkins upgrade job; `aws eks update-nodegroup-config` to stop further roll; set `cluster-autoscaler`/Karpenter consolidation off to avoid more churn. *(Rule: freeze the change that triggered it.)*
2. **Protect tier-1** – Cordon problem nodes, ensure tier-1 deployments have replicas on healthy old nodes; raised `PriorityClass` so critical pods preempt low-priority batch.
3. **Registry fix (the core)** – Create **ECR pull-through cache** for Docker Hub (with credentials in Secrets Manager) and for `registry.k8s.io`, `quay.io`, `ghcr.io`:
```hcl
resource "aws_ecr_pull_through_cache_rule" "dockerhub" {
  ecr_repository_prefix = "docker-hub"
  upstream_registry_url = "registry-1.docker.io"
  credential_arn        = aws_secretsmanager_secret.dockerhub.arn
}
```
   Images then pulled as `<acct>.dkr.ecr.us-east-1.amazonaws.com/docker-hub/library/nginx:1.25`. For immediate relief, used containerd **registry mirror** config on nodes (via launch template user data) and a mutating policy to rewrite image registry (Kyverno) so teams didn't have to edit charts mid-incident.
4. **Free IPs** – scale down non-prod namespaces (`kubectl scale`), delete orphaned ENIs (`available` status ENIs tagged `cluster.k8s.amazonaws.com/name`), set `WARM_IP_TARGET=5` + `MINIMUM_IP_TARGET=10` instead of whole-ENI warm pool:
```bash
kubectl set env ds aws-node -n kube-system WARM_ENI_TARGET=0 WARM_IP_TARGET=5 MINIMUM_IP_TARGET=10
```
5. **Resume the roll safely** – `max_unavailable = 1`, one AZ at a time, `kubectl drain` respecting PDBs, wait on SLO health between batches.
6. **Communicate** – Status page for internal customers, Slack incident channel, updates every 15 minutes, explicit ask: "don't re-run failed builds yet" (to stop hammering the rate limit).

---

## 6. Root Cause (5 Whys)

1. Why were pods failing? → Image pulls rate-limited + no IPs + mass evictions.
2. Why rate-limited? → Hundreds of nodes/pods/builds pulling anonymously from Docker Hub via 3 NAT IPs; new nodes had cold caches.
3. Why did this only show now? → Node image caches had masked the dependency; upgrade invalidated all caches simultaneously.
4. Why mass evictions? → No PDBs enforced; aggressive `max_unavailable` percentage; no surge-by-AZ strategy.
5. Why IP exhaustion? → Small /24 subnets, default VPC CNI warm pool, no capacity alerts or capacity review in the upgrade runbook.
6. Why did CI break too? → CI shared the same egress IPs and the same public registry dependency; no break-glass pipeline.

**Root cause (system-level):** unmanaged external dependency (Docker Hub) + insufficient network capacity planning + unsafe upgrade strategy + lack of platform guardrails.

---

## 7. Permanent fixes (Corrective & Preventive actions)

| Area | Action |
|---|---|
| Registry | All pulls through **ECR pull-through cache** (AWS), **ACR cache rules** (Azure), **Artifact Registry remote repositories** (GCP). Mirror base images in internal "golden image" repo, scanned (Trivy/Inspector), signed (cosign). |
| Policy | **Kyverno/OPA Gatekeeper**: deny images not from approved registries; require `imagePullPolicy: IfNotPresent` w/ immutable tags or digests; require resource requests, PDBs for replicas > 1, labels (`team`, `tier`). |
| Network | Add **secondary CIDR 100.64.0.0/16** + **custom networking** for pods, or **prefix delegation** (`ENABLE_PREFIX_DELEGATION=true`, /28 per ENI slot) – tens of times more IPs per node; bigger subnets (/19) in Terraform module; alert at 75 % subnet usage. Consider IPv6 clusters long-term. |
| Upgrade strategy | **Blue/green node groups**: create new node group (new version) alongside old, cordon old, drain by AZ respecting PDBs, then delete — easy rollback. Pre-pull critical images (DaemonSet pre-puller / baked in AMI via Packer). Canary on a **non-prod mirror cluster** first, plus preflight checks (deprecated API scan with `pluto`/`kubent`, addon compatibility). |
| Capacity | Karpenter/Cluster Autoscaler tuned; Dynatrace/Prometheus capacity dashboards (IPs, pods per node, ENIs, pull rates); quota checks (`aws service-quotas`) pre-upgrade. |
| CI/CD | Jenkins agents from ECR; **Kaniko/BuildKit rootless** (no Docker socket); build cache in ECR; **break-glass agent** outside cluster; pipeline `preflight` stage verifying registry access; builds use internal mirror only. |
| Process | Change windows based on **global traffic**; upgrade runbook with go/no-go checklist, rollback plan, explicit comms; "game day" upgrade rehearsals; error-budget check before platform changes. |
| Terraform | Enforce `plan` review; module inputs validated; `lifecycle { create_before_destroy = true }` on node groups; `update_config { max_unavailable = 1 }`; pin addon versions. |

### Sample Terraform (safer managed node group)
```hcl
module "eks_nodes_v129" {
  source          = "terraform-aws-modules/eks/aws//modules/eks-managed-node-group"
  name            = "ng-v129-${var.az_suffix}"
  cluster_name    = module.eks.cluster_name
  cluster_version = "1.29"
  subnet_ids      = [var.private_subnet_by_az[var.az]]
  min_size = 3  max_size = 30  desired_size = 6

  update_config = { max_unavailable = 1 }

  launch_template_use_name_prefix = true
  pre_bootstrap_user_data = <<-EOT
    # containerd registry mirror -> ECR pull-through cache
    mkdir -p /etc/containerd/certs.d/docker.io
    cat > /etc/containerd/certs.d/docker.io/hosts.toml <<EOF
    server = "https://registry-1.docker.io"
    [host."https://${var.account}.dkr.ecr.${var.region}.amazonaws.com/v2/docker-hub"]
      capabilities = ["pull","resolve"]
      override_path = true
    EOF
  EOT

  lifecycle { create_before_destroy = true }
}
```

### Sample Kyverno policies
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: restrict-image-registries }
spec:
  validationFailureAction: Enforce
  rules:
  - name: only-approved-registries
    match: { any: [{ resources: { kinds: [Pod] } }] }
    validate:
      message: "Images must come from our ECR (use pull-through cache for public images)."
      pattern:
        spec:
          containers:
          - image: "123456789012.dkr.ecr.*.amazonaws.com/*"
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: require-pdb-for-ha }
spec:
  validationFailureAction: Audit   # move to Enforce after teams remediate
  background: true
  rules:
  - name: deployment-with-replicas-needs-pdb
    match: { any: [{ resources: { kinds: [Deployment] } }] }
    preconditions: { all: [{ key: "{{ request.object.spec.replicas }}", operator: GreaterThan, value: 1 }] }
    validate:
      message: "Add a PodDisruptionBudget for HA workloads."
      deny: {}   # implemented via generate/audit report in practice
```
(In practice: *generate* a default PDB with Kyverno `generate` rule, or enforce via CI lint with `kube-score`/`conftest`.)

### Sample Jenkins `preflight` + Kaniko
```groovy
stage('Preflight') {
  steps {
    sh '''
      aws ecr describe-pull-through-cache-rules >/dev/null
      crane manifest $ECR/docker-hub/library/maven:3.9-eclipse-temurin-17 >/dev/null
    '''
  }
}
stage('Build (Kaniko)') {
  steps {
    container('kaniko') {
      sh '''/kaniko/executor --context=$WORKSPACE --dockerfile=Dockerfile \
            --destination=$ECR/checkout:$GIT_COMMIT \
            --cache=true --cache-repo=$ECR/cache --snapshot-mode=redo'''
    }
  }
}
```

### Alerts (Prometheus)
```yaml
- alert: PodsImagePullFailing
  expr: sum(kube_pod_container_status_waiting_reason{reason=~"ImagePullBackOff|ErrImagePull"}) > 10
  for: 5m
- alert: SubnetIPsLow            # via cloudwatch/yet-another-exporter or custom exporter
  expr: aws_subnet_available_ip_address_count < 0.2 * aws_subnet_total_ip_count
  for: 10m
- alert: NodeNotReadyMany
  expr: sum(kube_node_status_condition{condition="Ready",status!="true"}) > 3
  for: 5m
- alert: SchedulerPendingPods
  expr: sum(scheduler_pending_pods{queue="unschedulable"}) > 20
  for: 10m
```

---

## 8. Docker – depth you must have for this incident

- **Image = layers (union FS) + manifest + config**; content-addressable by digest (`sha256`). Tags are mutable; **digests are immutable** → pin in prod.
- **Multi-stage builds** reduce size & attack surface: `FROM maven AS build` … `FROM gcr.io/distroless/java17`.
- **Layer cache ordering**: copy `pom.xml`, resolve deps, then copy source → faster builds, fewer pulls.
- **Pull flow**: kubelet → CRI (containerd) → registry auth → manifest → layers (parallel) → unpack to snapshotter. Rate-limit applies to **manifest GETs**.
- **Docker-in-Docker vs Kaniko/BuildKit**: mounting `/var/run/docker.sock` or privileged DinD is a security risk (root on node); use **Kaniko/BuildKit rootless/Buildah** in CI pods.
- **K8s removed dockershim (1.24)** — runtime is containerd; `docker ps` on nodes won't work; use `crictl ps/images/pull`, `ctr -n k8s.io`.
- **imagePullPolicy**: `Always` (checks registry each start), `IfNotPresent`, `Never`. Default is `Always` for `:latest`/no tag.
- **Image GC** by kubelet at disk 85 % (`imageGCHighThresholdPercent`).
- **Security**: scan (Trivy), non-root user, read-only FS, drop capabilities, SBOM, cosign signing, admission verification.

---

## 9. Cloud equivalents

| Concern | AWS | Azure | GCP |
|---|---|---|---|
| Registry | ECR (+ pull-through cache) | ACR (cache rules, artifact cache) | Artifact Registry (remote repos) |
| K8s | EKS (managed NG / Karpenter) | AKS (node pools, surge upgrades) | GKE (surge, blue-green node pool upgrades, release channels) |
| Pod networking | VPC CNI (VPC IPs) – IP exhaustion | Azure CNI (VNet IPs) / **CNI Overlay** | VPC-native (alias IP ranges) – secondary range exhaustion |
| Upgrade control | `update_config.max_unavailable`, blue/green NG | `max-surge`, node image upgrade, maintenance windows | `maxSurge/maxUnavailable`, maintenance windows & exclusions |
| Egress limits | NAT GW port allocation | SNAT ports / NAT Gateway | Cloud NAT min ports |
| Capacity checks | Service Quotas, subnet IP count | Subscription vCPU quota, subnet size | Quotas, secondary range size |
| Policy | Kyverno/Gatekeeper, SCP, Config | **Azure Policy for AKS** (Gatekeeper) | Policy Controller, Org Policy |

GKE note: release channels auto-upgrade; use **maintenance exclusions** during peak. AKS: use **planned maintenance** + `kubectl drain` respect for PDB (AKS upgrade fails/blocks if PDB prevents eviction — "UpgradeFailed: PDB" — know this!).

---

## 10. Other platform/DevOps incidents (short STAR bullets)

1. **Terraform apply destroyed/replaced a resource** – a renamed resource in a module forced replacement (e.g. RDS or LB). Prevention: always read `plan` for `-/+ forces replacement`, use `moved {}` blocks, `prevent_destroy`, `create_before_destroy`, CI plan approval.
2. **Terraform state lock / split state** – two pipelines applying concurrently. Fix: single backend with locking, pipeline concurrency control (`disableConcurrentBuilds`), separate state per environment/component (blast radius), `terraform force-unlock` only after verifying.
3. **Jenkins controller down / disk full** – JENKINS_HOME on small EBS; fix with JCasC, ephemeral agents, log rotation, backups to S3, Controller on K8s with PVC and probes, plugin pinning with update-center staging.
4. **Jenkins plugin upgrade broke pipelines** – pin versions, test in staging Jenkins, `plugins.txt` in image build, rollback image.
5. **cert-manager / webhook outage blocked all deploys** – admission webhook with `failurePolicy: Fail` and no replicas → API denied pod creation cluster-wide. Fix: `failurePolicy: Ignore` for non-critical, exclude `kube-system`, `namespaceSelector`, HA replicas, timeouts.
6. **etcd/API server latency** – too many CRDs/events/large ConfigMaps or a controller hot-looping list calls. Check `apiserver_request_duration_seconds`, APF (priority & fairness) `apiserver_flowcontrol_*`; fix the noisy client.
7. **CoreDNS overload during node roll** – DNS replicas evicted simultaneously; fix PDB + anti-affinity + NodeLocal DNSCache.
8. **PVC stuck / EBS AZ affinity** – pod rescheduled to different AZ; volumes zonal. Use topology-aware scheduling, `WaitForFirstConsumer`, StatefulSet spread.
9. **Cost spike** – forgotten GPU nodes / NAT data transfer / cross-AZ traffic; use Kubecost/OpenCost, tags, budgets, Karpenter consolidation, VPC endpoints for S3/ECR (save NAT cost + fewer failure points).
10. **Secret leak in Jenkins logs** – rotate, enforce credential masking, use short-lived OIDC creds (IRSA/Workload Identity/Federated creds) instead of static keys.

---

## 11. Concepts to explain fluently

- **Platform engineering** = golden paths, self-service (Backstage/templates), guardrails not gates, internal-customer SLOs, documentation & adoption metrics.
- **DORA metrics** – deployment frequency, lead time, change failure rate, MTTR. Platform improves these.
- **GitOps** – Git is the source of truth; ArgoCD/Flux reconcile; drift auto-corrects; audit by commits; rollback = revert.
- **Immutable infrastructure** – replace nodes (blue/green) rather than patch in place.
- **Blast radius control** – per-env/per-account separation, cell-based architecture, progressive rollout, rings of upgrade (dev → stage → prod-canary → prod).
- **K8s upgrade order** – control plane → addons (CoreDNS, kube-proxy, CNI, CSI) → node groups; never skip minor versions; check API deprecations; respect version skew (kubelet ≤ API server by up to 2–3 minor versions).
- **Terraform at scale** – remote state, module versioning, workspaces vs directories, Terragrunt/Atlantis, policy as code (Sentinel/OPA/Checkov), drift detection, secrets handling, import, `moved`, provider pinning.
- **Jenkins at scale** – controller HA/backup, ephemeral K8s agents, shared libraries, JCasC, credential binding, pipeline-as-code, quality gates, artifact immutability, promotion across environments.
- **Observability strategy** – Prometheus for infra/K8s + alerting, Grafana for dashboards, Dynatrace for auto-discovery/tracing/RCA; platform SLO dashboards; deployment markers.

---

## 12. Cross-question bank (model answers)

**Q1. Why was the Docker Hub limit a surprise after years of running?**
A: Node image caches hid it. Pulls were rare and spread out. The upgrade rebuilt all nodes at once, so every image was re-pulled from a handful of NAT IPs. Hidden dependencies surface during mass-restart events — so we treat "can I cold-start the entire cluster from scratch?" as a design test.

**Q2. How do you check the Docker Hub rate limit without consuming it?**
A: HEAD request to the manifest endpoint with a token; response headers `ratelimit-limit` and `ratelimit-remaining`. HEAD doesn't count.

**Q3. Why did IPs run out if pods were few?**
A: VPC CNI pre-allocates IPs (warm ENI). Each node holds spare IPs; double fleet during surge upgrade; /24 subnets are tiny; zombie ENIs delay release. Fix with `WARM_IP_TARGET`, prefix delegation, bigger/secondary CIDR, custom networking.

**Q4. Prefix delegation – trade-offs?**
A: Assign /28 prefixes (16 IPs) per slot → far more pods per node and fewer API calls. Needs Nitro instances, contiguous /28 blocks in subnet (fragmentation can fail allocation → use dedicated subnet/CIDR reservation), and you may need to raise `max-pods` in kubelet args.

**Q5. How do you upgrade EKS with zero downtime?**
A: Pre-checks (deprecated APIs, addon compat, quotas, IP capacity, PDBs), rehearse in lower env, control plane first, upgrade addons, then **new node group (blue/green)** or managed rolling with `max_unavailable=1`; drain respects PDBs; watch SLOs between batches; keep rollback (old node group) until verified; schedule by global traffic; notify teams.

**Q6. Can you roll back a control plane upgrade?**
A: No — EKS/AKS/GKE control plane minor upgrades are one-way. That's why rehearsal and node-level blue/green rollback matter; you can roll back **node groups**, not the control plane.

**Q7. What is a PDB and what happens without one / with a bad one?**
A: Limits voluntary disruptions (drain, upgrades). Without: all replicas may be evicted. Too strict (`minAvailable=100%` or `maxUnavailable=0`) blocks drains/upgrades forever. Right: `maxUnavailable: 1` or `minAvailable: N-1`, with ≥2 replicas, and spread constraints across zones.

**Q8. How did you prioritise during a platform-wide outage?**
A: Business impact tiers: tier-1 revenue services → tier-2 internal critical → batch/dev. Used PriorityClass/preemption, scaled down non-prod, and patched tier-1 first. Dynatrace service tags told me who's impacted.

**Q9. How do you make CI not depend on the cluster it deploys to?**
A: Break-glass runners in separate infra (EC2/another cluster/account), mirrored base images, pre-baked agent images, registry independence, credentials via OIDC. Also pipeline preflight and status dashboards for CI.

**Q10. Kaniko vs Docker-in-Docker?**
A: DinD/socket mounting = privileged, root-equivalent on node, cache lost per pod, slower. Kaniko/BuildKit/Buildah run rootless in userspace, registry-based cache, safer for multi-tenant CI. Trade-off: Kaniko slower on some builds, limited features vs BuildKit.

**Q11. How do you stop teams using Docker Hub directly without blocking them?**
A: Policy in **audit mode** first with reports → notify teams → mutate/rewrite to mirror as a transitional measure → enforce. Provide a golden-image catalogue and docs. Guardrails with a migration path (platform-as-product approach).

**Q12. Terraform: how did you avoid a surprise replacement on the node group?**
A: Review `plan` for `forces replacement`; use `create_before_destroy` and name prefixes; separate node group per AZ/version; apply in stages with `-target` only in emergencies (and reconcile later); plan approval via PR.

**Q13. Pods pending but nodes have capacity — what else?**
A: Taints/tolerations, affinity/anti-affinity, topology spread, PVC zone, ResourceQuota/LimitRange, max pods/IP limits (CNI), priority/preemption, scheduler errors (`kubectl describe`, scheduler logs).

**Q14. How do you do capacity planning for the platform?**
A: Track requests vs allocatable, pods/node, IP utilisation, ENIs, API server QPS, etcd size, node churn; forecast with Prometheus `predict_linear`; headroom policy (20–30 %); load-test upgrade scenarios; quotas pre-approved.
```promql
predict_linear(aws_subnet_available_ip_address_count[6h], 24*3600) < 0
```

**Q15. How do you keep Terraform and Kubernetes (GitOps) responsibilities separate?**
A: Terraform: cloud infra, cluster, node groups, IAM, networking, base addons. GitOps (Argo/Flux): in-cluster workloads/config. Avoid Terraform managing frequently-changing k8s resources; avoid circular dependencies; outputs/remote state data sources for wiring.

**Q16. Multi-cloud: what stays common?**
A: Terraform modules with provider-specific implementations behind consistent interfaces, Kubernetes API, Helm/Argo, OpenTelemetry/Prometheus, Kyverno policies, OIDC federation, same SLOs. Don't force lowest common denominator on data services; manage differences deliberately.

**Q17. What metrics prove the improvement?**
A: Upgrade duration & failure rate, change failure rate, MTTR, % images from approved registries (target 100 %), pull-failure count (0), subnet IP utilisation < 60 %, pipeline success rate, p95 pod scheduling latency, number of teams with PDBs/probes/limits.

**Q18. What would you do differently?**
A: Rehearse the upgrade on a prod-like cluster with cold caches; treat all external dependencies as risks to mirror; have capacity & PDB preflight checks as automated gates in the pipeline; choose windows from traffic telemetry; communicate earlier to product teams.

---

## 13. Command cheat-sheet

```bash
# Registry / runtime
crictl images ; crictl pull <img> ; crictl ps -a ; journalctl -u containerd -n 100
kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' | tr ' ' '\n' | sort | uniq -c | sort -rn | head -30

# Node / CNI / IP
kubectl -n kube-system get ds aws-node -o yaml | grep -A1 -E "WARM|PREFIX|MINIMUM"
kubectl get node -o custom-columns=NAME:.metadata.name,PODS:.status.allocatable.pods,AZ:.metadata.labels.topology\\.kubernetes\\.io/zone
aws ec2 describe-network-interfaces --filters Name=status,Values=available Name=description,Values="aws-K8S-*" --query 'NetworkInterfaces[].NetworkInterfaceId'

# Upgrades
aws eks describe-update --name <c> --update-id <id>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=300s
pluto detect-all-in-cluster ; kubent                       # deprecated API scan
kubectl get pdb -A ; kubectl get nodes -L eks.amazonaws.com/nodegroup,node.kubernetes.io/instance-type

# Terraform
terraform plan -out=tfplan | tee plan.txt ; grep -E "must be replaced|forces replacement" plan.txt
terraform state list | grep nodegroup ; terraform apply tfplan

# Azure / GCP equivalents
az aks nodepool upgrade --max-surge 33% ... ; az acr cache create ...
gcloud container node-pools update --max-surge-upgrade=1 --max-unavailable-upgrade=0 ...
```

---

## 14. 2-minute STAR answer

- **Situation:** Planned EKS 1.28→1.29 upgrade on a 40-team multi-tenant cluster; mid-roll, 35 % of pods failed to start and all Jenkins builds failed.
- **Task:** As platform on-call/IC, restore the platform fast, protect tier-1 services, then fix the underlying design.
- **Action:** Froze the change; classified symptoms into three distinct failures (rate-limited pulls, subnet IP exhaustion, mass evictions without PDBs); prioritised tier-1 using Dynatrace tags + PriorityClass; set up ECR pull-through cache + containerd mirror; tuned VPC CNI warm IP settings and freed ENIs; resumed upgrade with `max_unavailable=1`. Afterwards: Kyverno registry/PDB policies, prefix delegation + secondary CIDR, blue/green node group upgrade pipeline in Jenkins/Terraform, Kaniko-based CI with break-glass runners, IP/pull alerts, traffic-based change windows.
- **Result:** Platform restored in ~90 min; next two upgrades (1.30, 1.31) done with **zero customer-visible incidents**, upgrade time cut from 4 h to 2 h, 100 % of images now from approved registries, pull failures = 0, and teams adopted PDB defaults via generated policy.

> Tip: When answering, always state **(1) what I observed, (2) hypothesis, (3) how I validated, (4) action, (5) result** — and close with the **preventive guardrail**. That's the platform/product mindset interviewers look for.
