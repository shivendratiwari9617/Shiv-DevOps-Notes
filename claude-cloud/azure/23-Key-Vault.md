# 23. Azure Key Vault

## Main Service – Azure Key Vault
Azure Key Vault is a managed service for **securely storing and controlling access to secrets, cryptographic keys and certificates**. It provides **HSM-backed key protection**, **RBAC and audit logging**, **soft delete/purge protection**, versioning, automated certificate renewal and key rotation. Applications retrieve secrets at runtime with **managed identities** (no credentials in code or config), and Azure services use Key Vault keys for **customer-managed encryption (CMK)** of storage, disks, SQL and more. Key Vault is the **root of trust** for application secrets and encryption in most Azure platforms, so its access model, network isolation, recovery protection and monitoring are core interview topics. (Remember that the best secret is **no secret**: prefer managed identity and OIDC, and keep Key Vault for what truly needs a secret.)

---

## Entities and Sub-Entities

### 1. Vault, SKUs and Managed HSM
- **Vault** (`https://<name>.vault.azure.net`, name globally unique 3–24 chars): a regional, zone-redundant (where available) container for secrets, keys and certificates. **Standard** (software-protected keys) and **Premium** (**HSM-backed** keys, FIPS 140 validated HSMs).
- **Managed HSM**: a separate, **single-tenant, FIPS 140-3 Level 3** HSM pool with its own **local RBAC** and a **security domain** (backup of the HSM's root of trust, protected by a quorum of keys). Used for regulated workloads, CMK at scale and full key control. **Dedicated/Payment HSM** exist for specialized needs.

### 2. Secrets
- Opaque values (passwords, connection strings, API keys, up to 25 KB) with **versions** (every update creates a new version, the latest is returned by default), and attributes: **enabled, activation date (nbf), expiry (exp), content type, tags**.
- Reference by URI: `https://vault.vault.azure.net/secrets/name` (latest) or `/secrets/name/<version>` (pinned). Use **versionless** references so rotation propagates (App Service Key Vault references, CSI driver, CMK).

### 3. Keys
- **RSA** (2048/3072/4096), **EC** (P-256/384/521) and symmetric (Managed HSM) keys. The key material **never leaves** the vault/HSM, and you call **operations** (encrypt/decrypt, **wrap/unwrap**, sign/verify). Used for **envelope encryption** (a data-encryption key wrapped by a key-encryption key in the vault).
- **Rotation policy**: automatic rotation by age (e.g., every 90 days) with expiry and **notification** before expiry (Event Grid). **Import (BYOK)** from your on-prem HSM, and **secure key release** for confidential computing.

### 4. Certificates
- A certificate object ties together a **key**, a **secret** (the PFX/PEM) and a **policy** (subject, SANs, key type/size, validity, **lifetime actions**). **Issuers**: self-signed, **integrated CAs (DigiCert, GlobalSign)** with **auto-renewal**, or **non-integrated/private CA** (you create the CSR and merge, renewal needs automation).
- **Lifetime actions**: auto-renew at X% of lifetime or N days before expiry, or **email contacts**. **Exportable vs non-exportable** private key (non-exportable keeps the key inside the vault, used by services that integrate natively).

### 5. Permission Model: Azure RBAC vs Access Policies
- **Azure RBAC (recommended)**: data-plane roles such as **Key Vault Administrator, Secrets Officer, Secrets User, Crypto Officer, Crypto User, Crypto Service Encryption User, Certificates Officer, Reader**, assignable at **management group, subscription, RG, vault or even a single secret/key/certificate**, with PIM, conditions and unified audit.
- **Access policies (legacy)**: per-vault list of principals and permissions. **Weakness**: anyone with **Contributor** on the vault (control plane) can **grant themselves data access** by editing access policies. In RBAC mode, control-plane roles (Owner/Contributor) don't grant data access by themselves.

### 6. Control Plane vs Data Plane
- **Control plane** (ARM, `Microsoft.KeyVault/vaults/*`): create/delete vaults, set networking, permission model, diagnostics, locks. **Data plane** (`vault.azure.net`): read/write secrets, keys, certificates, with its own roles and its own network rules.
- Separation of duties: platform admins manage vaults, app identities get **narrow data roles**, and humans rarely read production secrets.

### 7. Network Security
- **Firewall** (selected networks/IPs), **service endpoints**, **Private Endpoint** (`privatelink.vaultcore.azure.net` private DNS), **public network access disabled**, and the **"Allow trusted Microsoft services"** bypass (needed by Storage CMK, Disk Encryption Sets, Backup, some services). Network rules apply to the data plane.
- DNS is the usual failure point: the vault FQDN must resolve to the private IP from every client network (note #5).

### 8. Soft Delete, Purge Protection and Recovery
- **Soft delete** (always on; retention **7–90 days**) keeps deleted vaults and objects recoverable. **Purge protection** (optional, but **required for CMK scenarios**, and recommended everywhere) prevents purging during the retention period, even by an Owner. A vault name stays reserved while soft-deleted.
- **Backup/restore** of individual secrets, keys and certificates (encrypted blob, restorable into a vault in the same subscription and geography). **Resource locks** guard the vault resource itself.

### 9. Integrations
- **Compute and apps**: App Service/Functions/Container Apps **Key Vault references** (note #11, #12, #13), **AKS Secrets Store CSI Driver** with Workload Identity (note #9), VM extension for **certificate sync**, Azure DevOps/GitHub secrets retrieval (notes #20, #21).
- **Encryption**: **CMK** for Storage, SQL TDE (BYOK), Managed Disks (Disk Encryption Set), Cosmos DB, ACR, Service Bus/Event Hubs. **Networking**: Application Gateway/Front Door certificates. **App Configuration** can reference Key Vault secrets.

### 10. Events, Monitoring and Alerting
- **Diagnostic logs** (`AuditEvent`: who did what, from which IP, with the status) to Log Analytics/Storage/Event Hubs, and **metrics** (**Availability, ServiceApiLatency, ServiceApiHit, SaturationShield** for throttling). **Event Grid events**: `SecretNearExpiry`, `SecretNewVersionCreated`, `CertificateNearExpiry`, `KeyNearExpiry`, which drive rotation automation (Functions/Logic Apps).
- **Microsoft Defender for Key Vault** detects unusual access patterns (e.g., suspicious listing, access from Tor or unusual locations).

### 11. Limits and Throttling
- Each vault has **transaction limits** per 10 seconds (differs by operation and SKU), and excess requests return **HTTP 429**. Keys with RSA 4096 or HSM operations are slower and have lower limits.
- Mitigate with **client-side caching** (cache secrets in memory for minutes), fewer calls at startup, **one vault per app/environment/region** (not one giant shared vault), and retry with backoff (SDK defaults).

### 12. Availability and Disaster Recovery
- Vaults are **replicated within the region** (across zones where supported) and to the **paired region**. During a regional failover the secondary region is **read-only**, so apps can read secrets but cannot write or rotate. Microsoft handles failover for such events.
- For full control, keep a **vault per region** populated by IaC/automation (or backup/restore), use **versionless** references, and test your app against the secondary vault.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you design Key Vault usage for a platform with many apps and environments?**
**A:** **One vault per application per environment per region** (e.g., `kv-payments-prod-ci`), so blast radius, throttling limits and access are isolated, with a **separate vault (Premium or Managed HSM)** for encryption keys (CMK) with stricter admin rights. Use **Azure RBAC** and give each app's **managed identity** `Key Vault Secrets User` (or `Crypto User`) on **its own vault** (or even on individual secrets). Enable **soft delete, purge protection**, private endpoint, diagnostic logs, and policies that enforce all of it. Create vaults and role assignments through IaC, keep secrets populated by pipeline/automation, and prefer **no secrets at all** (managed identity/OIDC) where the target service supports it.

**Q2. How do you create a secure Key Vault from the Portal? Step by step.**
**A:** Search **"Key vaults" → + Create**. **Basics**: Subscription, RG, **Key vault name**, Region, **Pricing tier: Standard** (Premium for HSM keys), **Days to retain deleted vaults: 90**, **Purge protection: Enable**. **Access configuration**: **Permission model: Azure role-based access control**. **Networking**: **Public access: Disabled** (or selected networks) and **+ Create a private endpoint** (integrate with `privatelink.vaultcore.azure.net`). **Review + create → Create**. Then **Access control (IAM) → + Add → Add role assignment**: give yourself **Key Vault Secrets Officer** (RBAC mode doesn't give data access automatically) and the apps **Key Vault Secrets User**. Add a **CanNotDelete lock**, and **Monitoring → Diagnostic settings** to Log Analytics.

**Q3. RBAC vs access policies, and control plane vs data plane: what is the risk of the old model?**
**A:** **Access policies** are vault-scoped lists, and anyone with **Contributor** (management plane) on the vault can **edit the policy and grant themselves secret access**, which breaks least privilege. **RBAC** separates planes: Owner/Contributor manage the vault but have **no data access** unless a data role is assigned, roles can be scoped to a single secret, and assignments get PIM, conditions, Activity Log and Policy governance. **Migrate** by mapping each access policy to the equivalent role (Secrets User/Officer, Crypto User, Certificates Officer), assigning, then switching the vault's **Access configuration → Azure role-based access control** (Portal: **Settings → Access configuration**) and testing. Plan a rollback, since the switch immediately ignores existing access policies.

**Q4. How do apps read secrets without any credentials? Describe for App Service, AKS and Functions.**
**A:** Enable a **managed identity** and grant `Key Vault Secrets User` on the vault. **App Service/Functions/Container Apps**: use **Key Vault references** (`@Microsoft.KeyVault(SecretUri=https://vault.vault.azure.net/secrets/db/)`) in app settings, or call Key Vault with the SDK (`DefaultAzureCredential`). **AKS**: use the **Secrets Store CSI Driver with the Azure provider** and **Workload Identity** (federated credential for the pod's ServiceAccount) with a `SecretProviderClass` that mounts secrets as files (and optionally syncs to Kubernetes Secrets). **VMs**: system-assigned identity plus SDK/CLI. Use **versionless** URIs and cache values to avoid throttling. Never store the vault access credentials in the repo or pipeline.

**Q5. How do you automate secret and key rotation?**
**A:** Prefer **keyless** designs. Where secrets must exist, use **two credentials** (primary/secondary) and rotate alternately so there is no downtime. **Keys**: set a **rotation policy** (Portal: **Keys → key → Rotation policy → Enabled → Rotate after 90 days, Expiry 1 year, notify 30 days before expiry → Save**), and services using **versionless key URIs** (CMK) pick up the new version automatically. **Secrets**: subscribe to **`SecretNearExpiry`** via **Key Vault → Events → + Event Subscription → Azure Function/Logic App**, and have the function create a new credential in the target (SQL password, storage key, API key), write a new secret version, and invalidate the old one. Consumers read the latest version at runtime or on restart. Alert if rotation fails or secrets near expiry.

**Q6. How do you manage TLS certificates with Key Vault, including auto-renewal?**
**A:** Create or import certificates in **Key Vault → Objects → Certificates → + Generate/Import**: **Method: Generate**, name, **Type of CA: Certificate issued by an integrated CA** (DigiCert/GlobalSign, configured under **Certificate Authorities**), Subject `CN=app.contoso.com`, DNS names, validity, **Lifetime Action: Automatically renew at 80%** (and email contacts) → **Create**. For a private CA (non-integrated) renewal needs automation: use **`CertificateNearExpiry` Event Grid** events to trigger a function that requests a new cert from your CA and merges it. Consume with **versionless secret IDs** in Application Gateway, Front Door, App Service and AKS ingress so the renewed version rolls out automatically, and alert on certificates within 30 days of expiry.

**Q7. How do you use customer-managed keys (CMK) for disks, storage and SQL? Step by step for a disk.**
**A:** Design: a **dedicated key vault (Premium or Managed HSM)** with **soft delete and purge protection (mandatory)**, a **key** (RSA 3072/4096) with a rotation policy, and RBAC for the service's identity (`Key Vault Crypto Service Encryption User`). For managed disks: create the key (**Keys → + Generate/Import**), then search **"Disk Encryption Sets" → + Create**: Subscription/RG/Name/Region, **Encryption type: Encryption at-rest with a customer-managed key**, select the **Key vault and key** (versionless for auto rotation), **Identity: system assigned** → **Review + create**, then grant the set's identity the crypto role on the vault, and attach it when creating or updating disks/VMs. Storage and SQL use the same pattern with their own CMK settings. Losing or deleting the key makes the data **unrecoverable**, hence purge protection and backups.

**Q8. How do you lock down network access to Key Vault without breaking Azure services?**
**A:** Set **public network access: Disabled** and add a **Private Endpoint** (**Networking → Private endpoint connections → + Create**: Resource type `Microsoft.KeyVault/vaults`, target sub-resource `vault`, VNet/subnet, **integrate with private DNS `privatelink.vaultcore.azure.net`**). Link the private DNS zone to every VNet (and forward from on-prem) that needs access (note #5). For services that need the vault but can't use a private endpoint (e.g., Storage CMK, Disk Encryption Sets, Azure Backup), enable **"Allow trusted Microsoft services to bypass this firewall"** under the firewall settings. Pipelines/agents must run inside the network (private agents/runners) or have an allowed IP. Test with `nslookup` (private IP expected) and the SDK from the app subnet.

**Q9. Someone deleted a secret or the entire vault. How do you recover, and how do you prevent permanent loss?**
**A:** Because **soft delete** is always on, recover from **Key Vault → Objects → Secrets → Manage deleted secrets → select → Recover** (similar for keys/certificates), or for a vault **Key vaults → Manage deleted vaults → choose subscription → select → Recover**. **Purge protection** blocks `purge` for the retention period so even a malicious Owner can't permanently destroy data (it's mandatory for CMK). Prevent with **RBAC least privilege** (few `Key Vault Administrator`/purge rights), **resource locks**, **PIM**, Activity Log alerts on delete operations, and **backups** of critical keys (`Download backup`) plus IaC-rebuildable vault configuration. Recovery of the same name needs the soft-deleted vault to be recovered or its retention to pass.

**Q10. The app gets HTTP 429 from Key Vault under load. What do you do?**
**A:** Key Vault has **per-vault, per-10-seconds transaction limits** (lower for HSM/RSA 4096 operations). Fix by **caching secrets in memory** (refresh every several minutes or on rotation event), reading secrets **once at startup**, using Key Vault **references/CSI mounts** instead of per-request calls, and for crypto, **envelope encryption** (cache a data key, unwrap once) instead of calling the vault for every encrypt. Split load across **multiple vaults** (per app/region), use retry with exponential backoff (SDK defaults), and check the **ServiceApiHit/SaturationShield** metrics and `AuditEvent` logs for chatty clients. Never add a global shared vault for everything.

**Q11. How do you monitor and detect abuse of Key Vault?**
**A:** Enable **diagnostic settings** (**Monitoring → Diagnostic settings → + Add → AuditEvent → Log Analytics**) and query, e.g. `AzureDiagnostics | where ResourceProvider == "MICROSOFT.KEYVAULT" | where OperationName in ("SecretGet","SecretList") | summarize count() by CallerIPAddress, identity_claim_appid_g`. Alert on: **access from unexpected IPs/identities, failed authorization spikes, bulk `SecretList`/`SecretGet`, key/secret deletes, permission model or network changes** (Activity Log), and **availability/latency** metrics. Turn on **Defender for Key Vault**, send logs to Sentinel, use **Event Grid** for near-expiry notices, and review access quarterly (Access Reviews on the RBAC groups).

**Q12. Standard vs Premium vs Managed HSM: which do you choose, and what are BYOK and secure key release?**
**A:** **Standard**: software-protected keys, secrets and certificates for most apps. **Premium**: **HSM-protected keys** (FIPS 140 validated) in a multi-tenant vault, a good default for CMK with moderate compliance. **Managed HSM**: **single-tenant, FIPS 140-3 Level 3**, customer-controlled **security domain**, local RBAC, higher assurance and throughput for regulated industries (finance, health, government) and large CMK estates. **BYOK** imports a key generated in your on-prem HSM (wrapped key transfer), so the plaintext never leaves your control. **Secure key release** only releases a key to an attested confidential environment (Confidential VMs/containers), supporting confidential computing designs.
