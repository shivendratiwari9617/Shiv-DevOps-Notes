# 30. SRE Practices on AWS (SLOs, Incident Management, DR, Chaos, Well-Architected, Cost)

## Main Service – Site Reliability Engineering on AWS
SRE applies **software engineering to operations**: define reliability with **SLIs/SLOs and error budgets**, manage **incidents** with clear process and automation, design for **failure** (multi-AZ, static stability, graceful degradation, DR with explicit **RTO/RPO**), **test resilience** with chaos engineering, remove **toil** with automation, and balance **reliability, velocity and cost**. On AWS this is delivered with **CloudWatch/Application Signals (SLOs), Systems Manager Incident Manager and Automation, AWS Backup and Elastic Disaster Recovery, Route 53 ARC, Fault Injection Service (FIS), Resilience Hub, Well-Architected Tool, Trusted Advisor/Service Quotas/Health, and the Cost Management suite**. This note ties together the earlier services into an SRE operating model.

---

## Entities and Sub-Entities

### 1. SLI, SLO, SLA and Error Budget
- **SLI** (a measured indicator, usually a ratio: good events / valid events, e.g., successful requests, requests under 300 ms), **SLO** (the internal target for the SLI over a window, e.g., **99.9% over 30 days**), **SLA** (the contractual promise with penalties, always looser than the SLO). **Error budget** = `1 − SLO` (99.9% → **43.2 min/month**; 99.95% → 21.6 min; 99.99% → 4.3 min).
- **Error budget policy**: if the budget is exhausted, **freeze feature releases** and prioritize reliability work. Use **user-journey SLIs** (login, checkout), measure at the **load balancer/edge and with Synthetics canaries**, and choose SLOs by business need, not by aspiration (each extra nine costs far more).

### 2. Golden Signals, RED and USE
- **Four golden signals**: **latency** (separate successful vs failed), **traffic**, **errors**, **saturation**. **RED** (Rate, Errors, Duration) for request-driven services, **USE** (Utilization, Saturation, Errors) for resources (CPU, memory, disk, queues).
- AWS sources: ALB/API Gateway metrics, `TargetResponseTime` p99, SQS `ApproximateAgeOfOldestMessage`, Kinesis `IteratorAge`, DynamoDB throttles, Lambda throttles, node/pod saturation (Container Insights/Prometheus).

### 3. Burn-Rate Alerting
- Alert on how fast the **error budget is being consumed**, not on raw thresholds: **fast burn** (e.g., **14.4× over 1 h and 5 min** = 2% of a 30-day budget) → **page**, **slow burn** (**6× over 6 h** = 5%, or 1× over 3 days = 10%) → **ticket**. Multi-window (long + short) alerts cut false positives and enable fast resets.
- Implement with **CloudWatch Application Signals SLOs** (burn-rate alarms), **CloudWatch metric math composite alarms**, or **Prometheus recording rules (Sloth/Pyrra)** in AMP (note #29).

### 4. Incident Management on AWS
- **Process**: detect → triage/severity (SEV1–SEV4) → declare an incident with roles (**Incident Commander, Ops lead, Comms lead, Scribe**) → mitigate first (rollback, failover, scale, feature-flag off), then diagnose → resolve → **blameless post-incident review** with action items. Metrics: **MTTD, MTTA, MTTR**, incident count/severity, repeat incidents.
- **Systems Manager Incident Manager**: **contacts and escalation plans** (on-call rotations), **response plans** (auto-engage people, attach runbooks, start chat channels via Chatbot/Slack/Teams, link CloudWatch alarms/EventBridge), **timeline**, and **post-incident analysis** templates. Pair with PagerDuty/Opsgenie if already used, and **AWS Health** events.

### 5. Runbooks and Automation (Toil Reduction)
- **Toil** = manual, repetitive, automatable, interrupt-driven work with no lasting value. Reduce it with **Systems Manager Automation runbooks** (restart services, rotate credentials, expand EBS, isolate an instance), **EventBridge + Lambda/Step Functions** auto-remediation, **Patch Manager**, **Change Manager** (approved, audited changes), **Auto Scaling** and self-healing health checks.
- Principles: **automate safely** (idempotent, rate-limited, observable, with a kill switch), keep runbooks as code and linked from alarms, and target **<50% of SRE time on toil**.

### 6. Resilient Architecture Principles
- **Multi-AZ by default** (ALB, ASG, RDS Multi-AZ, EKS across 3 AZs), **static stability** (the data plane works with pre-provisioned capacity without needing control-plane actions during failure, so keep spare capacity per AZ rather than relying on scale-out during an outage), **cell-based architecture / bulkheads / shuffle sharding** to limit blast radius, **loose coupling** (queues, events), **statelessness** with managed data stores.
- **Failure-handling patterns**: timeouts everywhere, **retries with exponential backoff and jitter** (and retry budgets to avoid **retry storms**), **circuit breakers**, **load shedding/rate limiting**, **graceful degradation** (serve cached/partial content), **idempotency**, shallow vs **deep health checks** (avoid health checks that cascade failures), and dependency isolation.

### 7. RTO, RPO and DR Strategies
- **RPO** (maximum tolerable data loss) and **RTO** (maximum tolerable downtime) are set per **application tier** from business impact. Four AWS DR strategies (cost increases as RTO/RPO decrease): **Backup & Restore** (RPO hours, RTO 24 h+), **Pilot Light** (core data replicated, minimal infra off/small, RTO tens of minutes–hours), **Warm Standby** (scaled-down full copy always running, RTO minutes), **Multi-site Active/Active** (RPO ~0, RTO near zero, the most complex/costly).
- Data replication building blocks: **S3 CRR**, **Aurora Global Database**, **DynamoDB Global Tables**, **RDS cross-region replicas/snapshots**, **ECR replication**, **EBS snapshot copy/AWS Backup copy**, **Secrets Manager/KMS multi-Region**, IaC for the DR region, and **Route 53 / Global Accelerator / ARC** for traffic failover.

### 8. AWS Backup
- Centralized, policy-based backup for **EC2/EBS, RDS/Aurora, DynamoDB, EFS/FSx, S3, EKS (preview/GA features), DocumentDB, and more**. **Backup plans** → **rules** (schedule, window, **lifecycle: transition to cold storage and expire**, **copy to another region/account**), **resource assignments** (by tag or ARN), **backup vaults** (KMS-encrypted).
- **Vault Lock** (governance/**compliance mode WORM**) and **logically air-gapped vaults** protect against ransomware/insider deletion, plus **cross-account backups** to a dedicated backup account, **Backup Audit Manager** (compliance reports), and **restore testing** (automated restore validation). **A backup that isn't restore-tested isn't a backup.**

### 9. AWS Elastic Disaster Recovery (DRS) and Route 53 ARC
- **Elastic Disaster Recovery**: **continuous block-level replication** of source servers (on-prem, other cloud, or EC2 in another region/AZ) into a low-cost **staging area** in AWS, with **point-in-time recovery** and orchestrated **launch of recovery instances** in minutes (RPO seconds, RTO minutes), including **non-disruptive drills**.
- **Route 53 Application Recovery Controller (ARC)**: **routing controls** (on/off traffic switches with safety rules, highly available data plane across 5 regions), **readiness checks** (verify the standby has capacity/config parity). Use for **tested, controlled regional failover** of Tier-0 systems (note #6).

### 10. Chaos Engineering with AWS Fault Injection Service (FIS)
- FIS runs **controlled experiments**: **experiment template** = **actions** (stop/terminate EC2, **EKS pod/node faults**, **network disruption/latency**, **API throttling/errors**, CPU/memory/disk stress via SSM, **AZ power interruption / connectivity scenarios**, RDS failover, ECS task stop), **targets** (resources by tag/ARN, percent), **stop conditions** (CloudWatch alarms that auto-abort), and an **IAM role** (least privilege).
- Practice: define a **steady-state hypothesis** (SLO healthy), start small in non-prod → prod with guardrails, schedule **game days**, record findings, fix, and re-run. Outcomes: validated autoscaling, failover, alarms, runbooks and on-call readiness.

### 11. AWS Resilience Hub and Well-Architected
- **Resilience Hub**: define an **application** (from CloudFormation/Terraform/EKS/AppRegistry), set a **resiliency policy** (target RTO/RPO per disruption type: app, infra, AZ, region), **assess** it for gaps and get **recommendations** (alarms, SOPs, FIS tests, backup configs), and track resilience scores over time.
- **Well-Architected Framework**: six pillars — **Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability**. The **Well-Architected Tool** runs **workload reviews** (question sets, risk identification, improvement plans, milestones), with **lenses** (Serverless, SaaS, Container Build, Financial Services). Use it for quarterly architecture reviews and before launches.

### 12. Operational Visibility: Health, Quotas, Trusted Advisor, DevOps Guru
- **AWS Health Dashboard** (account-specific events, scheduled maintenance, service issues, **EventBridge integration and org-wide view**), **Service Quotas** (view/request increases, **CloudWatch alarms on quota usage** to avoid hitting limits in a failover or scale-out), **Trusted Advisor** (checks for cost, performance, security, fault tolerance, quotas), **Compute Optimizer** (rightsizing), and **DevOps Guru** (ML-based anomaly insights and recommendations for operational issues).
- **Capacity planning**: load test regularly (e.g., Distributed Load Testing on AWS, k6/Locust), forecast growth, keep quota headroom in **both primary and DR regions**, and pre-warm capacity before events (sales, launches), also **ELB pre-warming via support** where needed.

### 13. Change Management and Safe Delivery
- Most incidents come from **changes**: use **progressive delivery** (canary/blue-green, feature flags via AppConfig), **automated rollback on SLO alarms**, small batch sizes, **change freezes tied to the error budget**, pre-prod parity, **database expand/contract migrations**, and **peer review + IaC**. Track **DORA metrics** (deployment frequency, lead time, change failure rate, MTTR).
- **Systems Manager Change Manager** and approval workflows for high-risk changes, with maintenance windows and clear communication.

### 14. FinOps and Cost Reliability Trade-offs
- **Visibility**: **Cost Explorer**, **Cost and Usage Report/Data Exports**, **tagging and Cost Categories**, **Budgets** (cost, usage, RI/SP coverage alerts), **Cost Anomaly Detection**. **Optimization**: right-size, **Savings Plans/Reserved Instances** (steady baseline), **Spot** for fault-tolerant workloads, **Graviton**, S3 lifecycle/Intelligent-Tiering, gp3, delete idle resources, reduce NAT/inter-AZ/cross-region traffic, log retention, schedule non-prod off-hours.
- Reliability vs cost: choose DR tiers by **business criticality**, quantify the **cost of downtime** vs the **cost of redundancy**, track **unit economics** (cost per request/tenant), and review monthly with engineering and finance.

### 15. Blameless Postmortems and Continuous Improvement
- A **post-incident review** includes impact (users, duration, SLO/error budget consumed), **timeline** (detection, mitigation, resolution), **root causes and contributing factors** (technical + process), what went well/badly, and **tracked action items with owners and due dates**, shared widely and **blameless** (focus on systems, not people). Review **repeat patterns** quarterly.
- Feed learning into **runbooks, alarms, tests (FIS game days), architecture changes, and the Well-Architected backlog**, and measure improvement via incident rate, MTTR and error-budget burn.

---

## Interview Questions – Product-Company Mindset

**Q1. Define SLIs, SLOs and an error budget policy for a checkout service. How do you implement them on AWS?**
**A:** **SLIs**: availability = `successful checkout requests / valid requests` (ALB 5XX excluded for 4XX client errors), latency = **p99 checkout latency < 500 ms**, plus a **Synthetics canary** for the end-to-end journey. **SLOs**: 99.95% availability and 99% of requests < 500 ms over 30 days (budget ≈ 21.6 min/month). Implement with **CloudWatch Application Signals → SLOs** (or Prometheus recording rules in AMP), dashboards showing budget remaining, and **burn-rate alerts** (14.4× for 1 h → page, 6× for 6 h → ticket). **Policy**: when >50% of the budget is consumed, require extra review/canary only. When exhausted, **freeze feature deploys** and prioritize reliability work until the budget recovers. Review SLOs quarterly with product.

**Q2. How do you design burn-rate alerting and why is it better than threshold alerts?**
**A:** Threshold alerts (CPU > 80%, error count > N) either miss slow degradations or page on harmless spikes. **Burn-rate** alerts compare the **current error rate to the allowed rate**: burn = `error_rate / (1 − SLO)`. Use **multi-window** conditions (long window for significance + short window for recovery), e.g., page if burn > 14.4 over **1 h AND 5 min**, ticket if burn > 6 over **6 h AND 30 min**, and a low-urgency 1× over 3 days. This ties alerts directly to user-visible impact and budget, reducing noise, and it's implementable with **CloudWatch metric math + composite alarms** or Prometheus rules (Sloth/Pyrra), with runbook links in each alert.

**Q3. Design DR for a Tier-0 payments platform with RPO ≈ 1 minute and RTO ≈ 15 minutes. Which strategy and services?**
**A:** **Warm standby (or active-active)** across two regions. Data: **Aurora Global Database** (RPO ~1 s, managed failover ~1 min), **DynamoDB Global Tables**, **S3 CRR/ Multi-Region Access Points**, **KMS multi-Region keys** and **Secrets Manager replication**, ECR replication. Compute: the full stack in the DR region via the **same Terraform/CloudFormation**, **EKS/ECS scaled to ~25–50%** with pre-provisioned capacity/quotas and pre-warmed ALBs. Traffic: **Route 53 health checks + failover/latency records or Global Accelerator**, controlled by **Route 53 ARC routing controls** (the data plane doesn't rely on the failed region's control plane). Validate with **quarterly game days (FIS + planned failover)**, runbook automation, readiness checks, and monitored replication lag SLIs.

**Q4. Explain the four DR strategies and how you choose between them.**
**A:** **Backup & Restore**: cheapest, RPO = last backup, RTO hours/days (non-critical systems, dev/internal tools). **Pilot Light**: data continuously replicated, minimal core infra pre-created and scaled up on failover (RTO tens of minutes–hours). **Warm Standby**: a scaled-down, always-on, functional copy (RTO minutes, RPO seconds–minutes). **Multi-site active/active**: full capacity in multiple regions serving traffic (RTO/RPO near zero, with complexity in data consistency and cost). Choose per tier by the **business impact analysis** (cost of downtime × probability vs cost of the strategy), and also consider that **multi-AZ already covers most failures**. Many companies use multi-region only for Tier-0/1 services.

**Q5. How do you create an AWS Backup plan with cross-region/account copy and immutability? Step by step.**
**A:** **AWS Backup → Backup vaults → Create backup vault** (KMS key) in the **backup account** (and a DR-region vault), then **Vault lock** (**Compliance mode** with min/max retention, after the grace period it's immutable). **Backup plans → Create backup plan → Build a new plan** → name → **Backup rule**: schedule **daily 02:00**, backup window, **lifecycle** (transition to cold after 30 days if supported, expire after 365), **target vault**, **Copy to destination: another region and the central backup account vault** → **Create plan**. **Assign resources → by tag `backup=daily`** (+ IAM role) → **Assign**. Add **Restore testing plans** and **Backup Audit Manager** frameworks, and alarms on failed jobs (EventBridge).

**Q6. How do you run a game day for an AZ failure with FIS? Click by click.**
**A:** Define the hypothesis ("an AZ loss keeps availability SLO ≥ 99.9% and p99 < 500 ms; failover completes within 5 min"). **FIS → Experiment templates → Create experiment template** → description → **Actions**: e.g., **`aws:network:disrupt-connectivity`** on the AZ subnets (or "AZ availability: power interruption" scenario), **`aws:ec2:stop-instances`** for tagged instances, **`aws:rds:failover-db-cluster`** → **Targets**: resources by tag/AZ → **Stop conditions: CloudWatch alarm** (SLO burn-rate/5XX) → **IAM role** (least privilege) → **Create**. Notify stakeholders, then **Start experiment**, watch dashboards (ALB, ASG/EKS, RDS), record time to detect/recover, abort via a stop condition if needed. Capture findings (e.g., missing capacity headroom, stale DNS caches), fix, and re-run.

**Q7. Walk through your incident response for a sudden spike of 5XX in production.**
**A:** (1) **Detect** via the burn-rate alert, **acknowledge** and declare **SEV1/2** in Incident Manager (response plan pages the IC, opens a chat/bridge). (2) **Mitigate first**: check recent changes (CodeDeploy/pipeline events, feature flags), **roll back or disable the flag**, scale out, fail over the unhealthy AZ/dependency, shed load. (3) **Diagnose**: dashboards (golden signals), Logs Insights/traces (X-Ray) to find the failing dependency, DB/queue saturation, quota or throttling, and AWS Health events. (4) **Communicate** status updates on a cadence. (5) **Resolve and verify** with SLIs/canaries. (6) **Post-incident review** (blameless) with timeline, root cause, impact on the error budget, and tracked actions (alerts, tests, automation, design fixes).

**Q8. How do you reduce MTTR and toil systematically?**
**A:** Improve the **detection → diagnosis → mitigation** loop: SLO-based alerts with runbook links, dashboards by golden signals, **distributed tracing and trace-log correlation**, deployment annotations, **one-click rollback**, **Systems Manager Automation/Incident Manager** runbooks (and ChatOps), and **auto-remediation** for known failure modes. Measure toil (tickets/pages by category), automate the top repeating items, delete noisy alerts, standardize through IaC and golden paths, and use **game days** to practice. Track MTTD/MTTA/MTTR and pages per on-call shift, and use the error budget to justify automation work.

**Q9. How do you manage service quotas and capacity so that scaling or failover doesn't hit limits?**
**A:** Inventory critical quotas (vCPU per instance family, ENIs/IPs, ALB/NLB per region, EIPs, NAT, Lambda concurrency, API Gateway throttles, Kinesis shards, KMS request rate, EBS volumes) in **Service Quotas**, create **CloudWatch alarms at 70–80% usage** (usage metrics), request increases early in **both primary and DR regions**, and include quotas in **Resilience Hub/Trusted Advisor/readiness checks**. Load test peak scenarios (including failover where one region/AZ takes 2×), watch subnet IP exhaustion, use multiple instance types/Spot pools, and for planned events pre-scale and engage AWS Support (**Infrastructure Event Management**) when needed.

**Q10. How do you design to avoid cascading failures and retry storms?**
**A:** Use **timeouts shorter than upstream's**, **retries with exponential backoff + full jitter and a retry budget** (e.g., ≤10% extra load), **circuit breakers** to fail fast on unhealthy dependencies, **load shedding** (reject low-priority requests under saturation, API Gateway/ALB throttling, SQS buffering), **bulkheads** (separate pools/queues per dependency or tenant), **shallow health checks** for load balancers (a deep dependency check can take the entire fleet out), **backpressure** (queues, concurrency limits), and **graceful degradation** (cache, default content). Test with FIS (latency injection, dependency failures), and watch saturation metrics (queue depth, thread pools, connection pools).

**Q11. How do you build a FinOps/cost-governance program without hurting reliability?**
**A:** Tag standards enforced by Tag Policies/SCP/IaC, **Cost Explorer + CUR in Athena/QuickSight** for per-team/service showback, **Budgets** (per account/tag with alerts at 50/80/100% and forecast) and **Cost Anomaly Detection**. Optimize in priority order: delete idle/unattached resources, rightsize (**Compute Optimizer**), **Savings Plans** for the baseline (70–80% coverage), **Spot/Graviton** for suitable workloads, storage lifecycle/gp3, reduce data transfer (VPC endpoints, same-AZ routing, CloudFront), and log/metrics retention. Protect reliability by **exempting Tier-0 redundancy** from cuts, decide DR spend by RTO/RPO tier, and track **unit cost** (per request/order) alongside SLOs in the monthly review.

**Q12. How do you use the Well-Architected Framework and Resilience Hub in practice?**
**A:** **Well-Architected Tool → Define workload** (name, environments, regions, accounts) → **Apply lenses** (Well-Architected + Serverless/SaaS/Container Build) → **Start reviewing**, answering the pillar questions with the team → review **High/Medium risks (HRI/MRI)** → generate the **improvement plan**, create **milestones**, and track the items in the backlog. **Resilience Hub → Add application** (import from the CloudFormation/Terraform state/EKS namespace) → **Create a resiliency policy** (e.g., Tier-1: RTO 15 min/RPO 1 min for AZ and region disruptions) → **Run assessment** → get the **gaps and recommendations** (Multi-AZ, backup, alarms, FIS tests, SOPs), and re-assess after each fix. Run these quarterly and before major launches, with executive-visible scores.

**Q13. A whole AWS region has an outage. What do you do, and what design choices determine your outcome?**
**A:** Decide quickly with the **incident commander** whether to fail over (based on RTO, data replication state, AWS Health/status). Execute the **pre-tested runbook**: promote the **Aurora Global secondary / DynamoDB replicas**, flip **ARC routing controls or Route 53/Global Accelerator** to the DR region, verify quotas and scale the DR capacity, confirm secrets/KMS replicas, run smoke tests/canaries, communicate with stakeholders, and monitor the SLOs. Design choices that matter: **static stability** (no dependence on the failing region's control plane during failover, e.g., use pre-created resources and the Route 53 data-plane/ARC), replicated data with known RPO, IaC parity, rehearsed failover **and failback**, **independent tooling/observability** (not hosted only in the failing region), and clear decision authority.

**Q14. How do you embed reliability into the delivery process (shift-left SRE)?**
**A:** **Production-readiness reviews** (checklists: SLOs, dashboards, alerts, runbooks, capacity/quota, DR tier, backups/restore tests, security, on-call ownership) before launch, **progressive delivery with automatic rollback** on SLO alarms, load/chaos tests in pre-prod, **error budget-based release gates**, IaC with policy checks, dependency/SLA mapping (composite availability = product of serial dependencies, e.g., 99.95% × 99.9% × 99.99% ≈ 99.84%), and **post-incident action tracking** feeding back into design standards and templates. SREs provide golden paths (pipeline, observability, autoscaling, DR modules) so product teams get reliability by default.

---

## Final Interview Cheat-Sheet (One-Page Revision)
- **Account/IAM**: Org → OUs → SCP guardrails; Identity Center + roles + OIDC; no long-lived keys.
- **Network**: multi-AZ VPC (public/private/data), endpoints, TGW hub-and-spoke, PrivateLink for services, Route 53 + CloudFront + WAF at the edge.
- **Compute**: EKS (managed nodes/Karpenter, Pod Identity, access entries, LB controller), ECS Fargate, Lambda, ASG with instance refresh.
- **Data**: S3 (lifecycle, versioning, replication, Object Lock), Aurora/RDS (Multi-AZ, Proxy, Blue/Green), DynamoDB (access-pattern modeling, GSIs, Global Tables), ElastiCache (cache-aside, TTL jitter).
- **Integration**: SQS (buffer, DLQ), SNS (fan-out), EventBridge (routing), Step Functions (orchestration), Kinesis (streams), API Gateway (front door).
- **Delivery**: GitHub Actions/OIDC + ECR + GitOps/CodeDeploy; IaC (Terraform/CDK/CloudFormation) with policy-as-code.
- **Security**: KMS/Secrets Manager, GuardDuty/Security Hub/Config/CloudTrail, Inspector/Macie, ACM.
- **Observability/SRE**: CloudWatch + AMP/AMG + OTel, SLOs with burn-rate alerts, incident process, DR by RTO/RPO, FIS game days, Well-Architected, FinOps.
