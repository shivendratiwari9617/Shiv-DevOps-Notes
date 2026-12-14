# Platform Engineering — Terms, Actions, Behaviors, and Product-Company Culture: Revision Notes

**Scope:** Section 3 (Platform Engineering) → Terms (6 groups), Actions (6), Behaviors (5), plus how product-based companies run platform teams.
**Format per item:** **Say it in the interview** → **How it works** → **Example** → **Follow-ups** (+ **Sources** where a claim needs one).
**Verification:** same policy as `Platform_Concepts_Revision_Notes.md`. Items marked *composed* are my own illustrations built from verified facts; **(general knowledge)** means standard practice I did not re-verify here.

| Part | Items |
|---|---|
| **Terms** | T1 Golden path, paved road, scaffolding, software template · T2 Platform API, abstraction layer, modules and charts as products · T3 Tenant, namespace, quota, noisy neighbor · T4 Operators and CRDs · T5 Cognitive load, platform adoption, time-to-first-deploy · T6 Guardrails vs gates |
| **Actions** | A1 Build templates and self-service workflows · A2 Gather feedback, run the roadmap like a product · A3 Provide CI/CD, observability, security out of the box · A4 Operate and upgrade clusters without downtime · A5 Enforce policy automatically · A6 Deprecate and migrate off legacy |
| **Behaviors** | B1 Product mindset · B2 Reduces cognitive load · B3 Opinionated defaults with escape hatches · B4 Influences without authority · B5 Documents well, communicates early |
| **Culture** | How product companies run platform teams (Netflix, Spotify, Amazon, Google) |

---

# PART 1 — TERMS

## T1. Golden Path, Paved Road, Scaffolding, Software Template

### Say it in the interview
"A **golden path** or **paved road** is the supported, opinionated way to do a common task, like creating and running a service. Spotify describes its golden path as the 'opinionated and supported' path to build something; Netflix says centralised tools form a paved road and teams may choose alternatives but take on the added maintenance responsibility. **Scaffolding** is the act of generating a new project from a **software template**, which bundles code skeleton, CI/CD, deployment config, observability defaults, and catalog metadata. Together they make the secure, observable, supported way also the fastest way."

### How it works
- **Template contents:** repo skeleton, Dockerfile, pipeline, deployment manifests, SLO and alert templates, catalog descriptor, docs stub.
- **Scaffolder flow (Backstage):** a Template's `parameters` render a form; `steps` run actions such as `fetch:template`, `publish:github`, `catalog:register` (see Concepts N1).
- **Lifecycle:** templates are versioned and maintained; generated services need an upgrade path (automated PRs or shared reusable workflows) so they do not drift from the path.
- **Escape hatch:** leaving the path is allowed, with extra responsibility and baseline guardrails still applied.

### Example
`create-service` template output → repo + CI + Argo CD app + default dashboard + SLO file + `catalog-info.yaml`; time-to-first-deploy drops from days to under an hour (*composed target, measure your own*).

### Follow-ups
- **"Golden path vs mandate?"** "A path earns adoption by being better; a mandate forces it. I enforce only baseline security and compliance through guardrails and keep everything else optional."
- **"Scaffolding vs templates?"** "The template is the artifact; scaffolding is running it to create a new project. The harder part is keeping already-generated projects up to date."

**Sources:** [Spotify golden paths](https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem) · [Netflix paved road](https://netflixtechblog.com/how-we-build-code-at-netflix-c5d9bd727f15) · [Backstage templates](https://backstage.io/docs/features/software-templates/writing-templates/)

---

## T2. Platform API, Abstraction Layer, Terraform Modules and Helm Charts "as Products"

### Say it in the interview
"A **platform API** is the contract developers use to consume the platform: a CLI, portal, REST/gRPC endpoint, or a Kubernetes CRD. An **abstraction layer** hides infrastructure detail behind a smaller, safer interface, for example 'a database with tier small' instead of dozens of cloud parameters. When I ship a **Terraform module or Helm chart as a product**, I give it semantic versions, a changelog, docs, tests, an owner, a support channel, and a deprecation policy, because dozens of teams depend on it."

### How it works
- **Good abstraction:** few inputs, secure defaults, outputs that cover common needs, and an escape hatch. **Leaky abstraction:** forces users to understand the underlying system anyway.
- **Terraform modules (verified version syntax):** consumers pin with `~>`; `~> 1.1` allows 1.2 and 1.10 but not 2.0. HashiCorp guidance: root modules should set lower and upper bounds with `~>`; reusable modules should constrain only minimum versions. Commit `.terraform.lock.hcl` (provider pinning).
- **Helm charts (general knowledge):** `Chart.yaml` has a chart `version` (the chart's own SemVer) and `appVersion` (the application version); publish to a registry; document `values.yaml`; use schema validation (`values.schema.json`) to fail early on bad input.
- **Compatibility:** additive changes are safe; breaking changes need a major version and a migration guide (Concepts N5).

### Example
Module `postgres/v2`: inputs `name`, `tier`, `env`; outputs `endpoint`, `secret_arn`; enforces encryption, backups, tags; changelog lists v2 breaking change (`size` replaced by `tier`) with an automated migration PR.

### Follow-ups
- **"How do you ship a breaking change to a module used by 80 repos?"** "Release a new major version, publish a migration guide, open automated upgrade PRs, support the old major for a stated period, track who is still on it, and sunset on a published date."
- **"How do you know an abstraction is too thin or too thick?"** "Too thin: users still need cloud expertise. Too thick: teams hit limits and fork. I watch support questions and escape-hatch usage."

**Sources:** [Terraform version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) · [Terraform lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock)

---

## T3. Tenant, Namespace, Quota, Noisy Neighbor

### Say it in the interview
"A **tenant** is a team or customer sharing the platform. A **namespace** is Kubernetes' scoping unit, usually mapped one per tenant or environment. A **quota** caps what a tenant can consume. A **noisy neighbour** is a tenant whose heavy usage degrades others on shared infrastructure. Kubernetes has no first-class tenant concept, so I assemble it from namespaces, RBAC, ResourceQuota, network policy, and pod security."

### How it works (verified)
- **ResourceQuota** is namespaced and can limit object counts and CPU/memory totals; containers must declare requests and limits for those to count.
- **Network isolation:** start with default-deny and allow DNS; NetworkPolicy needs a supporting CNI.
- **Noisy-neighbour controls:** requests and limits, quotas, priority classes, API Priority and Fairness, and dedicated node pools for heavy tenants.
- **Limit of namespaces:** they do not isolate cluster-scoped resources (CRDs, StorageClasses, webhooks); a virtual control plane or dedicated cluster does.

### Example
Namespace `team-a` with ResourceQuota (CPU, memory, pod count), default-deny NetworkPolicy, `pod-security.kubernetes.io/enforce: restricted`, RoleBinding to the team group (see Concepts G5 for YAML).

### Follow-ups
- **"How do you detect a noisy neighbour?"** "Per-namespace utilization, CPU throttling, and latency dashboards correlated with other tenants' load; then enforce quotas or move the tenant to a dedicated pool."
- **"Quota rejected my pods. Why?"** "Quota requires requests and limits; pods without them are rejected, so set LimitRange defaults."

**Sources:** [Kubernetes multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

---

## T4. Operators and CRDs

### Say it in the interview
"A **CRD (CustomResourceDefinition)** extends the Kubernetes API with a new resource type. An **operator** is a controller that watches those resources and reconciles real-world state to match, encoding operational knowledge, for example how to run, back up, and fail over a database. For a platform they're how I expose higher-level APIs such as `PostgresCluster` or `App`, and Crossplane is a general-purpose way to build them."

### How it works
- **Reconcile loop (general knowledge):** observe actual state → compare with `spec` → act → update `status`. Must be idempotent and level-triggered (react to state, not events only).
- **CRD design:** `spec` (desired state), `status` (observed state and conditions), schema validation (OpenAPI), versioning (`v1alpha1` → `v1`), and conversion between versions.
- **Operational concerns:** operator upgrades, CRD upgrades (cluster-scoped and shared), RBAC least privilege, leader election for HA, metrics and events, and what happens if the operator is down (existing resources keep running; changes stop reconciling).

### Example (*composed*)
```yaml
apiVersion: platform.acme.io/v1
kind: Database
metadata:
  name: orders
  namespace: team-a
spec:
  tier: small
  env: prod
status:
  conditions:
  - type: Ready
    status: "True"
```

### Follow-ups
- **"What happens if the operator crashes?"** "Existing managed resources keep running, but changes and healing stop until it returns, so I run it highly available with leader election and alert on reconcile errors."
- **"Why status conditions?"** "They give users and automation a standard way to see readiness and failure reasons, which is the outcome feedback developers value."

---

## T5. Cognitive Load, Platform Adoption, Time-to-First-Deploy

### Say it in the interview
"**Cognitive load** is the mental effort required to do a task; Team Topologies principles say each new tool or responsibility taxes a team's mental bandwidth, and the DevEx research names it as one of three core dimensions. **Platform adoption** is how many teams actually use the platform, and whether they stay. **Time-to-first-deploy** measures how long a new service or engineer takes to get a first change to production, which is one of the CNCF's suggested efficiency measures."

### How it works
- **Reducing cognitive load:** golden paths, sensible defaults, one place to find things, clear error messages, and abstracting infrastructure detail.
- **Adoption funnel (composed):** aware → tried → active → retained; plus share of services on the golden path and active portal users. CNCF lists active users and retention, NPS, and SPACE as user-satisfaction measures.
- **NPS:** `% promoters (9–10) − % detractors (0–6)` from a 0–10 "would you recommend" question *(general knowledge)*.
- **Time-to-first-deploy:** timestamp "service created" to "first production deploy"; track the distribution (median and p90) and the cause of long tails.
- **Caution:** use for trends and bottlenecks; avoid gaming and team rankings.

### Follow-ups
- **"How do you measure cognitive load?"** "Surveys ('how easy is it to ship a change?'), the number of tools and steps in a journey, and support questions by topic. I remove the most frequent confusion first."
- **"Adoption is 30% after a year. Next step?"** "Talk to non-adopters, find the blocking gaps, fix the top two, and re-measure; mandates come last."

**Sources:** [Team Topologies key concepts](https://teamtopologies.com/key-concepts) · [DevEx paper](https://queue.acm.org/doi/10.1145/3595878) · [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)

---

## T6. Guardrails vs Gates

### Say it in the interview
"A **gate** is a checkpoint that stops work until someone approves, like a manual change review. A **guardrail** is an automated boundary that lets you move fast but prevents you from going off the road, like a policy that rejects a privileged container or a pipeline check that blocks an unsigned image. I prefer guardrails because they scale and give immediate feedback; I use gates only for rare, high-risk actions."

### How it works
- **Guardrail examples:** admission policy (ValidatingAdmissionPolicy, Kyverno, Gatekeeper), quotas, default-deny networking, required labels, signed-image verification.
- **Gate examples:** production approvals for sensitive changes, security review for new data stores, change-freeze windows.
- **Rollout of guardrails:** audit or warn first, then enforce with exceptions that expire (see Concepts G6).
- **Principle:** automate the gate where possible; keep humans for judgment calls.

### Follow-ups
- **"Isn't a guardrail just a gate?"** "A gate waits for a person; a guardrail is automated and fast, usually self-explaining and fixable by the developer. The difference is feedback speed and who does the work."

---

# PART 2 — ACTIONS

## A1. Build Reusable Templates and Self-Service Workflows

### Say it in the interview
"I start with the highest-volume developer journey, usually 'create and deploy a service', and turn it into a template and workflow that needs a handful of inputs. I pilot it with one or two teams, watch where they get stuck, fix those, then roll it out and measure time-to-first-deploy and the percentage of new services on the template."

### How it works (steps)
1. **Pick the journey** from data: ticket volume, onboarding time, survey friction.
2. **Define the golden path** contents (repo, CI, deploy, observability, security, catalog).
3. **Build the template and workflow** (scaffolder or Crossplane/Terraform behind an API) with secure defaults and few inputs.
4. **Pilot** with 1–2 teams; shadow them; fix friction.
5. **Make outcomes visible:** status, logs, links, clear errors.
6. **Roll out, version, and maintain:** changelog, automated upgrade PRs, deprecation of old paths.
7. **Measure:** time-to-first-deploy, % on path, support requests, NPS.

### Follow-ups
- **"What do you do when a template needs 30 inputs?"** "That's a sign of a leaky abstraction. I move choices into defaults, offer tiers, and hide advanced options behind an escape hatch."

---

## A2. Gather Developer Feedback and Run the Roadmap Like Product Management

### Say it in the interview
"I run the platform like a product: regular user interviews and shadowing, a feedback channel with response targets, quarterly surveys including NPS, and a public roadmap with rationale. I prioritise by how many developers are affected and how painful it is, and I validate with a pilot before investing widely. CNCF recommends platform teams include product managers from the start, and DORA recommends mapping critical user journeys."

### How it works (steps)
1. **Discover:** interviews, shadowing, support ticket analysis, survey.
2. **Prioritise:** a framework such as RICE (Reach × Impact × Confidence ÷ Effort) *(general knowledge)*, plus strategic needs (security, cost).
3. **Roadmap:** themes per quarter, published with rationale and "not doing" list.
4. **Deliver in slices;** release notes; demos.
5. **Close the loop:** tell requesters what shipped; measure impact.
6. **Review:** quarterly retrospective on adoption, NPS, and outcomes.

### Example (*composed*)
Feedback theme: "CI takes 25 minutes." → RICE high (all 120 devs) → action: caching and test sharding → CI p90 from 25 to 9 minutes; announce in release notes; survey item improves.

### Follow-ups
- **"How do you say no to a request?"** "I show the data on how many users it affects and the trade-offs, offer a workaround or an escape hatch, and put it on the roadmap if it clears the bar."

**Sources:** [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · [DORA platform engineering capability](https://dora.dev/capabilities/platform-engineering/)

---

## A3. Provide Standard CI/CD, Observability, and Security Out of the Box

### Say it in the interview
"Every service created on the golden path gets the baseline for free: a pipeline that builds once and scans, default dashboards and alerts for the golden signals, an SLO template, structured logging and tracing wired to the standard collector, secrets and identity integration, and policy guardrails. Developers shouldn't have to assemble these, and I make sure the defaults are good enough that most teams never customise them."

### How it works
- **CI/CD:** shared reusable workflows; build once, push an immutable image; GitOps deployment (Argo CD ApplicationSet per environment/cluster).
- **Observability:** auto-instrumentation or a shared library, standard metrics (RED), dashboards, burn-rate alerts from an SLO file, runbook link in the alert.
- **Security:** least-privilege pipeline credentials, image scanning, signed images, pod security level, network policy, secrets from a manager.
- **Make it overridable:** advanced users can change settings within guardrails.
- **Own the upgrade path** for these defaults, since they evolve.

### Follow-ups
- **"How do you keep defaults current?"** "Versioned platform components, automated PRs, and central rollout where the component lives in the platform rather than in each repo."

---

## A4. Operate and Upgrade Clusters Without Downtime

### Say it in the interview
"I treat upgrades as a continuous train, not a project. Support windows force it: upstream Kubernetes gives roughly 14 months of patch support per minor release, and EKS gives 14 months of standard support then 12 months of paid extended support before auto-upgrade. So I upgrade non-production first, check for deprecated APIs, upgrade the control plane, roll node groups in waves with surge capacity and PodDisruptionBudgets, and gate each wave on SLOs."

### How it works (steps, with verified windows)
1. **Calendar:** track end-of-support per version; EKS standard support is the first 14 months, then extended support for 12 months at extra cost; upstream keeps the last three minor releases.
2. **Pre-checks:** deprecated API usage, add-on and operator compatibility, quota and capacity for surge nodes.
3. **Staging cluster upgrade** with conformance and platform smoke tests.
4. **Production:** control plane first, then node groups in waves; drain with PDB respect; watch SLOs and error budget; pause on burn.
5. **Rollback plan:** EKS allows rolling back an in-place upgrade within 7 days; keep blue/green node pools as an alternative.
6. **Automate** across a fleet: canary clusters, then waves by criticality.

### Follow-ups
- **"What breaks most often in upgrades?"** "Removed APIs in manifests, incompatible operators or CNI versions, PDBs that block drains, admission webhooks failing, and capacity shortfalls during surge."

**Sources:** [Kubernetes patch releases](https://kubernetes.io/releases/patch-releases/) · [EKS versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)

---

## A5. Enforce Policy Automatically (Not Through Tickets)

### Say it in the interview
"Instead of reviewing every change by hand, I encode rules as policy and enforce them in CI and at admission. I roll them out in audit or warn mode, publish violations with fix guidance, set an enforcement date, and allow time-limited exceptions. The compliant path is also the template default, so most teams never see a failure."

### How it works (steps)
1. Pick the top risks (privileged pods, missing owner labels, unapproved registries).
2. Write the policy (ValidatingAdmissionPolicy for simple rules, Kyverno ValidatingPolicy or Gatekeeper where richer features are needed) and test it.
3. **Audit/warn** for a defined period; report violations per team.
4. **Enforce** with a date; documented exception process with expiry.
5. **Monitor** admission latency and failures; run the policy engine highly available.

### Follow-ups
- **"What if policy blocks a production fix during an incident?"** "A break-glass path with logging and automatic expiry, reviewed afterwards. Guardrails must not prevent recovery."

**Sources:** [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) · [Kyverno policy types](https://kyverno.io/docs/policy-types/overview/)

---

## A6. Deprecate and Migrate Teams Off Legacy Systems

### Say it in the interview
"Deprecation is a product launch in reverse. I announce a firm timeline early, make migration nearly free with automation and pairing, provide dashboards of who is still on the old system, escalate to owners as the date nears, and then actually turn it off. Without a sunset date, two systems live forever."

### How it works (steps)
1. **Inventory** consumers and owners; measure usage.
2. **Announce** timeline (notice, read-only, shutdown) with rationale and benefits.
3. **Migration kit:** automated PRs, docs, office hours, platform engineers pairing on the first services.
4. **Track** progress per team; weekly review; executive sponsor for escalations.
5. **Warn** in tooling (CLI/API deprecation warnings), then restrict (read-only), then shut down.
6. **Verify** outcomes: cost, toil, and incidents compared with before.

### Follow-ups
- **"A team refuses to migrate."** "Understand the blocker; fix it or help directly; escalate through their management with data on risk and cost; apply the agreed sunset consistently."

---

# PART 3 — BEHAVIORS

**Story template (STAR+R):** Situation → Task → Action → Result (numbers) → Reflection. Numbers below are *illustrative placeholders*.

## B1. Product Mindset (Customers, Roadmap, Feedback Loops)

### Say it in the interview
"I see developers as my customers. I start with their problems, not my favourite technology: I interview them, shadow their workflows, define success metrics before building, ship a thin first version, and iterate on feedback. I'm comfortable saying 'we won't build that' using data, and retiring things nobody uses."

### How it works
- **Habits:** regular user interviews; a feedback channel with SLOs; roadmap with 'why'; adoption and NPS metrics; demos and release notes; kill unused features.
- **Phrases:** "What problem are we solving for whom?", "How will we know it worked?", "What is the thinnest version we can ship?"
- **Story skeleton:** a platform feature nobody adopted, the discovery work that explained why, the redesign, and the adoption lift (for example 15% → 70% of new services).
- **Anti-patterns:** building for the platform team's taste, big-bang launches with no pilot, counting features shipped as success.

### Follow-ups
- **"Tell me about a time you killed something you built."** "State what you measured (low adoption), the cost of maintaining it, how you communicated, how you migrated users, and what you reinvested."

---

## B2. Reduces Cognitive Load Instead of Adding Process

### Say it in the interview
"Whenever I add something to the platform, I ask whether it makes the developer's life simpler or just moves work onto them. I'd rather automate a check than add a review step, rather generate a config than document a long manual process, and rather give one clear way than five options."

### How it works
- **Tactics:** defaults over options; automation over approvals; one portal entry per journey; clear error messages that tell developers how to fix things; remove steps.
- **Test:** count the concepts a developer must know to finish a journey before and after.
- **Story skeleton:** replaced a 12-step manual service setup with a template (setup time from days to an hour), and removed an approval by adding an automated policy.
- **Anti-patterns:** new forms and tickets, vague failures, forcing teams to learn internals.

### Follow-ups
- **"How do you decide to hide complexity vs expose it?"** "Hide what 80% of users never need; expose an escape hatch for the rest. I watch support questions and escape-hatch usage to tune the line."

---

## B3. Opinionated Defaults with Escape Hatches

### Say it in the interview
"I make strong choices so most teams can just go, and I let teams opt out when they have a real reason. This is the Netflix paved-road idea: freedom to choose alternatives, but with extra responsibility to maintain them. I make the cost of leaving the path explicit and I keep minimum security baselines mandatory through guardrails."

### How it works
- **Defaults:** secure, observable, cost-tagged, documented.
- **Escape hatch rules:** document how to deviate; state what the team then owns (upgrades, on-call, security patching); require baseline policy compliance.
- **Learn from deviations:** repeated opt-outs signal a missing capability; evaluate adding it to the path.
- **Story skeleton:** a team needed a different datastore; you let them opt out with defined responsibilities, they succeeded, and you later added it as a supported option.
- **Anti-patterns:** no escape hatch (shadow platforms appear), or no defaults (no leverage).

### Follow-ups
- **"What if too many teams opt out?"** "Treat it as product feedback: interview them, find the gap, fix the path or reconsider the default."

**Sources:** [Netflix paved road](https://netflixtechblog.com/how-we-build-code-at-netflix-c5d9bd727f15)

---

## B4. Influences Without Authority; Drives Adoption, Not Mandates

### Say it in the interview
"Platform teams usually have no reporting line over product teams, so I influence through evidence and empathy: pilots with early adopters, visible wins, clear documentation, and making the platform the lowest-effort path. CNCF's guidance warns that releasing without feedback or relying on top-down mandates breeds resistance. When a mandate is genuinely needed, for security for example, I explain why, give a timeline, and reduce the migration effort to near zero."

### How it works
- **Tactics:** find champions; run pilots; share before/after numbers; write RFCs and invite review; hold office hours; align with team goals; negotiate timelines.
- **Escalation:** only with data on risk or cost and through agreed governance.
- **Story skeleton:** a security-driven change (for example moving to short-lived credentials) where you piloted with two teams, built automation, published results, and reached 90% adoption in a quarter without a mandate.
- **Anti-patterns:** blaming teams, surprise breaking changes, relying on executives for every adoption push.

### Follow-ups
- **"How do you persuade a skeptical senior engineer?"** "Ask what they would need to see, involve them in design, address their concerns in the RFC, and let a small pilot with real numbers speak."

**Sources:** [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)

---

## B5. Documents Well; Communicates Changes Early

### Say it in the interview
"Documentation and communication are part of the product. I keep docs close to the code, write for the first-time user with a quick-start and task-based guides, announce changes well ahead with the reason, the impact, and a migration path, and keep a changelog and a deprecation calendar. I treat 'I didn't know' as a failure of our communication, not the user's."

### How it works
- **Docs:** quick-start in under 10 minutes, task-based how-tos, reference, troubleshooting, and examples that run; searchable in the portal (TechDocs).
- **Change communication:** RFC for significant changes; announcement with date, impact, and action needed; reminders; dashboards of who is affected; office hours.
- **Doc health:** owners, review dates, and tracking of "doc not helpful" feedback.
- **Story skeleton:** a breaking API change announced 90 days ahead with automated PRs; zero incidents and 95% migrated by the deadline.
- **Anti-patterns:** stale docs, surprise breaking changes, announcements buried in chat.

### Follow-ups
- **"How do you know your docs are good?"** "Time for a new engineer to complete the quick-start, search success rate, support questions on documented topics, and feedback ratings."

---

# PART 4 — HOW PRODUCT-BASED COMPANIES RUN PLATFORM TEAMS (CULTURE)

Use these verified references to speak credibly about product-company culture.

| Practice | What it means | Source |
|---|---|---|
| **Paved road** (Netflix) | Centralized tools form a paved road; a tool must be compelling, add tremendous value, and reduce cognitive load; teams may choose alternatives but take on the maintenance responsibility | [Netflix Tech Blog, 2016](https://netflixtechblog.com/how-we-build-code-at-netflix-c5d9bd727f15) |
| **Golden path** (Spotify) | "Opinionated and supported" path to build something; started as a Hack Week project to counter "rumour-driven development" | [Spotify Engineering, 2020](https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem) |
| **You build it, you run it** (Amazon) | Giving developers operational responsibility improved service quality; the platform provides tools and "gets the hell out of the way of the developers" | Werner Vogels, ACM Queue interview, 2006 ([archived copy](https://queue.acm.org/detail.cfm?id=1142065)) |
| **Two-pizza teams** (Amazon) | Teams no larger than can be fed by two pizzas | [AWS DevOps whitepaper](https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/communication-collaboration.html) |
| **Working Backwards / PR-FAQ** (Amazon) | Start with the customer experience; a press release under one page and an FAQ of five pages or less | [Amazon: insider look at culture](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes) |
| **Design docs** (Google) | Design docs are a key element of Google's engineering culture (secondary source: ex-Google author's blog) | [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) |
| **Platform as a product** | Platform teams should include product managers, gather feedback, avoid top-down mandates | [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) |

### How to show product-company culture in an interview
- **Customer obsession:** start answers from the developer's problem and the outcome metric, not the tool. Example: "New services took two weeks; I measured the steps, built a template, and got it to one day."
- **Writing culture:** mention RFCs, design docs, and PR-FAQ-style thinking: write the announcement and FAQ before building to test whether the value is clear.
- **Ownership:** "you build it, you run it": developers own their services' operations; the platform provides tooling, SLOs for the platform itself, and support, not a ticket queue.
- **Small, autonomous teams with clear interfaces:** platform as X-as-a-Service (Team Topologies), with collaboration only when discovering new capabilities.
- **Metrics and honesty:** use adoption, NPS, DORA, and onboarding time; admit when something failed and what you changed.
- **Operate the platform like production:** SLOs for the platform (provisioning success rate, CI queue time, portal availability), on-call, incident reviews that are blameless, and public status updates.
- **Influence over authority:** pilots, champions, RFCs, and clear migration help.

### Sample question set (product-company style)
- "Tell me about a platform capability you built that nobody adopted. What did you learn?"
- "How do you decide what the platform team will not build?"
- "Your platform has an outage that stops all deploys. Walk me through the response and what you change afterwards."
- "How do you get 50 teams to move off a legacy system without a mandate?"
- "How do you measure whether the platform is worth its cost?"
