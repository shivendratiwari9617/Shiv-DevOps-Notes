# 2. AWS IAM (Identity and Access Management)

## Main Service – AWS IAM
IAM is AWS's global control-plane service for **authentication (who you are)** and **authorization (what you can do)**. Every API call is signed (SigV4), and AWS evaluates it against identity policies, resource policies, permission boundaries, SCPs and session policies. The result is **implicit deny by default, explicit allow needed, and explicit deny always wins**. IAM is free and is **global**, not regional. The modern approach is **no long-lived keys**: use roles, STS temporary credentials, Identity Center and OIDC federation.

---

## Entities and Sub-Entities

### 1. Root User
- The email-based super-identity of an account, with unrestricted access (SCPs apply to it in member accounts, but not in the management account). Use it only for a few tasks (close the account, change the support plan, fix a locked-out S3/SQS policy).
- Enable **MFA**, delete access keys and never use it day-to-day. In an Organization, use centralized root access management to remove member-account root credentials.

### 2. IAM Users
- A long-lived identity with a console password and/or up to **2 access keys** (`AKIA...`). It is a legacy pattern. Use it only for break-glass or tools that cannot assume roles.
- Control the risk with MFA, **key rotation**, the **credential report**, and **Access Advisor** (last-used data) to remove unused users and keys.

### 3. IAM Groups
- A collection of users used only to **attach policies** to many users at once. A group is **not a principal**, so you cannot reference it in a resource policy or trust policy, and groups cannot be nested.
- In modern setups, groups live in the IdP/Identity Center instead.

### 4. IAM Roles
- An identity **without permanent credentials**, which is **assumed** by a trusted principal and returns temporary credentials (15 min–12 h) from STS. Used by EC2, Lambda, EKS pods, CI/CD, cross-account and federated users.
- A role has two policy parts: a **Trust Policy** (who can assume it) and **Permission Policies** (what it can do once assumed).
- **Instance Profile** is the container that passes a role to an EC2 instance. Credentials come from the IMDS (use **IMDSv2**).

### 5. IAM Policies (types and structure)
- JSON documents with `Version`, and `Statement[]` of `Effect`, `Action`/`NotAction`, `Resource`/`NotResource`, `Principal` (resource/trust policies only) and `Condition`.
- **Types**: AWS-managed, **customer-managed** (reusable, versioned up to 5), **inline** (embedded, 1:1), **resource-based**, **permissions boundary**, **SCP/RCP**, **session policy**, **ACLs**.
- **Conditions** make policies precise, e.g. `aws:SourceIp`, `aws:RequestedRegion`, `aws:MultiFactorAuthPresent`, `aws:PrincipalOrgID`, `aws:ResourceTag/*` and `aws:PrincipalTag/*` (ABAC).

### 6. Policy Evaluation Logic
- Order: **explicit Deny** (any policy) → **SCP/RCP** must allow → **resource-based policy** (can allow same-account directly) → **permissions boundary** must allow → **session policy** must allow → **identity policy** must allow. Final default is deny.
- **Same account**: an identity policy OR a resource policy allow is enough (when no boundary). **Cross-account**: **both** the identity policy in the caller account and the resource policy in the owner account must allow.

### 7. Trust Policy and STS (Security Token Service)
- STS issues temporary credentials (`AccessKeyId`, `SecretAccessKey`, `SessionToken`). Key APIs: `AssumeRole` (cross-account/service), `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity` (OIDC/IRSA), `GetSessionToken`.
- **Cross-account**: the target role's trust policy names the source account/role, and the source needs `sts:AssumeRole` permission. Protect third-party access with **ExternalId** (confused deputy) and use **role chaining** carefully (limited to 1 h).
- **Session tags** and **source identity** pass the caller identity into CloudTrail for audit.

### 8. Permissions Boundary
- An **advanced managed policy that sets the maximum permissions** a user/role can have. Effective = identity policy ∩ boundary. It does not grant.
- Used to **delegate IAM administration safely**: let developers create roles for their apps only if the role has the team's boundary attached (enforced with a condition `iam:PermissionsBoundary`).

### 9. Service-Linked Roles and Service Roles
- **Service-linked role (SLR)**: predefined role owned by an AWS service (e.g., `AWSServiceRoleForElasticLoadBalancing`, EKS, Auto Scaling). You can view but not edit its permissions, and SCPs do not apply to it.
- **Service role**: a role you create for a service to assume (e.g., Lambda execution role, CodeBuild role, EKS cluster role). Always scope it to least privilege.

### 10. Identity Federation – SAML, OIDC, IAM Identity Center
- **IAM Identity Center (successor to AWS SSO)**: central workforce access via **Permission Sets → Groups → Accounts**. Integrates with an external IdP (Okta/Entra ID) via SAML + SCIM. It gives short-lived credentials (`aws sso login`).
- **IAM OIDC Identity Provider**: trusts an external OIDC issuer (GitHub Actions `token.actions.githubusercontent.com`, EKS cluster issuer, GitLab). The role trust policy uses `sts:AssumeRoleWithWebIdentity` with `sub` and `aud` conditions, so there are **no stored secrets in CI**.
- **IAM SAML Provider**: classic federation for enterprise SSO into the console.

### 11. IRSA and EKS Pod Identity (workload identity for Kubernetes)
- **IRSA (IAM Roles for Service Accounts)**: the EKS cluster has an OIDC issuer. A Kubernetes ServiceAccount is annotated with a role ARN, and the pod gets a projected token to call `AssumeRoleWithWebIdentity`.
- **EKS Pod Identity**: newer and simpler. An agent on each node supplies credentials from an **association** (cluster + namespace + service account + role), with no OIDC provider per cluster and easier cross-cluster reuse. Details in note #10 (EKS).

### 12. Attribute-Based Access Control (ABAC) and Tags
- Permissions are driven by **tags on principals and resources**, e.g. allow when `aws:PrincipalTag/team == aws:ResourceTag/team`. One policy scales to many teams and projects without policy updates.
- Needs a tagging governance model (Tag Policies, SCP to prevent changing the `team` tag).

### 13. Access Analyzer and Credential Hygiene
- **IAM Access Analyzer** has: **external access findings** (resources shared outside the zone of trust, e.g. S3, KMS, IAM roles, Lambda), **unused access findings** (unused roles/keys/permissions), **policy validation** and **policy generation** from CloudTrail activity (least-privilege policy).
- **Credential Report** (account-wide user status), **Access Advisor** (last accessed per service), **Password Policy**, and **MFA** types (passkey/FIDO2, authenticator app, hardware token).

### 14. Resource-Based Policies (examples)
- Attached to the resource, with a `Principal`. Examples: **S3 bucket policy**, **KMS key policy** (mandatory, the primary access control for KMS), **SQS/SNS policy**, **Lambda resource policy**, **ECR repository policy**, **Secrets Manager policy**.
- They allow **cross-account access without assuming a role**, and are the place for `aws:PrincipalOrgID` conditions that restrict to your organization.

### 15. Logging and Auditing for IAM
- **CloudTrail** records all IAM/STS calls (`AssumeRole`, `CreateAccessKey`, `AttachRolePolicy`). Alert on root login, console login without MFA, policy changes and access-key creation through EventBridge/CloudWatch.
- **AWS Config** rules (`iam-user-mfa-enabled`, `access-keys-rotated`, `iam-policy-no-statements-with-admin-access`) and **Security Hub** CIS benchmark checks give continuous compliance.

---

## Interview Questions – Product-Company Mindset

**Q1. Explain the IAM policy evaluation logic. How do you debug AccessDenied?**
**A:** By default everything is denied. An explicit Deny in any policy wins. Otherwise the request needs an allow from the identity policy or resource policy, and it must also pass any **SCP, permissions boundary and session policy**. For cross-account access, **both** sides need to allow. To debug: read the **CloudTrail** event (`errorMessage` says whether it is "explicit deny in a service control policy", "no identity-based policy allows" and so on) → use **IAM Policy Simulator** → check the SCP, boundary, resource policy and KMS key policy. Then fix the correct layer.

**Q2. How do you create an IAM role for EC2 with S3 read access from the console? Step by step.**
**A:** Open **IAM → Roles → Create role**. For **Trusted entity type** choose **AWS service**, use case **EC2** → **Next**. In the permissions page search and tick a policy (better: a customer-managed policy scoped to one bucket, not `AmazonS3FullAccess`) → **Next**. Enter the **Role name** (`ec2-app-s3-read`) and tags → **Create role**. Then in **EC2 → Instances → select the instance → Actions → Security → Modify IAM role** and pick it. Enforce **IMDSv2** on the instance.

**Q3. How do you set up cross-account access, e.g. a CI account deploying into a prod account?**
**A:** In the **prod** account: **IAM → Roles → Create role → AWS account → Another AWS account** → enter the CI account ID (or better, restrict to the exact role ARN in the trust policy) → optionally require **MFA/ExternalId** → attach a least-privilege deploy policy → **Create role**. In the **CI** account, give the pipeline role `sts:AssumeRole` on the prod role ARN. The pipeline calls `aws sts assume-role` and gets temporary credentials. Both sides must allow, and everything is logged in CloudTrail in both accounts.

**Q4. How do you let GitHub Actions deploy to AWS without storing access keys?**
**A:** Use **OIDC federation**. **IAM → Identity providers → Add provider → OpenID Connect** → Provider URL `https://token.actions.githubusercontent.com`, Audience `sts.amazonaws.com` → **Add provider**. Then **Create role → Web identity** → select that provider and audience → add a trust condition on `sub` (e.g. `repo:myorg/myrepo:ref:refs/heads/main` or `environment:prod`) → attach a scoped policy → **Create role**. In the workflow, use `aws-actions/configure-aws-credentials` with `role-to-assume` and `permissions: id-token: write`. Credentials are short-lived and there are no secrets to rotate.

**Q5. What are the differences between IRSA and EKS Pod Identity? Which do you choose?**
**A:** **IRSA** uses the cluster's OIDC provider, a ServiceAccount annotation and `AssumeRoleWithWebIdentity`. The trust policy is tied to each cluster's OIDC URL, so reuse across many clusters means editing trust policies (and there is a limit on OIDC providers per account). **Pod Identity** uses an agent add-on and an **association** (`aws eks create-pod-identity-association`), with the role trusting `pods.eks.amazonaws.com`, so one role works across clusters, and it supports session tags. For new clusters we choose **Pod Identity**, and IRSA remains for older versions or Fargate.

**Q6. What is a permissions boundary and when would you use it instead of an SCP?**
**A:** A boundary caps one user or role, and an SCP caps a whole account/OU. Use a boundary to **delegate IAM safely** inside an account. For example, the platform team allows developers `iam:CreateRole` only when the new role has `PermissionsBoundary=team-boundary` (enforced by the condition key `iam:PermissionsBoundary`), so they cannot escalate beyond it. Use SCPs for org-wide guardrails (regions, protect CloudTrail). Together they give defense in depth.

**Q7. How do you give 500 engineers access to many accounts without IAM users?**
**A:** Use **IAM Identity Center**. In the console go to **IAM Identity Center → Settings → Identity source → Change → External identity provider** (SAML + SCIM with Okta/Entra ID). Then **Permission sets → Create permission set** (e.g., `DevPowerUser`, 4 h session) and **AWS accounts → select accounts/OU → Assign users or groups → pick group + permission set → Submit**. The roles are provisioned in each account automatically. Engineers use `aws configure sso` / `aws sso login`, and offboarding in the IdP removes access everywhere.

**Q8. How do you implement least privilege at scale instead of using `AdministratorAccess`?**
**A:** Start from role-based permission sets, then tighten using data. Run **IAM Access Analyzer → Policy generation** against 90 days of CloudTrail to generate a scoped policy, review **Access Advisor** and **unused access findings** to remove unused permissions, and add conditions (region, MFA, source VPC, tags). Use **ABAC** to avoid a policy per team, **permissions boundaries** for delegation, and SCPs for guardrails. Review via a pipeline: policies are in Terraform, with `iam-policy-validator`/`checkov` in PR checks.

**Q9. Explain ABAC with an example. Why do product companies like it?**
**A:** Instead of one policy per team, tag people and resources with `team=payments`, and write one policy: `Allow ec2:* ` with `Condition: StringEquals { "aws:ResourceTag/team": "${aws:PrincipalTag/team}" }`. New teams and resources work without policy changes, so access scales with the number of teams. You must protect the tags themselves: deny `ec2:CreateTags/DeleteTags` on the `team` key for non-admins, and use Tag Policies to enforce values.

**Q10. A developer accidentally committed an access key to GitHub. What do you do?**
**A:** Treat it as an incident. **Deactivate** the key immediately (**IAM → Users → Security credentials → Make inactive**), check **CloudTrail** (filter by `accessKeyId`) for what it did, revoke active sessions (attach an inline `Deny` with `aws:TokenIssueTime` before now if it was a role), then delete the key and rotate any secrets it could read. Check GuardDuty findings (e.g., `UnauthorizedAccess`). Prevent a repeat with **git-secrets/gitleaks** in pre-commit and CI, **GitHub secret scanning**, and by removing IAM users in favour of roles and OIDC.

**Q11. How do you secure the root user and break-glass access?**
**A:** Put a hardware/passkey **MFA** on root, delete root access keys, store the credentials in a vault with two-person control, and alert via EventBridge on any `ConsoleLogin` by root. Use the Organizations **centralized root access** feature to remove root credentials in member accounts. For break-glass, keep one or two IAM roles/users that bypass the IdP (in case Identity Center or the IdP is down), protect them with MFA and alarms on every use, and test them quarterly.

**Q12. How do you restrict access to your S3 data to your organization only (data perimeter)?**
**A:** Combine layers. An **SCP** denies actions where `aws:ResourceOrgID` is not your org (so your principals cannot write to outside buckets), an **RCP** or bucket policy denies access when `aws:PrincipalOrgID` is not your org (so outsiders cannot read), and a **VPC endpoint policy** limits traffic to your org's resources. Also enable **S3 Block Public Access** at the account/org level and **Access Analyzer** to detect external sharing. This is the AWS "data perimeter" pattern, and it protects against both stolen credentials and mistakes.
