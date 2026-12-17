# 1. GCP Resource Hierarchy

## Main Service – Resource Hierarchy (Resource Manager)
The Resource Manager is GCP's control-plane API. It arranges every resource in a tree: **Organization → Folders → Projects → Resources**. IAM policies and Organization Policies set on a parent are **inherited** by everything below it. The effective policy is the **union** of the allow policies down the path. Deny policies and Org Policy constraints can restrict access from the top.

---

## Entities and Sub-Entities

### 1. Organization
- The root node, linked 1:1 to a **Cloud Identity / Google Workspace domain** (e.g., `company.com`). Its ID is numeric (`organizations/123456`).
- The org takes ownership of all projects created by domain users. Projects are no longer owned by individual users, so they survive when an employee leaves.
- **Organization Administrator** (`roles/resourcemanager.organizationAdmin`): manages IAM on the org. Best practice is to give it to a small break-glass group only.
- **Organization Policy Administrator** (`roles/orgpolicy.policyAdmin`): sets guardrail constraints. This role is separate from IAM admin (separation of duties).

### 2. Folders
- Optional grouping nodes under the org or another folder (up to **10 levels deep**). Used to model business units or environments, e.g. `prod/`, `non-prod/`, `shared/`.
- Policies set on a folder apply to every child project. This lets a platform team control 100s of projects from one place.
- **Folder Admin / Folder Creator**: roles that delegate folder management to team leads without giving them org-wide control.

### 3. Projects
- The basic unit for **resource ownership, API enablement, quotas, billing link and IAM boundary**. Every GCP resource belongs to exactly one project.
- **Project ID**: globally unique, chosen by the user, cannot be changed (`payments-prod-01`).
- **Project Number**: globally unique, assigned by Google. Used in default service account names and some APIs.
- **Project Name**: a display name only. It can be changed and does not have to be unique.
- **Lifecycle**: ACTIVE → DELETE_REQUESTED (30-day **soft-delete**, can be restored) → permanently deleted.
- **Liens**: a lock (`resourcemanager.projects.updateLiens`) that stops a critical project (e.g., the Shared VPC host) from being deleted by accident.

### 4. Billing Account
- A payment entity that pays for one or more projects. It sits **outside** the resource tree. A project links to exactly one billing account at a time.
- **Billing Account Admin / User**: the *User* role lets someone link projects to the billing account. It is usually given to the project-factory service account.
- **Budgets and Alerts**: threshold notifications (50/90/100%), which can publish to **Pub/Sub** to trigger automated actions such as capping spend.
- **Billing Export to BigQuery**: detailed usage and cost data, used for FinOps dashboards and chargeback by label.

### 5. Labels
- Key-value metadata on resources (`env=prod`, `team=payments`, `cost-center=cc101`). They show up in billing export, so they are used for **cost allocation**.
- Labels have **no effect on IAM or policies**. They are only for filtering, reporting and automation.

### 6. Tags (Resource Manager Tags)
- Key-value pairs defined at org/project level with their own IAM (`tagKeys/`, `tagValues/`). Tags are **inherited** down the tree.
- They can be used in **IAM Conditions**, **Org Policy conditions** and **Network Firewall Policies**. Labels cannot do any of this.

### 7. Organization Policy Service
- Guardrails set with **constraints** that restrict *what* can be configured, no matter what IAM permissions a user has. IAM controls *who*; Org Policy controls *what*.
- **List constraints**: allow/deny specific values, e.g. `gcp.resourceLocations` (restrict regions to `asia-south1`).
- **Boolean constraints**: on/off, e.g. `compute.vmExternalIpAccess`, `iam.disableServiceAccountKeyCreation`, `compute.requireOsLogin`, `storage.uniformBucketLevelAccess`.
- **Custom constraints**: CEL-based rules on resource fields, e.g. "GKE clusters must be private".
- **Inheritance**: a child can *inherit*, *merge* or *replace* the parent policy. **Dry-run mode** shows violations without enforcing them.

### 8. Essential Contacts and Asset Inventory
- **Essential Contacts**: sends security, billing and technical notifications to team distribution lists instead of individual users.
- **Cloud Asset Inventory**: a time-series inventory of all resources and IAM policies across the org. Used for audits, drift detection and real-time feeds to Pub/Sub.

---

## Interview Questions – Product-Company Mindset

**Q1. Design a resource hierarchy for a product company with multiple teams and prod/non-prod environments.**
**A:** Org → top-level folders `bootstrap`, `common` (shared VPC host, logging, security), `prod`, `nonprod`, `dev` → team sub-folders → one project per *app per environment* (`payments-prod`). Use project-per-env isolation for **blast radius, quotas and IAM**. Apply Org Policies at the folder level, e.g. stricter `resourceLocations` and no external IPs in prod. Create everything through a **Terraform project factory** (Cloud Foundation Fabric / `terraform-google-project-factory`). No one creates projects by hand.

**Q2. How do you create a project from the GCP Console? Step by step.**
**A:** Console → top bar **project picker** (next to the Google Cloud logo) → **NEW PROJECT** (top-right of the dialog). Enter a **Project name**, then click **Edit** under it to set a custom **Project ID**. Select the **Billing account**. Under **Location**, click **BROWSE** → pick the Organization/Folder → **SELECT** → **CREATE**. Then go to **APIs & Services → Library** and enable the required APIs (e.g., Compute, Container).

**Q3. How do you create a Folder and move a project into it from the Console?**
**A:** ☰ Menu → **IAM & Admin → Manage Resources** → **CREATE FOLDER** (top bar). Enter a **Folder name**, set the **Destination** (org/parent folder) and click **CREATE**. To move a project: in **Manage Resources**, check the project → ⋮ (Actions) → **Migrate** → **BROWSE** to choose the folder → **MIGRATE**. You need `resourcemanager.projects.move` on both the source and the destination. Remember that inherited policies change after the move.

**Q4. How do you set an Organization Policy, e.g. restrict resources to India regions only?**
**A:** ☰ → **IAM & Admin → Organization Policies** → select the org/folder in the project picker → search for **"Resource Location Restriction"** → click it → **MANAGE POLICY**. Select **Override parent's policy** → **ADD A RULE** → Policy values: **Custom** → **Allow** → value `in:asia-south1-locations`, `in:asia-south2-locations` → **DONE** → **SET POLICY**. In production, first use **Test changes / dry-run** to check for breakage, then manage the policy as code with Terraform `google_org_policy_policy`.

**Q5. A developer has Owner on the project but still cannot create a VM with an external IP. Why?**
**A:** IAM says *who can do something*; an **Org Policy** says *what is allowed*. The constraint `compute.vmExternalIpAccess` is probably enforced on a parent folder/org, so it overrides project-level Owner. Check this under **IAM & Admin → Organization Policies** on the project to see the *effective* policy and which parent it is inherited from. The fix is a reviewed exception (a project-level override managed through Terraform PR approval), or use Cloud NAT/IAP instead.

**Q6. What is the difference between Labels and Tags, and when do you use each?**
**A:** **Labels** are free metadata for **billing and cost allocation** and have no security effect. **Tags** are centrally governed, IAM-protected and inherited. They are used for **conditional IAM, conditional Org Policy and firewall policies**. Example: tag `env=prod` → IAM condition "SRE on-call gets `compute.admin` only where tag env=prod". A product-company answer: we enforce mandatory labels (`team`, `env`, `cost-center`) via a custom constraint or CI policy check (OPA/Conftest) for FinOps chargeback.

**Q7. How do you prevent accidental deletion of a critical project, e.g. the Shared VPC host or logging project?**
**A:** Add a **Lien**: `gcloud alpha resource-manager liens create --project=host-proj --restrictions=resourcemanager.projects.delete --reason="Shared VPC host"`. Shared VPC adds a lien automatically when you enable a host project. Keep `roles/owner` and `projects.delete` limited to break-glass groups. Rely on the **30-day soft-delete** for recovery. Alert on `DeleteProject` events through **Cloud Audit Logs → log-based alert**.

**Q8. How do you control and monitor cloud cost across 200+ projects?**
**A:** Use one centrally managed **Billing Account** with **Billing Export to BigQuery**, plus Looker Studio dashboards sliced by **labels** (team/env). Set **budgets** per folder/project with Pub/Sub notifications → a Cloud Function that alerts Slack or, in sandbox projects only, disables billing. Use Recommender (idle VMs, rightsizing) and **CUDs** for steady workloads. Enforce label compliance in CI. Review costs weekly with team owners (FinOps culture).

**Q9. How does IAM inheritance work, and can a child remove a permission granted at the parent?**
**A:** Allow policies are **additive**: effective access = union of the policies on Org + Folder(s) + Project + Resource. A child **cannot revoke** an inherited allow. To restrict access, use **IAM Deny Policies** (evaluated before allow) or grant at a lower level in the first place. That is why we grant broad roles only at narrow scopes and keep org-level bindings minimal.

**Q10. How do you audit "who has access to what" across the organization?**
**A:** Use **Cloud Asset Inventory** → `gcloud asset search-all-iam-policies --scope=organizations/ID --query="policy:user@x.com"`. Also use **Policy Analyzer** (IAM & Admin → Policy Analyzer) to answer "who can access resource X", and **IAM Recommender** to remove unused permissions. Export assets to BigQuery for periodic access reviews (SOC2/ISO compliance).
