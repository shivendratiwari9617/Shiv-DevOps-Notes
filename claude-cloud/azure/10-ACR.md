# 10. Azure Container Registry (ACR)

## Main Service – Azure Container Registry
ACR is a managed, private **OCI-compliant registry** (`<name>.azurecr.io`) that stores container images and OCI artifacts (Helm charts, SBOMs, signatures). It integrates with **Entra ID RBAC**, **Private Link**, **Defender for Containers** scanning, **geo-replication** and **ACR Tasks** (cloud builds). It is the supply-chain control point between CI/CD and runtimes (AKS, App Service, Container Apps, Functions, ACI). Always pull by **digest** or immutable tags in production, and keep one registry per trust boundary (e.g., non-prod and prod).

---

## Entities and Sub-Entities

### 1. Registry and SKUs
- The registry resource with a globally unique **login server** (`myorg.azurecr.io`). **Basic** (10 GiB), **Standard** (100 GiB), **Premium** (500 GiB, plus geo-replication, Private Link, customer-managed keys, zone redundancy, dedicated data endpoints, artifact cache, connected registry, retention policy, content trust). Use Premium for production.
- Operation throughput (read/write ops per minute) and bandwidth scale with the SKU, which matters for large clusters pulling images at once.

### 2. Repositories, Images, Tags, Manifests and Digests
- **Repository** (`team/payments-api`) → **tags** (mutable pointers like `1.4.2`) → **manifest** (JSON for one image/platform or a **manifest list/index** for multi-arch) → **layers** (blobs, deduplicated within the registry).
- The **digest** (`sha256:...`) is the immutable identity. Production deployments should pin the digest. **Untagged manifests** accumulate when a tag is re-pushed and need cleanup.
- **OCI artifacts**: Helm charts, SBOMs (SPDX/CycloneDX), signatures (Notation/Cosign), attestations, stored as referrers attached to an image.

### 3. Authentication and Authorization
- **Entra ID identities** (`az acr login` with user, service principal, managed identity, or workload identity federation for CI). **Managed identity** for runtimes (AKS kubelet identity, App Service, Container Apps).
- **RBAC roles**: `AcrPull`, `AcrPush`, `AcrDelete`, `Owner/Contributor`. Use **"RBAC Registry + ABAC Repository Permissions"** mode for repository-level roles (`Container Registry Repository Reader/Writer/Contributor`) with conditions.
- **Repository-scoped tokens and scope maps** (token + password, limited to chosen repos and actions) for external parties or IoT. **Admin user** is a shared credential and must be **disabled**. **Anonymous pull** is available (Standard+) only for public content.

### 4. Network Access and Private Link
- **Public network access** can be enabled (all networks, or selected IP ranges), or disabled. **Private Endpoint** (Premium) creates private IPs for `<registry>.azurecr.io` and **data endpoints** (`<registry>.<region>.data.azurecr.io`), with Private DNS zone `privatelink.azurecr.io`.
- **Dedicated data endpoints** let the firewall allow only specific FQDNs (no wildcard storage access). **Trusted Azure services bypass** lets some Microsoft services reach a locked registry. **Export policy** can block data exfiltration (Premium).

### 5. Geo-replication and Zone Redundancy
- **Geo-replication** (Premium): one registry name replicated to many regions (multi-master). Clients are routed to the **nearest replica** by Traffic Manager, giving faster pulls and **regional resilience**, with a single image push. You pay per replica, and replicas can have **regional webhooks** and be disabled for routing.
- **Zone redundancy** spreads each registry/replica across Availability Zones inside a region. Replication is asynchronous, so a just-pushed image may take a short time to appear in remote regions.

### 6. ACR Tasks
- Cloud-native build, test and patch service (no local Docker daemon needed). Types: **Quick task** (`az acr build`), **Automatically triggered** (source commit, pull request, **base image update**, schedule/timer), **Multi-step tasks** (YAML: build, test, push, run commands), and **`az acr run`**.
- **Dedicated agent pools** (in your VNet) provide network-isolated builds. **Base image update triggers** rebuild dependent images automatically when the parent image changes (e.g., an OS patch), which helps with patching at scale.
- Tasks authenticate through a **managed identity** (to pull from other registries or Key Vault).

### 7. Import, Artifact Cache and Connected Registry
- **`az acr import`** copies images from Docker Hub, MCR or another ACR **without a local pull/push** (server-side, supports cross-subscription). Used to **promote images** between environments.
- **Artifact cache** (pull-through cache rules): ACR proxies upstream registries (Docker Hub, MCR, GitHub Container Registry) and caches images, to avoid **Docker Hub rate limits** and keep builds working during an upstream outage. Credentials for upstreams are stored in Key Vault.
- **Connected registry** syncs a subset of a cloud registry to on-prem or edge locations.

### 8. Image Lifecycle: Retention, Purge, Locks
- **Retention policy** (Premium) deletes **untagged manifests** after N days. **`acr purge`** (run as an ACR task on a schedule) deletes tags by age and regex filter (`--ago 30d --keep 5 --untagged`). **Soft delete** (where available) allows recovery of deleted artifacts for a period.
- **Lock** an image or repository (`az acr repository update --write-enabled false --delete-enabled false`) to make a released tag **immutable**. Use `latest` rarely, and never in production.

### 9. Security and Supply Chain
- **Defender for Containers** scans images on push, on pull and continuously (recurring scans), with findings in Defender for Cloud. **Content trust** (Docker Content Trust, Premium) is legacy, and **Notation (Notary v2) / Cosign** signatures with **Ratify/Azure Policy image integrity** at admission are the modern approach.
- **Encryption at rest** is on by default and can use a **customer-managed key** (Key Vault, with user-assigned identity). **Quarantine** pattern: images are pushed to a staging registry/repo, scanned and signed, then **imported** to the production registry.

### 10. Events, Webhooks and Monitoring
- **Webhooks** and **Event Grid events** (`ImagePushed`, `ImageDeleted`, `ChartPushed`, `ImageScanCompleted`-style events) trigger deployments or notifications. **Diagnostic logs**: `ContainerRegistryRepositoryEvents` (push/pull/delete) and `ContainerRegistryLoginEvents` (authentication), stored in Log Analytics.
- **Metrics**: `StorageUsed`, `TotalPullCount`, `SuccessfulPullCount`, `SuccessfulPushCount`, and the run duration of tasks. Alert on storage near quota, failed auth spikes and unexpected deletes.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you design the registry setup for a company with many teams and environments?**
**A:** Use **Premium** registries per trust boundary: a **non-prod registry** (CI pushes here) and a **prod registry** that only a **promotion pipeline** can write to, using `az acr import` after scanning, signing and approval. Prod is **private (Private Endpoint, public access disabled)**, **geo-replicated** into every region that runs workloads, with **zone redundancy**. Use **managed identities with AcrPull** for runtimes, **AcrPush** only for the CI identity (via OIDC federation, no secrets), and an IaC-managed config. Enable Defender scanning, retention and diagnostic logs to Log Analytics.

**Q2. How do you create a secure Premium ACR from the Azure Portal? Step by step.**
**A:** Search **"Container registries" → + Create**. **Basics**: Subscription, RG, **Registry name** (globally unique, lowercase alphanumeric), Location, **Pricing plan: Premium**, **Availability zones: enabled**, and the **Domain name label scope** (reuse protection) → **Next: Networking**: **Public access: Disabled** (or **Selected networks** with your CIDRs) and **+ Create a private endpoint** (VNet, subnet, integrate with private DNS `privatelink.azurecr.io`). **Encryption**: choose **Customer-managed key** with a user-assigned identity and Key Vault key if required → **Tags** → **Review + create → Create**. Afterwards, under **Settings → Access keys**, make sure **Admin user** is **Disabled**.

**Q3. How does AKS (or another runtime) authenticate to ACR without passwords? Step by step.**
**A:** AKS uses its **kubelet managed identity** with the **`AcrPull`** role on the registry. In the Portal: open the **ACR → Access control (IAM) → + Add → Add role assignment** → role **AcrPull** → Members: **Managed identity → + Select members → User-assigned managed identity** → pick `<cluster>-agentpool` (the kubelet identity in the `MC_` resource group) → **Review + assign**. CLI shortcut: `az aks update -g rg -n aks --attach-acr myacr`. App Service/Container Apps/Functions use their own managed identity with AcrPull. CI uses a **federated service principal with AcrPush**. Never use the admin user or stored passwords.

**Q4. How do you build and push images in CI to ACR securely and efficiently?**
**A:** In GitHub Actions use **OIDC `azure/login`** (federated credential, note #2) then either `az acr login` + `docker buildx build --push` with **layer caching**, or **`az acr build`** to build in ACR (no Docker daemon on the runner, builds close to the registry, optional **dedicated agent pool** inside the VNet). Tag with **SemVer + git SHA**, record the **digest** output, generate an **SBOM**, scan (Trivy/Defender), and **sign** with Notation/Cosign. Deploy by digest through GitOps. Never run `latest` in production.

**Q5. A pod fails with `ImagePullBackOff` from a private ACR. How do you troubleshoot?**
**A:** `kubectl describe pod` gives the real error. **401/403 unauthorized**: the kubelet identity lacks `AcrPull`, or the role assignment is on the wrong registry, or (older clusters) the service principal secret expired. **Timeout/no such host**: **DNS or network**. The private endpoint zone `privatelink.azurecr.io` must be linked to the AKS VNet, the **data endpoint** FQDN must resolve and be allowed through firewall/NSG, and the public access setting must match. **Not found**: wrong repository/tag or the geo-replica has not synced yet. Test from a node with `az acr check-health -n myacr --yes` and `nslookup myacr.azurecr.io`.

**Q6. How does geo-replication work and how do you set it up? Step by step.**
**A:** Open the **registry (Premium) → Services → Geo-replications**, click on the target region on the map (or **+ Add**) → set **Availability zones** and **Region** → **Create**. All replicas share **one registry name** and a single push replicates to every region, while clients are routed to the **closest healthy replica**, so AKS clusters in each region pull locally with lower latency, no egress charges between regions and survive a regional outage. Replication is **asynchronous**, so promotion pipelines should wait for the replica status (or use regional webhooks) before deploying to that region. You pay for each replica's storage.

**Q7. How do you secure the container supply chain end to end using ACR?**
**A:** (1) Build from **trusted, minimal base images** and rebuild automatically on base-image updates (ACR Tasks). (2) **Scan** at build (Trivy) and in the registry (**Defender for Containers**, which also does recurring scans). (3) Generate an **SBOM** and **sign** the image digest (Notation/Cosign, keys in Key Vault). (4) **Promote** only signed, scanned images to the prod registry with `az acr import`. (5) Enforce at admission with **Azure Policy / Ratify image integrity** (only signed images from the prod registry). (6) Lock released tags, restrict push to the CI identity, and keep audit logs in Log Analytics/Sentinel.

**Q8. Registry storage and cost are growing fast. How do you control them?**
**A:** Enable a **retention policy** for untagged manifests (**Registry → Policies → Retention → Enabled, days = 7 → Save**, Premium) and schedule an **`acr purge` task** to remove old tags per repository (keep the last N or the last 30 days, except locked and release tags). Prefer shared base images to maximize layer dedupe, and avoid pushing a unique large image per commit for feature branches (use a short-lived dev registry). Monitor `StorageUsed`, set alerts at 80%, and review **geo-replica counts**, since every replica is billed. Delete unused repositories after owner confirmation (use tags and naming conventions).

**Q9. How do you avoid Docker Hub rate limits and upstream outages in builds and clusters?**
**A:** Use an **ACR artifact cache** (pull-through cache): **Registry → Services → Cache → + Add rule**: Name, **Source** (Docker Hub), source repository path (`library/*` or `docker.io/library/nginx`), **Destination repository** prefix (`dockerhub/library/nginx`), and **Credentials** (create a credential set from **Key Vault** secrets for the Docker Hub account) → **Save**. Builds and manifests then reference `myacr.azurecr.io/dockerhub/library/nginx:1.27`. The first pull fills the cache. Combine with `az acr import` for critical base images that must be pinned and scanned in our own registry.

**Q10. How do you automatically patch base images across hundreds of services?**
**A:** Use **ACR Tasks with base image update triggers**. Create a task per service (or use a multi-step task) that builds the Dockerfile on commit and **also when the `FROM` image changes** in the registry. A central team publishes a hardened, patched base image (rebuilt weekly and on CVE), and dependent images **rebuild, scan, test and get promoted** automatically through the pipeline (Event Grid `ImagePushed` triggers the promotion workflow). Roll out to clusters via GitOps with canary. This turns CVE response from weeks of manual work into hours.

**Q11. `docker push` or `az acr login` fails with `unauthorized` or `denied`. How do you fix it?**
**A:** Check **who you are**: `az account show`, then `az acr login -n myacr` (needs the user to hold `AcrPush` for pushes). `unauthorized: authentication required` is a missing or expired token (re-login, or the CI identity's federated credential subject does not match the branch/environment). `denied: requested access to the resource is denied` is **missing role** (assign AcrPush at the registry or repository scope, and allow ~5 minutes for propagation, mind ABAC conditions). If the registry has **public access disabled** or a firewall, the **client IP or runner subnet** must be allowed, or use a self-hosted runner in the VNet. Check **ContainerRegistryLoginEvents** for the failure reason.

**Q12. What is your image tagging and promotion strategy?**
**A:** Tags: **`<semver>-<git-sha>`** (immutable, e.g., `1.8.2-a1b2c3d`) plus optional floating tags (`1.8`) for humans only. **Deployments reference the digest** (or a unique tag via the GitOps manifest), so rollbacks are exact. Promotion: dev registry → **scan + sign + test** → `az acr import --source dev/app:tag --image app:tag` into the prod registry (a ticket or approval gate in the pipeline). **Lock** released tags (`--write-enabled false`) and keep metadata (commit, build ID, SBOM, signature) attached as OCI referrers, so any running container can be traced back to its source commit.
