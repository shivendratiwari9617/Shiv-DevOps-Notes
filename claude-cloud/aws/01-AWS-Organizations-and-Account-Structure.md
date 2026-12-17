# 1. AWS Organizations and Account Structure

## Main Service – AWS Organizations (with Control Tower as the landing-zone layer)
AWS Organizations is the account-governance service. It groups many AWS accounts into a hierarchy of **Root → Organizational Units (OUs) → Accounts**. It gives you **consolidated billing**, central **policies** (SCPs, RCPs, tag, backup and declarative policies) and **trusted-service integration** (CloudTrail, Config, GuardDuty and others). The **AWS account is the hard isolation boundary** for IAM, quota, billing and blast radius, so product companies run **many accounts** (per workload, per environment) instead of one big account. **Control Tower** automates this with a pre-built, best-practice multi-account landing zone.

---

## Entities and Sub-Entities

### 1. Organization and Management Account
- The organization is created from one account, which becomes the **management account** (formerly "master/payer"). It is the only account that pays the bill and the only one that can create or close accounts and attach policies.
- **SCPs do NOT apply to the management account**, so never run workloads there. Keep it only for Organizations, billing and the Identity Center/Control Tower bootstrap.
- Two feature sets: **Consolidated billing only** and **All features** (needed for SCPs and most integrations). Always use **All features**.

### 2. Root (Organization Root)
- The top container of the hierarchy. Every OU and account is below it. Policies attached to the Root are inherited by **all** OUs and accounts.
- Not to be confused with the **root user** of an individual account (the email-based super-identity).

### 3. Organizational Units (OUs)
- Containers that group accounts so you can apply policies once. OUs can be nested up to **5 levels** below the root. An account belongs to exactly **one** OU or the Root.
- Recommended structure (AWS Security Reference Architecture): `Security`, `Infrastructure`, `Workloads (Prod / NonProd)`, `Sandbox`, `Policy Staging`, `Suspended`, `Deployments`, `Exceptions`.
- Design OUs by **security and compliance needs** (what policy applies), not by your company org chart.

### 4. Member Accounts
- Each account has a unique **12-digit Account ID**, a unique **email address**, an alias and its own IAM, VPCs and quota. Accounts are created in the Organizations console or API, or **invited** if they already exist.
- A new account gets the role **OrganizationAccountAccessRole** (trusts the management account) so admins can assume into it. It should be restricted or replaced by Identity Center access.
- **Closing an account** moves it to *Suspended*, and it is permanently deleted after **90 days** (post-closure period). There is a quota on closures per rolling 30 days.

### 5. Service Control Policies (SCPs)
- JSON guardrails that set the **maximum permissions** for accounts/OUs. An SCP **never grants** access. The effective permission = **IAM policy ∩ SCP (at every level from Root to the account)**.
- The default is the **FullAWSAccess** SCP (allow-list = everything). Common patterns: a **deny-list** (keep FullAWSAccess, add Deny statements such as deny non-approved regions, deny leaving the org, deny disabling CloudTrail/GuardDuty) or an **allow-list** (stricter, more work).
- SCPs affect **IAM users and roles (including the account root user)** in member accounts, but **not service-linked roles** and not the management account. Max size is **5,120 characters**, and a limited number can be attached to each target (5 by default).

### 6. Other Policy Types
- **Resource Control Policies (RCPs)**: guardrails on **resources** (e.g., S3, KMS, STS, SQS, Secrets Manager) that limit what external principals can do. This is a **data perimeter** control, so no one can share a bucket with an outside account even if the bucket policy allows it.
- **Declarative Policies**: enforce a **baseline configuration of a service** at the org level (e.g., block public access to EBS snapshots/AMIs, enforce IMDSv2 defaults) regardless of API calls.
- **Tag Policies** (enforce tag keys/values), **Backup Policies** (central AWS Backup plans) and **AI services opt-out policies**.

### 7. Consolidated Billing
- One bill for all accounts. Usage is **aggregated for volume discounts** (S3, data transfer) and **Reserved Instances / Savings Plans are shared** across accounts, with an option to disable sharing per account.
- Cost allocation: **Cost Allocation Tags**, **Cost Categories**, **Cost Explorer**, **Budgets** and **Cost and Usage Report (CUR)** to S3 for chargeback by account or tag.

### 8. Trusted Access and Delegated Administrator
- **Trusted access** lets an AWS service (CloudTrail, Config, GuardDuty, Security Hub, IAM Identity Center, RAM, StackSets and others) work across the org.
- **Delegated administrator** moves the day-to-day management of a service from the management account to a member account (e.g., Security account administers GuardDuty), so we keep the management account clean.

### 9. Organization CloudTrail and Centralized Logging
- An **organization trail** (created in the management or delegated account) logs **every account's** management events to one central S3 bucket in the Log Archive account. It cannot be altered by member accounts.
- Protect it with S3 Object Lock/bucket policy, KMS encryption and log file validation. Pair it with **AWS Config aggregator** for central compliance data.

### 10. AWS RAM (Resource Access Manager)
- Shares resources across accounts or the org **without copying them**: Transit Gateway, VPC subnets (shared VPC), Route 53 Resolver rules, License Manager configs and others.
- Enable "sharing with AWS Organizations" once, and the shares then work for OUs without invitations. This is how a central network account shares subnets to workload accounts.

### 11. IAM Identity Center (AWS SSO) – short link to note #2
- Central workforce access to all accounts. **Permission Sets** (IAM policies) are assigned to **groups** for **accounts/OUs**, and Identity Center creates the roles in each account.
- Users get short-lived credentials via the access portal or `aws sso login`, so no long-lived IAM users are needed.

### 12. Root User Protection
- Every account has a root user (email + password). Enable **MFA** (hardware/passkey), no access keys, and keep it for a few tasks only (close account, change support plan, restore S3/SQS policy lockout).
- **Centralized root access management** (in IAM, via Organizations) lets you **remove root credentials of member accounts** and perform privileged root tasks with short-lived sessions.

### 13. AWS Control Tower
- A managed service that builds a **landing zone** on Organizations, Identity Center, CloudTrail, Config and CloudFormation StackSets. It creates the **Security OU** with **Log Archive** and **Audit** accounts.
- **Controls (guardrails)**: **Preventive** (SCP-based), **Detective** (AWS Config rules) and **Proactive** (CloudFormation Hooks that block non-compliant resources before they are created).
- **Account Factory** provisions new accounts from a template (via Service Catalog). **AFT (Account Factory for Terraform)** and **CfCT (Customizations for Control Tower)** add GitOps and custom baselines. **Drift detection** reports changes made outside Control Tower.

### 14. Multi-Account Reference Architecture (accounts you should name in the interview)
- **Management** (billing/Organizations only), **Log Archive** (immutable logs), **Audit/Security Tooling** (GuardDuty, Security Hub, Config delegated admin), **Network/Shared Services** (Transit Gateway, Direct Connect, central egress, DNS), **Shared Services/CI-CD** (ECR, pipelines), and **Workload accounts** (`app-prod`, `app-nonprod`), plus **Sandbox** and **Suspended**.

---

## Interview Questions – Product-Company Mindset

**Q1. Design a multi-account AWS structure for a product company with many teams and prod/non-prod environments.**
**A:** Use **Control Tower** on top of Organizations. Create OUs: `Security` (Log Archive, Audit), `Infrastructure` (Network, Shared Services), `Workloads/Prod`, `Workloads/NonProd`, `Sandbox`, `Suspended`. Use **one account per workload per environment** for quota, IAM and blast-radius isolation. Apply SCPs per OU (region restriction, no org-leave, protect CloudTrail/GuardDuty), give people access only via **IAM Identity Center** groups, and create accounts through **Account Factory for Terraform** so new accounts get baselines automatically. Keep the management account empty of workloads.

**Q2. How do you create an AWS Organization and an OU from the console? Step by step.**
**A:** Sign in to the account that will be the management account → search **AWS Organizations** → click **Create an organization** (it enables *All features* by default, and you must verify the email). Go to **AWS accounts** in the left menu → tick the **Root** checkbox → **Actions** → under *Organizational unit* click **Create new** → enter the name (e.g., `Workloads-Prod`) → **Create organizational unit**. Repeat for the other OUs. You can also create them with Terraform `aws_organizations_organizational_unit` so they are reviewed in a PR.

**Q3. How do you create a new member account and move it into an OU from the console?**
**A:** **AWS Organizations → AWS accounts → Add an AWS account → Create an AWS account**. Enter the **Account name**, a unique **Email address** (use a team distribution list such as `aws-payments-prod@company.com`), and keep the IAM role name `OrganizationAccountAccessRole` → **Create AWS account**. After it shows up, tick the account → **Actions → Move** → pick the destination OU → **Move AWS account**. In production this is automated by Account Factory/AFT.

**Q4. How do you restrict the whole organization to approved regions with an SCP? Click by click.**
**A:** In **AWS Organizations → Policies → Service control policies**, click **Enable service control policies** if it is not on, then **Create policy**. Enter the name `DenyNonApprovedRegions`, paste a JSON policy with `Effect: Deny`, `NotAction` for global services (iam, route53, cloudfront, support, organizations) and `Condition: StringNotEquals aws:RequestedRegion: [ap-south-1, ap-southeast-1]` → **Create policy**. Open the policy → **Targets** tab → **Attach** → select the OU → **Attach policy**. Test on the `Sandbox` OU first, because a wrong SCP can lock out all of the accounts.

**Q5. An admin has AdministratorAccess in the account but gets AccessDenied creating a resource. Why?**
**A:** The effective permission is **IAM policy ∩ SCP ∩ permission boundary ∩ session policy**, and an explicit Deny anywhere wins. An SCP on the OU or Root (e.g., region deny, service deny) can block even an admin. Check the **CloudTrail event** (errorMessage says "explicit deny in a service control policy"), then the Organizations **Policies → Targets** view for the account, or the **IAM Policy Simulator**. The fix is to change the SCP through the review process or move the account to the correct OU, not to hand out more IAM permissions.

**Q6. What is the difference between an SCP and an IAM policy? Does an SCP apply to the management account?**
**A:** An **IAM policy** grants permissions to an identity or resource. An **SCP** only filters (sets the maximum), and it never grants anything. SCPs apply to all principals in **member accounts** (including their root user), but **not to the management account** and not to service-linked roles. That is the reason you must keep workloads out of the management account. SCPs cannot do per-resource data-perimeter control, and for that we use **RCPs**.

**Q7. How do you enforce that no one can disable CloudTrail or GuardDuty, or leave the organization?**
**A:** Attach an SCP to the root or the workload OUs. It denies `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `guardduty:DeleteDetector`, `guardduty:DisassociateFromMasterAccount`, `config:StopConfigurationRecorder` and `organizations:LeaveOrganization`. Add an exception condition for a break-glass admin role (`aws:PrincipalArn`). Use an **organization trail** managed from the management/delegated account, because member accounts cannot change it. Add Config rules/EventBridge alerts for any attempt.

**Q8. How do you give 500 engineers access to 80 accounts without IAM users?**
**A:** Use **IAM Identity Center** with the corporate IdP (Okta/Entra ID via SAML + SCIM). Go to **IAM Identity Center → AWS accounts → Assign users or groups** → select the group → select the accounts or OU → select a **Permission Set** (e.g., `ReadOnly`, `DevPowerUser`, `ProdAdmin`) → **Submit**. Identity Center provisions roles in every account, and engineers log in through the access portal or `aws sso login` with short-lived credentials. Prod admin permission sets use a short session duration and are approved just-in-time.

**Q9. What is Control Tower and when do you use it instead of plain Organizations?**
**A:** Organizations gives you the building blocks, and **Control Tower** gives an opinionated, automated landing zone: it creates the Security OU, Log Archive and Audit accounts, enables the org CloudTrail and Config, applies **preventive/detective/proactive controls**, and offers Account Factory. To set it up: **Control Tower → Set up landing zone** → choose the **home region** and additional governed regions → set the Security OU/additional OU → set the email addresses for Log Archive and Audit accounts → set KMS and retention → **Enable AWS Control Tower** (~30–60 minutes). Use plain Organizations plus Terraform only if you need full custom control, and Control Tower can also enroll existing OUs and accounts.

**Q10. How do you handle new-account requests without a platform-team bottleneck? (account vending)**
**A:** Build **account vending** as code with **Account Factory for Terraform (AFT)**. A team opens a PR with an account-request file (name, email, OU, tags, owner), and the AFT pipeline creates the account in Control Tower, moves it to the OU, and runs global and account-level customizations (baseline IAM roles, VPC from the network account via RAM, budgets, GuardDuty/Security Hub enrolment, log forwarding). SCPs inherited from the OU keep it compliant from minute one. Teams get self-service, and the platform team keeps control through guardrails.

**Q11. How do you control and monitor cost across 100+ accounts?**
**A:** Enforce tags using **Tag Policies** (plus SCP deny when a tag is missing on supported resources) and activate **Cost Allocation Tags** in the Billing console. In the management account, go to **Billing and Cost Management → Budgets → Create budget** → choose **Cost budget** → set the scope (account/tag), amount and alerts at 50/80/100% (actual) and 100% (forecast) → send to SNS/Chatbot. Export the **CUR** to S3 and query it with Athena/QuickSight for chargeback. Use **Compute Optimizer**, **Trusted Advisor** and **Cost Anomaly Detection**, and buy **Savings Plans/RIs** centrally so all accounts share the discount.

**Q12. How do you close or decommission an account safely?**
**A:** First move the account to the **Suspended** OU with an SCP that denies all actions (`Deny *`), take backups and export data, then remove the resources, because the 90-day closure period still bills active resources. Next remove the Identity Center assignments, and finally in the management account use **AWS accounts → select the account → Close** and type the account ID to confirm. The account stays recoverable for 90 days and then it is permanently deleted. Document the process and automate it, since there is a closure quota per 30 days.
