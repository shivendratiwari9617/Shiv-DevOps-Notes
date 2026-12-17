# 4. VPC Connectivity (Peering, Transit Gateway, PrivateLink, VPN, Direct Connect)

## Main Service – AWS Network Connectivity Stack
These services connect VPCs to each other, to on-premises data centers and to SaaS or partner networks. **VPC Peering** is a direct 1:1 link, **Transit Gateway (TGW)** is a regional hub-and-spoke router for many networks, **PrivateLink** exposes a single service privately (not whole networks), **Site-to-Site VPN** is IPsec over the internet, and **Direct Connect (DX)** is a dedicated private physical link. Choosing the right one depends on **scale, transitivity, bandwidth, latency, CIDR overlap and cost**.

---

## Entities and Sub-Entities

### 1. VPC Peering
- A **1:1 private connection** between two VPCs (same or different account, same or different region) using the AWS backbone, with no gateway, no bandwidth bottleneck and no hourly cost (data transfer is charged cross-AZ/region).
- **Non-transitive** (A↔B and B↔C does not give A↔C), **no overlapping CIDRs**, and no edge-to-edge routing (a peer can't use the other VPC's NAT, IGW, VPN or DX). You must add **routes in both route tables** and allow traffic in SGs/NACLs.
- Scales poorly (full mesh = N×(N-1)/2 connections), so it suits a few VPCs only.

### 2. Transit Gateway (TGW)
- A **regional, highly available virtual router** that connects thousands of VPCs and on-prem networks in a **hub-and-spoke** model with transitive routing. It supports up to 5,000 attachments, and up to 50 Gbps per VPC attachment (burst).
- It is charged per **attachment-hour + per GB processed**. Share it across accounts with **RAM**, and use one TGW per region (peer them for multi-region).
- **TGW Network Manager** provides a global view of the topology and metrics.

### 3. TGW Attachments
- Types: **VPC** (one subnet per AZ, which is used to place ENIs), **VPN**, **Direct Connect Gateway**, **TGW Peering** (cross-region/cross-account, **static routes only**), and **Connect** (SD-WAN appliances over GRE/BGP).
- The VPC attachment needs a **dedicated small subnet (/28) per AZ** and a route in VPC route tables to the TGW (`10.0.0.0/8 → tgw-xxx`).
- **Appliance mode** keeps both flow directions in the same AZ (symmetric), which is required for a stateful inspection firewall VPC.

### 4. TGW Route Tables, Association and Propagation
- Each attachment is **associated with exactly one** TGW route table (decides how its outgoing traffic is routed) and can **propagate** its CIDR into one or more route tables (decides who can reach it).
- This provides **segmentation**: e.g., a `prod` route table and a `nonprod` route table so that prod and non-prod cannot talk, and a `shared-services` table reachable from both. Use **blackhole routes** to explicitly drop traffic.
- Pattern for centralized egress/inspection: spokes' default route (`0.0.0.0/0`) → inspection/egress VPC attachment (Network Firewall + NAT).

### 5. AWS PrivateLink (Endpoint Services)
- Exposes **one service** (behind an **NLB** or **GWLB**) to other VPCs/accounts as an **interface endpoint** (ENI with private IP) over the AWS network. There is **no routing between the VPCs**, so **overlapping CIDRs are fine**, and traffic is **unidirectional** (consumer → provider).
- Provider settings: **Endpoint service**, **allowed principals** (account/role allow-list), **acceptance required** toggle, private DNS name. Consumers pay hourly and per GB.
- Use cases: SaaS/B2B APIs, shared platform services (e.g., internal auth service), and **access to AWS services** (as covered in note #3).

### 6. Site-to-Site VPN
- Encrypted **IPsec** tunnels over the public internet between a **Customer Gateway (CGW)** (your on-prem router/firewall) and an AWS **Virtual Private Gateway (VGW)** (one VPC) or **Transit Gateway** (many VPCs).
- Each VPN connection has **2 tunnels** (in different AZs) for HA, up to **1.25 Gbps per tunnel**. TGW supports **ECMP** across multiple VPN connections to scale throughput. Routing is **BGP (dynamic, preferred)** or static.
- **Accelerated VPN** (via Global Accelerator, TGW only) improves performance. **Private IP VPN** runs over Direct Connect. VPN is the quick start and the backup path for DX.

### 7. AWS Client VPN
- A managed **OpenVPN-based remote-access VPN** for engineers. It authenticates with **Active Directory, SAML (federated) or mutual certificates**, and uses **authorization rules** and **split-tunnel** setting to control access.
- Charged per endpoint association-hour and per connection-hour. Modern setups often replace it with **SSM Session Manager / Verified Access / Tailscale-like ZTNA** for private access.

### 8. AWS Direct Connect (DX)
- A **dedicated private network connection** from your data center/colo to AWS through a **DX location**. It offers consistent low latency, high bandwidth and lower egress data-transfer cost than internet.
- **Dedicated connection** (1/10/100 Gbps, a physical port in your name) or **Hosted connection** (50 Mbps–25 Gbps, provided by a partner). It is **not encrypted by default** (use **MACsec** on dedicated ports or an IPsec VPN over DX).
- Provisioning takes **days to weeks** (LOA-CFA, cross-connect at the colo), so plan ahead.

### 9. Virtual Interfaces (VIFs) and DX Gateway
- **Private VIF** → a VPC via VGW/DX Gateway. **Transit VIF** → one or more TGWs via a **Direct Connect Gateway**. **Public VIF** → AWS public endpoints (S3, etc.) with public IPs. Each VIF uses a **VLAN** and a **BGP session**.
- **Direct Connect Gateway** is a global resource that links a VIF to VPCs/TGWs in **any region** (except China). BGP attributes (**AS-path prepend, local-pref, communities**) control path preference.
- **LAG** (link aggregation) bundles up to 4 ports, and **BFD** speeds up failover.

### 10. DX Resiliency Models
- **Development**: 1 connection, 1 location (no resiliency). **High resiliency**: 2 connections at 2 locations. **Maximum resiliency**: 4 connections across 2 locations, each location with 2 devices. Always add **Site-to-Site VPN as backup**.
- Failover design: DX primary (higher local-pref) + VPN secondary, with BGP and BFD. Test failover regularly.

### 11. AWS Cloud WAN
- A managed **global network** that builds on TGW with a **core network policy** (JSON): segments, attachments, tags and routing policies across regions. It simplifies large multi-region and SD-WAN topologies compared with manually peering TGWs.

### 12. VPC Lattice
- An **application-layer (L7) service networking** layer. It connects services across VPCs/accounts (EC2, EKS, Lambda) using **service networks, services, listeners, target groups and auth policies (IAM)** without managing routing, peering or overlapping-CIDR issues.
- It sits above routing. Use it for service-to-service communication with IAM-based authorization and observability, and use TGW for general network connectivity.

### 13. Connectivity Observability and Troubleshooting
- **VPC Flow Logs** (also on TGW attachments), **TGW Network Manager**, **CloudWatch metrics** for VPN tunnel state (`TunnelState`) and DX (`ConnectionState`, `ConnectionBpsEgress`), and **Reachability Analyzer** (supports TGW/peering paths).
- **Hybrid DNS** with Route 53 Resolver inbound/outbound endpoints is part of any connectivity design (note #6).

---

## Interview Questions – Product-Company Mindset

**Q1. When do you choose VPC Peering, Transit Gateway or PrivateLink?**
**A:** **Peering** for a few VPCs that need full, cheap, high-throughput connectivity (no hourly cost, but non-transitive and needs non-overlapping CIDRs). **Transit Gateway** for many VPCs/on-prem with transitive routing, route-table segmentation and central inspection (cost = attachment-hour + per GB). **PrivateLink** to expose **one service** (not a network) to many consumers, with overlapping CIDRs allowed and one-way access. In a product company I'd use a **TGW hub** for platform connectivity and **PrivateLink** for service-to-service/SaaS exposure.

**Q2. How do you set up VPC Peering between two accounts from the console? Step by step.**
**A:** In the requester account: **VPC → Peering connections → Create peering connection** → name it, choose the **requester VPC**, select **Another account** (enter the Account ID, Region and **accepter VPC ID**) → **Create**. In the accepter account: **Peering connections → select the pending request → Actions → Accept request**. Then **add routes in both VPCs' route tables** (`peer CIDR → pcx-xxx`) and allow the traffic in **Security Groups and NACLs**. Optionally enable DNS resolution over peering. Check overlapping CIDRs first, since the request fails if they overlap.

**Q3. Design a hub-and-spoke network with Transit Gateway for 50 accounts, with prod and non-prod isolated and centralized egress.**
**A:** Create the TGW in the **Network account** and share it using **RAM** to the org. Create route tables `prod`, `nonprod`, `shared` and `egress`. **Associate** prod VPC attachments to `prod`, non-prod to `nonprod`, and **propagate** their CIDRs only into `shared` and `egress` (so prod and non-prod cannot see each other, and both reach shared services). Spokes have `0.0.0.0/0 → inspection VPC`, which has **Network Firewall + NAT GW** (appliance mode **on**). On-prem connects via DX/VPN attachments. Everything is code in Terraform, with Flow Logs enabled.

**Q4. How do you create a Transit Gateway and attach a VPC from the console?**
**A:** **VPC → Transit gateways → Create transit gateway** → name, set the **Amazon side ASN** (e.g., 64512), keep **DNS support / VPN ECMP support** on, and **disable default route table association/propagation** if you want custom segmentation → **Create**. Then **Transit gateway attachments → Create → Attachment type: VPC** → select the TGW, the VPC and **one subnet per AZ** → **Create**. Edit the **Transit gateway route tables** (associations/propagations) and add `10.0.0.0/8 → tgw-xxx` in each VPC's route table. Share it with **RAM → Create resource share** for other accounts.

**Q5. How do you expose an internal service to other accounts' VPCs with overlapping CIDRs?**
**A:** Put the service behind an **NLB**. **VPC → Endpoint services → Create endpoint service** → choose the NLB → tick **Acceptance required** → **Create**, then add the consumer account under **Allow principals**. In the consumer account: **VPC → Endpoints → Create endpoint → Service category: Endpoint services** → paste the service name → **Verify** → choose the VPC, subnets and SG → **Create**. The provider accepts the connection request. The consumer calls the endpoint DNS name. There is no routing between VPCs, so overlap is irrelevant and access is one-way.

**Q6. How do you build a highly available, secure connection from the data center to AWS?**
**A:** Order **two Direct Connect connections at two different DX locations** (maximum resiliency: 4 connections for critical systems), terminate on a **Direct Connect Gateway** with a **Transit VIF** to the TGW, and run **BGP with BFD**. Add **MACsec** or IPsec over DX if encryption is required. Add a **Site-to-Site VPN (two tunnels)** to the same TGW as backup with a lower BGP preference (AS-path prepend/local-pref), and **test failover**. Monitor `ConnectionState` and `TunnelState` in CloudWatch with alarms.

**Q7. How do you create a Site-to-Site VPN from the console?**
**A:** **VPC → Customer gateways → Create customer gateway** → enter the **BGP ASN** and your router's **public IP** → **Create**. Then **Site-to-Site VPN connections → Create VPN connection** → choose the target (**Transit gateway** or **Virtual private gateway**), the **customer gateway**, routing option **Dynamic (BGP)**, and tunnel options (IKEv2, inside CIDRs) → **Create**. Select it → **Download configuration** (choose your vendor) and apply it to the on-prem device. Wait for both tunnels to turn **UP**, then add route propagation/routes.

**Q8. Peering/TGW works but traffic still fails. How do you troubleshoot?**
**A:** Check each layer in order: (1) **route tables on both sides** (and the TGW route table association/propagation or blackhole), (2) **SG** rules (reference the peer CIDR, because cross-account SG referencing needs the same region/peering), (3) **NACL** (stateless ephemeral ports), (4) **overlapping CIDR**, (5) **TGW attachment state/subnet in the right AZ**, (6) **DNS resolution** across VPCs (enable Resolver rules/private hosted zone associations), (7) **asymmetric routing** with firewalls (appliance mode). Use **Reachability Analyzer** and Flow Logs for the proof.

**Q9. What is "appliance mode" and why does a central firewall need it?**
**A:** TGW normally keeps flows in the AZ where they started, but with a stateful firewall in an inspection VPC the forward and return packets might land on different AZ firewall instances, and the second instance has no session state, so it drops the packet. **Appliance mode** on the inspection VPC attachment makes TGW use **flow-hash to keep both directions in the same AZ**, so inspection is symmetric. It is a one-click setting on the attachment (**Modify transit gateway attachment → Appliance mode support: Enable**).

**Q10. Compare Site-to-Site VPN and Direct Connect. When do you use each?**
**A:** **VPN**: quick (minutes), cheap, encrypted by default, over the internet so latency and throughput vary (1.25 Gbps per tunnel, ECMP to scale), good for dev/test, small sites and DX backup. **DX**: weeks to provision, higher fixed cost, **consistent latency, up to 100 Gbps, lower egress rates**, private but not encrypted unless you add MACsec/IPsec. Production hybrid uses **DX primary + VPN backup**.

**Q11. How do you handle overlapping CIDRs between two companies after an acquisition?**
**A:** Peering and TGW cannot route overlapping ranges. Options: expose only the needed services with **PrivateLink** (no routing needed), use a **Private NAT Gateway** to translate one side to a non-overlapping range, or use **VPC Lattice** for L7 service connectivity. The long-term fix is re-IP using IPAM pools. Choose the least-effort option based on how many services are shared and the migration timeline.

**Q12. How do you reduce data-transfer cost in multi-VPC and hybrid designs?**
**A:** Keep chatty traffic **in the same AZ** (AZ-aware routing, topology-aware routing in EKS), and prefer **VPC peering** for high-volume pairs (no per-GB processing fee, unlike TGW). Use **gateway endpoints** for S3/DynamoDB, **DX** instead of internet egress for large on-prem transfers, **CloudFront** for outbound content, and avoid hair-pinning through NAT. Check **Cost Explorer (Usage type: DataTransfer-*)** and VPC Flow Logs to find the top flows before redesigning.
