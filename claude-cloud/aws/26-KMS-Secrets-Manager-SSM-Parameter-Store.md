# 26. AWS KMS, Secrets Manager and SSM Parameter Store

## Main Service – Key Management and Secrets Management
**AWS KMS (Key Management Service)** is a managed service for **creating and controlling cryptographic keys**, backed by **FIPS 140-3 validated HSMs**, where key material **never leaves KMS in plaintext**. Services (S3, EBS, RDS, DynamoDB, Lambda, Secrets Manager and others) call KMS to encrypt/decrypt, using **envelope encryption**, with every use audited in **CloudTrail**. **AWS Secrets Manager** stores, encrypts (KMS), **rotates** and controls access to **secrets** (database credentials, API keys), and **SSM Parameter Store** is a hierarchical store for **configuration and secure strings** (cheaper, with no native rotation). Together they provide **encryption at rest, secret hygiene and separation of duties** for production workloads.

---

## Entities and Sub-Entities

### AWS KMS

#### 1. KMS Key Types and Ownership
- **AWS owned keys** (service-internal, invisible, free), **AWS managed keys** (`aws/s3`, `aws/ebs`, `aws/rds`, created per service/account, free, automatic rotation, **key policy not editable**, can't be shared cross-account), and **customer managed keys (CMKs)** (you control the key policy, rotation, enable/disable, deletion, cross-account sharing; **$1/key/month + requests**).
- Use **customer managed keys** for compliance, cross-account sharing, fine-grained access and audit. The term is now "**KMS key**" (CMK is the older name).

#### 2. Symmetric, Asymmetric and HMAC Keys
- **Symmetric** (AES-256-GCM, the default, used for **encrypt/decrypt and data key generation**; most AWS integrations require symmetric keys). **Asymmetric** (RSA 2048–4096 / ECC for **sign/verify** or encrypt/decrypt with the public key usable outside AWS). **HMAC** keys (generate/verify MACs).
- Direct `Encrypt` handles **up to 4 KB** only, so larger data uses **envelope encryption**.

#### 3. Envelope Encryption and Data Keys
- **`GenerateDataKey`** returns a **plaintext data key** (used locally to encrypt the data with AES and then discarded from memory) and the **same key encrypted under the KMS key** (stored next to the data). To decrypt, call **`Decrypt`** on the encrypted data key to get the plaintext key back. The master key never leaves KMS, and only small calls hit KMS (fast and cheap).
- The **AWS Encryption SDK** and **data key caching** automate this (and reduce KMS calls). S3, EBS, RDS and others use it internally.

#### 4. Key Policies, IAM and Grants (Authorization Model)
- The **key policy is the primary access control** (required, and each key has exactly one). By default the statement allowing the **account root** `kms:*` **enables IAM policies** to grant access. Without it, **IAM policies alone have no effect**. Common split: **Key administrators** (create/manage, no use) vs **Key users** (`Encrypt/Decrypt/GenerateDataKey`) vs service principals via conditions.
- **Grants** are temporary, programmatic delegation (e.g., EBS/RDS/Lambda use grants to use your key, retire when done). **Condition keys**: `kms:ViaService` (only via S3 in a region), `kms:CallerAccount`, `kms:EncryptionContext:*`, `aws:PrincipalOrgID`, `kms:GrantIsForAWSResource`.

#### 5. Encryption Context and Auditing
- **Encryption context** is a set of non-secret key-value pairs bound to a ciphertext as **additional authenticated data (AAD)** (e.g., `{"app":"payments","tenant":"123"}`), and it must match on decrypt. It appears in **CloudTrail**, so it's used for **audit and fine-grained policy** (`kms:EncryptionContext`).
- **CloudTrail logs every KMS API call** (who/what/when/which key/context), with EventBridge alerts for `ScheduleKeyDeletion`, `DisableKey`, `PutKeyPolicy`, and unusual `Decrypt` volume (data exfiltration signal).

#### 6. Key Rotation
- **Automatic rotation** for customer managed symmetric keys (**enabled by default period 365 days, configurable 90–2,560 days**), creating **new backing key material while the key ID/ARN stays the same**, and **old material is retained** to decrypt existing data (no re-encryption needed). **On-demand rotation** is also available, and AWS managed keys rotate automatically (yearly).
- **Asymmetric, HMAC, imported-material and custom-key-store keys** don't auto-rotate (manual: create a new key and **update the alias**). Rotation doesn't protect against a compromised key policy, so combine with least privilege.

#### 7. Aliases, Multi-Region Keys and Key Material Origins
- **Alias** (`alias/prod-orders`) is a friendly name pointing to a key (switch the alias to move apps to a new key without code changes). **Multi-Region keys** (`mrk-...`) are replicas with the **same key ID and material** in other regions, so you can **encrypt in one region and decrypt in another** (DR, Global Tables/Aurora Global, S3 CRR), though they're managed independently (policies, rotation per replica).
- **Key material origin**: KMS-generated (default), **External (BYOK import)**, **CloudHSM custom key store** (single-tenant HSMs you control) or **External Key Store (XKS)** (keys outside AWS, with latency/availability trade-offs).

#### 8. Key States, Deletion and Limits
- States: **Enabled, Disabled, PendingDeletion** (**waiting period 7–30 days**, can be cancelled, then keys are gone forever and all data encrypted with them is **unrecoverable**), PendingImport, Unavailable. **Disable first and watch for errors** before scheduling deletion, and alarm on deletion events.
- **Request quotas** (shared per account/region, e.g., 5,500–30,000 symmetric requests per second depending on the region) can cause **`ThrottlingException`** for heavy users (S3 SSE-KMS, DynamoDB, Lambda), so use **S3 Bucket Keys** and data key caching, and request quota increases if needed.

### AWS Secrets Manager

#### 9. Secrets, Versions and Staging Labels
- A **secret** (up to **64 KB**, JSON key-value or text) with **versions** identified by **staging labels**: **`AWSCURRENT`** (the active one), **`AWSPREVIOUS`**, and **`AWSPENDING`** (during rotation). Applications retrieve `AWSCURRENT` by default (`GetSecretValue`), so a rotation is transparent if clients refresh/cache correctly.
- Encrypted with a **KMS key** (default `aws/secretsmanager` or your CMK; use a CMK for cross-account sharing), tagged, and **deletion requires a recovery window (7–30 days)**. **Replication** of secrets across regions supports DR/multi-region apps.

#### 10. Automatic Rotation
- A **rotation Lambda** runs 4 steps: **`createSecret`** (new value as `AWSPENDING`), **`setSecret`** (apply in the DB/service), **`testSecret`** (verify the new credentials), **`finishSecret`** (move `AWSCURRENT`). AWS provides **managed rotation** templates for **RDS/Aurora/Redshift/DocumentDB** and **managed external secrets** for some SaaS partners, with schedules (rate/cron) and rotation windows.
- Strategies: **single-user** (simple, brief inconsistency window) vs **alternating users** (two DB users swap, **zero-downtime**, recommended for production), and the rotation function needs **network access (VPC/VPC endpoint for Secrets Manager)** to the database. For RDS, **managed master user password** (`ManageMasterUserPassword`) lets RDS/Aurora create and rotate the master secret automatically.

#### 11. Access Control and Sharing
- **IAM policies** (identity-based) plus **resource-based policies** on the secret (cross-account access), constrained by `secretsmanager:ResourceTag`, `aws:PrincipalOrgID`, VPC endpoint conditions (`aws:SourceVpce`), and a **KMS key policy** that allows the accessing principals/services (a frequent cross-account failure).
- **Consumption patterns**: SDK call with **caching** (`aws-secretsmanager-caching` libraries), the **Lambda extension**, **ECS task definition `secrets`** (injected as env vars at start via the execution role), and **EKS** via **Secrets Store CSI Driver + AWS provider (ASCP)** or **External Secrets Operator**, syncing into Kubernetes Secrets/volumes, using Pod Identity/IRSA.

### SSM Parameter Store

#### 12. Parameters, Tiers and Types
- A **parameter** has a **name (path hierarchy `/app/prod/db/host`)**, type **`String`**, **`StringList`** or **`SecureString`** (**KMS-encrypted** with `aws/ssm` or your CMK), **versions** and **labels**. **Standard tier**: up to 4 KB, 10,000 parameters/account/region, **free**. **Advanced tier**: up to 8 KB, 100,000 parameters, **parameter policies** (expiration/notification/no-change alerts), cross-account sharing through RAM, and a small monthly fee.
- **Throughput**: default ~40 TPS for standard (higher-throughput setting is paid up to thousands of TPS), so cache in apps. **`GetParametersByPath`** fetches a whole hierarchy (recursive). **Public parameters** (e.g., `/aws/service/ami-amazon-linux-latest/...`, EKS optimized AMI IDs) provide always-current AMI IDs.

#### 13. Parameter Store Access, Integrations and Limits
- **IAM path-based access** (`arn:aws:ssm:*:*:parameter/app/prod/*`), **EventBridge** events on parameter changes (trigger config refresh), **CloudFormation** (`AWS::SSM::Parameter::Value<String>` and `{{resolve:ssm:...}}`), **Lambda/ECS** (`valueFrom` SSM ARN), **EKS** (CSI driver/External Secrets), **CodeBuild** (`parameter-store` in buildspec), and **Terraform** `aws_ssm_parameter`.
- **No built-in rotation** (use Secrets Manager for credentials that must rotate), and `SecureString` values aren't hidden from anyone with `ssm:GetParameter` + `kms:Decrypt`, so scope both permissions.

### Choosing and Governing

#### 14. Secrets Manager vs Parameter Store (and KMS direct)
- **Secrets Manager**: purpose-built for **credentials with rotation**, resource policies and cross-account/region replication; **$0.40 per secret/month + API calls**. **Parameter Store**: config and static secrets, hierarchy, **cheaper/free**, no rotation, simpler. **KMS directly**: encrypting data/keys, not storing secrets.
- Rule of thumb: **DB passwords/API keys that rotate → Secrets Manager**, **app config/feature flags/AMI IDs/non-rotating secrets → Parameter Store (SecureString if sensitive)**, and **data encryption → KMS** (via service integrations).

#### 15. Governance, Monitoring and Cost
- **Separation of duties**: key administrators ≠ key users ≠ secret readers; restrict `kms:ScheduleKeyDeletion`, `kms:PutKeyPolicy`, `kms:CreateGrant` with SCPs; use **Config** rules (`cmk-backing-key-rotation-enabled`, `secretsmanager-rotation-enabled-check`, `secretsmanager-secret-unused`) and **Security Hub** checks; **CloudTrail + EventBridge** alerts on key/secret changes; **Access Analyzer** for cross-account key/secret exposure.
- **Cost**: KMS keys $1/month each (use per-environment/per-data-domain keys, not per-resource), requests $0.03/10k (use **S3 Bucket Keys**, caching), Secrets Manager per-secret fees (consolidate related values in one JSON secret, delete unused), and Parameter Store free tier for config.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a customer managed KMS key with separation of duties from the console? Step by step.**
**A:** **KMS → Customer managed keys → Create key** → **Key type: Symmetric**, **Key usage: Encrypt and decrypt**, **Advanced options**: Key material origin **KMS**, Regionality **Single-Region** (or **Multi-Region** for DR) → **Next** → **Alias** `alias/prod-orders`, description, tags (`env`, `owner`) → **Next → Define key administrative permissions** (select the platform/security admin role: manage but not use) → **Next → Define key usage permissions** (the app roles and, for cross-account, **Add another AWS account**) → **Next → Review the generated key policy** → **Finish**. Then **Key rotation → Enable automatic rotation (365 days)**. Reference the key by **alias** in IaC and keep the policy under version control.

**Q2. Explain envelope encryption. Why not encrypt everything directly with KMS?**
**A:** Direct `Encrypt` supports only **4 KB** and every call is a network round trip with quota/cost. With **envelope encryption**, the app calls **`GenerateDataKey`** once, gets a **plaintext data key and an encrypted copy**, encrypts the large data locally with AES-256, **stores the encrypted data key beside the ciphertext**, and wipes the plaintext key. To decrypt it calls KMS `Decrypt` for the data key and decrypts locally. Benefits: unlimited data size, high performance, few KMS calls, the **master key never leaves KMS**, and per-object keys reduce blast radius. S3, EBS, RDS, DynamoDB and Secrets Manager all use this, and the **Encryption SDK** implements it for apps.

**Q3. A Lambda/EC2 in account B gets `AccessDeniedException` decrypting data encrypted by a key in account A. How do you fix it?**
**A:** Cross-account KMS needs **both sides to allow**: (1) the **key policy in account A** must allow the **account B principal** (root of B or a specific role) the required `kms:Decrypt`/`GenerateDataKey` actions (and the **key must be a customer managed key**, not `aws/*`), and (2) an **IAM policy in account B** must grant the role the same actions on the key's ARN. Also check conditions (`kms:ViaService`, `aws:PrincipalOrgID`, encryption context mismatch), the key's **state** (disabled/pending deletion) and **region** (a multi-Region key replica has its own policy), and for services (S3/SQS/SNS) the **service principal** permissions. Use **CloudTrail** `errorMessage` and the **IAM Policy Simulator**.

**Q4. Someone scheduled a key deletion (or a key got disabled) and the apps are failing. What do you do?**
**A:** If it is in **PendingDeletion** (7–30 days wait), immediately **Cancel key deletion** (KMS → key → **Key actions → Cancel key deletion**), then **Enable** the key (cancel puts it in a Disabled state). Data encrypted with a deleted key is **unrecoverable**, so this is a critical incident. Afterwards: review CloudTrail (`ScheduleKeyDeletion`, who/why), add an **SCP/key policy denying `kms:ScheduleKeyDeletion`/`DisableKey` for non-security roles**, and EventBridge alerts on key state changes. Process: **disable first, monitor for failures for weeks** (watch `Decrypt` errors/CloudTrail usage), then schedule deletion with a 30-day window and approvals.

**Q5. S3 with SSE-KMS shows high KMS cost or throttling. How do you reduce it?**
**A:** Enable **S3 Bucket Keys** (a bucket-level key from KMS generates data keys for objects, cutting KMS requests by up to ~99%), set it in **S3 → bucket → Properties → Default encryption → SSE-KMS → Bucket Key: Enable** (new objects, or copy to apply to existing). For other workloads use **data key caching**/the Encryption SDK, batch operations, avoid per-object CMK use patterns where unneeded (SSE-S3 for non-sensitive data), spread across keys only if quota is a concern, and request a **KMS quota increase** for sustained high rates. Monitor `ThrottlingException` and KMS usage metrics (`CloudTrail`/CloudWatch).

**Q6. How does KMS key rotation work, and does it require re-encrypting data?**
**A:** Automatic rotation creates **new backing key material** for the same KMS key (same key ID/ARN/alias/policy) on the configured period (e.g., 365 days, or 90–2,560 days), **retaining old material** to decrypt existing ciphertexts, so **no re-encryption is needed and apps don't change**. New encryptions use the latest material. It doesn't rotate **asymmetric/HMAC/imported/custom-store** keys, where you'd **create a new key and repoint the alias** (and re-encrypt data as needed). For compromised keys, rotation isn't enough: disable the key, create a new one, and re-encrypt critical data.

**Q7. How do you store and rotate database credentials with Secrets Manager? Step by step.**
**A:** **Secrets Manager → Store a new secret → Credentials for Amazon RDS database** → enter the username/password, choose the **encryption key (your CMK)** and the **RDS/Aurora instance** → **Next** → **Secret name** `prod/orders/db`, tags, **resource permissions** → **Next → Configure rotation: Enable automatic rotation**, schedule (e.g., every 30 days), **Rotation function: Create a rotation function** (single-user or the **alternating users** strategy), the Lambda in the **VPC with a Secrets Manager VPC endpoint/SG access to the DB** → **Next → Store**. Apps read `AWSCURRENT` via the SDK with **caching and retry-on-auth-failure** (refresh the secret when the DB rejects credentials). For new RDS clusters just tick **Manage master credentials in AWS Secrets Manager**.

**Q8. Secrets Manager vs Parameter Store: when do you use each?**
**A:** **Secrets Manager** when you need **automatic rotation**, **resource policies/cross-account sharing**, **multi-region replication**, versioning with staging labels and audit-friendly secrets (DB credentials, third-party API keys, OAuth client secrets), at **$0.40/secret/month**. **Parameter Store** for **configuration and rarely changing/non-rotating secrets** (feature flags, endpoints, AMI IDs, `SecureString` tokens) with a **free standard tier**, hierarchical paths and simple IAM path policies. Many teams use both: Parameter Store for config and Secrets Manager for credentials, and **avoid putting secrets in env vars/images/Git** altogether.

**Q9. How do you deliver secrets securely to EKS, ECS and Lambda workloads?**
**A:** **ECS**: `secrets: [{ name, valueFrom: <secret/param ARN> }]` in the task definition, resolved at start by the **execution role** (restart/redeploy to refresh). **Lambda**: fetch at init with the SDK plus caching, or the **Secrets Manager/Parameter Store Lambda extension** (a local cache), via the function's execution role, and avoid plaintext env vars for secrets. **EKS**: **External Secrets Operator** (a `SecretStore` using Pod Identity/IRSA, `ExternalSecret` syncs to a Kubernetes Secret with refresh interval) or the **Secrets Store CSI Driver + ASCP** (mount as files, optional sync), plus **envelope encryption of etcd Secrets with KMS** and RBAC. In all cases: least-privilege IAM per workload, VPC endpoints, rotation, audit via CloudTrail.

**Q10. How do you use multi-Region KMS keys and secret replication for disaster recovery?**
**A:** Create a **multi-Region primary key** (`mrk-...`) and **replicate** it to the DR region (**KMS → key → Regionality → Create replica key** or via IaC), so data encrypted in region A (e.g., Aurora Global, DynamoDB Global Tables, S3 CRR with re-encrypt, replicated secrets) can be decrypted in region B with the same key identity. Configure each replica's **key policy** independently, and enable **Secrets Manager replication** to the DR region (choosing the replica's KMS key). Test that the DR workloads can decrypt and read the secrets, and remember each replica rotates/changes on its own settings and incurs its own cost.

**Q11. How do you detect and respond to leaked secrets or suspicious key usage?**
**A:** Prevention: pre-commit/CI secret scanning (gitleaks, GitHub push protection), no static keys (OIDC/roles), short-lived credentials. Detection: **CloudTrail + EventBridge** for anomalies (`Decrypt` spikes, `GetSecretValue` from unexpected principals/IPs, `PutKeyPolicy`, `ScheduleKeyDeletion`), **GuardDuty** (`CredentialAccess`/`Exfiltration` findings), **Access Analyzer** (external access), **Config** rules (rotation enabled, unused secrets), **Macie** for secrets in S3. Response: **rotate immediately** (Secrets Manager `RotateSecret`), revoke sessions (deny policy with `aws:TokenIssueTime`), review CloudTrail for usage, patch the leak root cause, and record a post-incident review.

**Q12. How do you manage cost and sprawl for keys and secrets across 100 accounts?**
**A:** **Keys**: a small number of CMKs per **data classification/environment/account** (not per resource), shared via key policies, use **S3 Bucket Keys** and caching to cut request fees, and delete unused keys with the safe process. **Secrets**: group related values into one JSON secret, remove unused ones (Config `secretsmanager-secret-unused`), prefer **Parameter Store** for non-rotating config, and track the cost through tags (`app`, `owner`). Standardize via **IaC modules** (key + alias + policy + rotation + alarms), **SCPs and guardrails** (no deletion/disable by non-security roles), centralized monitoring in a **security tooling account**, and periodic reviews with **Access Analyzer unused access** and Config.
