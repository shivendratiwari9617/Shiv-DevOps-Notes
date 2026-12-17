# 18. Artifact Registry

## Main Service – Artifact Registry
Artifact Registry is GCP's **fully managed, universal package and container registry**, and the successor to Container Registry (GCR, now shut down). It stores **container images (Docker/OCI), Helm charts, and language packages (Maven, npm, PyPI, Go, Apt, Yum, generic)** in **regional or multi-regional repositories** with **repository-level IAM**. It integrates with **Cloud Build, GKE, Cloud Run, Cloud Deploy, Binary Authorization and Artifact Analysis** (vulnerability scanning), so it is the **secure software supply-chain hub** of a GCP CI/CD platform.

---

## Entities and Sub-Entities

### 1. Repository
- A named container for artifacts of **one format** in a **location** (region like `asia-south1` or multi-region like `asia`/`us`/`europe`). Address example: `asia-south1-docker.pkg.dev/PROJECT/REPO/IMAGE:TAG`.
- The **unit of IAM, encryption (CMEK), cleanup policies, scanning config and immutability**. Locate repositories **in the same region as runtimes** (GKE/Cloud Run) for faster pulls and no cross-region egress.

### 2. Repository Modes
- **Standard repository**: stores **your own private artifacts** (images/packages built by CI).
- **Remote repository**: a **pull-through cache/proxy of upstream public registries** (Docker Hub, Maven Central, npm, PyPI, GitHub Container Registry, other AR repos). It **avoids Docker Hub rate limits**, **reduces supply-chain risk** (a controlled single entry point) and improves availability if upstream goes down. Upstream credentials go in Secret Manager.
- **Virtual repository**: a **single endpoint that aggregates multiple standard/remote repos** with **priority ordering** (e.g., private first, then remote). This **mitigates dependency confusion attacks** and simplifies client config.

### 3. Formats
- **Docker/OCI** (images, Helm charts as OCI artifacts, signatures/attestations), **Maven**, **npm**, **Python (PyPI)**, **Go modules**, **Apt/Yum** (OS packages), **Kubeflow pipelines**, and **Generic** (arbitrary binaries/versioned files).

### 4. Artifacts: Images, Packages, Versions and Tags
- **Package/Image**: a named artifact (e.g., `orders-api`). **Version**: an immutable content identifier. For Docker, the **digest `sha256:...`**.
- **Tags**: mutable pointers to versions (`:v1.4.2`, `:latest`). **Deploy by digest (or immutable tags), never `:latest`**, for reproducibility and rollback safety.
- **Immutable tags** (repository setting): **prevents re-pointing or overwriting a tag** once pushed, which blocks tag-hijacking and accidental overwrites.

### 5. Access Control (IAM)
- **`roles/artifactregistry.reader`** (pull), **`writer`** (push + pull), **`repoAdmin`** (manage artifacts, including delete), **`admin`** (manage repositories and IAM). **Grant at the repository level.**
- Runtime pull identities: **GKE node SA / Workload Identity**, the **Cloud Run service agent**, and the **Cloud Build SA** (push). **Cross-project pulls** need the runtime project's service agent to have reader on the central repo.
- **Authentication**: `gcloud auth configure-docker REGION-docker.pkg.dev` (credential helper), **short-lived OAuth tokens**, and **WIF** from external CI (GitHub Actions). Avoid JSON keys.

### 6. Cleanup Policies
- Automatic deletion rules: **delete** (by tag state such as untagged, **tag prefix**, **older than** N days, package name) and **keep** (most recent N versions, specific tag prefixes like `release-`). **Keep policies override delete.**
- **Dry-run mode** to preview what would be deleted. This is the main **storage cost control** lever, since CI builds create huge numbers of images.

### 7. Artifact Analysis (Vulnerability Scanning)
- **Automatic on-push scanning** of container images (OS packages + **language packages**: Java, Go, Python, Node), giving **CVE findings with severity, CVSS and fix versions**. **Continuous analysis** re-scans images pulled in the last 30 days when new CVEs are published.
- **On-demand scanning API**: scan images **in the CI pipeline before pushing** and fail the build on critical CVEs.
- Results are stored as **Grafeas occurrences** (vulnerability, build provenance, attestation, SBOM), queryable through API, gcloud, the Console and **Security Command Center**.

### 8. SBOM and Provenance
- **SBOM** (Software Bill of Materials, SPDX format) generation for images, so you can answer "**which images contain log4j 2.14?**" across the fleet.
- **Build provenance (SLSA)**: Cloud Build automatically generates **signed provenance** (who/what/how it was built) stored alongside the image. This is the basis for **SLSA Level 3** supply-chain posture.

### 9. Binary Authorization Integration
- **Attestations** (signed statements that an image **passed scanning/QA**) are stored for image digests. A **Binary Authorization policy** on GKE/Cloud Run **only allows images with the required attestations** from trusted repositories.

### 10. Networking and Security
- **VPC Service Controls** perimeter support (prevents pulling or pushing from outside). Private access through **Private Google Access / PSC**. **CMEK** encryption per repository.
- **Org policy**: restrict which repositories GKE/Cloud Run can deploy from (through Binary Authorization or Policy Controller constraints like `allowedRepos`).

### 11. Migration from Container Registry (GCR)
- GCR (`gcr.io`) is **shut down**. Use **`gcr.io` domain repositories in Artifact Registry** (redirection) and the migration tool (`gcloud artifacts docker upgrade migrate`) to move images and switch references without changing every manifest at once.

### 12. Monitoring and Auditing
- **Audit logs** for repository/IAM changes and (optionally) Data Access logs for pull/push. **Metrics**: request counts, storage size per repository.
- **Billing**: storage per GB/month + **network egress** (cross-region/internet pulls). Cleanup policies plus same-region placement keep costs down.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Docker repository in Artifact Registry from the Console? Step by step.**
**A:** ☰ **Artifact Registry → Repositories** → **+ CREATE REPOSITORY**. Enter a **Name** (`apps`), **Format: Docker**, **Mode: Standard**, **Location type: Region** (`asia-south1`, same as GKE/Cloud Run). Optionally a **Description** and labels. **Encryption: Google-managed or CMEK**. **Immutable image tags: Enabled**. **Cleanup policies**: **Delete artifacts** (e.g., untagged older than 30d) + **Keep most recent versions** (e.g., 20). **Vulnerability scanning: Enabled** → **CREATE**. Then push with `gcloud auth configure-docker asia-south1-docker.pkg.dev` → `docker push asia-south1-docker.pkg.dev/PROJECT/apps/orders-api:v1.0.0`.

**Q2. How do you design the Artifact Registry layout for a company with 30 teams and dev/stage/prod?**
**A:** Use a **central "artifacts" project** (or one per environment tier) owned by the platform team. **Repos per team or domain** (`payments-docker`, `payments-maven`) in the **regions where workloads run**, with **repository-level IAM**: the team's CI SA gets **writer** on its repo only, and runtime SAs (GKE/Cloud Run per env) get **reader**. Add **remote repos** for Docker Hub/Maven Central/npm/PyPI and **virtual repos** as the single client endpoint. **Promotion** happens by copying/retagging the **same digest** from `dev` to `prod` repos after approval (build once, deploy many). All of it in Terraform.

**Q3. How do you avoid Docker Hub rate limits and dependency supply-chain risks?**
**A:** Create **remote repositories** (☰ Artifact Registry → **+ CREATE REPOSITORY** → **Mode: Remote** → **Remote repository source: Docker Hub** (or Maven Central/npm/PyPI) → optionally authenticate with Docker Hub credentials from Secret Manager → **CREATE**). Point all builds and clusters at the remote repo URL instead of `docker.io`. Combine them in a **virtual repo** with your private repo at **higher priority** to prevent **dependency confusion**. Cached artifacts are **scanned** too. Block direct internet egress from build pools so all dependencies go through Artifact Registry.

**Q4. GKE pods fail with `ImagePullBackOff` from Artifact Registry. How do you troubleshoot?**
**A:** `kubectl describe pod` → read the event: 1) **403 Forbidden** → the **node SA** (or the pulling identity) lacks **`artifactregistry.reader`** on the repo. This is common with cross-project repos or after replacing the default SA. 2) **Not found** → wrong **region/path/tag/digest** (e.g., `asia-south1-docker.pkg.dev` vs `asia-docker.pkg.dev`). 3) **Timeout** → private nodes without **Private Google Access/NAT**, or a **VPC-SC** block (check the audit logs for VPC-SC violations). 4) **Binary Authorization denial** (a different error, shown in events). Fix the IAM/network issue, then validate with `crictl pull` from the node or a debug pod.

**Q5. How do you enforce that only scanned and approved images run in production?**
**A:** **CI pipeline**: build → **on-demand scan** (fail on CRITICAL/HIGH with a fix available) → push to Artifact Registry (with **SLSA provenance** from Cloud Build) → tests → **create a Binary Authorization attestation** (signed with a **Cloud KMS key**) for the image **digest**. Use a **Binary Authorization policy** on prod GKE/Cloud Run that **requires attestations** from the `built-by-cloud-build` and `vuln-scan-passed` attestors, with **breakglass annotations** audited. Deploy **by digest only**. **Continuous analysis** alerts on new CVEs in running images.

**Q6. Log4Shell-style zero-day: how do you find every affected image running in production?**
**A:** Query **Artifact Analysis** vulnerability occurrences across projects (`gcloud artifacts docker images list --show-occurrences` / the Container Analysis API filtered by CVE ID), or use **SBOMs** to search for the package and version. Cross-reference with **running workloads**: the **GKE Security Posture dashboard** (workload vulnerability scanning) and **Security Command Center** findings show which deployments use affected images. Prioritize internet-facing workloads, **rebuild with patched base images**, redeploy through the pipeline, and add a **Binary Authorization/Policy Controller** rule blocking the vulnerable digests.

**Q7. How do you control Artifact Registry storage costs?**
**A:** Set **cleanup policies** on every repo: **delete untagged images older than 7–30 days**, delete `dev-*`/`pr-*` tags older than 14 days, **keep the latest N release versions** and anything tagged `release-*`/`prod-*`. **Run them in dry-run first** and check the logs. Keep repos **in the same region as consumers** to avoid **cross-region egress** charges. Use **slim base images** (distroless) to cut size and attack surface. Track repo storage size with metrics and billing labels per team.

**Q8. How do you set up keyless push to Artifact Registry from GitHub Actions?**
**A:** Configure **Workload Identity Federation** (pool + GitHub OIDC provider with an `assertion.repository` condition). Create a **CI SA** with **`artifactregistry.writer` on the specific repo only**, and grant the GitHub principalSet **`roles/iam.workloadIdentityUser`** on that SA. In the workflow: `google-github-actions/auth@v2` (workload_identity_provider + service_account) → `gcloud auth configure-docker asia-south1-docker.pkg.dev` → `docker build/push` tagged with **the git SHA**. No JSON keys in GitHub secrets.

**Q9. How do you implement "build once, deploy many" promotion across environments?**
**A:** CI builds the image **once** and pushes it to the `dev` repo, tagged with the **git SHA**. Record the **digest**. Promotion to staging/prod **copies the same digest** (`gcrane cp`, or `gcloud artifacts docker tags add` in a shared repo) **without rebuilding**, after tests and approvals in **Cloud Deploy**. Binary Authorization checks attestations on that exact digest. This guarantees **what was tested is exactly what runs in prod**, and rollback is just deploying the previous digest.

**Q10. How do you secure Artifact Registry against exfiltration and tampering?**
**A:** Use **repository-level least-privilege IAM** (separate writer for CI and reader for runtimes, no human writers in prod repos), **immutable tags**, **CMEK**, and a **VPC Service Controls perimeter** around the artifacts project (only allowed projects and networks can push or pull). Turn on **Audit logs** with alerts on repo/IAM changes and deletions. Require **signed provenance + Binary Authorization** at deploy time, and **block public access** (no `allUsers` reader unless the repo is intentionally public). Use **remote repos** with controlled upstreams instead of developers pulling from the open internet.
