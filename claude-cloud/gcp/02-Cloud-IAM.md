# 2. Cloud IAM (Identity and Access Management)

## Main Service – Cloud IAM
Cloud IAM is GCP's authorization system. It answers **"who (principal) can do what (role/permissions) on which resource"** through **allow policies** attached at Org/Folder/Project/Resource level and inherited down the hierarchy. Each policy is a set of **bindings** (`role → members [+ condition]`). Access is evaluated as **Deny policies first, then the union of Allow policies**. Authentication is handled separately by Google identity (Cloud Identity/Workspace, or OAuth2 tokens for service accounts).

---

## Entities and Sub-Entities

### 1. Principals (Members)
- **Google Account (`user:`)**: an individual human identity. In product companies, access is granted through **groups only**, never to individual users.
- **Google Group (`group:`)**: a set of users and service accounts. Access is managed centrally by adding/removing members in Cloud Identity, which can be automated through HR/IdP sync.
- **Service Account (`serviceAccount:`)**: a non-human identity for workloads (VMs, GKE pods, CI). It authenticates with short-lived OAuth2 tokens.
- **Cloud Identity / Workspace Domain (`domain:`)**: all users in a domain. Rarely used because it is too broad.
- **allUsers / allAuthenticatedUsers**: public access. This should be blocked by Org Policy `iam.allowedPolicyMemberDomains` (Domain Restricted Sharing).
- **Workforce / Workload Identity Pool principals (`principal://`, `principalSet://`)**: federated external identities (Okta, Azure AD, GitHub, AWS) that do not need Google accounts.

### 2. Roles
- **Basic roles** (Owner, Editor, Viewer): legacy, very broad (thousands of permissions). **Avoid them in production.** Editor can change almost everything.
- **Predefined roles**: maintained by Google for each service, e.g. `roles/container.developer` or `roles/storage.objectViewer`. Updated as services change.
- **Custom roles**: a hand-picked list of permissions at Org or Project level, for least privilege. You maintain them yourself (stages: ALPHA/BETA/GA/DEPRECATED).
- **Permissions**: the smallest unit, in the format `service.resource.verb` (e.g., `compute.instances.start`). Permissions are never granted directly; they only come through roles.

### 3. Allow Policy (IAM Policy)
- A JSON/YAML object on a resource containing `bindings[]`, an `etag` (optimistic concurrency) and a `version` (version 3 is required for conditions).
- **Binding**: `{role, members[], condition}`. Effective access = the union of bindings on the resource and all of its ancestors.
- **etag**: prevents race conditions. Always use read-modify-write (`get-iam-policy` → edit → `set-iam-policy`). Terraform `_member` resources do this safely; `_policy` resources are **authoritative** and replace everything.

### 4. IAM Conditions
- CEL expressions that grant access only when attributes match: `request.time < timestamp(...)` for temporary access, `resource.name.startsWith(...)`, or `resource.matchTag('org/env','prod')`.
- Used for **time-bound break-glass access**, prefix-scoped bucket access and tag-based access. Basic roles and some resource types do not support conditions.

### 5. Deny Policies
- Explicit deny rules (`deniedPrincipals`, `deniedPermissions`, `exceptionPrincipals`) attached at Org/Folder/Project. They are **evaluated before allow policies**.
- Used for hard guardrails, e.g. "nobody except the security group can delete KMS keys or change org IAM", whatever roles they hold.

### 6. Service Accounts
- **User-managed SA**: `name@PROJECT_ID.iam.gserviceaccount.com`. Create one per workload with least privilege.
- **Default SAs**: the Compute Engine default SA (`PROJECT_NUMBER-compute@`) gets **Editor** by default, which is dangerous. Disable automatic grants with `iam.automaticIamGrantsForDefaultServiceAccounts`.
- **Service Agents (Google-managed)**: `service-PROJECT_NUMBER@container-engine-robot...` and similar. Google services use them to act in your project. Do not delete them.
- **SA Keys**: long-lived JSON private keys. They are the **biggest security risk** (they leak). Block them with `iam.disableServiceAccountKeyCreation` and use impersonation/WIF instead.
- **SA Impersonation**: `roles/iam.serviceAccountTokenCreator` lets a principal mint short-lived tokens as the SA (`--impersonate-service-account`). Keyless and auditable.
- **Service Account User** (`roles/iam.serviceAccountUser`): allows *attaching/acting as* an SA, e.g. deploying a VM or Cloud Run service that runs as that SA. It is a privilege-escalation path, so grant it narrowly at the SA level.

### 7. Workload Identity Federation (WIF)
- Lets external workloads (GitHub Actions, GitLab, AWS, Azure, any OIDC/SAML IdP) exchange their native token for a **short-lived GCP token** through STS. No SA keys are needed.
- **Workload Identity Pool**: a container of external identities. **Provider**: the OIDC/SAML/AWS config with **attribute mapping** (`google.subject=assertion.sub`) and an **attribute condition** (e.g., `assertion.repository=='org/repo'`).

### 8. Workload Identity for GKE
- Maps a **Kubernetes Service Account (KSA)** to an IAM principal so pods get GCP credentials from the GKE metadata server without node SA keys.
- Principal format: `principal://iam.googleapis.com/projects/NUM/locations/global/workloadIdentityPools/PROJECT.svc.id.goog/subject/ns/NS/sa/KSA`. The legacy method was binding `roles/iam.workloadIdentityUser` on a GSA.

### 9. Workforce Identity Federation
- Lets employees from an external IdP (Okta/Entra ID) use the Console and gcloud through SSO **without syncing users to Cloud Identity**. Built on workforce pools and providers.

### 10. Supporting Tools
- **Policy Analyzer**: answers "who can access X" and "what can Y access" across the org, including inherited and group-expanded access.
- **IAM Recommender**: uses 90 days of usage data to suggest removing unused permissions (right-sizing roles).
- **Policy Troubleshooter**: explains *why* a principal was granted or denied a permission on a resource.
- **Privileged Access Manager (PAM)**: just-in-time, approval-based, time-bound elevation of roles (break-glass access without standing privilege).
- **Cloud Audit Logs**: Admin Activity (always on, free), Data Access (opt-in), System Event and Policy Denied logs. Together they give the audit trail for every IAM action.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you grant a team access to a project from the Console? Step by step.**
**A:** Select the project in the project picker → ☰ **IAM & Admin → IAM** → click **GRANT ACCESS** (top). In **New principals**, enter the **group** email (e.g., `payments-devs@company.com`). Under **Assign roles**, click **Select a role**, search for the predefined role (e.g., `Kubernetes Engine Developer`) → optionally **ADD IAM CONDITION** for time/tag limits → **SAVE**. In production, this is done through a Terraform PR (`google_project_iam_member`), not clicked by hand.

**Q2. How do you create a Service Account and give it least-privilege access?**
**A:** ☰ **IAM & Admin → Service Accounts** → **+ CREATE SERVICE ACCOUNT**. Enter a name/ID (`orders-api-sa`) and description → **CREATE AND CONTINUE**. Under **Grant this service account access to project**, pick only the needed roles (e.g., `Pub/Sub Publisher`, `Cloud SQL Client`) → **CONTINUE** → **DONE**. Do **not** create keys. Attach the SA to the workload (VM/Cloud Run/GKE via Workload Identity). If possible, grant the role on the specific resource (topic/bucket) instead of the whole project.

**Q3. How do you set up keyless CI/CD from GitHub Actions to GCP?**
**A:** ☰ **IAM & Admin → Workload Identity Federation** → **CREATE POOL** (`github-pool`) → **Add a provider**: **OpenID Connect (OIDC)**, Issuer `https://token.actions.githubusercontent.com`. Set attribute mapping `google.subject=assertion.sub`, `attribute.repository=assertion.repository` and the condition `assertion.repository=='org/app'` → **SAVE**. Grant the deploy SA `roles/iam.workloadIdentityUser` to `principalSet://.../attribute.repository/org/app`. In the workflow, use `google-github-actions/auth` with `workload_identity_provider` and `service_account`. No JSON key is stored in GitHub secrets.

**Q4. What is the difference between `roles/iam.serviceAccountUser` and `roles/iam.serviceAccountTokenCreator`?**
**A:** **ServiceAccountUser** lets you *attach* an SA to a resource (deploy a VM or Cloud Run service that runs as it). The workload then has the SA's permissions, which is an indirect escalation path. **TokenCreator** lets you *directly mint* access/ID tokens as that SA (impersonation), which is direct escalation. Both should be granted **on the specific SA resource**, not at project level. Otherwise a developer could act as any SA, including highly privileged ones.

**Q5. A pod in GKE gets `403 Permission denied` when calling GCS. How do you debug it?**
**A:** 1) Check that Workload Identity is enabled on the cluster and node pool (`GKE_METADATA`). 2) Check that the pod's KSA is annotated/bound correctly. Inside the pod, `curl -H "Metadata-Flavor: Google" http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email` shows which identity it is using. 3) Use **Policy Troubleshooter** with principal + permission `storage.objects.get` + bucket to see the missing binding. 4) Check for **VPC-SC** or **Deny policy** blocks in Audit Logs (`Policy Denied`). Fix the issue with a bucket-level `roles/storage.objectViewer` binding.

**Q6. How do you remove SA key risk across the whole organization?**
**A:** Enforce the Org Policy constraints **`iam.disableServiceAccountKeyCreation`** and `iam.disableServiceAccountKeyUpload`. Find existing keys with Asset Inventory and track key usage with the **Activity Analyzer**. Migrate workloads: GCE/Cloud Run → attached SA; GKE → Workload Identity; external CI/other clouds → WIF; humans → impersonation. Grant exceptions only through a time-bound, audited process with key rotation of 90 days or less.

**Q7. How do you give an on-call engineer emergency prod access without standing admin rights?**
**A:** Use **Privileged Access Manager (PAM)**: define an *entitlement* (role, e.g. `container.admin`, max duration 2h, approvers = SRE leads). The on-call engineer **requests** it with a justification or incident ID → it is approved → the grant expires automatically. Alternative: an IAM Condition with `request.time < timestamp("...")`. All grants show up in Audit Logs and are reviewed in the postmortem.

**Q8. How do you audit and right-size IAM across 200+ projects?**
**A:** Use **IAM Recommender** (☰ IAM & Admin → IAM → **Security insights / Recommendations** column) to remove unused permissions. Use **Policy Analyzer** for periodic "who has Owner/Editor" queries. Export Asset Inventory IAM data to BigQuery for quarterly access reviews. Fail CI if a Terraform plan adds basic roles or `allUsers` (OPA/Conftest). Alert on `SetIamPolicy` events in sensitive projects through log-based alerts.

**Q9. How do you build a custom role and when should you use one?**
**A:** ☰ **IAM & Admin → Roles** → **+ CREATE ROLE** (or open a predefined role → **CREATE ROLE FROM THIS ROLE**). Set Title, ID and Launch stage → **+ ADD PERMISSIONS** → filter and select only the needed permissions → **CREATE**. Use one when a predefined role is too broad, e.g. a support team that can only `compute.instances.reset/start/stop` but not delete. The trade-off is maintenance: new permissions are not added automatically, so keep custom roles in Terraform and review them regularly.

**Q10. Explain the full access evaluation flow when a request hits a GCP API.**
**A:** 1) **Authentication**: the OAuth2 token is validated, which identifies the principal. 2) **VPC Service Controls** perimeter check (if one is configured). 3) **Deny policies** are evaluated. Any match → denied. 4) **Allow policies**: union of resource + ancestor bindings, with **conditions** evaluated. 5) The **Org Policy** constraint check applies to the resource *configuration* being created or changed. The request is allowed only if all checks pass. The decision is written to Audit Logs, including `Policy Denied` entries for troubleshooting.
