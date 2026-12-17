# 27. AWS Security Posture (GuardDuty, Security Hub, Inspector, Config, Macie, CloudTrail, ACM)

## Main Service – Detective, Preventive and Compliance Security Services
AWS security posture management combines **audit (CloudTrail), configuration compliance (Config), threat detection (GuardDuty), vulnerability scanning (Inspector), sensitive-data discovery (Macie), centralized findings and compliance scoring (Security Hub), and certificate management (ACM)**. They are **regional services that integrate with AWS Organizations**, so a **delegated administrator** (the Security/Audit account) enables, aggregates and manages them for **every account and region**, and findings flow through **EventBridge** to automated remediation and ticketing. This layer is the **detect-and-respond** counterpart to preventive controls (SCPs, IAM, VPC design, KMS).

---

## Entities and Sub-Entities

### AWS CloudTrail (Who Did What)

#### 1. Event Types, Trails and Event History
- **Management events** (control-plane API calls: `RunInstances`, `CreateUser`, `PutBucketPolicy`) are recorded by default in the **90-day Event history** (viewable/queryable in the console, per region). **Data events** (S3 object-level `GetObject/PutObject`, Lambda `Invoke`, DynamoDB item-level, etc.) and **network activity events** are **opt-in and paid**. **Insights events** flag unusual API call rates/error rates.
- A **trail** delivers events to **S3** (and optionally CloudWatch Logs and EventBridge) for **long-term retention**. Use **multi-Region trails** and an **organization trail** (created in the management/delegated account) so every account/region is logged centrally, and members can't remove it.

#### 2. Integrity, Retention and CloudTrail Lake
- **Log file validation** produces hourly signed **digest files** (SHA-256 + RSA), so you can prove logs weren't altered (`aws cloudtrail validate-logs`). Protect the log bucket with a **bucket policy, SSE-KMS, MFA/Object Lock**, and a separate **Log Archive account**.
- **CloudTrail Lake**: a managed **event data store** with **SQL queries**, long retention (up to several years), cross-account/region aggregation, and dashboards, so there's no need for Athena plumbing. Alternatively query S3 logs with **Athena** (partition projection).

### AWS Config (What Is the Configuration and Is It Compliant)

#### 3. Configuration Recorder, Items and Timeline
- The **recorder** continuously records **configuration items (CIs)** of supported resource types (continuous or daily), delivering **snapshots/history to S3** and change notifications (SNS/EventBridge). The **resource timeline** shows how a resource changed and who changed it (linked with CloudTrail).
- **Aggregators** (org-wide, multi-region) give a single view, and **advanced queries** (SQL-like) answer questions such as "all unencrypted EBS volumes across the org". Config cost scales with recorded items (restrict to needed resource types in noisy accounts).

#### 4. Config Rules, Conformance Packs and Remediation
- **Rules** evaluate resources against desired config: **AWS managed rules** (`s3-bucket-public-read-prohibited`, `encrypted-volumes`, `restricted-ssh`, `iam-root-access-key-check`, `rds-instance-public-access-check`, `acm-certificate-expiration-check`), **custom rules** (Lambda or **CloudFormation Guard** policy-as-code), triggered by **configuration changes** or **periodically**.
- **Conformance packs** bundle rules + remediation (CIS, PCI, NIST templates, **organization conformance packs**). **Remediation** uses **SSM Automation documents** (manual or **automatic** with retries), e.g., turn on S3 Block Public Access, attach a tag or close an SG port.

### Amazon GuardDuty (Threat Detection)

#### 5. Data Sources and Findings
- GuardDuty analyzes **CloudTrail management events, VPC Flow Logs and Route 53 DNS logs** (independent internal streams, no setup or performance impact) using **threat intelligence, ML anomaly detection and behavior analysis**. Findings are named by `ThreatPurpose:ResourceType/ThreatFamily` (e.g., `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`, `CryptoCurrency:EC2/BitcoinTool.B!DNS`, `Recon:EC2/PortProbeUnprotectedPort`).
- **Severity** Low (1–3.9), Medium (4–6.9), High (7–8.9) (plus critical for attack sequences), retained 90 days, with **suppression rules**, **trusted IP lists** and **threat lists**, exported to S3 and sent to **EventBridge** for automation.

#### 6. Protection Plans and Extended Detection
- Optional plans: **S3 Protection** (S3 data events), **EKS Protection** (audit logs) and **EKS/ECS-Fargate/EC2 Runtime Monitoring** (agent-based OS/container behavior), **Malware Protection** (EBS volume scans on findings; S3 object malware scanning), **RDS Protection** (anomalous logins to Aurora/RDS), **Lambda Protection** (network activity).
- **Extended threat detection** correlates multiple signals into **attack sequence findings** (e.g., credential compromise → data exfiltration), reducing alert fatigue. Multi-account: **delegated administrator + auto-enable** for new accounts.

### Amazon Inspector (Vulnerability Management)

#### 7. Scan Types and Findings
- Continuous, automated scanning of **EC2 instances** (via SSM agent, or **agentless** snapshot-based scanning), **ECR container images** (on push + continuous re-scan when new CVEs are published), **Lambda functions** (package vulnerabilities and optionally **code scanning**), and **code repositories**, plus **network reachability** findings (open paths to instances).
- **Inspector risk score** = CVSS adjusted with environment/exploitability context (including **EPSS** and exploit availability), enabling prioritization. Features: **suppression rules**, **SBOM export**, **EventBridge/Security Hub integration**, delegated admin for orgs. Use it as a CI/CD gate through ECR scan findings.

### Amazon Macie (Sensitive Data)

#### 8. Discovery Jobs and Findings
- Macie inventories **S3 buckets** (public/shared/encryption status) and discovers **sensitive data** (PII, financial data, credentials/keys) using **managed data identifiers** (ML + patterns) and **custom identifiers** (regex/keywords/allow lists). **Automated sensitive data discovery** samples across buckets continuously, and **discovery jobs** (one-time/scheduled) scan chosen buckets in depth.
- **Policy findings** (e.g., bucket made public, encryption disabled) vs **sensitive data findings** (location, data type, count), delivered to EventBridge/Security Hub. Use for **compliance (GDPR, PCI, DPDP)**, data classification and cleanup of accidental PII.

### AWS Security Hub (Aggregation and Compliance Scoring)

#### 9. Findings Aggregation, Standards and Controls
- Security Hub **collects findings in the normalized ASFF format** from GuardDuty, Inspector, Macie, Config, **IAM Access Analyzer**, Firewall Manager, Systems Manager, and 3rd-party tools, and runs **automated security checks** against standards: **AWS Foundational Security Best Practices (FSBP)**, **CIS AWS Foundations Benchmark**, **PCI DSS**, **NIST SP 800-53**, each with **controls** (pass/fail per resource), a **security score**, severity and remediation guidance.
- **Cross-Region aggregation** and **delegated admin** for organization-wide visibility, with **central configuration policies** to enable standards across OUs. (Security Hub continues to evolve, with a CSPM component and newer unified/OCSF-based experiences, so verify the current naming and features.)

#### 10. Automation, Investigation and Data Lake
- **Automation rules** (suppress, change severity, add notes or tags automatically), **custom actions** + **EventBridge** → Lambda/SSM/Step Functions/ticketing (Jira/ServiceNow/Slack through Chatbot) for **auto-remediation**.
- **Amazon Detective** (graph-based **investigation** of CloudTrail/VPC/GuardDuty data, to answer "what else did this principal do?"), **Amazon Security Lake** (centralizes security data in **OCSF** format in S3 for SIEM/analytics), and **Audit Manager** (evidence collection for audits).

### AWS Certificate Manager (ACM)

#### 11. Public Certificates, Validation and Renewal
- ACM **provisions, deploys and renews TLS certificates** for integrated services (**ALB/NLB, CloudFront, API Gateway, AppRunner, OpenSearch, Elastic Beanstalk**) at **no charge for public certs**. **Validation**: **DNS validation** (add a CNAME in Route 53, **recommended**, enables **automatic renewal** as long as the record remains) or **email validation** (manual-ish).
- **Regional**: a cert must be in the same region as the ELB/API (and **`us-east-1` for CloudFront**). Supports **wildcards**, multiple SANs, RSA 2048 and ECDSA keys, and **certificate transparency logging**. Traditionally public ACM certs are **not exportable** (can't be installed on EC2/nginx directly), but AWS has added an **exportable public certificate** option (paid), so verify the current status.

#### 12. ACM Private CA, Imported Certs and Monitoring
- **AWS Private CA** creates private certificate hierarchies (root/subordinate CAs) to issue **internal TLS/mTLS, device and service-mesh certificates** (paid per CA/month and per cert), integrates with **cert-manager (aws-privateca-issuer)**, EKS, IoT, and supports short-lived certs. **Imported certificates** aren't auto-renewed by ACM (you must re-import).
- Monitoring: **EventBridge `ACM Certificate Approaching Expiration`**, CloudWatch `DaysToExpiry`, Config rule `acm-certificate-expiration-check`, and Security Hub controls.

### Cross-Cutting Governance

#### 13. Multi-Account Security Architecture
- **Security Tooling (Audit) account** as **delegated administrator** for GuardDuty, Security Hub, Inspector, Macie, Config aggregator and Access Analyzer; **Log Archive account** for CloudTrail/Config/VPC Flow/DNS logs (immutable). The **management account** only enables trusted access/delegation. Auto-enable for new accounts via **Organizations integration/Control Tower**.
- Pair detective controls with **preventive** ones (SCPs, IAM boundaries, S3 Block Public Access, encryption defaults, IaC policy checks) and **responsive** automation.

#### 14. Incident Response and Automation Pattern
- **Detect** (GuardDuty/Config/Inspector/Macie) → **Aggregate** (Security Hub) → **Route** (EventBridge) → **Respond** (Lambda/SSM Automation/Step Functions: isolate the instance by swapping the SG, snapshot EBS for forensics, disable/deny access keys/sessions, rotate secrets, notify on-call) → **Investigate** (Detective, CloudTrail Lake/Athena) → **Learn** (post-incident review, new rules).
- Use **runbooks and game days** (simulate with GuardDuty sample findings), and ensure **forensic readiness** (logs retained, snapshots permitted, break-glass roles).

#### 15. Cost and Operational Considerations
- Costs scale with **data volume and resource counts**: CloudTrail data events, Config CIs/rule evaluations, GuardDuty (per event/GB analyzed, runtime vCPU), Inspector (per instance/image/function), Macie (GB scanned), Security Hub (checks/ingestion), ACM Private CA. Most have a **free trial (30–60 days)** with a usage estimator.
- Optimize: record only necessary resource types and use periodic recording for noisy ones, enable data events selectively (critical buckets/tables), scope Macie jobs, use suppression rules to cut noise, and start with GuardDuty + Security Hub + CloudTrail + Config as a baseline.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you build an organization-wide security baseline (detect, aggregate, respond)? Step by step.**
**A:** In the **management account** enable **trusted access** and designate the **Security Tooling account** as the **delegated administrator** for **GuardDuty, Security Hub, Inspector, Macie, Config and IAM Access Analyzer**. In the delegated account: **GuardDuty → Settings → Accounts → Auto-enable for all member accounts** and enable protection plans (S3, EKS, Malware, RDS, Lambda, Runtime); **Security Hub → Settings → Configuration → create a central configuration policy** (FSBP + CIS) for the OUs, and enable **cross-Region aggregation**; **Inspector → Settings → Auto-activate for new members**; **Config → Aggregators → Add aggregator (organization)**; and create an **organization trail** to the Log Archive account. Route findings with **EventBridge** to remediation Lambdas/SSM and to Slack/PagerDuty/Jira, and codify everything in Terraform/StackSets.

**Q2. GuardDuty reports `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. What do you do?**
**A:** It means the **EC2 instance role's temporary credentials are being used from outside AWS**: likely SSRF/IMDS theft or a compromised host. Triage: open the finding (principal, instance ID, source IP, API calls), **CloudTrail** (what was called, data access), and **isolate** the instance (replace its SG with a deny-all forensic SG, don't terminate before snapshotting). **Revoke the session**: attach an inline **deny-all policy with `aws:TokenIssueTime` before now** to the role (Revoke active sessions in the IAM console), rotate any secrets the role could read, and **snapshot EBS/memory** for forensics. Root cause: enforce **IMDSv2 + hop limit 1**, fix the SSRF/vulnerable app, tighten the role permissions, and add an automated playbook for this finding type.

**Q3. How do you create a tamper-resistant organization CloudTrail? Click by click.**
**A:** In the management (or delegated admin) account: **CloudTrail → Trails → Create trail** → name, **Enable for all accounts in my organization**, **Storage location: Create new S3 bucket (in the Log Archive account via an existing bucket)** with **SSE-KMS (CMK)**, **Log file validation: Enabled**, send to **CloudWatch Logs** (for metric filters/alerts) → **Choose log events**: **Management events (Read/Write)**, add **Data events** for critical S3 buckets/DynamoDB tables, **Insights events** → **Create trail** (multi-region). On the log bucket: a bucket policy that denies deletes/non-TLS, **S3 Object Lock (Compliance mode)** or replication to another account, MFA delete, and block member accounts' access. Query via **CloudTrail Lake/Athena** and alert on `StopLogging`/`DeleteTrail`.

**Q4. How do you auto-remediate a publicly exposed S3 bucket with Config?**
**A:** **AWS Config → Rules → Add rule → AWS managed rule `s3-bucket-public-read-prohibited`** (and `...-write-prohibited`), trigger on **configuration changes** → in **Remediation action** choose **Auto remediation** with the SSM Automation document **`AWS-DisableS3BucketPublicReadWrite`** (or `AWSConfigRemediation-ConfigureS3BucketPublicAccessBlock`), set the **IAM role for the automation**, retries (5) → **Save**. Verify with a test bucket; the Config timeline shows the non-compliance → remediation. Better: **prevent** with **account-level S3 Block Public Access** and an **SCP**, and alert the owner via EventBridge → SNS, with an exception workflow for legitimately public buckets (website behind CloudFront).

**Q5. How do you use Security Hub to prioritize and manage thousands of findings?**
**A:** Enable **FSBP and CIS** standards through a central configuration policy, aggregate to one region, and focus on **Critical/High findings on production accounts** first (filter by `Severity`, `Workflow.Status`, resource tags). Create **automation rules** to suppress known/accepted findings (with notes/expiry), to bump severity for prod, and to **auto-tag/assign to owners**. Route new High/Critical findings via **EventBridge** to Jira/Slack with the account owner, and track the **security score** and mean-time-to-remediate as KPIs. Fix systemic causes in **IaC modules/Org policies** (e.g., default encryption, no public SG), not finding-by-finding.

**Q6. How do you integrate vulnerability scanning into the container pipeline and runtime with Inspector?**
**A:** Enable **Inspector → Get started → Activate** for **EC2, ECR and Lambda** scanning (delegated admin for the org). ECR **enhanced scanning** scans images **on push and continuously** as new CVEs appear. In CI, after pushing the image, fetch `aws inspector2 list-findings` (or ECR scan findings) and **fail the pipeline on Critical/High with fix available**, with an exception/suppression process. At runtime, Inspector **re-scans deployed images/instances/Lambdas**, and findings flow to Security Hub/EventBridge → tickets with SLAs (e.g., Critical 7 days). Complement with minimal base images and automatic base-image rebuilds.

**Q7. How do you find and manage sensitive data in S3 with Macie?**
**A:** **Macie → Get started → Enable** (delegated admin for the org). Review the **S3 bucket inventory** (public/shared/unencrypted), then **Jobs → Create job** → select buckets (or criteria by tag), **managed data identifiers** (all, or PII like Aadhaar/PAN custom identifiers via **custom data identifiers** with regex/keywords), **Schedule: one-time/daily**, sampling depth → **Submit**. Findings (type, count, S3 key) go to **Security Hub/EventBridge**, which triggers actions (tag the object, move to a quarantine bucket, notify the data owner). Enable **automated sensitive data discovery** for continuous coverage, and **fix the root cause** (data classification, encryption, access restriction, retention).

**Q8. An ALB/CloudFront certificate expired or ACM won't renew. How do you prevent and fix it?**
**A:** Causes: **DNS validation CNAME was deleted** (ACM can't renew), email validation not completed, an **imported certificate** (no auto-renewal), a cert in the wrong region, or the domain no longer resolves. Fix: **ACM → Certificates → select → Domains** → ensure the CNAME exists (**Create records in Route 53**), or **Request a new certificate** (public, DNS validation), then **replace it on the listener** (ALB → Listeners → Edit → Default SSL/TLS certificate) or CloudFront distribution (`us-east-1`). Prevention: use **DNS validation + keep records in IaC**, alarm on **EventBridge `ACM Certificate Approaching Expiration`**/CloudWatch `DaysToExpiry`, the Config rule `acm-certificate-expiration-check`, and **avoid imported certs** or automate their re-import.

**Q9. Walk through your incident response for a compromised IAM access key.**
**A:** (1) **Contain**: deactivate the key (IAM → user → Security credentials → **Make inactive**), attach a deny-all inline policy to the principal/revoke role sessions (`aws:TokenIssueTime`), and isolate impacted resources. (2) **Investigate** with **CloudTrail Lake/Athena** (filter by `accessKeyId`: API calls, IPs, resources created like instances in unusual regions, new IAM users/keys, S3/KMS data access), GuardDuty findings, and **Detective**. (3) **Eradicate**: delete attacker-created resources/backdoors (roles, keys, Lambdas), rotate exposed secrets, patch the leak source. (4) **Recover** and validate with Config/Security Hub. (5) **Learn**: SCP for allowed regions/services, remove IAM users in favor of SSO/roles, secret scanning, and update runbooks. Notify stakeholders and meet compliance deadlines.

**Q10. How do you prove compliance (e.g., PCI/SOC 2/ISO) to auditors using AWS tools?**
**A:** Continuous controls: **Security Hub standards** (PCI DSS, CIS, NIST) and **Config conformance packs** show the pass/fail state of resources with timelines, **CloudTrail/CloudTrail Lake** gives the activity evidence, **Audit Manager** maps controls to frameworks and **collects evidence automatically**, **AWS Artifact** provides AWS's own compliance reports, **KMS/Config/Access Analyzer** evidence for encryption and access. Governance: org-wide guardrails (SCPs, Control Tower controls), change management through IaC PRs, tagged scopes (PCI accounts/OU), immutable logs in a Log Archive account, and regular access reviews. Export dashboards/reports and keep retention aligned with the requirement (e.g., 1 year online, 7 years archive).

**Q11. How do you control the cost of the security services without losing coverage?**
**A:** Start with the core: **CloudTrail org trail (management events)**, **GuardDuty (CloudTrail/VPC/DNS)**, **Security Hub (FSBP)**, **Config** with selected resource types. Then: record only needed Config resource types (or use **daily recording** for high-churn types), enable **CloudTrail data events selectively** (critical buckets/tables) with advanced event selectors, use **Macie** jobs scoped to high-risk buckets and automated discovery sampling, enable **GuardDuty runtime monitoring** on production clusters/accounts first, tune **Inspector** to production, suppress noisy findings, and set **budgets/alerts** per service. Review the cost vs risk quarterly with the **usage dashboards** (GuardDuty/Macie/Inspector have estimators).

**Q12. How do you shift security left and also keep runtime coverage? Summarize the layered approach.**
**A:** **Build time**: IaC scanning (Checkov/cfn-nag/tflint), SAST/SCA, container scanning (Trivy/Inspector/ECR), secret scanning, signed images, policy checks (OPA/Conftest), and PR approvals. **Deploy time**: SCP/permission boundaries, admission control (Kyverno/Gatekeeper), Config proactive controls/CloudFormation Hooks. **Runtime**: GuardDuty (incl. EKS/ECS/EC2 runtime), Inspector re-scanning, Config drift/compliance, Macie, WAF/Shield, network controls (Network Firewall/DNS Firewall), and **Security Hub** as the single pane with automated response. **Operations**: CloudTrail-based audit, Detective investigations, incident runbooks and game days, measured by MTTD/MTTR and the security score.
