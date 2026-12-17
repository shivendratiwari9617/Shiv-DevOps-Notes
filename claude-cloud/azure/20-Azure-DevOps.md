# 20. Azure DevOps

## Main Service – Azure DevOps Services
Azure DevOps is Microsoft's integrated **ALM and CI/CD platform**: **Boards** (planning and work tracking), **Repos** (Git), **Pipelines** (CI/CD in YAML), **Test Plans** (manual and exploratory testing) and **Artifacts** (package feeds). It is hosted at `dev.azure.com/<org>`, integrates with **Entra ID** for identity, and deploys to Azure (and any other target) using **service connections**, **environments** and **agents**. In product companies it is the delivery backbone: **trunk-based development with PR policies, multi-stage YAML pipelines, approvals, secure secrets and traceability from work item to production**. (GitHub Actions is the main alternative, see Q1.)

---

## Entities and Sub-Entities

### 1. Organization, Projects and Security Model
- **Organization** (connected to an Entra tenant, billing, policies, extensions, agent pools, parallel jobs) → **Projects** (boundary for repos, pipelines, boards, artifacts and permissions). Create **one project per product/team domain**, not per repo.
- **Security**: users, **Entra groups**, built-in groups (Project Administrators, Contributors, Readers), custom groups, **permission inheritance** with Allow/Deny, **Access levels** (Stakeholder, Basic, Basic + Test Plans), and **Organization/Project policies** (restrict PATs, public projects, external guests, app access policies, Conditional Access).

### 2. Azure Repos
- **Git repositories** with branches, tags, pull requests, forks and policies. **Branch policies** on `main`: minimum reviewers, **block self-approval**, linked work items, **comment resolution**, **build validation** (PR pipeline must pass), status checks, **limit merge types** (squash), **auto-included reviewers** by path (CODEOWNERS-like), and **branch locking**.
- **Permissions**: contributors can't push to protected branches, **Bypass policies** only for admins (audited). Supports **Git LFS**, **signed commits** (via policy checks) and **commit-message conventions** via status checks.

### 3. Azure Pipelines – YAML Pipeline Structure
- A pipeline is defined in `azure-pipelines.yml`: **`trigger`/`pr`**, **`variables`**, **`parameters`**, **`resources`** (repositories, containers, other pipelines), and **`stages` → `jobs` → `steps`** (tasks, `script`, `checkout`, template references). **Stages** run in sequence (or via `dependsOn`), jobs run in parallel on agents.
- **Job types**: agent jobs, **deployment jobs** (tied to an **environment**, with `runOnce`, `rolling` and `canary` strategies and lifecycle hooks: `preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on: failure/success`), agentless/server jobs (manual validation, REST/Function gates) and container jobs.
- Example skeleton (multi-stage):
```yaml
trigger: { branches: { include: [main] } }
pool: { vmImage: ubuntu-latest }
stages:
- stage: Build
  jobs:
  - job: build
    steps:
    - script: dotnet test --configuration Release
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: drop
- stage: Prod
  dependsOn: Build
  jobs:
  - deployment: deploy
    environment: prod        # approvals and checks run here
    strategy: { runOnce: { deploy: { steps: [ { download: current, artifact: drop } ] } } }
```

### 4. Agents and Agent Pools
- **Microsoft-hosted agents** (`ubuntu-latest`, `windows-latest`, `macos-latest`): clean, ephemeral VMs per job, no maintenance, but no private network access. **Self-hosted agents**: your own VMs/containers/AKS (private network, custom tooling, caching), you patch and secure them.
- **Scale set agent pools** (VMSS): elastic, ephemeral self-hosted agents managed by Azure DevOps. **Managed DevOps Pools**: the newer managed service, with agents in your subscription/VNet, no VMSS management. **Parallel jobs** (purchased or free grant) limit concurrency, and a job needs a free parallel slot to start.

### 5. Variables, Variable Groups and Parameters
- **Pipeline variables** (secret ones are masked), **variable groups** in the **Library** (shared across pipelines, optionally **linked to Azure Key Vault**, fetched at runtime), **runtime parameters** (typed, selectable at queue time), and **variable templates**.
- **Expression syntax**: `${{ }}` (compile-time, template expansion), `$(var)` (macro, runtime), `$[ ]` (runtime expressions, conditions). Secrets are not passed to forked PRs by default, and must be mapped explicitly into scripts as environment variables.

### 6. Service Connections
- Authenticated links to external systems: **Azure Resource Manager** (prefer **Workload identity federation (OIDC)** with an app registration or managed identity, which means no secrets to expire), Docker registry/ACR, Kubernetes, GitHub, SonarQube, generic.
- Scope them to a **subscription or resource group**, grant least-privilege RBAC to the underlying identity, **don't grant access to all pipelines**, and protect with **approvals and checks** (so a PR can't hijack a production connection).

### 7. Environments, Approvals and Checks
- An **environment** (`dev`, `staging`, `prod`) is a deployment target with **history, resources** (Kubernetes namespace, VMs) and **Approvals and checks**: manual **Approvals**, **Branch control** (only `main`), **Business hours**, **Invoke Azure Function / REST API** (e.g., change-ticket validation, SLO gate), **Required template** (the pipeline must extend an approved template), **Exclusive lock** (one deployment at a time), and **Evaluate artifact** (image signature policy).
- Checks are enforced on **protected resources** (environments, service connections, agent pools, variable groups, secure files, repositories) and cannot be bypassed by editing the YAML.

### 8. Templates and Governance
- **Step/job/stage templates** (`template:`) for reuse, and **`extends` templates** to **force** a pipeline's shape (mandatory scan steps, allowed tasks) with a **Required template check**. Shared templates live in a central repo referenced via `resources.repositories`, versioned by tag.
- **Pipeline decorators** inject org-wide steps (credential scanners). **Task restrictions** (disable certain tasks or commands), and **settings to harden**: *Limit job authorization scope* to the current project, *Protect access to repositories in YAML*, *Disable classic pipeline creation*.

### 9. Azure Artifacts and Caching
- **Feeds** for NuGet, npm, Maven, Python (PyPI), Cargo and **Universal Packages**, with **upstream sources** (a proxy and cache of public registries, protecting from deleted/malicious public packages), **views** (`@Local`, `@Prerelease`, `@Release` for promotion) and retention policies.
- **Pipeline artifacts** (`publish`/`download`) pass build outputs between stages, and `Cache@2` caches dependencies (node_modules, NuGet, Docker layers) to speed up builds.

### 10. Deployment Tasks and Patterns
- Common tasks: `AzureCLI@2`, `Docker@2`, `KubernetesManifest@1`, `HelmDeploy@0`, `AzureWebApp@1`, `AzureFunctionApp@2`, `AzureResourceManagerTemplateDeployment@3` (Bicep), Terraform tasks, `AzureAppServiceManage@0` (slot swap). Strategies: **rolling, canary, blue-green** (slots/traffic splitting), and feature flags (App Configuration).
- **Rollback**: redeploy the previous immutable artifact/digest (a pipeline run for a prior tag), or flip a slot/traffic back. Keep **database migrations backward compatible** (expand/contract).

### 11. Azure Boards
- **Work item types** by process (Agile: Epic → Feature → User Story → Task, Bug; Scrum: PBI; CMMI; Basic), **Backlogs, Kanban boards, Sprints, Queries, Dashboards, Delivery Plans**, **Area and Iteration paths** for team structure and time-boxing, and **custom fields/rules** with inherited processes.
- **Traceability**: link commits and PRs with **`AB#123`**, and see work items linked on deployments (release visibility). Use analytics views (Power BI) for **lead time, cycle time and DORA metrics**.

### 12. Security, Compliance and Governance Features
- **GitHub Advanced Security for Azure DevOps** (code scanning with CodeQL, secret scanning, dependency scanning), **Microsoft Defender for Cloud DevOps security**, **audit log and audit streaming** (to Log Analytics/Splunk/Event Hubs), **PAT policies** (prefer Entra tokens and service principals), **Conditional Access** on Azure DevOps, and **retention policies** for runs and artifacts.
- Hardening: no secrets in repos (secret scanning), protected branches, **separate build and release identities** (scoped build service accounts), hardened ephemeral self-hosted agents in private networks, and signed/verified artifacts.

---

## Interview Questions – Product-Company Mindset

**Q1. Azure DevOps vs GitHub Actions: how do you choose and what do you standardize?**
**A:** Azure DevOps is strong for **integrated planning plus CI/CD, mature approvals/environments/checks, Boards traceability, Artifacts, and enterprise governance** in Microsoft-centric organizations. GitHub offers the **better developer ecosystem** (Actions marketplace, Copilot, Advanced Security, open-source workflows), and Microsoft is investing in it heavily. Many product companies use **GitHub for source and Actions for CI/CD** (with OIDC to Azure), and keep **Azure Boards** where needed, or run Azure DevOps wholesale. The key is to **standardize**: one branching model, shared templates/reusable workflows, one secret and identity approach (OIDC), and consistent environment approvals and security scans.

**Q2. How do you create a project and protect the `main` branch? Step by step.**
**A:** Go to `dev.azure.com/<org>` → **+ New project** → name, **Visibility: Private**, expand **Advanced** (Version control: Git, Work item process: Agile) → **Create**. Open **Repos → Branches → ⋮ on `main` → Branch policies**, and enable: **Require a minimum number of reviewers (2)** with **Prohibit the most recent pusher from approving**, **Check for linked work items**, **Check for comment resolution**, **Limit merge types: Squash**, **Build validation → + Add** (select the PR pipeline, Trigger: Automatic, Policy requirement: Required), and **Automatically included reviewers** for sensitive paths (`/infra/*`). Remove everyone's **Bypass policies when pushing** permission under **Branch security**.

**Q3. Design a multi-stage YAML pipeline that builds an image and deploys to AKS through Dev → Prod with approvals.**
**A:** **Stage Build**: restore from the Artifacts feed with caching, run unit tests and code coverage, scan (SAST/dependency scan), build and push the image to **ACR** (tag with `$(Build.BuildId)`/SHA), and publish manifests/Helm charts as a pipeline artifact. **Stage Dev**: a **deployment job** to environment `dev` (Kubernetes resource), using `HelmDeploy@0`/`KubernetesManifest@1` with the image digest, then smoke tests. **Stage Prod**: `dependsOn` Dev, environment `prod` with **manual approval, branch control (main only) and business hours**, using the `canary` or `rolling` strategy with an **SLO gate** (Invoke Azure Function/REST check) before full rollout. Use an `extends` template so every service gets the same mandatory security steps.

**Q4. How do you securely connect Azure Pipelines to Azure? Step by step.**
**A:** **Project settings → Pipelines → Service connections → New service connection → Azure Resource Manager → Next → Identity type: App registration (automatic)** with **Credential: Workload identity federation** (or Managed identity) → **Scope level: Resource group** (or subscription) → pick Subscription and RG → name it `sc-prod-payments` → **uncheck "Grant access permission to all pipelines"** → **Save**. Then give the created identity only the needed RBAC (e.g., Contributor on one RG, AcrPush on ACR). Add **Approvals and checks** on the connection (branch control, approval) so only protected branches can use prod. There is no client secret to leak or rotate, and the token is short-lived.

**Q5. How do you handle secrets in pipelines, and what mistakes do you prevent?**
**A:** Keep secrets in **Azure Key Vault**: create a **variable group linked to Key Vault** (**Pipelines → Library → + Variable group → Link secrets from an Azure key vault** → service connection, vault, **+ Add** secrets), or use the `AzureKeyVault@2` task, with the connection's identity holding only `get/list` (Key Vault Secrets User). Better: **avoid long-lived secrets** (OIDC, managed identities for Azure access). Never echo secrets (masking is best-effort), pass them to scripts as **environment variables**, not command-line args, don't expose them to fork PRs, restrict who edits pipelines/variable groups, and run **secret scanning** (Advanced Security) on repos. Rotate on a schedule and on leaks.

**Q6. Microsoft-hosted vs self-hosted vs scale set agents vs Managed DevOps Pools: what do you use?**
**A:** **Microsoft-hosted** for most builds: clean, patched, zero maintenance (but public network only). **Self-hosted/VMSS/Managed DevOps Pools** when you need **private network access** (deploy to private AKS, private endpoints), special hardware/software, larger machines, or cost control at high volume. **VMSS agents**: **Organization settings → Pipelines → Agent pools → Add pool → Azure virtual machine scale set** → select the service connection, subscription and VMSS, set **Max agents, standby agents, delay before scale-down** → **Create**. Keep agents **ephemeral** (fresh per job), in a locked-down subnet with minimal identity, patched via image pipelines. **Managed DevOps Pools** removes most of this ops burden.

**Q7. How do you enforce standards across hundreds of pipelines?**
**A:** Publish **central templates** in a platform repo and require teams to use **`extends:`** them, which contain the mandatory stages (build, SCA/SAST, secret scan, image scan/sign, deployment strategy) and expose only safe parameters. Add a **Required template check** on environments and service connections, so a pipeline that doesn't extend the approved template **cannot deploy**. Combine with **pipeline decorators**, **task restrictions**, and org settings (disable classic pipelines, limit job authorization scope, protect repository access). Version templates with tags and provide a migration path and docs, so product teams get speed while the platform gets control.

**Q8. A pipeline is stuck "waiting for an agent" or fails with a permission error. How do you troubleshoot?**
**A:** **Queued/stuck**: check available **parallel jobs** (Organization settings → Parallel jobs), whether the pool has an agent that meets **demands** (capabilities) and is online, whether the VMSS pool is scaling (quota), and whether an **approval/check** is pending. **"Could not find a pool or service connection"/"needs permission"**: open the run and click **View / Permit** for the protected resource (service connection, environment, variable group), or fix pipeline permissions. For **variable/secret issues** check scope (stage vs job), `$[ ]` vs `$()` usage and fork-PR restrictions. For **flaky/timeouts**: use logs with `system.debug=true`, set `timeoutInMinutes`, retry flaky tasks (`retryCountOnTaskFailure`), cache dependencies, and quarantine unstable tests.

**Q9. How do you implement canary and rollback in Azure Pipelines?**
**A:** Use a **deployment job with `strategy: canary`** (increments such as 10, 25, 50, 100%) on a Kubernetes environment, or traffic splitting with the service mesh/Front Door/App Service slots. In `routeTraffic`/`postRouteTraffic` hooks run **health and SLO checks** (query Azure Monitor/App Insights, or an **Invoke REST API check**), and in `on: failure` run the rollback (`kubectl rollout undo`, helm rollback, or traffic back to 0%). For true rollback use **immutable artifacts** (the image digest of the last good release) and a pipeline parameter to redeploy it. Keep **DB changes backward compatible**, since you can't roll back data.

**Q10. How do you use Azure Artifacts feeds and speed up builds?**
**A:** Create a feed: **Artifacts → + Create Feed** → name, **Visibility** (organization/project), **Upstream sources: include packages from common public sources** (npmjs, NuGet.org, PyPI) → **Create**; builds then restore only through the feed, which caches public packages (protecting against yanked or malicious versions) and hosts your internal packages. Use **views** (`@Local` → `@Prerelease` → `@Release`) to promote versions, and retention policies to control storage. Speed up pipelines with `Cache@2` (keyed by lockfile hash), shallow clones (`fetchDepth`), Docker layer caching/BuildKit with a registry cache, and parallel jobs/test sharding.

**Q11. How do you get traceability from a work item to production, and measure delivery performance?**
**A:** Developers reference **`AB#<id>`** in commits/PR titles, and the **branch policy "linked work items"** makes it mandatory, so each PR links to its work item, and the environment's deployment history shows which work items shipped in which release. Boards queries and dashboards then answer "what's in prod?". For **DORA metrics** (deployment frequency, lead time for changes, change failure rate, MTTR) use **Analytics views + Power BI** or deployment events sent to Log Analytics, and tag incidents against deployments. These metrics drive improvement goals (e.g., reduce lead time with smaller PRs and faster pipelines).

**Q12. How do you harden Azure DevOps for a regulated product company?**
**A:** **Identity**: Entra-backed org with **Conditional Access/MFA**, groups for access, PATs restricted or disabled in favor of **service principals/managed identities**, and a small number of project admins. **Repos**: branch policies, signed commits where needed, **secret and code scanning (GitHub Advanced Security for Azure DevOps)**. **Pipelines**: OIDC service connections with **approvals and checks**, `extends` templates with required scans, scoped job authorization, ephemeral private agents, immutable signed artifacts, and **separation of duties** (requester can't approve own deployment). **Governance**: **audit log streaming** to Log Analytics/SIEM, retention policies, and policy-as-code in Azure (deployments only come from the pipeline identity).
