# 1. Azure Resource Hierarchy and ARM

## Main Service – Resource Hierarchy and Azure Resource Manager (ARM)
ARM is Azure's control-plane API (`management.azure.com`). Every Portal, CLI, Terraform, Bicep or SDK call goes through it. ARM authenticates the caller with an **Entra ID token**, then authorizes with **RBAC**, evaluates **Azure Policy**, checks **Locks**, and finally routes the request to the **Resource Provider**. Resources are organized as **Tenant → Management Groups → Subscriptions → Resource Groups → Resources**. RBAC, Policy and Locks set on a parent are **inherited** by everything below it.

---

## Entities and Sub-Entities

### 1. Microsoft Entra Tenant and Tenant Root Group
- The tenant is the identity boundary (`contoso.onmicrosoft.com`, GUID Tenant ID). Every subscription trusts exactly **one** tenant for authentication.
- The **Tenant Root Group** is the top management group, with the same ID as the tenant. It is created automatically and cannot be moved or deleted.
- A Global Admin has no Azure access by default. They must toggle **Access management for Azure resources** (elevate access) to get **User Access Administrator** at the root. Treat this as break-glass only.

### 2. Management Groups (MG)
- Containers above subscriptions that give **governance at scale**. They support up to **6 levels** of depth (not counting the root and the subscription level).
- A subscription belongs to **one** MG at a time. A MG has only one parent. Azure Policy and RBAC assigned to a MG are inherited by all child subscriptions.
- **Default management group**: new subscriptions land here (the root by default). Change this in **Hierarchy settings** so they land in a restricted "sandbox" or "quarantine" MG.
- **Landing-zone pattern (Azure CAF)**: `Root → Platform (Identity, Connectivity, Management) | Landing Zones (Corp, Online) | Sandbox | Decommissioned`.

### 3. Subscriptions
- The unit of **billing, quota/limits and access boundary**. Many service limits are per subscription per region (vCPU quota, public IPs, etc.).
- **Subscription ID**: a GUID. The display name can be changed. The subscription is linked to a billing account/profile (EA, MCA or pay-as-you-go).
- **States**: Enabled, Warned, Past Due, Disabled, Deleted. A cancelled subscription is **soft-deleted** and can be reactivated for a limited period.
- Best practice is **subscription-per-environment/workload** (e.g., `payments-prod`, `payments-nonprod`). This is called **subscription democratization**, and it isolates blast radius and quota.

### 4. Resource Groups (RG)
- A logical container for resources that share the **same lifecycle**. A resource belongs to **exactly one** RG, and most resources can be moved to another RG or subscription.
- The RG has a **location**, which only stores the RG metadata. Its resources can be in other regions.
- **Deleting an RG deletes all of its resources**. This is why we use Locks and RBAC on it. RGs cannot be nested or renamed.

### 5. Resources and Resource Providers
- A resource is a manageable instance of a service (VM, VNet, AKS). Its ID looks like `/subscriptions/{id}/resourceGroups/{rg}/providers/Microsoft.Compute/virtualMachines/{name}`.
- A **Resource Provider (RP)** implements a service, e.g. `Microsoft.Compute`, `Microsoft.ContainerService`. It must be **registered** in the subscription before you can use it (`az provider register`).
- **API versions**: each RP exposes versioned REST APIs. Bicep and ARM templates pin the version, so deployments are predictable.

### 6. ARM Templates, Bicep and Deployments
- **ARM template** is declarative JSON. **Bicep** is a DSL that compiles to ARM JSON (cleaner syntax, modules, type safety). Both are **idempotent**.
- **Deployment modes**: *Incremental* (the default; adds or updates, leaves others alone) and *Complete* (deletes resources in the RG that are not in the template). Complete mode is dangerous.
- **Deployment scopes**: resource group, subscription, management group and tenant. **What-if** previews changes, and **Deployment Stacks** manage a set of resources as one unit (deny-delete, detach/delete on removal).
- **Template Specs** store versioned templates in Azure and share them using RBAC.

### 7. Tags
- Name-value metadata on resources, RGs and subscriptions (`env=prod`, `owner=team-pay`, `costcenter=cc101`). Up to **50 tag pairs per resource**.
- Tags are **not inherited** by default. Use the Azure Policy effects **Modify** or **Append** (built-in "Inherit a tag from the resource group") to enforce this.
- Tags are used in **Cost Management** (group/filter by tag) and automation. They can also be used in RBAC **ABAC conditions**, but not in normal RBAC assignments.

### 8. Resource Locks
- Two types: **CanNotDelete** (read/modify allowed, delete blocked) and **ReadOnly** (like Reader for everyone, even Owner). Locks are **inherited** by child resources.
- Locks apply only to **control-plane** operations (ARM). They do not stop data-plane operations such as writing blobs or running SQL queries.
- **ReadOnly lock side effects**: it can break things such as listing storage keys or starting a VM. To remove a lock you need `Microsoft.Authorization/locks/*` (Owner or User Access Administrator).

### 9. Azure Policy
- Governance engine that controls **what** can be created or how it is configured. RBAC controls **who**. Evaluated by ARM at create/update time and periodically for compliance.
- **Policy Definition** (JSON rule: `if` condition → `then` effect) → grouped into an **Initiative (Policy Set)** → bound with an **Assignment** at MG/subscription/RG scope. **Exemptions** allow a time-bound waiver.
- **Effects**: `Deny`, `Audit`, `AuditIfNotExists`, `Append`, `Modify`, `DeployIfNotExists` (DINE), `Disabled`. Modify and DINE need a **managed identity** and **remediation tasks** for existing resources.
- **Guest Configuration** audits settings inside VMs. **Policy for AKS** uses the Gatekeeper add-on (OPA) to enforce rules in the cluster.

### 10. Azure RBAC (scope inheritance)
- A **Role Assignment** = security principal + role definition + scope. Assignments are **additive** and inherited down the hierarchy (MG → Subscription → RG → Resource). Details are in note #2.
- **Built-in roles**: Owner, Contributor (no access management), Reader, User Access Administrator. **Custom roles** are defined with Actions/NotActions/DataActions and AssignableScopes.
- **Deny assignments** exist but are created only by Azure itself (Blueprints, Deployment Stacks, managed apps). Users cannot create them directly.

### 11. Azure Resource Graph
- A fast, KQL-based query service across **many subscriptions** (`resources`, `resourcecontainers` tables). It is read-only and eventually consistent (seconds).
- Used for inventory, compliance reports and drift checks, e.g. "all VMs without a `owner` tag" or "storage accounts with public access".

### 12. Cost Management and Billing
- **Billing hierarchy** is separate from the management hierarchy: Billing Account → Billing Profile → Invoice Section → Subscription (MCA). EA uses Enrollment → Department → Account.
- **Budgets** (with alert thresholds → Action Groups), **Cost Analysis**, **Exports** (to Storage) and **Advisor** (rightsizing, idle resources) support FinOps.
- **Reservations and Savings Plans** discount steady workloads. Chargeback is done by tag or by subscription.

### 13. Activity Log
- Subscription-level log of **control-plane events** (who did what, when) kept for 90 days. Send it to Log Analytics or Storage through **Diagnostic settings** for long-term audit.
- It gives you the audit trail for RG deletions, policy changes and role assignments.

---

## Interview Questions – Product-Company Mindset

**Q1. Design the Azure hierarchy for a product company with many teams and prod/non-prod environments.**
**A:** Follow the **Azure Landing Zone (CAF)** pattern. `Tenant Root → company MG → Platform (Identity, Connectivity, Management) | Landing Zones (Corp, Online) | Sandbox | Decommissioned`. Use **one subscription per workload per environment** for quota and blast-radius isolation, and place them in `Landing Zones/Prod` or `NonProd` MGs. Apply Policy (allowed regions, required tags, no public IP) at the MG level and RBAC to Entra groups, not users. Create subscriptions and baselines through **IaC (Terraform/Bicep, subscription vending)**, never by hand.

**Q2. How do you create a Resource Group from the Azure Portal? Step by step.**
**A:** Sign in to portal.azure.com → search **"Resource groups"** in the top search bar → click **+ Create**. On the **Basics** tab, pick the **Subscription**, enter the **Resource group name** (e.g., `rg-payments-prod-ci-001`) and pick a **Region**. Click **Next: Tags** and add `env`, `owner` and `costcenter` → **Review + create** → **Create**. Then open it → **Access control (IAM)** → **+ Add → Add role assignment** to give your Entra group the access it needs.

**Q3. How do you create a Management Group and move a subscription into it from the Portal?**
**A:** Search **"Management groups"** → **+ Create** (first time, click **Start using management groups**). Enter the **Management group ID** (permanent) and **Display name**, and optionally choose the parent → **Submit**. Open the new MG → **Subscriptions** → **+ Add subscription** → select the subscription → **Save**. You need write access on both the MG and the subscription. If you cannot see the tenant root, elevate access under **Entra ID → Properties → Access management for Azure resources → Yes → Save**.

**Q4. How do you enforce "resources only in India regions" with Azure Policy? Click by click.**
**A:** Search **"Policy"** → left menu **Authoring → Assignments** → **Assign policy**. For **Scope** click **…** and choose the MG or subscription. For **Policy definition** click **…** and select the built-in **"Allowed locations"**. On the **Parameters** tab, choose **Central India** and **South India**. On the **Non-compliance messages** tab, add a helpful message → **Review + create** → **Create**. The effect is **Deny**. In production, first test with the `Audit` effect, then move to Deny, and manage assignments as code (`azurerm_management_group_policy_assignment`).

**Q5. A developer is Owner of the subscription but cannot create a VM in West Europe. Why?**
**A:** RBAC controls **who** can act and Azure Policy controls **what** is allowed. An **Allowed locations** policy with `Deny`, assigned on a parent MG, blocks the request even for Owner. Check **Policy → Compliance** or the failed deployment's **Activity Log → error details**, which names the policy assignment. The correct fix is a reviewed **Policy Exemption** (time-bound), or deploy in an allowed region. Never remove the policy.

**Q6. How do you stop someone from accidentally deleting a production resource group?**
**A:** Open the RG → **Settings → Locks** → **+ Add** → enter a **Lock name**, pick **Lock type: Delete (CanNotDelete)**, add notes → **OK**. Locks are inherited by all resources in the RG. Pair this with least-privilege RBAC (nobody permanently holds Owner, use **PIM** just-in-time for elevation) and alert on `Microsoft.Resources/subscriptions/resourceGroups/delete` in the Activity Log. Manage locks in Terraform (`azurerm_management_lock`). Remember that locks are control-plane only, so also protect data with backups and soft delete.

**Q7. What is the difference between an Azure Policy Deny, Audit, Modify and DeployIfNotExists effect?**
**A:** **Deny** blocks non-compliant creates/updates. **Audit** only flags them in the compliance report. **Modify** changes properties during the request (e.g., add or inherit a tag), and **DeployIfNotExists** deploys a related resource afterwards (e.g., a diagnostic setting to Log Analytics). Modify and DINE use a **managed identity** with the right RBAC role, and **remediation tasks** fix existing resources. Rollout strategy: Audit → fix → Deny, so you do not break teams.

**Q8. How do you control and monitor cost across 100+ subscriptions?**
**A:** Mandate tags (`team`, `env`, `costcenter`) with Policy (Modify to inherit from the RG, Deny when missing). Use **Cost Management → Budgets** at MG/subscription scope: **+ Add** → choose scope, name, reset period and amount → **Next** → set alert conditions (50/80/100% actual, 100% forecasted) → pick an **Action Group** → **Create**. Schedule **Exports** to Storage → Power BI for chargeback. Use **Advisor** for rightsizing, and **Reservations/Savings Plans** for steady workloads. Hold weekly FinOps reviews with the owning teams.

**Q9. Explain ARM template/Bicep deployment modes and how you avoid dangerous changes.**
**A:** **Incremental** (default) adds and updates resources and leaves anything else untouched. **Complete** deletes anything in the RG that is not in the template, so it is risky. We run `az deployment group what-if` in the PR pipeline and require approval before applying. For lifecycle control we prefer **Deployment Stacks** (`denySettings`, `actionOnUnmanage`) or Terraform with remote state, so removals are explicit and reviewed.

**Q10. What happens inside Azure when you run `az vm create`? Explain the request path.**
**A:** The CLI authenticates against **Entra ID** and gets a bearer token. It sends `PUT .../providers/Microsoft.Compute/virtualMachines/vm1` to **ARM**. ARM validates the token, checks **RBAC** (`Microsoft.Compute/virtualMachines/write`), evaluates **Policy** and **Locks**, then hands the request to the **Compute Resource Provider**. The RP provisions it asynchronously and ARM returns `201/202` with an operation URL to poll. The event is written to the **Activity Log**.

**Q11. How do you audit "who has access to what" and find non-compliant resources at scale?**
**A:** For access, use **Access control (IAM) → Role assignments** at the MG/subscription scope, and `az role assignment list --all`. Use **PIM access reviews** (Entra ID Governance) for periodic recertification. For inventory and compliance use **Azure Resource Graph Explorer**, e.g. `resources | where type == 'microsoft.storage/storageaccounts' | where properties.allowBlobPublicAccess == true`. Policy **Compliance** gives the aggregated view. Forward the **Activity Log** to Log Analytics/Sentinel for who-changed-what auditing.

**Q12. How do you handle a new subscription request without a platform-team bottleneck? (subscription vending)**
**A:** Build **subscription vending** as code. A team raises a PR or fills a form that triggers a pipeline. The pipeline creates the subscription (`azurerm_subscription` / EA or MCA alias API), places it in the right MG, applies baseline RBAC (Entra group), budgets, tags, Defender plans, and peers its VNet to the hub. Policy guardrails inherited from the MG keep it compliant from the first minute. Teams get self-service, and the platform team keeps control through guardrails instead of tickets.
