# 21. Infrastructure as Code – Terraform on GCP and Config Connector

## Main Service – Terraform on GCP
Terraform (HashiCorp, BSL; **OpenTofu** is the open-source fork) is the **de facto IaC tool for GCP**. It declares the desired state in **HCL**, computes a **plan (diff)** against the actual state through the **Google provider** (`google`/`google-beta`), which calls GCP APIs, and **applies** the changes. **State** records the mapping between config and real resources. On GCP it is typically stored in a **GCS backend with native locking**. Google maintains **Cloud Foundation Fabric** and **terraform-google-modules** for landing zones, and **Infrastructure Manager** runs Terraform as a managed service.

## Main Service – Config Connector (KCC)
Config Connector is a **Kubernetes add-on/operator** that lets you **manage GCP resources as Kubernetes custom resources** (CRDs like `StorageBucket`, `SQLInstance`, `PubSubTopic`, `IAMPolicyMember`). It **continuously reconciles** them, so drift is corrected automatically. It enables a **GitOps (Config Sync/Argo CD) model for infrastructure** using the same tooling and RBAC as applications. It is available as a GKE add-on and is the engine behind **Config Controller** (a managed KCC + Config Sync + Policy Controller instance).

---

## Entities and Sub-Entities – Terraform

### 1. Providers
- **`google`** (GA APIs) and **`google-beta`** (beta features) plugins translate resources into GCP API calls. **Pin versions** (`required_providers { google = { version = "~> 6.0" } }`) for reproducibility.
- **Provider configuration**: `project`, `region`, **`impersonate_service_account`** (keyless: the CI identity impersonates a Terraform SA), `default_labels` (apply labels to all resources), `user_project_override` (bill quota to a specific project).

### 2. Resources and Data Sources
- **Resource** (`google_container_cluster`, `google_compute_network`): a managed object with its lifecycle controlled by Terraform. **Data source** (`data "google_project"`): **read-only** lookup of existing objects.
- **Meta-arguments**: `count`/`for_each` (multiple instances; **prefer `for_each` with map keys** so reordering doesn't cause recreation), `depends_on`, `lifecycle { prevent_destroy, ignore_changes, create_before_destroy }`.

### 3. IAM Resource Types (Very Important on GCP)
- **`google_*_iam_policy`**: **authoritative for the whole policy**. It **replaces all bindings**, so you can lock yourself out. Avoid it except in tightly controlled bootstrap.
- **`google_*_iam_binding`**: authoritative **for one role** (removes any other members of that role).
- **`google_*_iam_member`**: **non-authoritative**, adds a single member/role. **Safest and most common**. Never mix `_policy`/`_binding` with `_member` on the same resource/role.

### 4. State
- A JSON file mapping config → real resource IDs and attributes. It **contains secrets** (passwords, keys in attributes), so treat it as sensitive.
- **GCS backend**: `backend "gcs" { bucket = "tf-state-prod", prefix = "network" }`. It gives **native state locking**, and you should turn on **object versioning** for recovery, CMEK, and restricted IAM.
- **State operations**: `terraform state list/show/mv/rm`, **`import` blocks** (bring existing resources under management declaratively), **`moved` blocks** (refactor addresses without destroy/recreate), and `terraform force-unlock` (stuck locks, use carefully).

### 5. Modules
- **Reusable units** of Terraform (inputs: `variables`, outputs: `outputs`). Use a **module registry** (Git tags, Artifact Registry, or private registry) with **semantic versioning**.
- **Google-maintained modules**: `terraform-google-modules/*` (project-factory, network, kubernetes-engine, cloud-sql) and **Cloud Foundation Fabric** (opinionated, enterprise-grade modules + FAST landing zone stages).
- **Platform pattern**: the platform team publishes **opinionated modules** (secure defaults: private GKE, CMEK, labels, no public IP), and product teams consume them, so guardrails are built in.

### 6. Variables, Outputs and Locals
- **Variables** (typed, with **validation blocks** and `sensitive = true`), **locals** (computed values), **outputs** (exposed values for other stacks, read through `terraform_remote_state` or, better, data sources).
- **`.tfvars` per environment** (dev/stage/prod), or Terragrunt for DRY multi-environment config.

### 7. Workspaces and Repository Structure
- **Directory-per-environment/stack** (`envs/prod/network`, `envs/prod/gke`) is **preferred** over CLI workspaces for isolation, separate state, separate permissions and **smaller blast radius**.
- **Layered stacks**: bootstrap (org, seed project, state bucket) → org (folders, org policies, IAM) → network (Shared VPC) → projects (project factory) → workloads (GKE, SQL). Each layer has its own **SA and state**.

### 8. Workflow and CI/CD
- **`init` → `fmt` → `validate` → `plan` → (review) → `apply`**. In CI: **plan on PR** (comment the plan on the PR), **apply on merge** using the **saved plan** (`-out=tfplan`), with approvals for prod.
- **Policy as code**: **`gcloud beta terraform vet`** (validates the plan against org constraints), **OPA/Conftest**, **Checkov/tfsec/Trivy**, **tflint**. Block public buckets, `0.0.0.0/0` firewalls, basic roles and missing labels before apply.
- **Infrastructure Manager**: a Google-managed Terraform runtime (stores state, runs in Cloud Build, uses an SA identity). It replaces Deployment Manager (deprecated).

### 9. Drift Detection
- **Scheduled `terraform plan -detailed-exitcode`** (exit code 2 = drift) runs nightly in CI and alerts on manual console changes. Combine it with **IAM restrictions** (no human write access in prod) so drift stays rare.

---

## Entities and Sub-Entities – Config Connector

### 10. Config Connector Operator and Controllers
- Installed as a **GKE add-on** (or manually). It runs controllers that **watch KCC CRDs** and **reconcile them continuously** against GCP APIs. Drift is **auto-corrected** (Terraform only does this when you run plan/apply).

### 11. Resource CRDs (KRM)
- **Kubernetes Resource Model** objects like `StorageBucket`, `PubSubTopic`, `SQLInstance`, `ComputeNetwork`, `ContainerCluster`, `IAMPolicyMember`, `IAMServiceAccount`. Status conditions (`Ready`, `UpToDate`) are shown through `kubectl get/describe`.
- **Resource references** (`spec.networkRef.name`) express dependencies between resources. KCC resolves them and retries until the dependencies are ready.
- **Annotations**: `cnrm.cloud.google.com/project-id` (target project), **`deletion-policy: abandon`** (keep the GCP resource when the K8s object is deleted), `state-into-spec`.

### 12. Namespaced Mode and Identity
- **Namespaced mode**: each **Kubernetes namespace maps to a GCP project** and uses its own **GSA through Workload Identity** (`ConfigConnectorContext`). This gives **multi-tenant isolation**: team namespace → team project permissions only.
- **Cluster mode**: a single GSA for all resources (simpler, less isolated).

### 13. Config Controller and GitOps
- **Config Controller**: a **Google-managed, hosted** KCC + **Config Sync** + **Policy Controller** (a GKE cluster managed by Google). The platform team uses it to manage **org-level infrastructure through GitOps**.
- **Config Sync** pulls KRM manifests from **Git/OCI** into the cluster, and **Policy Controller (Gatekeeper)** enforces constraints (e.g., buckets must have UBLA, no public IPs) **at admission time**.

### 14. Terraform vs Config Connector – When to Use Which
- **Terraform**: broadest coverage, mature ecosystem, **plan preview**, multi-cloud, and the best choice for **landing zones, org/network foundations and one-time stacks**.
- **Config Connector**: **continuous reconciliation, Kubernetes-native GitOps, app teams declare infrastructure next to their K8s manifests** (e.g., a Pub/Sub topic + IAM bound to a workload), unified RBAC/policy. Many companies use **Terraform for the platform layer and KCC for app-level resources**.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you bootstrap Terraform for a new GCP organization (the chicken-and-egg problem)?**
**A:** 1) Manually (or with a one-time script), create a **seed/bootstrap project**, a **GCS state bucket** (versioning, UBLA, CMEK, restricted IAM) and a **Terraform SA** with org-level roles (`resourcemanager.folderAdmin`, `orgpolicy.policyAdmin`, `billing.user`, and so on). 2) Configure **WIF** for the CI system. 3) Run the **bootstrap stage** (e.g., **Cloud Foundation Fabric FAST stage 0**) locally once with impersonation, then **migrate its state to GCS**. 4) After that, all later stages (org/folders, networking, project factory) run **only through CI** with impersonated stage-specific SAs. Remove the humans' broad org roles at the end.

**Q2. How do you structure Terraform for a company with 200 projects and 30 teams?**
**A:** Use **layered stacks with separate state and SAs**: `0-bootstrap`, `1-org` (folders, org policies, logging sinks), `2-networking` (Shared VPC hosts, hybrid, DNS), `3-security` (KMS, SCC), `4-project-factory` (projects defined in **YAML** → `for_each` over the project-factory module with standard labels, APIs, budgets, Shared VPC attachment), and `5-workloads` per team (consuming **versioned platform modules**). Use separate directories per env, CODEOWNERS per directory, **policy checks in CI**, and plan on PR / apply on merge. This limits blast radius and fits team ownership.

**Q3. How do you store Terraform state securely on GCP, and what happens if state is corrupted or lost?**
**A:** Use a **GCS bucket** in a **dedicated admin project** with **object versioning**, **UBLA + PAP**, **CMEK**, **soft delete/retention**, IAM limited to the **Terraform SA + break-glass group**, **one prefix per stack**, and Data Access audit logs. **Native locking** prevents concurrent applies. **Corruption**: restore a **previous object version** (`gcloud storage cp gs://bucket/prefix/default.tfstate#<generation> ...`). **Loss**: rebuild the state with **`import` blocks** for existing resources (or `terraformer`/`gcloud resource-config bulk-export` for bulk generation).

**Q4. Terraform plan wants to destroy and recreate a production GKE cluster. What do you do?**
**A:** **Stop, and don't apply.** Read the plan for **`# forces replacement`** attributes. Common causes are changing immutable fields (cluster name/location/network, private cluster config), **`count` index shifts**, a module refactor that changed addresses, or a provider upgrade default change. Fixes: use **`moved` blocks** for refactors, switch `count` → `for_each`, use **`lifecycle.ignore_changes`** for fields managed elsewhere (e.g., `node_count` with the autoscaler), pin and **test provider upgrades** in non-prod, and add **`lifecycle.prevent_destroy = true`** on critical resources plus **GKE deletion protection**. Policy checks in CI should flag any destroys on prod.

**Q5. How do you import existing manually created resources into Terraform?**
**A:** Use declarative **`import` blocks** (Terraform 1.5+): `import { to = google_storage_bucket.logs, id = "my-logs-bucket" }`. Run **`terraform plan -generate-config-out=generated.tf`** to produce the HCL, clean it up to match module conventions, and keep running plan until it shows **no changes**. For bulk imports, use **`gcloud beta resource-config bulk-export --resource-format=terraform`** to generate HCL from existing projects. Then apply (import only), and **remove human write access** so no new drift appears.

**Q6. How do you enforce security and compliance in Terraform before apply?**
**A:** In the **PR pipeline**: `terraform fmt/validate`, **tflint**, **Checkov/Trivy** (misconfigurations), and **OPA/Conftest** or **`gcloud beta terraform vet`** with a **policy library** (no public buckets, no `0.0.0.0/0` SSH, no basic roles, required labels, CMEK required, allowed regions). Fail the PR on violations. Use **opinionated platform modules** with secure defaults, so teams can't easily build insecure resources. **Org policies** stay as the runtime backstop (defense in depth). Show **plan output in the PR** for human review, with **CODEOWNERS** approval for prod paths.

**Q7. Someone changed a firewall rule manually in the Console. How do you detect and handle drift?**
**A:** **Detect**: run a **nightly `terraform plan -detailed-exitcode`** per stack in CI. Exit code 2 means drift, so alert Slack and create a ticket. Also set **real-time alerts on audit log events** (`compute.firewalls.patch` by human principals). **Handle**: decide whether the change was a valid emergency fix (codify it in Terraform through a PR) or unauthorized (re-apply Terraform to revert it). **Prevent**: **remove human write IAM in prod** (read-only + break-glass through PAM), with all changes through PRs. If using Config Connector, drift is **auto-reconciled**.

**Q8. How do you run Terraform in CI without service account keys?**
**A:** CI authenticates through **Workload Identity Federation** (GitHub/GitLab OIDC) or runs on **Cloud Build with a dedicated SA**. It then uses **provider-level `impersonate_service_account`** to act as **stack-specific Terraform SAs** (e.g., `tf-network-prod@`, which has only networking roles on the prod host project). The CI identity only needs **`roles/iam.serviceAccountTokenCreator` on those SAs**, and the PR (plan) pipeline uses a **read-only SA**. No JSON keys anywhere, every action is attributed in audit logs, and the blast radius is limited per stack.

**Q9. How do you set up Config Connector on GKE and create a bucket with it?**
**A:** Console: ☰ **Kubernetes Engine → Clusters** → cluster → **Details** → **Features: Config Connector → EDIT** → check **Enable Config Connector** → **SAVE CHANGES** (Workload Identity must be enabled). Create a GSA with roles on the target project and bind it to the `cnrm-controller-manager` KSA, then apply a `ConfigConnector`/`ConfigConnectorContext` (namespaced mode). Annotate the namespace with `cnrm.cloud.google.com/project-id: PROJECT`. Apply `kind: StorageBucket` (`apiVersion: storage.cnrm.cloud.google.com/v1beta1`, `spec.uniformBucketLevelAccess: true`) with `kubectl apply`. Check with `kubectl describe storagebucket` until the status is `Ready=True`.

**Q10. Terraform vs Config Connector vs Infrastructure Manager – what's your recommendation?**
**A:** **Terraform** (in Cloud Build/GitHub Actions or **Infrastructure Manager** for managed execution and state) for the **foundation**: org, folders, org policies, networking, project factory, shared services. It offers plan previews and the widest coverage. **Config Connector / Config Controller** for **app-team infrastructure in a Kubernetes-centric, GitOps platform**: continuous reconciliation, the same Git/RBAC/policy flow as app manifests, and self-service with guardrails (Policy Controller). Avoid managing the same resource with both (ownership conflicts). Keep **one source of truth per resource** with clear layer boundaries.
