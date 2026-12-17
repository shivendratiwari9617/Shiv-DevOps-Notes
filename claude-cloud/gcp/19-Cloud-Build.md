# 19. Cloud Build

## Main Service – Cloud Build
Cloud Build is GCP's **serverless CI/CD execution service**. It runs builds as a **sequence of steps, where each step is a container image** that runs on Google-managed workers (default pool) or **private pools** inside your network. Steps share a **`/workspace` volume**, can run **sequentially or in parallel (`waitFor`)**, and produce artifacts (images, packages, files) pushed to **Artifact Registry/GCS**. It integrates natively with **GitHub, GitLab, Bitbucket, Cloud Source Repos (repositories 2nd gen connections)**, **Secret Manager**, **Cloud Deploy**, **Binary Authorization** and **SLSA provenance** generation, and is billed **per build-minute**.

---

## Entities and Sub-Entities

### 1. Build
- A single execution of a build config: **source + ordered steps + options + artifacts**. Each build has an ID, status (QUEUED → WORKING → SUCCESS/FAILURE/TIMEOUT/CANCELLED), logs, and timing per step.
- **Build timeout** (default 60 min, up to 24h) and **queue TTL**. Builds run as a **service account identity** (user-specified SA recommended).

### 2. Build Config File (`cloudbuild.yaml` / `.json`)
- A declarative definition of `steps`, `substitutions`, `options`, `images`, `artifacts`, `availableSecrets`, `timeout`, `serviceAccount` and `logsBucket`. It is **versioned in Git with the app code** (pipeline-as-code).
- An alternative is a **Dockerfile-only** build (`gcloud builds submit --tag`) or **Buildpacks** (`--pack`) for source-to-image without a Dockerfile.

### 3. Build Steps
- Each step = **`name`** (builder container image, e.g. `gcr.io/cloud-builders/docker`, `gcr.io/google.com/cloudsdktool/cloud-sdk`, `hashicorp/terraform`, any public/private image) + **`args`/`entrypoint`/`script`** + `env` + `dir` + `id` + `waitFor` + `timeout`.
- **`/workspace`** is a persistent volume shared across steps (source code + outputs). **Volumes** share extra paths between steps. Each step runs with **Docker access** for builds.
- **Parallelism**: `waitFor: ['-']` starts a step immediately. `waitFor: ['step-id']` creates a **DAG** (e.g., run unit tests and lint in parallel, then build).

### 4. Builders (Cloud Builders)
- **Google-supported builders**: `docker`, `gcloud`, `kubectl`, `git`, `gsutil`, `npm`, `go`, `mvn`, `gke-deploy`. **Community builders** and **any public container image** can also be used as a step.
- **Custom builders**: your own images with your toolchain (e.g., a pinned Terraform + tflint + checkov image) stored in Artifact Registry.

### 5. Substitutions
- **Built-in variables**: `$PROJECT_ID`, `$BUILD_ID`, `$COMMIT_SHA`, `$SHORT_SHA`, `$BRANCH_NAME`, `$TAG_NAME`, `$REPO_NAME`, `$LOCATION`, `$_PR_NUMBER`.
- **User-defined substitutions** (must start with `_`, e.g. `_ENV`, `_REGION`), set per trigger. One `cloudbuild.yaml` can be **reused across environments**. `substitution_option: ALLOW_LOOSE` allows undefined substitutions.

### 6. Triggers
- **Event-based automation** that starts builds on: **push to branch** (regex), **push new tag**, **pull request** (GitHub/GitLab/Bitbucket comment control), **manual invocation**, **Pub/Sub message**, **webhook** (any external system) and **Cloud Scheduler** (cron).
- **Trigger configs**: source repo connection, **included/ignored files filters** (monorepo: only build `services/orders/**` when it changes), the config file path, substitutions, the **service account** and **approval required** (manual gate before the build runs).
- **Comment control** for PRs from forks/external contributors (`/gcbrun`), so untrusted PRs can't run builds with secrets.

### 7. Repository Connections (2nd gen)
- **Connection** (to a GitHub/GitHub Enterprise/GitLab/Bitbucket host, with OAuth/App tokens stored in **Secret Manager**) → **linked repositories**. Regional resources managed through IAM and Terraform.
- **Developer Connect**: a newer unified way to connect source repos across Google Cloud developer tools.

### 8. Worker Pools
- **Default pool**: Google-managed, shared, **public internet access**, no VPC access. Machine types go from `e2-standard-2` (default) up to `e2-highcpu-32`.
- **Private pools**: dedicated workers in a **Google-managed producer network peered with your VPC**. They can reach **private resources** (private GKE control plane, private Artifact Registry/Nexus, Cloud SQL, on-prem through VPN/Interconnect), support **no public egress** (all egress through your VPC/NAT), custom machine types and **VPC-SC**.
- **Private pool networking**: requires a **PSA peering range**. Use **NAT/static egress IPs** for external allowlists. **Org policy `cloudbuild.allowedWorkerPools`** forces all builds onto approved private pools.

### 9. Secrets in Builds
- **`availableSecrets.secretManager`** with `versionName: projects/P/secrets/S/versions/latest` → `env: 'TOKEN'`. In steps, use **`secretEnv: ['TOKEN']`** and reference it as `$$TOKEN` (double `$` escapes substitution).
- **Never** hardcode secrets in YAML or substitutions. Cloud Build masks secrets in logs only partially, so avoid echoing them. Grant the build SA `secretmanager.secretAccessor` **on specific secrets**.

### 10. Service Account (Build Identity)
- **User-specified SA per trigger** (recommended). Grant only what the pipeline needs, e.g. `artifactregistry.writer` on one repo + `clouddeploy.releaser`. The **legacy Cloud Build SA** (`PROJECT_NUMBER@cloudbuild.gserviceaccount.com`) was historically too broad.
- **Separate SAs for CI (build/test/push)** and CD (deploy to prod), because a compromised PR build must not be able to deploy to production.

### 11. Artifacts and Images
- **`images:`** field: images pushed to Artifact Registry at the end of a successful build, with **digests recorded in build results**. **`artifacts:`** sends files to GCS, and Maven/npm/Python packages go to Artifact Registry.
- **Build provenance (SLSA Level 3)**: automatically generated, **signed provenance** for images and artifacts (requested with `requestedVerifyOption: VERIFIED`).

### 12. Caching and Performance
- **Docker layer caching**: `--cache-from` a previously pushed image, or **Kaniko** (`--cache=true`) with a layer cache in Artifact Registry.
- **Dependency caching**: save/restore `~/.m2`, `node_modules` and similar to/from GCS between builds. Use **larger machine types** (`options.machineType: E2_HIGHCPU_8`) for CPU-heavy builds, plus **parallel steps** and **included-files filters** to skip unnecessary builds.

### 13. Logging and Notifications
- **Build logs** go to **Cloud Logging** (default) and/or a **GCS logs bucket** (`logsBucket`, `options.logging: CLOUD_LOGGING_ONLY` is required with user-specified SAs unless you set a bucket).
- **Build status notifications**: Cloud Build publishes to the **`cloud-builds` Pub/Sub topic**, which drives **Slack/email/Chat notifiers** (Cloud Run notifier images), and **GitHub commit status checks** for PR gating.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Cloud Build trigger for GitHub pushes from the Console? Step by step.**
**A:** First connect the repo: ☰ **Cloud Build → Repositories** → **2nd gen** tab → **CREATE HOST CONNECTION** → **GitHub** → Region, Name → **CONNECT** (authorize the GitHub App) → **LINK REPOSITORY** → select the repo → **LINK**. Then **Triggers** → **+ CREATE TRIGGER**: Name, **Region**, **Event: Push to a branch**, **Source: 2nd gen** repo, **Branch: `^main$`**, under **Included files filter** set `services/orders/**`. **Configuration: Cloud Build configuration file** → location `/cloudbuild.yaml`. Add **Substitution variables** (`_ENV=dev`), **Service account**: the dedicated CI SA → **CREATE**. Test with **RUN**.

**Q2. Write the structure of a typical production cloudbuild.yaml for a containerized app.**
**A:** Steps: (1) `id: test` – run unit tests (`node`/`maven` image). (2) `id: lint` with `waitFor: ['-']` running in parallel (lint/SAST, e.g. semgrep). (3) `id: build` – `docker build -t $_REGION-docker.pkg.dev/$PROJECT_ID/apps/orders:$SHORT_SHA --cache-from ...` with `waitFor: ['test','lint']`. (4) `id: scan` – `gcloud artifacts docker images scan` + a severity check that fails on CRITICAL. (5) Push through `images:`. (6) `id: release` – `gcloud deploy releases create rel-$SHORT_SHA --delivery-pipeline=orders --images=orders=...`. Plus `options: {logging: CLOUD_LOGGING_ONLY, machineType: E2_HIGHCPU_8}`, `serviceAccount`, `availableSecrets`, and `timeout: 1800s`.

**Q3. How do you build and deploy to a private GKE cluster whose control plane has no public endpoint?**
**A:** The default pool can't reach private endpoints. Create a **private pool** (☰ **Cloud Build → Worker Pools → + CREATE** → Name, Region, **Private network: select the VPC** (PSA peering range), **Assign external IPs: off**, machine type → **CREATE**). Make sure the **control plane authorized networks include the private pool's range**, or use the **DNS-based control plane endpoint** with IAM, which avoids network plumbing. Set `options.pool.name: projects/P/locations/R/workerPools/POOL` in the config. Better still, have Cloud Build **create a Cloud Deploy release**, and Cloud Deploy (on the private pool) deploys.

**Q4. How do you handle secrets securely in Cloud Build?**
**A:** Store them in **Secret Manager**. In `cloudbuild.yaml`: `availableSecrets: secretManager: - versionName: projects/$PROJECT_ID/secrets/npm-token/versions/latest, env: NPM_TOKEN`. In the step: `secretEnv: ['NPM_TOKEN']` and use `$$NPM_TOKEN`. Grant the **build SA `secretAccessor` on that secret only**. Never put secrets in **substitutions** (they show up in the trigger config and logs) or in Docker build args baked into image layers (use **BuildKit `--secret`** mounts). Turn on **comment control** so fork PRs can't access secrets.

**Q5. Builds are slow (25 min). How do you speed them up?**
**A:** 1) **Parallelize** independent steps with `waitFor` (tests, lint and scans together). 2) Use **Docker layer caching** (`--cache-from` / Kaniko cache) and order the Dockerfile so **dependencies are installed before the code is copied**. 3) **Cache dependencies** (Maven/npm) in GCS. 4) Use **bigger machines** (`E2_HIGHCPU_32`). 5) Use **monorepo included-files filters** so only changed services build. 6) Use **slimmer base images** and multi-stage builds. 7) Split long integration tests into a separate async pipeline. Measure per-step timings in the build details and track build duration as a **DORA lead-time metric**.

**Q6. How do you design a monorepo CI strategy with Cloud Build for 40 microservices?**
**A:** Use **one trigger per service** with **included-files filters** (`services/payments/**`, plus shared `libs/**` paths that affect it) pointing to `services/payments/cloudbuild.yaml`. A **shared template config** with substitutions (`_SERVICE`, `_REGION`) avoids copy-pasting. Use **Terraform to generate the triggers** from a service catalog. Run PR triggers for **tests/lint/plan only** with the CI SA, and **main-branch triggers** for build + push + Cloud Deploy release. Use a **shared private pool** for internal dependencies, and send status notifications to each team's Slack channel.

**Q7. How do you prevent a malicious PR from stealing secrets or deploying to prod?**
**A:** **PR triggers** use **comment control** (`/gcbrun` by a maintainer) for forks/external contributors, run with a **low-privilege CI SA** (no secrets, no deploy permissions), and don't use private pools that have prod network access. **Deploy triggers** run only on **protected branches/tags** (branch protection + required reviews), use a **separate CD SA**, and require **approval** (trigger approval or Cloud Deploy approval). Use **Binary Authorization + SLSA provenance** so only images built by trusted triggers can be deployed. Audit trigger/SA changes through audit logs.

**Q8. How do you run Terraform through Cloud Build safely?**
**A:** **PR trigger**: `terraform fmt -check`, `validate`, `tflint`, **`checkov/conftest` policy checks**, `terraform plan -out=tfplan`, and post the plan to the PR. **Merge to main trigger**: `terraform apply tfplan`, either with **approval required** or by re-planning and applying. Store state in a **GCS backend** (versioned, locked). Use a **dedicated Terraform SA per environment/stack** with least privilege, impersonated by the build, and a **private pool** for org-level/private resources. Run separate triggers per directory (`envs/prod/**`) for blast-radius control.

**Q9. A build fails with a "permission denied" error pushing to Artifact Registry. How do you debug?**
**A:** 1) Check **which SA the build ran as** (Build details → **Execution details → Service account**). 2) Check that the SA has **`roles/artifactregistry.writer` on the target repo** (watch for repos in a **different project**). 3) Check the **image path/region** (`asia-south1-docker.pkg.dev/PROJECT/REPO/...`), since a wrong path looks like an auth failure. 4) Check for **VPC-SC** perimeter violations in audit logs (private pool or perimeter config). 5) With user-specified SAs, logging must be set (`CLOUD_LOGGING_ONLY` or a logs bucket), otherwise the build fails before any steps run. Use **Policy Troubleshooter** to confirm.

**Q10. How do you measure and improve CI/CD performance (DORA metrics) with Cloud Build?**
**A:** Export **build events** (`cloud-builds` Pub/Sub topic → BigQuery) and **Cloud Deploy rollout events**, then compute **deployment frequency**, **lead time for changes** (commit timestamp → prod rollout), **change failure rate** (rollbacks/failed rollouts) and **MTTR**. The **Four Keys** pattern does exactly this on GCP. Show it in a Looker Studio dashboard. Improve by speeding up builds, automating tests and approvals, using smaller batches, and adding **canary + automated rollback** in Cloud Deploy.
