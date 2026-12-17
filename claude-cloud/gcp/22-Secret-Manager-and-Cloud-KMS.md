# 22. Secret Manager and Cloud KMS

## Main Service – Secret Manager
Secret Manager is GCP's **managed service for storing, versioning, accessing and auditing secrets** (API keys, DB passwords, certificates, tokens). Secrets are **encrypted at rest with AES-256** (Google-managed keys or **CMEK**), access is controlled with **IAM per secret**, and every access is recorded in **Cloud Audit Logs**. It supports **immutable versions, aliases, rotation notifications, replication policies (automatic/user-managed/regional secrets)**, TTL/expiration, and native integration with **GKE (CSI driver/add-on), Cloud Run, Cloud Functions and Cloud Build**.

## Main Service – Cloud KMS
Cloud KMS is GCP's **managed cryptographic key service**. It creates, stores, rotates and uses **symmetric and asymmetric keys** for **encrypt/decrypt, sign/verify and MAC**, without ever exposing key material. It offers several **protection levels**: **SOFTWARE**, **HSM** (FIPS 140-2 Level 3 Cloud HSM), **EXTERNAL / EXTERNAL_VPC** (Cloud External Key Manager, where keys stay outside Google). It is the root of **CMEK** (customer-managed encryption keys) for GCS, BigQuery, Cloud SQL, GKE, Pub/Sub, disks and more, through **envelope encryption**.

---

## Entities and Sub-Entities – Secret Manager

### 1. Secret
- A **logical container** (`projects/P/secrets/NAME`) holding metadata: **replication policy, labels, annotations, rotation schedule, expiration (TTL), Pub/Sub topics, CMEK config, version aliases**. **IAM is applied at the secret level.**
- **Regional secrets**: secrets **pinned to a single region** (`projects/P/locations/REGION/secrets/NAME`) for strict data residency.

### 2. Secret Version
- An **immutable payload** (up to **64 KiB**) with a version number (1, 2, 3…) and state: **ENABLED** (accessible), **DISABLED** (can be re-enabled, used for safe rollback testing), **DESTROYED** (payload permanently deleted).
- **`latest` alias**: resolves to the newest enabled version. **Pin specific versions** for critical workloads, and use `latest` only when rotation should take effect automatically.
- **Delayed destruction**: a configurable window before a destroy takes effect, which protects against accidental or malicious deletion.

### 3. Version Aliases
- Custom **named pointers** (e.g., `prod` → version 7, `canary` → version 8) to **roll out rotated secrets gradually** and roll back by re-pointing the alias.

### 4. Replication Policy
- **Automatic**: Google replicates the payload across regions (highest availability, no location control). **User-managed**: you choose the replica regions (data residency + HA), optionally with **per-region CMEK keys**. Cannot be changed after creation.

### 5. Rotation
- **Rotation schedule** (`next_rotation_time` + `rotation_period`) **sends notifications to Pub/Sub topics**. **Secret Manager does not rotate the value itself**: a **Cloud Run/Function rotator** creates the new credential in the target system (DB, API provider) and **adds a new version**.
- **Event notifications**: Pub/Sub messages for `SECRET_VERSION_ADD`, `SECRET_ROTATE`, `SECRET_VERSION_DESTROY` and similar, used for automation and auditing.

### 6. Access Control and Audit
- **`roles/secretmanager.secretAccessor`** (read the payload): grant **per secret to the workload SA** only. **`secretVersionAdder`** (rotation automation), **`secretVersionManager`**, **`viewer`** (metadata only, no payload), **`admin`**.
- **IAM Conditions** (e.g., by secret name prefix/tag), **Audit logs** (Data Access logs show **who accessed which secret version**), and **VPC-SC** support.

### 7. Consumption Patterns
- **Cloud Run/Functions**: mount as an **env var (resolved at instance start)** or a **volume file (fetched on read, so rotation is picked up)**. **Cloud Build**: `availableSecrets`.
- **GKE**: the **Secret Manager add-on / Secrets Store CSI driver** mounts secrets as **files in pods** using **Workload Identity**. Or **External Secrets Operator** syncs them into K8s Secrets. Or apps read them **directly through the client library**.
- **Never** bake secrets into images, env literals in Git, Terraform state (where avoidable) or plain K8s Secrets in Git.

---

## Entities and Sub-Entities – Cloud KMS

### 8. Key Ring
- A **regional or multi-regional grouping of keys** (`projects/P/locations/L/keyRings/R`), used for **organization and IAM inheritance**. **Key rings and keys cannot be deleted** (only key versions can be destroyed), so name them carefully.
- **Location matters**: the CMEK key must be in a **location compatible with the resource it protects** (e.g., a regional bucket in `asia-south1` needs a key in `asia-south1`).

### 9. CryptoKey (Key)
- A named key with a **purpose**: `ENCRYPT_DECRYPT` (symmetric AES-256-GCM, the most common for CMEK), `ASYMMETRIC_SIGN` (RSA/EC/PQC signing for Binary Authorization, code signing, JWT), `ASYMMETRIC_DECRYPT` (RSA-OAEP), `MAC` (HMAC), `RAW_ENCRYPT_DECRYPT`.
- **Protection level**: **SOFTWARE**, **HSM** (Cloud HSM, FIPS 140-2 L3), **EXTERNAL / EXTERNAL_VPC** (Cloud EKM, key held by a third-party KMS such as Thales/Fortanix; Google never sees it).
- **Rotation period** (symmetric keys, e.g., 90 days): automatically **creates a new primary version**. Old versions stay available to **decrypt existing data**.

### 10. CryptoKey Version
- The **actual key material** with states: **ENABLED**, **DISABLED** (instantly blocks use, so data becomes **inaccessible** until re-enabled), **DESTROY_SCHEDULED** (default **30-day** waiting period, configurable), **DESTROYED** (data encrypted with it is **cryptographically lost**).
- **Primary version**: used for new encryptions (symmetric). Decryption automatically uses the version recorded in the ciphertext.
- **Key import**: bring your own key material (BYOK) through import jobs (wrapped with an RSA key).

### 11. Envelope Encryption and CMEK
- Data is encrypted with a **Data Encryption Key (DEK)**, and the DEK is **wrapped by a Key Encryption Key (KEK)** in KMS. Services store only the wrapped DEK. This avoids sending bulk data to KMS and allows **instant crypto-shredding** by disabling/destroying the KEK.
- **CMEK**: GCP services use **your KMS key as the KEK**. The **service agent** of each service (e.g., `service-NUM@gs-project-accounts.iam`) needs **`roles/cloudkms.cryptoKeyEncrypterDecrypter`** on the key.
- **Autokey**: **automatically provisions CMEK keys** per resource/project in a dedicated key project when resources are created. Simplifies CMEK at scale.

### 12. IAM and Separation of Duties
- **`cloudkms.admin`** (manage keys, **cannot use** them), **`cryptoKeyEncrypterDecrypter`** (use the key, **cannot manage** it), `signerVerifier`, `viewer`. **Separate key admins from data owners and users.**
- Best practice: a **dedicated KMS project** (centralized security team) with keys used cross-project by service agents. Org policies **`gcp.restrictNonCmekServices`** (require CMEK) and **`gcp.restrictCmekCryptoKeyProjects`** (only allowed key projects).

### 13. Key Access Justifications and Monitoring
- **Key Access Justifications (KAJ)** (with Cloud EKM/Assured Workloads): every key access request **comes with a reason** (e.g., customer-initiated, Google admin access), and policy can **deny** some reasons.
- **Audit logs** for key admin actions and (Data Access) crypto operations, **KMS inventory / key usage tracking** (which resources are protected by which key), and alerts on **disable/destroy** events.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a secret and grant a Cloud Run service access from the Console? Step by step.**
**A:** ☰ **Security → Secret Manager** → **+ CREATE SECRET** → **Name** (`db-password`) → **Secret value** (type or upload) → **Replication policy**: automatic or **Manually manage locations** (pick regions) → optionally **Encryption: CMEK**, **Set rotation period** + Pub/Sub topic, labels → **CREATE SECRET**. Select the secret → **PERMISSIONS** tab → **GRANT ACCESS** → principal: the **Cloud Run service's SA** → role **Secret Manager Secret Accessor** → **SAVE**. In Cloud Run: **Edit & deploy new revision** → **Variables & Secrets** → **REFERENCE A SECRET** → choose the secret, **Exposed as: mounted volume** (picks up rotation) or env var, **version: latest** → **DEPLOY**.

**Q2. How do you create a KMS key and use it as CMEK for a GCS bucket?**
**A:** ☰ **Security → Key Management** → **+ CREATE KEY RING** → name + **Location: asia-south1** (same as the bucket) → **CREATE**. Then **+ CREATE KEY** → name → **Protection level: Software/HSM** → **Purpose: Symmetric encrypt/decrypt** → **Rotation period: 90 days** → **CREATE**. Grant the **Cloud Storage service agent** (`service-PROJECT_NUM@gs-project-accounts.iam.gserviceaccount.com`) **Cloud KMS CryptoKey Encrypter/Decrypter** on the key. Bucket → **CONFIGURATION** → **Encryption type: EDIT** → **Cloud KMS key** → select the key → **SAVE**. New objects are encrypted with that key.

**Q3. How do you implement automatic DB password rotation with Secret Manager?**
**A:** Set a **rotation schedule** on the secret (e.g., every 30 days) with a **Pub/Sub topic**. A **Cloud Run rotator** subscribes to it: 1) generates a strong password, 2) **sets it on Cloud SQL** for a **second user** (the **dual-user/alternating pattern** means no downtime), 3) **adds a new secret version**, 4) tests connectivity, 5) disables the old version after a grace period. Apps read it as a **volume mount/`latest`** or re-fetch on auth failure. **Better still**: use **Cloud SQL IAM database authentication** and remove passwords completely.

**Q4. How do GKE pods consume secrets securely from Secret Manager?**
**A:** Enable the **Secret Manager add-on** (Secrets Store CSI driver + GCP provider) on the cluster: Cluster → **EDIT** → **Security → Secret Manager: Enable**. Use **Workload Identity**: grant the pod's **KSA principal** `secretAccessor` on **specific secrets**. Create a **`SecretProviderClass`** listing the secrets/versions, and mount it as a **CSI volume** in the pod (files under `/var/secrets`). Rotation is picked up through the CSI rotation interval. The alternative is **External Secrets Operator** syncing into K8s Secrets (then enable **application-layer secrets encryption with KMS** for etcd). Never commit plain K8s Secrets to Git.

**Q5. What is envelope encryption and why do GCP services use it with CMEK?**
**A:** Data is encrypted locally with a **DEK** (fast, AES-256), and the DEK is **encrypted (wrapped) by the KEK** held in Cloud KMS. Only the **wrapped DEK** is stored with the data. Benefits: **performance** (bulk data never goes to KMS), **scalability**, a **small blast radius** (one DEK per chunk/object), and **centralized control**: **disabling the KEK makes all the data unreadable instantly** (crypto-shredding), and **rotation** only re-wraps DEKs or applies to new data. CMEK simply means **you own the KEK** in your KMS project.

**Q6. Someone accidentally disabled a CMEK key and production services are down. What happens and how do you recover?**
**A:** Every service using that key **can no longer decrypt**: GCS objects and BigQuery tables become unreadable, and Cloud SQL/GKE/disks can fail or shut down. **Recovery**: immediately **re-enable the key version** (☰ Key Management → key → version → **ENABLE**). Most services recover automatically (some need restarts). If it is **DESTROY_SCHEDULED**, **RESTORE** it within the waiting period (default 30 days). Data is permanently lost after destruction. **Prevent it**: separate **key admin** roles, **IAM Deny** on `cryptoKeyVersions.destroy/disable` except break-glass, **alerts on disable/destroy audit events**, and a longer destroy waiting period.

**Q7. How do you design CMEK at scale for 200 projects?**
**A:** Use **centralized KMS projects** per environment/region (`kms-prod-asia-south1`) owned by the security team, **key rings per data domain/service**, and one key per resource type (GCS/BQ/SQL), with **90-day rotation**. Enable **Cloud KMS Autokey** to **auto-create keys and IAM bindings** when resources are created. Org policies: **`gcp.restrictNonCmekServices`** (enforce CMEK for sensitive folders) and **`gcp.restrictCmekCryptoKeyProjects`** (only approved KMS projects). Keep **key usage inventory** and audit alerts. Use **HSM** for regulated data and **EKM** where you need control outside Google.

**Q8. Secret Manager vs Cloud KMS – what's the difference and when do you use each?**
**A:** **Secret Manager** **stores and returns secret values** (passwords, API keys, certs) to authorized workloads. The app **gets the plaintext** to use it. **Cloud KMS** **never reveals key material**: it **performs cryptographic operations** (encrypt/decrypt/sign) on your behalf and protects **other data** through CMEK. Use Secret Manager for **credentials an app needs**, and KMS for **encryption keys, CMEK, signing** (Binary Authorization attestations, JWT signing, code signing). They work together: **Secret Manager secrets can themselves be CMEK-encrypted** with a KMS key.

**Q9. How do you detect and respond to a leaked secret (e.g., an API key pushed to GitHub)?**
**A:** **Detect**: **GitHub secret scanning / push protection**, CI scanners (gitleaks/trufflehog), and Secret Manager **audit logs** for unusual access. **Respond**: **rotate immediately**: create a new credential at the provider, **add a new secret version**, roll out (aliases/`latest`), **revoke/disable the old credential**, and **disable the old secret version**. Rewrite Git history if needed, but treat the leaked secret as compromised no matter what. Review the audit logs for misuse during the exposure window. **Prevent**: keyless auth (WIF, IAM DB auth), short-lived tokens, and secrets only through Secret Manager.

**Q10. How do you secure Secret Manager access across a product company?**
**A:** **One secret per credential**, with **IAM at the secret level** (no project-wide `secretAccessor`). **Each workload has its own SA**, so access is scoped exactly. Use **labels/naming conventions** (`team-env-purpose`), **CMEK** for regulated secrets, **user-managed replication/regional secrets** for residency, and a **VPC-SC perimeter**. Turn on **Data Access audit logs** with alerts on access from unexpected principals. Set **expiration/TTL** for temporary secrets, **rotation schedules** with automation, and **delayed destruction**. Manage secret *containers* and IAM in **Terraform**, but **inject values outside of state** (rotator or pipeline) so plaintext never sits in Terraform state.
