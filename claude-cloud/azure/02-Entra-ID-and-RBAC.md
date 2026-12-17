# 2. Microsoft Entra ID and Azure RBAC

## Main Service – Microsoft Entra ID (formerly Azure AD) and Azure RBAC
**Entra ID** is Azure's cloud identity provider. It authenticates users, apps and workloads (OAuth 2.0 / OIDC / SAML) and issues **JWT tokens**. **Azure RBAC** is the authorization layer on ARM. It decides what an authenticated **principal** can do on which **scope**, using **role definition + role assignment**. The flow is: Entra ID answers "who are you?" and RBAC answers "what can you do here?". Policy answers "what is allowed at all?" (see note #1).

---

## Entities and Sub-Entities

### 1. Tenant, Users and Groups
- **Tenant**: a dedicated Entra directory instance and the identity boundary of the organization. **Users** are *Members* (internal) or *Guests* (B2B external, invited).
- **Security groups** are used for RBAC. They can be *Assigned* or **Dynamic** (membership by rule, e.g. `user.department -eq "SRE"`). **Role-assignable groups** can hold Entra directory roles and are protected.
- Best practice: assign roles to **groups, never to individual users**. Onboarding and offboarding then only means changing group membership.

### 2. App Registration (Application Object)
- The **global definition** of an application in its home tenant: **Client (Application) ID**, redirect URIs, API permissions, app roles, and credentials (secret, certificate, **federated credential**).
- It is the *template*. A secret is long-lived and risky, and a certificate is better. A **federated credential** (no secret at all) is best.

### 3. Enterprise Application / Service Principal (SP)
- The **local instance** of an app in a tenant. This is the identity that gets RBAC role assignments, and it is created automatically on registration or on first consent.
- Types: **Application SP** (from app registration), **Managed Identity SP**, and legacy SP. `az ad sp create-for-rbac` creates an app + SP + role assignment in one step.
- **Consent**: users or admins grant delegated/application API permissions (e.g., Microsoft Graph `User.Read`). **Admin consent** is required for high-privilege application permissions.

### 4. Managed Identities (MI)
- Identities managed by Azure for a resource, with **no credential to store or rotate**. The workload gets a token from the local IMDS endpoint (`169.254.169.254`) or `IDENTITY_ENDPOINT`.
- **System-assigned**: tied to one resource's lifecycle (deleted with it). **User-assigned**: a separate resource that can be shared by many resources (preferred for AKS, scale sets and pre-created RBAC).
- Used by VM, VMSS, App Service, Functions, AKS kubelet and Container Apps to reach Key Vault, Storage, SQL, ACR and so on.

### 5. Workload Identity Federation
- Trust between Entra ID and an **external OIDC issuer** (GitHub Actions, Azure DevOps, AKS, GCP, Kubernetes). It is defined by **issuer + subject + audience** on a federated credential. The external token is exchanged for an Entra token.
- No secrets exist anywhere. Use cases: **GitHub Actions OIDC login** (`azure/login`), **AKS Workload Identity** (ServiceAccount ↔ Managed Identity), and Azure DevOps **Workload identity federation** service connections.

### 6. Azure RBAC – Role Definition
- A JSON set of permissions: `Actions`, `NotActions` (control plane), `DataActions`, `NotDataActions` (data plane), and `AssignableScopes`.
- **Built-in roles**: **Owner** (all + manage access), **Contributor** (all except manage access), **Reader**, **User Access Administrator** (manage access only). Service-specific: *Storage Blob Data Contributor*, *Key Vault Secrets User*, *AcrPull*, *Azure Kubernetes Service RBAC Cluster Admin*, and others.
- **Custom roles**: use when no built-in role fits (e.g., "VM Operator": start/stop/restart only). Roles have limits (about 5,000 custom roles per tenant).

### 7. Azure RBAC – Role Assignment and Scope
- **Assignment = Principal (user/group/SP/MI) + Role definition + Scope**. Scope can be MG, subscription, RG or a single resource. Assignments are **additive** and **inherited downward**.
- The effective access is the **union** of all assignments. A new assignment can take up to **~5 minutes** to propagate. Limits: about 4,000 assignments per subscription and 500 per MG.
- **Control plane vs data plane**: Owner on a storage account does not let you read blobs (that needs `Storage Blob Data Reader`) unless the account uses keys.
- **ABAC conditions**: an optional condition on an assignment (e.g., blob tag `project=alpha`), used for finer-grained storage access.
- **Deny assignments** are created only by Azure features (Deployment Stacks, managed apps), not by users.

### 8. Entra Directory Roles (different from Azure RBAC)
- Roles that manage **Entra ID itself**: Global Administrator, User Administrator, Application Administrator, Security Administrator, and so on. They are assigned in Entra, not on Azure scopes.
- The two systems are separate. The exception is **elevate access**, where a Global Admin grants themselves User Access Administrator at the root scope.

### 9. Conditional Access (CA)
- The **Zero Trust policy engine**: *if* (signals: user/group, app, location, device state, sign-in risk) *then* (grant: require MFA, compliant device, block, session controls).
- Always start in **Report-only** mode, and **exclude break-glass accounts**. Needs Entra ID P1. Common baseline: MFA for all admins, block legacy authentication, require compliant devices for production access.
- **Authentication Strengths** require phishing-resistant methods (FIDO2, Windows Hello, certificate-based auth) for privileged roles.

### 10. Privileged Identity Management (PIM)
- **Just-in-time, time-bound** privileged access. Users are **Eligible** for a role and **activate** it (with MFA, justification, optional approval and ticket) for a maximum duration, and it expires automatically.
- Works for both **Entra roles** and **Azure RBAC roles**. It provides audit history and **Access Reviews** (periodic recertification). Needs Entra ID P2 / Governance licensing.

### 11. Identity Protection, MFA and SSPR
- **Identity Protection** (P2) detects risky users and risky sign-ins (leaked credentials, impossible travel) and feeds **risk-based CA**.
- **MFA** (Authenticator, FIDO2, passkeys), **SSPR** (self-service password reset), and **Password protection** (banned password list).

### 12. Tokens and OAuth Flows
- **Tokens**: *ID token* (who the user is), *Access token* (JWT for an API, about 1 hour lifetime), *Refresh token* (to get new access tokens).
- **Flows**: *Authorization code + PKCE* (web/SPA/mobile users), *Client credentials* (daemon/service apps with secret/cert/federated credential), *On-behalf-of* (a middle-tier API calling a downstream API), *Device code* (CLI/headless).
- **Audience (`aud`)**, **issuer (`iss`)** and **scopes/roles (`scp`/`roles`)** are the claims every API must validate.

### 13. External Identities, Administrative Units and Governance
- **B2B** (invite partners as guests) and **External ID** (customer-facing identity, replacing B2C). **Cross-tenant access settings** control inbound and outbound trust.
- **Administrative Units** delegate admin rights over a subset of users/groups. **Entitlement Management** and **Access Reviews** automate access packages and recertification.
- **Break-glass (emergency access) accounts**: 2 cloud-only Global Admins, long random passwords or FIDO2 keys, excluded from CA, and monitored with an alert on any sign-in.

---

## Interview Questions – Product-Company Mindset

**Q1. What is the difference between an App Registration, a Service Principal, and a Managed Identity?**
**A:** An **App Registration** is the global application definition (client ID, credentials, permissions). A **Service Principal** is its local instance in a tenant, and it is what receives RBAC. A **Managed Identity** is a special SP whose credentials are fully handled by Azure, so there is nothing to store or rotate. Rule of thumb in a product company: workload on Azure → **Managed Identity**. Workload outside Azure (GitHub, other cloud) → **SP with federated credential**. A client secret is the last resort and is rotated through Key Vault.

**Q2. How do you authenticate a GitHub Actions pipeline to Azure without storing secrets? Step by step.**
**A:** Go to **Entra ID → App registrations → + New registration** → name `gh-deploy-payments` → **Register**. Open **Certificates & secrets → Federated credentials → + Add credential** → scenario **GitHub Actions deploying Azure resources** → fill in Organization, Repository, Entity type (**Environment: prod** is safest), and a Name → **Add**. Then assign a role: target RG → **Access control (IAM) → + Add → Add role assignment** → *Contributor* (or narrower) → Members → select the app → **Review + assign**. In the workflow, set `permissions: id-token: write` and use `azure/login` with `client-id`, `tenant-id` and `subscription-id`. No secret exists to leak.

**Q3. How do you give a user group "Contributor" access on one Resource Group from the Portal?**
**A:** Open the **Resource group → Access control (IAM) → + Add → Add role assignment**. On the **Role** tab, search and select **Contributor** → **Next**. On the **Members** tab, choose **Assign access to: User, group, or service principal** → **+ Select members** → pick the Entra group → **Select**. Optionally add a **Condition** (ABAC) and **Review + assign**. Verify with the **Check access** tab. Allow up to 5 minutes for propagation. In production, do this through Terraform `azurerm_role_assignment` with groups, not through the Portal.

**Q4. How do you let a VM read secrets from Key Vault with no credentials? Step by step.**
**A:** Open the **VM → Security → Identity → System assigned** tab → set **Status: On** → **Save**. Then open the **Key Vault → Access control (IAM) → + Add → Add role assignment** → role **Key Vault Secrets User** → Members: **Managed identity** → **+ Select members** → pick the VM → **Review + assign**. The key vault must use the **Azure role-based access control** permission model (set under **Access configuration**). The app gets a token from IMDS (`DefaultAzureCredential` in the SDK) and calls Key Vault. For shared use, create a **user-assigned MI** under **Managed Identities → + Create** and attach it to many VMs.

**Q5. A user is Owner of a storage account but gets 403 when listing blobs. Why?**
**A:** Owner is a **control-plane** role. Blob reads are **data-plane** operations that need `Microsoft.Storage/.../blobs/read`, which comes with **Storage Blob Data Reader/Contributor**. Assign that role at the account or container scope (with Entra authentication, `--auth-mode login`). Also check the network rules (firewall, private endpoint) and whether the account has *allow shared key access* disabled. This is a common production issue, and showing that you separate control and data plane is a strong signal.

**Q6. Entra ID roles vs Azure RBAC roles, and why does it matter?**
**A:** **Entra roles** control the directory (users, groups, apps, CA) and **Azure RBAC roles** control Azure resources through ARM. They are separate systems. A Global Administrator has **no Azure access** until they elevate (**Entra ID → Properties → Access management for Azure resources → Yes**). That separation limits blast radius, so keep Global Admin to a handful of PIM-protected accounts. The application-owner team gets *Application Developer* or owns the app registration, not a directory-wide role.

**Q7. How do you implement least privilege and no standing admin access for SREs?**
**A:** Create Entra groups per role (`sre-prod-contributor`) and assign them as **PIM Eligible** on the prod subscription. To enable PIM, go to **Entra ID → Identity Governance → Privileged Identity Management → Azure resources**, choose the subscription, then **Assignments → + Add assignments** → role → members → **Eligible**. In the role **Settings**, require MFA, justification, a ticket number, max 4–8 hours, and approval for Owner. Add quarterly **Access reviews**. Engineers activate when needed (incident or change), and every elevation is audited.

**Q8. Create a Conditional Access policy that requires MFA for all admins. Step by step.**
**A:** In the **Entra admin center → Protection → Conditional Access → Policies → + New policy**. Name it. Under **Users**, include **Directory roles** (Global Admin, Owner-type roles) and **exclude the break-glass group**. Under **Target resources**, select **All resources**. Under **Grant**, choose **Require authentication strength** (phishing-resistant) or **Require multifactor authentication**. Set **Enable policy: Report-only** → **Create**. Review the **Insights and reporting** workbook for a week, then switch to **On**. Also block legacy authentication with a separate policy.

**Q9. How do you create a custom role, and when should you?**
**A:** Create one only when no built-in role fits (for example "VM Operator": start, stop, restart). Portal: **Subscription → Access control (IAM) → + Add → Add custom role** → pick **Clone a role** (e.g., Virtual Machine Contributor) → **Permissions** tab, remove unneeded actions → **Assignable scopes** → **Review + create**. Better still, define it in Terraform (`azurerm_role_definition`) or Bicep. Keep wildcards out of `Actions`, and scope it as low as possible.

**Q10. How does a pod in AKS access Azure Storage or Key Vault securely?**
**A:** Use **Microsoft Entra Workload Identity**. Enable the OIDC issuer and workload identity on the cluster, create a **user-assigned managed identity**, and add a **federated credential** with the cluster's OIDC issuer and subject `system:serviceaccount:<ns>:<sa>`. Annotate the Kubernetes ServiceAccount with the identity's client ID, and add the label `azure.workload.identity/use: "true"` to the pod. Assign RBAC to the identity on the target resource. This replaces the older, deprecated pod identity and removes all secrets from the cluster.

**Q11. How do you handle emergency access and prevent a tenant lockout?**
**A:** Keep **two break-glass accounts**: cloud-only (`.onmicrosoft.com`), Global Admin, permanent (not PIM), with long random passwords stored in separate physical safes, or FIDO2 keys. **Exclude** them from all Conditional Access policies (or use a dedicated phishing-resistant policy). Create an **alert on any sign-in** to these accounts (Log Analytics/Sentinel, Action Group to on-call). Test them every quarter. This is the answer for "what if MFA or federation is down and nobody can log in?".

**Q12. A deployment fails with `AuthorizationFailed`. How do you troubleshoot?**
**A:** Read the error: it names the principal, the action (e.g., `Microsoft.Network/virtualNetworks/write`) and the scope. Open the scope → **Access control (IAM) → Check access** with that principal to see the effective roles. Check for assignments at the wrong scope, group membership not refreshed (the token was issued before the change, so **re-login**), PIM role not activated, a propagation delay (up to 5 min), or a Policy/Deny assignment. Use the **Activity Log** for the failed operation. Then fix it in code (the Terraform role assignment) instead of clicking in the Portal.
