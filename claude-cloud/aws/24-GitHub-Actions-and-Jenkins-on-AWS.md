# 24. GitHub Actions and Jenkins on AWS

## Main Service – CI/CD Automation with GitHub Actions and Jenkins on AWS
**GitHub Actions** is GitHub's **event-driven CI/CD platform**: **workflows** (YAML) made of **jobs and steps** run on **runners** (GitHub-hosted VMs or your self-hosted ones), triggered by repo events, schedules or manual dispatch. On AWS it authenticates with **OIDC federation** (no stored AWS keys) to push images to ECR, deploy to ECS/EKS/Lambda and run Terraform. **Jenkins** is the long-standing **open-source automation server** (controller + agents, **Jenkinsfile** pipelines, 1,800+ plugins) that you **host yourself** on EC2/EKS, scaling ephemeral agents on Spot/pods. Product companies mostly choose **GitHub Actions for new work** and keep Jenkins for legacy or highly customized pipelines.

---

## Entities and Sub-Entities

### GitHub Actions

#### 1. Workflows, Events, Jobs and Steps
- A **workflow** (`.github/workflows/*.yml`) is triggered by **events** (`push`, `pull_request`, `workflow_dispatch`, `schedule`, `release`, `workflow_call`, `repository_dispatch`). It has **jobs** (each on a fresh runner, parallel by default or ordered with `needs`) that contain **steps** (shell commands or **actions**).
- **Actions** are reusable units: marketplace actions, **composite actions** (steps bundle), **JavaScript** and **Docker** actions. Use **`concurrency`** groups to cancel superseded runs and avoid parallel deploys to the same environment.

#### 2. Runners: GitHub-Hosted vs Self-Hosted
- **GitHub-hosted** (ephemeral Ubuntu/Windows/macOS VMs, larger runners, ARM, static-IP options, zero ops, per-minute billing, cannot reach private VPC resources unless via larger runners with Azure private networking or public endpoints). **Self-hosted runners** run in **your AWS VPC** (private DB, internal registries, GPU, custom tooling, cost control).
- Self-hosted on AWS: **EC2 ephemeral runners** (ASG or the open-source **terraform-aws-github-runner** that scales from webhooks via API Gateway/SQS/Lambda, Spot-capable), **Actions Runner Controller (ARC) on EKS** (runner scale sets → one pod per job, scale to zero), or **CodeBuild-hosted runners**. Always use **ephemeral** (one job per runner) runners for security.

#### 3. OIDC Federation to AWS (No Long-Lived Keys)
- GitHub issues a **short-lived OIDC JWT** per job (`permissions: id-token: write`) with claims (`sub`, `repo`, `ref`, `environment`, `job_workflow_ref`). AWS IAM has an **OIDC identity provider** (`token.actions.githubusercontent.com`, audience `sts.amazonaws.com`), and a **role** whose **trust policy** allows `sts:AssumeRoleWithWebIdentity` with **conditions on `sub`** (e.g., `repo:myorg/myrepo:ref:refs/heads/main` or `repo:myorg/myrepo:environment:prod`).
- The action **`aws-actions/configure-aws-credentials`** exchanges the token for temporary credentials (1 h or less). Use **one role per environment/repo with least privilege**, and never use wildcards like `repo:myorg/*` for production roles.

#### 4. Environments, Secrets, Variables and Approvals
- **Environments** (`dev`, `staging`, `prod`) provide **protection rules** (required reviewers, wait timer, branch restrictions), **environment-scoped secrets/variables**, and deployment history. **Secrets** (encrypted; org/repo/environment level) and **variables** (non-sensitive config such as the role ARN and region).
- Pattern: build job (no prod access) → deploy-staging (auto) → deploy-prod (**environment with required reviewers**), and the OIDC `sub` includes `environment:prod` so only approved prod jobs can assume the prod role.

#### 5. Reusable Workflows, Composite Actions and Templates
- **Reusable workflows** (`on: workflow_call` with inputs/secrets, called with `uses: org/platform-workflows/.github/workflows/ci.yml@v3`) standardize CI/CD across hundreds of repos, and **organization workflow templates** bootstrap new repos. **Required workflows/rulesets** enforce checks org-wide.
- Version them (tags/SHAs), keep them backward compatible, and let the **platform team own the golden paths** (build, scan, push, deploy) while product teams pass parameters.

#### 6. Caching, Artifacts, Matrix and Performance
- **`actions/cache`** (dependencies, build outputs; keyed by lockfile hash), **Docker layer caching** (`docker/build-push-action` with `cache-from/to type=gha` or registry cache in ECR), **artifacts** (pass files between jobs, retention), and **matrix strategy** (OS × versions × architectures) with `fail-fast` and `max-parallel`.
- Speed levers: path filters, `needs` for fan-in/fan-out, test sharding, larger/self-hosted runners with warm caches, skipping unchanged services in monorepos, and cancelling superseded runs.

#### 7. Typical AWS Deployment Workflows
- **Container**: checkout → test → `aws-actions/configure-aws-credentials` (OIDC) → `amazon-ecr-login` → `docker/build-push-action` (multi-arch, tag with the commit SHA) → scan (Trivy/ECR) → deploy via `amazon-ecs-deploy-task-definition` or **GitOps** (update the image tag in a manifests repo watched by Argo CD) or `helm upgrade` against EKS.
- **Infrastructure**: `terraform fmt/validate/tflint/checkov` → `plan` on PR (comment the plan) → `apply` on merge to main behind an **environment approval**, with state in **S3 + DynamoDB/S3 locking** and the role limited to the target account. **Serverless**: SAM/CDK deploy through the OIDC role.

#### 8. Securing GitHub Actions (Supply Chain)
- Set **default `permissions: contents: read`** and grant extra per job, **pin third-party actions to full commit SHAs** (with Dependabot updates), avoid **`pull_request_target`** with untrusted code, never expose secrets to forked PRs, avoid **script injection** (`${{ github.event.issue.title }}` in `run:`; pass via env), protect `main` with **branch protection/rulesets** (reviews, required status checks, signed commits), and use **CODEOWNERS** on `.github/workflows`.
- Add **artifact attestations/provenance (SLSA)** and **image signing (cosign)**, **secret scanning + push protection**, **Dependabot/CodeQL**, and restrict allowed actions at the org level.

### Jenkins on AWS

#### 9. Jenkins Architecture: Controller and Agents
- The **controller** (UI, scheduling, config, job state in `JENKINS_HOME`) and **agents** (executors that run builds). Best practice: **0 executors on the controller**, all builds on **ephemeral agents**. Controller hosting options on AWS: **EC2** (ASG of size 1 with an EBS/EFS-backed `JENKINS_HOME`) or **EKS** via the official **Helm chart** (StatefulSet, PVC on gp3, ALB Ingress with ACM/WAF).
- Agents: **Kubernetes plugin** (a pod per build with containers per tool, **Spot nodes via Karpenter**), **EC2 Fleet/Amazon EC2 plugin** (on-demand/Spot agents with idle termination) or **ECS/Fargate plugin**, which gives elastic, cheap, clean build environments.

#### 10. Jenkinsfile, Pipelines and Shared Libraries
- **Declarative pipeline** (`pipeline { agent ... stages { stage('Build') { steps { ... } } } post { ... } }`) with `environment`, `credentials()`, `parallel`, `when`, `input` (manual approval), `options { timeout, retry, disableConcurrentBuilds }`. **Multibranch pipelines** auto-discover branches/PRs from GitHub via webhooks.
- **Shared libraries** (Groovy, versioned in Git) provide organization-wide reusable steps (`deployToEks(...)`), and **Jenkins Configuration as Code (JCasC)** + **Job DSL** keep the controller and jobs reproducible, instead of clicking in the UI.

#### 11. Jenkins Credentials, IAM and Secrets
- Use **IAM roles, not stored keys**: the controller/agent EC2 **instance profile** or **EKS Pod Identity/IRSA** for AWS access (assume per-environment roles with `withAWS(role: ...)` or `aws sts assume-role`). Secrets via the **Credentials plugin** backed by **AWS Secrets Manager** (credentials provider plugin) rather than plain Jenkins credentials.
- Mask secrets in logs, scope credentials by folder, and rotate them. For GitHub access use **GitHub App** credentials.

#### 12. Jenkins Operations: Storage, Backup, Upgrades and HA
- `JENKINS_HOME` on **EBS** (fast, AZ-bound, snapshots via DLM/AWS Backup) or **EFS** (multi-AZ, slower), exclude workspace/artifacts (store artifacts in S3). Jenkins OSS has **no native active-active HA**, so recovery = fast restore (infrastructure as code + JCasC + snapshots), a standby controller, or CloudBees CI for HA.
- **Plugin and core upgrades** are the biggest operational risk (security advisories, compatibility), so use a **staging controller**, a pinned `plugins.txt` in the Docker image, immutable controller images, and regular update windows.

#### 13. Jenkins Security
- **SSO (SAML/OIDC)**, **RBAC** (Role Strategy/Matrix), **CSRF protection**, **agent-to-controller access control**, **disable script console for most users**, keep the controller in a **private subnet** behind an **ALB + WAF**, TLS (ACM), restrict webhook sources, vet plugins (minimize), run agents with least-privilege IAM, and monitor with **audit logging**.
- Jenkins is a high-value target (it holds credentials to deploy to production), so treat it as **critical infrastructure** (patch quickly, network isolation, no credentials on the controller).

#### 14. Choosing Between GitHub Actions, Jenkins and AWS CodePipeline
- **GitHub Actions**: no servers, tight PR integration, huge marketplace, OIDC to AWS, cost per minute. **Jenkins**: full control/customization, runs in your network, complex legacy pipelines, but **high operational burden and security responsibility**. **CodePipeline/CodeBuild**: IAM-native, serverless, AWS-only (note #23).
- Migration pattern: strangler approach, moving pipelines gradually from Jenkins to Actions via reusable workflows while keeping shared libraries' logic as containerized scripts.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you let GitHub Actions deploy to AWS without storing keys? Step by step, including console clicks.**
**A:** **IAM → Identity providers → Add provider → OpenID Connect** → **Provider URL** `https://token.actions.githubusercontent.com`, **Audience** `sts.amazonaws.com` → **Add provider**. **IAM → Roles → Create role → Web identity** → select that provider and audience (the console asks for the GitHub organization/repository/branch) → attach a least-privilege policy (ECR push, ECS deploy) → **Create role**, then edit the **trust policy** so `token.actions.githubusercontent.com:sub` = `repo:myorg/myrepo:environment:prod` (and `aud` = `sts.amazonaws.com`). In GitHub: **Settings → Secrets and variables → Actions → Variables** → add `AWS_ROLE_ARN`. In the workflow: `permissions: id-token: write, contents: read` and `aws-actions/configure-aws-credentials@v4` with `role-to-assume: ${{ vars.AWS_ROLE_ARN }}`, `aws-region`.

**Q2. Write a secure CI/CD workflow for a container to ECS/EKS with approvals. What are the key elements?**
**A:** Triggers: `pull_request` (build + test + scan only) and `push` to `main` (deploy). Top-level `permissions: contents: read`, and the deploy job has `id-token: write`. Jobs: **test** → **build-and-push** (OIDC login, `amazon-ecr-login`, `docker/build-push-action` with the **commit SHA tag**, cache to ECR/GHA, Trivy scan, cosign sign) → **deploy-staging** (environment `staging`) → **deploy-prod** (environment `prod` with **required reviewers**; ECS `amazon-ecs-deploy-task-definition` with `wait-for-service-stability` or a GitOps commit/Argo CD sync). Set `concurrency: deploy-prod` (no overlapping), pin actions by SHA, and use `timeout-minutes`.

**Q3. How do you run self-hosted runners on AWS securely and cost-effectively?**
**A:** Use **ephemeral, autoscaled runners** in private subnets. Option A: **ARC on EKS** (**runner scale sets**): install the controller and scale set with Helm (GitHub App auth), each job gets a fresh pod (via Karpenter Spot nodes), scale to zero when idle, with Docker-in-Docker/Kaniko for builds. Option B: **terraform-aws-github-runner** (webhook → API Gateway → SQS → Lambda launches EC2 Spot runners, terminates after the job). Security: one job per runner, **no long-lived credentials** (the pod/instance role is minimal, jobs use OIDC roles), isolate runners for untrusted forks (or don't use self-hosted for public repos), egress controls and patched AMIs/images. Monitor queue time and cost per job.

**Q4. How do you standardize CI/CD for 200 repositories?**
**A:** Create a **platform repo with reusable workflows** (`ci-node.yml`, `build-push-ecr.yml`, `deploy-eks.yml`, `terraform-plan-apply.yml`) invoked via `workflow_call` with inputs (service name, environment) and OIDC role ARNs, versioned with tags (`@v2`), plus **composite actions** for shared steps and **organization templates** for new repos. Enforce with **repository rulesets/required workflows** (security scans, tests, signing), **CODEOWNERS** on workflow files, and **Dependabot** for action updates. Provide a `service.yaml` convention and docs, measure adoption and DORA metrics, and keep escape hatches for special cases.

**Q5. How do you build a safe Terraform pipeline with GitHub Actions?**
**A:** On **pull request**: `terraform fmt -check`, `validate`, **tflint**, **checkov/tfsec**, `terraform plan` (read-only role via OIDC) and post the plan as a PR comment. On **merge to main**: `plan` again, then `apply` in an **environment with required reviewers**, using a separate **apply role** limited to that account/path (trust condition on `environment:prod`). State in **S3 with versioning, encryption and locking** (DynamoDB or S3 native locking), **concurrency group per stack** to avoid parallel applies, drift detection via a scheduled `plan`, and an **OPA/Sentinel-like policy check** (Conftest). Keep the modules versioned and use workspaces/directories per environment.

**Q6. How do you protect against a compromised workflow or malicious PR?**
**A:** Least privilege tokens (`permissions` per job), **don't run untrusted PR code with secrets** (`pull_request` from forks has no secrets, avoid `pull_request_target` + checkout of the PR head), **pin actions by SHA**, avoid script injection by passing untrusted fields through environment variables, **protected branches/environments** (prod OIDC roles only for `environment:prod` or `ref:refs/heads/main`), short-lived **OIDC** credentials, ephemeral runners, **secret scanning/push protection**, audit logs, and CloudTrail alerts on unusual `AssumeRoleWithWebIdentity` (unexpected `sub`). Add **SCP/permission boundaries** so even a compromised CI role can't escalate or touch prod data.

**Q7. How do you set up Jenkins on EKS with dynamic agents? Step by step.**
**A:** Create the namespace, then `helm repo add jenkins https://charts.jenkins.io` and `helm install jenkins jenkins/jenkins -n jenkins -f values.yaml` with: **persistence on a gp3 StorageClass**, controller `numExecutors: 0`, **JCasC** config (security realm SSO via OIDC/SAML, role-based authorization, the **Kubernetes cloud** pointing to the in-cluster API with pod templates for build/Docker/Kaniko containers), plugin list pinned, **ServiceAccount with Pod Identity/IRSA** (deploy roles), and an **ALB Ingress** (ACM cert, WAF) for the UI/webhooks. In Jenkins, a pipeline requests `agent { kubernetes { yamlFile 'pod.yaml' } }`, so each build gets an ephemeral pod on Karpenter Spot nodes and disappears after the build. Back up `JENKINS_HOME` via EBS snapshots/AWS Backup.

**Q8. Jenkins keeps going down/slow. How do you make it resilient and scalable?**
**A:** Move builds off the controller (**0 executors, ephemeral agents**), size the controller (heap, CPU) and keep `JENKINS_HOME` on fast gp3/EBS with scheduled **snapshots**, keep **artifacts/logs in S3**, limit plugins, discard old builds, and use **Configuration as Code + immutable controller image** so rebuild takes minutes (the practical HA strategy for OSS). Place agents on **Spot** with a fallback, add queue/executor metrics (**Prometheus plugin → Grafana**) and alarms on queue length/wait time, offload heavy jobs to dedicated pools, use a staging controller for plugin upgrades, and consider **CloudBees CI** or migrating to Actions if the toil stays high.

**Q9. How do you manage credentials for deployment from Jenkins to multiple AWS accounts?**
**A:** The controller/agents have **no powerful credentials**. They use a base **IAM role (instance profile/IRSA)** that can only `sts:AssumeRole` into **per-account deploy roles** (`deploy-dev`, `deploy-prod`) with ExternalId/conditions, and the pipeline uses `withAWS(role:'arn:aws:iam::<acct>:role/deploy-prod')`. Prod roles are only assumable from the prod pipeline folder/credentials domain (and gated by the `input` approval stage). App secrets come from **Secrets Manager** via the credentials-provider plugin, and logs mask secrets. Audit through CloudTrail (session names include the job name/build number) and rotate/disable any legacy static keys.

**Q10. Compare GitHub Actions, Jenkins and CodePipeline, and describe a Jenkins to Actions migration.**
**A:** **Actions**: minimal ops, PR-native, ecosystem, OIDC, per-minute pricing, with limits for deep private-network work (solved with self-hosted runners). **Jenkins**: maximum flexibility and in-network execution, but patching/plugin/security burden. **CodePipeline**: IAM-native and serverless but less developer-friendly. **Migration**: inventory pipelines, classify by complexity, convert common stages to **reusable workflows**, run both in parallel for a period (shadow builds), migrate secrets to OIDC/Secrets Manager, move shared-library logic into containerized scripts/actions, migrate team by team with metrics (build time, failure rate), then decommission Jenkins with a final backup.

**Q11. How do you speed up slow CI pipelines (30+ minutes)?**
**A:** Profile first (job timing). Then: **caching** (dependency, Docker layers via registry cache), **parallelism** (matrix, test sharding, separate lint/unit/integration jobs with `needs`), **path filters/affected-only builds** in monorepos (Nx/Bazel/turbo), **faster runners** (larger or self-hosted with warm caches and Graviton), slimmer images, avoiding repeated installs, running heavy e2e tests post-merge or nightly with smoke tests on PRs, and **cancel superseded runs**. Measure p50/p95 pipeline duration and flaky-test rates as team KPIs, since fast feedback improves DORA lead time.

**Q12. How do you add supply-chain security (provenance, signing, SBOM) to the pipeline?**
**A:** In the build job: generate an **SBOM** (Syft/`docker buildx --sbom`), **scan** images and dependencies (Trivy/Grype, ECR enhanced scanning), build with **reproducible, pinned base images**, **sign** the image digest with **cosign (keyless via OIDC) or AWS Signer/Notation**, and publish **SLSA provenance attestations** (`actions/attest-build-provenance`). At deploy time, the cluster **admission controller (Kyverno/Ratify/Sigstore policy-controller)** verifies the signature/attestations and only allows images from your ECR. Pin actions by SHA, use ephemeral runners and protected branches, store the artifacts immutable (ECR tag immutability), and retain evidence for audits.
