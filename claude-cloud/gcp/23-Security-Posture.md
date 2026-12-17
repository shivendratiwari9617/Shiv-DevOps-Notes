# 23. Security Posture – VPC Service Controls, Security Command Center, Binary Authorization, IAP

> Four services that together form GCP's **defense-in-depth** posture: **data exfiltration protection (VPC-SC)**, **threat and posture management (SCC)**, **software supply chain enforcement (Binary Authorization)** and **zero-trust access (IAP)**.

---

## A. VPC Service Controls (VPC-SC)

### Main Service – VPC Service Controls
VPC-SC creates **security perimeters around Google-managed services** (GCS, BigQuery, Pub/Sub, Secret Manager, Cloud SQL Admin and others) at the **API layer**. Requests that **cross the perimeter boundary are blocked, even with valid IAM credentials**. This **mitigates data exfiltration** from stolen credentials, insider threats and misconfigured IAM (e.g., copying a BigQuery table to an attacker's project). It **complements IAM**: IAM controls *who*, and VPC-SC controls *from where and to where* data can move.

### Entities and Sub-Entities
- **Access Policy**: an **org-level container** (one per org, plus optional **scoped policies** per folder/project for delegated admin) holding all perimeters and access levels. Managed through **Access Context Manager**.
- **Service Perimeter (Regular)**: a set of **projects (or VPC networks)** + **restricted services**. API calls to restricted services are allowed only **within the perimeter**. Cross-perimeter calls are denied with `VPC_SERVICE_CONTROLS` errors.
- **Restricted services**: the list of APIs protected by the perimeter (e.g., `storage.googleapis.com`, `bigquery.googleapis.com`). Best practice: **restrict all supported services**.
- **VPC accessible services**: limits **which APIs can be called from VPC networks inside** the perimeter (e.g., only restricted services), which stops VMs from reaching unprotected APIs.
- **Access Levels**: **context-based conditions** (source **IP ranges**, **device policy** (BeyondCorp), **user identity**, **region**) that **allow ingress from outside** the perimeter, e.g. the corporate network IP range for console/BQ access.
- **Ingress rules**: fine-grained **allow rules for calls coming into** the perimeter: `from` (identities, sources: access levels/projects) → `to` (projects, services, **methods**).
- **Egress rules**: fine-grained **allow rules for calls leaving** the perimeter, e.g. allow a specific SA to write to a partner's GCS bucket in project X only.
- **Perimeter bridge**: connects two perimeters so they can share data (legacy). **Ingress/egress rules are now preferred** for least privilege.
- **Dry-run mode**: a **dry-run perimeter config** logs **would-be violations without blocking**. **Mandatory before enforcing**, to find legitimate traffic that would break.
- **Restricted VIP (`restricted.googleapis.com`, `199.36.153.4/30`)**: a DNS/route setup so on-prem/VPC clients reach **only VPC-SC-supported APIs** through a private path.
- **Violation analyzer / troubleshooter**: decodes the **`vpcServiceControlsUniqueId`** from a denial into its exact cause (which perimeter, rule, identity).

---

## B. Security Command Center (SCC)

### Main Service – Security Command Center
SCC is GCP's **centralized security and risk management platform** (CNAPP). It provides **asset inventory, misconfiguration detection (CSPM), vulnerability findings, threat detection, attack path simulation, compliance reporting and toxic-combination analysis** across the org. **Standard tier** is free (basic misconfigurations). **Premium/Enterprise tiers** add **Event Threat Detection, Container Threat Detection, VM Threat Detection, attack exposure scores, compliance benchmarks (CIS, PCI, NIST), Security Posture service** and multicloud/SecOps integration.

### Entities and Sub-Entities
- **Assets**: inventory of all GCP resources and IAM policies (from Cloud Asset Inventory), with **security marks** (custom labels for scoping and prioritization).
- **Findings**: records of security issues (misconfigurations, vulnerabilities, threats) with **category, severity, state (ACTIVE/INACTIVE), resource, source, attack exposure score** and **remediation steps**.
- **Sources / built-in services**:
  - **Security Health Analytics (SHA)**: **misconfiguration detectors** (public buckets, open firewalls `0.0.0.0/0:22`, MFA not enforced, SA keys, legacy auth, CMEK missing), plus **custom modules**.
  - **Event Threat Detection (ETD)**: analyzes **Cloud Logging** in near-real time: **IAM anomalous grants, crypto mining, malware domains, data exfiltration from BigQuery/GCS, brute-force SSH, leaked SA key use**.
  - **Container Threat Detection (KTD)**: kernel-level runtime detection in **GKE** nodes: **reverse shells, added binaries executed, malicious scripts**.
  - **VM Threat Detection**: **hypervisor-level** memory scanning for **crypto miners, kernel rootkits** without agents.
  - **Web Security Scanner**: crawls App Engine/GKE/GCE web apps for **XSS, mixed content, outdated libraries**.
  - **Sensitive Data Protection (DLP) discovery**: data profiles that find **PII** in BigQuery/GCS/Cloud SQL and raise findings with the sensitivity level.
- **Attack path simulation and attack exposure score**: model how an attacker could reach **high-value resources**, and prioritize findings by **real exploitability**, not just raw severity.
- **Toxic combinations**: correlate several findings (e.g., public VM + critical CVE + SA with Owner) into **high-priority issues**.
- **Security Posture service**: define **posture** (sets of org policies + SHA detectors, from predefined templates like CIS/secure-by-default) and **deploy it to org/folder/project**. It **detects drift** from the desired posture.
- **Compliance dashboard**: maps findings to **CIS GCP Benchmark, PCI DSS, NIST 800-53, ISO 27001** controls.
- **Mute rules**: suppress accepted or noisy findings with documented justification. **Notifications/exports**: **Pub/Sub** notification configs (filtered findings → SIEM/SOAR/Slack/auto-remediation), **BigQuery export** and **Google SecOps (Chronicle)** integration.

---

## C. Binary Authorization

### Main Service – Binary Authorization
Binary Authorization is a **deploy-time security control** for **GKE, Cloud Run and GKE Enterprise/Distributed Cloud**. It **only allows container images that meet policy**, typically **signed attestations** proving the image was **built by trusted CI, passed vulnerability scanning and was approved**. It enforces **software supply chain integrity (SLSA)** at admission time, blocking unverified, tampered or manually built images, with **breakglass** for emergencies and **continuous validation** of running pods.

### Entities and Sub-Entities
- **Policy**: one per project. It has a **default rule** (`ALWAYS_ALLOW`, `ALWAYS_DENY`, `REQUIRE_ATTESTATION`), **cluster-specific / service-specific rules** (stricter for prod clusters), and **exempt image patterns** (e.g., Google system images `gke.gcr.io/*`).
- **Enforcement mode**: `ENFORCED_BLOCK_AND_AUDIT_LOG` (blocks + logs) or **`DRYRUN_AUDIT_LOG_ONLY`** (logs only, used for safe rollout).
- **Attestor**: an entity that **verifies attestations** for an image digest, backed by **public keys** (**Cloud KMS asymmetric keys** or PKIX/PGP) and a **Container Analysis note**. Examples: `built-by-cloud-build`, `vuln-scan-passed`, `qa-approved`.
- **Attestation**: a **signed statement (occurrence)** on a specific **image digest**, stored in **Artifact Analysis**. It is created by the CI pipeline (Cloud Build can **auto-generate the `built-by-cloud-build` attestation**) or by a signing step using **KMS keys**.
- **Image digest requirement**: policies evaluate **digests (`@sha256:...`)**, not mutable tags, so a tag can't be re-pointed to a malicious image.
- **Breakglass**: the annotation `alpha.image-policy.k8s.io/break-glass: "true"` **bypasses enforcement in emergencies**. It is **always audit-logged** and should alert security.
- **Continuous Validation (CV)**: periodically **checks running pods** against **platform policies** (e.g., attestation still valid, image freshness, trusted directories, vulnerability checks) and **logs violations** for workloads deployed before policy changes.
- **Platform policies (GKE)**: richer check-based policies (**SLSA provenance check, vulnerability check with CVE thresholds, image freshness, trusted image directories, simple signing attestation**) used for CV and enforcement.

---

## D. Identity-Aware Proxy (IAP)

### Main Service – Identity-Aware Proxy
IAP implements **BeyondCorp zero-trust access**: it **authenticates and authorizes every request at the application layer** based on **user identity and context** (device, IP, location) **instead of network location/VPN**. It protects **web apps behind HTTPS load balancers, Cloud Run, App Engine and GKE**, and provides **TCP forwarding for SSH/RDP to private VMs** without public IPs or bastions. Policy is enforced by IAM (`roles/iap.httpsResourceAccessor`, `iap.tunnelResourceAccessor`) and **Access Context Manager access levels**.

### Entities and Sub-Entities
- **IAP for HTTPS resources**: enabled **per backend service** (LB), Cloud Run service or App Engine app. Users authenticate through **Google identity** or **Workforce Identity Federation/external identities (Identity Platform)**, and IAP checks IAM before forwarding.
- **OAuth consent screen / OAuth client**: brand and client configuration for the IAP login flow (Google-managed OAuth client available for internal apps).
- **Signed headers (`x-goog-iap-jwt-assertion`)**: IAP adds a **signed JWT** to each forwarded request. Backends **must verify it** (audience + signature) to stop **IAP bypass** through direct backend access.
- **IAP TCP forwarding**: tunnels **SSH (22)/RDP (3389)/any TCP** from users to **private VMs** through IAP (`gcloud compute ssh --tunnel-through-iap`). Requires a firewall rule allowing **`35.235.240.0/20`** + `roles/iap.tunnelResourceAccessor`.
- **Context-aware access (access levels)**: **IAM conditions with access levels** (corporate IP, **managed/encrypted device** through Endpoint Verification, geography, time) for fine-grained zero trust (e.g., prod admin tools only from corporate-managed devices).
- **Programmatic access**: service accounts/automation call IAP-protected apps with an **OIDC ID token** whose audience is the IAP client ID.
- **IAP audit logs**: every access decision is logged (who, which resource, allowed/denied) for compliance and forensics.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a VPC Service Controls perimeter safely from the Console? Step by step.**
**A:** At org level: ☰ **Security → VPC Service Controls** → select the **access policy** → **+ NEW PERIMETER** → **Perimeter title**, **Perimeter type: Regular** → **Config type: Dry run** (start here!) → **Projects: ADD PROJECTS** (e.g., data-prod, analytics-prod) → **Restricted services: ADD SERVICES** (all supported) → **VPC accessible services: All restricted services** → **Access levels** (corporate IPs) → **Ingress/Egress policies** for known flows → **CREATE PERIMETER**. Analyze **dry-run violation logs** for 2–4 weeks, add the needed ingress/egress rules, then **ENFORCE DRY RUN CONFIG**.

**Q2. After enabling VPC-SC, a CI pipeline fails with `Request is prohibited by organization's policy`. How do you fix it?**
**A:** Take the **`vpcServiceControlsUniqueId`** from the error and open it in the **VPC-SC troubleshooter/violation analyzer** (or query audit logs with `protoPayload.metadata.@type="type.googleapis.com/google.cloud.audit.VpcServiceControlAuditMetadata"`). It shows the **identity, service, method, source and violation type** (e.g., the Cloud Build SA running outside the perimeter is pushing to Artifact Registry inside it). Fix with **least privilege**: an **ingress rule** (from: that SA + source project/access level → to: that project, the Artifact Registry service and specific methods), or bring the CI project / **private pool** into the perimeter. Test in dry-run first.

**Q3. How do you enable SCC Premium and handle findings at scale?**
**A:** ☰ **Security → Security Command Center** → **GET STARTED / Settings** at org level → choose **Premium/Enterprise tier** → enable services (**SHA, ETD, Container/VM Threat Detection, Web Security Scanner**) → grant the SCC service agent its roles → **FINISH**. At scale: set **notification configs** (`severity="CRITICAL" OR "HIGH"` → Pub/Sub → **SOAR/Slack/Jira**), **mute rules** for accepted risk, and **auto-remediation** functions for common issues (public buckets, open firewalls). Assign ownership through **security marks/labels**, set **SLA per severity**, and track the **compliance dashboard** trend. Prioritize by **attack exposure score / toxic combinations**.

**Q4. SCC raises "Event Threat Detection: Cryptomining" on a GKE node. Walk through your incident response.**
**A:** 1) **Triage**: open the finding (resource, IOC domain/IP, process, timeline) and declare an incident. 2) **Contain**: **isolate the workload**, using a NetworkPolicy deny egress, **cordon/drain the node**, scale the deployment to 0 or delete the pod. Take a **disk snapshot** first for forensics. 3) **Investigate**: how did it get in? Check vulnerable images (Artifact Analysis), **exposed dashboards/services**, **leaked credentials**, audit logs for IAM changes, and Container Threat Detection events. 4) **Eradicate**: rotate credentials, patch the image, rebuild the nodes. 5) **Recover and harden**: Binary Authorization, Workload Identity, private nodes, egress controls, Pod Security restricted. 6) **Postmortem**.

**Q5. How do you set up Binary Authorization so only CI-built, scanned images run in prod GKE?**
**A:** 1) In CI (Cloud Build): build → **vulnerability scan** → if it passes, **create an attestation** on the image **digest** signed with a **Cloud KMS asymmetric key** (attestor `vuln-scan-passed`). Cloud Build also produces the **`built-by-cloud-build`** attestation. 2) ☰ **Security → Binary Authorization** → **EDIT POLICY** → **Default rule: Require attestations** → add attestors → **cluster-specific rules** for prod (stricter) → **Exempt images**: Google system images → **Enforcement: Dry-run** first → **SAVE POLICY**. 3) Enable **Binary Authorization on the cluster** (Cluster → **Security → Binary authorization: Enabled**). 4) After clean dry-run logs, switch to **Enforce**, and alert on **breakglass** usage.

**Q6. How do you protect an internal admin web app with IAP from the Console?**
**A:** Put the app behind an **external HTTPS LB** (or use Cloud Run with IAP directly). ☰ **Security → Identity-Aware Proxy** → configure the **OAuth consent screen** (internal) if prompted → in **HTTPS RESOURCES**, find the **backend service** → toggle **IAP ON** → **TURN ON**. Select the resource → **ADD PRINCIPAL** (right panel) → group `admins@company.com` → role **IAP-secured Web App User** → optionally an **IAM condition with an access level** (corporate devices only) → **SAVE**. Lock down backend firewalls to the LB ranges and **verify the `x-goog-iap-jwt-assertion` header** in the app.

**Q7. How do you replace bastion hosts and VPN for SSH access to private VMs?**
**A:** Use **IAP TCP forwarding**: create a firewall rule **allow TCP 22 from `35.235.240.0/20`** to the target VMs (by SA/tag). Grant `roles/iap.tunnelResourceAccessor` (with **access-level conditions**, e.g. a managed device) + `roles/compute.osLogin` to the SRE group. Users run **`gcloud compute ssh VM --tunnel-through-iap`**. VMs need no public IPs and you get no bastion patching. Every session is **IAM-authorized and audit-logged**. Add **PAM (just-in-time)** for `osAdminLogin` and enforce **OS Login with 2FA**.

**Q8. How do you build a defense-in-depth security architecture for a GCP data platform?**
**A:** **Identity**: groups-only IAM, WIF/no SA keys, PAM for admin access, IAP for apps. **Org guardrails**: org policies (no public IP, no SA keys, CMEK required, allowed regions, domain-restricted sharing) deployed as a **Security Posture**. **Network**: private-only, Cloud NAT, NGFW policies, PSC/restricted VIP. **Data**: **VPC-SC perimeter** around data projects, **CMEK (KMS/HSM)**, DLP discovery, BigQuery policy tags. **Supply chain**: Artifact Registry + scanning + **Binary Authorization**. **Detection/response**: **SCC Premium** + audit logs to SIEM, automated remediation, incident runbooks. **Everything as code** with policy checks in CI.

**Q9. What's the difference between IAM, Org Policy, VPC-SC and IAP? Interviewers often ask this.**
**A:** **IAM**: **who** can do **what** on a resource (identity-based authorization). **Org Policy**: **what configurations are allowed** (resource config guardrails, e.g., no public IPs), whatever IAM says. **VPC-SC**: **from where/to where** Google API data can move. It is a **perimeter around APIs** that blocks exfiltration even with valid credentials. **IAP**: **application-layer zero-trust access** for users to *your* apps and VMs (identity + context per request). They are layered: a request must pass **all** applicable controls.

**Q10. How do you continuously enforce and measure security posture across the organization?**
**A:** Define a **Security Posture** (SCC posture service) from templates (secure-by-default, CIS) + custom org policies + SHA custom detectors, and **deploy it to org/folders**. **Drift detection** findings alert on changes. Enforce **policy-as-code in CI** (Terraform vet/Conftest) so issues are caught before deploy. Track metrics: **open critical/high findings, mean time to remediate per severity, compliance % by benchmark, % of projects with CMEK/VPC-SC, SA key count, BinAuthz coverage**. Run **monthly posture reviews** with team owners and **red-team/game days** to validate detections.
