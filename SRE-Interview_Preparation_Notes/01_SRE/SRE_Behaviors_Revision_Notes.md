# SRE — Behaviors: Revision Notes (Short Form)

**Scope:** Section 1 (SRE) → **Behaviors**, 6 behaviors.
**Format per behavior:** **90-second answer** = *What it means* (what an interviewer sees) → *How it works* (what you actually do, phrases to use, and a story skeleton), then **Interview Q&A**.
Technical background is in `SRE_Concepts_Revision_Notes.md`, `SRE_Terms_Revision_Notes.md`, and `SRE_Actions_Revision_Notes.md`.

**Story template (STAR+R):** **S**ituation → **T**ask (your role) → **A**ction (what *you* did, decisions, trade-offs) → **R**esult (numbers) → **R**eflection (what changed afterwards). All numbers in examples below are *illustrative placeholders*; replace them with your real ones.

| # | Behavior |
|---|---|
| B1 | Data-driven: "show me the SLO / the numbers" |
| B2 | Blameless: focuses on systems, not people |
| B3 | Says "no" to risky launches using error budgets |
| B4 | Calm under pressure; clear communication during incidents |
| B5 | Names failure modes unprompted; gives numbers and justifies choices |
| B6 | Fixes classes of problems, not single instances |

---

## B1. Data-Driven: "Show Me the SLO / the Numbers"

### 90-second answer
**What it means**
- Decisions, priorities, and claims are backed by measurements, not opinion, seniority, or gut feel. You ask for evidence and you bring evidence.

**How it works**
- **Before deciding,** ask: what is the SLI, what is the baseline, and compared to what? Use percentiles, not averages, and say how much data you have.
- **State uncertainty:** "p99 is 480 ms over the last 28 days; small sample on weekends." Separate correlation from causation; test the hypothesis (canary, A/B, rollback test).
- **Turn disagreement into a test:** "Let's run the change on 5% of traffic and compare error ratio and p99."
- **Use the budget as the shared language:** "We have used 70% of this month's budget" settles more than "it feels risky."
- **Phrases:** "What does the SLO say?", "What changed, and how do we know?", "What would convince us we are wrong?"
- **Story skeleton:** a decision that changed after the data (for example moved from "add more servers" to "fix a slow query" after traces showed 80% of latency in one dependency); result in latency or cost numbers.
- **Anti-patterns:** vanity dashboards, quoting averages, reporting uptime without defining it, metrics nobody uses to decide.

### Interview Q&A
- **Q: Tell me about a time data changed your decision.** Situation, the initial belief, the measurement that contradicted it, the new action, and the measured result.
- **Q: What if there is no data?** Say so, add the cheapest instrumentation or an experiment first, make a reversible provisional decision, and set a date to revisit.
- **Q: How do you measure the success of an SRE team?** SLO attainment, MTTR (as percentiles) and repeat incident rate, share of incidents detected by monitoring, toil %, on-call load, action-item closure, developer satisfaction, not uptime alone.

---

## B2. Blameless: Focuses on Systems, Not People

### 90-second answer
**What it means**
- When something fails, you look for how the system, process, and tooling allowed it, and you treat the people involved as acting sensibly with the information they had. Blameless is **not** "no accountability"; accountability means owning fixes.

**How it works**
- **Language:** "The pipeline allowed an unreviewed config to reach production," not "Sam pushed a bad config."
- **Key question:** "Why did this action make sense at the time?" Surface missing information, confusing tooling, pressure, and unsafe defaults.
- **Separate honest mistakes from reckless behaviour** (Just Culture): honest mistakes lead to system fixes; repeated deliberate disregard of safeguards is a management conversation, handled privately.
- **Make it safe to speak:** thank people for reporting near misses; leaders model it by owning their own mistakes first.
- **Output of blameless review:** contributing factors and owned, dated action items (Actions A3).
- **Story skeleton:** an incident caused by one engineer's change, where you shifted the review to the missing guardrail (for example no canary, no validation) and the fix prevented the whole class of error.
- **Anti-patterns:** "human error" as root cause, naming individuals in the summary, punishing the person who reported.

### Interview Q&A
- **Q: Leadership wants someone blamed.** Blame makes people hide mistakes and weakens learning. Offer accountability through owned action items and a review of decisions and process; keep any individual performance issue separate and private.
- **Q: Tell me about a failure you caused.** Own it plainly, describe impact, what you did to recover, what the system lacked, and the guardrail you added.
- **Q: Where does individual accountability fit?** In owning follow-through on action items, being honest in the review, and learning, not in punishment for honest mistakes.

---

## B3. Says "No" to Risky Launches Using Error Budgets

### 90-second answer
**What it means**
- You protect users and the on-call team by declining or reshaping a risky change, using agreed reliability data rather than personal preference. The goal is a better path to "yes," not obstruction.

**How it works**
- **Anchor in the policy:** "The budget policy we agreed says releases pause at exhaustion; we are at 110%."
- **Quantify the risk:** budget remaining in minutes, recent burn, blast radius of the launch, rollback time, dependency readiness.
- **Offer alternatives:** smaller or staged rollout, feature flag with kill switch, delay until a fix, extra load test or review, launch to internal users first. "No, and here is what gets us to yes."
- **Escalate decisions to the owner:** if the business accepts the risk, it should be explicit and documented by the person who owns the outcome, with an exception process.
- **Be consistent and fair:** the same rule for every team; do not use the budget as a weapon.
- **Story skeleton:** a launch blocked or reshaped (for example a staged rollout with a flag instead of a full launch), the incident avoided or contained, and the relationship maintained.
- **Anti-patterns:** blanket "no," vetoing without data, caving to pressure silently, hiding exceptions.

### Interview Q&A
- **Q: Budget is exhausted and a critical launch is tomorrow.** Follow the pre-agreed policy; assess launch risk (flag, canary, small blast radius, quick rollback); get explicit written sign-off from the business owner for an exception; monitor closely.
- **Q: An executive pushes back hard.** Stay factual: show the budget, risk, and alternatives; acknowledge the business goal; offer the fastest safe path; let the accountable owner make the call and record it.
- **Q: How do you say no to a senior engineer?** Use data and shared agreements, ask what outcome they need, and propose a safer variant rather than a flat refusal.

---

## B4. Calm Under Pressure; Clear Communication During Incidents

### 90-second answer
**What it means**
- In a crisis you stay steady, make clear decisions, and keep everyone informed with accurate, concise updates. Calm people make others think better.

**How it works**
- **Slow down to speed up:** pause, state the situation, follow the process (declare severity, roles, cadence; Actions A2).
- **Delegate:** the IC coordinates; others debug. Tell people exactly what you need and by when.
- **Update format (every 15–30 min for SEV1):** *status* (investigating, mitigating, monitoring), *impact* (who, how much), *actions underway*, *next update time*.
- **Be honest:** "We don't know the cause yet; we are rolling back the 14:05 deploy" beats guessing. Do not promise ETAs you cannot meet; give the next checkpoint instead.
- **Protect the team:** rotate after 1–2 hours, one voice to stakeholders, no blame in the incident channel, no multi-person talk-overs.
- **Close the loop:** announce resolution, impact summary, and when the postmortem will be shared.
- **Story skeleton:** a SEV1 where you coordinated several teams, kept leadership updated on a cadence, and restored service (for example in 35 minutes by rollback), followed by the improvements you drove.
- **Anti-patterns:** hero debugging alone, silence, speculation in public channels, panicking updates, blame.

### Interview Q&A
- **Q: Tell me about your worst outage.** Use STAR+R: impact, your role, decisions and trade-offs, communication, result, and what changed afterwards.
- **Q: An executive demands an ETA mid-incident.** Share what is known, what is being done, and when the next update comes; give a range only if you have evidence, and avoid false precision.
- **Q: You receive conflicting information from teams.** State the conflict, assign one person to verify against telemetry, prefer observable facts, and keep mitigating the safest path meanwhile.

---

## B5. Names Failure Modes Unprompted; Gives Numbers and Justifies Choices

### 90-second answer
**What it means**
- In design and review discussions, you proactively raise what can go wrong and back your choices with estimates and reasoning, rather than describing only the happy path.

**How it works**
- **Habit:** for every component or dependency, say "if this is down, slow, or wrong, then..." and name detection and mitigation.
- **Numbers:** estimate QPS, storage, latency, and availability (Actions A6), say the assumptions, and sanity-check them (peak vs average, headroom, failure capacity).
- **Justify trade-offs:** "I chose asynchronous replication for lower write latency; the cost is up to a few seconds of data loss on failover, acceptable if the RPO is 30 s."
- **Think aloud and structure:** clarify requirements first, state the plan, check in, and adapt when the interviewer adds a constraint.
- **Admit limits:** "I haven't operated this at that scale; here is how I would find out."
- **Story skeleton:** a design review where your failure-mode question (for example an unbounded retry or a shared dependency) prevented a production issue, with the change made.
- **Anti-patterns:** happy-path-only design, unexplained numbers, buzzwords without trade-offs, defending a flaw instead of adjusting.

### Interview Q&A
- **Q: Walk me through your design; what could break?** Walk the data flow and, at each hop, give the failure mode, detection, and mitigation; then name the top three risks and how you would test them.
- **Q: You said 10k QPS. Why?** Show the arithmetic (users × actions / 86,400, times a peak factor) and state that you would validate with real traffic data.
- **Q: What if your estimate is 10× off?** Identify which components break first, how autoscaling and load shedding respond, and which metrics would reveal it early.

---

## B6. Fixes Classes of Problems, Not Single Instances

### 90-second answer
**What it means**
- Instead of patching the one case that failed, you find the pattern behind it and remove the whole category with guardrails, defaults, platform changes, or automation.

**How it works**
- **Ask "what else could this happen to?"** and "what made this easy to do wrong?"
- **Categorise** incidents and alerts (config errors, capacity, dependency timeouts, certificate expiry, bad deploys); count frequency and impact to find the biggest classes.
- **Choose class-level fixes:**
  - Config errors → schema validation, canary config rollout, automatic rollback.
  - Certificate expiry → inventory, automated renewal, expiry alerts.
  - Bad deploys → progressive delivery with SLO-gated promotion.
  - Repeated manual fixes → self-service tool or self-healing automation.
  - Timeouts and retry storms → shared client library with sane defaults.
- **Verify:** track recurrence of the class, not just whether the single ticket closed.
- **Balance:** fix classes by `frequency × impact`; avoid over-engineering for rare cases or building a platform nobody uses.
- **Story skeleton:** several incidents with a common cause, the shared fix you built, and the drop in incidents or toil (for example repeat config incidents from 6 to 0 over two quarters).
- **Anti-patterns:** endless one-off hotfixes, "add an alert" as every action item, closing tickets without changing conditions.

### Interview Q&A
- **Q: How do you reduce repeat incidents and prove it?** Tag incidents by cause class, fix the class (guardrail or automation), and show recurrence, MTTR, and incident count trending down.
- **Q: Give an example of eliminating a whole class of failure.** Name the incidents, the common cause, the class-level fix, and the measured result.
- **Q: When is a one-off fix the right call?** When the class is rare, the fix is cheap, and a class-level solution would cost more than the expected losses; note it and revisit if it recurs.

---

## What Interviewers Watch For (Across All Six)

| Green flags | Red flags |
|---|---|
| Quantifies impact and decisions | Vague claims, no numbers |
| Uses "we" for success and "I" for own actions and mistakes | Hero narrative ("I fixed it alone at 3 AM") |
| Describes systemic fixes and learning | Blames people or teams |
| Calm, structured, honest about uncertainty | Defensive, rambling, overconfident |
| Says no with data and offers alternatives | Never pushed back, or blocks without reasons |
| Names risks and trade-offs unprompted | Only describes the happy path |

---

## One-Page Recap

| Behavior | Remember this |
|---|---|
| B1 Data-driven | Baseline, percentiles, uncertainty; test with a canary; use the budget as shared language |
| B2 Blameless | "Why did it make sense at the time?"; fix conditions; accountability = owning fixes; Just Culture |
| B3 Says no with budgets | Cite the agreed policy; quantify risk; offer alternatives; owner signs exceptions |
| B4 Calm and clear | Declare, roles, cadence; status / impact / actions / next update; honest about unknowns; rotate people |
| B5 Failure modes and numbers | "Down, slow, or wrong?" per component; show arithmetic and assumptions; justify trade-offs |
| B6 Classes of problems | Categorise incidents; guardrails, defaults, automation; measure recurrence of the class |
