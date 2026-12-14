# DevOps — Complete Revision Notes (Short Form, Technical)

**Scope:** Section 2 (DevOps) from `High_Demand_Topics_By_Role.md`: Concepts (Core, Growing, Niche), Terms, Actions, Behaviors, Design problems.
**Format per item:** **90-second answer** = *What it means* → *How it works*, then **Interview Q&A**.
All numbers in design problems are *illustrative assumptions*; state your own in an interview.

| Section | Items |
|---|---|
| **Concepts: Core** | C1 CI/CD · C2 Infrastructure as Code (Terraform) · C3 Containers, Docker, Kubernetes · C4 Configuration management · C5 Compliance frameworks and audit evidence |
| **Concepts: Growing** | G1 GitOps · G2 DevSecOps · G3 Deployment strategies and feature flags · G4 Secrets management · G5 Kubernetes autoscaling · G6 DORA metrics · G7 AI assistants and agents in delivery · G8 Serverless |
| **Concepts: Niche** | N1 Supply-chain security · N2 MLOps / LLMOps · N3 Pulumi and OpenTofu · N4 Bazel and remote caching · N5 Policy as code |
| **Terms** | T1 Pipeline as code, artifact, immutable infrastructure, trunk-based development, shift-left · T2 Terraform state, module, plan/apply, drift · T3 Helm, Kustomize, Dockerfile, multi-stage build, registry · T4 Rollback, expand-contract · T5 Deployment frequency, lead time, change failure rate · T6 SAST / DAST |
| **Actions** | A1 Build and maintain pipelines · A2 Cut build/deploy time and flaky tests · A3 Write and review Terraform, manage state · A4 Harden and scan images · A5 Prepare audit evidence |
| **Behaviors** | B1 Automates the repeatable · B2 Collaborates with developers · B3 Small, frequent, reversible changes · B4 Security and quality built in · B5 Treats config and infra like code |
| **Design problems** | D1 CI/CD for hundreds of services · D2 Artifact registry and promotion · D3 Secrets management |

---

# PART 1 — CONCEPTS

## Core

### C1. CI/CD Pipelines and Release Automation

**90-second answer**

*What it means*
- **CI (Continuous Integration):** developers merge small changes often, and every change is automatically built and tested.
- **Continuous Delivery:** every change is kept in a deployable state; release is a (manual) decision. **Continuous Deployment:** every passing change goes to production automatically.
- **Pipeline:** the automated sequence from commit to production.

*How it works*
- **Typical stages:** lint → build → unit tests → static analysis / dependency scan → **package once into an immutable artifact** → integration and end-to-end tests → deploy to staging → verification → promote to production → post-deploy checks and automated rollback.
- **Build once, promote the same artifact** (by digest) through environments; never rebuild per environment.
- **Speed levers:** dependency and layer caching, parallel jobs, test sharding and selection, right-sized runners, fast feedback first (lint and unit tests before slow suites).
- **Tools:** GitHub Actions (YAML workflows, runners, reusable workflows), GitLab CI (`.gitlab-ci.yml`), Jenkins (`Jenkinsfile`, controller and agents, plugin upkeep).
- **Good practice:** pipeline as code, trunk-based development, protected branches, required checks, least-privilege pipeline credentials, flaky-test quarantine, and pipeline metrics (queue time, duration, success rate).

**Interview Q&A**
- **Q: Design a pipeline for a microservice.** Commit triggers lint, build, tests, scan; one immutable image pushed to a registry; deploy to staging with smoke tests; progressive rollout to production gated by SLO metrics; automated rollback.
- **Q: Why build once?** What you tested is exactly what you ship; rebuilding can change dependencies or output and invalidates test evidence.
- **Q: Continuous delivery vs deployment?** Delivery stops at a ready-to-release state with a human or business decision; deployment auto-releases every passing change.

### C2. Infrastructure as Code (Terraform; CloudFormation / CDK)

**90-second answer**

*What it means*
- Defining infrastructure (networks, VMs, databases, IAM) in version-controlled code so it can be reviewed, tested, and reproduced instead of clicked together by hand.

*How it works*
- **Terraform:** declarative HCL; **providers** talk to APIs; **state** maps your code to real resources; `plan` builds a dependency graph and shows the diff; `apply` executes it.
- **State safety:** use a **remote backend with locking** (for example an object-store backend or Terraform Cloud), encrypt it (state can contain secrets), restrict access, and never edit it by hand.
- **Structure:** reusable **modules**; separate state per environment and component to limit **blast radius**; pinned provider and module versions; `import` to adopt existing resources; `prevent_destroy` and `create_before_destroy` lifecycle rules for critical resources.
- **Drift:** real infrastructure diverging from code; detect with scheduled `plan`, and reconcile by code or by reverting the manual change.
- **Workflow:** pull request → automated `plan` posted for review → approval → `apply` by a pipeline identity (Atlantis, Terraform Cloud, CI).
- **CloudFormation:** AWS-native stacks, change sets, drift detection. **CDK:** write infrastructure in a programming language that synthesises to CloudFormation.

**Interview Q&A**
- **Q: Two engineers applied at once and state is corrupted. What now?** Prevention is remote state with locking. Recovery: stop applies, restore the last good state version from backend versioning, run `plan` to see drift, use `import` or `state` commands carefully, and re-apply.
- **Q: How do you structure Terraform for 100+ teams?** Versioned shared modules, a state per team-environment-component, account-per-environment, policy checks in CI, and a pipeline-only apply path.
- **Q: Terraform vs Ansible?** Terraform provisions infrastructure declaratively with state; Ansible configures what runs on it procedurally and idempotently. They complement each other.

### C3. Containers, Docker, and Kubernetes

**90-second answer**

*What it means*
- A **container** is an isolated process packaged with its dependencies. An **image** is its read-only, layered filesystem. **Kubernetes** schedules and runs containers across a cluster and keeps them in the desired state.

*How it works*
- **Isolation:** Linux **namespaces** (what a process sees) plus **cgroups** (how much it can use). Containers share the host kernel.
- **Dockerfile good practice:** multi-stage builds, small base images, non-root user, pinned versions, `.dockerignore`, order layers from least to most frequently changed to use the cache.
- **Kubernetes objects:** Pod; **Deployment** (manages ReplicaSets and rolling updates, defaults `maxSurge` and `maxUnavailable` 25%); Service; Ingress or Gateway; ConfigMap; Secret; PodDisruptionBudget.
- **Probes:** **readiness** gates traffic, **liveness** restarts a stuck container, **startup** protects slow starters. A badly tuned liveness probe causes restart loops and outages.
- **Resources:** **requests** drive scheduling; **memory limit** exceeded → `OOMKilled`; **CPU limit** causes throttling (latency) via CFS quota.
- **Debugging:** `kubectl describe pod`, `logs --previous`, `get events`. Common states: `CrashLoopBackOff` (app crashes; check logs), `ImagePullBackOff` (registry or credentials), `Pending` (insufficient resources, taints, unbound volume), `OOMKilled` (raise memory or fix leak).

**Interview Q&A**
- **Q: A pod is Pending. How do you debug?** `describe pod` events: insufficient CPU/memory, node selectors or taints, unbound PVC, or quota; fix requests, add capacity, or adjust scheduling constraints.
- **Q: Requests vs limits?** Requests are the scheduler's guarantee; limits are the ceiling. CPU limits throttle, memory limits kill.
- **Q: How do you do zero-downtime deploys on Kubernetes?** Rolling update with readiness probes, PDBs, graceful shutdown (handle SIGTERM, `preStop`), and enough surge capacity.

### C4. Configuration Management (Ansible / Chef / Puppet)

**90-second answer**

*What it means*
- Tools that bring servers to a defined state (packages, users, files, services) and keep them there, repeatably.

*How it works*
- **Ansible:** agentless over SSH; YAML **playbooks** of **modules**; an **inventory** of hosts; tasks are **idempotent** (running twice changes nothing the second time).
- **Chef / Puppet:** agent-based **pull** model; agents periodically converge the node to the declared state.
- **Use cases:** OS hardening, patching, application configuration on VM fleets, bootstrapping.
- **Versus immutable infrastructure:** instead of mutating servers, bake images (Packer) and replace instances; fewer snowflake servers and easier rollback. Config management still matters for long-lived or on-prem hosts.
- **Good practice:** version-controlled roles, check/dry-run mode, test with Molecule or similar, keep secrets in a vault, limit blast radius with rolling batches.

**Interview Q&A**
- **Q: What is idempotency and why does it matter?** Re-running yields the same end state without side effects, so runs are safe and repeatable.
- **Q: Ansible vs Terraform?** Terraform creates and changes infrastructure resources; Ansible configures software on hosts. Use Terraform to create the VM and Ansible (or an image build) to configure it.
- **Q: When prefer immutable images?** When you can replace instances quickly: cloud autoscaling, containers; it removes drift and simplifies rollback.

### C5. Compliance Frameworks and Audit Evidence (SOC 2, FedRAMP, PCI)

**90-second answer**

*What it means*
- Standards that auditors use to verify your controls. **SOC 2:** trust criteria for security (mandatory), availability, confidentiality, processing integrity, privacy; **Type I** = design at a point in time, **Type II** = operating effectiveness over a period. **PCI DSS:** protects cardholder data. **FedRAMP:** US federal cloud authorisation based on NIST 800-53 controls. **ISO 27001:** an information-security management system.

*How it works*
- DevOps owns many controls: **access control** (least privilege, MFA, access reviews), **change management** (pull-request approvals, CI logs, ticket links), **logging and retention**, **vulnerability and patch management** with SLAs, **backup and DR tests**, **separation of duties**, and **encryption**.
- **Evidence** must be repeatable: automated exports (access lists, CI run history, approval records, scan results, backup test logs) beat screenshots. Automation tools collect continuous evidence.
- Design pipelines so the audit trail is a by-product: required reviews, signed commits or artifacts, immutable logs.

**Interview Q&A**
- **Q: How does a pipeline satisfy change-management controls?** Protected branches, mandatory reviews, linked tickets, automated tests, logged approvals and deployments, and restricted production credentials.
- **Q: SOC 2 Type I vs Type II?** Type I checks that controls are designed correctly at one date; Type II tests that they operated effectively over a period.
- **Q: How do you reduce audit effort?** Automate evidence collection and keep controls enforced in code, so evidence exists continuously.

---

## Growing

### G1. GitOps (ArgoCD / Flux)

**90-second answer**

*What it means*
- Git is the single source of truth for desired system state, and an agent continuously makes the cluster match it.

*How it works*
- A controller in the cluster (**Argo CD** or **Flux**) **pulls** manifests (Helm, Kustomize, plain YAML) from Git and **reconciles** the cluster; it detects **drift** and can **self-heal**.
- **Changes are pull requests:** review, audit trail, and rollback by `git revert`.
- **Pull vs push:** pull means CI never holds cluster credentials, which reduces risk.
- **Argo CD features:** Application, sync policies (automated, prune, self-heal), ApplicationSet (many clusters or apps from a template), health checks, sync waves and hooks.
- **Repo layout:** separate application source from environment config; promote by PR or image-tag update (Image Updater or a pipeline commit).
- **Secrets:** never plain in Git; use Sealed Secrets, SOPS, or External Secrets Operator.

**Interview Q&A**
- **Q: Why GitOps over `kubectl apply` from CI?** Continuous reconciliation, drift correction, audit via Git, and no cluster credentials in CI.
- **Q: How do you promote a release across environments?** A PR (or automated commit) that updates the version in the next environment's overlay after checks pass.
- **Q: What is the risk of auto-sync with prune?** A wrong commit can delete or overwrite resources quickly; protect with reviews, sync windows, and staged rollouts.

### G2. DevSecOps

**90-second answer**

*What it means*
- Security is built into the delivery pipeline and runs continuously ("shift-left"), instead of a gate at the end.

*How it works*
- **Checks in the pipeline:** secret scanning; **SAST** (code); **SCA** (dependency vulnerabilities); container image scanning (Trivy, Grype); IaC scanning (Checkov, tfsec); **DAST** against a running app; runtime protection.
- **Gates with judgement:** fail on high or critical findings with a fix available; track exceptions with expiry; manage false positives so teams trust the tools.
- **Harden the pipeline itself:** least-privilege tokens, **pin third-party actions by commit SHA**, **OIDC federation** to cloud instead of long-lived keys, ephemeral runners, protected branches, no secrets in logs.
- **Operate:** triage SLAs by severity, dashboards, rescan stored images as new CVEs appear.

**Interview Q&A**
- **Q: A critical CVE hits a base image used by 800 services.** Identify affected images from SBOM or registry scan, patch the base image, rebuild and roll out in priority order (internet-facing first), verify, and add auto-rebuild on base updates.
- **Q: How do you stop security checks slowing developers?** Fast incremental scans, clear fix guidance, severity thresholds, and fixing noisy rules.
- **Q: Where are secrets most often leaked?** Git history, CI logs, container layers, and environment dumps; use scanning, short-lived credentials, and masking.

### G3. Deployment Strategies and Feature Flags

**90-second answer**

*What it means*
- Controlled ways of putting new code in front of users while limiting risk.

*How it works*
- **Rolling:** replace instances gradually; simple; old and new versions coexist.
- **Blue/green:** two full environments, switch traffic at once; instant rollback, double capacity cost.
- **Canary:** send a small percentage (for example 1% → 5% → 25% → 100%) and promote only if metrics (error rate, latency) stay healthy; **automated canary analysis** via Argo Rollouts or Flagger.
- **Shadow (dark) traffic:** mirror requests to the new version without returning its responses.
- **Feature flags** separate **deploy** from **release**: code ships dark and is enabled gradually or killed instantly.
- **Database compatibility:** use **expand-contract** (Terms T4) so old and new versions both work during rollout.
- Always define rollback criteria before deploying.

**Interview Q&A**
- **Q: Canary vs blue/green?** Canary limits exposure gradually and needs good metrics; blue/green gives a clean switch and instant rollback but doubles capacity and exposes all users at cutover.
- **Q: How do you handle schema changes with canaries?** Expand-contract: add compatible schema first, deploy code that handles both, migrate data, then remove the old schema.
- **Q: What makes a good canary metric?** User-facing SLIs (error ratio, latency percentiles) compared against the baseline, with sufficient traffic for significance.

### G4. Secrets Management (Vault, Cloud Secret Managers)

**90-second answer**

*What it means*
- Storing, distributing, rotating, and auditing credentials (passwords, API keys, certificates) securely.

*How it works*
- **Rules:** never in Git, images, or logs; central store (HashiCorp Vault, AWS Secrets Manager, cloud KMS); **least privilege** policies; **audit** every read.
- **Short-lived and dynamic secrets:** Vault issues database credentials with a TTL and revokes them automatically, so a leak expires quickly.
- **Delivery to workloads:** workload identity (Kubernetes service account or cloud IAM role) authenticates; secrets arrive via agent sidecar, CSI driver, or **External Secrets Operator**. Kubernetes `Secret` objects are only base64-encoded, so enable **encryption at rest** and restrict RBAC.
- **Rotation:** automated for static secrets; apps must reload or use dynamic leases.
- **Certificates:** automate issuance and renewal (cert-manager, ACME) and alert on expiry.
- **Leak response:** revoke, rotate, find usage in audit logs, and fix the root cause.

**Interview Q&A**
- **Q: How do you rotate secrets with no downtime?** Support two valid credentials during overlap (or dynamic leases), roll out the new one, then revoke the old.
- **Q: What is the "secret zero" problem?** The first credential needed to fetch other secrets; solve with platform identity (service account tokens, cloud instance identity) rather than a stored secret.
- **Q: Are Kubernetes Secrets secure by default?** No, only base64; enable encryption at rest, tight RBAC, and prefer external secret stores.

### G5. Kubernetes Autoscaling (HPA, KEDA, Karpenter)

**90-second answer**

*What it means*
- Automatically adjusting the number of pods and nodes to match load.

*How it works*
- **HPA (Horizontal Pod Autoscaler):** `desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`. Needs resource **requests** set for CPU-based scaling; supports custom metrics.
- **VPA:** adjusts requests and limits per pod (restarts pods in some modes).
- **KEDA:** event-driven scaling on external signals (queue length, Kafka lag), including **scale to zero**.
- **Cluster Autoscaler:** adds or removes nodes from predefined groups when pods are unschedulable. **Karpenter:** provisions right-sized nodes directly, bin-packs, consolidates underused nodes, and uses spot capacity.
- **Pitfalls:** scale-up lag (node boot, image pull), flapping from bad thresholds (use stabilisation windows), missing PDBs causing disruption on scale-down, and scaling on metrics that lag demand.

**Interview Q&A**
- **Q: HPA is not scaling. What do you check?** Metrics server or adapter, missing CPU requests, target definition, min/max replicas, and whether pods are unschedulable (node capacity).
- **Q: HPA vs KEDA?** HPA fits resource or custom metrics; KEDA is for event-driven workloads and scale-to-zero based on external sources.
- **Q: How do you absorb sudden spikes?** Keep headroom or scheduled pre-scaling, warm images, scale on leading indicators, and rate-limit or queue work.

### G6. DORA Metrics

**90-second answer**

*What it means*
- Research-backed measures of software delivery performance: **throughput** (deployment frequency, lead time for changes) and **stability** (change failure rate, failed-deployment recovery time, formerly MTTR). Recent DORA reports also track deployment rework rate.

*How it works*
- **Measure from systems, not surveys:** deployment events from CI/CD; lead time from first commit to production; change failure from incidents or rollbacks linked to deploys; recovery time from incident records.
- **Use to find constraints**, not to rank people or teams. Goodhart's law: when a measure becomes a target it is gamed (splitting deploys, hiding failures).
- **Read throughput and stability together;** elite performers are fast and stable. Improvement levers: smaller batches, trunk-based development, test automation, fast pipelines, progressive delivery.
- Pair with reliability and developer-experience data.

**Interview Q&A**
- **Q: Deployment frequency is high but change failure rate is rising. What do you do?** Check batch size, test quality, and rollout safety; add canary gates, improve tests, and investigate failures by class.
- **Q: How would you measure lead time?** Timestamp the first commit (or PR open) and the production deployment of the same change, aggregated as a distribution (median and p90).
- **Q: Risks of DORA as a target?** Gaming and unfair comparison; use trends within a team to guide improvement.

### G7. AI Coding Assistants and Agents in Delivery Pipelines

**90-second answer**

*What it means*
- Using AI tools for code review, test generation, failure triage, and change summaries in the delivery process, with controls so they do not add risk.

*How it works*
- **Uses:** PR summaries and review, test and config generation, root-cause hints from failed CI logs, changelogs, scripted refactors.
- **Risks:** insecure or incorrect generated code; **secrets or proprietary code sent to external models**; **prompt injection** via PR text, issues, or logs steering an agent; **hallucinated package names** that attackers can register (supply-chain risk); over-privileged agents.
- **Guardrails:** human review remains required; all existing checks (tests, SAST, SCA) still gate merges; **least-privilege, short-lived tokens**; sandboxed execution; approved providers and data policies; audit logs of agent actions; scoped repository access.
- Surveys (for example DORA 2025) link AI adoption with higher throughput but also with delivery instability, so keep quality gates strong.

**Interview Q&A**
- **Q: How would you let an AI agent open PRs safely?** Scoped bot identity, no direct merge or production access, required reviews and checks, sandboxed runs, and audit logging.
- **Q: What is the biggest pipeline risk of AI-generated code?** Unreviewed changes that pass weak tests, plus supply-chain issues from invented dependencies; strengthen tests and dependency verification.
- **Q: How do you keep secrets out of prompts?** Redaction, secret scanning on inputs, approved tooling, and no credentials in context.

### G8. Serverless (Lambda and Similar)

**90-second answer**

*What it means*
- Running code as functions or managed services where the provider handles servers and scaling, and you pay per use.

*How it works*
- **Model:** event-triggered functions (HTTP, queue, schedule, storage events) scale automatically, including to zero.
- **Constraints:** **cold starts**, execution time limits, concurrency and payload limits, statelessness, and per-invocation cost that can exceed containers at steady high load.
- **Operations:** deploy with IaC (SAM, CDK, Serverless Framework, Terraform); observe with structured logs, traces, and concurrency and throttle metrics; control retries and dead-letter queues; make handlers idempotent.
- **Trade-offs:** less infrastructure to run and fast scaling versus lock-in, debugging difficulty, and limits. Good for spiky, event-driven, or glue workloads.

**Interview Q&A**
- **Q: How do you reduce cold starts?** Smaller packages, lighter runtimes, provisioned concurrency, and avoiding heavy initialisation per invocation.
- **Q: When is serverless a bad fit?** Long-running, latency-critical steady workloads, heavy compute, or when cost at constant load exceeds containers.
- **Q: How do you handle failures in event-driven functions?** Idempotent handlers, retry policies, dead-letter queues, and alarms on error and throttle rates.

---

## Niche

### N1. Software Supply-Chain Security (SBOM, SLSA, Signing)

**90-second answer**

*What it means*
- Protecting everything that goes into and through your build: source, dependencies, build system, and artifacts.

*How it works*
- **SBOM** (software bill of materials, formats SPDX or CycloneDX): inventory of components, used to find affected services when a CVE appears.
- **SLSA** (build track levels): L1 provenance exists; L2 hosted build platform produces signed provenance; L3 hardened, tamper-resistant builds.
- **Signing and verification:** **Cosign / Sigstore** keyless signing uses an OIDC identity and a transparency log; **admission controllers** (Kyverno, Gatekeeper) verify signatures and provenance before a workload runs.
- **Dependency hygiene:** lockfiles and pinning, private mirrors and registries, review of new dependencies, automated updates.
- **Attestations** (in-toto) record how and by whom an artifact was built.

**Interview Q&A**
- **Q: What does an SBOM give you?** Fast answers to "which services contain library X?" during an incident.
- **Q: How do you ensure only trusted images run?** Sign in CI, store provenance, and enforce verification at admission.
- **Q: How do you reduce dependency risk?** Pin and lock versions, use a vetted mirror, scan continuously, and gate new packages.

### N2. MLOps / LLMOps Pipelines

**90-second answer**

*What it means*
- Applying DevOps discipline to machine-learning models and LLM applications: reproducible training, deployment, and monitoring.

*How it works*
- **Pipeline stages:** data validation and versioning → training → evaluation against a threshold → **model registry** → deployment (batch or online serving) → monitoring (latency, errors, data and prediction **drift**, quality) → retraining.
- **Reproducibility:** version data, code, parameters, and environments; track experiments (for example MLflow).
- **CI for ML:** tests on data and model quality, not just code; promotion gated by evaluation results.
- **LLMOps additions:** prompt and template versioning, evaluation sets, guardrails, cost and token tracking, rollout of model or prompt changes like deploys (shadow, canary, rollback).

**Interview Q&A**
- **Q: How is ML CI/CD different from application CI/CD?** Data and models are artifacts too: you test data, evaluate quality gates, and monitor drift after deployment.
- **Q: How do you roll out a new model safely?** Offline evaluation, shadow or canary traffic, compare quality and latency, and automatic rollback.
- **Q: What is model drift?** Production data or behaviour diverges from training data, degrading accuracy; detect with monitoring and trigger retraining.

### N3. Pulumi and OpenTofu

**90-second answer**

*What it means*
- **Pulumi:** infrastructure as code using general-purpose languages (TypeScript, Python, Go). **OpenTofu:** an open-source, Terraform-compatible fork (Linux Foundation project) created after HashiCorp changed Terraform's licence in 2023.

*How it works*
- **Pulumi:** loops, functions, and tests come from the language; state is managed by Pulumi Cloud or a self-hosted backend. Good when teams prefer code abstraction.
- **OpenTofu:** same HCL, providers, and workflows as Terraform; a drop-in choice for teams wanting a community-governed open-source licence.
- **Choice factors:** team skills, ecosystem and module availability, licence stance, hiring, and migration cost. Most job postings still ask for Terraform.

**Interview Q&A**
- **Q: Why might you pick Pulumi?** Real-language abstractions and testing for complex logic.
- **Q: What is OpenTofu?** A Terraform-compatible open-source fork under the Linux Foundation.
- **Q: Would you migrate from Terraform?** Only with a clear reason (licence policy, features); weigh migration risk and tooling support.

### N4. Bazel and Remote Caching

**90-second answer**

*What it means*
- **Bazel** is a build system for large monorepos that makes builds fast and reproducible.

*How it works*
- **Hermetic, declared builds:** every target lists inputs and outputs, so results depend only on declared inputs.
- **Content-addressed caching:** outputs are keyed by a hash of inputs; **remote cache** shares results across developers and CI, so unchanged targets are never rebuilt. **Remote execution** distributes build actions across machines.
- **Incremental and parallel:** only affected targets rebuild; the dependency graph enables parallelism.
- **Costs:** steep learning curve, build-file maintenance, and ecosystem integration effort; worthwhile at large scale.

**Interview Q&A**
- **Q: Why does remote caching speed CI?** Identical inputs yield cached outputs shared across runs, skipping redundant work.
- **Q: What does "hermetic" mean?** Builds depend only on declared inputs, so they are reproducible.
- **Q: When is Bazel overkill?** Small repos where simple caching in a standard CI tool is enough.

### N5. Policy as Code and Compliance as Code

**90-second answer**

*What it means*
- Writing rules (security, cost, compliance) as code that is automatically enforced, instead of manual checklists.

*How it works*
- **Languages and tools:** **OPA / Rego** and Conftest, Kyverno (Kubernetes-native YAML policies), HashiCorp Sentinel, Checkov for IaC.
- **Enforcement points:** pre-commit and CI (reject non-compliant Terraform or manifests), and **admission control** at runtime (block non-compliant pods).
- **Examples:** no public storage buckets, required tags, images only from the approved registry, no privileged containers, signed images only.
- **Compliance as code:** map controls to automated checks and continuous evidence collection.
- **Rollout:** start in audit/warn mode, fix findings, then enforce; provide an exceptions process with expiry.

**Interview Q&A**
- **Q: Where do you enforce policies?** Early in CI for fast feedback and at admission as the runtime backstop.
- **Q: How do you introduce a strict policy without breaking teams?** Audit mode first, publish findings and fixes, set an enforcement date, and allow time-limited exceptions.
- **Q: OPA vs Kyverno?** OPA/Rego is general-purpose and powerful; Kyverno is Kubernetes-focused and easier for YAML-native teams.

---

# PART 2 — TERMS

### T1. Pipeline as Code, Artifact, Immutable Infrastructure, Trunk-Based Development, Shift-Left

**90-second answer**

*What it means*
- **Pipeline as code:** the pipeline is defined in a versioned file in the repo.
- **Artifact:** the built, versioned output of a pipeline (image, package, binary).
- **Immutable infrastructure:** servers or images are never modified after deployment; you replace them.
- **Trunk-based development:** developers integrate small changes into one main branch frequently, with short-lived branches and feature flags.
- **Shift-left:** doing testing, security, and quality checks earlier in the lifecycle.

*How it works*
- Pipeline definitions are reviewed like code, reused through templates, and changed safely.
- Artifacts get **immutable tags and digests**, and the same artifact is promoted across environments.
- Immutable infrastructure removes configuration drift: to change something, build a new image and roll it out; rollback is redeploying the previous image.
- Trunk-based development reduces merge pain and enables CI by keeping changes small; unfinished work hides behind flags.
- Shift-left means running linting, unit tests, and scans on every commit or PR so defects are cheaper to fix.

**Interview Q&A**
- **Q: Why immutable artifacts?** Reproducibility, safe rollback, and confidence that tested equals deployed.
- **Q: Trunk-based vs GitFlow?** Trunk-based supports faster integration and delivery; GitFlow's long-lived branches create merge conflicts and delay feedback.
- **Q: What is a risk of shift-left?** Slow or noisy early checks that developers bypass; keep them fast and relevant.

### T2. Terraform State, Module, Plan/Apply, Drift Detection

**90-second answer**

*What it means*
- **State:** Terraform's record of which real resources correspond to your code.
- **Module:** a reusable group of resources with inputs and outputs.
- **Plan/apply:** `plan` previews changes; `apply` makes them.
- **Drift detection:** noticing when real resources differ from code.

*How it works*
- Terraform compares configuration, state, and the real provider API to compute a plan (create, update, destroy).
- Store state remotely with **locking** and encryption; a lost or corrupted state loses the mapping and can lead to duplicate or orphaned resources.
- Modules enforce standards and cut duplication; pin versions.
- Run scheduled `plan` jobs; non-empty plans on unchanged code signal drift; fix by updating code or reverting the manual change.
- Save the reviewed plan and apply exactly that plan in automation.

**Interview Q&A**
- **Q: Why must state be locked?** Concurrent applies can corrupt state or create conflicting changes.
- **Q: Plan shows resource replacement unexpectedly. What do you check?** Which attribute forces replacement, provider or module version changes, and whether it is safe or needs `moved` blocks or lifecycle rules.
- **Q: How do you detect drift?** Scheduled plans, cloud config-compliance tools, and alerting on non-empty plans.

### T3. Helm, Kustomize, Dockerfile, Multi-Stage Build, Registry

**90-second answer**

*What it means*
- **Helm:** a Kubernetes package manager using templated **charts** with values.
- **Kustomize:** declarative patching of base manifests with overlays, no templates.
- **Dockerfile:** the recipe for building an image.
- **Multi-stage build:** one Dockerfile with several stages, copying only the needed output into a small final image.
- **Registry:** a store for container images and charts.

*How it works*
- Helm renders templates with values into manifests, tracks releases, and supports upgrade and rollback; Kustomize applies patches per environment without templating.
- Multi-stage builds compile in a heavy build stage and copy only the binary into a minimal runtime image, shrinking size and attack surface.
- Registries (ECR, GCR, Harbor, Docker Hub) store images by tag and **digest**; use private registries, scanning, and immutable tags for deployments.

**Interview Q&A**
- **Q: Helm vs Kustomize?** Helm for reusable, parameterised packages and releases; Kustomize for simple environment overlays on plain YAML; many teams combine them.
- **Q: Why multi-stage builds?** Smaller, safer images with no build tools in production.
- **Q: Why deploy by digest rather than `latest`?** A digest identifies exact content, so deployments are reproducible and rollback-safe.

### T4. Rollback, Expand-Contract Database Migration

**90-second answer**

*What it means*
- **Rollback:** returning to the previous known-good version.
- **Expand-contract:** a pattern for changing a database schema in compatible steps so old and new code can run together.

*How it works*
- **Rollback readiness:** keep the previous artifact, make deploys reversible, and test the rollback path; config and data changes also need rollback plans.
- **Expand:** add new columns or tables in a backward-compatible way (nullable, defaults). **Migrate:** deploy code that writes both or reads either; backfill data. **Contract:** after all code uses the new schema, remove the old structure.
- This allows canaries and instant app rollback, because the schema works with both versions. Destructive changes (drop or rename) never ship with the code that needs them.

**Interview Q&A**
- **Q: How do you rename a column with zero downtime?** Add the new column, write to both, backfill, switch reads, stop writing the old column, and finally drop it in a later release.
- **Q: Can every change be rolled back?** No; data-destructive changes cannot, so make them separate, delayed steps and keep backups.
- **Q: Why not run migrations automatically on app start?** Parallel instances may race and long migrations block startup; run them as a controlled, separate step.

### T5. Deployment Frequency, Lead Time, Change Failure Rate

**90-second answer**

*What it means*
- **Deployment frequency:** how often you deploy to production.
- **Lead time for changes:** time from commit to running in production.
- **Change failure rate:** the percentage of deployments that cause a failure needing remediation (rollback, hotfix, incident).

*How it works*
- Compute from pipeline and incident data: `change failure rate = failed deployments / total deployments`; lead time as a median and p90 distribution.
- High frequency and short lead time come from small batches and automation; stability comes from tests, progressive delivery, and fast rollback.
- Use for trend and bottleneck analysis, not for ranking teams.

**Interview Q&A**
- **Q: How do you reduce lead time?** Smaller changes, faster pipelines, fewer manual approvals, parallel tests, and trunk-based development.
- **Q: How do you define a failed deployment?** Pre-agree: causes rollback, hotfix, or user-impacting incident; apply it consistently.
- **Q: What if frequency rises but failures rise too?** Improve test coverage and add canary gates; investigate failure classes.

### T6. SAST and DAST

**90-second answer**

*What it means*
- **SAST (static application security testing):** analyses source code or binaries without running them.
- **DAST (dynamic application security testing):** tests a running application from the outside, like an attacker.

*How it works*
- **SAST** runs early (on commit or PR), finds issues like injection patterns and unsafe functions with code locations, but can produce false positives and cannot see runtime or configuration issues.
- **DAST** runs against a deployed test environment, finds real runtime problems (misconfigured headers, authentication flaws, injection responses), but is slower and gives less precise code locations.
- They complement each other and **SCA** (dependency scanning); **IAST** instruments the app at runtime for both views.

**Interview Q&A**
- **Q: SAST vs DAST?** SAST inspects code early and precisely but can be noisy; DAST tests the running system for real exploitability but later and slower.
- **Q: Where in the pipeline does each belong?** SAST on PR or commit; DAST on the deployed staging environment.
- **Q: How do you handle false positives?** Tune rules, suppress with justification and expiry, and track metrics so developers trust results.

---

# PART 3 — ACTIONS

### A1. Build and Maintain Pipelines

**90-second answer**

*What it means*
- Create CI/CD pipelines for teams and keep them reliable, secure, and easy to use.

*How it works* (steps)
1. **Standardise a template** (reusable workflows or shared library) with build, test, scan, package, deploy stages; teams override only what they need.
2. **Build once, publish an immutable artifact** to the registry with metadata (commit, build ID, provenance).
3. **Deploy through environments** with automated checks and an approval policy per environment.
4. **Secure it:** least-privilege tokens, pinned actions, OIDC to cloud, ephemeral runners, protected branches.
5. **Observe the pipeline:** success rate, duration, queue time, flaky-test rate; alert on pipeline failures and slow queues.
6. **Maintain:** version and canary template changes, update runners and plugins, deprecate old pipelines, document ownership.

**Interview Q&A**
- **Q: How do you roll out a change to a shared pipeline template safely?** Version it, canary on a few repos, monitor failures, then roll forward with a fast rollback.
- **Q: A pipeline is failing for everyone. What do you do?** Check recent template or runner changes, roll back, post status updates, and provide a break-glass deploy path for emergencies.
- **Q: How do you keep pipelines maintainable?** Reusable templates, small scripts, tests for pipeline code, and clear ownership.

### A2. Cut Build/Deploy Time and Flaky Tests

**90-second answer**

*What it means*
- Make feedback fast and reliable so developers trust and use the pipeline.

*How it works* (steps)
1. **Measure first:** break pipeline time into queue, setup, build, test, and deploy; find the critical path.
2. **Speed up:** cache dependencies and layers, parallelise and shard tests, run only affected tests, use larger or closer runners, trim image sizes, skip redundant steps.
3. **Fail fast:** order cheap checks (lint, unit) first.
4. **Attack flakiness:** track failures that pass on retry, **quarantine** flaky tests to a non-blocking job with an owner and deadline, find root causes (timing, shared state, order dependence, external calls), and avoid blanket retries that hide problems.
5. **Report:** pipeline duration percentiles, flaky rate, and developer wait time; set targets (for example PR feedback in under 10 minutes).

**Interview Q&A**
- **Q: How would you cut a 45-minute pipeline?** Profile, parallelise and shard tests, cache dependencies, run impacted tests only, move slow suites off the PR path to post-merge, and scale runners.
- **Q: What do you do with flaky tests?** Detect via retry-pass analysis, quarantine with an owner, fix root cause, and delete tests that provide no value.
- **Q: Is auto-retry acceptable?** As a temporary mitigation with tracking; it must not hide persistent flakiness.

### A3. Write and Review Terraform; Manage State Safely

**90-second answer**

*What it means*
- Author infrastructure code well, review changes for risk, and protect the state that ties code to reality.

*How it works* (steps)
1. **Write:** small modules with clear inputs and outputs, pinned versions, tagging standards, no secrets in code, formatted and validated (`fmt`, `validate`, linters).
2. **Review with the plan:** read the plan output, not just the diff; look for destroys and replacements, IAM and network changes, and blast radius.
3. **Automate:** CI runs `plan` on PR, policy checks (Checkov, OPA), cost estimate; `apply` only from the pipeline after approval.
4. **State safety:** remote encrypted backend with locking and versioning, state split by environment and component, limited access, regular backups, no manual state edits except controlled `state mv` or `import`.
5. **Operate:** drift detection, module version upgrades via PR, and `prevent_destroy` on critical data stores.

**Interview Q&A**
- **Q: What do you look for in a Terraform PR review?** Replacements or destroys, IAM and security group changes, hard-coded values, module and provider version changes, and the blast radius.
- **Q: How do you roll back a bad Terraform apply?** Revert the code and apply again; some resources cannot be reverted (data loss), so protect them and plan carefully.
- **Q: How do you share outputs between stacks?** Remote state data sources or, better, explicit outputs through a parameter store to reduce coupling.

### A4. Harden and Scan Container Images

**90-second answer**

*What it means*
- Make images small, minimal, and free of known vulnerabilities before they run.

*How it works* (steps)
1. **Minimal base:** distroless or slim images; multi-stage builds so no compilers ship.
2. **Run as non-root**, read-only filesystem where possible, drop capabilities, no secrets in layers.
3. **Pin versions** and base image digests; rebuild regularly to pick up patches.
4. **Scan in CI** (Trivy, Grype) and on the registry; fail on high or critical with fixes available; rescan stored images as new CVEs appear.
5. **Generate an SBOM,** **sign the image** (Cosign), and verify at admission.
6. **Enforce runtime policy:** only approved registries, no privileged containers, resource limits.

**Interview Q&A**
- **Q: How do you handle vulnerabilities with no fix available?** Assess exploitability and exposure, mitigate (network policy, remove the component), record a time-limited exception, and track upstream.
- **Q: Why run as non-root?** It limits the damage of a container escape or compromised process.
- **Q: How do you keep base images patched?** Automated rebuilds on base-image updates and scheduled rescans with deployment of rebuilt images.

### A5. Prepare Audit Evidence

**90-second answer**

*What it means*
- Gather proof that controls are in place and working, ideally automatically.

*How it works* (steps)
1. **Map controls to evidence:** for each control (access reviews, change approval, backups, vulnerability patching) define the data source.
2. **Automate collection:** scheduled exports of IAM and access lists, PR approval records, CI deployment logs, scan reports, backup and restore test results, incident and postmortem records.
3. **Store evidence immutably** with timestamps and retention matching the audit period.
4. **Run internal checks** before the audit; fix gaps (for example missing approvals) and document exceptions.
5. **Support the auditor:** provide sampled evidence quickly with clear context; keep a control owner list.

**Interview Q&A**
- **Q: How do you show change-management compliance?** Provide a sample of production changes with linked PR approvals, test results, and deployment logs.
- **Q: What if a control fails during the audit period?** Document it, remediate, show the corrective action and evidence of restored operation.
- **Q: How do you reduce audit burden over time?** Enforce controls in code and collect evidence continuously through automation.

---

# PART 4 — BEHAVIORS

**Story template (STAR+R):** Situation → Task → Action → Result (numbers) → Reflection. Numbers below are *illustrative placeholders*.

### B1. Automates Everything Repeatable ("If It's Manual, Fix It")

**90-second answer**

*What it means*
- You treat repeated manual work as a defect, and you invest in removing it, while being smart about where automation pays off.

*How it works*
- **Notice:** when you do or are asked for the same task a third time, capture it.
- **Evaluate:** time saved per week × people against build and maintenance cost; also error and risk reduction.
- **Automate safely:** idempotent, tested, reviewed, documented, with a dry-run and logs.
- **Share:** put it in a repo, publish a self-service option, and teach others.
- **Story skeleton:** a manual release or environment setup (for example 3 hours of steps) turned into a one-click pipeline (10 minutes), with fewer errors.
- **Anti-patterns:** fragile one-off scripts with no owner; automating a bad process instead of removing it.

**Interview Q&A**
- **Q: Tell me about something you automated.** Describe the task, its cost, your solution, the measured result, and how others adopted it.
- **Q: When do you not automate?** Rare tasks, unstable processes, or when cost exceeds benefit.
- **Q: How do you ensure automation does not cause incidents?** Dry-runs, canary application, limits, approvals for destructive actions, and monitoring.

### B2. Collaborates with Developers and Removes Friction

**90-second answer**

*What it means*
- You work with developers as customers and partners, making the secure, reliable path the easy path.

*How it works*
- **Listen:** talk to teams, watch how they ship, measure pain (wait times, failures).
- **Reduce friction:** templates, clear docs, fast support, good error messages, self-service.
- **Shared ownership:** developers own their service's quality and operations; DevOps provides tooling and guidance, not gatekeeping.
- **Communicate changes early,** provide migration help, and avoid surprise breaking changes.
- **Story skeleton:** developers bypassing a slow approval step; you changed the process (automated checks replacing manual sign-off), restoring compliance and cutting lead time.
- **Anti-patterns:** "throw it over the wall," ticket-only interaction, blaming developers.

**Interview Q&A**
- **Q: A team resists a new process. What do you do?** Find the underlying pain, pilot with willing teams, show measured benefits, and adapt the process.
- **Q: How do you balance control and speed?** Automated guardrails and policy as code instead of manual gates.
- **Q: How do you gather feedback?** Surveys, office hours, embedded rotations, and pipeline and support metrics.

### B3. Small, Frequent, Reversible Changes

**90-second answer**

*What it means*
- You prefer many small changes that are easy to review, test, and undo over large risky releases.

*How it works*
- **Small batches** lower risk per change and make failures easy to locate; large releases hide causes and slow recovery.
- **Reversibility:** feature flags, canaries, expand-contract migrations, tested rollbacks.
- **Practice:** trunk-based development, short-lived branches, incremental refactors, staged rollouts.
- **Evidence:** lower change failure rate and shorter recovery time (DORA research).
- **Story skeleton:** replaced a quarterly big-bang release with weekly then daily deploys; change failure rate dropped and recovery got faster.
- **Anti-patterns:** batching changes "to be safe," irreversible migrations, no rollback plan.

**Interview Q&A**
- **Q: Why are small changes safer?** Smaller blast radius, easier review, faster diagnosis, and simple rollback.
- **Q: How do you make a risky change reversible?** Feature flag, staged rollout, backward-compatible schema, and a rehearsed rollback.
- **Q: How do you move a team from big releases to small ones?** Improve test automation and pipeline speed, add flags, and shrink batch size gradually.

### B4. Security and Quality Built In, Not Bolted On

**90-second answer**

*What it means*
- Security and quality checks are part of everyday development and the pipeline, not a late phase handled by another team.

*How it works*
- **Automate checks early:** tests, linting, scans, and policy as code in CI.
- **Make secure defaults easy:** hardened base images, shared libraries, approved templates.
- **Fast, trustworthy feedback:** tune tools to reduce false positives, give fix guidance.
- **Shared accountability:** developers fix findings; security and DevOps provide tools and expertise; track mean time to remediate.
- **Story skeleton:** introduced dependency and image scanning in CI with sensible thresholds; critical findings reached production fewer times and remediation time fell.
- **Anti-patterns:** end-of-cycle security review, ignoring failing checks, alert floods.

**Interview Q&A**
- **Q: How do you balance security gates with delivery speed?** Fast automated checks, severity thresholds, time-boxed exceptions, and secure paved paths.
- **Q: What if a team repeatedly bypasses checks?** Understand why (noise, slowness), fix the tool or process, and enforce through branch protection and policy.
- **Q: How do you measure success?** Findings caught pre-production, time to remediate, escaped vulnerabilities, and developer satisfaction.

### B5. Treats Config and Infra Like Code (Review, Test, Version)

**90-second answer**

*What it means*
- Configuration and infrastructure get the same engineering rigour as application code.

*How it works*
- **Version control** for everything; changes through pull requests with review.
- **Test:** linting, validation, plan review, policy checks, and where useful integration tests (Terratest, kind clusters).
- **Promote through environments** and roll out gradually; config is a leading cause of outages, so use canaries for config too.
- **Immutable and reproducible:** no manual changes; detect and fix drift.
- **Document and own:** README, owners, changelogs.
- **Story skeleton:** manual production changes caused a drift-related incident; moved to Git-based workflows with plan review and drift detection, eliminating unreviewed changes.
- **Anti-patterns:** console clicks in production, secrets in config files, no review.

**Interview Q&A**
- **Q: Why use PRs for infrastructure?** Review, audit trail, shared knowledge, and the ability to revert.
- **Q: How do you test infrastructure code?** Static checks, plan review, policy tests, and ephemeral integration environments.
- **Q: What do you do about emergency manual changes?** Allow a break-glass path with logging, then reconcile the change back into code promptly.

---

# PART 5 — DESIGN PROBLEMS

Answer order: clarify and SLOs → estimate → design → reliability deep dive → operations → trade-offs.

### D1. CI/CD for Hundreds of Services

**90-second answer**

*What it means*
- Design a delivery platform that lets 300 or more services build, test, and deploy safely and quickly, with consistent security and auditability.

*How it works*
- **Requirements and SLOs (illustrative):** PR feedback under 10 minutes; pipeline queue time p95 under 2 minutes; platform availability 99.9%; deploy to production within minutes of merge; full audit trail.
- **Estimate:** 300 services × about 5 merges/day ≈ 1,500 builds/day, plus PR builds; at 8 minutes each ≈ 200 runner-hours/day average, with peaks several times higher, so use **autoscaled ephemeral runners** (for example on Kubernetes).
- **Architecture:** source control → CI orchestrator → shared **reusable pipeline templates** (golden path) → ephemeral runners with shared build cache → registry (immutable artifacts, provenance) → **GitOps CD** (Argo CD) → environments dev, staging, production. **Promotion** by PR or automated commit, with gates: tests, security scans, and **SLO-based canary analysis**.
- **Security:** OIDC-based cloud access, no long-lived keys, scoped tokens, signed artifacts verified at admission, policy as code.
- **Reliability deep dive:** the pipeline platform is itself a critical service. Failure modes and mitigations: runner exhaustion (autoscaling plus queue SLO alerts); CI outage (a documented **break-glass deploy path** for emergencies); registry outage (replicas and caching proxies); bad shared-template change (version it and canary on a few repos); flaky tests (quarantine); bad deploy (progressive rollout with automatic rollback); supply-chain compromise (pinned dependencies, signed provenance).
- **Operations:** per-team isolation and quotas, ownership metadata, DORA and pipeline dashboards, deprecation process for old pipelines.
- **Trade-offs:** centralised standard pipelines (consistency) vs team-owned pipelines (flexibility); monorepo vs polyrepo; push-based vs GitOps CD.

**Interview Q&A**
- **Q: How do you keep 300 pipelines consistent?** Versioned reusable templates with limited override points, policy checks, and a migration process for template updates.
- **Q: How do you stop a bad deploy from reaching all services at once?** Progressive rollout with canary gates, per-service deployment, wave-based promotion across regions, and automatic rollback.
- **Q: What if the CI system is down during an incident?** A documented break-glass path with approvals and audit, and the ability to deploy a prebuilt artifact directly.

### D2. Artifact Registry and Multi-Environment Promotion

**90-second answer**

*What it means*
- Design the system that stores build outputs (images, packages, charts) and moves the same artifact safely from dev to staging to production.

*How it works*
- **Requirements:** immutable, traceable artifacts; fast, highly available pulls (the registry is a deployment dependency); access control; vulnerability scanning; retention policy.
- **Estimate (illustrative):** 300 services × 20 builds/day × about 100 MB of new unique layers ≈ 600 GB/day naive; layer deduplication cuts this by roughly 80–90% (about 60–120 GB/day); with 30-day retention for non-release builds, a few TB total.
- **Design:** one registry service (Harbor, ECR, Artifactory) with repositories for images, language packages, and Helm charts; **immutable tags plus digests**; CI is the only identity allowed to push.
- **Promotion:** **build once, promote by digest**: either copy or retag between environment repositories, or keep one repository and record promotion in **metadata or signed attestations** (tests passed, scans clean, approvals). Deploy tooling references the digest.
- **Supply chain:** scan on push and rescan continuously; sign images and verify at admission; **pull-through cache or mirror** for upstream registries (protects against upstream outages and malicious updates).
- **Availability:** replicate to multiple regions; regional caches near clusters; pre-pull or cache images on nodes, because a registry outage can block scaling and recovery (new nodes cannot pull).
- **Lifecycle:** retention and garbage collection (keep released versions and anything currently deployed), quotas, and cost tracking.
- **Failure modes:** registry down → cached or mirrored images keep deployments going; accidental deletion → soft delete and backups; tag overwrite → immutability enforced; secrets baked in layers → scanning.
- **Trade-offs:** repository-per-environment (clear separation, copies) vs single repository with promotion metadata (no copies, relies on policy); managed (simple) vs self-hosted (control).

**Interview Q&A**
- **Q: Why promote by digest?** It guarantees the exact bytes tested are the bytes deployed and cannot be changed by retagging.
- **Q: The registry is down during a scale-out. What happens and how do you prevent it?** New nodes cannot pull images; use regional replicas, node-level or in-cluster pull-through caches, and pre-pulled critical images.
- **Q: How do you clean up without deleting something in use?** Retention rules that protect released and currently deployed digests, with a dry-run and soft delete before garbage collection.

### D3. Secrets Management

**90-second answer**

*What it means*
- Design a system that securely stores secrets, delivers them to applications, rotates them, and records every access.

*How it works*
- **Requirements:** no secrets in Git or images; least-privilege access per workload; short-lived credentials where possible; audit trail; high availability; disaster recovery; usable by developers.
- **Architecture:** a central secrets platform such as **Vault**, deployed as a 3–5 node cluster across availability zones (integrated Raft storage, **auto-unseal** with a cloud KMS), behind an internal load balancer.
- **Authentication:** workloads prove identity with **workload identity** (Kubernetes service account token or cloud IAM role), solving the "secret zero" problem; **policies per path** grant minimum access.
- **Secret types:** **dynamic secrets** (database credentials with TTL, cloud credentials) that expire automatically; static secrets rotated on a schedule; **PKI engine** for short-lived certificates.
- **Delivery:** agent sidecar or injector, CSI driver, or **External Secrets Operator** syncing to Kubernetes Secrets (enable encryption at rest). Applications cache secrets and renew leases.
- **Reliability deep dive:** applications must survive a secrets-platform outage; use cached secrets and TTLs longer than expected outages, retries with backoff, and HA deployment. Failure modes: platform down at pod start (cached or retry), sealed after restart (auto-unseal), regional loss (DR replication and Raft snapshots stored off-cluster), leaked credential (revoke by lease or path, rotate, audit), mass rotation causing load (stagger).
- **Operations:** audit logs shipped to a SIEM, access reviews, break-glass procedure, secret-scanning in CI and Git, expiry and renewal alerts, metrics on request latency and lease counts.
- **Trade-offs:** self-hosted Vault (flexibility, operational cost) vs cloud-managed secret manager (simpler, less dynamic-secret capability and portability); sidecar injection (transparent) vs operator sync (simpler, but secrets land in Kubernetes Secrets).

**Interview Q&A**
- **Q: How do you rotate a database password without downtime?** Use dynamic credentials with leases, or support two valid credentials during overlap: create the new one, roll out, then revoke the old.
- **Q: What happens to running apps if Vault is down?** They continue with cached secrets and valid leases; new pods need cached or retry behaviour; this is why HA, TTL sizing, and caching matter.
- **Q: How do you respond to a leaked secret?** Revoke immediately, rotate, check audit logs for use, find the leak source, and add scanning or controls to prevent recurrence.

---

## One-Page Recap

| Item | Remember this |
|---|---|
| C1 CI/CD | Build once, promote the same artifact by digest; fast feedback first; pipeline as code |
| C2 Terraform | State maps code to reality: remote, locked, encrypted; plan review; modules; drift detection |
| C3 Containers / K8s | Namespaces + cgroups; probes; requests vs limits (CPU throttles, memory kills); debug with describe and events |
| C4 Config mgmt | Idempotent; Ansible agentless, Chef/Puppet pull; prefer immutable images where possible |
| C5 Compliance | SOC 2 Type I (design) vs II (operation); automate evidence; pipelines produce the audit trail |
| G1 GitOps | Git as truth; pull-based reconcile; drift self-heal; revert to roll back |
| G2 DevSecOps | Scan early and continuously; fast, trusted gates; harden the pipeline (OIDC, pinned actions) |
| G3 Deployment | Rolling, blue/green, canary with metric gates; flags split deploy from release |
| G4 Secrets | Central, short-lived, audited; workload identity; K8s Secrets are only base64 |
| G5 Autoscaling | `ceil(replicas × current/target)`; KEDA for events; Karpenter for nodes; mind lag and flapping |
| G6 DORA | Throughput + stability together; trends not targets; measure from systems |
| G7 AI in delivery | Human review, least privilege, sandbox, no secrets in prompts; watch hallucinated packages |
| G8 Serverless | Scale to zero, cold starts, limits, idempotent handlers; costly at steady high load |
| N1–N5 | SBOM/SLSA/Cosign; ML pipelines with drift; Pulumi/OpenTofu; Bazel remote cache; OPA/Kyverno in audit-then-enforce |
| T1–T6 | Immutable artifacts; state locking; Helm vs Kustomize; expand-contract; DORA metrics; SAST early, DAST on running app |
| A1–A5 | Template pipelines; measure then speed up and quarantine flakes; review plans; harden and scan images; automate audit evidence |
| B1–B5 | Automate the repeatable; collaborate and remove friction; small reversible changes; built-in security; config as code |
| D1 CI/CD at scale | Autoscaled ephemeral runners, golden templates, GitOps CD, canary gates, break-glass path |
| D2 Registry | Immutable digests, promote by digest, regional replicas and caches, protect in-use artifacts |
| D3 Secrets | HA Vault + workload identity + dynamic secrets, cached delivery, audit, DR |
