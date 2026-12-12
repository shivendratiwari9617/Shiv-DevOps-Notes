# DevOps Engineering Rapid-Fire Interview Questions – In-Depth Technical, 1–2 Line Answers (Product-Company Mindset)

> How to use: read the question, answer in 1–2 lines, then check. Covers hands-on depth: Git, Jenkins/CI-CD, Docker, Kubernetes & Helm, Terraform, Ansible/Packer, cloud, scripting, DevSecOps, release engineering and scenarios.
>
> Product-company lens for every answer: **speed AND safety.** Talk about **lead time, deployment frequency, change failure rate, rollback speed, developer experience, security by default, and cost.** Automation should shorten the path from commit to customer without raising risk.

---

## 0. Facts & numbers to memorise

| Item | Value |
|---|---|
| DORA | Deployment frequency · lead time for changes · change failure rate · time to restore |
| Docker | `ENTRYPOINT` = fixed executable; `CMD` = default args (overridable) · exec form `["a","b"]` gets signals, shell form does not (as PID 1) |
| Git reset modes | `--soft` keep index+working tree · `--mixed` (default) reset index · `--hard` reset everything |
| Maven lifecycle | validate → compile → test → package → verify → install → deploy |
| Terraform variable precedence (low → high) | defaults < env `TF_VAR_*` < `terraform.tfvars` < `*.auto.tfvars` < `-var-file` / `-var` |
| Terraform `plan -detailed-exitcode` | 0 no change · 1 error · 2 changes |
| Cron fields | `min hour day-of-month month day-of-week` |
| chmod | r=4 w=2 x=1 (755 = rwxr-xr-x; 644 = rw-r--r--) |
| Common ports | 22 SSH · 53 DNS · 80/443 HTTP/S · 5432 Postgres · 3306 MySQL · 6379 Redis · 6443 K8s API · 2379 etcd · 10250 kubelet · 9090 Prometheus · 3000 Grafana · 8080 Jenkins · 50000 Jenkins inbound agents |
| HTTP | 401 unauthenticated · 403 forbidden · 404 not found · 429 rate limited · 502/503/504 upstream bad/unavailable/timeout |
| K8s exit codes | 137 SIGKILL/OOM · 143 SIGTERM · 1 app error · 139 segfault |
| Semantic versioning | MAJOR.MINOR.PATCH (breaking.feature.fix) |

---

## 1. DevOps fundamentals & metrics

1. **What is DevOps?** A culture plus practices and automation so one team builds, ships and runs software with fast feedback – not a job title or a tool.
2. **CALMS?** Culture, Automation, Lean, Measurement, Sharing.
3. **CI vs continuous delivery vs continuous deployment?** Integrate/build/test often; always releasable with manual approval to prod; automatically released to prod after gates.
4. **DORA metrics – why?** They measure delivery speed and stability together; elite teams deploy on demand with low failure rate and quick recovery. *Product lens:* proves speed and safety aren't a trade-off.
5. **Lead time for changes?** Time from commit to running in production; shorten with small batches, fast CI and automated promotion.
6. **Change failure rate – how reduce?** Smaller changes, better tests, canary/feature flags, fast rollback, production-like environments.
7. **Shift-left?** Move testing, security and policy checks earlier (pre-commit/PR) where fixes are cheap.
8. **Build once, deploy many?** Build one immutable artifact (image digest) and promote it across environments; only config differs.
9. **Immutable infrastructure?** Replace servers/containers with new versions instead of patching in place – reproducible and easy to roll back.
10. **Infrastructure as Code benefits?** Reviewable, repeatable, versioned, auditable infra; enables DR rebuilds and environment parity.
11. **What is toil and how do you cut it?** Repetitive manual work; automate by frequency × pain, measure hours saved.
12. **How do you decide what to automate first?** Value-stream map: biggest wait/risk/error source, high frequency, clear success criteria.
13. **DevOps vs SRE vs platform engineering?** DevOps = delivery culture/automation; SRE = reliability via SLOs/error budgets; platform = productised self-service capabilities.
14. **"Works on my machine" fix?** Containers/devcontainers, pinned dependencies, IaC-defined environments, same image from dev to prod.

## 2. Git & branching

15. **Merge vs rebase?** Merge preserves history with a merge commit; rebase replays commits for linear history – never rebase shared/public branches.
16. **Trunk-based vs GitFlow?** Trunk-based = short-lived branches, frequent merges, feature flags (best for SaaS CI/CD); GitFlow = long-lived branches for versioned releases.
17. **`reset` vs `revert`?** `reset` moves history (rewrites; avoid on pushed commits); `revert` adds a new commit that undoes a change (safe for shared branches).
18. **`reset --soft/--mixed/--hard`?** Keep changes staged / keep changes unstaged / discard changes.
19. **`cherry-pick`?** Apply a specific commit onto the current branch – used for hotfix backports.
20. **`git stash`?** Temporarily shelves uncommitted changes to switch context.
21. **`reflog` use?** Recovery tool: shows where HEAD has been, so you can restore lost commits after bad reset/rebase.
22. **`git bisect`?** Binary search over commits to find the one that introduced a bug.
23. **Squash merge pros/cons?** Clean single commit per PR, but loses granular history and complicates later cherry-picking.
24. **Detached HEAD?** HEAD points to a commit not a branch; create a branch before committing or work is easy to lose.
25. **Annotated vs lightweight tags?** Annotated store metadata/message/signature (use for releases); lightweight are just pointers.
26. **`--force-with-lease`?** Safer force-push: fails if the remote changed since you last fetched.
27. **Secret committed – what do you do?** Rotate/revoke first, then purge history (`git filter-repo`), add pre-commit/push protection; history cleanup alone isn't enough.
28. **Branch protection rules?** Required reviews, status checks, signed commits, no force-push, CODEOWNERS – enforce quality and auditability.
29. **Conventional commits benefit?** Structured messages enable automated versioning/changelogs.
30. **Monorepo vs polyrepo?** Monorepo = atomic changes/visibility but needs tooling for scale; polyrepo = clear ownership/permissions but cross-repo coordination.
31. **Pre-commit hooks?** Local checks (lint, gitleaks, formatting) before commit; also repeat in CI because hooks can be bypassed.
32. **Resolve conflicts cleanly?** Rebase frequently on main, keep PRs small, communicate on shared files, use merge tools and tests after resolution.

## 3. CI/CD concepts & pipeline design

33. **Anatomy of a good pipeline?** Build → unit tests → static analysis/security → package → publish → deploy dev → integration/smoke → promote; fast fail-first ordering.
34. **How fast should CI be?** PR feedback under ~10 minutes; use caching, parallelism, test sharding, incremental builds.
35. **Pipeline-as-code benefits?** Versioned, reviewable, reusable, restorable; no snowflake UI jobs.
36. **Artifact repository role?** Stores immutable build outputs (images, packages) with retention, scanning, promotion and provenance.
37. **Artifact promotion vs rebuild?** Promote the same artifact through environments; rebuilding risks different binaries in prod.
38. **Blue/green vs canary vs rolling?** Blue/green = instant switch (2× capacity); canary = small percentage with metric analysis; rolling = gradual replace with mixed versions.
39. **Feature flags – why?** Separate deploy from release, instant kill switch, gradual rollout; remove stale flags.
40. **Safe DB migrations in CD?** Expand/contract, backward-compatible schema, run as a controlled step, backups, never destructive in the same release.
41. **How do you do rollbacks?** Redeploy previous artifact/digest, Helm/Argo rollback, traffic switch; design backward-compatible data changes.
42. **Environment promotion gates?** Automated tests, security scans, SLO checks, approvals only where risk demands.
43. **Test pyramid?** Many fast unit tests, fewer integration, few end-to-end; plus contract and smoke tests post-deploy.
44. **Contract tests – purpose?** Verify service interface compatibility between consumer/provider without full e2e (e.g., Pact).
45. **Flaky tests – approach?** Detect, quarantine with an owner, fix root cause (state, time, async, external calls); don't silently retry.
46. **Quality gates?** Fail builds on coverage/new-code issues, critical vulnerabilities, license violations – prefer gating new code to avoid legacy backlash.
47. **How do you version releases?** Semantic versioning, tags from CI, changelog generated from commits, immutable artifacts tagged by commit SHA.
48. **Hotfix process?** Branch from the release tag/main, minimal change, full pipeline (fast lane), canary, then merge back; audited break-glass only if truly needed.
49. **GitOps vs traditional CD?** GitOps pulls desired state from Git with continuous reconciliation and drift correction; traditional pushes from CI with cluster credentials.
50. **How do you secure a pipeline?** Least-privilege/OIDC creds, ephemeral agents, no secrets in logs, protected branches, pinned/trusted dependencies, signed artifacts.

## 4. Jenkins (in depth)

51. **Declarative vs scripted?** Declarative = structured `pipeline {}` with validation; scripted = free Groovy; use declarative plus shared library for logic.
52. **Controller vs agent?** Controller schedules/orchestrates; agents run builds. Keep controller executors at 0 and use ephemeral agents.
53. **Why ephemeral Kubernetes agents?** Clean reproducible environments, elastic scale, no snowflakes, better isolation and cost.
54. **Shared library?** Reusable Groovy loaded via `@Library('lib@v3')`: `vars/` global steps, `src/` classes, `resources/` files; version and test it.
55. **JCasC?** Jenkins Configuration as Code – define system config in YAML so the controller is reproducible.
56. **Webhook vs poll SCM?** Webhooks trigger instantly and cheaply; polling wastes resources and adds delay.
57. **Multibranch pipeline?** Auto-discovers branches/PRs and creates pipelines from each Jenkinsfile.
58. **Credentials handling?** Credentials store + `withCredentials`/`credentials()` binding with masking; prefer Vault/OIDC short-lived creds; scope by folder.
59. **`stash`/`unstash` vs archive?** Stash passes files between stages/agents in the same run; archive keeps artifacts after the build.
60. **`parallel` stages?** Run branches concurrently; mind executor capacity and resource contention.
61. **`when` conditions?** Run stages conditionally (branch, tag, changeset, expression) – e.g., build only changed monorepo paths.
62. **`post` section?** `always/success/failure/unstable/cleanup` blocks for notifications, test report publishing and cleanup.
63. **`input` step?** Pauses for human approval; wrap with timeout and avoid holding an executor (use `agent none`).
64. **Pipeline survives controller restart?** Pipeline state is durable via CPS; keep steps short, avoid non-serialisable objects (`@NonCPS` only for pure helpers).
65. **Build stuck in queue – causes?** No free executors, label mismatch, offline agents, quiet-down mode, throttle/lock waiting.
66. **Jenkins slow – triage?** Controller heap/GC, too many builds/history, heavy plugins, builds on controller, disk I/O, queue time vs build time.
67. **Plugin management?** Pin versions in `plugins.txt`, test upgrades in staging, image-based rollbacks, remove unused plugins.
68. **Jenkins backup/DR?** Back up `JENKINS_HOME` (or rely on JCasC + job-as-code), store in S3/object storage, test restore.
69. **Security hardening?** SSO + RBAC, no builds on controller, agent-to-controller restrictions, script approval/sandbox, trusted Jenkinsfile for PRs from forks.
70. **How do you avoid concurrent deploy conflicts?** `disableConcurrentBuilds`, `lock` resources or environment-level gating.
71. **Handling long-running builds/timeouts?** `timeout`, `retry` only for infra flakiness, split into stages, async deployments with status checks.
72. **Jenkins vs GitHub Actions/GitLab CI/Azure DevOps?** Jenkins = flexible, self-hosted, high ops burden; others = SCM-integrated, managed runners, YAML; choose by team skills/cost and keep concepts portable.
73. **Agent connection types?** Inbound (JNLP/WebSocket) from agent to controller, or SSH from controller; Kubernetes plugin uses inbound agents.

## 5. Build tools & dependencies

74. **Maven lifecycle?** validate, compile, test, package, verify, install, deploy – each phase runs prior ones.
75. **SNAPSHOT vs release versions?** SNAPSHOT is mutable/in-development; release versions are immutable – deploy only releases to prod.
76. **Dependency conflicts – debug?** `mvn dependency:tree`, exclusions, dependencyManagement/BOM to align versions.
77. **`npm ci` vs `npm install`?** `ci` installs exactly from the lockfile (clean, reproducible, faster for CI); `install` may update the lockfile.
78. **Why lockfiles?** Reproducible builds and protection against surprise dependency changes/supply-chain attacks.
79. **Dependency proxy (Nexus/Artifactory)?** Caches upstream packages, avoids rate limits/outages, adds scanning and control.
80. **Reproducible builds?** Same inputs → same output: pinned toolchains/dependencies, no timestamps/network fetches at build time.
81. **Speed up Java builds?** Dependency/build cache, parallel modules (`-T`), skip redundant steps, incremental compilation, test sharding.

## 6. Docker (in depth)

82. **Image vs container?** Image = immutable layered template; container = running instance with a writable layer, namespaces and cgroups.
83. **How do layers/caching work?** Each instruction creates a layer; cache invalidates from the first changed instruction downward – order stable (deps) before volatile (source).
84. **Multi-stage builds?** Build in a fat stage, copy artifacts into a slim runtime stage – smaller, safer images.
85. **`CMD` vs `ENTRYPOINT`?** ENTRYPOINT defines the executable; CMD gives default arguments that `docker run` args can override.
86. **Exec vs shell form?** Exec form runs the process as PID 1 and receives signals (graceful shutdown); shell form wraps in `sh -c` and may not forward SIGTERM.
87. **`COPY` vs `ADD`?** Prefer `COPY`; `ADD` also fetches URLs and auto-extracts archives, which can surprise.
88. **`ARG` vs `ENV`?** ARG is build-time only; ENV persists in the image/runtime – never put secrets in either.
89. **Pass secrets at build time?** BuildKit `--mount=type=secret` (not in layers/history); avoid `ARG` secrets.
90. **Reduce image size?** Slim/distroless base, multi-stage, remove build tools/caches, `.dockerignore`, combine related RUN steps.
91. **Why run as non-root?** Limits damage from container escape/vulns; set `USER` and use read-only root FS where possible.
92. **Volumes vs bind mounts vs tmpfs?** Volumes = Docker-managed persistent data; bind = host path; tmpfs = memory only (ephemeral/secrets).
93. **Docker networking modes?** bridge (default), host (shares host network), none, overlay (multi-host), macvlan.
94. **Container resource limits?** `--memory`, `--cpus`; exceeding memory → OOM kill (exit 137); CPU is throttled.
95. **Container keeps restarting – debug?** `docker logs`, exit code, `inspect`, entrypoint/args, missing env/config, healthcheck, OOM.
96. **`docker stop` vs `kill`?** Stop sends SIGTERM then SIGKILL after timeout; kill sends SIGKILL (or chosen signal) immediately.
97. **Image tags vs digests?** Tags are mutable pointers; digests (`sha256`) are immutable – deploy by digest in prod.
98. **HEALTHCHECK purpose?** Lets Docker mark a container healthy/unhealthy; in Kubernetes use probes instead.
99. **Docker daemon vs containerd vs runc?** Docker uses containerd which uses runc (OCI runtime); Kubernetes talks to containerd via CRI.
100. **Why avoid Docker-in-Docker/socket mount in CI?** Privileged/root-equivalent on the host; use Kaniko/BuildKit/Buildah rootless.
101. **Multi-arch images?** `docker buildx` builds for amd64/arm64 and publishes a manifest list.
102. **Image scanning – when?** In CI (fail on critical fixable), in registry on push, and continuously for newly disclosed CVEs.
103. **Dangling images/cleanup?** `docker system prune`/image GC in CI hosts; for nodes, kubelet image GC thresholds.
104. **Layer cache in CI with ephemeral agents?** Use registry cache (`--cache-from/--cache-to` or Kaniko `--cache-repo`) since local cache doesn't persist.
105. **Container logging?** Log to stdout/stderr; the runtime/agent ships them (Fluent Bit, Promtail, Dynatrace) – avoid log files in containers.

## 7. Kubernetes for DevOps engineers

106. **Deployment rollout mechanics?** Creates a new ReplicaSet and scales it up/old down per `maxSurge`/`maxUnavailable`; `kubectl rollout undo` reverts.
107. **Zero-downtime deploy checklist?** Readiness probe, `maxUnavailable: 0`, preStop sleep + graceful shutdown, PDB, enough replicas, topology spread.
108. **Liveness vs readiness vs startup?** Restart hung container / gate traffic / allow slow start; never check external dependencies in liveness.
109. **Requests vs limits?** Scheduling/guaranteed share vs hard cap; CPU throttled, memory OOM-killed.
110. **CrashLoopBackOff debugging?** `describe` (exit code, events), `logs --previous`, probes, config/secrets, resources.
111. **ImagePullBackOff?** Wrong tag, registry auth/imagePullSecret, rate limit, network/NAT, missing arch.
112. **Pod Pending?** Insufficient resources, taints/affinity, unbound PVC, quotas, IP exhaustion – read scheduler events.
113. **ConfigMap vs Secret?** Both inject config; Secrets are base64 (not encrypted by default) – use encryption at rest and external secret managers.
114. **How do config changes roll out?** Env vars need pod restart; mounted files update eventually; use checksum annotations or Reloader to trigger rollouts.
115. **Helm basics?** Package manager with templates + values; `helm upgrade --install --atomic --wait` for safe releases.
116. **Helm values precedence?** Chart `values.yaml` < `-f` files (later wins) < `--set`; keep per-env values files in Git.
117. **Helm hooks?** pre/post-install/upgrade/delete Jobs (migrations, tests); beware failures blocking releases.
118. **`helm template` vs `helm diff`?** Render manifests locally / preview changes against the live release (plugin) – both belong in CI.
119. **How does Helm track releases?** As Secrets in the namespace with revision history; `helm rollback` restores a prior revision.
120. **Kustomize vs Helm?** Kustomize patches plain YAML via overlays; Helm templates packages – often combined with GitOps.
121. **HPA basics?** Scales replicas on metrics (CPU/memory/custom); needs requests set and a metrics source; mind stabilization windows.
122. **Ingress vs Service types?** Service exposes pods (ClusterIP/NodePort/LB); Ingress/Gateway does L7 routing and TLS to Services.
123. **Namespaces and RBAC for CI?** Deploy with a ServiceAccount scoped to a namespace (least privilege), no cluster-admin in pipelines.
124. **kubectl tricks?** `--dry-run=client -o yaml`, `diff`, `-o jsonpath`, `rollout status`, `top`, `port-forward`, `exec`, `get events --sort-by`.
125. **Debug a pod with no shell?** `kubectl debug` with an ephemeral container (netshoot) targeting the pod.
126. **Rolling update stuck?** New pods failing readiness, quota/capacity, image pull, PDB/anti-affinity conflicts; check `rollout status` and events, then rollback.
127. **CronJob gotchas?** Overlap (`concurrencyPolicy: Forbid`), missed runs, history limits, timezone, idempotent jobs.
128. **StatefulSet vs Deployment?** Stable identity/storage for stateful apps vs interchangeable stateless pods.
129. **PV/PVC and zonal storage?** Volumes are often AZ-bound; use `WaitForFirstConsumer` so the pod and volume land in the same zone.
130. **Secrets in CI/CD to K8s?** External Secrets/Vault/Sealed Secrets/SOPS – avoid plain secrets in Git or Helm values.
131. **What does `kubectl apply` do vs `replace`?** `apply` does a three-way merge declaratively; `replace` overwrites; server-side apply tracks field ownership.
132. **Namespace stuck Terminating?** Leftover resources/finalizers or broken API services/webhooks – fix cause rather than force-patching.

## 8. Terraform (in depth)

133. **What is state and why protect it?** Maps config to real resources and may contain secrets – use remote encrypted backend with locking and restricted access.
134. **`plan` vs `apply`?** Plan shows diff; apply executes (ideally the saved plan from CI); never apply unreviewed plans to prod.
135. **`count` vs `for_each`?** `count` is index-based (shifts on removal); `for_each` uses stable keys – prefer it for collections.
136. **Variable precedence?** Defaults < env vars < `terraform.tfvars` < `*.auto.tfvars` < `-var-file`/`-var`.
137. **`data` vs `resource`?** `resource` creates/manages; `data` reads existing information.
138. **Modules – best practices?** Small interfaces, secure defaults, version-pin (semver), document and test; avoid mega-modules.
139. **Remote state data source use?** Read outputs of another state (layering); prefer SSM/params to reduce tight coupling.
140. **Drift?** Real infra differs from state/config; detect via scheduled `plan -detailed-exitcode`, fix by reapplying or updating code.
141. **`import` workflow?** `import` block (+ `-generate-config-out`), refactor to modules, reach zero-diff, protect stateful resources.
142. **`moved` block?** Refactor resource addresses without recreation.
143. **`lifecycle` meta-arguments?** `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`.
144. **Force recreate a resource?** `terraform apply -replace=ADDRESS` (replaces deprecated `taint`).
145. **State lock error?** Another run holds the lock (DynamoDB/blob lease/native lockfile); confirm nothing is running, then `force-unlock`.
146. **Why avoid provisioners?** Last-resort, imperative, not tracked in state; prefer images/user-data/config management.
147. **`dynamic` blocks?** Generate repeated nested blocks from collections – use sparingly for readability.
148. **Sensitive values?** `sensitive = true` hides output but state still contains them; use secret managers and encrypted state.
149. **Workspaces?** Multiple state instances per config; for prod/non-prod separation prefer separate directories/states and IAM.
150. **Provider and version pinning?** `required_providers` + `.terraform.lock.hcl` + `required_version` so every engineer/CI uses the same versions.
151. **Plan wants to destroy/recreate a DB?** Stop and inspect "forces replacement" cause; fix code/`ignore_changes`/`moved`; add `prevent_destroy`.
152. **Testing Terraform?** `fmt/validate`, tflint, Checkov/OPA, `terraform test`/Terratest in sandbox, Infracost.
153. **Terraform in CI?** PR → plan comment → approval → saved-plan apply with OIDC roles, locked state, no local applies.
154. **`terraform destroy` accident prevention?** `prevent_destroy`, protected environments, approval steps, narrow IAM, backups/deletion protection on resources.
155. **Terraform vs CloudFormation/ARM/Bicep/Pulumi?** Terraform = multi-cloud, plan/apply, large ecosystem; others are native or language-based alternatives.
156. **Handle dependencies implicitly vs explicitly?** Reference attributes for implicit ordering; use `depends_on` only when hidden dependencies exist.
157. **State surgery commands?** `state list/show/mv/rm/pull/push`; always back up state first.

## 9. Ansible, Packer & configuration management

158. **Ansible basics?** Agentless (SSH/WinRM/SSM), YAML playbooks, idempotent modules, inventories, roles.
159. **Idempotency?** Running twice yields the same result with no unnecessary changes – use modules not raw `shell`, or `creates`/`changed_when`.
160. **Static vs dynamic inventory?** Static file vs generated from cloud APIs (e.g., `aws_ec2` plugin by tags).
161. **Handlers?** Tasks triggered by `notify` that run once at the end if something changed (e.g., restart service).
162. **Variable precedence?** Many layers; remember role defaults are lowest, extra vars (`-e`) highest.
163. **Ansible Vault?** Encrypts sensitive vars/files; prefer external secret managers in pipelines.
164. **`--check --diff`?** Dry-run showing what would change – use in CI before applying.
165. **Roles and Galaxy?** Reusable structured units (tasks/handlers/templates/defaults) shared via collections/Galaxy; pin versions.
166. **`serial` and `strategy`?** `serial` limits hosts per batch (rolling updates); `strategy: free` lets hosts proceed independently.
167. **Ansible vs Terraform?** Terraform provisions infra with state; Ansible configures OS/software; prefer baking images and replacing instances.
168. **Molecule?** Test framework for roles (converge, idempotence, verify) in containers/VMs.
169. **Packer workflow?** Builder creates a temp instance → provisioners (Ansible/shell) configure → image/AMI produced → tests → publish.
170. **Golden AMI pipeline?** Scheduled/triggered build with hardening, scanning, tagging `approved`, then ASG instance refresh to roll fleets.
171. **Patch management strategy?** Immutable image rebuilds on schedule and for critical CVEs; avoid in-place patching drift.
172. **SSM vs SSH?** SSM Session Manager/Run Command gives audited access without open ports or shared keys.

## 10. Cloud services for DevOps (AWS / Azure / GCP)

173. **AWS CI/CD services?** CodeCommit/CodeBuild/CodePipeline/CodeDeploy (or Jenkins/GitHub Actions with ECR/EKS); Azure: Azure DevOps/Pipelines/ACR/AKS; GCP: Cloud Build/Artifact Registry/GKE.
174. **IAM role vs user in CI?** Roles with short-lived credentials via OIDC; avoid long-lived access keys.
175. **OIDC federation for CI?** CI's OIDC token exchanged for temporary cloud credentials; trust policy matches issuer/subject/audience.
176. **ASG basics?** Maintains instance count via launch template, health checks and scaling policies; instance refresh for rolling AMI updates.
177. **ALB target groups?** Register instances/IPs; health checks gate traffic; weighted target groups enable canary/migration.
178. **Security group vs NACL?** SG stateful/instance-level allow-only; NACL stateless/subnet-level allow+deny.
179. **S3 for artifacts/state?** Versioning, encryption, lifecycle rules, bucket policies, access logs; block public access.
180. **ECR essentials?** Immutable tags, scan on push, lifecycle policies, replication/pull-through cache.
181. **Azure DevOps concepts?** Pipelines (YAML), service connections, variable groups/Key Vault, environments with approvals, self-hosted agents.
182. **GitHub Actions concepts?** Workflows, jobs, runners (hosted/self-hosted), reusable workflows, matrix, caching, environments + OIDC.
183. **GitLab CI concepts?** `.gitlab-ci.yml` stages/jobs, runners, `rules`, `include`, artifacts/cache, environments.
184. **Multi-cloud DevOps principle?** Standardise on portable tooling (Terraform, K8s, OIDC, OTel) and contract-based modules; use native services behind interfaces.
185. **Cost awareness for DevOps?** Tag everything, schedule non-prod shutdown, Spot for CI, lifecycle policies on artifacts/logs, Infracost in PRs.
186. **VPC basics for pipelines?** Private subnets, NAT/VPC endpoints for registry/S3 access, SGs scoped to needs, no public build agents.
187. **Blue/green on AWS?** Two target groups behind ALB with weighted switch, or CodeDeploy/Elastic Beanstalk swap.

## 11. Linux, Bash & scripting

188. **Safe bash header?** `set -euo pipefail` (exit on error, unset vars, pipe failures) plus `trap` for cleanup.
189. **Find large files/dirs?** `du -sh * | sort -h`, `find / -type f -size +500M`.
190. **Search logs fast?** `grep -r`, `awk`/`sed`, `journalctl -u`, `jq` for JSON.
191. **Check listening ports/processes?** `ss -tulpn`, `lsof -i`, `ps aux`, `top`/`htop`.
192. **File permissions?** `chmod/chown`, numeric modes, SUID/SGID/sticky bit; least privilege on keys (600).
193. **Cron vs systemd timers?** Cron = simple schedule; timers add logging, dependencies and missed-run handling.
194. **Disk full on a server?** `df -h`, `du`, check logs/Docker/artifacts, `df -i` for inodes, rotate/clean, expand volume.
195. **SSH key best practices?** Per-user keys, passphrases, short-lived certs or SSM; disable password auth/root login.
196. **`xargs` and `find -exec`?** Run commands on lists of files safely; use `-print0 | xargs -0` for odd filenames.
197. **Process stuck/zombie?** Identify parent, signal or fix parent; in containers use a proper init (tini).
198. **Python in DevOps?** boto3/SDKs for automation, `requests` for APIs, `subprocess` carefully, small tools with tests – prefer existing tools over reinventing.
199. **Curl timing debug?** `curl -w` with time_namelookup/connect/starttransfer/total to locate latency.
200. **Log rotation?** `logrotate` or runtime-managed rotation to avoid disks filling.

## 12. Monitoring & logging for DevOps

201. **What to monitor after deploy?** Error rate, latency, saturation, business KPIs, dependency health; compare canary vs baseline.
202. **Deployment markers?** Push deploy events to Grafana/Dynatrace so you can correlate changes with incidents.
203. **Prometheus basics?** Pull-based metrics, PromQL, alert rules + Alertmanager; use `rate()` on counters and histograms for latency.
204. **Alert design rule?** Page on user-visible symptoms; every alert has a runbook and owner.
205. **Centralised logging stack?** Agents (Fluent Bit/Promtail) → Loki/ELK/cloud logging; structured JSON with trace IDs.
206. **Dynatrace value?** OneAgent auto-instrumentation, topology mapping, PurePath traces and AI root cause for faster triage.
207. **CI/CD observability?** Track queue time, build duration, success rate, flaky tests and DORA in Grafana.

## 13. DevSecOps

208. **SAST vs DAST vs SCA?** Static code analysis vs runtime black-box testing vs third-party dependency vulnerability/licence scanning.
209. **Secrets management?** Vault/cloud secret managers + External Secrets; no secrets in Git/images; rotation and audit.
210. **Secret leaked in Git?** Revoke/rotate immediately, check usage logs, purge history, add push protection.
211. **Container security basics?** Minimal base, non-root, scan, sign, admission policy, read-only FS, drop capabilities.
212. **SBOM and signing?** SBOM lists components for fast CVE impact analysis; signing (cosign) proves integrity/provenance enforced at admission.
213. **Policy as code?** Checkov/OPA/Kyverno gates in CI and at admission – consistent, auditable controls.
214. **How avoid slowing devs with security?** Parallel, cached scans, block only new fixable critical/high, clear remediation, exceptions with expiry.
215. **Least privilege for pipelines?** Separate build vs deploy roles, per-environment scoped credentials, OIDC short-lived tokens.
216. **Dependency confusion defence?** Scoped/reserved package names, proxy routing rules, lockfiles with hashes.
217. **Vault basics?** Secrets engines (KV, DB dynamic creds, PKI), auth methods (K8s/OIDC/AppRole), policies, leases/TTL.
218. **Compliance evidence automation?** Pipeline logs, PR approvals, scan reports, signed artifacts and policy dashboards retained as audit evidence.

## 14. Migration & release scenarios

219. **VM → container migration steps?** Assess dependencies, externalise config/sessions/files, containerise, Helm, parity monitoring, shadow traffic, weighted cutover, rollback plan.
220. **Zero-downtime cutover technique?** Run old and new in parallel and shift traffic gradually (weighted target groups/DNS), with automated comparison and instant rollback.
221. **Cloud-to-cloud migration approach?** Wave planning by dependency, landing zone and connectivity first, data replication/CDC, dual-run validation, rollback, then decommission.
222. **JVM in containers pitfalls?** Heap vs memory limit (use `MaxRAMPercentage`), off-heap, CPU throttling, slow startup – tune probes and limits.
223. **Session/state externalisation?** Sessions → Redis, files → object storage, jobs → CronJobs/locks so pods stay stateless.
224. **Database migration in a release?** Backward-compatible expand/contract, run migrations as a gated job, test on prod-sized data, snapshot first.
225. **Environment parity?** Same images/charts/modules across envs with only values differing; IaC-defined environments; ephemeral preview envs.
226. **Release train for many services?** Versioned contracts, backward compatibility, ring-based rollout, automated checks, clear ownership.

## 15. Troubleshooting scenarios ("what do you check first?")

227. **Pipeline fails only intermittently?** Look for flaky tests, shared state, rate limits, resource limits on agents, network/dependency flakiness; compare failing vs passing logs.
228. **Build suddenly slow?** Cache miss/eviction, dependency proxy down, noisy agent node, larger context/tests; check stage timings.
229. **Deploy works in staging, fails in prod?** Config/secret differences, data volume, IAM/network rules, quotas, version skew; diff rendered manifests and env.
230. **Pods crash after deploy?** Rollout status/events, logs --previous, config/secret changes, resource limits, probes; roll back if SLO burning.
231. **502s right after deploy?** Missing readiness/preStop/graceful shutdown, keep-alive vs LB idle timeout, too-low `maxUnavailable` handling.
232. **ImagePullBackOff in prod only?** Registry auth/IRSA, tag not replicated, rate limit, private network/NAT/VPC endpoint.
233. **Terraform plan shows unexpected changes?** Drift, provider version change, ignoring defaults, module upgrade; inspect diff, pin versions, check state.
234. **Terraform state locked/corrupted?** Verify no runs, `force-unlock` carefully; restore previous state version from backend versioning.
235. **Jenkins disk full?** Build history/artifacts/workspaces/docker layers; discard old builds, ephemeral agents, retention policies, monitor PVC.
236. **Secret leaked in console log?** Rotate, scrub logs, enable masking, fix script (`set +x`), add log scanning.
237. **Certificate expired?** Renew and redeploy, then add expiry monitoring and automated renewal (cert-manager/ACME).
238. **Rollback needed but DB changed?** Rely on backward-compatible schema; if destructive change shipped, use flags/PITR – prevention via expand/contract.
239. **Accidental `terraform destroy` or delete?** Stop, restore from backups/state versions, re-apply code; add `prevent_destroy`, approvals and scoped IAM.
240. **Merge conflicts constantly?** PRs too big/long-lived; move to trunk-based, smaller PRs, feature flags, CODEOWNERS for hotspots.
241. **Autoscaling doesn't kick in?** Metrics unavailable, requests not set, max reached, node capacity/quotas, scale-up lag.
242. **Cost spiked?** Cost explorer by tag/service; look for NAT/egress, CI runners left on, logs ingestion, orphaned volumes/LBs, autoscaling runaway.
243. **Pipeline needs a hotfix within minutes?** Fast-lane pipeline (essential tests/scans), canary, rollback ready; document break-glass and review after.
244. **Service healthy but users can't reach it?** Check DNS, LB health checks, SG/NACL, ingress rules, certificate, endpoints/selectors, network policy.

## 16. Behavioural & product-mindset one-liners

245. **How do you balance speed and safety?** Automate guardrails (tests, scans, canary, fast rollback) so small frequent changes are safer than rare big ones.
246. **How do you prove DevOps value to leadership?** Show DORA trends, lead-time reduction, fewer incidents/rollbacks, cost savings and developer-hours saved.
247. **How do you work with developers?** Treat them as customers: reduce friction, provide templates and fast feedback, share ownership of production.
248. **How do you handle resistance to new process?** Understand the pain, pilot with willing teams, make the new way easier, share metrics, keep audited escape hatches.
249. **A deployment caused an outage – what do you do?** Roll back/mitigate first, communicate, then blameless review and add a guardrail (test, gate, flag) so it can't repeat.
250. **Biggest automation win you delivered?** Lead with the metric (build time 45 → 9 min, deploys 4/week → 30/day) and the method (cache, parallelism, standard pipeline).
251. **How do you document?** Docs-as-code next to the pipelines/modules, runbooks tested in game days, examples over prose.
252. **How do you stay current?** Read release notes/postmortems, run sandbox experiments, share learnings, but adopt tools only for a measured need.
253. **How do you prioritise competing requests?** Impact on lead time/risk/customers ÷ effort; be transparent, timebox, say no with alternatives.
254. **What does "ownership" mean to you?** I own the outcome end-to-end: build, deploy, monitor, fix and improve – not just my task.
255. **How do you handle on-call stress?** Clear runbooks, alert quality, shared rota, post-incident fixes into backlog, speak up on burnout.

---

## 17. Multi-cloud (DevOps view) – IaC, pipelines, registries, migration across AWS / Azure / GCP

256. **How do you structure Terraform for three clouds?** Contract modules (same inputs/outputs) with per-cloud implementations and per-cloud root stacks; the pipeline selects the stack – don't force one giant "cloud=var" module.
257. **Why can't one config choose providers dynamically?** Provider blocks aren't conditional per resource and each needs its own auth, so use separate stacks (or Terragrunt/templating) rather than `count` hacks.
258. **How does CI authenticate to three clouds without keys?** OIDC federation: AWS `AssumeRoleWithWebIdentity`, Azure federated credentials on an app registration/managed identity, GCP Workload Identity Federation – trust scoped by issuer/subject/audience.
259. **Where do you keep Terraform state per cloud?** S3 (native lockfile or DynamoDB), Azure Blob (lease locking), GCS (native locking) – per component/env, encrypted, restricted, no cross-cloud state dependency.
260. **How do you distribute images across clouds?** Build once → replicate by digest to ECR/ACR/Artifact Registry (`crane copy`, `cosign copy` for signatures/SBOM); runtime pulls from the local registry.
261. **Pipeline for three clouds with different CI tools?** Define a pipeline contract (stages, checks, signing, SBOM, naming) implemented as shared templates (Jenkins library, GitHub Actions reusable workflows, Azure DevOps templates) feeding one registry/fleet repo.
262. **Kubernetes differences across EKS/AKS/GKE that bite deploys?** LB annotations/idle timeouts, StorageClass/zonal disks, ingress classes, identity annotations, CNI/IP model – isolate in a per-cloud values layer.
263. **Helm values layering for multi-cloud?** `global` → `cloud-<name>` → `tier-<size>` → customer/team overrides, all in Git; overrides reviewed and minimal.
264. **How do pods get registry access per cloud?** ECR via node/IRSA roles, ACR via `az aks update --attach-acr` or workload identity, Artifact Registry via GKE Workload Identity/node SA.
265. **Secrets across clouds?** Secrets Manager / Key Vault / Secret Manager behind External Secrets Operator so manifests are identical; apps never use cloud SDKs for secrets.
266. **Service mapping cheat-sheet – storage/DB/queue?** S3 = Blob = GCS; RDS/Aurora = Azure DB for PostgreSQL = Cloud SQL/AlloyDB; SQS/SNS = Service Bus = Pub/Sub (semantics differ – ordering, DLQ, sessions).
267. **Service mapping – network/identity/monitoring?** ALB/NLB = App Gateway/Front Door/LB = GCLB; IAM roles = Managed Identity/RBAC = Service Accounts; CloudWatch = Azure Monitor = Cloud Monitoring.
268. **Why do managed Postgres migrations fail on one cloud?** Version/extension/parameter differences – pin a baseline, validate extensions per provider, test migrations against all three engines in CI.
269. **Policy parity in pipelines?** Same Checkov/OPA rule-set across stacks; cloud guardrails via SCP / Azure Policy / Org Policy with equivalent intent.
270. **Drift detection per cloud?** Nightly `plan -detailed-exitcode` per stack plus AWS Config / Azure Policy / GCP SCC findings routed to owners.
271. **Provider version management?** Exact pins + lockfile, Renovate PRs with plan diff, staged upgrade (sandbox → non-prod → prod); major bumps (e.g., azurerm/google) need module updates.
272. **API throttling in large applies?** Azure ARM 429s, GCP/AWS limits – lower `-parallelism`, split states, retries/backoff, quota preflight.
273. **Testing across clouds without huge cost?** Plans per PR on all stacks, one rotating cloud nightly, full provision→deploy→test→destroy matrix weekly/on module changes, small SKUs, a reaper for leaks.
274. **Break-glass in a multi-cloud pipeline?** Runners and registries in each cloud so an outage in the primary doesn't block a hotfix elsewhere.
275. **Cloud-to-cloud migration (e.g., Azure → AWS) approach?** Inventory/dependencies, wave plan, landing zone + connectivity first, rebuild IaC (not import), data replication/CDC, dual-run validation, weighted cutover, rollback, decommission.
276. **Data migration tools?** DB: logical replication/AWS DMS/Azure DMS/GCP DMS with validation; objects: AzCopy/rclone/DataSync/Storage Transfer; messages: bridge/dual-publish during cutover.
277. **Rollback after data was written in the new cloud?** Keep reverse replication running for a defined period; rollback = switch traffic back and reconcile, so plan it before cutover.
278. **Egress cost during migration?** Source-cloud egress is billed – estimate TB, use dedicated links/transfer appliances for bulk, compress, sequence waves to cap spend.
279. **Connectivity options between clouds?** HA VPN with BGP to start; Direct Connect + ExpressRoute + Cloud Interconnect via colo/fabric for bandwidth; plan non-overlapping CIDRs and DNS forwarding.
280. **SDK lock-in in application code?** Put cloud-specific SDK calls behind an interface/adapter, or use portable APIs (S3-compatible, Postgres, AMQP/Kafka) to limit rewrite scope.
281. **Delivering to restricted/air-gapped customers?** Signed offline bundle (images by digest, chart, SBOM, signatures, checksums, public key), key-based (KMS) signing for offline verification, admission policy still enforced.
282. **Fleet upgrades across many customer clouds?** Rings (internal → canary → waves), per-env pre-checks/backup/post-checks, auto-rollback, maintenance windows in UTC, concurrency limits per cloud.
283. **Cost visibility per cloud/customer?** Mandatory tags/labels via modules, billing exports normalised to FOCUS, budgets/alerts, scheduled shutdown for non-prod.
284. **Biggest multi-cloud DevOps risks?** Leaky abstractions, config drift between clouds, duplicate toolchains, throttling/quotas, credential sprawl, and under-tested paths in the less-used cloud.
285. **When would you push back on multi-cloud?** If a single provider with multi-region meets availability, compliance and customer needs; the team can't test and operate each cloud properly; or the cost outweighs revenue.

---

## 18. 10 one-liners to memorise

1. **Build once, promote the same digest, roll back by traffic or Git revert.**
2. **Everything as code; humans read-only in prod; drift is an alert.**
3. **Shift left: fast, cached, parallel checks on every PR.**
4. **Small batches beat big releases – frequency lowers risk.**
5. **No static credentials: OIDC and short-lived tokens everywhere.**
6. **Immutable images, replaced not patched.**
7. **Expand/contract migrations make rollback possible.**
8. **Measure the pipeline: queue time, duration, flake rate, DORA.**
9. **Gate on new fixable critical issues; avoid blocking on legacy noise.**
10. **Every failed deploy should add a guardrail, not just a lesson.**
