# 22. Infrastructure as Code – Terraform, Bicep and Deployment Stacks on Azure

## Main Service – Infrastructure as Code (IaC) for Azure
IaC defines Azure infrastructure in **version-controlled, reviewable, repeatable code** instead of Portal clicks. On Azure the two mainstream tools are **Terraform** (HashiCorp/OpenTofu; multi-cloud, state-based, huge ecosystem) and **Bicep** (Azure-native DSL that compiles to ARM templates; no state file, day-0 support for new Azure features). Both call the **ARM control plane** (note #1), and both are driven by **pipelines** (notes #20 and #21) with **OIDC identities**, **plan/what-if review**, **policy checks** and **approvals**. The senior-engineer focus is **module design, state/blast-radius management, drift control, secure secrets, testing and safe promotion across environments**, not just writing resources.

---

## Entities and Sub-Entities – Terraform

### 1. Configuration, Providers and Resources
- **HCL configuration**: `terraform {}` (required version/providers/backend), **`provider`** blocks, **`resource`** (managed), **`data`** (read-only lookups), **`variable`**, **`locals`**, **`output`**, **`module`**. The dependency graph is built from references, and `depends_on` is used only when no reference exists.
- **Providers**: **`azurerm`** (hand-curated, most resources; v4 needs an explicit `subscription_id` and a `features {}` block), **`azapi`** (direct ARM REST: **day-0 support** for new resource types/properties, `azapi_resource`, `azapi_update_resource`) and **`azuread`** (Entra objects). Pin provider versions and commit **`.terraform.lock.hcl`**.

### 2. State and Backends
- The **state file** maps code to real resources and stores attributes, **including secrets**, so treat it as sensitive. The **`azurerm` backend** stores it in a **Storage Account container**, with **blob-lease locking**, versioning/soft delete for recovery, **private endpoint**, and **Entra auth** (`use_azuread_auth`, `use_oidc`, or managed identity), with shared keys disabled.
- **Workspaces** (same code, separate state) or, better, **separate state per environment and per layer** (directory/stack per lifecycle) to reduce blast radius. HCP Terraform/Terraform Cloud and OpenTofu are alternatives.

### 3. Core Language Features
- **`for_each`** (stable keys, preferred) vs **`count`** (index-based, fragile on reorder), **`dynamic` blocks**, **conditional expressions**, **`lifecycle`** (`prevent_destroy`, `create_before_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition/postcondition`), **`moved`** blocks (refactor without destroy), **`import`** blocks (adopt existing resources declaratively) and `removed` blocks.
- **Variables** with types and validation, **sensitive** values, `.tfvars` per environment, **ephemeral values** (newer versions) to keep secrets out of state, and `terraform_data`/`null_resource` for rare glue.

### 4. Modules and Azure Verified Modules (AVM)
- A **module** is a reusable folder with inputs, resources and outputs. Sources: local paths, Git tags (`git::https://...?ref=v1.2.0`) or a **private/public registry**. **Azure Verified Modules (AVM)** (Microsoft-supported, tested resource/pattern modules for Terraform and Bicep) and the **Azure Landing Zones (ALZ)** modules accelerate platform builds.
- Good modules have a small interface, secure defaults (private endpoints, TLS 1.2, diagnostics), **semantic versioning**, docs/examples and tests.

### 5. Workflow, Quality and Security Tooling
- **`fmt`, `validate`, `plan -out`, `apply <planfile>`**, `plan -detailed-exitcode` (drift check), `terraform test`, **TFLint**, **Checkov/Trivy (tfsec)**, **Conftest/OPA** or Sentinel for policy as code, **Terratest** for integration tests, and `infracost` for cost diffs on PRs.
- **Drift detection**: scheduled plan runs that alert on differences, plus **Azure Policy**, locks and RBAC to prevent out-of-band changes.

---

## Entities and Sub-Entities – Bicep and ARM

### 6. Bicep Language
- A **declarative DSL** that transpiles to ARM JSON, with first-class support for every Azure resource type and API version (**day-0**). Elements: `param`, `var`, `resource` (symbolic names give implicit dependencies), `module`, `output`, `existing` (reference resources without deploying them), loops (`[for x in list: {...}]`), conditions (`if`), user-defined types and functions, decorators (`@secure()`, `@allowed`, `@description`, `@minLength`).
- **`targetScope`**: `resourceGroup` (default), `subscription`, `managementGroup`, `tenant`. **`.bicepparam`** files supply parameters (`using './main.bicep'`), including Key Vault secrets (`getSecret`). The **linter** (`bicepconfig.json`) catches bad practices.

### 7. Bicep Modules and Distribution
- **Modules** (local files, **Bicep registry in ACR** `br:myacr.azurecr.io/modules/vnet:1.2.0`, public `br/public:avm/res/...`, **Template Specs** `ts:`). Version them and publish from CI (`az bicep publish`).
- **Template Specs** store ARM/Bicep templates in Azure with RBAC for sharing inside the org, and they were part of the replacement for **Azure Blueprints** (being retired).

### 8. Deployments, What-If and Modes
- **`az deployment {group|sub|mg|tenant} create`**, **`what-if`** (preview create/modify/delete/ignore), **Incremental** (default) vs **Complete** mode (deletes resources not in the template, risky). Deployments are **idempotent** and recorded in deployment history (a limit per scope, automatically pruned).
- **No state file**: Azure Resource Manager is the source of truth. This removes state management but means **no automatic deletion** of removed resources in incremental mode.

### 9. Deployment Stacks
- A **stack** manages a set of resources as **one lifecycle unit** at RG/subscription/MG scope: `az stack group create`, with **`--action-on-unmanage`** (`detachAll`, `deleteResources`, `deleteAll`) so resources removed from the template are cleaned up, and **`--deny-settings-mode`** (`denyDelete`, `denyWriteAndDelete`) to **block out-of-band changes** (even by Owners, with excluded principals). It is the Bicep/ARM answer to Terraform state-based destroy and drift prevention.

### 10. Supporting Tools and Concepts
- **Azure Developer CLI (`azd`)**: app + infra templates (Bicep/Terraform), environment management, `azd up`. **Azure Image Builder/Packer** for images, **Ansible/cloud-init/Desired State** for configuration inside VMs. **Pulumi** (general-purpose languages) is another option.
- **Naming and tagging standards** (Cloud Adoption Framework abbreviations), **resource locks**, **Azure Policy** as guardrails (deny non-IaC patterns like public IPs), and **subscription vending** (note #1) for landing zones.

---

## Interview Questions – Product-Company Mindset

**Q1. Terraform vs Bicep: which do you choose and why?**
**A:** **Bicep**: Azure-only estates, the **fastest access to new Azure features** (day-0), **no state to manage**, tight integration with ARM (what-if, deployment stacks, Template Specs), and gentle learning for Azure teams. **Terraform**: **multi-cloud/multi-provider** (Azure + GitHub + Datadog + Kubernetes + DNS), a large module/talent ecosystem, **plan/apply with state** and drift visibility, and consistent tooling across clouds. Product-company answer: pick **one standard per organization** (Terraform is most common for multi-cloud and platform teams), use **AzAPI/AVM** to cover gaps, and avoid mixing both for the same resources. The deciding factors are team skills, multi-cloud needs, and the governance model (state vs deployment stacks).

**Q2. How do you set up a secure Terraform remote state backend on Azure? Step by step.**
**A:** In the Portal create a dedicated **Storage account** in a platform subscription (**Storage accounts → + Create**, Standard, **GZRS/ZRS**), then **Advanced**: disable **storage account key access** and anonymous access, and **Networking**: private endpoint with public access disabled. Open it → **Data storage → Containers → + Container** (`tfstate`, Private). Under **Data management → Data protection** enable **versioning and soft delete**. Grant the pipeline identity **Storage Blob Data Contributor** on that container (**Access control (IAM) → + Add → Add role assignment**). Configure `backend "azurerm" { resource_group_name, storage_account_name, container_name, key = "prod/network.tfstate", use_azuread_auth = true, use_oidc = true }`. **State locking** uses blob leases automatically.

**Q3. How do you structure Terraform repos, modules and state for many teams and environments?**
**A:** Separate **platform/foundation** (management groups, policy, hub networking), **shared services**, and **workload** stacks, each with **its own state per environment** (e.g., `live/prod/payments/network`), to limit blast radius and keep `plan` fast. Reusable **versioned modules** (internal registry or Git tags, plus **AVM**) with secure defaults, and thin **environment roots** that only pass `tfvars`. Share data between layers through **outputs/remote state data sources** or by looking resources up with data sources, not copy-paste IDs. Use **CODEOWNERS** per path, naming/tagging in a shared module, and a **landing-zone/subscription vending** pipeline for new workloads.

**Q4. Describe a production-grade Terraform CI/CD pipeline.**
**A:** **On PR**: `fmt -check`, `validate`, **TFLint**, **Checkov/Trivy**, **OPA/Conftest** policy checks, `plan -out` (post the plan as a PR comment, plus `infracost` diff), using a **read-oriented OIDC identity**. **On merge**: run the **same commit's saved plan** through **`apply`** only after a protected-environment **approval**, using a **separate apply identity** with scoped RBAC, with `concurrency` per state to serialize runs. Add **scheduled drift detection** (`plan -detailed-exitcode`) with alerts, **versioned modules**, provider/Terraform version pinning, and audit logs. No applies from laptops in prod, and break-glass is audited (see note #21 for the GitHub OIDC details).

**Q5. Someone changed a production resource in the Portal. How do you detect, investigate and fix drift?**
**A:** **Detect** with a scheduled `terraform plan -detailed-exitcode` (exit code 2 = drift) or Bicep **what-if**, and an **Azure Monitor alert on Activity Log write events** from non-pipeline identities (**Monitor → Activity log → filter Operation = Write, Initiated by**). **Investigate**: the Activity Log shows who changed what and when. **Fix**: decide whether the change is **legitimate** (update the code via PR) or **unauthorized** (re-apply to revert). **Prevent**: remove standing write access for humans in prod (PIM for break-glass), **Azure Policy**, **resource locks**, and **Deployment Stack deny settings** for Bicep. Use `ignore_changes` only for attributes legitimately managed elsewhere (e.g., autoscaler-managed instance count).

**Q6. How do you import existing resources and refactor Terraform safely? Step by step.**
**A:** Find the **Resource ID** in the Portal (**resource → Overview → JSON View** or **Settings → Properties → Resource ID**). Write the resource block, then add an **`import { to = azurerm_storage_account.main  id = "/subscriptions/.../storageAccounts/name" }`** block (or `terraform import`), run `plan` until it shows **no changes**, and `apply` to record the state. For **renames/moves** use **`moved { from = ..., to = ... }`** blocks (no destroy/recreate), and `removed { lifecycle { destroy = false } }` to stop managing without deleting. Always take a **state backup** (versioned blob) first, and avoid manual `terraform state rm/mv` outside reviewed runbooks.

**Q7. How do you deploy with Bicep safely? Step by step, including what-if and stacks.**
**A:** Write `main.bicep` with parameters (`.bicepparam` per environment) and modules. In CI run `az bicep build` and the **linter**, then **`az deployment group what-if -g rg-prod -f main.bicep -p prod.bicepparam`** and review. After approval deploy with `az deployment group create ...`, or better a **Deployment Stack**: `az stack group create -n app-stack -g rg-prod -f main.bicep -p prod.bicepparam --action-on-unmanage deleteAll --deny-settings-mode denyWriteAndDelete`. To view results in the Portal: **Resource group → Settings → Deployments** (inputs, outputs, operation errors) and **Automation → Export template** to inspect. **Incremental** is the default, and **Complete** mode needs strict review because it deletes.

**Q8. What are Deployment Stacks and why do they matter compared with Terraform state?**
**A:** A **Deployment Stack** tracks the set of resources a template deployed and manages their **lifecycle**: when you remove a resource from the template, `action-on-unmanage` **deletes or detaches it** (Bicep alone would leave it), and **deny settings** block manual edits or deletes by anyone except excluded principals, which gives **drift prevention at the ARM level**. It gives Bicep/ARM what Terraform gets from state (knowing what you own and cleaning up), without a state file. It also fills the gap left by **Azure Blueprints**, which is being retired. Limits: scopes, resource-type coverage and the learning curve, so test in non-prod first.

**Q9. How do you handle secrets in IaC?**
**A:** **Never commit secrets**. Generate them where they live (Key Vault) and **reference** them: in Bicep use `@secure()` parameters and `getSecret()` in `.bicepparam` (Key Vault reference); in Terraform read with a **data source** or, better, avoid secrets by using **managed identities and RBAC** (no passwords at all). Remember **Terraform state stores secret values**, so lock down the backend (private, Entra-only, versioned, restricted access) and use **ephemeral/write-only** attributes where supported. Mark variables `sensitive`, keep pipeline secrets in the CI secret store with **OIDC**, run **secret scanning** (push protection) and rotate anything that leaked.

**Q10. How do you test and enforce policy on IaC before it reaches production?**
**A:** Layers: `fmt`/`validate`/linters (TFLint, Bicep linter), **static security scans** (Checkov, Trivy, PSRule for Azure) and **policy as code** (OPA/Conftest on the plan JSON: no public IPs, required tags, allowed regions/SKUs), **`terraform test`/Terratest** for modules (deploy to an ephemeral sandbox subscription, assert, destroy), and **what-if/plan review** with cost diff. At runtime **Azure Policy** (deny/audit/DINE) is the backstop, so a bad PR can't create non-compliant resources even if the pipeline is bypassed. Gate merges on these checks via rulesets/branch policies.

**Q11. How do you design and version reusable modules and use Azure Verified Modules?**
**A:** Keep module **interfaces small and opinionated** (secure by default: private endpoints, TLS 1.2, diagnostics to Log Analytics, tags), expose outputs for composition, document examples, and cover with tests. **Version semantically** (Git tags or a private registry; Bicep modules in **ACR with `az bicep publish`**), pin consumers to versions (`ref=v1.4.0`, `br:...:1.4.0`), and publish a **changelog with breaking changes** (major bump) and a deprecation path. Prefer **AVM** for standard resources, wrapping them only to add company policy defaults, instead of reinventing them. Automate dependency updates (Renovate/Dependabot) so teams upgrade regularly.

**Q12. A deployment fails: `ResourceProviderNotRegistered`, `QuotaExceeded`, `RoleAssignmentExists`, 429 throttling or "already exists". How do you handle these?**
**A:** **Provider not registered**: register in the subscription (**Subscriptions → Resource providers → Register**, or `resource_provider_registrations`/ `azurerm_resource_provider_registration` in code). **Quota**: request an increase (**Usage + quotas**) or change the SKU/region. **RoleAssignmentExists**: the assignment already exists (import it, or use deterministic names with `uuidv5`/`guid()`). **429/eventual consistency**: lower `-parallelism`, add retries and use explicit dependencies, rerun. **Already exists/global name conflicts**: **import** the existing resource, or use a unique naming scheme (suffix with a hash). Read the full error from the **deployment operations** (Portal: **Deployments → Operation details**) and fix in code, then keep the module resilient for future runs.
