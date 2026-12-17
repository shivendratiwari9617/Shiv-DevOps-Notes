# 3. VPC Networking

## Main Service – Virtual Private Cloud (VPC)
A GCP VPC is a **global**, software-defined network built on Google's Andromeda SDN. **Subnets are regional**, so a single VPC can span all regions without VPN/peering between them. The VPC is the private connectivity, routing and firewall boundary for VMs, GKE, Cloud SQL (private IP), serverless (through connectors/Direct VPC egress) and hybrid links. It is a project-level resource that can be shared across projects through **Shared VPC**.

---

## Entities and Sub-Entities

### 1. VPC Network
- **Auto-mode VPC**: automatically creates one /20 subnet per region from `10.128.0.0/9`. Good for demos, **not for production** (IP overlap, no control).
- **Custom-mode VPC**: you define every subnet and CIDR. This is the **production standard** for IPAM planning and avoiding overlap with on-prem/other clouds.
- **Dynamic Routing Mode**: *Regional* (Cloud Router learns/advertises routes only in its region) or *Global* (routes are shared across all regions). Global is needed for multi-region hybrid setups.
- **MTU**: default 1460, configurable up to 8896 (jumbo frames) for high-throughput workloads.

### 2. Subnets
- A regional IP range (primary CIDR). VM NICs, internal LBs and GKE nodes get IPs from it. It can be **expanded** without downtime but cannot be shrunk.
- **Secondary IP ranges**: extra CIDRs on a subnet, used by **GKE VPC-native (alias IP)** clusters for Pods and Services.
- **Purpose**: `PRIVATE` (normal), `REGIONAL_MANAGED_PROXY` (proxy-only subnet for Envoy-based L7 LBs), `PRIVATE_SERVICE_CONNECT` (PSC NAT subnet).
- **Stack type**: IPv4-only or dual-stack (IPv4 + IPv6, internal ULA or external GUA).
- **Private Google Access (PGA)**: a per-subnet flag that lets VMs **without external IPs** reach Google APIs (GCS, BigQuery, Artifact Registry) over Google's backbone.
- **VPC Flow Logs**: per-subnet, sampled 5-tuple flow records written to Cloud Logging. Used for security forensics, traffic analysis and cost debugging.

### 3. Routes
- **System-generated routes**: a *default route* (`0.0.0.0/0 → default-internet-gateway`) and *subnet routes* (one per subnet CIDR, which cannot be overridden by less specific routes).
- **Custom static routes**: manual next hops (instance, internal LB, VPN tunnel, IP). Used for appliances (NGFW) and forced tunneling.
- **Dynamic routes**: learned over **BGP via Cloud Router** from VPN/Interconnect peers.
- **Route selection**: longest prefix match wins, then priority (lower number wins), then ECMP across equal routes. **Network tags** can scope a route to specific VMs.
- **Policy-based routes**: route by source/destination/protocol (e.g., send all egress through a third-party firewall ILB), evaluated before the normal route table.

### 4. Firewall Rules (VPC firewall rules)
- **Stateful**, distributed L3/L4 rules enforced at each VM's vNIC, not at a central appliance. Return traffic is allowed automatically.
- **Implied rules**: *deny all ingress* and *allow all egress*. They have the lowest priority (65535) and cannot be deleted.
- **Components**: direction (ingress/egress), priority (0–65535, lower wins), action (allow/deny), source/destination (CIDR, **network tag**, **service account**), protocol/port, enforcement status.
- **Target by Service Account vs Network Tag**: service account targets are **more secure**, because changing them needs IAM (`serviceAccountUser`), while any instance admin can edit tags.
- **Firewall Rules Logging**: logs allow/deny hits per rule. Used to validate rules and find shadowed or unused rules (Firewall Insights).

### 5. Network Firewall Policies (Cloud NGFW)
- **Hierarchical firewall policies**: attached at **Org/Folder** level and evaluated **before** VPC rules. Central security uses them for org-wide guardrails, e.g. block known bad CIDRs or always allow health-check ranges.
- **Global / Regional network firewall policies**: one policy attached to many VPCs. Supports **IAM-governed Secure Tags**, **FQDN objects**, **Geo-location**, **Threat Intelligence** lists and **address groups**.
- **`goto_next` action**: hands evaluation down to the next level (folder → VPC policy → VPC rules).
- **Cloud NGFW Enterprise**: adds L7 **intrusion prevention (IPS)** and TLS inspection through Palo Alto–powered firewall endpoints.

### 6. Shared VPC
- **Host project**: owns the VPC, subnets, firewall and routing. Managed centrally by the network/platform team.
- **Service projects**: attached to the host. App teams deploy VMs/GKE into the **shared subnets** but cannot change network config. This gives **centralized network control with decentralized app ownership**.
- **Subnet-level IAM**: grant `roles/compute.networkUser` on *specific subnets* to service project groups/SAs (e.g., the GKE service agent) for isolation.
- **Shared VPC Admin** (`roles/compute.xpnAdmin`): an org/folder-level role that enables host projects and attaches service projects.

### 7. VPC Network Peering
- A private RFC1918 connection between two VPCs (same or different org) over Google's backbone, with **no gateway, no bandwidth bottleneck and no single point of failure**.
- **Non-transitive**: A↔B and B↔C does **not** give A↔C. CIDRs must **not overlap**. Custom routes can be imported/exported optionally.
- Firewall rules are still enforced independently on each side. There are limits per VPC peering group (number of VMs, ILB forwarding rules).

### 8. Private Service Access (PSA)
- A VPC peering to a **Google-managed service producer VPC** (`servicenetworking.googleapis.com`) for Cloud SQL, Memorystore, Filestore and similar. You **allocate a reserved IP range** (e.g., /16) for it.
- Peering is non-transitive, so on-prem or other peered VPCs need **custom route export** to reach these services.

### 9. Private Service Connect (PSC)
- Exposes a service through a **private endpoint IP inside your own VPC**. It needs no peering, works with **overlapping CIDRs** and is unidirectional (consumer → producer).
- **PSC endpoint for Google APIs**: a private IP (e.g., `10.255.255.254`) for `*.googleapis.com`, used with VPC-SC/restricted APIs.
- **PSC for published services**: a producer publishes a **Service Attachment** (behind an ILB) and consumers create **Endpoints** (forwarding rules) or **PSC backends**. Used for SaaS, multi-tenant platforms and cross-org access. It is replacing PSA for newer services like Cloud SQL and AlloyDB.

### 10. IP Addresses
- **Internal IPs**: ephemeral or **static reserved** from a subnet. Use static IPs for ILBs and DNS-referenced services.
- **External IPs**: ephemeral or **static** (regional for VMs/NLBs, **global** for global external LBs/anycast).
- **Network Service Tiers**: **Premium** (traffic enters/leaves at the Google edge closest to the user and rides the global backbone; required for global LB) vs **Standard** (uses the public internet to the region; cheaper; regional only).
- **Alias IP ranges**: give a VM NIC extra IPs from primary/secondary ranges. This is the basis of VPC-native GKE pod IPs.

### 11. Serverless VPC Access and Direct VPC Egress
- **Serverless VPC Access connector**: a managed group of VMs in a /28 subnet that bridges Cloud Run/Functions/App Engine into the VPC.
- **Direct VPC egress** (Cloud Run): Cloud Run instances get IPs directly in a subnet. **No connector VMs**, lower latency, cost scales to zero. This is the preferred option now.

### 12. Network Intelligence Center
- **Connectivity Tests**: a static plus live data-plane analysis of whether packets from A reach B, showing exactly which firewall rule or route blocks them.
- **Firewall Insights / Network Topology / Performance Dashboard / Network Analyzer**: find shadowed rules, visualize traffic and find misconfigurations such as IP exhaustion or bad routes.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a custom-mode VPC with a subnet from the Console? Step by step.**
**A:** ☰ **VPC network → VPC networks** → **+ CREATE VPC NETWORK**. Enter a **Name** (`prod-vpc`) → **Subnet creation mode: Custom** → under **New subnet**, set a Name, **Region** (`asia-south1`), **IP range** (`10.10.0.0/20`). Click **ADD SECONDARY IP RANGE** for GKE pods/services if needed. Set **Private Google Access: On** and **Flow logs: On** → **DONE**. Choose **Dynamic routing mode: Global** → **CREATE**. Firewall rules are added separately (by default, all ingress is denied).

**Q2. How do you create a firewall rule to allow SSH only through IAP?**
**A:** ☰ **VPC network → Firewall** → **+ CREATE FIREWALL RULE**. Name `allow-iap-ssh`, select the **Network**, **Direction: Ingress**, **Action: Allow**, **Targets: Specified service account** (or target tags). **Source IPv4 ranges: `35.235.240.0/20`** (the IAP range) → **Protocols and ports: TCP 22** → **CREATE**. Then users connect with `gcloud compute ssh vm --tunnel-through-iap` and need `roles/iap.tunnelResourceAccessor`. No public IPs and no bastion hosts are required.

**Q3. Design the network for a product company with 50+ teams, prod/non-prod and on-prem connectivity.**
**A:** Use a **hub-and-spoke model with Shared VPC**: separate host projects for `prod` and `nonprod` (environment isolation), each with custom-mode VPCs and **non-overlapping CIDRs from a central IPAM plan**. Service projects per team are attached to the host, with **subnet-level `networkUser`** IAM. Hybrid: **HA VPN / Interconnect** from the hub with **Cloud Router global routing**. Use **hierarchical firewall policies** for org guardrails, **Cloud NAT** for egress, **PSC** for Google APIs and managed services, and **VPC-SC** around sensitive data. Everything is in Terraform.

**Q4. Shared VPC vs VPC Peering – when do you use which?**
**A:** **Shared VPC** = one network, many projects, *within one org*, with central control. It is the default for internal team isolation. **Peering** = connecting *separate* networks (different orgs, M&A, partner, PSA). It is non-transitive and needs non-overlapping CIDRs. For many-to-many or transitive needs, use **Network Connectivity Center (NCC)** with VPC spokes. To expose a single service across orgs or with overlapping IPs, use **PSC**.

**Q5. How do you set up Shared VPC from the Console?**
**A:** As a Shared VPC Admin: ☰ **VPC network → Shared VPC** (in the host project) → **SET UP SHARED VPC** → **SAVE & CONTINUE** to enable it as a host. Select **Individual subnets** (preferred) or all subnets → **ATTACH PROJECTS** → choose service projects. Under **Kubernetes Engine access**, enable it for GKE → choose the users/groups to grant `Compute Network User` → **SAVE**. For GKE, also grant the service project's GKE service agent `Host Service Agent User` on the host.

**Q6. A VM cannot reach another VM in the same VPC. How do you troubleshoot?**
**A:** 1) Run **Network Intelligence Center → Connectivity Tests → + CREATE CONNECTIVITY TEST** with source VM, destination IP/port and protocol. It shows the exact blocking firewall rule or route. 2) Check that an ingress **firewall rule** on the destination allows the source (remember implied deny ingress) and check hierarchical policies. 3) Check the OS firewall (iptables/Windows FW) and that the service is listening (`ss -tlnp`). 4) Turn on **Firewall Rules Logging** and VPC Flow Logs to confirm drops.

**Q7. VMs without external IPs need to reach GCS and the internet. How?**
**A:** For **Google APIs**: enable **Private Google Access** on the subnet. For VPC-SC, use `restricted.googleapis.com` (199.36.153.4/30) or a **PSC endpoint** plus a Cloud DNS private zone for `*.googleapis.com`. For the **internet** (package repos, third-party APIs): use **Cloud NAT** on a Cloud Router in that region. Enforce `compute.vmExternalIpAccess` to block public IPs entirely. This is the standard zero-public-IP posture.

**Q8. Your GKE cluster is running out of IP addresses. What do you do?**
**A:** Pod IPs come from the **secondary range**. Each node reserves a /24 by default (110 pods). Fixes: 1) **Add an additional pod range** to the cluster/new node pool (discontiguous multi-pod CIDR) without recreating anything. 2) Lower **max-pods-per-node** (e.g., 32 → /26 per node). 3) **Expand the primary subnet** for node IPs. 4) Use **Class E (240.0.0.0/4) or non-RFC1918** ranges for pods. Prevention: plan the IPAM upfront with Pods /14–/16 per cluster.

**Q9. How do you privately connect a SaaS/producer service to consumer VPCs with overlapping CIDRs?**
**A:** Use **Private Service Connect**. The producer puts the service behind an **internal LB** and creates a **Service Attachment** with a PSC NAT subnet and an accept list of consumer projects. The consumer goes to ☰ **Network services → Private Service Connect → CONNECTED ENDPOINTS → + CONNECT ENDPOINT**, chooses **Published service**, pastes the attachment URI and picks a subnet/IP → **ADD ENDPOINT**. Traffic is consumer-initiated only, with no peering, no route exchange and overlapping IPs are fine.

**Q10. How do you secure and govern firewall rules at scale?**
**A:** Use **hierarchical firewall policies** at the org/folder level for non-negotiables: allow health checks/IAP, block bad CIDRs, deny 0.0.0.0/0 on SSH/RDP. Use **global network firewall policies with Secure Tags** (IAM-controlled) instead of network tags. Write rules in Terraform with PR review and Conftest checks (no `0.0.0.0/0` ingress). Use **Firewall Insights** to remove shadowed or unused rules and **rule logging** for audits. Enable **Cloud NGFW Enterprise IPS** for internet-facing segments.
