# 7. Hybrid Connectivity – Cloud VPN and Cloud Interconnect

## Main Service – Cloud VPN (HA VPN)
Cloud VPN connects on-prem, other clouds or other VPCs to a GCP VPC over **IPsec (IKEv1/IKEv2) tunnels across the public internet**. Traffic is encrypted, and each tunnel carries **up to ~3 Gbps**. **HA VPN** is the production option: a regional gateway with **two interfaces and two public IPs**, giving a **99.99% SLA** when both interfaces are connected to a redundant peer. Routing is **dynamic through BGP with Cloud Router**.

## Main Service – Cloud Interconnect
Cloud Interconnect provides **private, high-bandwidth, low-latency physical connectivity** between on-prem and Google's network. It **bypasses the public internet**, gives consistent latency, and **lowers egress pricing**. **Dedicated Interconnect** is a direct physical 10/100 Gbps link at a colocation facility. **Partner Interconnect** goes through a service provider (50 Mbps–50 Gbps). In both cases, traffic reaches VPCs through **VLAN attachments with BGP on Cloud Router**.

---

## Entities and Sub-Entities – Cloud VPN

### 1. HA VPN Gateway
- A regional Google-managed gateway with **two interfaces (0 and 1)**, each with its own automatically assigned external IP. Supports IPv4 and dual-stack.
- You get the **99.99% SLA** only with **two tunnels, one from each interface**, to a peer gateway that is itself redundant (2 devices, or 1 device with 2 IPs).

### 2. Classic VPN (Legacy)
- A single-interface gateway with **99.9% SLA**. It supports **static/policy-based routing**. **Deprecated** for most uses, so migrate to HA VPN.

### 3. Peer VPN Gateway (External VPN Gateway)
- A GCP resource that **represents the on-prem/other-cloud VPN device**, with 1, 2 or 4 interfaces (public IPs). It defines the **redundancy type** (`SINGLE_IP_INTERNALLY_REDUNDANT`, `TWO_IPS_REDUNDANCY`, `FOUR_IPS_REDUNDANCY`).
- For **GCP-to-GCP** VPN (VPC to VPC), you point to another HA VPN gateway directly. No external gateway resource is needed.

### 4. VPN Tunnel
- An IPsec tunnel between one HA VPN interface and one peer interface, defined by the **IKE version, shared secret (PSK) and Cloud Router**. Throughput is about **3 Gbps per tunnel** (packet-size dependent).
- **Scale throughput** by adding more tunnel pairs. **ECMP** spreads traffic across tunnels with equal BGP priority.

### 5. Cloud Router and BGP Session (for VPN)
- Each tunnel needs a **BGP session** on a regional Cloud Router with link-local IPs (`169.254.x.x/30`) and peer ASNs.
- **Active/Active** (equal MED, ECMP, more throughput) or **Active/Passive** (different MED values, predictable path). Enable **BFD** for faster failover.

### 6. HA VPN over Cloud Interconnect
- Runs IPsec tunnels **over encrypted VLAN attachments** on Interconnect. You get **private connectivity + encryption** for compliance (PCI/HIPAA), since Interconnect alone is not encrypted at L3.

---

## Entities and Sub-Entities – Cloud Interconnect

### 7. Dedicated Interconnect
- A **physical cross-connect** at a Google colocation facility between your router and Google's edge. Circuits are **10 Gbps or 100 Gbps**, and you can bundle up to 8×10G or 2×100G (LACP).
- You need a presence in a supported colo facility. Provisioning: order → get **LOA-CFA** → colo provider runs the cross-connect → Google tests the link → you create VLAN attachments.

### 8. Partner Interconnect
- Connectivity through a **supported service provider** (Equinix, Megaport, Tata, Airtel…) when you are not in a Google colo or need less than 10 Gbps. Capacity ranges from **50 Mbps to 50 Gbps** per attachment.
- **Layer 2 partner**: you set up BGP with Cloud Router yourself. **Layer 3 partner**: the provider runs BGP for you.
- Provisioning: create the VLAN attachment in GCP → get a **pairing key** → give it to the partner → the partner provisions it → you **activate** the attachment.

### 9. Cross-Cloud Interconnect
- A Google-managed **dedicated physical link from GCP to another cloud** (AWS, Azure, OCI, Alibaba) at 10/100 Gbps. Used for **multicloud** without running your own colo routers.

### 10. Interconnect Connection (Port)
- The physical link resource (Dedicated). It carries **link type, capacity, location, MACsec config** and operational/light-level status.
- **MACsec**: L2 encryption on Dedicated Interconnect links (10/100G), which gives line-rate encryption without IPsec overhead.

### 11. VLAN Attachment (InterconnectAttachment)
- A logical **802.1Q VLAN** on an Interconnect connection that binds the link to a **Cloud Router in a specific region/VPC**. This is how traffic actually reaches a VPC.
- Capacity is selectable (50 Mbps–50 Gbps). It has **edge availability domain** settings (zone1/zone2) and an MTU (1440/1500/8896).
- **Encryption: NONE or IPSEC** (for HA VPN over Interconnect).

### 12. Edge Availability Domains and Topology (SLA)
- Each metro has **two edge availability domains (zone1/zone2)** with separate maintenance windows, so connections must land in both for redundancy.
- **99.9% SLA**: 2 connections in **one metro**, one in each edge domain. **99.99% SLA**: **4 connections across 2 metros** (2 per metro), with **Cloud Routers in 2 regions** and **global dynamic routing**.

### 13. Network Connectivity Center (NCC)
- A **hub-and-spoke** orchestration service. Spokes can be **VLAN attachments, HA VPN tunnels, Router appliances (SD-WAN/NVA), or VPCs**.
- Enables **site-to-site data transfer over Google's backbone** (branch A ↔ branch B through Google) and **transitive VPC connectivity** that VPC peering cannot provide.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an HA VPN to on-prem from the Console? Step by step.**
**A:** ☰ **Network Connectivity → VPN** → **+ CREATE VPN CONNECTION** → **High-availability (HA) VPN** → **CONTINUE**. **Create Cloud HA VPN gateway**: Name, **Network**, **Region** → **CREATE & CONTINUE** (notes the 2 interface IPs). **Peer VPN gateway**: **On-prem or Non Google Cloud** → **CREATE NEW PEER VPN GATEWAY** (enter the 2 on-prem public IPs) → **High availability: Create a pair of VPN tunnels** → **Cloud Router: Create new** (ASN) → set the IKE version and **pre-shared key** per tunnel → **CREATE & CONTINUE**. **Configure BGP sessions** for each tunnel (peer ASN, link-local IPs, enable BFD) → **SAVE BGP CONFIGURATION**. Configure the on-prem router with the same parameters and confirm the tunnels show **Established** and BGP shows **BGP established**.

**Q2. How do you choose between HA VPN, Partner Interconnect and Dedicated Interconnect?**
**A:** **HA VPN**: fast setup (minutes), encrypted, up to ~3 Gbps per tunnel, internet latency and jitter. Use it for low/medium bandwidth, DR backup or bootstrap. **Partner Interconnect**: no colo presence needed, 50 Mbps–50 Gbps, private, SLA depends on the topology. **Dedicated Interconnect**: 10/100 Gbps, lowest latency, **cheapest egress at scale**, needs colo presence and weeks to provision. Product-company pattern: **Interconnect as primary + HA VPN as backup**, with BGP MED preferring Interconnect.

**Q3. How do you create a Partner Interconnect VLAN attachment from the Console?**
**A:** ☰ **Network Connectivity → Interconnect** → **+ CREATE VLAN ATTACHMENTS** → **Partner Interconnect connection** → **CONTINUE** → **I already have a service provider** → **Redundancy: Redundant (2 attachments)** → select the **Network**, **Region**, **Cloud Router** (create it with ASN **16550** for partner attachments) → Name the attachments → **CREATE**. Copy the **pairing keys** and submit them on the partner portal. After the partner provisions, return and click **ACTIVATE**. For L2 partners, configure the BGP sessions yourself.

**Q4. Design hybrid connectivity with a 99.99% SLA for a product company's core platform.**
**A:** Use **Dedicated Interconnect with 4 connections across 2 metros** (e.g., Mumbai + Delhi), **2 per metro in different edge availability domains**. Put VLAN attachments on **Cloud Routers in 2 regions**, set the VPC to **global dynamic routing**, and enable **BFD** on all sessions. Configure on-prem routers in pairs, with diverse carriers and power. Add **HA VPN as a tertiary backup** with a higher MED. Use Shared VPC host as the hub, plus NCC for branch connectivity. Validate with **failover drills** and monitor every BGP session.

**Q5. HA VPN tunnels are up, but traffic doesn't flow. How do you troubleshoot?**
**A:** 1) Check the **BGP session state** on the Cloud Router (☰ Cloud Routers → router → **BGP sessions**). Tunnels can be up while BGP is down (ASN/IP mismatch). 2) Check **learned routes and advertised routes**: is on-prem advertising its prefixes, and is GCP advertising the subnets? 3) Check **VPC firewall rules** for on-prem source ranges (implied deny ingress) and **on-prem ACLs**. 4) Check **asymmetric routing** and overlapping CIDRs. 5) Run **Connectivity Tests** from a VM to the on-prem IP. 6) Look at the VPN logs for IKE/negotiation errors (cipher/PSK mismatch).

**Q6. How do you get more than 3 Gbps over VPN?**
**A:** Each tunnel tops out at roughly 3 Gbps, so **add more tunnels** (more HA VPN gateways or interface pairs) with **equal-priority BGP routes**, and **ECMP** balances flows across them. Note that **a single flow cannot exceed one tunnel**, because of 5-tuple hashing. On-prem must also support ECMP across multiple tunnels. For sustained 10 Gbps+, **move to Interconnect** (better cost, latency and consistency) and keep VPN as the encrypted backup.

**Q7. Interconnect traffic must be encrypted for compliance. What are your options?**
**A:** 1) **MACsec** on Dedicated Interconnect: L2 line-rate encryption between your router and Google's edge (best performance). 2) **HA VPN over Cloud Interconnect**: IPsec tunnels over **encrypted VLAN attachments** (`encryption=IPSEC`), which works with Partner Interconnect too, at about 3 Gbps per tunnel. 3) **Application-level TLS/mTLS**. Choose MACsec for high bandwidth with Dedicated, and HA VPN over Interconnect for Partner or end-to-end IPsec requirements.

**Q8. How do you make sure traffic prefers Interconnect over VPN, and fails over automatically?**
**A:** Use **BGP attributes**. On GCP, set a **lower advertised route priority (MED)** on the Interconnect BGP sessions (e.g., 100) and a higher one on VPN (e.g., 1000). On-prem, prefer Interconnect-learned routes with **local preference** (or use AS-path prepending on VPN). With **BFD**, an Interconnect failure is detected in under a second and BGP withdraws its routes, so traffic **shifts to VPN automatically**. Test it during maintenance windows and alert on BGP session flaps.

**Q9. How do you connect multiple branch offices and VPCs transitively?**
**A:** Use **Network Connectivity Center (NCC)**. Create a **hub** and add **spokes**: VLAN attachments or HA VPN tunnels per site, **Router appliance** spokes for SD-WAN NVAs, and **VPC spokes** for VPCs. Enable **site-to-site data transfer** so branches talk through Google's backbone. VPC spokes give **transitive connectivity** (VPC peering cannot). Export filters control which prefixes are shared. This replaces complicated full-mesh VPN or peering designs.

**Q10. How do you monitor hybrid connectivity health as an SRE?**
**A:** Key metrics: **`vpn.googleapis.com/tunnel_established`**, **Cloud Router `bgp/session_up`**, `router/best_received_routes_count` (alert on sudden drops or spikes, which indicate a route leak), **Interconnect `link/operational`, `rx/tx_light_level`**, attachment capacity utilization (alert at 70–80%), and packet drops. Build a **hybrid dashboard** and page on-call when a BGP session goes down. Run **synthetic probes** (uptime checks/Connectivity Tests) to on-prem endpoints, and **subscribe to Interconnect maintenance notifications** for planned events.
