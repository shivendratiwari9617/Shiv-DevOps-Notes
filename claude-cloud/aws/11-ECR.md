# 11. Amazon ECR (Elastic Container Registry)

## Main Service – Amazon ECR
ECR is a **fully managed, regional, OCI-compliant container registry** that stores Docker/OCI images, Helm charts and other OCI artifacts. Image layers are stored durably in **S3 (managed by AWS)**, access is controlled with **IAM and repository policies**, and clients authenticate with a **12-hour token**. It adds **vulnerability scanning, lifecycle management, replication, pull-through cache and encryption**, and integrates natively with EKS, ECS, Fargate, Lambda (container images), CodeBuild and Inspector. There is no server to run, and you pay for storage and data transfer out.

---

## Entities and Sub-Entities

### 1. Private Registry
- Each AWS account has one **private registry per region** (`<account-id>.dkr.ecr.<region>.amazonaws.com`) which holds many repositories. Registry-level settings: **scanning configuration, replication configuration, pull-through cache rules, registry permissions policy**.
- Images are **regional**. For multi-region apps replicate them (or pull cross-region at a data-transfer cost).

### 2. Repository
- A named collection of images, usually one per service/image (`payments/api`). Settings: **tag mutability** (mutable/immutable), **encryption** (AES-256 by default, or **KMS CMK**), **scan on push**, **lifecycle policy**, **repository policy** (resource-based).
- **Repository creation templates** apply default settings (immutability, encryption, lifecycle, permissions) to repositories created automatically (pull-through cache and replication), which enforces governance at scale.

### 3. Images: Manifest, Layers, Tags and Digests
- An image = **manifest** (JSON listing the config and layers) + **layers** (content-addressable, shared and deduplicated across images). A **digest** (`sha256:...`) is the immutable identity, while a **tag** is a movable pointer.
- **Multi-arch images** use a manifest list/OCI index (amd64 + arm64, built with `docker buildx`), which is needed to run on Graviton and x86 with the same tag.
- **Best practice**: deploy by **digest or an immutable tag (git SHA / semver)**, never rely on `latest`.

### 4. Tag Immutability
- With **immutable tags**, a tag can't be overwritten (a push of an existing tag fails). This guarantees that `v1.4.2` always means the same bits (reproducibility, auditability, safe rollbacks).
- Optional **exclusion filters** let you keep mutable tags like `latest`/`dev-*` while the rest stay immutable.

### 5. Lifecycle Policies
- JSON rules with **priority, selection (tagStatus: tagged/untagged/any, tagPrefixList/tagPatternList, countType: `imageCountMoreThan` / `sinceImagePushed`)** and an **action (expire)**. They run automatically (~every 24 h) and control storage cost.
- Typical rules: expire **untagged images after 7 days**, keep the **last 30 `release-*` images**, expire `pr-*` images after 14 days. Use the **preview** feature before applying, as expired images can't be recovered. Rules are evaluated by priority, and an image matched by a higher-priority rule is not evaluated by the lower ones.

### 6. Authentication and Authorization
- **Authentication**: `aws ecr get-login-password --region <r> | docker login --username AWS --password-stdin <registry>` (token valid **12 hours**; `ecr:GetAuthorizationToken` on `*`). EKS/ECS use the node/task/Pod role, and the kubelet **ECR credential provider** fetches tokens automatically.
- **Authorization** layers: **IAM identity policy** (`ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability` for pull; add `PutImage`, `InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload` for push) plus an optional **repository policy** (resource-based) that grants cross-account access or restricts by `aws:PrincipalOrgID`. Cross-account needs **both sides to allow**.
- Use **separate roles**: CI push role (write to specific repos), runtime pull role (read only), admin role (policy/lifecycle).

### 7. Image Scanning (Basic and Enhanced)
- **Basic scanning**: OS-package CVE scan on push or manual. **Enhanced scanning** (powered by **Amazon Inspector**): **continuous** scanning of OS **and programming-language packages** (Java, Node, Python, Go...), re-evaluates automatically when new CVEs are published, supports **scan on push** or continuous scan with an inclusion filter, and sends findings to **Inspector, Security Hub and EventBridge**.
- Findings have severity (Critical/High/Medium/Low) and **CVSS/EPSS-based scoring**. Gate your pipeline on severity and use **EventBridge events** (`ECR Image Scan` / Inspector finding) to alert and open tickets.

### 8. Replication (Cross-Region and Cross-Account)
- **Registry-level replication rules** automatically copy images pushed to matching repositories (**repository filters by prefix**) to other regions and/or accounts, for **DR, lower pull latency and fewer cross-region transfer costs**.
- The destination registry needs a **registry permissions policy** allowing `ecr:CreateRepository` and `ecr:ReplicateImage` from the source account. Replication only copies **images pushed after** the rule is created, and it also replicates the repo settings via a template.

### 9. Pull-Through Cache
- A cache rule maps a **namespace prefix** in your registry to an **upstream registry** (**Docker Hub, Quay, GitHub Container Registry, Kubernetes registry (registry.k8s.io), ECR Public, GitLab, Azure Container Registry**). The first pull fetches and caches the image in ECR, and later pulls are served from ECR, so there are no **Docker Hub rate-limit** failures, with faster and private pulls.
- Docker Hub, GitHub and GitLab upstreams need **credentials stored in Secrets Manager**. Combine with **enhanced scanning** on the cached repos and a lifecycle policy to control size, and set the cache refresh behavior (ECR re-checks upstream for newer content for tags at most every 24 h).

### 10. ECR Public
- A **public registry** (`public.ecr.aws/<alias>/<repo>`) with the **Gallery** for sharing open-source/official images, with anonymous pulls and a high bandwidth allowance. It is a separate service from private ECR (global, with `us-east-1` API).
- Use private ECR for production workloads, and ECR Public for distributing open-source images or base images.

### 11. Encryption and Network Access (VPC Endpoints)
- Images are encrypted at rest (**AES-256 or KMS CMK** per repository, and the key can't be changed later), and in transit over TLS.
- **Private connectivity**: for nodes in private subnets without NAT use the interface endpoints **`com.amazonaws.<r>.ecr.api`** and **`ecr.dkr`** plus the **S3 gateway endpoint** (layers are downloaded from S3, so the endpoint policy must allow the ECR S3 bucket `prod-<region>-starport-layer-bucket`). This removes NAT data processing cost and the internet exposure.

### 12. Image Signing and Supply Chain Security
- **Notation / AWS Signer** and **Sigstore cosign** store signatures as **OCI artifacts** next to the image (referrers). A cluster admission controller (**Kyverno, Gatekeeper/Ratify, Sigstore policy-controller**) verifies signatures and rejects unsigned or untrusted images.
- Add **SBOMs** (Syft/Inspector SBOM export), **provenance attestations** (SLSA), minimal/distroless base images and a golden base-image pipeline with regular rebuilds.

### 13. OCI Artifacts, Helm Charts and Events
- ECR stores **Helm charts** (OCI format, `helm push oci://...`) and other OCI artifacts (policies, SBOMs, ML models), so one registry serves images and charts.
- **EventBridge events**: `ECR Image Action` (PUSH/DELETE), `ECR Image Scan` (complete), `ECR Pull Through Cache Action`, and `ECR Replication Action`. Use them to trigger deployments, notifications or compliance workflows. **CloudTrail** records API calls, and **CloudWatch usage metrics** track pull/push counts.

### 14. Limits and Cost Model
- Storage billed per GB-month, data transfer out of the region/internet billed (in-region transfer to EC2/EKS/ECS is free), plus enhanced scanning (Inspector pricing) and pull-through cache storage.
- Key quotas: images per repository (default 100,000), layers per image, layer size limit (up to 52 GB), the rate of API calls (`GetAuthorizationToken`, `BatchGetImage`). Cost levers: lifecycle policies, small images, shared layers, replicate only what's needed.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an ECR repository and push your first image from the console and CLI? Step by step.**
**A:** **ECR → Private registry → Repositories → Create repository** → **Visibility: Private**, **Repository name** (`payments/api`), **Tag immutability: Enabled**, **Encryption: AWS KMS** (choose a CMK) → **Create**. Select the repository → click **View push commands** and run: `aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <acct>.dkr.ecr.ap-south-1.amazonaws.com`, then `docker build -t payments/api:1.0.0 .`, `docker tag payments/api:1.0.0 <acct>.dkr.ecr...amazonaws.com/payments/api:1.0.0`, `docker push ...`. Also turn on **Scan on push** in the repo or registry settings.

**Q2. How do you design the tagging and promotion strategy for images across dev, staging and prod?**
**A:** Build **once**, and promote the **same digest**. CI tags the image with the **git commit SHA** (immutable) and semver on release, and never deploys `latest`. Dev, stage and prod pull the same image by SHA/digest, while the GitOps repo records the digest, so promotion is a Git change with approvals. Use immutable tags, and keep environment-specific configuration outside the image (ConfigMaps/Parameter Store). For compliance, either replicate to a separate prod registry account after the security gates pass, or use one shared "artifact" account, and keep the audit trail in CloudTrail.

**Q3. How do you control ECR storage cost? Show a lifecycle policy.**
**A:** Create rules in **ECR → repository → Lifecycle Policy → Create rule**: priority 1: *untagged* images, **expire since pushed > 7 days**. Priority 2: tag prefix `pr-`, **expire after 14 days**. Priority 3: tag prefix `release-`, **keep last 30 images** (`imageCountMoreThan 30`, action expire). Use **Preview results** first (expiry is irreversible), and keep **production-referenced digests** safe (use a tag that the prod uses and a larger retention). Add small base images, multi-stage builds and shared layers to reduce size, and monitor storage by repo with Cost Explorer.

**Q4. How do you set up cross-account image pulls (a prod account pulling from the shared artifact account)?**
**A:** In the **artifact account**, open the repository → **Permissions → Edit policy JSON** and allow the principal (`arn:aws:iam::<prod-acct>:root`, or `aws:PrincipalOrgID` condition for the org) the actions `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`. In the **prod account**, the node/Pod role needs `ecr:GetAuthorizationToken` (on `*`) and the same pull actions on the repo ARN. Pull with the full registry URL of the artifact account. If you use KMS CMK on the repo, also allow `kms:Decrypt` via the key policy (not required for pulls with AWS-owned keys in most cases, so check). Both sides must allow.

**Q5. How do you fix Docker Hub rate limits (`toomanyrequests`) in your EKS/CI environment?**
**A:** Use an **ECR pull-through cache**: store the Docker Hub credentials in **Secrets Manager** (secret name prefix `ecr-pullthroughcache/`), then **ECR → Private registry → Features & settings → Pull through cache → Add rule** → upstream **Docker Hub**, namespace prefix `docker-hub`, select the secret → **Create**. Update the image references to `<acct>.dkr.ecr.<r>.amazonaws.com/docker-hub/library/nginx:1.27`. First pull is cached, then served from ECR (fast, in-VPC via endpoints, scanned). Also pin versions, mirror critical base images in your own repo, and apply a lifecycle policy to the cache repos.

**Q6. How do you implement vulnerability scanning in the pipeline and in production?**
**A:** Enable **enhanced scanning** (**ECR → Private registry → Scanning → Enhanced scanning → Continuous scan** with inclusion filters like `prod/*`), which uses **Inspector** to re-scan automatically when new CVEs appear. In CI, scan with Trivy/Grype or fetch the ECR scan results (`aws ecr describe-image-scan-findings`) and **fail the build on Critical/High** with a documented exception process. In production, route Inspector/EventBridge findings to **Security Hub → Slack/Jira**, define the SLAs (Critical: 7 days), and **auto-rebuild base images** weekly. An admission policy can block images with Critical findings or unsigned images.

**Q7. EKS pods show `ImagePullBackOff` from ECR. How do you troubleshoot?**
**A:** `kubectl describe pod` shows the error: (1) **`no basic auth credentials`/`AccessDenied`** → the node role lacks `AmazonEC2ContainerRegistryReadOnly`, or a cross-account repo policy is missing (Fargate: the pod execution role). (2) **`manifest unknown/not found`** → wrong tag, tag was removed by the lifecycle policy, or a different region/account. (3) **Timeout/`i/o timeout`** → nodes in private subnets without NAT/VPC endpoints (`ecr.api`, `ecr.dkr`, **S3 gateway**), the SG blocks 443 to the endpoints, or the endpoint policy blocks the S3 layer bucket. (4) `exec format error` after the pull → architecture mismatch (arm64 vs amd64, use multi-arch). Test with `crictl pull` on the node.

**Q8. How do you replicate images for DR and for low-latency in multiple regions?**
**A:** **ECR → Private registry → Features & settings → Replication → Edit → Add replication rule** → choose **destination region(s) and account**, add **repository filters (prefix `prod/`)** → **Save**. For cross-account replication, the destination registry needs a **registry permissions policy** allowing `ecr:CreateRepository` and `ecr:ReplicateImage` from the source. Each regional EKS cluster then pulls from its **local** registry endpoint (faster and no cross-region transfer). Replication applies to new pushes, so backfill older images with a script, and monitor failed replications via EventBridge.

**Q9. How do you secure the container supply chain from build to deploy using ECR?**
**A:** Build in CI with a minimal/distroless base image from your **golden image pipeline**, generate an **SBOM**, **scan** (Trivy + ECR enhanced), then **sign** the image digest (cosign/Notation with a KMS key) and push to ECR with an **immutable tag**. The CI role has write-only access via **OIDC** (no static keys), and runtime roles have read-only. In EKS, **Kyverno/Ratify** verify the signature, the registry allow-list and no `latest` tags. Add CloudTrail/EventBridge alerts for unexpected pushes or policy changes, and an SCP to deny public ECR/unauthorized registries.

**Q10. How do you let GitHub Actions push to ECR without long-lived credentials?**
**A:** Create an **IAM OIDC provider** for `token.actions.githubusercontent.com`, then a role trusting it with `sub` restricted to `repo:org/repo:ref:refs/heads/main` (or an `environment`). Attach a policy: `ecr:GetAuthorizationToken` on `*` and push actions on the specific repository ARN only. In the workflow add `permissions: id-token: write`, use `aws-actions/configure-aws-credentials` (`role-to-assume`) and `aws-actions/amazon-ecr-login`, then `docker buildx build --platform linux/amd64,linux/arm64 --push -t $REGISTRY/app:${{ github.sha }}`. Credentials are short-lived and there are no secrets to store or rotate.

**Q11. How do you reduce NAT cost and make image pulls private and fast for nodes in private subnets?**
**A:** Create VPC endpoints: **interface endpoints for `ecr.api` and `ecr.dkr`** (**VPC → Endpoints → Create endpoint → AWS services → select service, VPC, private subnets in all AZs, SG allowing 443 from the nodes, Enable private DNS**) and the **S3 gateway endpoint** attached to the private route tables. Optionally add an endpoint policy that limits to your registry and the ECR layer bucket. Pulls then stay on the AWS network, with no NAT data processing fees, lower latency, and the traffic never traverses the internet. Also use a **pull-through cache** and keep image sizes small, so the node start-up is faster.

**Q12. How do you handle an accidental deletion or a bad image rollout from ECR?**
**A:** Prevention: **immutable tags**, restrictive IAM (`ecr:BatchDeleteImage`/`DeleteRepository` only for admins/lifecycle), an SCP denying repository deletion, **replication** to another region/account as a backup, and a conservative lifecycle policy that never expires images referenced in production. Recovery: redeploy from the **replica or rebuild** from Git (a reproducible pipeline with the same commit SHA), and the digest stored in the GitOps repo helps identify what was running. For a bad rollout, roll back the Deployment (`kubectl rollout undo` or revert the Git commit) to the previous **digest**, then investigate with the scan and CloudTrail events.
