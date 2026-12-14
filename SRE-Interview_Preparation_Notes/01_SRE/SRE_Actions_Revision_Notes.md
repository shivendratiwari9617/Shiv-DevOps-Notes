# SRE — Actions: Revision Notes (Short Form, Technical)

**Scope:** Section 1 (SRE) → **Actions**, 6 actions.
**Format per action:** **90-second answer** = *What it means* (the action in plain words) → *How it works* (the steps you actually take), then **Interview Q&A**.
Concepts behind each action are in `SRE_Concepts_Revision_Notes.md` and `SRE_Terms_Revision_Notes.md`; they are referenced, not repeated.

| # | Action |
|---|---|
| A1 | Define SLOs with product teams |
| A2 | Lead incidents: mitigate first, root-cause later |
| A3 | Write postmortems with contributing factors and tracked action items |
| A4 | Measure toil and automate the biggest sources |
| A5 | Review service designs for failure modes before launch |
| A6 | Answer design questions in a fixed order |

---

## A1. Define SLOs with Product Teams

### 90-second answer
**What it means**
- Agree, together with product, a measurable reliability target for each critical user journey, and the rules that follow from it. SRE brings the data and math; product brings user and business priorities.

**How it works** (steps)
1. **List CUJs** with product (login, search, checkout). Pick the few that matter most.
2. **Choose SLIs** per journey as `good / valid` ratios: availability (non-5xx), latency (for example under 800 ms), plus correctness or freshness where relevant. Measure at the load balancer or client.
3. **Baseline:** collect 4+ weeks of SLI data; look at percentiles, not averages.
4. **Propose a target** from user pain thresholds, the baseline, the SLA, and dependency limits (G7). Start achievable, then tighten.
5. **Negotiate** by translating each target into budget minutes and trade-offs (99.9% ≈ 43.2 min per 30 days; 99.99% ≈ 4.3 min) and the cost of the extra nine.
6. **Write it down:** service, owner, SLI definition, target, window, exclusions, dashboard link.
7. **Implement:** measurement, dashboards, and burn-rate alerts (Terms #3).
8. **Agree the error budget policy** (what happens when the budget is spent) and get sign-off from product and engineering leaders.
9. **Review** quarterly or after major incidents.

*Example SLO:* "99.9% of `POST /checkout` requests return non-5xx in under 800 ms, rolling 30 days."

### Interview Q&A
- **Q: Product says "we need five nines." What do you do?** Ask what user harm they want to prevent, show the cost and budget minutes of five nines (≈ 26 s per 30 days), compare with dependency and SLA limits, and propose a target by journey with a plan to tighten it over time.
- **Q: Where do you set the first SLO when you have no history?** Instrument first and set a provisional target from user expectations and similar services; review after 4–8 weeks of data.
- **Q: How do you get engineering to respect the budget?** Pre-agreed written policy with leadership sign-off, visible budget dashboards, and release gating tied to burn.

---

## A2. Lead Incidents: Mitigate First, Root-Cause Later

### 90-second answer
**What it means**
- As Incident Commander, coordinate the response to restore service quickly and safely. Stopping user impact comes before understanding why it happened.

**How it works** (steps)
1. **Acknowledge and declare:** set severity (Terms #7), open an incident channel or bridge, announce yourself as IC.
2. **Assign roles:** ops lead, communications lead, scribe, SMEs. The IC does not debug.
3. **Establish impact and scope:** which journeys, how many users, since when, which regions. Use SLO dashboards.
4. **Ask "what changed?":** deploys, feature flags, config, traffic pattern, dependency or provider status, certificate or quota expiry.
5. **Mitigate with the lowest-risk reversible action:** rollback, flag off, traffic shift or failover, scale out, shed load, restart. Time-box hypotheses (for example 10–15 minutes) and run safe tests in parallel.
6. **Communicate on a fixed cadence:** status, impact, actions in progress, next update time (for example every 15–30 minutes for SEV1). Executives and customer support get the same facts.
7. **Verify recovery** against SLIs, not just "errors stopped"; watch for relapse.
8. **Stand down:** record the timeline, preserve evidence (logs, dumps) before restarts where feasible, hand over properly if the incident exceeds 1–2 hours, and schedule the postmortem (A3).

### Interview Q&A
- **Q: Two senior engineers disagree on the fix.** Time-box the debate, prefer the reversible, lowest-risk option (usually rollback), parallelise only if safe, make and log the decision, revisit afterwards.
- **Q: You do not know the cause yet. What do you do?** Mitigate on symptoms: roll back recent changes, fail over, shed load, or disable the suspect feature; root cause can wait.
- **Q: How do you keep a long incident healthy?** Rotate the IC and responders after 1–2 hours, keep a scribe, take breaks, and keep updates flowing.

---

## A3. Write Postmortems with Contributing Factors and Tracked Action Items

### 90-second answer
**What it means**
- A written, blameless review of an incident that explains how the system and process allowed it, and commits to specific, owned fixes.

**How it works** (steps)
1. **Decide when to write one:** SEV1/SEV2, data loss, manual intervention needed, repeat issues, or notable near misses.
2. **Assign an owner** within a day or two and gather data: monitoring graphs, logs, deploy history, chat timeline.
3. **Draft within a few working days** while memory is fresh. Sections: **summary and impact** (users, duration, revenue), **timeline**, **detection**, **response**, **contributing factors**, **what went well / badly / where we got lucky**, **action items**, **lessons**.
4. **Focus on conditions, not people:** ask "why did this action make sense at the time?" Avoid "human error" as a cause.
5. **Contributing factors, not one root cause:** complex failures involve several interacting causes (a missing test, no canary, a risky default, alert gap). 5 Whys alone forces a single chain.
6. **Action items:** each has an owner, priority, due date, and ticket. Prefer fixes that remove a class of failure (guardrails, automation, tests, safe defaults) over "be more careful" or "update the doc." Separate **mitigate**, **prevent**, and **detect** items.
7. **Review meeting,** then publish widely.
8. **Track to closure** and review trends across postmortems (recurring causes, time to close).

### Interview Q&A
- **Q: How do you run a postmortem when leadership wants someone blamed?** Explain that blame hides information; offer accountability for fixing systems through owned action items and a review of process and decisions.
- **Q: What makes a good action item?** Specific, owned, dated, verifiable, and targeted at the cause class. "Add canary stage for config pushes with automatic rollback" is good; "be careful with configs" is not.
- **Q: How do you know a postmortem was worthwhile?** Action items closed, the same failure class does not recur, detection or recovery time improves, and others learn from it.

---

## A4. Measure Toil and Automate the Biggest Sources

### 90-second answer
**What it means**
- Quantify how much time the team spends on manual, repetitive, automatable work, then remove or automate the largest sources first.

**How it works** (steps)
1. **Define toil** with the team (Concepts C4): manual, repetitive, automatable, reactive, no lasting value, scales with the service.
2. **Measure:** label tickets and pages by type, run a short weekly time survey, or sample on-call logs. Compute **toil % = toil hours / total working hours** per person and team.
3. **Rank** the top 5 sources by hours per week.
4. **Estimate return:** `payback weeks = build hours / hours saved per week`. Example: 6 h/week toil, 40 h to automate → about 7 weeks.
5. **Eliminate before automating:** can the task be removed by changing defaults, design, or process? Prefer self-service for requests from other teams.
6. **Build safely:** idempotent, dry-run, logged, tested, reviewed, with rollback and approval for destructive steps.
7. **Verify:** re-measure toil hours and pages; confirm the work did not move elsewhere.
8. **Report** the trend (toil %, hours saved) and keep it under about 50%.

### Interview Q&A
- **Q: How do you decide what to automate first?** Highest hours saved relative to effort, then risk reduction and on-call pain, including maintenance cost of the automation.
- **Q: Give an example of reducing toil.** Use numbers: "Access requests took about 12 hours per week; a self-service workflow with approval and audit cut it to under 1 hour."
- **Q: How do you stop toil from coming back?** Track toil % and ticket volume continuously, add guardrails, and review the top sources each quarter.

---

## A5. Review Service Designs for Failure Modes Before Launch

### 90-second answer
**What it means**
- Examine a service's design before launch and find what can go wrong, how you would detect it, and what limits the damage. This is the core of a production readiness review (Concepts N3).

**How it works** (steps)
1. **Collect inputs:** design doc, architecture diagram, dependency list, expected load, SLOs, rollout plan.
2. **Map dependencies and data flow:** every upstream, downstream, data store, queue, and shared platform (DNS, IAM, config, certificates).
3. **For each component and dependency ask "what if it is down, slow, or wrong?"** and fill a lightweight table:

| Failure mode | Detection | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Database primary fails | Replica lag and error alerts | Writes fail | Automated failover, tested | DB team |

4. **Check the standard list:** SPOFs, timeouts and retries with budgets, idempotency, graceful degradation, capacity and load tests, data durability and tested restores, safe rollout and rollback, observability and burn-rate alerts, on-call and runbooks, security and DR (RTO/RPO).
5. **Classify findings** as launch blockers, conditional (with deadline), or follow-ups.
6. **Document and sign off:** go, conditional go, or not ready, with named owners.

### Interview Q&A
- **Q: What are the first things you look for?** Single points of failure, unbounded retries and missing timeouts, hard dependencies on things with lower availability than your SLO, no rollback path, untested backups and failover, and gaps in detection.
- **Q: Team wants to launch despite a major gap.** Quantify the risk, offer mitigations (limited rollout, feature flag, reduced scope, conditional go with deadline), and get explicit written risk acceptance from the business owner.
- **Q: How do you keep reviews from becoming a bottleneck?** Risk-tier services, use a short checklist plus conversation, review early in design, and reuse templates and shared libraries.

---

## A6. Answer Design Questions in a Fixed Order

### 90-second answer
**What it means**
- Use the same structure for every system-design interview so you cover reliability, scale, and operations without rambling, and show you think about failure first.

**How it works** (order and rough time for a 45-minute round)
1. **Clarify (5 min):** users, use cases, scale, read/write ratio, latency and availability targets (**SLOs**), consistency needs, constraints.
2. **Estimate (5 min):** QPS = per day / 86,400 with peak 3–10×; storage = `items × size × retention × replicas`; bandwidth = `QPS × payload`.
3. **Design (10 min):** components, APIs, data model, data flow.
4. **Reliability deep dive (15 min):** for each component "what if it is down, slow, or wrong?" Cover redundancy, replication and failover, timeouts and retries, idempotency, degradation, data durability, backups.
5. **Operations (5 min):** observability and burn-rate alerts, deploy and rollback, config safety, capacity, runbooks.
6. **Trade-offs (5 min):** alternatives, costs, what you would build first (MVP) versus later; security and compliance.

*Mini example (rate limiter):* clarify per-user vs global limits and 99.99% availability; estimate 100k QPS peak; design token bucket in a replicated in-memory store with a local fallback; failure modes: store down → fail-open to a coarse local limit, hot keys, clock skew; operations: metrics on rejections, canary config changes; trade-off: accuracy vs latency and consistency.

### Interview Q&A
- **Q: What should you do first in any design round?** Ask clarifying questions and state the SLOs; designing without scale and availability targets is guessing.
- **Q: How do you show senior-level thinking?** Name failure modes unprompted, give numbers and justify them, discuss rollout, migration, and operations, and state trade-offs and an MVP path.
- **Q: What if you realise the design has a flaw midway?** Say so, explain the impact, and adjust; changing design in response to constraints is a positive signal.

---

## One-Page Recap

| Action | Remember this |
|---|---|
| A1 Define SLOs | CUJs → SLIs → baseline → target → budget minutes → policy sign-off → review quarterly |
| A2 Lead incidents | Declare, assign roles, scope impact, ask "what changed?", mitigate reversibly, communicate on cadence, verify with SLIs, hand over |
| A3 Postmortems | Blameless, contributing factors, owned and dated actions that remove a class of failure, tracked to closure |
| A4 Toil | Measure toil %, rank top 5, payback = build hours / hours saved per week, eliminate then automate safely |
| A5 Design review | Dependency map, "down, slow, or wrong?" table, standard checklist, blocker / conditional / follow-up, written sign-off |
| A6 Design answers | Clarify and SLOs → estimate → design → reliability deep dive → operations → trade-offs |
