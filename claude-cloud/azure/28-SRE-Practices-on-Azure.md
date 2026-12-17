# 28. SRE Practices on Azure

## Main Service – Site Reliability Engineering on Azure
SRE applies **software engineering to operations**: define reliability in numbers (**SLIs, SLOs, error budgets**), engineer for failure (**zones, regions, backups, DR, chaos testing**), respond to incidents with a **blameless, learning** culture, remove **toil** through automation, and balance reliability against **velocity and cost**. On Azure these ideas map to concrete services: **Azure Monitor/Application Insights** (SLIs, alerts), **Availability Zones and multi-region designs**, **Azure Backup and Site Recovery**, **Azure Chaos Studio and Load Testing**, **Service Health/Resource Health**, **Cost Management**, and the **Azure Well-Architected Framework (WAF)** (Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency). This final note ties together everything covered before (notes #1–#27) into the **operating model** a product company expects from a Senior Platform/SRE engineer.

---

## Entities and Sub-Entities

### 1. SLI, SLO, SLA and Error Budget
- **SLI** (Service Level Indicator): a measured ratio of **good events / valid events** (e.g., requests under 500 ms and non-5xx / all requests). **SLO** (objective): the target for an SLI over a window (**99.9% over 30 days**). **SLA**: the contractual promise (with penalties), always **looser** than the internal SLO.
- **Error budget** = 1 − SLO. For 30 days: **99.9% = 43.2 min**, **99.95% = 21.6 min**, **99.99% = 4.3 min** of allowed unreliability. When the budget is burning too fast, the team slows feature releases and invests in reliability.
- **Composite SLA**: dependencies in **series multiply** (99.95% × 99.99% ≈ 99.94%), redundancy in **parallel** improves it (1 − (1 − A)²). Azure service SLAs are the **ceiling** for your design (always verify the current numbers: e.g., a single VM with Premium SSD 99.9%, zone-spread VMs 99.99%, Azure SQL zone-redundant/BC 99.995%, Cosmos DB multi-region 99.999%, AKS Standard tier with zones 99.95%).

### 2. Choosing and Measuring SLIs
- **Golden signals**: **latency, traffic, errors, saturation**. **RED** for services (Rate, Errors, Duration) and **USE** for resources (Utilization, Saturation, Errors). Typical SLIs: **availability** (success ratio), **latency** (share under a threshold, using percentiles), **freshness/correctness** for data pipelines, **throughput** for batch/streams.
- Measure **close to the user**: Front Door/App Gateway/ingress metrics, Application Insights `requests`, synthetic **availability tests** (note #26), and **real user monitoring** (browser telemetry). Define **critical user journeys** (login, checkout) and give each an SLO.

### 3. SLO Alerting: Burn Rates
- **Multi-window, multi-burn-rate alerts** page when the budget burns fast and ticket when it burns slowly. Standard pairs: **14.4× burn over 1 h (confirmed by 5 min)** = 2% of a 30-day budget (page), **6× over 6 h (30 min)** = 5% (page), **1× over 3 d (6 h)** = 10% (ticket).
- Implement with **log search alerts or Prometheus recording and alert rules** (notes #25, #27), route by service/team label, and attach runbooks. This replaces noisy cause-based alerts (high CPU) with **symptom-based** alerting.

### 4. Error Budget Policy and Release Management
- A written policy: if the budget is **exhausted**, freeze risky releases, prioritize reliability work, and require approval for exceptions. If the budget is healthy, ship faster. It makes reliability a **shared product decision** (product, dev and SRE), not an argument.
- Safe delivery: **progressive rollouts** (canary, rings, slots, Front Door/Container Apps traffic splitting), **feature flags** (Azure App Configuration), automated **rollback on SLO regression**, **change freezes** for peak events, and **deployment annotations** on dashboards (notes #20, #21).

### 5. Incident Management
- **Process**: detect → declare (severity SEV1–SEV4) → assign roles (**Incident Commander, Operations lead, Communications lead, Scribe**) → **mitigate first** (rollback, failover, scale, disable feature) → communicate (status page, stakeholders; **Azure Service Health** for platform issues) → resolve → **postmortem**. Track **MTTD, MTTA, MTTR** and the incident rate.
- **Tooling**: Azure Monitor alerts → action groups → **PagerDuty/Opsgenie/Teams/ITSM**, chat-ops channels, runbooks (Automation/Logic Apps), **Resource Health, Change Analysis, Activity Log** for "what changed?", and Sentinel for security incidents (note #24). **Azure SRE Agent** (newer, AI-assisted incident investigation) is an emerging option, so check its current status.

### 6. Blameless Postmortems and Learning
- A **blameless review** within days: timeline (UTC), impact (users, duration, budget burned), **root causes and contributing factors** (5 whys, system and process, not people), what went well/badly, **detection and response gaps**, and **tracked action items** (owner, due date, priority) with follow-up in the sprint. Share widely, and aggregate trends (common causes, repeat incidents).

### 7. Resilience Design Principles
- **Eliminate single points of failure**: **Availability Zones** (zone-redundant services/zonal spread), **multi-region** for the highest tiers, stateless services, **idempotent** operations, and static stability (no control-plane dependency during failover).
- **Failure-handling patterns**: **timeouts, retries with exponential backoff and jitter, circuit breakers, bulkheads, rate limiting, load shedding, graceful degradation**, queue-based load leveling, health endpoints (liveness/readiness), and **cell-based/stamp architectures** to limit blast radius. Document **dependency maps** and failure modes (FMEA).

### 8. DR Strategy, RTO and RPO
- **RTO** (how long to recover) and **RPO** (how much data loss is acceptable) are set **per tier** (Tier 0 critical → Tier 3 non-critical). Strategies, from costly to cheap: **active-active multi-region**, **active-passive hot/warm standby**, **pilot light**, **backup and restore**.
- Per service: SQL **failover groups**, Cosmos DB multi-region, Storage **GZRS/RA-GZRS**, PostgreSQL cross-region replicas, ACR geo-replication, Front Door/Traffic Manager for traffic, AKS in two regions via GitOps (notes #14–#17, #9, #10, #4). DR that isn't **tested regularly** is not DR.

### 9. Azure Backup
- **Recovery Services vault / Backup vault** with **policies** (schedule, instant restore snapshots, daily/weekly/monthly/yearly retention). Workloads: **VMs, SQL/SAP HANA in VMs, Azure Files, Blobs, Managed Disks, AKS, PostgreSQL**. Storage redundancy: LRS/ZRS/GRS with **Cross Region Restore**.
- **Ransomware hardening**: **soft delete**, **immutable vaults**, **Multi-user authorization (Resource Guard)** so a compromised admin can't delete backups alone, RBAC separation, and alerts on backup failures. The **Business Continuity Center** gives a single view of protection and DR across subscriptions.

### 10. Azure Site Recovery (ASR)
- Replicates **VMs (Azure-to-Azure, VMware/Hyper-V/physical to Azure)** continuously (crash-consistent points about every 5 minutes, app-consistent snapshots on a schedule), with **recovery plans** (ordered groups, scripts/manual steps), **non-disruptive test failover** into an isolated network, **failover, reprotect and failback**.
- Needs target networking (VNet, NSGs, IPs, DNS and load balancers) prepared in the DR region, and capacity (quota, **capacity reservations**) there. App-level replication is often better for databases.

### 11. Chaos Engineering and Load Testing
- **Azure Chaos Studio**: **experiments** with **steps → branches → actions (faults)** against **targets** (agent-based faults: CPU/memory pressure, network latency/disconnect, process kill; service-direct faults: **Cosmos DB failover, VM/VMSS shutdown, NSG rule, Key Vault access denied, AKS Chaos Mesh pod/network faults**). The experiment's **managed identity** needs RBAC on targets, and runs integrate with CI/CD and monitoring.
- **Azure Load Testing**: managed JMeter/URL-based tests with **pass/fail criteria** (P95, error %), many engine instances, and server-side metrics from Azure resources and Application Insights, for **capacity planning and regression** gates.

### 12. Capacity Planning and Quotas
- Forecast demand (growth, seasonality, launches), measure **headroom** (N+1/N+2, target peak at 50–70% utilization), set **autoscale** limits and **scale units**, check **subscription quotas** (vCPU per family/region, public IPs, storage accounts) and **request increases early**, buy **capacity reservations** for critical zones, and validate with load tests.
- Use **Azure Advisor** (right-sizing, reliability recommendations), **Service Health** (planned maintenance), and **Resource Health** to keep the plan grounded.

### 13. Toil Reduction and Automation
- **Toil** = manual, repetitive, automatable work that scales with the service. Reduce it with **IaC and pipelines** (note #22), **self-healing** (autoscale, health probes, VMSS automatic repairs, Kubernetes probes, App Service Autoheal), **runbook automation** (Azure Automation, Logic Apps, Functions via action groups/Event Grid), **Update Manager**, and **policy-based remediation**. Target keeping toil below about 50% of an SRE's time.

### 14. FinOps and Cost Management
- **Cost Management + Billing**: **cost analysis** (by tag/service/RG), **budgets** and **anomaly alerts**, **exports**, **Advisor cost recommendations**, **Reservations** and **Savings Plans** (coverage and utilization targets), **Azure Hybrid Benefit**, dev/test shutdown schedules, storage tiering and log-volume control (notes #8, #14, #25).
- **FinOps loop**: **Inform** (tagging, showback/chargeback, unit economics such as cost per transaction/tenant), **Optimize** (rightsizing, commitments, waste removal), **Operate** (governance, budgets in the pipeline, regular reviews). Reliability and cost trade-offs are explicit (a multi-region active-active design costs roughly 2×).

### 15. Production Readiness and the Well-Architected Framework
- A **Production Readiness Review (PRR)** checklist before launch: SLOs and alerts, runbooks, on-call, capacity and load test results, backup/DR tested, security review, dependency SLAs, rollback plan, cost estimate. The **Azure Well-Architected Review/Assessment** and **Advisor score** provide a structured gap analysis across the five pillars.

---

## Useful Queries
- SLI (latency and success) from Application Insights: `requests | where timestamp > ago(30d) | summarize total=count(), good=countif(success == true and duration < 500) | extend sli = round(good * 100.0 / total, 3)`
- Error ratio per 5 min (for burn rate): `requests | where timestamp > ago(1h) | summarize bad=countif(success == false), total=count() by bin(timestamp, 5m) | extend errorRatio = todouble(bad) / total`
- Burn rate = (error ratio over the window) / (1 − SLO). Example: SLO 99.9% and observed 1.44% errors over 1 h gives a burn rate of 14.4.

---

## Interview Questions – Product-Company Mindset

**Q1. Explain SLI, SLO, SLA and error budget, and show how you would implement an SLO on Azure. Step by step.**
**A:** An **SLI** is a measured ratio of good to valid events, an **SLO** is the internal target over a window, an **SLA** is the external commitment, and the **error budget** (1 − SLO) is the allowed unreliability that governs release pace. Implementation: pick a **critical user journey** (checkout), define the SLI (successful `POST /checkout` under 500 ms), measure it from **Application Insights `requests`** or ingress metrics (note #26), build a **Workbook** (**Monitor → Workbooks → + New → Add query**) showing the SLI, remaining error budget and burn rate, set the SLO (99.9% / 30 days) with the product owner, then add **burn-rate alerts** and review monthly. The SLO should be tighter than the SLA and based on what users actually notice.

**Q2. How do you create burn-rate alerts? Step by step.**
**A:** Compute the **error ratio** with a query/recording rule over several windows. Create alerts in **Monitor → Alerts → + Create → Alert rule → Custom log search** (or Prometheus rule groups, note #27): **page** if the **1 h burn rate > 14.4 and the 5 min burn rate > 14.4**; **page** if **6 h > 6 and 30 min > 6**; **ticket** if **3 d > 1 and 6 h > 1**. Set severities and **action groups** (PagerDuty for Sev1, Teams/ticket for the rest), add a **runbook link** and the service/team in the alert dimensions. Test by injecting failures (Chaos Studio) and confirm that the page arrives with the right context. This reduces noise because only budget-threatening problems page the on-call.

**Q3. Your error budget is exhausted but product wants to ship a big feature. What do you do?**
**A:** Follow the **pre-agreed error budget policy** instead of debating opinions: freeze non-critical releases, redirect engineering time to the **top causes of budget burn** (from incident and SLI data), and allow only changes that improve reliability or are critical fixes with executive sign-off. Show the data (burn by cause, customer impact). If the feature is truly critical, reduce the risk with **feature flags, canary rollout and extra monitoring**, and agree the exit criteria for returning to normal. Over time review whether the **SLO is right** (too strict or too lenient), because the policy only works when the SLO reflects real user needs.

**Q4. A SEV1 is declared. What happens in the first 15 minutes, and which Azure tools do you use?**
**A:** **Acknowledge the page**, declare SEV1 in the incident channel, assign the **Incident Commander, Ops lead, Comms lead and Scribe**. **Assess impact** (SLO dashboards, **Application Map/Failures**, availability tests), ask **"is it Azure or us?"** (**Service Health/Resource Health**) and **"what changed?"** (**Activity Log, Change Analysis, recent deployments**). **Mitigate first**: roll back the release, shift traffic (Front Door), scale out, fail over a database, or disable a feature flag. Post updates to stakeholders every 15–30 minutes, record the timeline, and after stabilization continue root-cause analysis and schedule the **blameless postmortem**.

**Q5. How do you run a blameless postmortem, and what makes it effective?**
**A:** Within a few days, with all responders: a **timeline** (detection, escalation, mitigation, resolution), **impact** (users affected, duration, error budget burned), **root causes and contributing factors** (technical and process, using "5 whys"), **what worked and didn't** (detection delay, unclear runbooks, missing dashboards), and **action items** with owners, priorities and dates, split into **prevent, detect, mitigate**. Avoid naming individuals as causes, focus on how the system allowed the failure. Track actions in the backlog until done, review recurring themes quarterly, and share the learning widely. A postmortem without completed action items is just documentation.

**Q6. Design HA and DR for a Tier-1 web platform and compute its availability.**
**A:** In-region: **zone-redundant** Front Door → App Gateway/AKS across 3 zones → zone-redundant SQL (or Cosmos DB), ZRS storage, Key Vault. Cross-region: a **second region** (warm standby or active-active) with SQL **failover group**, geo-replicated ACR, GitOps-deployed identical stack, Front Door health probes for failover, and DNS/TTL planning. Target example **RTO 15 min, RPO ≤ 5 min**. Composite SLA: serial dependencies multiply (e.g., App 99.99% × SQL 99.995% × Front Door 99.99% ≈ 99.975%), and a second region in parallel raises the theoretical figure, though real availability is bounded by **failover automation, shared dependencies and operator error**. Prove it with **DR drills**.

**Q7. How do you set up Azure Backup with ransomware protection? Step by step.**
**A:** **Recovery Services vaults → + Create** (Subscription, RG, Name, Region) → **Settings → Properties → Backup Configuration**: **GRS** (or ZRS) and **Cross Region Restore** → **Update**. **Security settings**: **Soft delete** on, **Immutable vault** (enable and lock after validation), and **Multi-user authorization** using a **Resource Guard** in a separate subscription/tenant. **Manage → Backup policies → + Add** (Azure VM): daily at off-peak, **instant restore 2–5 days**, daily 30, weekly 12, monthly 12, yearly retention as required. **Backup → Azure → Virtual machine → select policy → add VMs → Enable backup**. Alert on failures, test restores monthly (**Backup items → VM → Restore VM → restore point → Create new**), and monitor via the Business Continuity Center.

**Q8. How do you configure Site Recovery and perform a DR drill? Step by step.**
**A:** In a **Recovery Services vault in the target region**: **Site Recovery → Enable Site Recovery → Azure virtual machines → Enable replication**. Select the **source** region/RG, **pick VMs**, set **target** region, RG, **VNet/subnet**, **cache storage account** and a **replication policy** (recovery point retention 24 h, app-consistent snapshots every 4 h) → **Enable replication**. Create a **Recovery plan** (**Manage → Recovery Plans → + Recovery plan**) with ordered groups (data → app → web) and scripts/manual steps (DNS, load balancer). **Drill**: **Replicated items → Test failover** (latest processed point, isolated test VNet), validate the app, then **Cleanup test failover**. Real failover → **Failover**, then **Reprotect** and **Failback**. Pre-provision capacity and networking in the DR region.

**Q9. How do you introduce chaos engineering safely with Azure Chaos Studio? Step by step.**
**A:** Start in **pre-production** with a hypothesis ("if one AKS pod/zone fails, the SLO holds"). In **Chaos Studio → Targets**, select the resources and **Enable targets** (service-direct or agent-based) with the needed capabilities. **Experiments → + Create**: Name, Region, **System-assigned managed identity** → **Experiment designer**: **+ Add step → + Add branch → + Add action → Add fault** (e.g., *Cosmos DB failover*, *VMSS shutdown (zone)*, *AKS Chaos Mesh pod failure*, *network latency*), set **duration/parameters**, pick **target resources** → **Review + create**. Grant the experiment's identity the **RBAC role** on the targets, then **Start**. Watch dashboards and alerts, define abort conditions, and capture findings. Run **game days** regularly, add chaos to the pipeline for critical services, and expand to production carefully with small blast radius.

**Q10. How do you do capacity planning and load testing before a big launch? Step by step.**
**A:** Estimate peak traffic (marketing forecast × safety factor), then create a test in **Azure Load Testing → + Create** a resource → **Tests → + Create → URL-based or upload a JMeter script**: **Load** (engine instances, virtual users, ramp-up, duration), **Test criteria** (P95 < 500 ms, error rate < 1%), and **Monitoring** (add App Service, AKS, SQL, Cosmos for server-side metrics) → **Run**. Compare results with **Application Insights** and find the bottleneck (DB DTUs, thread pools, connection limits, autoscale lag). Fix and rerun, then verify **quotas** (**Subscriptions → Usage + quotas → request increase**), autoscale max, **headroom (N+1)**, warm instances/pre-scaling, and capacity reservations for zonal critical SKUs. Keep a launch checklist and rollback plan.

**Q11. How do you build a FinOps practice on Azure that engineering teams actually follow?**
**A:** **Inform**: mandatory tags (`team`, `env`, `costcenter`) enforced by Policy, **Cost analysis** views and **showback** dashboards per team, and **unit economics** (cost per request or customer). **Optimize**: act on **Advisor** (idle/oversized resources), buy **Reservations/Savings Plans** for the steady baseline (**Reservations → + Add → select product, scope, term → Purchase**) and track coverage/utilization, use **Spot, autoscale, dev/test shutdown, storage tiering** and log filtering. **Operate**: **budgets with alerts** (**Cost Management → Budgets → + Add**) and **anomaly alerts**, a monthly review with owners, and cost checks in the PR/pipeline (Infracost). Make costs visible next to reliability, and agree explicit trade-offs.

**Q12. How do you keep on-call sustainable and reduce toil, and what do you check in a Production Readiness Review?**
**A:** **On-call health**: alert only on actionable, SLO-based symptoms, track pages per shift and after-hours load, keep **runbooks** current, use a **follow-the-sun or ≥ 6-person rotation**, with clear escalation, shadowing and compensation. **Toil**: measure it, then automate the top items (self-healing via autoscale/auto-repair/probes, runbooks triggered by action groups, **Update Manager**, IaC and policy remediation). **PRR checklist**: SLOs/SLIs and dashboards, alerts with runbooks, **load and failover test results**, backup/restore and DR tested, dependency SLAs and failure modes, security and compliance review, quota/capacity, rollback and feature flags, cost estimate, on-call ownership. Services that fail the PRR don't launch.
