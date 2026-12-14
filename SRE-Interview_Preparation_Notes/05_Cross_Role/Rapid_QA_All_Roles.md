# Rapid Q&A — Product-Company Style (SRE · DevOps · Platform · Production Engineering)

**What this is:** scenario questions the way product companies ask them ("it's 3 AM and…", "your team wants to launch…"), with answers that are short but technically deep.
**Each question has three lines:**
- **Say it:** what you'd say aloud in 20–30 seconds (first person, with a number or mechanism).
- **Depth:** the mechanism, formula, default, or limit that proves you know the internals.
- **So what / trap:** the user or business impact, the trade-off, or the follow-up an interviewer will push.

**Confidence:** unmarked facts were verified against official docs or primary sources in this project (2026-12-12). **(GK)** = standard industry knowledge I did not re-verify. Worked-example numbers are arithmetic you can redo.

## The six habits that make an answer sound "product company"
1. **Start from the user:** which journey, how many users, what they felt.
2. **Name the metric or SLO** you'd use to decide, not a feeling.
3. **Mitigate first, then fix the class of problem.** Say what you'd automate or guard so it can't recur.
4. **Give one number** (an estimate, budget, or threshold) and say how you'd validate it.
5. **State the trade-off** you chose and what you gave up.
6. **Own it:** "my service, my pager"; blameless about people, accountable for fixes. Written artifacts (RFC, design doc, postmortem) beat hallway agreement.

| Part | Questions |
|---|---|
| 1. SRE | Q1–Q25 |
| 2. DevOps | Q26–Q50 |
| 3. Platform Engineering | Q51–Q76 |
| 4. Production Engineering | Q77–Q108 |
| 5. Cross-role: culture, design, behavioral | Q109–Q120 |

---

# PART 1 — SRE

**Q1. Checkout is slow for some users, but every dashboard is green. What do you do?**
**Say it:** "Green dashboards with unhappy users means my SLI is wrong or too coarse. I'd start from the checkout journey: segment latency and errors by region, device, and payment method, look at p99 not the average, and trace a failing request. Then I'd fix the SLI so it measures what users feel."
**Depth:** averages hide the tail; percentiles come from histogram buckets and can't be averaged across instances (merge `sum by (le)`, then compute the quantile). Server-side metrics miss failures before the load balancer; measure at the edge or client.
**So what / trap:** an SLO on CPU or pod count wouldn't catch this. Write SLOs per critical user journey (CUJ), because every component can be healthy while the journey fails.

**Q2. Product asks for five nines. How do you respond?**
**Say it:** "I'd ask what user harm they want to prevent, then show what it costs: 99.999% is about 26 seconds of downtime per 30 days, and users can't perceive reliability past their own network's. I'd propose targets per journey, based on measured history and what our dependencies allow, and use the error budget to trade velocity against reliability."
**Depth:** downtime per 30 days: 99.9% → 43.2 min, 99.99% → 4.32 min, 99.999% → 26 s. Five hard dependencies at 99.9% each cap you near 99.5% (0.999⁵).
**So what / trap:** don't say "no"; say what the extra nine costs and what it buys. Each extra nine is roughly 10× harder **(GK)**.

**Q3. Your error budget is exhausted and a business-critical launch is tomorrow.**
**Say it:** "I follow the policy we agreed in advance rather than debating it live. I'd assess the launch's blast radius, propose a safer shape: feature flag, staged rollout, internal users first, a fast rollback, and take any exception to the business owner for a written sign-off."
**Depth:** the policy sets the trigger (budget exhausted or fast burn), the actions (release freeze, reliability sprint, extra review), and who may approve exceptions. It was signed off by product and engineering before it was needed.
**So what / trap:** the point is that the decision belongs to the person who owns the business outcome, made with numbers: "we've used 110% of this month's budget; here's the risk and the mitigation."

**Q4. What should wake someone at 3 AM, and what shouldn't?**
**Say it:** "Only urgent, user-impacting, actionable symptoms. I alert on error-budget burn rate, not raw thresholds: a fast burn pages, a slow burn becomes a ticket."
**Depth:** burn rate = error rate ÷ (1 − SLO); time to exhaustion = window ÷ burn rate. For a 30-day SLO: page at 14.4× over 1 h (and 5 min) or 6× over 6 h (and 30 min); ticket at 1× over 3 days (and 6 h). The long window proves it's real; the short window makes the alert clear quickly after recovery.
**So what / trap:** cause alerts ("CPU 85%") belong on dashboards. Exception: certain future impact, such as a disk filling within hours or a certificate expiring.

**Q5. p99 doubled after a deploy; CPU is flat. Walk me through it.**
**Say it:** "I'd check what changed, compare versions in traces to find the slow hop, then look for CPU throttling, GC pauses, lock contention, connection-pool waits, new retries, and cold caches. If it's a regression I'd roll back first and root-cause after."
**Depth:** CPU limits throttle through the cgroup quota (`cpu.max`); a multithreaded service burns its quota early in the period and then waits, so p99 rises while average CPU looks low. Check `cpu.stat` `nr_throttled` vs `nr_periods`.
**So what / trap:** "CPU is flat" is exactly the trap; saturation (queueing) matters more than utilization.

**Q6. Leadership wants a 40% cut in the observability bill. What's your plan?**
**Say it:** "I'd attribute cost by signal, team and service first, then cut low-value data and leave the signals that drive SLO alerts and incident debugging alone. Then add quotas so the cost doesn't creep back."
**Depth:** metrics cost scales with active series (cardinality), logs with ingest and indexing, traces with span volume. Levers: drop unbounded labels, tail-sample traces (keep errors and slow ones), lower log levels, retention tiers, filter at the OpenTelemetry Collector before the paid backend, delete unused dashboards and alerts.
**So what / trap:** cost is the top tool-selection criterion in Grafana's surveys, but cutting the wrong data makes the next incident slower, which costs more.

**Q7. You're the incident commander on a Sev-1. First ten minutes?**
**Say it:** "Declare severity, announce I'm IC, assign an ops lead, a comms lead and a scribe, and establish impact from the SLO dashboards. Ask 'what changed?', then mitigate with the lowest-risk reversible action, usually a rollback. First update goes out within minutes, then on a fixed cadence."
**Depth:** Google's model (ICS-based): the IC holds the overall state and delegates everything else; the operations team is the only group modifying the system. Roles: command, operations, communication, planning.
**So what / trap:** the IC doesn't debug. If you dive into code, nobody owns the incident.

**Q8. After an outage, leadership wants someone to blame.**
**Say it:** "Blame teaches people to hide mistakes, so I'd keep accountability but aim it at fixes: named owners and dates for action items, and a review of the decisions and the process that allowed it."
**Depth:** the blameless premise: everyone involved had good intentions and did the right thing with the information they had. Output: contributing factors (rarely a single root cause), what went well and badly, where we got lucky, and owned actions that remove a class of failure.
**So what / trap:** "human error" is never a root cause; ask why the system let one engineer's action reach production.

**Q9. How do you prove you reduced repeat incidents?**
**Say it:** "Tag every incident by cause class, fix the class with a guardrail or automation, then show recurrence trending down along with MTTR and the share of incidents detected by monitoring rather than customers."
**Depth:** MTTR alone is weak: durations are heavy-tailed, definitions vary, and small samples make means unstable. Use percentiles and count.
**So what / trap:** "add an alert" is the most common weak action item; prefer removing the failure mode.

**Q10. Your on-call is burning people out. What do you change?**
**Say it:** "Measure first: pages per shift, off-hours pages, actionable rate. Then delete or fix the noisiest alerts, convert cause alerts to symptoms, add runbooks and auto-remediation, and set a load budget."
**Depth:** Google's guideline is roughly two incidents per 12-hour shift at most, so there's time to fix and learn. Primary and secondary, sustainable rotation size, handover notes, shadowing.
**So what / trap:** on-call health is a reliability metric; a tired team makes slower, riskier decisions.

**Q11. A retry storm took down a dependency. How do you stop it happening again?**
**Say it:** "Retry at one layer only, with randomized exponential backoff and a retry budget, only for idempotent errors, and let clients throttle themselves when the backend is rejecting."
**Depth:** with r retries across d layers the worst case is `(1+r)ᵈ` attempts; r=2, d=3 → 27× load on the bottom dependency. Google's examples: a server-wide budget such as 60 retries per minute per process; adaptive throttling rejects locally when `requests > K × accepts` with K=2. Full jitter: `sleep = random(0, min(cap, base·2^attempt))`.
**So what / trap:** without jitter, retries arrive in synchronized waves.

**Q12. The system stays broken after the trigger is gone. What is it and how do you recover?**
**Say it:** "That's a metastable failure: a feedback loop such as retries, cold caches or a queue backlog sustains the overload. I'd cut the load that feeds the loop: shed or block traffic, disable retries, drain queues, then ramp traffic back gradually as caches warm."
**Depth:** the system was in a vulnerable state (high utilization, dependence on a warm cache); removing the trigger isn't enough. Recovery needs load below recovery capacity.
**So what / trap:** Meta's 2021 recovery was staged for this reason: "flipping our services back on all at once could potentially cause a new round of crashes due to a surge in traffic."

**Q13. A dependency is slow, not down. What happens to you?**
**Say it:** "Threads and connections pile up, my latency rises, callers time out and retry, and the slowness spreads upstream. I'd have timeouts on every call, deadline propagation, circuit breakers, bulkheads, load shedding, and a fallback such as cached data."
**Depth:** deadline propagation: if A sets a 30 s deadline and spends 7 s before calling B, B gets 23 s. Load shedding keeps latency low for requests you accept; the goal is goodput (work completed within a useful latency).
**So what / trap:** slow is worse than down, because down fails fast.

**Q14. Plan capacity for a 10× traffic event.**
**Say it:** "Forecast per region, load-test to the first bottleneck, pre-provision buffers instead of trusting autoscaling, check downstream limits, decide what to shed, add early-warning alerts, and rehearse."
**Depth:** Meta's 2026 World Cup writeup: pre-provisioned buffers were "our single most effective lever"; every region peaked in the same instant, so there was no idle capacity to borrow; they shed non-critical background load and load-tested 100+ services. N+1 headroom: normal utilization ≤ `u×(n−1)/n` (4 nodes, 70% target → 52.5%).
**So what / trap:** autoscaling has scale-up lag (boot, image pull, warm-up); known peaks need buffers.

**Q15. Autoscaling is too slow and spikes cause outages.**
**Say it:** "Scale on a leading indicator like queue depth or request rate, pre-scale for known events, keep warm capacity, use faster-starting images, and add queueing and shedding for the gap."
**Depth:** HPA: `desired = ceil(current × currentMetric ÷ targetMetric)`; metric lag and cooldowns delay it. Scaling a stressed dependency (more DB connections) can make things worse.
**So what / trap:** reactive scaling can't beat a spike that arrives faster than a node boots.

**Q16. Design to survive a full region failure. What do you not protect?**
**Say it:** "Multi-region stateless tier, replicated data with an explicit RPO, health-checked global traffic steering, enough warm capacity in the survivors, and rehearsed failover. I'd state exclusions, for example two regions failing together or a global control-plane outage, as a cost-versus-risk decision."
**Depth:** capacity: with n regions and post-failure target u, normal utilization ≤ u(n−1)/n (3 regions, 80% → about 53%). Data is the hard part: async replication risks losing recent writes; fence the old primary to avoid split brain; plan failback.
**So what / trap:** hidden shared fate (global IAM, DNS, config, CI/CD) defeats multi-region.

**Q17. How do you know your DR actually works?**
**Say it:** "I test it: scheduled restore tests and failover drills that measure real RTO and RPO, with findings tracked to closure. I'd name the last drill and what it uncovered."
**Depth:** test ladder: tabletop → backup restore → component failover → full regional drill → recurring automated drills. GitLab's 2017 incident: backups "failed completely" because nobody owned testing them.
**So what / trap:** an untested plan is a hypothesis.

**Q18. Fail-open or fail-closed?**
**Say it:** "I decide by comparing the cost of unavailability with the cost of unsafe access. A feature-flag service or rate limiter fails open, with a coarse local fallback. Authorization and fraud checks fail closed."
**Depth:** AWS load balancers fail open when all targets fail health checks, because routing to unhealthy targets beats routing to none.
**So what / trap:** state your answer per component; "it depends" without a criterion sounds junior.

**Q19. Design a feature flag service with 99.999% read availability.**
**Say it:** "Separate control plane from data plane. SDKs evaluate flags locally from an in-memory ruleset, fetched as versioned snapshots from a multi-region CDN or relay, cached to disk, falling back to last-known-good and then compiled-in defaults. The control plane can be down without affecting reads."
**Depth:** 99.999% ≈ 26 s of downtime per 30 days, only reachable if reads never depend on a database at request time. 10k instances polling every 30 s ≈ 330 requests/s.
**So what / trap:** the flag system is itself a change vector: a bad flag can break everything faster than a deploy. Validate, stage, approve, and keep an instant rollback and kill switch.

**Q20. Who monitors the monitor?**
**Say it:** "A dead-man's switch: an always-firing alert sent to an external service that pages when it stops; meta-monitoring in a different failure domain; and an out-of-band paging path such as a second provider and phone/SMS."
**Depth:** isolate the alert path from the query path so heavy dashboards can't slow rule evaluation; per-tenant ingest quotas and cardinality caps protect the platform.
**So what / trap:** a monitor that shares fate with production fails silently exactly when you need it.

**Q21. You're launching an LLM-powered feature. What are your SLOs?**
**Say it:** "Availability and latency, but segmented: time to first token, tokens per second, end-to-end latency by input/output size, error and rate-limit rate, plus a quality SLI from evals or user feedback and cost per request."
**Depth:** GPU memory (KV cache) limits concurrency; batching trades throughput for latency; model cold starts take minutes, so autoscaling is slow; provider quotas are a shared-fate dependency.
**So what / trap:** failures can be silently wrong, not errors. Roll out models and prompts like deploys: shadow, canary, eval gate, rollback.

**Q22. Would you let an AI agent run remediation in production?**
**Say it:** "Read-only first: summarize, correlate, surface evidence. Writes need human approval, least-privilege short-lived credentials, audit logs, allowlisted actions, rate limits and a kill switch. I'd evaluate on past incidents before expanding autonomy."
**Depth:** risks: hallucinated commands, prompt injection through log or ticket text, sensitive data sent to external models, runaway loops. Survey interest in AI-assisted RCA is high (about 91%), but only about half call autonomous action very valuable or critical.
**So what / trap:** measure MTTA/MTTR and incidents caused by automation (target zero).

**Q23. What do you automate first to cut toil?**
**Say it:** "I measure toil, rank the top sources by hours per week, and pick by hours saved per effort, then risk and on-call pain. I'd remove the work by design before automating it, and keep toil under about half the team's time."
**Depth:** payback weeks = build hours ÷ hours saved per week: 40 h to remove 6 h/week → about 7 weeks.
**So what / trap:** automation can cause bigger outages than the manual work; add dry-run, canarying, rate limits and approval for destructive steps.

**Q24. An executive pushes you to approve a risky launch anyway.**
**Say it:** "I stay factual: here's the budget used, the risk, and the fastest safe path. I acknowledge the business goal, offer a staged version, and the accountable owner makes the call, recorded in writing."
**Depth:** consistency matters: the same rule for every team, or the budget becomes a weapon.
**So what / trap:** "no" with a path to "yes" builds trust; a flat veto doesn't.

**Q25. Your service calls five hard dependencies at 99.9%. What SLO can you promise?**
**Say it:** "About 99.5% at best. To promise more I'd make some dependencies soft with fallbacks, caching or async paths, or push them to improve."
**Depth:** serial availability multiplies: 0.999⁵ ≈ 0.995. Parallel redundancy `1−(1−a)ⁿ` only holds for independent failures. `A = MTBF/(MTBF+MTTR)`; cutting MTTR from 60 to 10 minutes lifts 99.86% to 99.98%.
**So what / trap:** most downtime comes from changes and slow recovery, so MTTR is often the cheapest lever.

---

# PART 2 — DEVOPS

**Q26. Your CI pipeline takes 45 minutes. Developers are bypassing it.**
**Say it:** "I'd measure queue, setup, build and test time to find the critical path, then cache dependencies, shard and parallelize tests, run only affected tests on PRs, move slow suites post-merge, and fail fast with lint and unit tests first. Target: PR feedback in about 10 minutes."
**Depth:** GitHub cache: key ≤ 512 chars, entries unused 7 days evicted, default 10 GB per repo, caches immutable (change the key to change content). Matrix max 256 jobs; job `timeout-minutes` defaults to 360.
**So what / trap:** a slow pipeline is a product problem: developers route around it. Quarantine flaky tests with an owner and deadline rather than blanket retries.

**Q27. Design CI/CD for 300 services.**
**Say it:** "Versioned reusable pipeline templates (the golden path), ephemeral autoscaled runners with a shared build cache, an immutable registry, GitOps CD, SLO-gated canary promotion, and a documented break-glass path. The pipeline platform is itself a critical service with its own SLOs."
**Depth:** about 1,500 builds/day × 8 min ≈ 200 runner-hours/day average, with peaks several times higher; reusable workflows nest at most 10 levels and pass secrets only to the directly called workflow.
**So what / trap:** roll template changes out like code: version, canary on a few repos, then widen; a bad shared template breaks everyone.

**Q28. A bad deploy reached every region at once. How do you prevent that class of outage?**
**Say it:** "Progressive delivery: one-box, then waves of increasing size, with bake time and automatic SLO-based rollback, per service and per region."
**Depth:** AWS's pipeline: one-box stage, waves "of increasing size", bake time before promotion because "a negative impact… is not readily apparent. It's slow burning", config deployed through its own pipeline, and rollback prepared before every deployment ("avoid walking through one-way doors").
**So what / trap:** a canary on too few servers misses errors; Meta's config system added a thousands-of-servers canary phase after exactly that miss.

**Q29. How do you roll back when the release includes a database change?**
**Say it:** "Expand-contract: add compatible schema, deploy code that handles both, backfill, switch, and remove the old structure in a later release. App rollback stays safe because the schema works for both versions."
**Depth:** destructive changes (drop, rename) never ship with the code that needs them; run migrations as a controlled step, not on app start.
**So what / trap:** some changes can't be rolled back; make them separate delayed steps with backups.

**Q30. Replace stored cloud keys in CI with OIDC. How, and what breaks?**
**Say it:** "The workflow requests a short-lived JWT (`permissions: id-token: write`, which grants no write access to resources) and AWS STS exchanges it for temporary credentials if the role's trust policy matches. I scope the trust policy to the exact repo and environment."
**Depth:** the policy checks `token.actions.githubusercontent.com:aud` (`sts.amazonaws.com`) and `:sub`, such as `repo:org/repo:environment:prod`. For repos created after July 15, 2026 the `sub` can include immutable owner/repo IDs, so older copied policies may stop matching.
**So what / trap:** `AccessDenied` is usually a `sub` mismatch (branch vs environment vs pull request).

**Q31. How do you harden GitHub Actions against supply-chain attacks?**
**Say it:** "Read-only default `GITHUB_TOKEN` with per-job escalation, third-party actions pinned to a full commit SHA, OIDC instead of secrets, no `pull_request_target` with untrusted checkout, and untrusted inputs passed through `env:`."
**Depth:** tags can be moved if the action repo is compromised; a SHA is immutable (verify it belongs to the action's repo, not a fork). `pull_request_target` runs privileged with secrets and the base-branch cache.
**So what / trap:** `run: echo "${{ github.event.pull_request.title }}"` is script injection.

**Q32. Two engineers ran `terraform apply` at once and state looks corrupted.**
**Say it:** "Stop all applies, restore the last good state version from bucket versioning, run `plan` to see the delta from reality, reconcile with `import` or `state mv`, and make applies pipeline-only. Prevention is a remote backend with locking."
**Depth:** S3 backend: `use_lockfile = true` (introduced in 1.10, GA in 1.11); DynamoDB locking is deprecated. State holds secrets in plaintext, so encrypt and restrict access.
**So what / trap:** `force-unlock` only for your own stuck lock; unlocking someone else's allows multiple writers.

**Q33. Why save a plan and apply that file? What are the exit codes?**
**Say it:** "`apply` of a saved plan runs exactly what was reviewed, without re-planning or prompting. In CI, `-detailed-exitcode` returns 0 for no changes, 1 for error and 2 for changes present, so 2 isn't a failure."
**Depth:** `plan -refresh-only` updates state to match out-of-band changes: use it on a schedule to detect drift. `validate` doesn't check the backend or provider APIs.
**So what / trap:** a green `validate` isn't a green plan.

**Q34. Rename a resource, adopt an existing one, and stop managing another, all without destroying anything.**
**Say it:** "`moved` block for rename, `import` block (Terraform 1.5+) with `-generate-config-out` to draft config, and a `removed` block (1.7+) with `destroy = false`. All three are reviewable in code, unlike CLI state surgery."
**Depth:** `state rm` forgets an object but a later plan wants to recreate it. `prevent_destroy` blocks destroying plans but not deleting the config block.
**So what / trap:** coordinate `state mv` with teammates: anyone planning in between may plan to destroy and recreate.

**Q35. How do you structure Terraform for 100+ teams?**
**Say it:** "Versioned shared modules, one state per team-environment-component to limit blast radius, account-per-environment, policy checks in CI, and apply only through a pipeline identity."
**Depth:** pin with `~>`: `~> 1.1` allows 1.2 and 1.10 but not 2.0; root modules set lower and upper bounds, reusable modules constrain only the minimum. Commit `.terraform.lock.hcl` (providers only).
**So what / trap:** a breaking module change needs a new major version, a migration guide and automated upgrade PRs.

**Q36. Rotate a database password with no downtime, and handle a leaked secret.**
**Say it:** "Prefer dynamic credentials with leases; otherwise support two valid credentials during overlap: create the new, roll out, then revoke the old. For a leak: revoke, rotate, check audit logs for use, find the source, add scanning."
**Depth:** workloads authenticate with platform identity (service account token or cloud identity), solving "secret zero." Kubernetes Secrets are only base64, so enable encryption at rest and tight RBAC.
**So what / trap:** a secrets platform outage shouldn't take apps down: cache with TTLs longer than expected outages.

**Q37. A critical CVE lands in a base image used by 800 services.**
**Say it:** "Find affected images from SBOM or registry scan, patch the base, rebuild and roll out in priority order (internet-facing first), verify, and add automatic rebuilds on base updates."
**Depth:** sign images (Cosign) and verify at admission; SBOM answers "which services contain library X?" fast.
**So what / trap:** no fix available? Assess exploitability, mitigate with network policy, record a time-limited exception.

**Q38. A pod is Pending. Another is CrashLoopBackOff. Another is OOMKilled.**
**Say it:** "Pending: `describe pod` events for insufficient resources, taints or selectors, unbound PVC, quota. CrashLoop: `logs --previous` and exit code. OOMKilled: raise the memory limit or fix the leak."
**Depth:** memory limit exceeded → OOMKilled; CPU limit → throttling (latency). Probes: readiness gates traffic, liveness restarts (a bad one causes restart loops), startup protects slow starters.
**So what / trap:** `ImagePullBackOff` is registry or credentials; a registry outage also blocks scale-out and recovery.

**Q39. HPA isn't scaling. What do you check?**
**Say it:** "Metrics server or adapter, missing CPU requests, the target definition, min/max replicas, and whether new pods are unschedulable because nodes are full."
**Depth:** `desired = ceil(current × currentMetric ÷ targetMetric)`. KEDA scales on external events including scale-to-zero; Karpenter provisions nodes directly.
**So what / trap:** pod scaling without node capacity just creates Pending pods.

**Q40. Argo CD with auto-sync and prune: what's the risk?**
**Say it:** "A wrong commit can delete or overwrite resources fast, so I use reviews, sync windows and staged rollouts. By default automated sync doesn't prune or self-heal; both are opt-in."
**Depth:** GitOps pulls from Git and reconciles, so CI needs no cluster credentials; rollback is `git revert`.
**So what / trap:** never store plain secrets in Git; use Sealed Secrets, SOPS or External Secrets.

**Q41. Canary or blue/green?**
**Say it:** "Canary for gradual exposure with SLO-gated promotion; blue/green for a clean switch with instant rollback when I can afford double capacity. I decide rollback criteria before deploying."
**Depth:** good canary metrics are user-facing SLIs (error ratio, p99) versus baseline, with enough traffic for significance.
**So what / trap:** blue/green exposes everyone at cutover.

**Q42. Deployment frequency is up but change failure rate is rising.**
**Say it:** "Look at batch size, test quality and rollout safety; add canary gates, improve tests, and break failures down by class. DORA's four keys read together: throughput (frequency, lead time) and stability (change failure rate, recovery time)."
**Depth:** measure from systems (deploy events, incident links), report medians and p90.
**So what / trap:** use trends within a team to find constraints, never to rank people (Goodhart's law).

**Q43. Your registry goes down during a scale-out. What happens?**
**Say it:** "New nodes can't pull images, so scaling and recovery stall. I'd have regional replicas, pull-through caches, and pre-pulled critical images on nodes."
**Depth:** deploy by digest, not `latest`; promote the same digest across environments.
**So what / trap:** the registry is a deployment dependency; give it an availability target.

**Q44. How do you automate audit evidence?**
**Say it:** "Enforce controls in the pipeline so evidence is a by-product: required PR reviews, linked tickets, CI logs, signed artifacts, scheduled exports of access lists and scan results."
**Depth:** SOC 2 Type I tests design at a point in time; Type II tests operating effectiveness over a period.
**So what / trap:** screenshots don't scale; continuous automated evidence does.

**Q45. Is it safe to let an AI agent open PRs in your pipeline?**
**Say it:** "Yes with guardrails: scoped bot identity, no direct merge or production access, required reviews and checks, sandboxed runs, audit logs, and no secrets in prompts."
**Depth:** risks: insecure generated code, hallucinated package names (supply chain), prompt injection through PR text. DORA 2025: AI adoption correlates with higher throughput but also lower delivery stability.
**So what / trap:** strengthen tests and dependency verification first; AI amplifies what's already there.

**Q46. Harden a container image.**
**Say it:** "Multi-stage build to a minimal base, non-root user, pinned versions and base digests, no secrets in layers, scan in CI and on the registry, SBOM, signature, and admission policy for approved registries."
**Depth:** rescan stored images as new CVEs appear; fail on high/critical with a fix available.
**So what / trap:** a scanner nobody trusts gets bypassed; tune false positives.

**Q47. When is serverless the wrong choice?**
**Say it:** "Steady high-volume or latency-critical workloads, long-running jobs, or heavy compute, where per-invocation cost and cold starts hurt. It fits spiky, event-driven glue."
**Depth:** make handlers idempotent; retries plus dead-letter queues; alarm on errors and throttles.
**So what / trap:** lock-in and debugging difficulty are real costs.

**Q48. How do you keep Terraform from becoming a bottleneck for developers?**
**Say it:** "Self-service modules behind a PR workflow with automatic plan, policy checks and cost estimates, and apply by pipeline after approval, so teams don't wait for a platform engineer."
**Depth:** saved plan, locking, per-component state, scheduled drift detection.
**So what / trap:** a ticket queue for infrastructure is a product failure.

**Q49. Console change in production caused an incident. Fix?**
**Say it:** "Allow a break-glass path with logging, reconcile the change back into code promptly, restrict console write access, and detect drift on a schedule."
**Depth:** `plan -refresh-only` on a schedule; non-empty plan on unchanged code = drift.
**So what / trap:** treat config as a leading cause of outages and give it the same review and canary as code.

**Q50. A team resists a new process. What do you do?**
**Say it:** "Find the underlying pain, pilot with a willing team, show before/after numbers, and replace manual gates with automated guardrails."
**Depth:** measure lead time and failure rate before and after.
**So what / trap:** "throw it over the wall" ticket-only interaction is the anti-pattern; developers are your customers.

---

# PART 3 — PLATFORM ENGINEERING

**Q51. What is a platform team, and how is it different from DevOps or SRE?**
**Say it:** "A platform team builds an internal product, the paved road, so product teams ship without becoming infrastructure experts. DevOps is a culture; SRE owns reliability with SLOs; the platform team's customer is the developer and its success metric is adoption and developer outcomes."
**Depth:** CNCF: "an integrated collection of capabilities defined and presented according to the needs of the platform's users." Fowler: "a foundation of self-service APIs, tools, services, knowledge and support which are arranged as a compelling internal product." Team Topologies: stream-aligned, enabling, complicated-subsystem, platform; interaction modes collaboration, X-as-a-Service, facilitation.
**So what / trap:** DORA 2025: about 90% of organizations use a platform and 76% have dedicated platform teams, so the question is quality, not whether.

**Q52. Developers aren't adopting your platform. What now?**
**Say it:** "I treat low adoption as product feedback: interview non-adopters, find the top two blockers, fix them, re-measure. I don't reach for a mandate first."
**Depth:** CNCF: platform teams that "release features and experiences without feedback or … rely on top-down mandates … are almost certain to find resistance and resentment"; include product managers from the start. Funnel: aware → tried → active → retained.
**So what / trap:** where a security need is real, enforce it through guardrails with migration help.

**Q53. How do you decide what the platform does not build?**
**Say it:** "Data on friction (ticket volume, onboarding time, incident causes), reach × impact ÷ effort, and a pilot before building broadly. I publish a 'not doing' list with reasons."
**Depth:** Thinnest Viable Platform: "could be just a wiki page… you don't make it any thicker than necessary."
**So what / trap:** a big platform nobody asked for is the classic failure.

**Q54. How do you prove the platform is worth its cost?**
**Say it:** "Before/after on time-to-first-deploy, lead time, change failure rate, onboarding time, cost per service, and satisfaction, tied to business outcomes like faster launches."
**Depth:** CNCF measurement categories: user satisfaction (active users, retention, NPS, SPACE), organizational efficiency (request-to-fulfilment latency, time to deploy a new service, time to first change), product delivery (the four DORA metrics). NPS = % promoters (9–10) − % detractors (0–6) **(GK)**.
**So what / trap:** don't use these to rank teams.

**Q55. A team wants to leave the golden path.**
**Say it:** "Allowed, Netflix-style: they get freedom and take on the maintenance, and must still meet baseline security via guardrails. Repeated opt-outs tell me the path lacks something."
**Depth:** Netflix: tools must be "compelling, add tremendous value, and reduce the overall cognitive load"; teams "take on additional responsibility for maintaining these solutions." Spotify's golden path: "opinionated and supported," born to fight "rumour-driven development."
**So what / trap:** keep generated services upgradable (versioned templates, automated PRs), or the path rots.

**Q56. DORA says platforms can reduce stability. How do you avoid that?**
**Say it:** "Developer independence and user-centered design: self-service with guardrails, not a new bottleneck, and platform changes rolled out with the same care as production code."
**Depth:** DORA 2024: internal platforms improved productivity and performance "However, it can also lead to decreased change stability and throughput." DORA 2025: with high platform quality, AI's effect is strongly positive; with low quality, negligible.
**So what / trap:** give outcome feedback in every workflow; it's the capability most correlated with positive developer experience.

**Q57. Design a multi-tenant Kubernetes platform for 30 teams.**
**Say it:** "A fleet of managed clusters per environment and region, namespace per team per environment, tenant bundle generated by PR: Pod Security labels, ResourceQuota, default-deny NetworkPolicy, RBAC from IdP groups, cost labels. Argo CD applies it; Karpenter provides nodes; Gateway API handles ingress."
**Depth:** namespaces don't isolate CRDs, StorageClasses or webhooks; a virtual control plane or dedicated cluster does, at higher cost. ~150 services × 6 pods × 3 envs ≈ 2,700 pods ≈ 90 nodes plus headroom.
**So what / trap:** trusted internal teams: namespaces plus guardrails; untrusted tenants: stronger isolation.

**Q58. One team starves everyone else on the cluster.**
**Say it:** "Quotas and LimitRange defaults, priority classes, dedicated node pools for heavy tenants, and per-tenant usage dashboards."
**Depth:** ResourceQuota requires containers to declare requests and limits; pods without them are rejected unless LimitRange sets defaults. API Priority and Fairness protects the API server.
**So what / trap:** NetworkPolicy does nothing without a supporting CNI.

**Q59. Upgrade 200 clusters without downtime.**
**Say it:** "A standing upgrade train: pre-checks for deprecated APIs and add-on compatibility, canary clusters, waves by criticality, node waves with surge and PDBs, SLO-gated promotion, automatic pause on error-budget burn."
**Depth:** upstream supports roughly 14 months of patches per minor (last three minors maintained); EKS: 14 months standard, then 12 months of paid extended support, then auto-upgrade; in-place upgrades can be rolled back within 7 days.
**So what / trap:** skipping upgrades just converts a project into an emergency.

**Q60. What happens to workloads if the control plane is down?**
**Say it:** "Running pods keep serving. What breaks is change: no scheduling, scaling, deploys or healing. So I keep headroom and keep request serving off the API server."
**Depth:** admission webhooks that fail closed can block all pod creation; use HA, timeouts, exclusions.
**So what / trap:** design the data plane to run on the last known good state (static stability).

**Q61. Roll out a strict policy without breaking teams.**
**Say it:** "Audit or warn first, publish violations with fix guidance, set an enforcement date, allow time-limited exceptions, and make the compliant path the template default."
**Depth:** ValidatingAdmissionPolicy is stable since 1.30 (CEL; Deny/Warn/Audit); Kyverno ValidatingPolicy is CEL-based and a superset of it; Gatekeeper uses Rego via ConstraintTemplate + Constraint. Pick one primary engine.
**So what / trap:** a guardrail gives fast feedback; a gate waits for a person.

**Q62. Give developers self-service databases safely.**
**Say it:** "One opinionated API (`Database` with tier and env) backed by a control plane that applies encryption, backups, network isolation, tags and monitoring; policy and quotas on top; connection secret via the secrets manager; async, idempotent requests with visible status."
**Depth:** Crossplane v2: XRD defines the API (name `<plural>.<group>`, `scope` defaults to Namespaced), a Composition is a function pipeline, XRs are namespaced, claims aren't used for new XRs.
**So what / trap:** partial provisioning leaves orphans: reconcile loops, owner/TTL tags, cleanup scans.

**Q63. Crossplane or Terraform?**
**Say it:** "Crossplane for a continuously reconciled, Kubernetes-native API with drift correction and GitOps; Terraform where teams have strong pipelines and modules. Many orgs mix them."
**Depth:** Crossplane (CNCF graduated) adds a control plane to operate, provider-quality variance, and composition upgrades to manage; version compositions and roll out progressively.
**So what / trap:** choose by team skills and operating model, not fashion.

**Q64. Should we build a Backstage portal?**
**Say it:** "Only with engineering investment: it's a framework, not a product. Start with catalog and one template. The hard part is data quality, so I'd auto-register from templates, require owners, and use scorecards."
**Depth:** descriptor `catalog-info.yaml` (`backstage.io/v1alpha1`); templates `scaffolder.backstage.io/v1beta3`; TechDocs is docs-like-code; CNCF incubating. Spotify reported a 55% drop in onboarding time (vendor-reported).
**So what / trap:** the portal is the front door; it must never be on the production critical path.

**Q65. Do we need a service mesh?**
**Say it:** "Only if we need uniform mTLS, traffic shifting or consistent telemetry that's hard to get otherwise. I'd pilot on a few services and measure latency, resource cost and operational burden."
**Depth:** Gateway API separates roles (infrastructure provider, cluster operator, application developer); GatewayClass and Gateway are GA; routes attach via `parentRefs`. Mesh trade-offs (sidecar overhead, control-plane blast radius) **(GK)**.
**So what / trap:** adopting a mesh because it's popular is the anti-pattern.

**Q66. Two ML teams fight over GPUs.**
**Say it:** "Per-team ClusterQueues in a shared cohort with nominal quotas, borrowing of idle quota, preemption when the owner returns, priority tiers (production inference above experiments), and dashboards for quota and wait time."
**Depth:** Kueue: ResourceFlavor (node labels, e.g., GPU models), ClusterQueue (`nominalQuota`, `borrowingLimit`, `lendingLimit`), LocalQueue per namespace, Workload per job; it doesn't replace the scheduler or autoscaler.
**So what / trap:** idle reserved GPUs are the biggest waste; track utilization and cost per job.

**Q67. Serve models on GPUs; how do you handle cold starts?**
**Say it:** "KServe standard (raw Deployment) mode for GPU control, warm replicas, pre-pulled images and weights, scaling on queue depth."
**Depth:** serverless (Knative) mode gives scale-to-zero and revision canaries and fits bursty predictive models; standard mode is for GPU and LLM workloads.
**So what / trap:** multi-GB model loads take minutes; autoscaling alone can't absorb spikes.

**Q68. Cut Kubernetes cost 30% without hurting reliability.**
**Say it:** "Measure by team and service first, right-size requests from utilization data, enable consolidation and spot for fault-tolerant work, TTL on dev and preview environments, remove idle resources, commit to the steady baseline, and verify against SLOs after each change."
**Depth:** FinOps phases: Inform (visibility, allocation), Optimize (rates, usage), Operate. Unit economics = spend vs value (per transaction, customer, token). OpenCost (CNCF incubating) allocates cost to container level.
**So what / trap:** missing labels make allocation fiction; start with showback before chargeback.

**Q69. How do services prove identity to each other?**
**Say it:** "Short-lived, auto-rotated workload identity instead of shared secrets: SPIFFE IDs and SVIDs via SPIRE, then mTLS and identity-based authorization."
**Depth:** `spiffe://<trust domain>/<workload>`; SVID is an X.509 cert or JWT (prefer X.509; JWTs are replayable). SPIRE: server plus per-node agent; node attestation then workload attestation against registered selectors.
**So what / trap:** identity isn't authorization; you still need policy.

**Q70. Replace kube-proxy with Cilium on a live cluster?**
**Say it:** "Not in place: removing kube-proxy on a running cluster breaks existing service connections. I'd build new clusters without it or migrate node pools in waves with rollback."
**Depth:** Cilium is eBPF-based (CNCF graduated); `kubeProxyReplacement=true`; Hubble shows service dependencies, DNS/HTTP failures and policy drops.
**So what / trap:** test L7 policies in audit before enforcing.

**Q71. Deprecate a legacy system 50 teams still use.**
**Say it:** "Announce a firm timeline early, make migration nearly free with automation and pairing, track a per-team dashboard, escalate with data, then actually turn it off."
**Depth:** warn in tooling, then read-only, then shutdown; wave plan: pilot, simple stateless, stateful, critical with dual-run and rollback drills.
**So what / trap:** no sunset date means two systems run forever.

**Q72. How do you measure developer experience without gaming it?**
**Say it:** "Combine system metrics (CI time, lead time, DORA keys) with surveys; use trends to find bottlenecks, never to rank individuals."
**Depth:** DevEx dimensions: feedback loops, cognitive load, flow state. SPACE: Satisfaction and well-being, Performance, Activity, Communication and collaboration, Efficiency and flow. DX Core 4: speed, effectiveness, quality, impact (vendor claims).
**So what / trap:** activity counts (commits, lines) are the weakest signal.

**Q73. Your portal is down during an incident.**
**Say it:** "Nothing critical depends on it: deploys, runbooks and dashboards are reachable directly, and the on-call tool is separate."
**Depth:** every portal action must also work via Git or CLI.
**So what / trap:** a front door that blocks the house is a design bug.

**Q74. How do you version a breaking change to a platform API used by 100 teams?**
**Say it:** "Additive changes only within a version; new major with a migration guide, deprecation warnings, usage tracking per consumer, automated upgrade PRs, a stated support period, then shutdown on a published date."
**Depth:** make provisioning idempotent (idempotency keys or declarative upserts) and long operations asynchronous with status.
**So what / trap:** a breaking change breaks many teams at once.

**Q75. What does "platform as a product" look like week to week?**
**Say it:** "Interviews and shadowing, a published roadmap, release notes, a support channel with response targets, NPS surveys, adoption funnel dashboards, and deprecating what nobody uses."
**Depth:** DORA's guidance: assign a product manager, map critical user journeys, start with a minimum viable platform, shift cognitive load down, give clear outcome feedback.
**So what / trap:** counting features shipped instead of adoption.

**Q76. Product-company culture: how does a platform team show "you build it, you run it"?**
**Say it:** "Product teams own their services' operations; the platform provides tools and its own SLOs (provisioning success, CI queue time), runs its own on-call, and runs blameless reviews of platform incidents."
**Depth:** Vogels (2006): "Giving developers operational responsibilities has greatly enhanced the quality of the services… You build it, you run it"; tools are provided, then "get the hell out of the way of the developers."
**So what / trap:** a platform with no SLOs is a risk, not an asset.

---

# PART 4 — PRODUCTION ENGINEERING

**Q77. Load average is 50 on 8 cores but CPU is 80% idle.**
**Say it:** "Linux load average counts uninterruptible (D-state) tasks as well as runnable ones, so many tasks are blocked on I/O, NFS or a stuck device. I'd check `vmstat` blocked count, `iostat -xz` await and queue size, `/proc/pressure/io`, and find the D-state processes."
**Depth:** `proc_loadavg(5)`: jobs "in the run queue (state R) or waiting for disk I/O (state D)"; it measures demand, not CPU use.
**So what / trap:** idle CPU plus high load = blocked, not busy.

**Q78. A host is slow. What are your first 60 seconds?**
**Say it:** "USE method: for each resource check utilization, saturation, errors. `uptime`, `vmstat 1`, `mpstat -P ALL 1`, `iostat -xz 1`, `free -m`, `ss -s`, `dmesg | tail`, and `/proc/pressure/*`."
**Depth:** Gregg: USE "solves about 80% of server issues with 5% of the effort." Saturation = queued work: run-queue > CPUs, `aqu-sz` > 1, swap in/out, retransmits.
**So what / trap:** averages hide bursts: "100% for seconds at a time."

**Q79. A container keeps getting OOMKilled but heap looks fine.**
**Say it:** "The limit is a cgroup `memory.max` covering native memory, thread stacks, mapped files and page cache. I'd check `memory.events` for `oom_kill`, usage vs `memory.max`, and non-heap memory."
**Depth:** `memory.max` is the hard limit (OOM killer invoked in the cgroup when it can't reclaim); `memory.high` throttles and never invokes it; `memory.oom.group` kills the group together. `dmesg`: `Memory cgroup out of memory: Killed process …`.
**So what / trap:** `oom_score_adj` −1000 disables OOM-killing for a process; use sparingly.

**Q80. Intermittent connection failures; backends look healthy.**
**Say it:** "I'd check load balancer idle timeouts, conntrack (`nf_conntrack: table full, dropping packet` in dmesg; count vs max), ephemeral-port exhaustion from short-lived connections, SYN or accept backlog overflow, and DNS."
**Depth:** `somaxconn` default 4096 (128 before Linux 5.4) caps the listen backlog; `tcp_max_syn_backlog` is per listener; syncookies are a fallback, not capacity.
**So what / trap:** the host looks idle while new flows are dropped.

**Q81. Lots of sockets in CLOSE_WAIT.**
**Say it:** "The peer closed and our application hasn't called `close()`: a leak in our code, usually an unclosed response body or a connection not returned to the pool."
**Depth:** RFC 9293 defines CLOSE-WAIT as waiting for a termination request from the local user.
**So what / trap:** tuning kernel knobs won't fix it.

**Q82. Thousands of TIME_WAIT sockets and connect failures.**
**Say it:** "TIME_WAIT lasts 60 s; with the default port range 32768–60999 that's 28,232 ports, so about 470 new connections per second per destination tuple before exhaustion. First fix is connection pooling and keep-alive."
**Depth:** `TCP_TIMEWAIT_LEN` is a compile-time constant (60 s); `tcp_tw_reuse` default is 2 (loopback only) in current docs, 0 on older kernels.
**So what / trap:** widening the port range treats the symptom.

**Q83. High `%iowait`: is the disk saturated?**
**Say it:** "Not necessarily. `%iowait` is the share of idle time with outstanding I/O. I'd look at `await`, `aqu-sz` and PSI instead."
**Depth:** `iostat %util` near 100% means saturation only for serial devices; for SSDs and RAID it doesn't show limits.
**So what / trap:** don't blame disks from one metric.

**Q84. Tail latency spikes on a database host with large memory.**
**Say it:** "I'd check THP and NUMA: THP defrag can stall allocations while compacting memory, and cross-node memory access adds latency. I'd look at `transparent_hugepage/defrag`, `numactl --hardware`, and per-node allocation."
**Depth:** THP `defrag=always` makes applications stall on allocation failure and compact; `madvise` (default) only for madvised regions. NUMA default policy is local; `bind` fails when nodes lack memory.
**So what / trap:** disabling THP for specific databases is vendor guidance, not in kernel docs.

**Q85. Read a flame graph, and how do you produce one?**
**Say it:** "X-axis is the stack population sorted alphabetically, not time; Y is depth; wider means more samples. I look for wide plateaus near the top. Pipeline: `perf record -F 99 -a -g -- sleep 60`, `stackcollapse-perf.pl`, `flamegraph.pl`."
**Depth:** flame charts put time on X instead. Sampling at 99 Hz avoids lockstep with timers.
**So what / trap:** profile before optimizing; the hot path is rarely where you guess.

**Q86. Can you `strace` a production process?**
**Say it:** "Briefly and carefully: `strace -f -c -p PID` for a syscall summary or `-T -e trace=%network` for network calls, but it slows the process **(GK)**. For hot paths I'd prefer `perf` or eBPF tools."
**Depth:** eBPF runs sandboxed programs in the kernel; bcc has `execsnoop`, `biolatency`, `tcpretrans`; bpftrace has one-liners.
**So what / trap:** observing production shouldn't hurt production.

**Q87. The primary MySQL dies; one semisync replica has the data.**
**Say it:** "Promote the replica with the most complete relay log; with GTIDs the others re-point using `SOURCE_AUTO_POSITION`. The old primary must be rebuilt, not reused. I'd measure and report the data-loss window."
**Depth:** semisync waits for at least one replica to receive and log (not apply) the event, times out after 10 s by default and reverts to async. GitHub: semisync timeout 500 ms; failover outage 10–13 s typically.
**So what / trap:** "semisync means no loss" is wrong; it's conditional.

**Q88. Add an index to a 2 TB table with no downtime.**
**Say it:** "gh-ost: it reads the binary log instead of using triggers, writes to a ghost table, throttles on replica lag, and lets me postpone cut-over. I'd rehearse with `--test-on-replica` and check for long transactions before cut-over."
**Depth:** flags: `--max-lag-millis`, `--postpone-cut-over-flag-file`, `--test-on-replica`. MySQL 8.4 `ADD COLUMN` is `ALGORITHM=INSTANT` by default but needs a brief metadata lock; a long or idle transaction blocks it, and the pending DDL then blocks later transactions.
**So what / trap:** pt-osc uses triggers; gh-ost is maintained (v1.1.11, Aug 2026).

**Q89. Replica lag shows 0 seconds but reads are stale.**
**Say it:** "`Seconds_Behind_Source` is timestamp-based and often reads 0 even when the receiver is late. I'd use a heartbeat table or tool-measured lag."
**Depth:** it's NULL if the applier isn't running; clock changes make it less reliable.
**So what / trap:** route read-after-write traffic to the primary.

**Q90. How do you prove backups work?**
**Say it:** "Scheduled restores into a scratch environment with data verification, measured restore time against RTO, failure alerts through an independent channel, and a named owner."
**Depth:** GitLab 2017: about 300 GB removed; backups failed (empty S3 bucket after a pg_dump version mismatch, failure emails rejected over DMARC); "no ownership… nobody was responsible for testing." PITR = full backup plus replay of binlog/WAL.
**So what / trap:** an untested backup is a hope.

**Q91. Can Redis be our primary store?**
**Say it:** "Not by default. Replication is asynchronous, acknowledged writes can be lost on failover, and AOF `everysec` can lose about a second. Fine for a cache; for a primary store I'd choose another store or `appendfsync always` at a latency cost."
**Depth:** Redis Cluster: 16384 slots (`CRC16(key) mod 16384`), hash tags `{…}`, no strong-consistency guarantee. One slow command blocks everyone (single-threaded execution).
**So what / trap:** `volatile-*` eviction with no TTLs behaves like `noeviction`.

**Q92. Make Kafka durable.**
**Say it:** "`acks=all`, replication factor 3, `min.insync.replicas=2`, `unclean.leader.election.enable=false`. One broker can fail with no loss; two failures stop writes (`NotEnoughReplicas`), trading availability for durability."
**Depth:** committed = applied by all in-sync replicas; `acks=all` alone isn't durable if the ISR has shrunk to one.
**So what / trap:** state the trade-off you chose.

**Q93. Messages arrive out of order or duplicated.**
**Say it:** "Kafka orders only within a partition, so related events share a key. Duplicates: enable the idempotent producer (producer ID + sequence numbers, needs `acks=all`) and make consumers idempotent for external side effects."
**Depth:** transactions write atomically across partitions; Kafka core has no DLQ (Connect sinks do); ZooKeeper mode was removed in 4.0.
**So what / trap:** "exactly-once" ends at the broker boundary.

**Q94. One key gets 500k reads/s.**
**Say it:** "Hot key: cache it locally with a short jittered TTL and single-flight refresh, or split the key, rate limit, or give it dedicated capacity."
**Depth:** with a 1 s TTL, backend load ≈ instances × 1 request/s instead of 500k **(GK)**.
**So what / trap:** adding shards doesn't help a single hot key.

**Q95. Why consistent hashing?**
**Say it:** "`hash mod N` remaps almost everything when N changes. In a 20,000-key test, going from 4 to 5 nodes moved 80.1% of keys with mod N and 20.7% with consistent hashing and virtual nodes."
**Depth:** Dynamo: a ring with virtual nodes (multiple tokens per node) spreads load evenly. Katran uses an extended Maglev hash so L4 balancers need no state sync.
**So what / trap:** shard keys correlated with time or a popular entity create hot spots.

**Q96. CAP vs PACELC, and which matters daily?**
**Say it:** "CAP covers only partitions: you can't have atomic consistency and a guaranteed response. PACELC adds the everyday trade-off: else, latency vs consistency. That's the one I pay constantly."
**Depth:** Abadi: ELC applies only to systems that replicate data; PNUTS is PC/EL, Megastore PC/EC, MongoDB PA/EC.
**So what / trap:** "pick two of three" skips the point that partitions aren't optional.

**Q97. Run etcd for a Kubernetes control plane.**
**Say it:** "Three or five members, odd sizes, fast disks; monitor DB size against the quota because hitting it puts the cluster into read-and-delete-only mode."
**Depth:** quorum `⌊n/2⌋+1`: 3 → tolerates 1, 5 → 2, 7 → 3; even sizes add no tolerance; practical max about 7. Quota 2 GiB default (8 GiB suggested max); NOSPACE recovery: compact, defrag member by member, disarm the alarm.
**So what / trap:** deleting data doesn't free disk until defrag.

**Q98. How does Raft avoid two leaders?**
**Say it:** "Randomized election timeouts make split votes rare; a candidate needs a majority; safety properties like State Machine Safety guarantee no two servers apply different entries at the same index. A paused old leader is handled with fencing tokens at the resource **(GK)**."
**Depth:** timeouts chosen from a range such as 150–300 ms; membership changes use overlapping majorities.
**So what / trap:** one Raft group across regions makes every write pay cross-region latency.

**Q99. Design a safe config rollout system.**
**Say it:** "Config is code: schema validation, review, tests, automated canary in stages (small set, then a full cluster, then waves), SLO-based auto-rollback, a global kill switch, last-known-good fallback in every consumer, and staged propagation with bake time."
**Depth:** Facebook's study: 16% of high-impact incidents in a three-month window were config-related; layers are validators, code review, manual and integration tests, automated canaries; a canary phase of 20 servers then a full cluster.
**So what / trap:** one bad value propagating globally in seconds is the failure to design against.

**Q100. What did the 2025 config outages teach?**
**Say it:** "Cloudflare (Nov 18): a permissions change made a query emit duplicates, the feature file doubled and exceeded a proxy limit, and a Rust `unwrap()` panicked. Google Cloud (Jun 12): a policy with blank fields replicated globally in seconds and crash-looped a service that wasn't flag-protected. CrowdStrike (2024): a content template mismatch crashed hosts."
**Depth:** lessons: treat internally generated config like user input, fail safe on bad config, keep global kill switches, roll data out incrementally, flag-protect critical binaries, staged rings with customer control. Randomized backoff matters: Google's us-central1 recovery took ~2h40 because the service lacked it and created a herd on Spanner.
**So what / trap:** a staged binary rollout doesn't protect you if data or config goes global.

**Q101. AWS us-east-1, Oct 2025: what's the automation lesson?**
**Say it:** "A latent race in DynamoDB's DNS management left an empty DNS record; automation needed manual repair and the failure spread to EC2 and NLB. Lessons: stale precondition checks, automation that can delete the last good state, and no velocity limits on destructive actions."
**Depth:** AWS disabled the planner/enactor automation worldwide and is adding a velocity control that limits capacity an NLB can remove during health-check-driven failover.
**So what / trap:** every automated destructive action needs a rate limit and a human-visible kill switch.

**Q102. Meta's October 4, 2021 outage: what chain, what lessons?**
**Say it:** "A backbone maintenance command took down all backbone connections; the audit tool meant to stop it had a bug; DNS servers withdrew their BGP routes when they lost the data centers; internal tools and badge access broke; engineers went on site. Lessons: safety nets can fail, out-of-band access must not share fate, and recovery must be staged."
**Depth:** "After every issue, small and large, we do an extensive review process."
**So what / trap:** don't build your recovery path on the system that's down.

**Q103. How do you protect a service from overload?**
**Say it:** "Per-client quotas, load shedding with request criticality, adaptive client throttling, bounded retries, deadline propagation, and load testing to find the limit."
**Depth:** Google: reject locally when `requests` exceeds K × `accepts` (K=2 preferred, over the last two minutes); criticality classes CRITICAL_PLUS → SHEDDABLE; the SRE book calls load-testing capacity limits "the most important exercise."
**So what / trap:** returning errors only to misbehaving customers keeps others unaffected.

**Q104. Load balancer health checks: shallow or deep?**
**Say it:** "Shallow liveness for routing decisions, deeper checks for diagnostics; dependency checks can cause false positives and take everyone out of rotation. Know that AWS load balancers fail open when all targets fail."
**Depth:** Katran is an L4 balancer on XDP/eBPF; Proxygen handles L7; connection draining on deploy **(GK)**.
**So what / trap:** a health check that calls a flaky dependency amplifies its outage.

**Q105. Explain anycast failover and the BGP risk.**
**Say it:** "Anycast announces one address from many nodes; if a data center goes offline, traffic flows to a nearby one. BGP trusts announcements, so hijacks or mistakes can reroute traffic: false announcements of IP prefixes you don't own."
**Depth:** BGP is the routing protocol between autonomous systems; tune routes to avoid flapping between locations.
**So what / trap:** the 2021 outage shows DNS and BGP dependencies can lock you out.

**Q106. Large-scale metrics store: what's the key idea?**
**Say it:** "Meta's Gorilla: an in-memory time-series database holding the most recent 26 hours (at least 85% of queries hit that window), compressing to about 1.37 bytes per point (12×), with 73× lower query latency and 14× higher throughput than HBase; regions run without guaranteeing consistency."
**Depth:** logging at Meta's scale: several petabytes per hour (Scribe).
**So what / trap:** design storage around the access pattern.

**Q107. What is RoCE and why does AI networking care?**
**Say it:** "RDMA lets machines read each other's memory with low CPU cost and latency. RoCE runs RDMA over Ethernet and needs a lossless fabric (data center bridging); InfiniBand has native link-level flow control. NVLink is NVIDIA's direct GPU-to-GPU interconnect."
**Depth:** specifics like RoCE v2 over UDP and PFC/ECN tuning: not verified here.
**So what / trap:** niche: only specific AI-network tracks ask; check the job posting.

**Q108. Coding: top 3 error IPs from a 50 GB access log.**
**Say it:** "Stream the file, regex-parse each line, count 5xx per IP in a Counter, take `heapq.nlargest(3, …)`. Memory O(distinct IPs), time O(n + m log k); if distinct IPs don't fit, hash-partition into files."
**Depth:** I tested it: a first version that split lines on spaces silently returned nothing because the timestamp is one or two tokens by timezone. Regex plus a test on real-format lines fixed it.
**So what / trap:** handle malformed lines and empty input; state the complexity.

---

# PART 5 — CROSS-ROLE: CULTURE, DESIGN, BEHAVIORAL

**Q109. How do you start any system-design question?**
**Say it:** "Clarify users, journeys, scale and SLOs; estimate; sketch the design and data flow; for each component ask 'what if it is down, slow, or wrong?'; cover rollout, observability and cost; finish with trade-offs and what I'd build first."
**Depth:** estimation: seconds/day ≈ 86,400; peak ≈ 3–10× average **(GK)**; 1M users × 10 requests/day ≈ 115 QPS average; Little's Law `L = λW`: 2,000 req/s × 50 ms = 100 in flight.
**So what / trap:** designing before stating SLOs is guessing.

**Q110. Tell me about a decision you got wrong.**
**Say it:** "Situation and stakes, my decision and the information I had, the impact with numbers, how I recovered, and the guardrail I added so the class of mistake can't recur."
**Depth:** STAR+R: Situation, Task, Action, Result, Reflection.
**So what / trap:** blaming others or having no reflection ends the answer.

**Q111. How do you influence teams that don't report to you?**
**Say it:** "Evidence and empathy: pilot with a willing team, show before/after numbers, write an RFC and invite review, make the right path the easy path, and escalate only with data."
**Depth:** product companies run on writing: design docs at Google; Amazon's PR/FAQ (press release under one page, FAQ five pages or less) starts from the customer experience.
**So what / trap:** a mandate wins compliance, not adoption.

**Q112. Why write the PR/FAQ or RFC before building?**
**Say it:** "It forces clarity on the customer, the problem and the success metric before spending engineering time, and gives reviewers something concrete to challenge."
**Depth:** Amazon's "working backwards" starts by defining the customer experience.
**So what / trap:** a vague RFC means a vague project.

**Q113. How do you decide what to work on first?**
**Say it:** "Impact × reach ÷ effort, weighted by risk: user-facing reliability and security first, then toil that scales with growth, then nice-to-haves, validated with data."
**Depth:** express reliability work in error-budget terms and platform work in developer-time saved.
**So what / trap:** say what you'd drop and why.

**Q114. What does ownership mean to you on call?**
**Say it:** "I carry the pager for what I run, fix the class of failure rather than the instance, and follow postmortem actions to closure; I also keep the team's on-call load healthy."
**Depth:** Meta's posting: PEs "share an on-call rotation and be an escalation contact for service incidents."
**So what / trap:** hero culture ("I fixed it alone at 3 AM") is a red flag.

**Q115. Two teams give conflicting incident information. What do you do?**
**Say it:** "State the conflict, assign one person to verify against telemetry, prefer observable facts, and keep mitigating the safest path meanwhile."
**Depth:** ICs hold the picture; only operations changes the system.
**So what / trap:** don't speculate in public channels.

**Q116. An executive demands an ETA mid-incident.**
**Say it:** "I share what's known, what's being done, and when the next update comes; I give a range only with evidence."
**Depth:** update format: status, impact, actions underway, next update time; cadence 15–30 min for a Sev-1.
**So what / trap:** false precision destroys trust.

**Q117. How do you use AI tools in your own engineering?**
**Say it:** "As an accelerator with guardrails: I review everything, keep secrets and proprietary data out of prompts, rely on existing tests and scanners, and never let an agent hold broad production access."
**Depth:** Meta's Production Engineer posting lists AI-tool skills; DORA 2025: AI amplifies what exists and correlates with lower delivery stability.
**So what / trap:** speed without verification is how bad code ships faster.

**Q118. What's your approach to least privilege?**
**Say it:** "Short-lived, scoped credentials via workload identity or OIDC, narrow IAM policies, audit logs, and time-boxed break-glass access **(GK)**."
**Depth:** no long-lived keys in CI; secrets in a manager with leases where possible.
**So what / trap:** over-privileged service accounts are a common incident cause.

**Q119. How do you handle ambiguity on a new problem?**
**Say it:** "Define the user and outcome, list assumptions, find the cheapest experiment that tests the riskiest one, make a reversible decision, and set a date to revisit."
**Depth:** instrument first when there's no data; use a pilot before a rollout.
**So what / trap:** analysis paralysis and cowboy changes are both failures.

**Q120. Why should we hire you for this team?**
**Say it:** "I connect reliability and delivery to user outcomes, I measure before and after, I write things down so teams can reuse them, and I take ownership through the whole loop: build, run, learn, fix the class of problem."
**Depth:** bring two or three quantified stories (for example MTTR down, cost per request down, onboarding time down) and one failure with its reflection.
**So what / trap:** claims without numbers or stories sound rehearsed.

---

## Self-test (10 minutes)
Pick 10 at random. Answer aloud in 30 seconds. Score yourself: **2** = user impact + number + mechanism + trade-off, **1** = correct but generic, **0** = missed. Redo anything below 2 using the detailed notes.

## Where the long versions are
SRE: `SRE_*_Revision_Notes.md` · DevOps: `DevOps_Pilot_Notes.md` (verified CI/CD and Terraform) · Platform: `Platform_*_Notes.md` · Production: `Production_Core_Concepts_Notes.md`.
