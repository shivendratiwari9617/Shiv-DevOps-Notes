# 6. Hybrid Connectivity – VPN Gateway, ExpressRoute and Virtual WAN

## Main Service – Hybrid Connectivity
Azure offers three ways to join on-premises or other clouds to a VNet.
- **VPN Gateway** is an **IPsec/IKE encrypted tunnel over the public internet** (site-to-site, point-to-site, VNet-to-VNet).
- **ExpressRoute** is a **private, dedicated Layer-2/3 circuit** through a connectivity provider, which does not traverse the public internet and has predictable latency and an SLA.
- **Virtual WAN** is a Microsoft-managed **hub-and-spoke** service that automates VPN, ExpressRoute, P2S, firewall and routing at scale.

All of them use **BGP** to exchange routes, and they terminate in a **gateway** in the Azure VNet (or virtual hub).

---

## Entities and Sub-Entities

### 1. VPN Gateway (Virtual Network Gateway, type VPN)
- A managed pair of VMs in the **`GatewaySubnet`** (`/27` or larger). SKUs `VpnGw1–5` and the **AZ variants** (zone-redundant) differ in throughput (up to ~10 Gbps) and tunnel count. Provisioning takes 30–45 minutes.
- **Route-based** (use this, supports IKEv2, BGP, multiple tunnels) vs **policy-based** (legacy, single tunnel). **Active-active** mode (2 public IPs, 2 tunnels per site) gives HA, and **BGP** (Azure default ASN `65515`) gives dynamic routes and fast failover.
- **IPsec/IKE policy**: you can use the defaults or a **custom policy** (e.g., AES256/SHA256, DH group 14, PFS) when the on-prem device requires specific parameters.

### 2. Local Network Gateway (LNG)
- The Azure object that **represents your on-prem VPN device**: its public IP (or FQDN), on-prem address prefixes, and the BGP ASN and peer IP when BGP is used.
- Updating on-prem prefixes means updating the LNG when you do not use BGP, which is the main reason to enable BGP.

### 3. Connection (Site-to-Site and VNet-to-VNet)
- The link between a virtual network gateway and an LNG (**IPsec/IKEv2**), or between two virtual network gateways (**VNet-to-VNet**). It carries the **pre-shared key (PSK)**, the IPsec policy, the BGP flag and the connection protocol.
- Statuses: *Connected / Connecting / Not connected*. The PSK must be identical on both sides. Key rotation is done through the connection **shared key** setting.

### 4. Point-to-Site (P2S) VPN
- **Client-to-Azure** VPN for remote users. Tunnel types: **OpenVPN** (recommended, supports **Microsoft Entra ID** authentication with MFA and Conditional Access), **IKEv2**, **SSTP**. Authentication also supports certificates and RADIUS.
- The gateway has a **client address pool**, and the downloaded VPN client profile is used with the Azure VPN Client app.

### 5. ExpressRoute Circuit
- A logical connection between your network and Microsoft through a **provider** (or **ExpressRoute Direct** at 10/100 Gbps on your own ports). It contains the **service key**, bandwidth (50 Mbps – 10 Gbps for provider circuits), **peering location** (a colocation facility, not an Azure region) and **SKU**.
- **SKU** *Local* (same metro), *Standard* (geopolitical region) and *Premium* (global reach, more routes). **Billing**: Metered or Unlimited data.
- Every circuit has **two physical connections (primary + secondary)** in an active-active BGP pair. Design resilience with **two circuits in two peering locations** for the "maximum resilience" topology.

### 6. ExpressRoute Peerings
- **Azure Private Peering**: connects to VNet private IPs (needs two `/30` subnets, a VLAN ID, your ASN and optionally an MD5 hash). This is the one you use for workloads.
- **Microsoft Peering**: reaches Microsoft 365 and public Azure PaaS endpoints over the private circuit (requires public IPs and route filters). Used rarely.
- The route limit is 4,000 prefixes advertised from on-prem on Private Peering (10,000 with the Premium add-on). Exceeding it drops the BGP session.

### 7. ExpressRoute Gateway and Connection
- A virtual network gateway of **type ExpressRoute** in the VNet's `GatewaySubnet` (SKUs `ErGw1AZ`, `ErGw2AZ`, `ErGw3AZ`, UltraPerformance/ErGwScale). It is the Azure-side termination of the circuit.
- A **Connection** links the gateway to the circuit (cross-subscription via **authorization keys**). **FastPath** bypasses the gateway in the data path for lower latency and higher throughput.

### 8. ExpressRoute Add-ons
- **Global Reach**: connects two on-prem sites through two circuits over Microsoft's backbone (site-to-site without your own WAN).
- **VPN over ExpressRoute / MACsec / IPsec**: ExpressRoute is **private but not encrypted by default**. Add encryption when compliance requires it (**MACsec** on ExpressRoute Direct ports, or IPsec over Microsoft peering/private peering).
- **BFD** (Bidirectional Forwarding Detection) gives sub-second failure detection. **Route filters** select Microsoft peering communities.

### 9. Virtual WAN (vWAN)
- A Microsoft-managed networking service (**Standard SKU**) with **Virtual Hubs**: Microsoft-managed VNets (address prefix `/23`+) that hold the gateways and routing, with automatic **any-to-any (branch, VNet, user)** transit and hub-to-hub through the Microsoft backbone.
- **Hub components**: S2S VPN gateway (scale units), **ExpressRoute** gateway, **P2S** gateway, **Azure Firewall / third-party NVA** (a *secured hub*), **routing intent and routing policies** (force Internet/Private traffic through the firewall), **hub route tables**.
- **VPN sites** (branches, with automated provisioning from SD-WAN partners), and **hub virtual network connections** to attach spoke VNets (propagating/associating route tables).

### 10. Azure Route Server and Routing Concepts
- **Route Server** peers with NVAs through BGP and injects routes into the VNet, which avoids manually maintained UDRs for SD-WAN or firewall appliances.
- **Route preference**: the **longest prefix** wins. For the same prefix, **ExpressRoute is preferred over VPN**, which allows **S2S VPN as ExpressRoute backup**. AS-path prepending and local preference steer traffic on the on-prem side.
- **Asymmetric routing**: traffic that goes out through ExpressRoute and returns through VPN breaks stateful firewalls. Keep the symmetry deliberately.

### 11. Monitoring and Diagnostics
- **Metrics**: tunnel ingress/egress, tunnel status, **BGP peer status**, BGP routes advertised/learned, ExpressRoute **ARP and BGP availability**, circuit bandwidth utilization, and gateway CPU/packet drops.
- **Tools**: Network Watcher **VPN diagnostics / Connection troubleshoot / Connection Monitor** (synthetic probes between on-prem agents and Azure), **ExpressRoute Network Insights**, and gateway diagnostic logs (`GatewayDiagnosticLog`, `TunnelDiagnosticLog`, `RouteDiagnosticLog`, `IKEDiagnosticLog`) in Log Analytics.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you choose between VPN Gateway, ExpressRoute and Virtual WAN?**
**A:** **VPN Gateway** suits small and mid bandwidth (up to a few Gbps), quick setup, dev/test, and **backup** for a private link, at the cost of internet variability. **ExpressRoute** suits predictable latency and throughput, large data transfer and compliance (private path, SLA). **Virtual WAN** suits **many branches, regions or SD-WAN** where you want managed any-to-any transit and less operational work. A typical product-company answer: **ExpressRoute primary + S2S VPN backup** through a hub (self-managed hub-spoke, or vWAN when branches or regions grow), and a P2S Entra-authenticated VPN for engineers.

**Q2. Design a resilient hybrid connection for a production platform.**
**A:** Two ExpressRoute circuits in **two peering locations** with two different providers (maximum resilience), each terminating on a **zone-redundant ErGw AZ** gateway in the hub, with BGP **BFD** for fast failure detection. Add an **active-active S2S VPN (BGP)** on a VpnGw AZ as backup, with ExpressRoute naturally preferred. Use non-overlapping CIDRs, route filtering on prefix limits, and alerts on BGP and circuit health. **Test failover** (pull a link) in game days, and document RTO. Keep the DNS Private Resolver in the hub for hybrid name resolution.

**Q3. How do you create a Site-to-Site VPN from the Portal? Step by step.**
**A:** (1) In the hub VNet, add a **GatewaySubnet** (`/27`). (2) Search **"Virtual network gateways" → + Create**: Name, Region, **Gateway type: VPN**, **SKU: VpnGw2AZ**, **Generation 2**, the VNet, new **Public IP** (add a second one and tick **Active-active mode** for HA), tick **Configure BGP** (ASN) → **Review + create** (takes 30–45 minutes). (3) **Local network gateways → + Create**: on-prem public IP, address space or BGP ASN/peer IP. (4) Open the VPN gateway → **Settings → Connections → + Add**: Connection type **Site-to-site (IPsec)**, select gateways, **Shared key (PSK)**, IKEv2, **Enable BGP** → **OK**. (5) Configure the on-prem device with the same PSK and the gateway IPs.

**Q4. The VPN connection shows "Connected" but applications cannot communicate. How do you troubleshoot?**
**A:** The tunnel is only the IPsec layer, so the issue is above it. Check: **address prefixes** on the LNG (or BGP routes learned/advertised) include the on-prem subnets, **NSGs and UDRs** on the Azure subnets, the on-prem firewall rules and routes back to Azure (return path), **overlapping CIDRs**, and **MTU/MSS** problems (use MSS clamping at about 1350 for large transfers that hang). Use **Network Watcher → Connection troubleshoot / Next hop** and the VPN gateway **BGP learned routes** view to see where the packet goes. Look at the **TunnelDiagnosticLog** for rekey flaps.

**Q5. How do you provision an ExpressRoute circuit and connect it to a VNet? Step by step.**
**A:** Search **"ExpressRoute circuits" → + Create**: Port type **Provider**, Peering location, Provider, Bandwidth, **SKU** (Standard/Premium), billing model → **Review + create**. Copy the **Service key** and hand it to the provider. When the status shows **Provisioned**, open the circuit → **Peerings → Azure private**: enter Peer ASN, **Primary and Secondary /30 subnets**, VLAN ID, optional shared key → **Save**. Create an **ExpressRoute virtual network gateway** (**Gateway type: ExpressRoute**, SKU ErGw1AZ+) in the VNet's GatewaySubnet. Then in the circuit → **Connections → + Add**, select the gateway → **OK**, and verify the learned routes.

**Q6. The primary ExpressRoute link fails. What happens, and how do you make failover fast and safe?**
**A:** With the redundant pair, BGP withdraws the route on the failed link and traffic uses the secondary connection or the second circuit. With **BFD** failover takes about a second, without it up to BGP hold time (~90 s). If both circuits fail, traffic fails over to the **S2S VPN** route (less preferred, so it takes over only when ExpressRoute prefixes disappear). To make it safe: test regularly, ensure on-prem advertises the same prefixes on both paths, size the VPN for the failover traffic, and watch for **asymmetric routing** through stateful firewalls.

**Q7. How do you set up Point-to-Site VPN with Entra ID and MFA for engineers? Step by step.**
**A:** Open the VPN gateway (route-based, SKU VpnGw1+) → **Settings → Point-to-site configuration → Configure now**. Enter the **Address pool** (e.g., `172.16.201.0/24`), choose **Tunnel type: OpenVPN (SSL)**, **Authentication type: Microsoft Entra ID**, and fill in the **Tenant**, **Audience** (Azure VPN Client app ID) and **Issuer** → **Save**. Grant admin consent for the Azure VPN app. Users install the **Azure VPN Client**, import the profile (**Download VPN client**) and sign in. **Conditional Access** then applies MFA and device compliance. This beats certificate-based P2S, which has no central revocation.

**Q8. Is ExpressRoute traffic encrypted? What if compliance requires encryption?**
**A:** No, ExpressRoute is **private, not encrypted by default**. Options: **MACsec** on ExpressRoute Direct ports (Layer 2, line rate), **IPsec VPN over ExpressRoute** (S2S VPN using the private peering path, which gives IPsec at lower throughput), or **application-layer TLS/mTLS** everywhere (the usual baseline). Pick based on the compliance requirement, throughput need and operational cost. Mention that **Azure-to-Azure** traffic on the Microsoft backbone is also encrypted at the physical layer.

**Q9. What is the difference between self-managed hub-spoke and Virtual WAN, and when do you choose Virtual WAN?**
**A:** In **self-managed hub-spoke** you build and operate the hub VNet, gateways, firewall, route tables and peerings (maximum control, custom NVAs, Terraform-managed). **Virtual WAN** gives a Microsoft-managed hub with automatic transit routing, branch/SD-WAN integration, hub-to-hub through the backbone and **routing intent** for the firewall, so there are far fewer UDRs. Choose vWAN for **many branches or regions** and teams that want less routing toil. Choose self-managed when you need unusual NVAs, fine-grained control, or custom topologies. Check vWAN limits (hub count, route limits) before committing.

**Q10. How do you create a Virtual WAN hub and connect a spoke VNet? Step by step.**
**A:** Search **"Virtual WANs" → + Create**: name, Type **Standard** → **Create**. Open it → **Connectivity → Hubs → + New Hub**: Region, name, **Hub private address space** (`10.100.0.0/23`), and optionally add a **VPN (Site-to-site)** and **ExpressRoute** gateway with scale units → **Review + create**. Open the hub → **Connectivity → Virtual network connections → + Add connection**: connection name, subscription and VNet, route table association/propagation (and **Routing intent** if the hub has a firewall) → **Create**. For branches: **Connectivity → VPN sites → + Create site**, then **Connect VPN sites** to the hub.

**Q11. How do you handle overlapping IP ranges between on-prem and Azure, or route-limit problems?**
**A:** Best fix is to **re-IP** or use a NAT design. Where that is impossible, use **VPN Gateway NAT rules** (static or dynamic, ingress/egress) to translate overlapping prefixes, or expose the service through **Private Link** (a Private Link Service) so no routing is needed. **Summarize routes** on-prem to stay under the 4,000-prefix ExpressRoute limit (and the 1,000 limit on some vWAN/VPN paths). Prevent the problem with a central IPAM and a pipeline check on every new VNet or site.

**Q12. How do you monitor hybrid connectivity and alert before users notice?**
**A:** Create **Azure Monitor alerts** on: tunnel status/BGP peer status (VPN), **ARP and BGP availability** (ExpressRoute), circuit utilization above 70–80%, and gateway CPU or packet-drop spikes. Use **Connection Monitor** with agents on-prem and in Azure for end-to-end latency, packet loss and reachability (the **user-impact** signal). Send the **gateway diagnostic logs** to Log Analytics for KQL on IKE/tunnel flaps and use **ExpressRoute Network Insights** for topology. Route alerts through **Action Groups** to PagerDuty/Teams, and link the runbook for failover.
