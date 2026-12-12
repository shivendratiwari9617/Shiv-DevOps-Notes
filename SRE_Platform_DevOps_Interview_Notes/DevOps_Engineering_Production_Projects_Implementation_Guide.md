# 5 Production DevOps Engineering Projects – End-to-End Implementation (Interview Guide)

> Mindset: **DevOps is about shortening the path from idea to a safe, observable production change – repeatedly, with less pain.** In a product company I am measured on **lead time, deployment frequency, change failure rate, MTTR** (DORA), on developer experience, and on security/compliance being *automatic*, not on how many tools I know.
>
> Names, numbers and dates are **illustrative**. Replace with yours, keep the method. Remove any tool you did not truly use – interviewers follow up on every tool you name.
>
> Companion files: `SRE_Production_Projects_Implementation_Guide.md` (SLOs, canary, DR, multi-cloud reliability) and `Platform_Engineering_Production_Projects_Implementation_Guide.md` (IDP, multi-tenant K8s, landing zone, multi-cloud platform). These five are the **DevOps engineer's hands-on delivery projects**: CI/CD, migration/containerisation, IaC, DevSecOps, and multi-cloud delivery.

---

## DevOps fundamentals (say these in the first 2 minutes)

| Concept | Crisp explanation |
|---|---|
| **DevOps** | Culture + practices + automation so one team builds, ships and runs software with fast feedback. Not a job title or a toolchain. |
| **CALMS** | Culture, Automation, Lean, Measurement, Sharing. |
| **DORA metrics** | Deployment frequency, Lead time for changes, Change failure rate, Time to restore service (MTTR); (newer: also reliability). Elite teams deploy on demand, lead time < 1 day, CFR < 15 %, MTTR < 1 h. |
| **CI vs CD vs CD** | Continuous *Integration* (merge + build + test often), Continuous *Delivery* (always releasable, manual approval to prod), Continuous *Deployment* (auto to prod after gates). |
| **Build once, deploy many** | One immutable artifact (image digest) promoted through environments; config differs, binary does not. |
| **Shift-left** | Move testing, security, policy checks earlier (pre-commit, PR) where fixes are cheap. |
| **Everything as code** | Pipelines, infra, config, policy, dashboards, docs in Git; reviewed, versioned, reproducible. |
| **Trunk-based development** | Short-lived branches (< 1–2 days), merge to main frequently, feature flags for incomplete work – enables CI/CD. GitFlow is heavier and slows integration. |
| **Product-company lens** | Business outcome first (faster releases of revenue features, fewer customer-facing failures), developer experience, cost, compliance evidence for enterprise customers. |

---

## Projects at a glance

| # | Project | Business problem | Core tech | Headline outcome |
|---|---|---|---|---|
| 1 | **CI/CD Modernization (Jenkins at scale, pipeline-as-code, build acceleration)** | 140 hand-built Jenkins jobs, 45-min builds, flaky tests, broken `main`, deploys by SSH scripts | Jenkins (K8s agents, JCasC, shared library), GitHub, Nexus/Artifactory, SonarQube, Docker/Kaniko, ECR, ArgoCD/Helm | Build time 45 → 9 min; lead time 5 d → 6 h; deploys 4/week → 30+/day; flaky reruns 15 % → 2 % |
| 2 | **Legacy VM → Docker → Kubernetes Migration (zero-downtime cutover)** | Java monolith on EC2/VMs deployed by Ansible; slow, brittle, can't scale for sale peaks; 12 hours to rebuild a node | Docker, EKS, Helm, ALB weighted target groups, Redis, S3/EFS, RDS Proxy, Dynatrace, Prometheus/Grafana, k6 | Zero-downtime phased cutover; scale-out in minutes; infra cost −25 %; deploy time 2 h → 10 min |
| 3 | **Infrastructure-as-Code Transformation (ClickOps → Terraform + Packer + Ansible, ephemeral envs)** | Infra built by hand over years, environments differ, can't recreate prod, manual patching | Terraform, Packer, Ansible, S3 state, Atlantis/Jenkins, Checkov, Infracost, AWS (+ Azure/GCP modules) | 95 % infra as code; full env rebuild < 2 h; golden AMI patch cycle monthly automated; PR preview envs |
| 4 | **DevSecOps – Secure Supply Chain, Secrets Management & Compliance Automation** | Security review at the end (2–3 weeks), secrets in repos, long-lived keys, critical CVEs in prod, painful SOC2 audits | SonarQube/Semgrep, Trivy/Grype, Gitleaks, Checkov, Syft, Cosign, Kyverno, HashiCorp Vault / cloud secret managers, DefectDojo, OWASP ZAP | Security gates < 3 min; 0 secrets in repos; no static cloud keys; critical CVE SLA 7 d met; audit evidence automated |
| 5 | **Multi-Cloud Delivery Factory – one pipeline, one artifact, deployed to AWS, Azure and GCP** | Enterprise customers want dedicated deployments in *their* cloud; each took ~6 weeks, hand-built, upgrades manual, versions drifting; acquired team used Azure DevOps | Jenkins + GitHub Actions/Azure DevOps, Terraform contract modules, OIDC federation to 3 clouds, ArgoCD (pull), Helm OCI, ECR/ACR/GAR replication, cosign, fleet manifests, ring-based upgrades | New customer environment 6 weeks → < 1 day; fleet of 25+ envs upgraded in rings; version skew ≤ N-1; one artifact digest everywhere |

How they connect (one story): **Project 1** builds the delivery machine → **Project 2** moves legacy workloads onto it → **Project 3** makes the infrastructure under it reproducible → **Project 4** makes everything that flows through it secure and auditable by default → **Project 5** extends the same machine so one product version can be delivered to any customer's AWS, Azure or GCP environment.

---

# PROJECT 1 – CI/CD Modernization (Jenkins at Scale, Pipeline-as-Code, Build Acceleration)

## 1.1 Problem statement
- ~140 Jenkins **freestyle jobs configured in the UI** (nobody knew what half did), 2 static controllers, ~20 long-lived agent VMs.
- Build time averaged **45 min** (no caching, serial tests); **15 % of builds needed a re-run** due to flaky tests; `main` was red ~30 % of the day.
- Deploys: `ssh` + shell scripts; rollback = re-run old job; no audit, no consistency between teams.
- Secrets stored in job configs; credentials shared; plugin upgrades broke things; the controller was a single point of failure.
- Lead time for change ≈ 5 days; releases were large and scary → higher change failure rate (~22 %).

## 1.2 Goals & success metrics
| Goal | Target |
|---|---|
| Pipeline-as-code | 100 % pipelines in Git (Jenkinsfile + shared library), zero UI-configured jobs |
| Build speed | p50 < 10 min, p95 < 20 min |
| Reliability of CI | `main` green ≥ 95 %; flaky rerun rate < 2 %; CI platform availability ≥ 99.5 % |
| DORA | Lead time < 1 day; deploy frequency multiple/day; change failure rate < 10 % |
| Quality | Quality gate on new code (coverage ≥ 80 %, no new blocker issues) enforced |
| Developer experience | Feedback on PR < 10 min; self-service new pipeline in < 15 min |

## 1.3 Architecture
```
Developer ─► GitHub (PR, branch protection, CODEOWNERS, required checks)
                │ webhook (GitHub App)
                ▼
        Jenkins controller(s)  [K8s StatefulSet + PVC, JCasC, pinned plugins, backups to S3]
         • org folders / multibranch pipelines • Jenkinsfile → standardPipeline() from shared library
                │ spawn ephemeral pod agents (Kubernetes plugin) on dedicated build node pool (Spot, autoscaled)
                ▼
 Agent pod containers: jnlp | maven/node/python | kaniko (or buildkit) | trivy | helm/kubectl | sonar-scanner
                │
   ┌────────────┼───────────────────────────────┬────────────────────────────┐
   ▼            ▼                               ▼                            ▼
 Nexus/Artifactory   SonarQube (quality gate)   ECR (images, immutable tags)  Test infra: Testcontainers, ephemeral DBs
 (Maven/npm/PyPI proxy + hosted)                                               
                │
                ▼
   Promotion: Git commit/PR to GitOps repo (image digest) ─► ArgoCD ─► dev → qa → stage → prod (approvals)
Metrics: Jenkins Prometheus plugin → Prometheus → Grafana (CI health + DORA) ; Dynatrace deployment events from pipeline
```

## 1.4 Implementation – phases

### Phase 0 – Baseline & value stream map
- Measured: build duration distribution, queue time, flaky rate, failure causes (compile / test / infra), deploy frequency, lead time, CFR, MTTR.
- Found: 38 % of build time = dependency download, 30 % = serial tests, 15 % = Docker build without cache, queue time 8 min at peak (static agents).
- Prioritised **fast feedback** and **reliability of CI** before fancy features.

### Phase 1 – Jenkins as code & scalable runtime
- **Controller**: K8s StatefulSet (or hardened VM) with persistent volume; `JENKINS_HOME` snapshotted + backed up; **0 executors on controller**; configuration via **JCasC** (`jenkins.yaml`) and `plugins.txt` pinned versions (built into a custom image, promoted dev → prod).
- **Ephemeral agents**: Kubernetes plugin pod templates; no state between builds; dedicated build node pool (Karpenter/Cluster Autoscaler, Spot with fallback), resource requests per container, `podRetention: never`.
- **Scaling strategy**: Jenkins OSS has no active-active HA → **split controllers per business unit** (blast radius, performance), fast restore (JCasC + backups), keep controller light, move work to agents. Alternatives noted: CloudBees HA, or GitHub Actions/GitLab CI for new repos.
- Security: SSO (OIDC/SAML), RBAC (matrix/role strategy), no builds on controller, agent-to-controller access control, credentials via Vault/Secrets Manager (see Project 4), script approval minimised.

```yaml
# jenkins.yaml (JCasC excerpt)
jenkins:
  systemMessage: "Managed by JCasC – do not configure via UI"
  numExecutors: 0
  securityRealm:
    oic: { clientId: "${OIDC_CLIENT_ID}", clientSecret: "${OIDC_SECRET}", wellKnownOpenIDConfigurationUrl: "https://login.example.com/.well-known/openid-configuration" }
  authorizationStrategy:
    roleBased: { roles: { global: [ { name: admin, permissions: [Overall/Administer], entries: [{ group: platform-admins }] } ] } }
  clouds:
  - kubernetes:
      name: k8s
      namespace: jenkins-agents
      jenkinsUrl: http://jenkins.jenkins.svc:8080
      podRetention: never
      containerCapStr: "200"
unclassified:
  globalLibraries:
    libraries:
    - name: platform
      defaultVersion: v3
      retriever: { modernSCM: { scm: { github: { repoOwner: acme, repository: jenkins-shared-lib } } } }
```

### Phase 2 – Standard pipeline via shared library
Teams write ~5 lines; platform owns the logic (consistency, security, fast fixes).
```groovy
// Jenkinsfile (service repo)
@Library('platform@v3') _
standardPipeline(service: 'orders-api', language: 'java', tier: 1, deployTo: ['dev','qa'])
```
```groovy
// vars/standardPipeline.groovy (simplified)
def call(Map c) {
  pipeline {
    agent { kubernetes { yamlFile 'ci/pod.yaml' } }            // pod template from library resource
    options { timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds(abortPrevious: true); buildDiscarder(logRotator(numToKeepStr: '30')) }
    stages {
      stage('Build & Unit Test') {
        steps { container('maven') { sh 'mvn -B -T1C verify -Dmaven.repo.local=/cache/.m2' } }   // /cache = PVC/S3-backed cache
        post { always { junit 'target/surefire-reports/*.xml' } }
      }
      stage('Quality (parallel)') {
        parallel {
          stage('Sonar')  { steps { container('maven') { withSonarQubeEnv('sonar') { sh 'mvn -B sonar:sonar' } } } }
          stage('SCA/Secrets') { steps { sh 'trivy fs --exit-code 1 --severity CRITICAL --ignore-unfixed . && gitleaks detect --no-banner' } }
        }
      }
      stage('Quality Gate') { steps { timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } } }
      stage('Image') {
        when { anyOf { branch 'main'; buildingTag() } }
        steps { container('kaniko') { sh "/kaniko/executor --context=$WORKSPACE --destination=$ECR/${c.service}:$GIT_COMMIT --cache=true --cache-repo=$ECR/cache" } }
      }
      stage('Deploy Dev (GitOps)') {
        when { branch 'main' }
        steps { sh "./ci/gitops-bump.sh ${c.service} $GIT_COMMIT dev" }   // commit digest to GitOps repo; ArgoCD syncs
      }
    }
    post { failure { slackSend channel: '#ci-failures', message: "❌ ${env.JOB_NAME} #${env.BUILD_NUMBER} ${env.BUILD_URL}" } }
  }
}
```
Library is **versioned** (`@v3`), tested (JenkinsPipelineUnit), documented, and has a changelog + deprecation policy.

### Phase 3 – Build acceleration
| Technique | How |
|---|---|
| **Dependency proxy/cache** | Nexus/Artifactory proxying Maven Central/npm/PyPI/Docker Hub → faster, no rate limits, resilience if upstream is down; agents point to it via `settings.xml`/`.npmrc`. |
| **Build cache** | Maven/Gradle cache on PVC or remote cache; npm cache; Docker layer cache via `--cache-repo` (Kaniko) or BuildKit registry cache; order Dockerfile layers (deps first). |
| **Parallelism** | `parallel` stages; test sharding (split tests across N agents by historical timing); `-T1C` for Maven modules. |
| **Incremental builds (monorepo)** | `when { changeset 'services/orders/**' }`; build graph (Bazel/Gradle/Nx/Pants if scale demands); only build/test affected modules. |
| **Right-sized agents** | Requests/limits tuned from metrics; fast node scale-up with pre-warmed buffer; Spot for build pool. |
| **Fail fast** | Compile and unit tests first, lint/quick scans in parallel, slow integration/e2e only after. |

### Phase 4 – Test strategy & flaky test management
- Test pyramid: many unit, fewer integration (**Testcontainers** for real DB/Kafka), few e2e/contract tests (Pact), smoke tests post-deploy.
- **Flaky tests**: detect (same commit, different result), auto-**quarantine** (tag `@Flaky`, runs non-blocking, ticket auto-created with owner), track flaky rate dashboard, root-cause (time, ordering, shared state, async waits, external calls). Limited retry (1) *with recording*, never silent retries.
- Quality gates on **new code** (Sonar "Clean as You Code"), coverage trend, no new blocker/critical issues.

### Phase 5 – Artifact management & promotion
- **Immutable artifacts**: image tags = commit SHA; deploy by **digest**; Nexus/ECR immutable tags; retention policy (keep last N + released).
- **Promotion not rebuild**: dev → qa → stage → prod = same digest; GitOps PR per environment; prod requires approval + automated checks (SLO, change window, security gate).
- Semantic versioning via tags/conventional commits for libraries; release notes generated.
- SBOM + signing added in Project 4.

### Phase 6 – Branching & PR workflow
- **Trunk-based**: short-lived branches, PR required checks (build, tests, quality gate, security scan), CODEOWNERS, 1–2 approvals, squash merge, feature flags for unfinished work.
- Multibranch/org-folder pipelines auto-create pipelines per repo/branch/PR; **PRs from forks use trusted Jenkinsfile only** (security).
- Preview/ephemeral environments for PRs (see Project 3) for tier-1 repos.

### Phase 7 – Observability of the delivery pipeline itself (DORA)
- Jenkins Prometheus plugin + custom exporter: queue time, build duration, success rate, agent provisioning time; Grafana dashboards per team; alerts on queue > N min, controller heap, agent provisioning failures.
- **DORA dashboards**: deployment events (pipeline/ArgoCD) → Prometheus/DB; lead time = commit time → prod deploy; CFR = deployments causing incident/rollback ÷ deployments (link with incident tool); MTTR from incident tool. Dynatrace receives **deployment events** for correlation with problems.
- CI platform has its own SLOs (queue time p95 < 2 min, availability 99.5 %).

### Phase 8 – Migration & adoption
- Inventory jobs, auto-convert common freestyle patterns to Jenkinsfile templates, pilot 5 teams, run old/new in parallel, publish migration guide, office hours, freeze new freestyle jobs, delete old after 30 days of inactivity (usage metrics).

## 1.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Controller OOM / UI slow / queue stuck** | Too many jobs & builds history, heavy plugins, builds on controller, large `build.xml` logs | Heap dump/`jenkins_*` metrics, thread dump | Controller executors 0, build discarders, plugin audit/removal, heap tuning (G1, `-Xmx` sized), split controllers per BU, log to external store (Loki/S3 via plugin) |
| 2 | **Agent pods stuck Pending / long queue time at peak** | Cluster out of capacity, node scale-up slow; resource requests too high | `kubectl describe pod`, Karpenter logs | Dedicated build NodePool with buffer (overprovisioning pods), right-size requests, Spot with on-demand fallback, queue-time alert |
| 3 | **Dependency downloads slow & intermittent failures (Maven Central/Docker Hub rate limits)** | Direct internet pulls from shared NAT IPs | Build logs `429`, timing breakdown | Nexus/Artifactory proxy for all repos + Docker Hub, pull-through cache in ECR, mirrors in `settings.xml`, fail builds if bypassing proxy (egress policy) |
| 4 | **Docker builds slow, Kaniko OOM** | No layer cache, large contexts, memory too low | Build timing, OOMKilled | `--cache=true --cache-repo`, `.dockerignore`, multi-stage, deps layer first, higher memory request, `--snapshot-mode=redo` |
| 5 | **Flaky tests (15 % reruns)** | Shared state, time dependence, async waits, external calls | Compared pass/fail on same commit; test analytics | Quarantine process, deterministic time/clock injection, Testcontainers (no shared DB), contract stubs, fix top-10 flaky tests (80 % of flakes), dashboard + ownership |
| 6 | **Shared library change broke every pipeline** | Library used from `main`, no tests | Mass failures after merge | Versioned library (`@v3`), semver, JenkinsPipelineUnit tests, canary branch for pilot teams, changelog, deprecation window |
| 7 | **Pipeline lost/failed when controller restarted** | Long `sh` steps not durable, `@NonCPS` misuse, huge serialised state | Logs: `java.io.NotSerializableException` / resumption failures | Keep steps short, avoid non-serialisable objects in pipeline variables, `@NonCPS` only for pure helpers, use durable task steps, graceful restart (`quiet-down`) |
| 8 | **Monorepo built everything on any change** | No change detection | Build time per commit | `changeset` conditions, path-filtered multibranch, build graph tooling, cache per module |
| 9 | **Secrets leaked in console logs** | `echo`/`set -x` and env dumps | Log scan (gitleaks on logs) | Credentials binding with masking, `set +x`, secret scanning on logs, short-lived creds via Vault/OIDC, rotate leaked ones |
| 10 | **Untrusted PR from fork could run malicious Jenkinsfile** | Default PR strategy used PR's Jenkinsfile | Security review | "Trusted" revision policy (Jenkinsfile from target branch), no credentials for fork builds, approval for first-time contributors |
| 11 | **Plugin updates broke jobs** | Auto-updates, transitive deps | Post-upgrade failures | `plugins.txt` pinned, staging controller, image-based upgrades with rollback, monthly patch window |
| 12 | **Webhook storms / duplicate builds** | Multiple triggers (poll SCM + webhook) and rebase pushes | Build trigger logs | Webhook only, GitHub App with rate limit awareness, `disableConcurrentBuilds(abortPrevious)`, skip CI tags |
| 13 | **Disk full on agents/controller** | Workspaces/artifacts never cleaned; Docker layers | `df`, `du` | Ephemeral agents, `cleanWs`, artifact retention, log rotation, PVC monitoring alerts |
| 14 | **Developers bypassed pipeline for hotfix** | Pipeline slow | Audit trail | Reduced to 9 min, documented break-glass flow with audit & ticket, post-hoc review |
| 15 | **Quality gate caused backlash (legacy code failing)** | Gate on overall code | Team feedback | Gate on **new code only**, baseline legacy debt, tracked burn-down, exceptions with expiry |

## 1.6 Results
- Build p50 **45 → 9 min**; PR feedback < 10 min; flaky reruns 15 % → 2 %; `main` green 96 %.
- Deploys 4/week → 30+/day across services; lead time 5 days → ~6 h; change failure rate 22 % → ~8 %.
- 100 % pipelines as code; controller rebuilt from code in < 30 min (tested); 0 UI-configured jobs.
- CI cost −35 % (Spot, ephemeral agents, caching).

## 1.7 Cross-questions & model answers (Project 1)

**Q: Declarative vs scripted pipeline?** Declarative: structured, validated syntax (`pipeline {}`), easier to read/lint, good for standardisation. Scripted: full Groovy flexibility, more power but easier to write unmaintainable code. I use declarative in Jenkinsfiles and put complex logic in shared library `vars/` or `src/` classes.

**Q: What is a shared library and how do you version it?** Reusable Groovy code in a Git repo loaded with `@Library('name@version')`. `vars/` holds global steps (like `standardPipeline`), `src/` holds classes, `resources/` holds files (pod templates). Version via tags/branches, test with JenkinsPipelineUnit, roll out with canary users.

**Q: Why ephemeral agents?** Clean, reproducible environment per build, no snowflake agents, scale to zero, better security (no cross-build leakage), cost savings. Trade-offs: cold start (cache/warm pools), need external caches.

**Q: How do you scale Jenkins?** Controller light (0 executors), distributed ephemeral agents, split controllers per team/BU, tune heap/GC, reduce plugins/history, external artifact/log storage, fast backup/restore (JCasC). OSS Jenkins is single-active; for HA use CloudBees or accept fast recovery + multiple controllers.

**Q: What is CPS and `@NonCPS`?** Jenkins Pipeline Groovy runs in a Continuation-Passing-Style interpreter so pipelines can survive restarts; it requires state to be serialisable. `@NonCPS` runs a method without CPS (not resumable, no pipeline steps inside) for operations on non-serialisable objects.

**Q: How do you ensure "build once, deploy many"?** CI builds image with commit SHA tag, pushes to registry, records digest; deployments reference digest; promotion changes only config/environment values in GitOps. Never rebuild for prod.

**Q: How do you handle flaky tests?** Detect, quarantine with owner and SLA, fix root cause (not just retry), deterministic test design, dashboards on flake rate, block adding new flaky tests, limited recorded retries.

**Q: Trunk-based vs GitFlow?** Trunk-based = continuous integration, small batches, lower merge pain, needs feature flags and strong automated testing → better DORA outcomes. GitFlow suits versioned/boxed products with long release cycles; for SaaS it slows lead time. I may use release branches only for long-term-support versions.

**Q: Jenkins vs GitHub Actions vs GitLab CI?** Jenkins: maximum flexibility/plugins, self-hosted control, but more operational burden. GitHub Actions/GitLab CI: integrated with SCM, managed runners, less ops, YAML; limits on complex orchestration and self-hosted runner management. We kept Jenkins for existing estate (cost of migration, custom integrations) and chose Actions for greenfield repos; the shared concepts (pipeline as code, reusable workflows, OIDC auth) are the same.

**Q: How do you measure CI/CD success?** DORA, build duration percentiles, queue time, flake rate, `main` green %, CI availability, cost per build, developer satisfaction.

**Q: How do you secure the CI system?** SSO+RBAC, no controller builds, ephemeral agents, no secrets in repo/log, OIDC/short-lived credentials, trusted Jenkinsfile for PRs, plugin hygiene, audit logs, network egress controls, signed artifacts.

---

# PROJECT 2 – Legacy VM → Docker → Kubernetes Migration (Zero-Downtime Cutover)

## 2.1 Problem statement
- Core **Order Management** application: Java 8 monolith on Tomcat, 12 EC2/VM nodes behind an ALB, deployed by **Ansible + WAR copy**, config in files on disk, scheduled jobs on one node, uploads on local disk/NFS, HTTP sessions with sticky sessions.
- Scaling for sale peaks = manually add VMs (≈ 12 h to build and warm a node), over-provisioned all year (CPU ~15 % average).
- Deployments took ~2 h with a maintenance window, rollback = redeploy old WAR on all nodes; environments inconsistent ("works on QA").
- Business ask: **faster releases, elastic scaling for campaigns, lower cost, no customer-visible downtime** during migration.

## 2.2 Goals & success metrics
| Goal | Target |
|---|---|
| Downtime during migration | Zero (phased traffic shift with instant rollback) |
| Deploy time | 2 h → < 15 min; rollback < 5 min |
| Scale-out time | Add capacity in < 5 min (autoscaling) |
| Cost | −20 % compute vs 12 always-on VMs |
| Environment parity | Same image dev→prod; config externalised |
| Performance | p95 latency within ±10 % of baseline; error rate not worse |

## 2.3 Migration strategy (the "6 Rs")
Rehost (lift & shift to EC2) / **Replatform (containerise with minimal code change – chosen)** / Refactor to microservices / Repurchase / Retire / Retain. We chose **replatform first** (container + Kubernetes), then **strangler-fig** extraction of hot modules (pricing, search) later, to deliver value quickly with low risk.

## 2.4 Architecture
```
BEFORE:  Users → ALB (sticky) → 12 × EC2 Tomcat (WAR via Ansible) → RDS PostgreSQL ; local disk uploads ; one node runs @Scheduled jobs

AFTER (during migration – both live):
 Users → Route53 → ALB listener rule: forward to [TG-legacy-EC2 weight W1, TG-eks-ip weight W2]   ← traffic shifted gradually
           ├─ TG-legacy-EC2 : 12 EC2 (shrinks over time)
           └─ TG-eks       : pods on EKS (target type "ip", AWS Load Balancer Controller TargetGroupBinding)
 EKS: Deployment (Rollout) orders-app (Tomcat/Spring Boot in container), HPA, PDB, startup/readiness probes
      Redis (ElastiCache) for sessions & cache ; S3 for uploads (EFS only if POSIX needed) ; CronJobs / ShedLock for schedulers
      RDS PostgreSQL (shared initially) via RDS Proxy / PgBouncer ; Secrets via External Secrets ; config via ConfigMap
 Observability: Dynatrace OneAgent (Operator) + Prometheus JMX exporter + Grafana ; logs stdout → Fluent Bit → Loki/CloudWatch
 CI/CD: Project 1 pipeline → image → ECR → GitOps/Helm → EKS
```

## 2.5 Implementation – phases

### Phase 0 – Discovery & readiness assessment
- Dependency discovery via **Dynatrace Smartscape / service flow** + config review: DB, Redis?, SMTP, payment gateway (IP allow-list!), NFS, cron jobs, JVM flags, OS packages, truststores, ulimits, timezones, outbound IPs.
- Checklist against **12-factor**: config in env, stateless processes, logs to stdout, disposability, dev/prod parity, port binding, backing services as attached resources, admin tasks as one-off jobs.
- Baseline metrics (latency, errors, CPU/mem, DB connections, throughput per node) = **acceptance criteria**.
- Risk register + rollback plan + cutover communications with business.

### Phase 1 – Make the app container-friendly (code/config changes)
| Concern (VM world) | Container-friendly change |
|---|---|
| Config files on disk | Env vars / ConfigMap / Secrets (External Secrets); Spring profiles; no environment-specific builds |
| Sticky sessions (in-memory sessions) | **Spring Session + Redis** (stateless pods) |
| Files saved to local disk | S3 (pre-signed URLs) or EFS when POSIX needed |
| `@Scheduled` jobs on every node | Leader election (**ShedLock**) or Kubernetes **CronJob**; one-off jobs as K8s Jobs |
| Log files (`catalina.out`) | Log to stdout/stderr (JSON) → Fluent Bit |
| Hard-coded hosts/IPs | Service DNS / config; no IP dependencies |
| Local time zone | Run UTC, explicit TZ in app |
| Shutdown (kill -9 style) | Handle SIGTERM: graceful shutdown (`server.shutdown=graceful`), `preStop` sleep, `terminationGracePeriodSeconds` |
| JVM sizing for VM RAM | Container-aware: `-XX:MaxRAMPercentage=70` (Java 11+/8u191+), explicit metaspace, thread settings |

### Phase 2 – Dockerize (production-grade image)
```dockerfile
# syntax=docker/dockerfile:1.7
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -q dependency:go-offline     # deps layer cached
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -q package -DskipTests

FROM eclipse-temurin:17-jre-jammy
RUN groupadd -r app && useradd -r -g app -u 10001 app
WORKDIR /app
COPY --from=build /src/target/orders.jar app.jar
USER 10001
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError -Dfile.encoding=UTF-8"
EXPOSE 8080
HEALTHCHECK NONE
ENTRYPOINT ["java","-jar","/app/app.jar"]
```
Best practices applied: multi-stage, pinned base versions (digest in prod), non-root, small runtime image, `.dockerignore`, no secrets in image, layer ordering, vulnerability scan in CI, `ExitOnOutOfMemoryError` so Kubernetes restarts cleanly.

### Phase 3 – Kubernetes packaging (Helm)
- Helm chart: Deployment/Rollout, Service, HPA, PDB, ConfigMap, ExternalSecret, ServiceMonitor, NetworkPolicy, ServiceAccount (IRSA).
- Probes: **startupProbe** (slow JVM start), **readinessProbe** (traffic only when warmed/connected), **livenessProbe** (process health; *do not* check DB).
```yaml
resources: { requests: { cpu: "1", memory: 2Gi }, limits: { memory: 2Gi } }   # memory limit = request; CPU limit omitted to avoid throttling
startupProbe:   { httpGet: { path: /actuator/health/liveness, port: 8080 }, failureThreshold: 30, periodSeconds: 5 }
readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 }, periodSeconds: 5 }
lifecycle: { preStop: { exec: { command: ["sh","-c","sleep 15"] } } }
terminationGracePeriodSeconds: 45
topologySpreadConstraints: [{ maxSkew: 1, topologyKey: topology.kubernetes.io/zone, whenUnsatisfiable: ScheduleAnyway, labelSelector: { matchLabels: { app: orders } } }]
```

### Phase 4 – Data/state & connectivity
- Keep **RDS shared** at first (no big-bang data migration); add **RDS Proxy/PgBouncer** because many pods × pool size could exceed `max_connections`.
- Egress IPs: external partners had **IP allow-lists** → EKS egress via NAT Gateway EIPs shared with partners in advance.
- Network: security groups for pods, NetworkPolicies, private subnets, VPC endpoints; DNS (`ndots`) tuned.

### Phase 5 – CI/CD & environments
- Reuse Project 1 pipeline: build → test → image → scan → push → GitOps PR; environments dev/qa/stage/prod identical charts with values differences.
- Automated smoke + regression tests; **k6/JMeter load tests** reproducing production traffic profile on staging EKS vs legacy baseline.

### Phase 6 – Observability parity (before any traffic)
- Dynatrace OneAgent on pods; JMX/Micrometer metrics to Prometheus; Grafana dashboards identical for legacy and EKS (same panels, `platform` label) so comparison is apples-to-apples; alert rules cloned (latency, errors, saturation); log pipeline verified.

### Phase 7 – Phased cutover (zero downtime)
1. **Shadow/mirror**: replay a copy of read-only production traffic to EKS (traffic mirroring/ tools like GoReplay) – compare responses/latency without customer impact.
2. **Canary by weight** on ALB listener (weighted target groups): 1 % → 5 % → 25 % → 50 % → 100%, each step with bake time and **automated checks** (error ratio, p95 latency vs legacy, DB connections, business KPIs like order success rate).
3. **Internal users first** (header/cookie-based routing rule) then customers by weight.
4. **Rollback**: set weight back to legacy target group (seconds). Legacy stays warm until stable for ≥ 2 weeks including a peak/sale event.
5. Decommission VMs gradually; archive Ansible roles; update runbooks.
```hcl
resource "aws_lb_listener_rule" "orders" {
  listener_arn = aws_lb_listener.https.arn
  action {
    type = "forward"
    forward {
      target_group { arn = aws_lb_target_group.legacy_ec2.arn  weight = var.legacy_weight }   # e.g. 95
      target_group { arn = aws_lb_target_group.eks_ip.arn      weight = var.eks_weight }       # e.g. 5
    }
  }
  condition { path_pattern { values = ["/*"] } }
}
```

### Phase 8 – Optimise & decouple (post-migration)
- HPA on CPU + KEDA on RPS/queue; right-size from real usage (VPA recommend), Karpenter/CA nodes, Spot for non-critical workloads.
- Strangler-fig: extract the pricing/search module behind an API gateway route to a new service; separate DB schemas; later per-service DB.
- Decommission legacy; cost report; lessons learned.

## 2.6 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Pods OOMKilled (exit 137) under load** | JVM heap sized near container limit; off-heap (metaspace, threads, direct buffers) ignored | `kubectl describe pod`, `container_memory_working_set_bytes` vs limit, JVM NMT | `MaxRAMPercentage=70`, limit > heap + metaspace + threads, cap thread pools, `-XX:MaxMetaspaceSize`, heap dumps on OOM to volume, load test to size |
| 2 | **Slow startup → readiness flapping; restarts in a loop** | JVM warm-up + cache load > liveness timeout; CPU limits throttling startup | Pod events, startup time, CPU throttling metric | `startupProbe` generous, no CPU limit (or higher), pre-warm caches, readiness only after warm-up, CDS/AppCDS or smaller startup work |
| 3 | **Users randomly logged out / cart lost** | In-memory sessions + sticky cookie lost when pods change | Session errors in logs; user reports | Spring Session + Redis (stateless pods), shared session serialisation compatibility, Redis HA, session TTL parity |
| 4 | **Uploaded files disappearing after restart** | Written to container filesystem | Missing files after rollout | S3 (pre-signed), or EFS PVC for POSIX needs; code scan for `File` writes; `readOnlyRootFilesystem` to catch violations |
| 5 | **Scheduled jobs ran N times (duplicate emails/orders)** | `@Scheduled` on every replica | Duplicate job logs | **ShedLock** (DB lock) / Quartz clustered / K8s CronJob (`concurrencyPolicy: Forbid`) for batch jobs |
| 6 | **Intermittent 502/504 via ALB** | Idle timeout mismatch (ALB 60 s vs Tomcat keep-alive 20 s), long requests, connections reset during pod termination | ALB access logs (`target_status_code`, `elb_status_code`), `502` with no target response | Tomcat keep-alive timeout > ALB idle timeout, `preStop` sleep + deregistration delay, readiness gating, graceful shutdown, long-poll endpoints adjusted |
| 7 | **DB "too many connections"** after scaling pods | pods × pool size > `max_connections` | `pg_stat_activity` counts, RDS `DatabaseConnections` | Smaller per-pod pool, **RDS Proxy/PgBouncer**, HPA max cap, connection budget formula (`pods × pool ≤ 80 % max_connections`) |
| 8 | **Partner API rejected calls from EKS** | New egress IPs not allow-listed | 403 from partner | Fixed EIPs on NAT Gateways, communicate IPs early, test in staging egress, add to cutover checklist |
| 9 | **Latency higher than legacy** | CPU throttling from limits; cross-AZ chatter; smaller JIT warm-up with short-lived pods | Grafana compare dashboards, throttling metrics | Remove/raise CPU limits, topology-aware routing/zone spread, min replicas to avoid cold pods, JIT warm-up in readiness, tune GC |
| 10 | **Logs missing / unsearchable** | App wrote to files; multiline stack traces broken | Missing logs in Loki | JSON logging to stdout, Fluent Bit multiline parsers, trace ID in logs, retention policy |
| 11 | **Different behaviour between VM and container** (timezone, locale, truststore, fonts/native libs) | Implicit OS config on VMs | Diff tests on same input | Explicit TZ/locale, copy truststores into image build, use glibc-based base (avoid musl/alpine for native libs), integration tests on image |
| 12 | **Image pull slow on new nodes (1.2 GB image)** | Fat image, unoptimised layers | Pod events: pulling image duration | Slimmer base (JRE/distroless), layered jars, pre-pull via DaemonSet/AMI baking, ECR pull-through cache, image size budget in CI |
| 13 | **Rolling update caused errors / dropped requests** | No readiness/preStop, `maxUnavailable` too high | Error spike during deploy | `maxUnavailable: 0`, `maxSurge: 25 %`, readiness, preStop, PDB, connection draining |
| 14 | **Config drift / secrets mismatch between VM and EKS during parallel run** | Two sources of truth | Behaviour differences by target group | Single config source (GitOps values + Secrets Manager) for both during transition, config diff script, freeze config changes during cutover |
| 15 | **Hidden dependency on local NFS path and cron scripts** | Undocumented ops scripts | Failed jobs after cutover | Inventory of crontabs/scripts, converted to CronJobs, EFS where required, runbook; dependencies map from Dynatrace |
| 16 | **Cutover rollback needed at 25 % traffic** (latency spike in checkout) | DB connection saturation from new pool config | Dashboards compared vs legacy; auto-check failed | Rollback by ALB weight in seconds, fixed pool size/RDS Proxy, re-ran load test, resumed at 5 % |

## 2.7 Results
- Zero-downtime cutover over 5 weeks; 1 rollback exercised successfully (proves the plan).
- Deploy time 2 h → ~10 min; rollback < 5 min; capacity scale-out from hours to ~3 min.
- Compute cost −25 % (autoscaling + right-sizing); average CPU utilisation 15 % → ~50 %.
- Sale-peak handled with HPA 12 → 40 pods without manual action; MTTR improved due to uniform observability.

## 2.8 Cross-questions & model answers (Project 2)

**Q: Why replatform rather than refactor to microservices straight away?** Business wanted speed and low risk; microservices rewrite is long, risky. Replatform delivers 80 % of operational benefit (deploys, scaling, parity). Then strangler-fig extracts high-value modules incrementally based on data (hot spots, team boundaries).

**Q: How did you ensure zero downtime?** Parallel run with weighted ALB target groups, shadow traffic first, small canary steps with automated comparison to legacy baseline, instant rollback by weight, legacy kept warm, DB unchanged (no schema/data cutover in same step), tested rollback beforehand.

**Q: Explain containers vs VMs.** Containers share the host kernel and isolate with namespaces/cgroups – lightweight, fast start, high density, immutable images; VMs virtualise hardware with their own OS – stronger isolation, heavier. Containers are processes with isolation, not mini-VMs; security hardening matters (non-root, seccomp, read-only FS).

**Q: How do you handle a stateful legacy app in Kubernetes?** First *remove* state from pods (sessions → Redis, files → S3, jobs → CronJobs/locks). Keep databases managed outside K8s. If state must stay, StatefulSet + PV (zonal!), backups, but prefer externalising.

**Q: Liveness vs readiness vs startup probes?** Startup: gives slow apps time before other probes start. Readiness: controls whether the pod receives traffic (fail → removed from endpoints). Liveness: restarts a hung process. Liveness must not depend on external dependencies, or an outage causes restart storms.

**Q: JVM in containers – what to watch?** Container-aware memory (`MaxRAMPercentage`), memory limit > heap + off-heap, GC choice for small CPUs, CPU throttling (CFS) affecting GC/JIT, thread pool sizing vs cores (`availableProcessors` from cgroup), startup/warm-up, heap dumps on OOM.

**Q: Requests vs limits for this app?** Memory: request = limit (predictable, avoids OOM surprises). CPU: request sized to steady usage; no CPU limit (or generous) for latency-sensitive Java to avoid throttling; HPA based on requests. QoS Guaranteed only if requests=limits for both – trade-off accepted.

**Q: How did you decide on pod/replica sizing?** Load tests to find per-pod throughput at target latency, set requests from p95 usage, N+1 AZ headroom, HPA min = enough to survive AZ loss, max capped by DB connection budget; revisit with VPA recommendations.

**Q: How do you do rollback?** Traffic: set ALB weights to legacy (seconds). Release: `helm rollback`/Argo rollback by revision/digest. Data: backward-compatible schema (expand/contract) so both app versions work during parallel run.

**Q: How did you validate performance parity?** Same dashboards for both platforms, load tests with production-like traffic profile, compare p95/p99, error rate, DB load, business KPIs, bake time at each weight, plus a sale event before decommission.

**Q: What would you do differently?** Start observability parity and egress IP/allow-list inventory earlier, convert cron/ops scripts in discovery, introduce RDS Proxy before scaling out, and run a game day on rollback earlier.

---

# PROJECT 3 – Infrastructure-as-Code Transformation (ClickOps → Terraform + Packer + Ansible, Ephemeral Environments)

## 3.1 Problem statement
- Infrastructure in 3 AWS accounts (and a small Azure subscription for enterprise AD integrations) was **built by hand over ~6 years**; no one could fully recreate prod.
- Environments drifted ("works in staging, fails in prod"); DR was impossible to rehearse; audit asked for evidence of change control.
- VMs patched manually; AMIs unknown provenance; SSH keys shared; some security groups open to 0.0.0.0/0.
- Dev/QA environments long-lived and shared → contention and cost (idle ~70 % of the time).

## 3.2 Goals & success metrics
| Goal | Target |
|---|---|
| Coverage | ≥ 95 % of infra under Terraform within 9 months (stateful first by risk) |
| Reproducibility | Rebuild a full environment from scratch in < 2 h (tested) |
| Change control | 100 % changes via PR → plan → review → apply; no console writes in prod |
| Drift | Detected < 24 h; fewer than 5 unmanaged resources |
| Image hygiene | Golden AMIs/images built monthly via pipeline with CIS hardening and scans |
| Cost | Non-prod cost −40 % through ephemeral and scheduled environments |

## 3.3 Architecture
```
Git repos:
  tf-modules (versioned: vpc, eks, rds, alb, iam-role, s3, ...)           ← reusable, tested, semver tags
  tf-live/<account>/<env>/<layer>/                                        ← thin root modules (tfvars + module calls)
       layers: 00-foundation (org/IAM baseline) → 10-network → 20-data → 30-compute → 40-app-deps
  packer-images (Packer templates + Ansible roles)                         ← golden AMI pipeline
  ansible (roles, inventories dynamic by tags, playbooks via SSM)

Pipeline (PR):  fmt → validate → tflint → checkov/tfsec → plan (saved) → Infracost comment → review/approval → apply (merge)
                Atlantis or Jenkins; assumes role via OIDC (no static keys); plan uses read-only role, apply uses scoped write role
State: S3 (versioned, encrypted, restricted) with locking (DynamoDB or S3 native lockfile) – one state per layer per env per account
Drift: nightly `terraform plan -detailed-exitcode` (exit 2 = changes) → Slack/ticket
Images: Packer + Ansible → AMI (CIS hardening, agents: SSM, Dynatrace, Fluent Bit) → Inspector scan → tag `approved` → ASG/Launch Template picks latest approved
Ephemeral envs: PR label "preview" → namespace on shared EKS + Terraform/Helm for dependencies (DB schema, queues) with TTL tag → auto-destroy on PR close/TTL
```

## 3.4 Implementation – phases

### Phase 0 – Inventory & strategy
- Inventory with AWS Resource Explorer / Config / `aws resourcegroupstaggingapi`, cost explorer, CloudTrail (who created what), tags.
- **Strategy by risk (don't boil the ocean):**
  - **Stateless/compute/edge** (ALB, ASG, SG, IAM roles): rebuild-as-code or import – lower risk.
  - **Stateful** (RDS, S3 with data, EBS, KMS keys, Route53 zones): **import** (never recreate), `prevent_destroy`, snapshots/backups first.
  - **Network (VPC)**: import carefully; one wrong replacement is an outage.
  - **Decommission** unknowns after owner confirmation (tag → quarantine → delete).
- Define standards: naming, tags (`team`, `env`, `owner`, `cost-center`), module interfaces, repo layout, versions (`required_version`, pinned providers, `.terraform.lock.hcl`).

### Phase 1 – Foundations: state, access, pipeline
- Remote state bucket (separate security account), versioning, KMS encryption, bucket policy; locking enabled; state per layer to cap blast radius and plan time.
- CI role via **OIDC** (Jenkins/GitHub), separate **plan (read-only)** and **apply** roles, permission boundaries.
- Pipeline with policy checks (Checkov/OPA), `terraform fmt/validate`, `tflint`, plan output posted to PR, **saved plan** applied exactly (`plan -out` → `apply tfplan`).
- Pin tool versions (`.terraform-version`/`tfenv`, container image for CI) so every engineer and the pipeline run identical Terraform.

### Phase 2 – Import existing infrastructure (safely)
Using Terraform ≥ 1.5 `import` blocks + config generation:
```hcl
import {
  to = aws_db_instance.orders
  id = "orders-prod"
}
```
```bash
terraform plan -generate-config-out=generated.tf     # drafts HCL from the real resource
# refactor generated.tf into module inputs, remove computed/default noise, add lifecycle protections
terraform plan                                       # goal: "No changes" (zero diff) before merging
```
- Wrap into module; add `lifecycle { prevent_destroy = true }` on stateful resources; `ignore_changes` only for justified fields (e.g., autoscaled `desired_capacity`).
- Validate by **zero-diff plan**, then by recreating the same stack in a sandbox account from code to prove reproducibility.
- Use `moved {}` blocks when refactoring addresses; `terraform state mv` only with backup.

### Phase 3 – Module library & environment parity
- Modules: opinionated and secure by default (encryption, private subnets, logging, tags via `default_tags`), small interfaces (t-shirt sizes), versioned and tested (`terraform test`/Terratest in sandbox).
- Same modules for dev/qa/stage/prod; **only tfvars differ** (size, counts, feature toggles) → environment parity.
- Dependencies between layers via remote state outputs or (preferably) SSM Parameter Store/data sources to avoid tight coupling.
- Multi-cloud: Azure/GCP modules follow the same contract (inputs/outputs) – see platform guide.

### Phase 4 – Golden images with Packer + Ansible
```hcl
source "amazon-ebs" "base" {
  region        = "us-east-1"
  instance_type = "t3.medium"
  source_ami_filter { filters = { name = "al2023-ami-*-x86_64" } most_recent = true owners = ["amazon"] }
  ssh_username  = "ec2-user"
  ami_name      = "acme-base-{{timestamp}}"
  tags          = { Approved = "false", Pipeline = "packer", BaseOS = "al2023" }
}
build {
  sources = ["source.amazon-ebs.base"]
  provisioner "ansible" { playbook_file = "ansible/hardening.yml" }       # CIS, agents, sysctl, auditd
  provisioner "shell"   { inline = ["sudo rm -rf /tmp/* /var/log/*"] }
}
```
```yaml
# ansible/hardening.yml (excerpt)
- hosts: all
  become: true
  roles: [cis_al2023, ssm_agent, dynatrace_oneagent, fluent_bit, chrony]
  tasks:
    - name: Ensure auditd running
      ansible.builtin.service: { name: auditd, state: started, enabled: true }
```
- Pipeline: build → Inspector/Trivy scan → smoke test (Goss/InSpec) → tag `Approved=true` → publish to other regions/accounts; launch templates reference latest approved via SSM parameter; **instance refresh** rolls ASGs with health checks.
- **Immutable approach** (replace instances) over in-place patching; Ansible used at *image build time* and for residual config management, via **SSM** (no SSH keys, no open port 22).

### Phase 5 – Ansible where it still fits
- Dynamic inventory (`aws_ec2` plugin) by tags, executed via SSM/`community.aws.aws_ssm` connection; idempotent roles, `--check --diff` in CI, Molecule tests for roles, Ansible Vault/external secrets for secrets, `ansible-lint`.
- Division of labour: **Terraform = provision/lifecycle of infrastructure, Packer = build images, Ansible = configure OS/software (mostly at image time), Helm/ArgoCD = Kubernetes workloads.**

### Phase 6 – Ephemeral & scheduled environments
- **PR preview environments**: label triggers pipeline → namespace + Helm release + short-lived dependencies (e.g., schema in shared DB instance, LocalStack/ephemeral queues); URL posted on PR; auto-destroy on merge/close or TTL (tag `ttl`).
- Long-lived non-prod environments **scheduled** off nights/weekends (ASG schedules, `kubectl scale`, RDS stop/start where supported, Karpenter consolidation).
- Cost guard: Infracost in PR (cost diff), budgets and tags by team, nightly cleanup job for orphaned resources.

### Phase 7 – Drift detection, governance & rollout
- Nightly plan job per state; alert on drift; policy: console writes in prod blocked by SCP (except break-glass); AWS Config rules for non-IaC changes.
- **Rollout by waves**: sandbox → dev → qa → stage → prod; freeze manual changes in the area being imported; training and pairing for teams; retrospective after each wave.
- Disaster-recovery test: rebuild stage from scratch (measure time), then prod-like in DR region.

## 3.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Plan after import wanted to destroy/recreate prod resources** | Mismatch in immutable arguments (e.g., name prefix, subnet group, KMS key) between generated config and real resource | `plan` output "forces replacement" | Iterate config until zero-diff, `ignore_changes` for justified fields, never apply a plan with unexpected replacement, peer review gate that fails on replace for protected types |
| 2 | **Huge state / plans taking 25+ min** | One monolithic state for entire account | Timing, provider refresh | Split state by layer/service, `-target` only for emergency, `-refresh=false` in controlled cases, data sources trimmed, provider parallelism tuned |
| 3 | **`count` index shifting recreated resources** when list item removed | Using `count` with lists | Plan showed many replacements | Use `for_each` with stable keys, `moved {}` blocks to migrate addresses |
| 4 | **State lock stuck / concurrent applies** | Aborted pipeline left lock; laptop + CI applying | Lock error with lock ID/who | CI-only applies, serialise per state in pipeline, `-lock-timeout`, verify no running process before `force-unlock`, remove local apply permissions |
| 5 | **Secrets visible in state** (DB passwords, keys) | Provider stores attributes in state | State inspection | Encrypted backend, restricted access, don't create secrets in TF where avoidable (use Secrets Manager rotation), `sensitive` + ephemeral values/write-only attributes where supported, never commit state |
| 6 | **Circular dependencies between layers/modules** | Network ↔ security groups ↔ compute coupling | `Cycle` errors | Re-layer (foundation → network → data → compute), outputs/SSM for sharing, SG rules as separate resources (`aws_vpc_security_group_ingress_rule`) not inline |
| 7 | **Inline SG rules vs separate rule resources fought each other** | Mixed styles overwrote rules | Perpetual diff | Standardise on separate rule resources, don't mix inline & external |
| 8 | **Terraform/provider version drift between engineers** → different plans | Different local versions | Diff in plan output across machines | `required_version`, pinned providers + lockfile, CI container with fixed version, `tfenv`, Renovate for controlled upgrades |
| 9 | **Provider major upgrade broke modules** (AWS provider v4→v5 S3 changes; azurerm v3→v4) | Breaking changes in resources | CI plan failures | Upgrade in sandbox, read upgrade guide, update modules, staged rollout by env, version constraints in modules |
| 10 | **Manual changes during migration caused surprise diffs** | Teams still using console | Plan diffs/CloudTrail | Change freeze per wave, CloudTrail → who/what, SCP to block console writes after cutover, drift alerts |
| 11 | **IAM eventual consistency failures** (role not ready when used) | AWS propagation delays | Intermittent apply errors | Retries, `depends_on`, `time_sleep` sparingly, split apply layers, provider retry settings |
| 12 | **API rate limiting / throttling** during large applies | High parallelism across many resources | `Throttling` errors | Lower `-parallelism`, split states, provider `max_retries`, stagger pipelines |
| 13 | **Packer builds flaky/slow; AMI sprawl cost** | Network timeouts, no cleanup | Build logs, EBS snapshot costs | Retry logic, local mirrors/proxy for packages, lifecycle policy (Data Lifecycle Manager/cleanup job keeping last N approved), tag-based retention |
| 14 | **Ansible non-idempotent tasks / long runtimes** | `shell`/`command` without `creates`/`changed_when`, serial runs | Re-run reported changes | Use modules not shell, `changed_when`, Molecule + idempotence test, `strategy: free`, bake into image rather than runtime |
| 15 | **Ephemeral envs leaked and cost money** | PR close events missed, TTL not enforced | Cost report by tag | TTL tag + nightly reaper, destroy on PR close **and** scheduled janitor, budgets & alerts per namespace/team |
| 16 | **Teams bypassed IaC for "quick fixes"** | Pipeline slow/unfamiliar | CloudTrail non-pipeline actions | Faster pipelines (plan < 5 min via small states), clear break-glass with audit, enablement/docs, module examples, console-change alerts |
| 17 | **Accidental `destroy` risk during refactors** | Moving resources between modules | Review caught plan with deletes | `prevent_destroy`, required review for plans containing destroy, `moved` blocks, state backups before surgery |

## 3.6 Results
- ~96 % of infra under Terraform after 8 months; prod console writes blocked (break-glass only, audited).
- Full stage environment rebuilt from scratch in **~90 min** (tested), enabling a real DR test.
- Golden AMI pipeline monthly (and out-of-band for critical CVEs), SSH removed in favour of SSM; patch compliance 98 %.
- Non-prod cost −42 % (ephemeral + scheduled), drift incidents ≈ 0, audit evidence from Git history/PRs.

## 3.7 Cross-questions & model answers (Project 3)

**Q: What is Terraform state and why does it matter?** The mapping between code and real resources (IDs, attributes, dependencies). Terraform uses it to compute diffs. If lost/corrupted, Terraform can duplicate or lose track of resources. Hence remote, encrypted, versioned, locked backend, restricted access, and split states.

**Q: How do you import existing infra?** `import` blocks (or `terraform import`), generate config with `-generate-config-out`, refactor into modules, iterate to zero-diff plan, add lifecycle protections, test by rebuilding in sandbox. Stateful resources are imported, never recreated.

**Q: `count` vs `for_each`?** `count` is index-based → removing an item shifts addresses and may recreate resources; `for_each` uses stable keys → safer for sets/maps. Use `count` only for simple on/off (`count = var.enabled ? 1 : 0`).

**Q: Workspaces vs directories/state per env?** Workspaces share code and backend config, easy to misapply to the wrong env and can't express different IAM/providers well. Separate directories/state per env (and layer) give clear blast radius and permissions. I use directories + modules (or Terragrunt).

**Q: How do you handle drift?** Scheduled `plan -detailed-exitcode` (0 none, 1 error, 2 drift), alert and triage: revert to code or update code if the change was right; prevent root cause with SCPs/IAM, Config rules; track unmanaged resources.

**Q: Terraform vs CloudFormation vs Pulumi vs Bicep/ARM?** Terraform: multi-cloud, large ecosystem, plan/apply, HCL; CloudFormation: AWS-native, no state management by us, drift detection built-in, slower new-feature coverage; Pulumi: real languages; Bicep/ARM: Azure-native. For multi-cloud product company Terraform gives one workflow and skillset; use native tools where needed (e.g., Azure Landing Zone accelerators).

**Q: Terraform vs Ansible?** Terraform = declarative provisioning of infrastructure with state; Ansible = procedural/idempotent configuration management of OS/software (agentless, SSH/SSM). Use Terraform to create the server; Packer+Ansible to bake config; prefer immutable replacement over in-place changes.

**Q: Mutable vs immutable infrastructure?** Mutable: patch in place → drift/snowflakes. Immutable: build new image, replace instances → reproducible, easy rollback. We moved to immutable with ASG instance refresh and golden AMIs.

**Q: How do you test IaC?** `fmt/validate/tflint`, policy checks (Checkov/OPA/conftest), `terraform plan` review, `terraform test`/Terratest in sandbox accounts, module examples, cost checks (Infracost), integration/smoke tests after apply, ephemeral environments for module changes.

**Q: How do you manage secrets in Terraform?** Don't hardcode; use Secrets Manager/Vault/Key Vault references; mark sensitive; remember state may still contain values → encrypt/restrict state; prefer ephemeral/write-only inputs where supported; let services generate/rotate secrets.

**Q: How do you keep Terraform changes safe in a team?** PR workflow with plan comment, CODEOWNERS, policy gates, saved plan apply, locked state, least-privilege CI roles, destroy-review rule, staged rollouts by environment, versioned modules.

**Q: What if `terraform apply` fails halfway?** State records what succeeded; fix the cause and re-run apply (idempotent) – don't delete state. Check for orphans/partial resources, lock status, provider errors, then re-plan. For corrupted state restore previous S3 version.

**Q: What would you do differently?** Start drift detection and SCP console-blocking earlier, invest in module tests from day one, import in smaller waves with tighter freeze windows, and include DR rebuild test as an early milestone.

---

# PROJECT 4 – DevSecOps: Secure Supply Chain, Secrets Management & Compliance Automation

## 4.1 Problem statement
- Security review happened **at the end** (2–3 weeks), blocked releases, found issues too late.
- **Secrets in Git history and Jenkins job configs**; long-lived AWS access keys in CI; shared credentials.
- Containers built from random Docker Hub images; **critical CVEs in production**; no SBOM, no image provenance.
- Enterprise customers and **SOC 2 / ISO 27001** audits required evidence of secure SDLC, access control, vulnerability management; evidence was collected manually.
- A leaked key was once found in a public repo → incident → leadership mandate.

## 4.2 Goals & success metrics
| Goal | Target |
|---|---|
| Shift-left | Security checks on every PR; critical/high blocked before merge |
| Pipeline overhead | Added security time < 3 min per build (parallel, cached) |
| Secrets | 0 secrets in repos/CI configs; no long-lived cloud keys; rotation automated |
| Vulnerability SLA | Critical ≤ 7 days, High ≤ 30 days; backlog trend ↓ |
| Supply chain | 100 % prod images signed, with SBOM + provenance; admission verifies |
| Compliance | Evidence generated automatically; audit prep time −80 % |
| Developer friendliness | False-positive rate low; clear fix guidance; exceptions with expiry |

## 4.3 Architecture
```
Developer laptop:  pre-commit (gitleaks, hadolint, fmt) ; IDE plugins ; signed commits
PR / CI (Jenkins) – parallel security stages (shift-left):
   Secrets scan  : gitleaks / trufflehog  (+ GitHub push protection)
   SAST          : Semgrep / SonarQube / CodeQL
   SCA           : Trivy fs / OSV-Scanner / Dependency-Check  (internal registry proxy; dependency-confusion safe config)
   IaC scan      : Checkov / tfsec / Trivy config (Terraform, Helm, K8s manifests)
   Dockerfile    : hadolint ; base image from approved "golden" repo only
Build:  image (Kaniko/BuildKit) → Trivy image scan (fail on CRITICAL fixable) → SBOM (Syft, CycloneDX/SPDX) → Cosign sign + attest (SBOM, provenance SLSA)
Registry: ECR (immutable tags, scan-on-push / Inspector) ; artifacts + SBOMs retained
Deploy gate: Kyverno verifyImages (signature+attestation), approved registries, PSA restricted, no :latest
Runtime:  Falco / Dynatrace Application Security (runtime vulnerability analytics), NetworkPolicies, audit logs
DAST:     OWASP ZAP baseline against ephemeral/staging env (nightly / pre-release)
Secrets:  HashiCorp Vault (HA Raft, KMS auto-unseal) or cloud-native (AWS SM / Azure KV / GCP SM) → External Secrets Operator / Vault Agent → pods
          CI auth to cloud & Vault via OIDC/JWT (short-lived), dynamic DB credentials, PKI for internal certs
Vuln mgmt: DefectDojo (aggregation/dedup/SLA tracking) → Jira tickets to owners ; dashboards in Grafana ; weekly SLA report
Compliance: policy-as-code (OPA/Kyverno/Checkov/Config rules), immutable pipeline logs & approvals as evidence, access reviews
```

## 4.4 Implementation – phases

### Phase 0 – Baseline, threat model & framework
- Threat-modelled the SDLC (source, build, dependencies, artifacts, deploy, runtime); mapped to **OWASP SAMM** and **SLSA** levels (target SLSA 2–3 for tier-1).
- Baseline scans of all repos/images → quantified: secrets found, CVE counts by severity, base image diversity. Gave leadership a risk picture and a measurable target.
- Defined **gating policy**: audit → warn → block, by severity and exploitability; exception process (owner, justification, **expiry**).

### Phase 1 – Secrets: stop the bleeding, then fix the design
1. **Detect & rotate**: gitleaks/trufflehog over full history; **rotate every found secret** (removing from Git history doesn't make it safe); purge history with `git filter-repo` only as hygiene.
2. **Prevent**: pre-commit hooks, GitHub push protection/secret scanning, CI gate on every PR.
3. **Replace long-lived keys** with short-lived identity:
   - CI → cloud: **OIDC federation** (Jenkins/GitHub → `AssumeRoleWithWebIdentity` / Azure federated credential / GCP WIF).
   - Workloads → cloud: IRSA / Pod Identity / Workload Identity.
4. **Central secret manager**: Vault (HA Raft cluster across 3 AZs, KMS auto-unseal, audit device on, policies per team) or cloud-native managers per cloud; apps get secrets through **External Secrets Operator** / Vault Agent; **dynamic database credentials** (short TTL) and PKI where valuable.
```hcl
# Vault policy for the orders service (least privilege)
path "database/creds/orders-readwrite" { capabilities = ["read"] }
path "kv/data/orders/*"                { capabilities = ["read"] }
```
```yaml
# ExternalSecret: app never sees Vault/AWS SM details
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata: { name: orders-db, namespace: orders }
spec:
  refreshInterval: 15m
  secretStoreRef: { name: vault-prod, kind: ClusterSecretStore }
  target: { name: orders-db }
  data:
  - secretKey: password
    remoteRef: { key: kv/orders/db, property: password }
```
5. **Jenkins credentials migration**: inventory → move to Vault/credential provider with folder-scoped access, masked bindings, eliminate shared "god" credentials.

### Phase 2 – Shift-left scanning in CI (fast & useful)
```groovy
stage('Security (parallel)') {
  parallel {
    stage('Secrets') { steps { sh 'gitleaks detect --no-banner --redact' } }
    stage('SAST')    { steps { sh 'semgrep ci --config p/owasp-top-ten --error' } }
    stage('SCA')     { steps { sh 'trivy fs --scanners vuln --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 --cache-dir /cache/trivy .' } }
    stage('IaC')     { steps { sh 'checkov -d infra/ --quiet --compact' } }
    stage('Dockerfile') { steps { sh 'hadolint Dockerfile' } }
  }
}
stage('Image scan & SBOM') {
  steps {
    sh '''
      trivy image --severity CRITICAL --ignore-unfixed --exit-code 1 $IMAGE
      syft $IMAGE -o cyclonedx-json > sbom.cdx.json
    '''
  }
}
```
- **Speed**: cached vulnerability DB (mirrored internally), scan diffs/changed modules, parallel stages, severity thresholds; target < 3 min.
- **Signal over noise**: block only on **fixable CRITICAL/HIGH** (`--ignore-unfixed`), use VEX/`.trivyignore` with expiry and justification, baseline legacy findings (block on *new*), reachability/EPSS/CISA-KEV to prioritise.

### Phase 3 – Hardened images & base image program
- Approved **golden base images** (distroless/slim JRE/Python/Node), rebuilt **weekly** + on critical CVE, scanned, signed; teams `FROM` only internal registry.
- Renovate/Dependabot opens PRs for base image & library updates; policy: no `:latest`, pin by digest in prod.
- Container hardening via admission: non-root, read-only root FS, drop capabilities, no privileged, seccomp `RuntimeDefault`.

### Phase 4 – Supply chain integrity (SBOM, signing, provenance, verification)
```bash
cosign sign --yes $ECR/orders@$DIGEST                                   # keyless (OIDC) or KMS key
cosign attest --yes --type cyclonedx --predicate sbom.cdx.json $ECR/orders@$DIGEST
cosign verify --certificate-identity-regexp 'https://jenkins.acme.com/.*' --certificate-oidc-issuer https://oidc.acme.com $ECR/orders@$DIGEST
```
```yaml
# Kyverno: only signed images from our pipeline are admitted (rolled out Audit → Enforce)
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: verify-image-signatures }
spec:
  validationFailureAction: Audit
  webhookTimeoutSeconds: 30
  rules:
  - name: verify-cosign
    match: { any: [{ resources: { kinds: [Pod] } }] }
    verifyImages:
    - imageReferences: ["123456789012.dkr.ecr.*.amazonaws.com/*"]
      mutateDigest: true
      attestors:
      - entries: [{ keys: { kms: "awskms:///alias/cosign-prod" } }]
```
- Provenance (who built what from which commit, which pipeline) attached as attestation; **SBOM stored** → when a new zero-day appears (Log4Shell-style), query SBOMs to know **within minutes which services are affected**.
- Protect against **dependency confusion/typosquatting**: internal package scopes/namespaces reserved, registry proxy with explicit routing (internal names never resolved from public), lockfiles with hashes, allow-lists.

### Phase 5 – DAST, runtime & cloud posture
- **ZAP baseline** nightly against staging/ephemeral environments (authenticated scans for tier-1); results to DefectDojo; not on every PR (slow/flaky).
- Runtime: Falco rules for suspicious behaviour, Dynatrace Application Security for runtime vulnerability/attack detection with real usage context, GuardDuty/Defender/SCC for cloud threats; NetworkPolicies and egress controls.
- Cloud posture (CSPM): Config/Security Hub/Defender/SCC findings feed the same vulnerability workflow.

### Phase 6 – Vulnerability management workflow
- **DefectDojo** (or similar) ingests all scanners (Trivy, Semgrep, Checkov, ZAP, Inspector), **deduplicates**, assigns to owning team (catalog ownership), creates Jira tickets, tracks **SLA** (Critical 7d, High 30d), reports burn-down per team; weekly review; exception register with expiry.
- **Risk-based prioritisation**: severity × exploitability (EPSS, CISA KEV) × exposure (internet-facing, tier) × reachability; not raw CVSS only.
- **Emergency response runbook** for critical zero-days: SBOM query → affected services list → patch/rollback → rebuild base image → redeploy via pipeline → verify via scan; target < 24 h for internet-facing.

### Phase 7 – Compliance as code & evidence automation
- Controls mapped to automated checks (branch protection, mandatory review, signed artifacts, scan results, access reviews, encryption, logging) with a **control → evidence** matrix.
- Evidence sources: Git (PR approvals, CODEOWNERS), pipeline logs/artifacts (immutable retention), scan reports, Config/Policy compliance dashboards, change tickets auto-linked, access review exports.
- Policy-as-code: Checkov/OPA in CI; Kyverno at admission; AWS Config/Azure Policy/Org Policy for cloud; exceptions tracked.
- Quarterly access reviews for Jenkins/Vault/GitHub/cloud roles; JIT access for prod; audit logs to SIEM.

### Phase 8 – Developer enablement & culture
- Security champions per team, secure-coding training, "paved road" templates with security built in, clear remediation guidance in PR comments, dashboards of own team's posture, blameless approach to leaks (fix systems), gamified burn-down, office hours.
- Measure friction: pipeline time added, % PRs blocked, false-positive rate, time-to-fix; tune rules based on feedback.

## 4.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Security scans added 12 min to every build; devs complained** | Serial scans, DB downloaded each run, scanning full repo & image | Stage timings | Parallel stages, cached/mirrored vulnerability DB, scan changed paths, image scan only on main/tag, tuned severity; target < 3 min met |
| 2 | **Thousands of findings → alert fatigue, ignored** | Raw CVSS, unfixable vulns, duplicates, legacy debt | Backlog analysis | `--ignore-unfixed`, block only **new** critical/high, baseline legacy, dedup in DefectDojo, prioritise via EPSS/KEV/exposure, VEX statements, burn-down targets by team |
| 3 | **Scanner DB download failed / rate limited** (registry rate limits) | Many parallel agents pulling public vuln DB | CI errors `TOOMANYREQUESTS` | Internal mirror of DB in ECR/OCI (`--db-repository`), shared cache volume, scheduled DB refresh job |
| 4 | **False positives blocked releases** | Static rules without context, vulnerable function not reachable | Triage review | Rule tuning, suppression with justification + expiry, reachability analysis, SAST rule packs per language, security champions triage SLA < 1 day |
| 5 | **Leaked AWS key found in repo (real incident)** | Key committed in old commit, public mirror | Secret scanning alert | Immediately **disable/rotate**, check CloudTrail for abuse, scope blast radius, remove history, add push protection, replace with OIDC; blameless postmortem |
| 6 | **Vault outage froze deployments** (sealed after node roll; quorum lost) | Raft nodes replaced simultaneously; auto-unseal misconfigured | Vault logs, `vault operator raft list-peers` | Auto-unseal with KMS, one-node-at-a-time rolling with PDB, snapshot backups (`raft snapshot save`), DR replication/standby, runbook, monitoring (`vault_core_unsealed`), apps cache last-known secrets (ESO k8s Secret) so running pods survive |
| 7 | **Jobs failed mid-run due to expired Vault token/lease** | Long-running builds exceeded TTL | Auth errors in late stages | Renewable tokens, appropriate TTL/max_ttl, fetch secrets just-in-time per stage, JWT/OIDC auth per job, retry/renew logic |
| 8 | **Dynamic DB credentials broke apps** (connection pool kept using revoked creds) | Pools not refreshed on lease expiry | DB auth failures at TTL boundary | Lease TTL > pool max lifetime, rotate with graceful reconnect (Vault Agent template + reload / HikariCP max lifetime < TTL), use static-role rotation where apps can't handle dynamic |
| 9 | **ESO/Vault rate limits & latency** (thousands of ExternalSecrets polling) | Short `refreshInterval`, too many secrets | Vault request metrics | Increase refresh interval, `ClusterSecretStore` sharing, reload only on change (Reloader), Vault performance standbys, caching |
| 10 | **Cosign keyless failed in restricted network** (needs Fulcio/Rekor) | Egress blocked / private network | Verification errors | Use **KMS-backed keys** for signing in locked environments (or private Sigstore stack), allow required endpoints, cache transparency data, document trust roots |
| 11 | **Kyverno image verification blocked legacy/unsigned images in prod** | Enforce before inventory | Admission denials during deploy | Audit mode first with report, inventory & migrate, `PolicyException` with expiry, enforce progressively by namespace/ring, bypass for kube-system |
| 12 | **Base image upgrade broke apps** (glibc/openssl/JRE changes) | Weekly rebuild without tests | Regression in a service | Automated regression tests per service on base image PRs, canary rollout, pin digest, changelog for base images, compatibility matrix |
| 13 | **Dependency confusion risk found** (internal package name resolvable from public registry) | Registry config prioritised public | Security review/PoC | Scoped registries, reserve names on public registries, proxy routing rules, lockfiles with integrity hashes, allow-list |
| 14 | **DAST scans flaky/slow, blocked pipeline** | Auth flows, long crawl, unstable env | Scan durations/timeouts | Move DAST to nightly/pre-release (not per PR), authenticated scripts, scoped baseline scans, run against ephemeral env, findings triaged not blocking unless high-confidence |
| 15 | **Developers bypassed scans via skip flags / separate pipelines** | Gate not enforced centrally | Audit of pipeline definitions | Enforce via shared library + required status checks + branch protection; org-level required workflows; deny deploys of unsigned/unscanned images at admission |
| 16 | **SBOM generation incomplete/huge for some images** | Different package ecosystems, missing metadata | SBOM quality checks | Standardise Syft config, SBOM quality gates (NTIA minimum elements), store in OCI registry as attestation, index in a queryable store |
| 17 | **Audit evidence scattered/inconsistent** | Manual collection | Pre-audit scramble | Control→evidence matrix, immutable retention for pipeline logs, dashboards from Config/Policy, auto-exported PR/approval reports, continuous control monitoring |
| 18 | **Zero-day (Log4Shell-class) response was slow** (which services affected?) | No SBOM index/inventory | Incident postmortem | SBOM store + query, ownership catalog, runbook, emergency pipeline lane, base image rebuild automation → next incident answered in hours |

## 4.6 Results
- Security checks on every PR with **~2.5 min** overhead; critical/high gating live for all tier-1 repos.
- **0 secrets** in repos/CI configs (continuous scanning); static cloud keys eliminated from CI (OIDC); DB creds dynamic for tier-1.
- 100 % prod images signed with SBOM; Kyverno enforcing in prod; critical CVE SLA ≥ 95 % met; backlog −60 %.
- SOC 2 audit prep time −80 %; auditors accepted automated evidence; customers' security questionnaires answered faster (deal velocity).
- Next zero-day: affected services identified in < 30 min via SBOM query, patched in < 24 h.

## 4.7 Cross-questions & model answers (Project 4)

**Q: What is DevSecOps and how is it different from "security at the end"?** Integrating security into every stage – code, dependencies, build, deploy, runtime – automated and owned jointly by dev, ops and security. Findings come early (cheaper), feedback is in the PR, gates are policy-driven, and security is measured like quality.

**Q: SAST vs DAST vs SCA vs IAST?** SAST: analyses source code statically (injection patterns); SCA: finds vulnerable/licensed third-party dependencies; DAST: tests a running app from outside (misconfig, runtime flaws); IAST: instrumented runtime analysis during tests. Use SAST/SCA/secrets in PR, DAST on running env, runtime protection in prod.

**Q: How do you manage secrets in Kubernetes?** Don't put secrets in Git/images/env literals. Store in Vault/cloud secret manager; sync into the cluster via External Secrets Operator or inject via Vault Agent/CSI driver; enable etcd encryption at rest; RBAC to limit Secret reads; short-lived/dynamic creds; rotation + reloader; audit access.

**Q: Why rotate a secret found in Git even after deleting it?** Git history, forks, caches, and clones keep it; anyone who saw it could still use it. Treat as compromised: revoke/rotate first, investigate usage (CloudTrail), then clean history as hygiene.

**Q: What is an SBOM and why sign images?** SBOM is an inventory of components in an artifact (CycloneDX/SPDX) → quick vulnerability impact analysis and license compliance. Signing (Cosign) proves provenance/integrity: the admission controller only runs images built by our pipeline and unmodified.

**Q: What is SLSA?** Framework of levels for supply-chain integrity: scripted build, provenance, isolated/hardened build platform, tamper-evident, non-falsifiable provenance. We targeted L2–L3 for tier-1: build in ephemeral isolated agents, signed provenance, verified at deploy.

**Q: How do you handle a critical CVE announced today?** Identify affected services via SBOM/inventory and Dynatrace runtime data, assess exposure and exploitability (internet-facing? KEV?), apply mitigation (WAF rule/feature flag/config) if patch is not ready, update base image/dependency, rebuild through pipeline, deploy by ring, verify by rescan, track in incident channel and SLA, communicate to stakeholders.

**Q: How do you avoid blocking developers with false positives?** Block on high-confidence, fixable critical/high and *new* findings; baseline legacy; exceptions with expiry; triage SLA by security champions; tune rules; measure friction (time added, FP rate) and iterate.

**Q: Vault architecture and failure modes?** HA with Raft integrated storage (3/5 nodes across AZs), auto-unseal via KMS, audit devices, namespaces/policies per team, performance standbys, DR replication, snapshots. Failure modes: lost quorum, sealed nodes, token/lease expiry, rate limits; mitigations: rolling operations one node at a time, backups/restore drills, monitoring, secret caching for running workloads.

**Q: Dynamic vs static secrets?** Dynamic: generated on demand with TTL and automatically revoked (DB creds) → small blast radius, but apps must handle rotation. Static: stored and rotated periodically (API keys); simpler but higher exposure window. Use dynamic where supported, automated rotation otherwise.

**Q: How do you secure CI/CD itself?** Least privilege, OIDC short-lived creds, ephemeral isolated agents, protected branches and required reviews, signed commits/artifacts, pinned dependencies and actions/plugins, secrets never in logs, separate build and deploy permissions, audit logs, restrict who can edit pipelines, trusted Jenkinsfile for PRs.

**Q: How do you provide compliance evidence automatically?** Map each control to an automated check and an evidence source: branch protection settings (API export), PR approvals (Git), pipeline run logs and scan reports (immutable store), policy compliance dashboards (Config/Policy), access review records, change tickets linked by commit. Evidence is continuous, not a quarterly scramble.

**Q: Shift-left isn't enough – what else?** Runtime detection (Falco/Dynatrace/GuardDuty), network segmentation, least-privilege IAM, patching/rebuild cadence, incident response and monitoring, regular pen tests, bug bounty, security champions and training.

**Q: What would you do differently?** Start with an asset/ownership inventory and baseline earlier, introduce gates in audit mode with clear metrics sooner, build the SBOM index from day one, and involve legal/compliance and developers in policy design before enforcing.

---

# PROJECT 5 – Multi-Cloud Delivery Factory (One Pipeline, One Artifact, Three Clouds)

> Context: our product is sold as a **dedicated, single-tenant deployment in the customer's chosen cloud and region** (AWS, Azure or GCP) for enterprise customers (data residency, security reviews, "run it in our subscription"). The DevOps challenge is **delivery at fleet scale across clouds**: provisioning, deploying, upgrading and operating 25+ customer environments consistently, without 25 snowflakes. (Reliability/SLO side of multi-cloud is in the SRE guide; the cell/platform design is in the Platform guide. This project is about **pipelines, IaC and release engineering across clouds**.)
>
> Honest framing for interviews: multi-cloud delivery is driven by **customer demand, not technology fashion**. The DevOps goal is to make the 3rd cloud and the 25th customer *cheap* (mostly config, not engineering).

## 5.1 Problem statement
- Each new dedicated customer environment took **~6 weeks** of hand-built work (network, cluster, DB, DNS, certs, monitoring) and differed from the last one.
- Upgrades were manual, per customer, in customer-specific windows → **version skew** (customers on 5 different versions), long support tail, security patches delayed.
- An **acquired team** ran on Azure (AKS + Azure DevOps pipelines) with completely different practices; the AWS side used Jenkins + ECR.
- Customer-owned cloud accounts: we cannot assume inbound access, static credentials are unacceptable to their security teams, and some are semi-air-gapped.
- No single inventory: "which customer runs which version on which cloud, and is it healthy/compliant?" was answered from spreadsheets.

## 5.2 Goals & success metrics
| Goal | Target |
|---|---|
| Lead time to new customer environment | < 1 day automated (from ~6 weeks), plus customer-side prerequisites |
| One artifact | Same image digest + chart + module versions in every cloud |
| Upgrade the fleet | Ring-based rollout, a release reaches 100 % of envs within 2 weeks; skew ≤ N-1 |
| Zero static credentials | OIDC / federated identity to all three clouds; customer grants a least-privilege delivery role |
| Config | < 5 % of an environment's configuration is customer-specific; no code forks |
| Visibility | Fleet inventory: version, cloud, region, health, drift, compliance per customer |
| Safety | Pre-checks, backup, auto-rollback; upgrade success ≥ 98 % first attempt |
| Cost | Cost per customer environment visible; demo/dev envs auto-shutdown |

## 5.3 Architecture
```
 Source of truth (Git)
   product repos ──► CI (Jenkins; GitHub Actions / Azure DevOps for acquired repos) ──► BUILD ONCE
        │                                                                              image + Helm chart (OCI) + SBOM + cosign signature
        ▼                                                                                        │ promote by DIGEST
   deploy-modules (Terraform contract modules per cloud, semver)                                   ▼
   fleet repo:  customers/<name>/env.yaml   ← the ONLY customer-specific input          Artifact distribution
   charts/values layers: global → cloud → size-tier → customer overrides                  ECR (source) ──replicate──► ACR, Artifact Registry
                                                                                          + offline bundle (tar of images/charts/SBOM/signatures) for restricted sites
 Orchestrator pipeline (fleet-aware)
   validate manifest (schema + policy) → provision (Terraform, per-cloud stack) → bootstrap (ArgoCD app-of-apps) → deploy → smoke/e2e → register in inventory
   Cloud access: OIDC federation → AWS role / Azure federated credential / GCP Workload Identity Federation  (customer grants "delivery role", least privilege, revocable)

 Per customer environment (in customer's cloud account / subscription / project):
   VPC/VNet + cluster (EKS/AKS/GKE) + managed Postgres + object store + KMS/Key Vault + DNS/cert + observability agents
   ArgoCD (pull from our Git/OCI) — no inbound access needed ; External Secrets → local secret manager
   Telemetry: OTel → (opt-in) central gateway (scrubbed, health-level) + local retention

 Fleet control: inventory/dashboard (Backstage/Grafana) • rings: ring0 internal → ring1 canary customers → ring2 early adopters → ring3 general
                maintenance windows per customer (UTC + customer TZ) • drift detection • compliance reports
```
Key design choices: **pull-based GitOps** in each environment (no inbound), **push-based Terraform** only through a short-lived delivery role, **one manifest per customer**, **rings + windows** for upgrades.

## 5.4 Implementation – phases

### Phase 0 – Decide the contract (before writing pipelines)
- **Supported matrix**: clouds × regions × size tiers (S/M/L) × feature set; anything outside needs an architecture review (prevents combinatorial explosion).
- **Release channels**: `rapid` (ring1), `stable` (ring2/3); LTS-style N-1 support policy.
- **Customer prerequisites doc/automation**: customer creates account/subscription/project and deploys a small **onboarding template** (CloudFormation StackSet/Terraform, ARM/Bicep, or GCP Terraform/Deployment Manager) that creates the **delivery role** and OIDC trust → we never receive static keys.
- Inventory of what differs per cloud and what must be identical (see parity contract in Platform guide).

### Phase 1 – Customer manifest as the single input
```yaml
# fleet/customers/acme-bank/env.yaml
customer: acme-bank
environment: prod
cloud: azure                 # aws | azure | gcp
region: westeurope
tier: medium                 # small | medium | large  → maps to node/DB SKUs per cloud
channel: stable              # rapid | stable
maintenanceWindow: { day: Sun, startUtc: "01:00", durationHours: 4 }
dataResidency: eu
features: { sso: true, auditExport: true, analyticsExport: false }
network: { cidr: 10.84.0.0/16, privateOnly: true, customerDnsZone: app.acmebank.com }
access: { deliveryRoleRef: "azure://tenant/xxxx/subscription/yyyy", breakGlass: customer-approval }
overrides: { app: { maxUploadMb: 200 } }          # reviewed, minimal
```
- JSON-Schema + OPA validation in PR (allowed cloud/region/tier, CIDR not overlapping via IPAM check, required tags, no forbidden overrides). Onboarding a customer = a PR.

### Phase 2 – Terraform contract modules + per-cloud stacks
- **Important Terraform constraint:** you cannot cleanly choose providers dynamically inside a single config (provider blocks can't be conditional on a variable like a resource `count`). So: **one root stack per cloud** (`stacks/aws`, `stacks/azure`, `stacks/gcp`) calling per-cloud implementations of the same **contract modules**; the pipeline selects the stack from `cloud:` in the manifest and passes values (generated `.tfvars`) – Terragrunt or a small templating step does this.
```
deploy-modules/
  contracts/            # variables.tf + outputs.tf only (shared interface: cluster, postgres, object-store, dns, secrets, identity)
  aws/   {cluster, postgres, ...}      # implements contract with EKS, Aurora/RDS, S3, KMS, Route53, IAM
  azure/ {cluster, postgres, ...}      # AKS, Flexible Server, Blob, Key Vault, Private DNS, Managed Identity
  gcp/   {cluster, postgres, ...}      # GKE, Cloud SQL, GCS, Cloud KMS, Cloud DNS, Workload Identity
stacks/{aws,azure,gcp}/main.tf         # thin: provider config + module calls + backend
```
- t-shirt `tier` → SKU map per cloud (reviewed quarterly); `default_tags`/labels with `customer`, `env`, `version`, `cost-center`.
- **State**: one state per customer per layer per cloud; stored in **our** backend (per-cloud bucket, per-customer prefix + IAM isolation, encrypted with per-customer key), or in the customer's account when contractually required; locking enabled; never shared across customers (blast radius).
- Tests: `validate/plan` in all three stacks on every module PR; **nightly "factory test"** (provision → deploy → test → destroy) in a sandbox account of each cloud; Terratest for modules; provider versions pinned via lockfile and upgraded in a controlled train.

### Phase 3 – Identity & access: no static keys, customer-controlled
```groovy
// Jenkins (conceptual) – obtain short-lived creds per cloud from the build's OIDC token
def cloudLogin(String cloud, Map env) {
  switch (cloud) {
    case 'aws':
      sh """aws sts assume-role-with-web-identity --role-arn ${env.roleArn} --role-session-name fleet-${env.customer} \
              --web-identity-token file://\$OIDC_TOKEN_FILE --duration-seconds 3600 > creds.json"""   // export from creds.json
      break
    case 'azure':
      sh "az login --service-principal -u ${env.clientId} -t ${env.tenantId} --federated-token \$(cat \$OIDC_TOKEN_FILE)"
      sh "az account set --subscription ${env.subscriptionId}"
      break
    case 'gcp':
      sh "gcloud auth login --cred-file=${env.wifCredFile}"       // Workload Identity Federation config → impersonates SA
      sh "gcloud config set project ${env.projectId}"
      break
  }
}
```
- Trust is **scoped by claims** (subject = specific pipeline/job/environment) so only the official delivery pipeline can assume the customer's role.
- Delivery role permissions generated from the Terraform modules (least privilege, versioned); changes require customer re-approval when permissions expand (communicated via release notes).
- Human access: customer-approved **JIT break-glass**, session logging, no standing access; customers can revoke the role at any time (we stop gracefully – pull-based ArgoCD continues running what's deployed).

### Phase 4 – Artifact distribution (build once, ship everywhere)
- CI builds image once → digest; Helm chart pushed as **OCI artifact**; SBOM + cosign signature/attestations attached.
- Replication: `crane copy`/`cosign copy` by digest to ACR and Artifact Registry (or registry-native replication); customer environments pull from the registry **in their own cloud** (no cross-cloud pulls at runtime, fewer egress and failure paths).
- **Offline/air-gapped bundle** for restricted customers: `release-bundle-<version>.tar` containing image tarballs (by digest), Helm chart, SBOM, signatures, checksum manifest and signing public key; imported by the customer's admin into their private registry; verification offline with the public key (use KMS/key-based signing; keyless needs transparency-log access).
- Admission policy (Kyverno) in every environment verifies signature + approved registry.

### Phase 5 – Bootstrap & deploy via GitOps (pull)
- After Terraform, a bootstrap step installs **ArgoCD** and registers one root app. An **ApplicationSet with the Git files generator** reads `fleet/customers/*/env.yaml` and generates the app for each customer using layered values: `values/global.yaml` → `values/cloud-<cloud>.yaml` → `values/tier-<tier>.yaml` → customer overrides.
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: { name: product-fleet }
spec:
  generators:
  - git:
      repoURL: https://github.com/acme/fleet
      revision: main
      files: [{ path: "customers/*/env.yaml" }]
  template:
    metadata: { name: 'product-{{customer}}-{{environment}}' }
    spec:
      project: fleet
      source:
        repoURL: https://github.com/acme/charts
        path: product
        targetRevision: '{{channel}}-stable'          # channel branch/tag controls which version the env follows
        helm:
          valueFiles: ['../values/global.yaml', '../values/cloud-{{cloud}}.yaml', '../values/tier-{{tier}}.yaml', '../customers/{{customer}}/overrides.yaml']
      destination: { server: '{{clusterServer}}', namespace: product }
      syncPolicy: { automated: { selfHeal: true }, syncOptions: [ServerSideApply=true, CreateNamespace=true] }
```
  (When the central Argo instance can't reach customer clusters, run an ArgoCD instance **inside each environment** pulling from Git/OCI – no inbound connectivity needed.)
- Post-deploy: smoke + e2e (synthetic checkout/login journeys), DB migration job status, health gates; results recorded in the fleet inventory.

### Phase 6 – Upgrade orchestration (rings, windows, safety)
1. **Release candidate** passes CI + factory tests in all three clouds + upgrade test (N-1 → N with data).
2. **Ring 0**: internal envs (all 3 clouds) → soak.
3. **Ring 1**: canary customers (opted-in, `rapid` channel) in their windows → SLO/health checks.
4. **Ring 2/3**: `stable` channel customers by wave (e.g., 10 % → 30 % → rest), concurrency limits per cloud and per region.
5. Per-environment upgrade job: **pre-checks** (health, free capacity, backups < N hours, expand/contract migration compatibility, certificate/credential validity) → snapshot/backup → deploy (Argo sync, Rollouts/canary inside env) → **post-checks** (SLO queries, smoke tests, migration status) → auto-rollback on failure → status to inventory/Slack/ticket.
6. **Maintenance windows enforced by pipeline** (UTC stored with customer TZ); emergency security patches use a fast lane with customer notification policy.
```groovy
// Fleet upgrade orchestrator (concept): dynamic parallel stages with concurrency control per cloud
def targets = fleet.select(ring: params.RING, channel: params.CHANNEL, window: 'now')
def byCloud = targets.groupBy { it.cloud }
parallel byCloud.collectEntries { cloud, envs ->
  [(cloud): { envs.collate(3).each { batch ->            // max 3 concurrent per cloud
      parallel batch.collectEntries { e -> [(e.name): { upgradeEnv(e) }] }   // precheck → backup → deploy → postcheck → rollback?
  } }]
}
```
- Dedicated orchestrator tooling considered for scale (Argo Workflows, Spinnaker, custom controller); Jenkins is fine up to tens/low-hundreds of envs with disciplined concurrency.

### Phase 7 – Observability, inventory & compliance for the fleet
- **Fleet inventory** (Backstage catalog / DB + Grafana): customer, cloud, region, version, channel, last upgrade, health, drift status, certificate expiry, cost, compliance state.
- Telemetry: OTel Collector in each env → local Prometheus/Loki retention; **opt-in** central gateway for health-level metrics (scrubbed, no customer PII), Dynatrace per-env tenant/management zone where contractually allowed.
- Drift detection: nightly `terraform plan -detailed-exitcode` per env + ArgoCD self-heal; alerts to owning team; customer-initiated changes flagged.
- Compliance: per-cloud policy baselines (SCP/Azure Policy/Org Policy where the customer permits, else Kyverno + scanning), SBOM per version available to customers, release notes + security bulletins, evidence packs for customer audits.

### Phase 8 – Cost, lifecycle & offboarding
- Mandatory tags/labels → cost per customer per cloud (cloud billing exports normalised to FOCUS); budgets/alerts; non-prod/demo envs scheduled shutdown; right-sizing per tier from telemetry.
- **Offboarding workflow**: approval → final backup/export to customer → revoke access → `terraform destroy` with `prevent_destroy` toggled via workflow → deletion evidence/certificate → archive state/records.

### Phase 9 – Bringing the acquired Azure DevOps team onto the model
- Don't rewrite on day 1. Define a **pipeline contract** (stages, artifact formats, required checks, signing, SBOM, naming) implemented as **shared templates** in each CI tool (Jenkins shared library, GitHub Actions reusable workflows, Azure DevOps YAML templates). All feed the **same registry and fleet repo**.
- Migrate incrementally by value; consolidate tools only when benefits justify (cost of migration vs ongoing duplicate maintenance).

## 5.5 Issues faced during implementation & fixes

| # | Issue / symptom | Root cause | How diagnosed | Fix |
|---|---|---|---|---|
| 1 | **Single Terraform config for all clouds became unmanageable; provider errors** | Providers can't be selected dynamically per resource; all provider creds needed even for unused clouds | Plan failures asking for Azure/GCP credentials in an AWS deploy | **Per-cloud stacks** with contract modules; pipeline selects stack from manifest; Terragrunt/templating for tfvars; one provider config per stack |
| 2 | **Delivery role permissions kept failing in customer accounts** (AccessDenied / missing actions / SCPs, Azure Policy denials) | Role too narrow or blocked by customer guardrails (SCP/Azure Policy/Org Policy) | Cloud audit logs (CloudTrail/Activity Log/Audit Logs), apply errors | Permission set generated from modules and published as versioned onboarding template, **pre-flight permission check** (dry-run/`simulate`, policy-simulator, `az` what-if) before provisioning, customer guardrail questionnaire, sandbox validation per cloud |
| 3 | **Customer-specific hacks created snowflakes / version skew** | Sales promised custom changes; forks of values/code | Fleet diff report vs baseline | Layered config + reviewed minimal overrides, **no code forks** (feature flags instead), drift detection, upgrade SLA tied to contract (N-1), exception registry with expiry |
| 4 | **Upgrade failed in customer window** (long DB migration, lock timeouts) | Migrations tested on small data; no capacity check | Migration job logs, DB locks | Expand/contract migrations, migration time estimation on **anonymised prod-sized data**, pre-checks, pre-upgrade snapshot, auto-rollback, online/batched migrations, window sized per tier |
| 5 | **Restricted/air-gapped customer couldn't pull images or verify signatures** | No outbound registry access; keyless cosign needs transparency log/Fulcio | Admission denies, pull timeouts | **Offline bundle** with digests/signatures/public key, key-based (KMS) signing, customer-side mirror import runbook, version/digest manifest, checksum verification |
| 6 | **Cloud API throttling/quota errors in parallel provisioning** (ARM 429s, GCP quota, AWS service limits) | Too many concurrent applies in the same subscription/region | Terraform errors, cloud quota pages | Quota **pre-flight** (vCPU, IPs, LB), concurrency limits per cloud/region, retries/backoff, lower `-parallelism`, request quota in onboarding checklist |
| 7 | **Same Helm chart behaved differently across clouds** (LB idle timeout, storage class, ingress annotations, identity annotation) | Provider defaults leak into app | Env-specific incidents | Cloud values layer (`values/cloud-<cloud>.yaml`), parity contract & conformance/smoke tests in the factory test, explicit timeouts, Gateway API |
| 8 | **DNS & certificate issuance failed at customers** (customer-managed DNS, private zones, CAA, proxies) | Different DNS ownership models | cert-manager challenge failures | Support patterns: delegated subdomain zone, customer-provided cert, private CA; cert-manager issuer per pattern; DNS/TLS prerequisite checks in pre-flight; expiry monitoring |
| 9 | **Telemetry egress blocked or raised privacy concerns** | Customer firewall/DPAs | No data from some envs | Local-first retention, **opt-in** central health metrics only, PII scrubbing in OTel gateway, documented data flows, customer-hosted dashboards option, support bundles on demand |
| 10 | **Terraform state sprawl and access-control risk** (hundreds of states, cross-customer exposure) | One bucket/role for all | Security review | Per-customer prefix + IAM/KMS isolation, separate states per layer, pipeline roles scoped per customer, state access audited, state in customer account if contract requires |
| 11 | **Jenkins queue saturated during fleet upgrades** | Fan-out of dozens of envs × stages | Queue-time metrics | Orchestrator with batching and per-cloud concurrency, dedicated agent pool per cloud, rings, off-peak scheduling; moved heavy orchestration to Argo Workflows for the larger fleet |
| 12 | **Credential sprawl across 3 clouds** | Early prototypes used service principals/keys | Secret scan, audit | OIDC/WIF only, claim-scoped trust, short TTL, no keys in CI, rotation of legacy creds, audit dashboards |
| 13 | **Acquired team's Azure DevOps pipelines incompatible/duplicated** | Different standards & tools | Inventory of pipelines | Pipeline contract + shared templates per tool, common registry/fleet repo, phased migration, avoid big-bang rewrite |
| 14 | **Postgres version/extension differences broke migrations in one cloud** | Managed service feature gaps | Failing migration in Azure env | Baseline version/extension list per cloud in manifest validation, CI migration tests against all three engines (from earlier projects), linter bans non-portable SQL |
| 15 | **Maintenance windows missed or mis-timed (time zones/DST)** | Local times stored ambiguously | Upgrade at wrong time complaint | Store UTC + IANA TZ, pipeline calendar enforcement, customer-facing schedule, freeze periods (customer peak seasons) |
| 16 | **Cost per customer unclear; some envs idle** | Inconsistent tags, no showback | Billing review | Mandatory tags in modules, per-account/subscription/project billing exports (FOCUS), budgets, scheduled shutdown for demo/non-prod, quarterly right-sizing |
| 17 | **Nightly 3-cloud factory tests slow and expensive** | Full provisioning each night | Cost and duration | Tiered testing: module/plan tests per PR, one-cloud rotation nightly, full matrix weekly and on module/provider changes, small SKUs, reaper job for leaked test resources |
| 18 | **Offboarding accident/risk (destroy wrong env, data left behind)** | Manual destroy, no evidence | Process review | Offboarding workflow with approvals, `prevent_destroy` toggled by workflow, backup/export first, revoke access, deletion certificate, retention policy |
| 19 | **Provider/Terraform version drift across customer environments** | Environments last applied with old versions | Plan differences | Pinned versions via lockfile, version recorded in inventory, rolling provider upgrade train with ring testing, state-compat checks |

## 5.6 Results
- New customer environment **~6 weeks → < 1 day** (the rest is customer-side prerequisites); 25+ environments across AWS (14), Azure (8), GCP (4) with one manifest each.
- Release reaches the fleet within ~2 weeks through rings; version skew held to N-1; upgrade first-attempt success 98 %; automatic rollback saved 4 customer upgrades.
- Zero static cloud credentials; customers approve and can revoke the delivery role; security questionnaires answered with SBOM/signature evidence.
- Support effort per environment −50 % (uniformity, inventory, drift alerts); acquired Azure team on the shared pipeline contract within 2 quarters.

## 5.7 Cross-questions & model answers (Project 5)

**Q: Why dedicated per-customer deployments instead of multi-tenant SaaS?** Customer requirements: data residency, isolation/security posture, customer-managed keys, "run in our cloud" contracts. SaaS multi-tenant stays the default; dedicated deployments are a premium tier and must be cheap to operate – that is exactly what the delivery factory achieves.

**Q: How do you keep 25 environments from becoming 25 snowflakes?** One manifest per customer, layered config (global → cloud → tier → minimal overrides), no code forks (feature flags), same artifact digest, GitOps self-heal, drift detection, N-1 support policy, and a review process for overrides with expiry.

**Q: Push vs pull deployment in customer-owned environments?** Pull-based GitOps (ArgoCD inside the environment) needs only outbound access, survives loss of our access, and continuously corrects drift. Terraform (infra) remains push via a short-lived, claim-scoped delivery role. This split satisfies customers' inbound-access restrictions and reduces credential exposure.

**Q: How do you authenticate to three clouds without static keys?** Workload identity federation: the CI job's OIDC token is exchanged for short-lived credentials (AWS `AssumeRoleWithWebIdentity`, Azure federated credentials on an app registration/managed identity, GCP Workload Identity Federation). Trust policies restrict by issuer/subject/audience so only the official pipeline/environment can assume the role.

**Q: Why per-cloud Terraform stacks instead of one module with a cloud variable?** Provider blocks can't be conditionally instantiated per resource in one config and each cloud needs its own provider auth; trying to unify created leaky abstractions. A shared **contract** (inputs/outputs) with per-cloud implementations and per-cloud root stacks keeps code clear and testable; the pipeline picks the stack from the manifest.

**Q: How do you handle upgrades safely at fleet scale?** Rings (internal → canary customers → waves), per-customer windows, pre-checks (health, capacity, backup age, migration compatibility), automated snapshot, health/SLO post-checks, auto-rollback, expand/contract migrations, concurrency limits, kill switch to pause the train, and communication (release notes, status).

**Q: How do you distribute artifacts to restricted customers?** Registry replication by digest for normal cases; for restricted sites a signed offline bundle (images, charts, SBOMs, signatures, checksums, public key) with import and offline verification runbooks. Admission policy enforces signature verification regardless of delivery route.

**Q: How do you test across three clouds without huge cost?** Tiered pyramid: static checks and plans per PR on all stacks; module tests on one rotating cloud nightly; full provision→deploy→e2e→destroy matrix weekly and on provider/module changes; small SKUs; automatic cleanup/reaper; upgrade tests (N-1 → N) with representative data.

**Q: How do you provide visibility across the fleet?** A fleet inventory (catalog/DB + Grafana) fed by pipeline results, ArgoCD status, drift jobs and health metrics: version, channel, cloud, region, health, last upgrade, drift, cert expiry, cost, compliance. Alerts for skew > N-1, failed upgrades, drift, expiring creds/certs.

**Q: How do you handle customer-specific requirements?** Absorb into configurable features behind flags and the manifest schema; allow limited overrides via reviewed PRs; reject forks; if truly bespoke, treat as a product backlog item. This protects the upgrade train.

**Q: How do you manage Terraform state securely at this scale?** Separate state per customer/layer, per-customer prefix and IAM, KMS encryption (per-customer key where required), locking, versioning, audit logs, pipeline roles scoped per customer, no human write access, and state in the customer's account if contractually needed.

**Q: Jenkins vs GitHub Actions vs Azure DevOps – how did you reconcile?** Defined a **pipeline contract** (stages, artifacts, security checks, signing, SBOM) and implemented it as reusable templates in each tool, with a shared registry and fleet repo, so outputs are identical regardless of tool. Consolidation is a later, cost-driven decision, not a prerequisite.

**Q: What would you do differently?** Define the supported matrix and permission model earlier with sales/customer success, build the fleet inventory first, automate pre-flight permission/quota checks sooner, and invest earlier in upgrade tests on prod-sized data.

**Q: When would you NOT offer dedicated multi-cloud deployments?** If revenue doesn't justify the operational cost, the team can't maintain the factory tests/support matrix, or customers' needs can be met by region-pinned multi-tenant SaaS. Limit clouds/regions/tiers; every new combination has a real cost.

---

# Common cross-questions across all 5 DevOps projects

**Q: What was YOUR role?** Use ownership verbs: "I designed the pipeline architecture and shared library, wrote the Terraform modules and Packer/Ansible roles, led the VM→EKS cutover plan and rollback, implemented Vault/ESO and the image-signing gates, and trained teams."

**Q: Hardest problem you solved?** Pick one with a story: *import plans wanting to recreate prod DB* (Project 3), *JVM OOM/throttling and 502s during cutover* (Project 2), *flaky tests and shared-library blast radius* (Project 1), *Vault quorum loss* (Project 4). Structure: symptom → hypothesis → evidence → fix → prevention.

**Q: How do you decide what to automate first?** Value stream mapping: where is the biggest wait/risk/toil? Automate the high-frequency, high-risk, error-prone steps; measure before/after; avoid automating a broken process.

**Q: How do you handle resistance to change?** Understand the reason (fear of slowdown/blame/extra work), start with pilot teams and quick wins, make the new way easier than the old, provide docs/training/office hours, share metrics, keep escape hatches with audit, leadership sponsorship.

**Q: How do you balance speed and safety?** Automation makes safety cheap: small batches, fast tests, gates tuned to risk, progressive delivery, feature flags, quick rollback, observability. Safety comes from system design, not from slowing down.

**Q: Rollback strategy across all projects?** Immutable artifacts by digest, GitOps revert, weighted traffic back to legacy, Helm rollback, Terraform previous module version/state restore, backward-compatible DB changes (expand/contract), feature flags.

**Q: How do you monitor DevOps/CI health and delivery performance?** DORA metrics, CI SLOs (queue time, success rate, duration), pipeline failure categories, cost per build, flaky rate, vulnerability SLA, drift counts, change failure and rollback rates; dashboards in Grafana, deployment markers in Dynatrace.

**Q: Multi-cloud awareness?** Same principles across clouds: OIDC identity, registries (ECR/ACR/GAR), IaC modules per provider with common interface, Kubernetes as common runtime, CI runners anywhere. Know equivalents: Azure DevOps/GitHub Actions, Key Vault, AKS; GCP Cloud Build/Artifact Registry/GKE; and be honest about depth.

**Q: Docker deep-dive questions to expect?** Image layers and caching, multi-stage builds, `CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, minimising size, non-root, secrets with BuildKit `--mount=type=secret`, `.dockerignore`, healthchecks, networking modes, volumes vs bind mounts, container vs VM, namespaces/cgroups, containerd vs Docker (K8s removed dockershim), `crictl`.

**Q: Kubernetes troubleshooting you must know cold?** `describe`/events, logs (`--previous`), `top`, Pending (resources/taints/PVC/quotas), CrashLoopBackOff (exit codes, probes, config), ImagePullBackOff (auth/rate limits/tags), OOMKilled (137), readiness failures, DNS, NetworkPolicy, rollout status/undo, node pressure, PDB blocking drains.

---

# How to present these in an interview

1. **Start with the business pain and a number** ("45-min builds, 22 % change failure rate, 12 h to build a node").
2. **State the principle** you followed (pipeline-as-code, build once deploy many, immutable infra, shift-left, least privilege).
3. **Draw the architecture in 5–6 boxes** and justify each choice and the alternative you rejected.
4. **Tell 2–3 issues per project in detail** (symptom → diagnosis → fix → prevention) – this is the proof of hands-on depth.
5. **Close with measurable results and what you'd improve.**
6. If you didn't own a piece: "My team did X; I owned Y; here's how X worked." Honest + clear beats bluffing.

> Reminder: adapt numbers to your real experience, and remove any tool you can't explain in depth. For every tool you name (Jenkins, Terraform, Packer, Ansible, Vault, Kyverno, Trivy, Cosign…) be ready for: *why this one, how it works, what failed, what you'd change.*
