# 20. Cloud Deploy

## Main Service – Cloud Deploy
Cloud Deploy is GCP's **managed continuous delivery (CD) service**. It **promotes the same release through an ordered sequence of targets** (dev → staging → prod) for **GKE, Cloud Run, GKE Enterprise/attached clusters and custom targets**. It uses **Skaffold** for rendering (Helm/Kustomize/raw manifests) and deploying, and adds **approvals, canary and blue-green strategies, automated promotion, rollback, verification and deploy hooks**. It keeps a full **audit trail** of every release and rollout, and **separates CI (build) from CD (deploy)** with its own execution identity and environment.

---

## Entities and Sub-Entities

### 1. Delivery Pipeline
- A regional resource that defines the **ordered progression of targets** (`serialPipeline.stages`) and the **deployment strategy per stage** (standard/canary), plus **profiles** (Skaffold profiles per environment) and pipeline-level settings.
- **Suspend pipeline**: freezes all releases, rollouts and promotions (for incidents or code freezes).

### 2. Target
- A specific **deployment destination**: a **GKE cluster** (+ optional namespace in the manifests), a **Cloud Run location/project**, a **GKE attached/Enterprise cluster**, or a **custom target** (e.g., Terraform, Vertex AI, a non-GCP system through a custom container).
- **Target settings**: `requireApproval: true` (production gate), **execution configs** (which **service account**, **worker pool** (private pool for private clusters), artifact storage bucket, execution timeout), and **deploy parameters** (per-target values injected into manifests).
- **Multi-target**: a **single target that deploys to multiple child targets in parallel** (e.g., prod-asia-south1 + prod-asia-south2 clusters) for multi-region releases.

### 3. Release
- An **immutable snapshot** of the **rendered manifests + Skaffold config + exact image references (digests)** for a specific version, created from CI with `gcloud deploy releases create rel-$SHORT_SHA --images=...`.
- The release **renders manifests for each target** at creation time, so **what gets promoted is identical** across environments except for per-target parameters/profiles. **Build once, deploy many.**

### 4. Rollout
- **The deployment of a release to one specific target.** It has states (PENDING_APPROVAL → IN_PROGRESS → SUCCEEDED/FAILED) and is made up of **phases** and **jobs**.
- **Phases**: the stable phase for standard deployments, or **canary phases** (e.g., `canary-25`, `canary-50`, `stable`). **Jobs**: `predeploy`, `deploy`, `verify` and `postdeploy` per phase.
- **Rollout retry** (re-run failed jobs), **rollout cancel**, **advance** (move to the next canary phase).

### 5. Promotion
- Moves a release to the **next target in the pipeline** (`gcloud deploy releases promote`). It can be manual, gated by approval, or **automated by Automation rules**.

### 6. Approvals
- A target with `requireApproval: true` creates rollouts in **PENDING_APPROVAL**. Only principals with **`roles/clouddeploy.approver`** can approve or reject. This gives **separation of duties** (developers can't push to prod alone).
- **Approval notifications** through Pub/Sub (`clouddeploy-approvals` topic) let you integrate Slack/ChatOps/ServiceNow change tickets.

### 7. Deployment Strategies
- **Standard**: replaces the running version with the new one (with optional `verify`).
- **Canary**: gradually shifts traffic through **percentage phases** (e.g., 10% → 50% → 100%). It works on **Cloud Run (traffic splitting)**, **GKE with Gateway API (HTTPRoute weights) or service networking (pod-count-based)**. **Custom canary** lets you define phases and per-phase verify/approvals yourself.
- **Blue-green** (through canary with a 0% to 100% approach, or service networking): deploys the new version alongside the old one and **switches traffic** after verification.

### 8. Verification
- **`verify: true`**: after deploy, Cloud Deploy runs **verification containers** (defined in `skaffold.yaml` `verify` stanza) such as smoke tests, integration tests or SLO checks. **A failure marks the rollout as failed**, which can trigger rollback.
- **Analysis-based verification**: check **Cloud Monitoring metrics/error rates** during canary phases before advancing.

### 9. Deploy Hooks
- **Predeploy / Postdeploy hooks**: run **containers before or after a deployment** (e.g., DB schema migrations, cache warming, notifying change management, feature flag toggles).

### 10. Automation (Automation Rules)
- Event-driven rules that remove manual toil: **`promoteReleaseRule`** (auto-promote to the next target after success + a wait time), **`advanceRolloutRule`** (auto-advance canary phases after soak time), **`repairRolloutRule`** (retry, then **automatically roll back** failed rollouts), **`timedPromoteReleaseRule`** (scheduled promotion, e.g. prod at 10 AM on weekdays).
- **Automation SA**: rules run with a dedicated identity that has the necessary roles.

### 11. Rollback
- **One-click/CLI rollback** (`gcloud deploy targets rollback`): creates a **new rollout of the last successful release** on that target. Fast and auditable, with no rebuild needed. It can be automated with `repairRolloutRule`.

### 12. Skaffold Integration
- **`skaffold.yaml`** defines **manifest rendering** (raw K8s YAML, **Kustomize overlays**, **Helm charts**), **profiles** per environment, **verify** containers and **deploy hooks**. Cloud Deploy calls **`skaffold render`** and **`skaffold apply`**.
- **Deploy parameters**: values like replicas or URLs injected **per target or pipeline** without separate manifests per environment.

### 13. Execution Environment and Security
- **Execution service account per target**: production can use an SA that **only has deploy rights to prod clusters/services**. CI SAs only need **`clouddeploy.releaser`** to create releases.
- Rendering and deploying run on **Cloud Build** (default or **private pools**), for private GKE clusters and VPC-SC environments.
- **Deploy policies**: **restrict rollouts during time windows** (e.g., freeze on weekends or during sale events) and require overrides for emergency changes.
- **Binary Authorization** integration ensures only attested images are deployed.

### 14. Observability and Audit
- The **Console pipeline visualization** shows which release is on which target, rollout history and approvals. **Pub/Sub notifications** (`clouddeploy-operations`, `-approvals`, `-advance`) feed **DORA metrics** and ChatOps.
- **Audit logs** record who created, approved, promoted and rolled back every release, which supports SOC2/ISO change management.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you set up a Cloud Deploy pipeline (dev → staging → prod) for GKE? Step by step.**
**A:** Cloud Deploy pipelines are defined **declaratively** (the Console is mostly for visualization and operations). Write `clouddeploy.yaml` with a `DeliveryPipeline` (`serialPipeline.stages: dev, staging, prod` with profiles) and three `Target` resources (`gke.cluster: projects/P/locations/R/clusters/C`, with `requireApproval: true` on prod). Register them with `gcloud deploy apply --file=clouddeploy.yaml --region=asia-south1`. Add a `skaffold.yaml` (Kustomize overlays per env). Then in the Console: ☰ **Cloud Deploy → Delivery pipelines** → open the pipeline to see the stages. CI creates a release with `gcloud deploy releases create rel-$SHORT_SHA --delivery-pipeline=orders --images=orders=IMAGE@DIGEST`.

**Q2. How do you promote a release and approve production from the Console?**
**A:** ☰ **Cloud Deploy → Delivery pipelines** → select the pipeline → in the pipeline visualization, the release shows on `staging` → click **PROMOTE** (on the staging target card) → review the **Rollout summary/manifest diff** → **PROMOTE**. The prod rollout goes to **Pending approval** → a user with `clouddeploy.approver` clicks **REVIEW** → checks the release and change ticket → **APPROVE** (or **REJECT**). Follow the rollout under the **Rollouts** tab. Use **ROLLBACK** on the target to revert.

**Q3. How do you implement a canary deployment to Cloud Run with automated analysis and rollback?**
**A:** In the pipeline stage for prod: `strategy.canary.runtimeConfig.cloudRun.automaticTrafficControl: true`, `canaryDeployment.percentages: [10, 50]`, `verify: true`. Cloud Deploy deploys a new revision at **10% traffic**, runs **verify containers** (smoke tests + a query of the error rate SLI from Cloud Monitoring), then advances to 50% and 100%. Add **automation**: `advanceRolloutRule` (auto-advance after a 15-min soak) and `repairRolloutRule` (on failure, **retry once, then roll back**). Rollback sends traffic back to the stable revision immediately.

**Q4. How do you run database schema migrations as part of deployments?**
**A:** Use a **predeploy hook** in `skaffold.yaml` (`customActions` → a container running **Flyway/Liquibase/Alembic**) configured in the pipeline stage `strategy.standard.predeploy.actions: [db-migrate]`. Migrations must be **backward-compatible (expand/contract pattern)**: add columns or tables first, deploy the code that uses them, and only remove old columns in a later release. That way **rollback of the app doesn't break on the schema**. The hook runs with a **migration SA** (Cloud SQL IAM auth) on a **private pool**. A failed migration fails the rollout before any traffic changes.

**Q5. Why separate CI (Cloud Build) from CD (Cloud Deploy)? What's the product-company rationale?**
**A:** **Security/separation of duties**: CI runs untrusted code (PRs, dependencies), so it must **not hold prod deploy credentials**. CI SA only gets `clouddeploy.releaser`, while each **target has its own execution SA**. **Consistency**: the release is an **immutable, rendered artifact** promoted unchanged across environments. **Governance**: approvals, deploy policies (freeze windows), audit trail. **Reliability**: built-in canary, verification and **one-click rollback**. **Visibility**: a single view of what runs where, plus DORA metrics.

**Q6. A prod rollout failed halfway. What do you do?**
**A:** 1) Check the **rollout details** (☰ Cloud Deploy → pipeline → **Rollouts** → failed rollout → **Jobs**: render/predeploy/deploy/verify logs in Cloud Build/Logging) to see which job failed and why (image pull, failed readiness, verify test failure, quota). 2) **Mitigate first**: **ROLLBACK** the target to the last successful release, or let `repairRolloutRule` do it automatically. 3) Fix forward in a new release through the pipeline (never by hand-editing prod). 4) **Postmortem**: add tests to verify, improve readiness probes and canary analysis.

**Q7. How do you deploy the same release to multiple regional GKE clusters?**
**A:** Use a **multi-target**: define child targets `prod-mumbai` and `prod-delhi` (each a GKE cluster) and a parent target `prod` with `multiTarget.targetIds: [prod-mumbai, prod-delhi]`. A rollout to `prod` **deploys to both in parallel** with one approval. For safer **regional waves**, model them as **sequential stages** instead (`prod-wave1` → `prod-wave2`) with soak time and `advance/promote` automation. Use **deploy parameters** for region-specific values (endpoints, replica counts).

**Q8. How do you enforce change freezes (e.g., during a big sale) with Cloud Deploy?**
**A:** Create a **deploy policy** (`gcloud deploy apply` with a `DeployPolicy` resource) with **rollout restrictions** over a **time window** (e.g., Nov 20–Dec 2, or every Friday 18:00 → Monday 09:00) attached to **prod targets/pipelines**. Rollouts during the window are **blocked**. **Emergency changes** need an **override** (`--override-deploy-policies`) by a principal with `clouddeploy.policyAdmin`, which is fully logged. Alternatively, **suspend** the pipeline during incidents. Communicate freezes and track exceptions in the change process.

**Q9. How do you secure Cloud Deploy end-to-end?**
**A:** **CI SA**: `clouddeploy.releaser` + `iam.serviceAccountUser` only on the execution SAs it's allowed to use. **Per-target execution SAs** with least privilege (the prod SA only has `container.developer` on prod clusters / `run.developer` on prod services). **Approvals** with `clouddeploy.approver` for a separate group (SRE/release managers). **Private pools** for private clusters, **Binary Authorization** on targets, **deploy policies** for freezes, and **audit logs** plus Pub/Sub notifications to SIEM. Manage the pipeline and targets **as code** in Git (`gcloud deploy apply` from a reviewed pipeline).

**Q10. How do you achieve full GitOps-like automation while keeping safety in Cloud Deploy?**
**A:** Merge to main → Cloud Build builds, scans, attests → **creates a release** → **auto-rollout to dev** → `promoteReleaseRule` **auto-promotes to staging** after verify passes → staging verify (integration/e2e/load tests) → **auto-promote to prod with canary** + `advanceRolloutRule` after soak time + SLO-based verification → `repairRolloutRule` **rolls back automatically on failure**. Keep **approval only for high-risk services** and use **timedPromoteReleaseRule** for business-hours prod releases. This gives high **deployment frequency** with a low **change failure rate**, which is the DORA elite target.
