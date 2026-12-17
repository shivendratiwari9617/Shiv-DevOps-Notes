# 23. AWS CodePipeline, CodeBuild and CodeDeploy (AWS-Native CI/CD)

## Main Service – AWS Developer Tools for CI/CD
**CodePipeline** is a **managed continuous-delivery orchestrator** that models the release process as **stages and actions** (source → build → test → approve → deploy) and moves **artifacts** between them. **CodeBuild** is a **serverless build and test service** (containerized, per-minute billing, scales out with no build servers) driven by a **`buildspec.yml`**. **CodeDeploy** automates **deployments to EC2/on-premises, Lambda and ECS** with **in-place, rolling, canary, linear and blue/green strategies, health checks and automatic rollback**. Together with IAM, S3, ECR, CloudFormation/Terraform and CloudWatch they form the AWS-native CI/CD toolchain, often used alongside GitHub/GitLab (which host the source, since **CodeCommit is closed to new customers**).

---

## Entities and Sub-Entities

### CodePipeline

#### 1. Pipeline, Stages and Actions
- A **pipeline** has ordered **stages** (e.g., Source, Build, Test, Staging, Approval, Prod), each with **actions** that run sequentially or in parallel (by `runOrder`). Action categories: **Source, Build, Test, Deploy, Approval, Invoke**.
- Providers: Source (**GitHub/GitLab/Bitbucket via CodeConnections**, S3, ECR, CodeCommit legacy), Build/Test (**CodeBuild**, Jenkins), Deploy (**CodeDeploy, ECS, CloudFormation, S3, Elastic Beanstalk, Lambda invoke, Step Functions, EKS**), Approval (**manual approval via SNS**).

#### 2. Artifacts and Artifact Store
- Actions pass **input/output artifacts** (zip files) through an **S3 artifact bucket** (one per region, encrypted with the **default or a customer-managed KMS key**). Build outputs (e.g., `imageDetail.json`, `taskdef.json`, templates) feed later stages.
- For **cross-account or cross-region** deployments, the artifact bucket and **KMS CMK must be shared** (key policy + bucket policy) and each region needs its own artifact bucket.

#### 3. Pipeline Types, Triggers and Execution Modes
- **V2 pipelines** support **pipeline-level variables**, **triggers with filters** (branches, **Git tags**, file paths, pull request events), and **execution modes**: **SUPERSEDED** (newer execution replaces waiting ones), **QUEUED** (in order), **PARALLEL** (independent executions). Billing in V2 is **per action execution minute** (V1 is per active pipeline).
- Sources trigger by **webhook/EventBridge** (no polling). **Stage conditions** (before-entry checks, on-success, on-failure **automatic rollback** to the last good execution) strengthen release control.

#### 4. Approvals, Cross-Account Actions and IAM
- **Manual approval** actions notify via **SNS** (with a review URL/comments) and block the pipeline until approved/rejected (with a timeout). Use them before production for regulated releases.
- **IAM**: a **pipeline service role** plus per-action roles. Cross-account deploys use a **role in the target account that the pipeline assumes** (trusted tooling account), so the **tooling account** holds the pipeline and **workload accounts** hold least-privilege deploy roles, with SCP/permission boundaries as guardrails.

### CodeBuild

#### 5. Build Project and Environment
- A **project** defines the **source**, **environment** (managed images for Amazon Linux/Ubuntu/Windows with runtimes, or a **custom image from ECR**), **compute type** (small → 2xlarge, **ARM/Graviton**, **GPU**, **Lambda compute** for fast, small builds, and **EC2 compute / reserved capacity fleets** for faster starts and caching), **service role**, **timeout (5 min–8 h)**, **VPC config** (for private resources), **environment variables** and **logs** (CloudWatch/S3).
- **`privilegedMode: true`** is required to run Docker-in-Docker builds (`docker build`), so isolate and restrict such projects. Concurrency defaults to 60 builds (quota adjustable), with queued builds when exceeded.

#### 6. buildspec.yml
- YAML (**version 0.2**) in the repo root (or inline): **`env`** (`variables`, **`parameter-store`**, **`secrets-manager`** references), **`phases`** (`install` runtimes, `pre_build` login/tests, `build` compile/package/docker, `post_build` push/notify), **`artifacts`** (files, base-directory, `secondary-artifacts`), **`cache`** (paths), **`reports`** (JUnit/Cucumber/coverage).
- Secrets come from **Secrets Manager/Parameter Store**, never plaintext env vars. A failing command in a phase fails the build, and `on-failure: CONTINUE/ABORT` can control the behavior of `build`/`pre_build`.

#### 7. Caching, Reports and Batch Builds
- **Caching**: **S3 cache** (dependencies such as `~/.m2`, `node_modules`) and **local cache** (Docker layer, source, custom), which cuts build time and cost significantly. **Report groups** collect **test results and code coverage** with trends in the console.
- **Batch builds** run build graphs/lists/matrices in parallel (e.g., multi-arch, multi-version), and **webhooks** with filter groups trigger builds on PR/push events directly. **CodeBuild-hosted GitHub Actions runners** let GitHub Actions workflows run on managed CodeBuild compute.

#### 8. Container Image Build and Security Scanning
- Typical build: `aws ecr get-login-password | docker login` → `docker buildx build --platform linux/amd64,linux/arm64 -t $REPO:$CODEBUILD_RESOLVED_SOURCE_VERSION --push` → write `imagedefinitions.json`/`imageDetail.json` artifact. Tag images with the **commit SHA**, never `latest`.
- Add quality gates: unit tests, **SAST** (CodeGuru Security/Semgrep/SonarQube), **dependency scanning** (SCA), **IaC scanning** (checkov/cfn-nag/tfsec), **container scanning** (Trivy, ECR enhanced scanning/Inspector), license checks and image signing, failing the build on policy violations.

### CodeDeploy

#### 9. Application, Compute Platform and Deployment Group
- An **application** has a **compute platform**: **EC2/On-premises** (needs the **CodeDeploy agent**), **AWS Lambda** (alias traffic shifting), or **Amazon ECS** (task set traffic shifting behind an ALB/NLB). A **deployment group** defines the target (EC2 tags or ASG, Lambda function/alias, ECS service), **service role**, deployment configuration, **load balancer**, triggers and **rollback settings**.
- A **revision** = the application bundle (zip/tar in S3, or GitHub) + **AppSpec**. A deployment = applying a revision to a deployment group.

#### 10. Deployment Types and Configurations
- **EC2 in-place** (stop the app, install, start on the same instances, with configs `OneAtATime`, `HalfAtATime`, `AllAtOnce`, or a custom minimum healthy hosts) and **EC2 blue/green** (provision a new ASG copy, shift the load balancer traffic, terminate the old after a wait period). **Lambda**: `Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`, `AllAtOnce`. **ECS**: blue/green with canary/linear/all-at-once through **two target groups and a test listener**.
- Choose **blue/green** for zero downtime and instant rollback (at a temporary double capacity), **in-place** for cost-sensitive or stateful hosts.

#### 11. AppSpec File and Lifecycle Hooks
- **EC2 `appspec.yml`**: `files` (source → destination), `permissions`, and **hooks** in order: `ApplicationStop` → `DownloadBundle` → `BeforeInstall` → `Install` → `AfterInstall` → `ApplicationStart` → **`ValidateService`** (plus `BeforeBlockTraffic/AfterBlockTraffic/BeforeAllowTraffic/AfterAllowTraffic` with a load balancer). **Lambda**: `BeforeAllowTraffic`, `AfterAllowTraffic` hook functions (smoke tests). **ECS**: `BeforeInstall`, `AfterInstall`, `AfterAllowTestTraffic`, `BeforeAllowTraffic`, `AfterAllowTraffic` hook Lambdas.
- Hooks run scripts/Lambdas that **validate the release**. A failing hook fails the deployment and triggers rollback.

#### 12. Automatic Rollback, Alarms and Monitoring
- **Automatic rollback** on **deployment failure** or when a **CloudWatch alarm** fires during the deployment (5XX rate, latency, errors), by redeploying the last known good revision (EC2) or shifting traffic back (Lambda/ECS blue/green). Combine with **ALB health checks** and **ASG** integration (new instances launched during scale-out get the latest successful revision).
- **Notifications** via SNS/EventBridge/AWS User Notifications/Chatbot, deployment logs on instances (`/opt/codedeploy-agent/deployment-root/...`) and in CloudWatch.

### Cross-Cutting

#### 13. Alternatives and When to Use Which
- **GitHub Actions/GitLab CI/Jenkins** often handle CI (rich ecosystem, PR checks) with **OIDC to AWS**, and **CodeDeploy/CodePipeline** or **Argo CD/Flux (EKS GitOps)** handle CD. AWS-native is attractive for **AWS-only shops, IAM-integrated, no servers, compliance/audit in one place**, but the plugin ecosystem and UX are weaker.
- For **EKS**, GitOps (Argo CD/Flux) is preferred over CodeDeploy (not supported for EKS), and for **ECS** use CodeDeploy blue/green or ECS native blue/green. For **Lambda/SAM**, use CodeDeploy traffic shifting. For **IaC**, CloudFormation/Terraform deploy actions.

#### 14. Pipeline Security and Governance
- **Least privilege** (separate roles for the pipeline, build and deploy), **no long-lived secrets** (OIDC/roles, Secrets Manager), **encrypted artifacts (KMS)**, **branch protection and code review**, **signed artifacts**, **approvals** for prod, **change windows** (stage conditions), **audit** with CloudTrail and pipeline execution history, **separate accounts** for build/staging/prod, and **SCPs** preventing manual changes in prod.
- Build-time threats: poisoned dependencies, leaked secrets in logs (mask), privileged mode abuse, and untrusted PR builds (don't expose secrets to forked PRs).

#### 15. Observability and DORA Metrics
- **EventBridge events** for pipeline/stage/action state changes and CodeBuild/CodeDeploy states, notification rules to Slack/Teams (Chatbot), and **CloudWatch metrics** (build duration, failed builds, queue time).
- Track **DORA metrics**: deployment frequency, lead time for changes, change failure rate, **MTTR**, from pipeline execution events, and use them for SRE reviews and continuous improvement.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a CI/CD pipeline for a containerized app (GitHub → build → ECR → ECS) from the console? Step by step.**
**A:** First **CodeBuild → Create build project**: name, **Source: GitHub** (connect via CodeConnections), **Environment: Managed image, Amazon Linux, Standard runtime, tick Privileged**, a **service role** (ECR push), **Buildspec: use a buildspec file**, logs → **Create**. Then **CodePipeline → Create pipeline → Build custom pipeline** → name, **execution mode: Superseded**, new service role → **Source: GitHub (via GitHub App)**, repo, branch, **trigger on push** → **Build: AWS CodeBuild** (select the project) → skip Test → **Deploy: Amazon ECS** (cluster, service, `imagedefinitions.json`) or **Amazon ECS (Blue/Green)** (CodeDeploy) → **Review → Create pipeline**. Push a commit and watch it run. Add a **manual approval** stage before prod.

**Q2. Write the key parts of a buildspec for a Docker build/push to ECR with caching and test reports.**
**A:** Version `0.2`; `env.variables` (`REPO`), `env.secrets-manager` for tokens; **`pre_build`**: `aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY`, `TAG=${CODEBUILD_RESOLVED_SOURCE_VERSION:0:8}`, unit tests (output JUnit into `reports`); **`build`**: `docker buildx build --cache-from ... -t $REGISTRY/$REPO:$TAG .`, security scan (Trivy); **`post_build`**: `docker push $REGISTRY/$REPO:$TAG`, write `imagedefinitions.json` (`[{"name":"app","imageUri":"..."}]`); **`artifacts`**: `imagedefinitions.json`; **`cache.paths`** for dependencies/Docker layers; **`reports`**: JUnit/coverage. Enable **local Docker layer cache** in the project for speed.

**Q3. How do you do a safe deployment to production with approvals, cross-account roles and rollback?**
**A:** Run the pipeline in a **tooling account** with stages: Source → Build (build once, immutable artifact/image digest) → Deploy-Staging (assume role in the staging account) → Integration tests (CodeBuild) → **Manual Approval** (SNS to approvers, with review links) → Deploy-Prod (assume role in the prod account) with **blue/green/canary through CodeDeploy** and **CloudWatch alarm-based automatic rollback**. Artifact bucket and **KMS key shared** with the target accounts, roles scoped to the services deployed, and V2 **stage conditions/rollback** to revert to the last good execution. Use the same artifact across environments and keep the environment-specific config separate.

**Q4. Explain CodeDeploy blue/green for ECS. How does traffic shifting and rollback work?**
**A:** Create an ECS service with the **CODE_DEPLOY** deployment controller, an **ALB with two target groups (blue/green)**, a **production listener (:443)** and a **test listener (:8443)**. A new deployment creates a **replacement task set** (green) attached to the other target group, runs `AfterAllowTestTraffic` hook tests against the test listener, then **shifts traffic** per the config (`ECSCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`, or all-at-once), and finally terminates the blue tasks after the **wait time**. If a hook fails or a **CloudWatch alarm** fires, CodeDeploy **reroutes traffic back to blue**. The `appspec.yaml` references the task definition and container/port.

**Q5. How do you deploy to EC2 fleets with CodeDeploy? What does the appspec look like and what breaks it?**
**A:** Install the **CodeDeploy agent** (via SSM Distributor/user data) and give the **instance profile** S3 read access to the bundle bucket. **Create application (EC2/On-premises) → Create deployment group** (name, **service role**, **Amazon EC2 Auto Scaling group or tag filters**, **deployment settings: `OneAtATime`/`HalfAtATime`**, **load balancer target group** (traffic is blocked per instance during deployment), **automatic rollback on failure/alarm**) → **Create deployment** with the S3 revision. `appspec.yml` maps `files` (`source: /` → `destination: /opt/app`) and hooks (`ApplicationStop`, `AfterInstall`, `ApplicationStart`, `ValidateService`). Common failures: agent not running/permissions, a script exit code ≠ 0, wrong file permissions, ValidateService timing out, or the ASG instances missing the revision.

**Q6. How do you make builds fast and cheap in CodeBuild?**
**A:** Use **caching** (S3 for dependencies, local Docker layer cache, `docker buildx --cache-to type=registry` to ECR), **right-size the compute** (ARM Graviton, **Lambda compute** for tiny builds, reserved capacity fleets to remove provisioning time), **parallelize** tests (batch builds, test splitting), **slim base images** (pre-baked in ECR with dependencies), avoid rebuilding unchanged modules (path filters and monorepo tooling like Nx/Bazel), shorten the timeout, and use **webhook filters** so only relevant changes trigger. Track build duration/queue time in CloudWatch, and set concurrency limits to avoid surprise cost.

**Q7. How do you manage secrets and credentials in the pipeline securely?**
**A:** No static AWS keys: builds use the **CodeBuild service role** (and `sts:AssumeRole` into target accounts), and external systems (GitHub) use **CodeConnections** (OAuth app) or **OIDC** for GitHub Actions. App secrets and tokens are referenced from **Secrets Manager/Parameter Store** in the buildspec (`env.secrets-manager`), which CodeBuild masks in logs, scoped by the role's IAM policy. Artifacts are **KMS-encrypted**, the build logs are access-controlled, **privileged mode** only where needed, no secrets for builds from forked PRs, and **rotate** the secrets and audit usage via CloudTrail. Add secret scanning (git-secrets/gitleaks) in the pipeline.

**Q8. A deployment failed halfway. How do you troubleshoot CodePipeline, CodeBuild and CodeDeploy failures?**
**A:** **CodePipeline**: open the failed action → **Details** (and **View in CodeBuild/CodeDeploy**) for the exact error, typical causes are IAM/KMS permission errors on artifacts, wrong artifact names or cross-account bucket policies. **CodeBuild**: **Build history → Phase details** (which phase failed) and the **CloudWatch logs**, with common errors such as buildspec syntax, missing permissions (ECR push), Docker daemon (privileged off), memory/timeout, or network (no NAT in a VPC build). **CodeDeploy**: **deployment → Events** and per-instance lifecycle event logs (`/var/log/aws/codedeploy-agent/` and `deployment-logs`), checking the hook script exit codes, agent health, and target group health. Then use **Retry failed actions** or **rollback**.

**Q9. How do you implement trunk-based CD with feature flags and canary on AWS?**
**A:** Every merge to `main` triggers build → tests → deploy to staging automatically, and then **production via canary** (Lambda alias `Canary10Percent5Minutes` or ECS blue/green linear), with **CloudWatch alarms** (error rate, p99 latency, business KPIs) guarding automatic rollback. Incomplete features hide behind **feature flags (AWS AppConfig)** with gradual rollout and instant kill switches, which decouples **deploy from release**. Keep branches short-lived, require PR checks (unit, lint, security scans), and use **database expand/contract migrations** so rolling/canary versions can coexist.

**Q10. CodePipeline vs GitHub Actions vs Jenkins: how do you choose?**
**A:** **CodePipeline/CodeBuild/CodeDeploy**: serverless, **IAM-native** (no secrets for AWS), good audit/compliance and cross-account patterns, CodeDeploy blue/green for EC2/ECS/Lambda, but a smaller ecosystem and clunkier UX. **GitHub Actions**: best developer experience, a huge marketplace, PR-centric, **OIDC to AWS**, so it's the common CI choice for product companies hosting code on GitHub. **Jenkins**: maximum flexibility and plugins but high operational overhead (patching, scaling agents). A pragmatic setup: **GitHub Actions for CI + OIDC**, **CodeDeploy/ECS/Argo CD for CD**, or CodePipeline for AWS-centric governed flows.

**Q11. How would you structure CI/CD for many microservices and accounts at scale?**
**A:** Standardize with **reusable pipeline templates** (CDK Pipelines/Terraform modules/CloudFormation StackSets or GitHub reusable workflows) so each service gets a consistent pipeline from a small config file. Central **tooling account** (pipelines, ECR, artifact buckets), per-environment accounts with **assumable deploy roles**, **monorepo or polyrepo** with path-based triggers, shared build images, org-wide **policy checks** (OPA/Conftest, cfn-guard), **SBOM/signing**, and a platform portal/CLI for onboarding. Track DORA metrics per service, enforce **SCPs** to block manual console changes in prod, and provide golden paths so teams don't hand-roll pipelines.

**Q12. How do you roll back reliably, and what makes a rollback safe?**
**A:** Rollback is **deploying a previous known-good immutable artifact** (image digest/AMI/Lambda version), automated by **CodeDeploy auto-rollback** on alarms/hook failures, **CodePipeline V2 stage rollback** or an alias/target-group flip for blue/green. It's safe when: artifacts are **immutable and retained** (ECR lifecycle doesn't delete them), DB changes are **backward compatible** (expand → migrate → contract, no destructive migrations in the same release), config/feature flags can be reverted independently, health checks and SLO alarms detect the regression quickly, and **rollbacks are rehearsed** regularly. For irreversible data changes use roll-forward fixes instead.
