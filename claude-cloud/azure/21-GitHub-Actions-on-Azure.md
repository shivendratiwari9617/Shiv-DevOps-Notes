# 21. GitHub Actions on Azure

## Main Service – GitHub Actions (CI/CD) for Azure Workloads
GitHub Actions is GitHub's **event-driven automation and CI/CD platform**: **workflows** (YAML in `.github/workflows/`) run **jobs** made of **steps** on **runners** in response to events (push, pull request, schedule, manual, other workflows). For Azure, the key practice is **passwordless authentication with OpenID Connect (OIDC)**: a workflow gets a short-lived GitHub token, and **Microsoft Entra ID exchanges it** (via a **federated credential**) for an Azure access token, so there are **no stored Azure secrets**. In product companies it is the standard for **build, test, scan, containerize and deploy** to AKS, App Service, Container Apps, Functions and for **IaC (Terraform/Bicep)** pipelines, with **environments, rulesets and code scanning** as guardrails.

---

## Entities and Sub-Entities

### 1. Workflows, Events, Jobs and Steps
- A **workflow** is a YAML file triggered by **events**: `push`, `pull_request`, `workflow_dispatch` (manual with inputs), `schedule` (cron), `release`, `workflow_call` (reusable) and `repository_dispatch`. **Jobs** run in parallel by default (use `needs:` for order), and each job runs on its own fresh runner.
- **Steps** run shell commands or **actions** (`uses: actions/checkout@v4`). **Contexts** (`github`, `env`, `secrets`, `vars`, `needs`, `matrix`), **expressions** (`${{ }}`), **conditions** (`if:`), **outputs** (job and step) and **`concurrency`** (group + `cancel-in-progress`) control the flow.

### 2. Actions
- Reusable units: **JavaScript**, **Docker container** and **composite** actions. Azure-related: `azure/login`, `azure/webapps-deploy`, `azure/functions-action`, `azure/aks-set-context`, `azure/k8s-deploy`, `azure/arm-deploy` (Bicep/ARM), `azure/CLI`, `azure/container-apps-deploy-action`, `docker/build-push-action`, `hashicorp/setup-terraform`.
- **Pin third-party actions to a full commit SHA** (tags can be moved), and restrict allowed actions at the org level. Prefer GitHub-owned or verified creators and review the source.

### 3. Runners
- **GitHub-hosted** (`ubuntu-latest`, `windows-latest`, `macos-latest`; **larger runners** for more CPU/RAM/GPU): ephemeral, patched, and no maintenance. Optional **Azure private networking** for GitHub-hosted runners (VNet injection) lets them reach private resources.
- **Self-hosted runners** (VMs, containers) and **Actions Runner Controller (ARC)** on **AKS** (runner scale sets that scale from queued jobs, ephemeral per job). **Runner groups** restrict which repos/orgs use which runners. Never use self-hosted runners on public repos without strict controls.

### 4. OIDC Authentication to Azure
- Workflow requests an OIDC token (`permissions: id-token: write`). **`azure/login`** (with `client-id`, `tenant-id`, `subscription-id`) exchanges it using a **federated credential** on an Entra app registration or user-assigned managed identity. **Issuer**: `https://token.actions.githubusercontent.com`, **audience**: `api://AzureADTokenExchange`.
- The **subject claim** must match exactly, e.g. `repo:ORG/REPO:environment:prod`, `repo:ORG/REPO:ref:refs/heads/main`, or `repo:ORG/REPO:pull_request`. Use **environment-based subjects for prod** (so only approved deployments get production access), and separate identities per environment.

### 5. Secrets, Variables and Environments
- **Secrets** (encrypted, masked) and **variables** at **repository, environment and organization** levels. Azure IDs (client/tenant/subscription) are not secret but are often stored as variables.
- **Environments** (`dev`, `staging`, `prod`): **protection rules** (required reviewers, wait timer, restrict deployment to selected branches/tags, custom deployment protection rules via apps), environment-scoped secrets/variables, and **deployment history**. Secrets of an environment are only available after the protection rules pass.

### 6. Repository Rules, Branch Protection and Merge Queue
- **Rulesets** (org or repo): require **pull requests, N approvals, CODEOWNERS review, status checks (CI must pass), signed commits, linear history, block force-push**, and **required workflows**. **Merge queue** serializes merges and re-tests against the latest main to avoid broken main.
- Combine with **CODEOWNERS** for sensitive paths (infra, pipelines), and **`GITHUB_TOKEN` least privilege** (`permissions: contents: read` at the top, grant more per job).

### 7. Reuse and Standardization
- **Reusable workflows** (`on: workflow_call` with inputs/secrets/outputs, called with `uses: org/platform/.github/workflows/deploy-aks.yml@v1`), **composite actions** (a bundle of steps), **starter workflows** (org templates) and **required workflows via rulesets**. Version them with tags/releases (`@v1`) and treat them as internal products.
- Central platform teams own the paved-road workflows (build, scan, deploy) and product teams supply parameters.

### 8. Caching, Artifacts, Matrix and Performance
- **`actions/cache`** and `setup-*` built-in caching (npm, pip, Maven, NuGet), **Docker layer caching** (`type=gha` or registry cache with Buildx), **artifacts** (`upload-artifact`/`download-artifact`) to pass outputs between jobs, **matrix strategy** for parallel test combinations, **path filters** and `concurrency` to skip or cancel redundant runs.
- Use larger runners or self-hosted runners for heavy builds, and `timeout-minutes` to cap runaway jobs.

### 9. Security Features (GitHub Advanced Security)
- **Code scanning (CodeQL)**, **secret scanning with push protection**, **Dependabot** (alerts, security updates, version updates including the `github-actions` ecosystem), **dependency review** on PRs, and **security overview** for org-wide posture.
- **Supply chain**: **artifact attestations** (build provenance, SLSA), SBOM generation, image signing (Cosign/Notation), and verification at deploy/admission time.

### 10. Hardening Concepts
- **Script injection**: never interpolate untrusted input (`${{ github.event.pull_request.title }}`) directly into `run:`, pass it through an environment variable. **`pull_request_target`** runs with secrets in the base repo context, so don't check out and run untrusted fork code there. **Approve workflows from outside collaborators**, and set the default workflow permissions to **read-only**.
- Restrict **allowed actions**, **pin to SHAs**, prefer **OIDC over long-lived secrets**, use **ephemeral runners**, and keep **audit logs** (streamed to a SIEM).

### 11. Azure Deployment Patterns
- **App Service/Functions**: build, deploy to a **staging slot**, test, swap. **Container workloads**: build and push to **ACR** (OIDC + `AcrPush`), deploy by **digest** to **AKS** (`azure/aks-set-context`, `k8s-deploy` or Helm) or **Container Apps** (`container-apps-deploy-action`). **IaC**: `terraform plan` on PR (comment), `apply` on merge behind an environment approval, state in Azure Storage, or Bicep `what-if` then deploy.
- Prefer **GitOps** (Flux/Argo CD) for Kubernetes: the workflow updates the manifest repo or image tag and the cluster pulls changes.

### 12. Observability and Enterprise Controls
- **Workflow run logs, annotations, job summaries**, **Actions usage/performance metrics**, status checks on PRs, deployment history (Environments) and **audit log streaming**. Send **deployment events** to Azure Monitor/App Insights (release annotations) to correlate incidents with releases.
- **GitHub Enterprise**: **Entra ID SSO (SAML) with SCIM** and Enterprise Managed Users, IP allow lists, org-level policies for Actions, and cost controls (budgets for minutes/storage).

---

## Example – OIDC Deployment Workflow
```yaml
name: deploy
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - run: az acr build -r myacr -t app:${{ github.sha }} .
  deploy-prod:
    needs: build
    runs-on: ubuntu-latest
    environment: prod        # approval + OIDC subject = environment:prod
    steps:
      - uses: azure/login@v2
        with: { client-id: ${{ vars.AZURE_CLIENT_ID }}, tenant-id: ${{ vars.AZURE_TENANT_ID }}, subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }} }
      - run: az containerapp update -n app -g rg --image myacr.azurecr.io/app:${{ github.sha }}
```

---

## Interview Questions – Product-Company Mindset

**Q1. How do you standardize CI/CD with GitHub Actions across 200 repos?**
**A:** Provide a **paved road**: **reusable workflows** in a platform repo (`build-test`, `docker-build-scan-sign`, `deploy-aks`, `terraform-plan-apply`) versioned by tag, plus **starter workflows** for new repos. Enforce usage with **organization rulesets (required workflows and required status checks)**, CODEOWNERS on `.github/`, and org policies (allowed actions, pinned SHAs, read-only default token). Teams call the shared workflow with inputs (service name, environment) and don't copy YAML. Measure adoption and DORA metrics, and publish docs and an upgrade path (`@v2`) so improvements roll out safely.

**Q2. How do you set up passwordless GitHub-to-Azure authentication? Step by step.**
**A:** In the **Azure Portal → Microsoft Entra ID → App registrations → + New registration** (`gh-oidc-payments-prod`) → **Register**. Open **Certificates & secrets → Federated credentials → + Add credential** → scenario **GitHub Actions deploying Azure resources** → Organization, Repository, **Entity type: Environment**, environment name `prod`, a Name → **Add**. Give the app the least RBAC on the target scope (**RG → Access control (IAM) → + Add → Add role assignment** → role → Members → select the app). In GitHub **Settings → Secrets and variables → Actions → Variables** add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`. In the workflow set `permissions: id-token: write` and use `azure/login@v2`. The subject (`repo:ORG/REPO:environment:prod`) must match exactly.

**Q3. Design a CI/CD workflow that builds an image and deploys to AKS/Container Apps with approvals.**
**A:** On PR: **build, unit tests, lint, CodeQL, dependency review, image build and Trivy scan** (no deploy, OIDC identity limited to Reader/AcrPush on a dev registry). On merge to `main`: **build once**, push to **ACR with the SHA tag and capture the digest**, **sign/attest** (provenance and SBOM), then a **deploy-dev** job (environment `dev`) and **deploy-prod** job (environment `prod` with **required reviewers**, branch restriction `main`, and wait timer). Deploy by **digest** with `azure/aks-set-context` + `k8s-deploy` (or Helm/GitOps commit), then **smoke tests** and an SLO check, with automated rollback (`kubectl rollout undo` or previous digest). Each environment uses its **own OIDC identity** and RBAC scope.

**Q4. How do you run Terraform/Bicep safely in GitHub Actions?**
**A:** Use **two federated identities**: a **plan identity** (subject `pull_request`, Reader plus state read/write on the backend storage) and an **apply identity** (subject `environment:prod`, scoped Contributor, used only after environment approval). On PR run `terraform fmt/validate/plan` (or `az deployment what-if`) and **post the plan as a PR comment**, scan with **Checkov/tfsec/OPA**. On merge run `apply` using the **saved plan artifact** for the same commit, with `concurrency` to serialize runs per state. Use `ARM_USE_OIDC=true` with the backend `use_oidc`, remote state in **private Storage** with locking (blob lease), and protect `.github/workflows` and `/infra` with CODEOWNERS. Never allow apply from forks or untrusted branches.

**Q5. GitHub-hosted vs self-hosted runners: how do you scale self-hosted runners for private Azure resources?**
**A:** Use **GitHub-hosted runners** by default (ephemeral, zero ops). When jobs need **private networking** (deploy to a private AKS API, private endpoints) use **GitHub-hosted runners with Azure private networking (VNet injection)** or **self-hosted runners via ARC on AKS**: install the controller and a **runner scale set** with Helm (`gha-runner-scale-set-controller`, then `gha-runner-scale-set` with `githubConfigUrl` and a GitHub App for auth), set `minRunners/maxRunners`, and the runners are **ephemeral pods** created per queued job. Put them in a locked-down subnet, use **workload identity** instead of stored credentials, restrict via **runner groups** (Settings → Actions → Runner groups → New runner group → select repos), and never attach them to public repos.

**Q6. How do you secure GitHub Actions workflows against common attacks?**
**A:** Set **default `GITHUB_TOKEN` permissions to read-only** (Settings → Actions → General → Workflow permissions) and declare `permissions:` per job. **Pin actions to full commit SHAs** and allow only approved actions (**Settings → Actions → General → Allow select actions**), keep Dependabot updating the pins. Avoid **script injection** (pass `github.event.*` values via `env:` not directly into `run:`), avoid `pull_request_target` with untrusted checkouts, and require approval for workflows from outside contributors. Use **OIDC with environment-scoped subjects**, environment protection rules for production, **secret scanning with push protection**, ephemeral runners, and review changes to `.github/workflows` via CODEOWNERS.

**Q7. How do you protect `main` with rulesets and a merge queue? Step by step.**
**A:** In the repo go to **Settings → Rules → Rulesets → New ruleset → New branch ruleset**. Name it, **Enforcement status: Active**, **Target branches: Default branch**. Enable **Require a pull request before merging** (2 approvals, dismiss stale approvals, **Require review from Code Owners**), **Require status checks to pass** (add `build`, `test`, `codeql`), **Require signed commits**, **Block force pushes**, **Require linear history**, and **Require merge queue**. Restrict the **bypass list** to a break-glass team. For organization-wide enforcement create the ruleset at the org level and target repositories by property or name pattern.

**Q8. Reusable workflow vs composite action vs starter workflow: when do you use each?**
**A:** **Reusable workflow** (`workflow_call`): a whole **job pipeline** (multiple jobs, environments, secrets, runners), the best unit for "deploy to AKS". **Composite action**: a **sequence of steps** inside a job (e.g., setup tools, login, cache), reusable across workflows. **Starter workflow**: a **template** copied into new repos (a starting point, not enforced afterward). Version via tags (`@v1`), keep them backward compatible with inputs/defaults, test them in a sandbox repo, and use required workflows to enforce what must not be skipped (security scans).

**Q9. Pipelines are slow and expensive. How do you optimize?**
**A:** **Cache** dependencies (setup actions' built-in cache) and **Docker layers** (Buildx with `cache-from/to type=gha` or registry), run tests in a **matrix/sharded** across jobs, add **path filters** so docs-only changes skip heavy jobs, and use **`concurrency` with `cancel-in-progress`** for superseded PR runs. Build **once** and promote the same artifact/image across environments. Use **larger runners** or self-hosted (ARC/Spot nodes) for heavy builds, set `timeout-minutes`, and delete old artifacts (retention days). Monitor **Actions usage metrics** per repo, and set budgets for minutes and storage.

**Q10. How do you secure the software supply chain in GitHub Actions for Azure deployments?**
**A:** On every build: **CodeQL and dependency review**, secret scanning, **Dependabot** for dependencies and actions, container **vulnerability scanning**, **SBOM** generation and **artifact attestations** (`actions/attest-build-provenance`) for provenance (SLSA). **Sign** images (Cosign/Notation) and store signatures in ACR. At deploy time **verify** signatures/attestations (Azure Policy image integrity/Ratify on AKS, or `gh attestation verify` in the deploy job). Build in **ephemeral runners** with least-privilege OIDC, pin actions, and deploy by **digest**, so what was tested and signed is exactly what runs.

**Q11. `azure/login` fails with `AADSTS70021: No matching federated identity record found`. How do you fix it?**
**A:** The **subject claim doesn't match** any federated credential. Print or compute the real subject: it depends on the trigger, e.g. `repo:ORG/REPO:environment:prod` when the job uses `environment: prod`, `repo:ORG/REPO:ref:refs/heads/main` for branch jobs without an environment, `repo:ORG/REPO:pull_request` for PRs. Case and exact names matter (org, repo, environment, branch), and renamed repos/orgs break it. Also check that the job has **`permissions: id-token: write`**, that the credential is on the right app registration, and the `client-id`/`tenant-id` values are right. After login succeeds, an `AuthorizationFailed` means the **RBAC assignment** is missing at that scope (wait a few minutes for propagation).

**Q12. How do you manage releases, rollback and visibility of deployments from GitHub?**
**A:** Use **Environments** for deployment history and approvals (who approved and when), tag releases (`v1.8.2`, GitHub Releases with notes from PRs), and deploy **immutable image digests**. **Rollback** is a `workflow_dispatch` run of the same deploy workflow with a previous digest/tag input (or `git revert` and the normal pipeline for GitOps), and slot-swap or traffic-shift back for App Service/Container Apps. Send **deployment events** to Azure Monitor (release annotations) and alert on failed runs of production workflows (notifications, webhooks to Teams/PagerDuty). Stream the **audit log** to a SIEM, and track DORA metrics from deployment and incident data.
