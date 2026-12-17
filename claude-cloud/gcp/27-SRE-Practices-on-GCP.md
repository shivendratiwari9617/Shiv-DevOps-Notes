# 27. SRE Practices on GCP

## Main Topic – Site Reliability Engineering on GCP
SRE is Google's discipline of **applying software engineering to operations**, so that services are **reliable, scalable and efficient**. Its core tools are **SLIs/SLOs and error budgets** (a data-driven balance between reliability and feature speed), **toil elimination through automation**, **blameless incident management and postmortems**, **capacity planning**, **disaster recovery (RTO/RPO)**, **progressive delivery**, and **cost efficiency**. On GCP, these practices are implemented with **Cloud Monitoring SLOs, Cloud Logging/Trace, Cloud Deploy, regional/multi-region architectures, Backup and DR, and FinOps tooling**.

---

## Entities and Sub-Entities

### 1. SLI (Service Level Indicator)
- A **quantitative measure of user experience**, ideally expressed as **good events / valid events**: **availability** (non-5xx / total), **latency** (requests < 300ms / total), **freshness** (data updated < 10 min), **correctness**, **throughput**, **durability**.
- **Measure close to the user**: LB request logs/metrics, or **synthetic checks** for critical journeys. Server-side app metrics miss failures in the network and LB path.

### 2. SLO (Service Level Objective)
- An **internal target** for an SLI over a **compliance window** (e.g., **99.9% of checkout requests succeed over a rolling 28 days**). Set it from **user expectations and business needs, not 100%**, and keep it **stricter than the SLA**.
- **Critical User Journeys (CUJs)**: define SLOs per journey (login, search, checkout), not per microservice in isolation.

### 3. SLA (Service Level Agreement)
- An **external contractual commitment** with **financial penalties/credits** (e.g., 99.5%). SLA < SLO, so there's a buffer to fix problems before contracts are breached. Remember that your SLA is **limited by your dependencies' SLAs** (composite availability).
- **Composite availability**: serial dependencies **multiply** (99.95% × 99.95% ≈ 99.9%). **Redundancy (parallel)** improves it: 1 − (1 − A)².

### 4. Error Budget
- **Error budget = 1 − SLO** (99.9% → 0.1% ≈ **40 min / 28 days**). It is the **allowed unreliability** that can be spent on releases, experiments and maintenance.
- **Error budget policy**: an agreed document saying what happens when the budget is exhausted: **feature freeze, reliability work prioritized, postmortem required, release gating**. It keeps decisions data-driven between product and SRE.
- **Burn rate**: how fast the budget is consumed (1 = exactly on budget over the window). Use **multi-window multi-burn-rate alerting** (14.4× over 1h/5m → page, 6× over 6h/30m → page/ticket, 1× over 3d → ticket).

### 5. Toil
- Work that is **manual, repetitive, automatable, tactical, has no enduring value, and scales linearly** with service growth (e.g., manually restarting pods, creating projects by hand, rotating certs by hand).
- Google's rule: **keep toil under 50%** of SRE time. Measure it, then **automate** (Terraform project factory, auto-remediation functions, self-service platforms, autoscaling/autohealing).

### 6. Monitoring and Alerting Philosophy
- **Four golden signals**: **Latency, Traffic, Errors, Saturation**. Other frameworks: RED (Rate/Errors/Duration) for services, USE (Utilization/Saturation/Errors) for resources.
- **Page on symptoms (SLO burn), not causes**. Every page must be **urgent, actionable and user-impacting**, with a **runbook** link. Everything else goes to tickets/dashboards.

### 7. Incident Management
- **Roles (Incident Command System)**: **Incident Commander (IC)** (coordinates, decides), **Operations/Tech Lead** (hands-on mitigation), **Communications Lead** (status page, stakeholders), **Scribe** (timeline).
- **Severity levels** (SEV1–SEV4) with clear criteria (user impact, revenue, data loss) and response expectations. **Mitigate first, root-cause later** (rollback, failover, traffic drain, feature flag off).
- **Lifecycle**: Detect → Triage → Mitigate → Resolve → **Postmortem** → follow-up action items. **Metrics**: **MTTD, MTTA, MTTM/MTTR**, incident counts by severity.
- GCP tooling: **Cloud Monitoring incidents + PagerDuty/Opsgenie**, **Personalized Service Health** (Google-side incidents affecting your projects), Slack/Chat war rooms, status pages.

### 8. Blameless Postmortems
- A written record of **impact, timeline, root cause(s) and contributing factors, detection, resolution, what went well/badly, and action items with owners and deadlines**. **Blameless** means focusing on **systems and processes, not individuals**.
- Triggered by SLO-impacting incidents, data loss, on-call escalations or near misses. Shared widely and **tracked to completion**. Recurring themes feed the reliability roadmap.

### 9. On-call Practices
- **Sustainable rotations** (e.g., follow-the-sun or weekly primary/secondary). Google's guideline is about **≤ 2 incidents per 12-hour shift**, with compensation and handoff notes.
- **Runbooks/playbooks**, **escalation policies**, **alert hygiene reviews** (remove noisy or non-actionable alerts), and **wheel-of-misfortune** training drills.

### 10. Release Engineering and Change Management
- About **70% of outages come from changes**. Use **progressive delivery**: canary → gradual rollout → full, with **automated rollback on SLO regression** (Cloud Deploy canary + verification), **feature flags** and **small, frequent releases**.
- **Change freezes** during peak events (Cloud Deploy deploy policies) and **staged rollouts across regions** (one region/wave at a time) to limit blast radius.

### 11. Disaster Recovery (DR)
- **RTO (Recovery Time Objective)**: max acceptable **downtime**. **RPO (Recovery Point Objective)**: max acceptable **data loss** (time).
- **DR patterns (from cold to hot)**: **Backup & Restore** (hours RTO, cheapest) → **Pilot Light** (core data replicated, minimal compute) → **Warm Standby** (scaled-down full environment) → **Multi-site Active-Active** (near-zero RTO/RPO, most expensive).
- **GCP building blocks**: **regional resources (multi-zone)** for zone failures. **Multi-region** for region failures: global LB, **Spanner multi-region**, Cloud SQL **cross-region replicas/Advanced DR**, GCS **dual-region with turbo replication**, Backup for GKE, **Backup and DR Service**, Terraform to rebuild infrastructure, **cross-region Artifact Registry**.
- **DR testing**: regular **failover drills/game days**, with documented and timed runbooks. An untested DR plan doesn't count as a plan.

### 12. Capacity Planning
- **Forecast demand** (organic growth + launches + seasonal peaks), **load-test** to find per-instance capacity and breaking points, and provision **N+2 redundancy** (survive one zone/instance failure plus one planned maintenance).
- **GCP specifics**: **quotas** (request increases ahead of time, monitor quota-usage metrics), **reservations** for guaranteed capacity (GPUs, big events), **autoscaling limits** (max replicas/nodes), and checks that **dependencies (DBs, third-party APIs) can scale**.

### 13. Resilience Engineering
- **Graceful degradation** (serve cached or partial results), **load shedding** (drop low-priority traffic under overload), **rate limiting**, **circuit breakers**, **timeouts with retries + exponential backoff + jitter** (prevent retry storms), **bulkheads**, idempotency.
- **Chaos engineering**: controlled fault injection (kill pods/nodes, zone drain, latency injection through Cloud Service Mesh/LB fault injection) to **validate resilience** before real incidents.

### 14. Cost Efficiency (FinOps for SRE)
- **Visibility**: billing export → BigQuery + **labels** (team/env/service) → per-team dashboards and **unit economics** (cost per request/order/customer).
- **Optimization**: **rightsizing** (Recommender, VPA), **autoscaling**, **Spot VMs/Spot node pools**, **CUDs** for baselines, storage lifecycle, log exclusions, and turning off idle resources. **Governance**: budgets + alerts, chargeback/showback, cost reviews.
- **Reliability vs cost trade-off**: each extra "9" costs roughly **10× more**. Pick SLOs that match business value.

### 15. Production Readiness Review (PRR)
- A checklist before a service goes to production or SRE takes it on: **SLOs defined, dashboards/alerts/runbooks, capacity and load tests, DR/backup plan, security review, dependency analysis, rollout/rollback strategy, on-call ownership**.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you define SLOs for a new product service? Walk through it.**
**A:** 1) Identify **critical user journeys** with product (e.g., checkout). 2) Choose **SLIs measured close to the user**: availability = LB non-5xx / total, latency = % of requests < 500ms (from LB distribution metrics). 3) Use **historical data** (2–4 weeks) to set an **achievable target** (e.g., 99.9%) that matches user expectations. Don't aim for 100%. 4) Agree an **error budget policy** with product/eng leadership. 5) Implement it in **Cloud Monitoring SLOs** with **multi-burn-rate alerts** (Terraform). 6) **Review quarterly** and tighten or loosen based on user feedback and business needs.

**Q2. The error budget is exhausted mid-month. What happens?**
**A:** Follow the **error budget policy**: **freeze feature launches** (only P0/security fixes and reliability improvements go out), point the team at the **top contributors to budget burn** (from postmortems and SLO breakdown: specific endpoints, dependencies, deploys), **slow down change velocity** (smaller canaries, extra approvals), and require **postmortems** for the incidents that consumed the budget. Resume normal releases when the budget recovers in the rolling window. This makes the reliability-vs-velocity trade-off **objective, not political**.

**Q3. Walk me through how you handle a SEV1 production outage.**
**A:** 1) **Acknowledge the page**, assess impact (SLO dashboards, error rates) and **declare SEV1**. Open a war room (Slack/Meet), **assign IC, Ops lead, Comms lead and scribe**. 2) **Mitigate first**: check **recent changes** (deploys, config, infra), **roll back** through Cloud Deploy, **fail over or drain** the bad region/zone through the LB, scale up, or **disable the feature flag**. 3) **Communicate** on a regular cadence (status page, stakeholders every 15–30 min). 4) After stabilizing, **verify recovery** through SLIs. 5) **Blameless postmortem** within 48–72h, with action items tracked to closure.

**Q4. What makes a good postmortem? What would you include?**
**A:** **Summary**, **impact** (users affected, duration, SLO/error budget consumed, revenue), **detailed timeline** (detection, escalation, mitigation timestamps), **root cause and contributing factors** (5 whys, technical + process), **detection analysis** (how did we find out, could we have detected it sooner?), **what went well / what went wrong / where we got lucky**, and **action items** (prevent, detect, mitigate) with **owners, priority and due dates**. It must be **blameless**, reviewed in a postmortem meeting, shared widely, and action items **tracked to completion**.

**Q5. Design DR for a critical payments platform with RTO 15 min and RPO ~0.**
**A:** RPO ~0 needs **synchronous cross-region replication**: **Spanner multi-region** (or AlloyDB/Cloud SQL Enterprise Plus with **Advanced DR** if a small RPO is acceptable). **Compute**: **active-active GKE regional clusters in 2 regions** behind a **global external Application LB / Multi-cluster Gateway** with health-check-based failover. **Messaging**: Pub/Sub (global). **Storage**: GCS **dual-region + turbo replication**. **Config/secrets**: replicated (Secret Manager automatic replication, Artifact Registry in both regions). **IaC** can rebuild everything. **Quarterly regional failover drills** prove the RTO is met. Monitor **replication lag and capacity headroom** in each region (each must handle 100% of traffic).

**Q6. How do you reduce toil for your SRE team? Give concrete examples.**
**A:** **Measure** toil first (tag tickets and on-call work for 2–4 weeks). Then automate the biggest buckets: **project/namespace provisioning → Terraform project factory + self-service portal**, **manual restarts → autohealing/liveness probes + auto-remediation functions** triggered by alerts, **cert renewals → Certificate Manager/Google-managed certs**, **access requests → PAM just-in-time with approvals**, **noisy alerts → SLO-based alerting** (deleting non-actionable alerts), **capacity tweaks → HPA/VPA/cluster autoscaler**. Track the **toil percentage** quarterly and keep it under 50%.

**Q7. How do you calculate the availability of a system with multiple dependencies?**
**A:** **Serial dependencies multiply**: LB (99.99%) × GKE regional (99.95%) × Cloud SQL HA (99.95%) ≈ **99.89%**, so your service can't promise more than that without redundancy. **Parallel/redundant components** improve it: two independent regions at 99.9% each give 1 − (0.001)² = **99.9999%** (in theory, assuming independent failures and working failover). Use this to **set realistic SLOs**, to **justify multi-region investment**, and to **reduce critical dependencies** (async, caching, graceful degradation for non-critical calls).

**Q8. How do you prepare the platform for a big sale event (10× normal traffic)?**
**A:** **Forecast** traffic with the business, then **load-test at 1.5–2× forecast** (staging that mirrors prod) to find bottlenecks (DB connections, Pub/Sub consumers, third-party rate limits). **Pre-scale/raise autoscaling limits**, raise **quotas** ahead of time, **reserve capacity** (Compute reservations), and **pre-warm** caches. Use **min instances** for Cloud Run. Set a **change freeze** (Cloud Deploy deploy policies), **staff war-room on-call**, prepare **runbooks** for load shedding/feature degradation, set up **Cloud Armor** rate limits and bot protection, and review **dashboards and SLO alerts**. Hold a **postmortem/retro** afterwards.

**Q9. How do you prevent retry storms and cascading failures in microservices?**
**A:** Use **timeouts on every call** (with deadline propagation), **retries with exponential backoff + jitter** and a **retry budget** (e.g., ≤ 10% extra load), and **circuit breakers** (Cloud Service Mesh outlier detection / LB outlier detection) that eject failing backends. Add **bulkheads** (separate pools per dependency), **load shedding** (return 429/503 early when saturated, prioritizing critical traffic), **rate limiting** at the edge (Cloud Armor/API Gateway), **graceful degradation** (cached or default responses), and **idempotent APIs** so retries are safe. Validate with **chaos tests**.

**Q10. How do you balance reliability and cost as an SRE lead in a product company?**
**A:** **Pick SLOs by business value**: each extra 9 costs about 10× more, so internal tools get 99.5% and checkout gets 99.95%. **Tier your services** (Tier-0 multi-region active-active, Tier-2 single region with backup/restore). **Right-size continuously** (VPA/Recommender), **autoscale** instead of overprovisioning, use **Spot** for fault-tolerant workloads and **CUDs** for baselines, and use the **error budget as an investment signal** (budget consistently unused → maybe over-engineered, room to cut cost or move faster). Track **unit cost per transaction** alongside SLOs, and review both in monthly **service reviews** with product and finance.
