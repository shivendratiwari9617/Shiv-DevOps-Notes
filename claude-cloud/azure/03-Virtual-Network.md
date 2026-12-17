# 3. Azure Virtual Network (VNet)

## Main Service – Azure Virtual Network
A VNet is a **regional, software-defined private network** that isolates your Azure resources at Layer 3 and gives them private IPs from the address space you define (CIDR). It provides subnet segmentation, traffic filtering (NSG), custom routing (UDR), private connectivity to PaaS (Private Link) and on-premises (VPN/ExpressRoute), and VNet-to-VNet connectivity (Peering). The VNet is the **foundation of every other Azure network service**. Traffic inside a VNet is routed by default, and traffic between VNets or to the internet is controlled by the rules you define.

---

## Entities and Sub-Entities

### 1. Virtual Network and Address Space
- A regional resource with one or more **CIDR address spaces** (use RFC1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). It can span all Availability Zones in the region. A VNet never spans regions.
- **Plan CIDRs globally with no overlap** with other VNets, on-prem or other clouds. Overlap blocks peering and VPN/ExpressRoute routing, and changing it later means a rebuild.
- **DNS**: the default is Azure-provided DNS (`168.63.129.16`). Use **custom DNS servers** or a **DNS Private Resolver** for hybrid name resolution.

### 2. Subnets
- A range of the VNet's address space. Azure **reserves 5 IPs per subnet** (network, default gateway, 2 for Azure DNS, broadcast). The smallest subnet is `/29` and the largest is `/2`.
- **Special subnets with required names**: `GatewaySubnet` (VPN/ExpressRoute gateway, `/27`+), `AzureFirewallSubnet` (`/26`), `AzureBastionSubnet` (`/26`), `RouteServerSubnet`. Do not attach NSGs or UDRs to GatewaySubnet unless you know the guidance.
- **Subnet delegation** gives a PaaS service (App Service VNet integration, Container Apps, SQL MI) control of the subnet. **Private subnets** (default outbound access disabled) force explicit outbound through a NAT Gateway, Firewall or LB.

### 3. Network Security Group (NSG)
- A **stateful Layer 3/4 filter** with ordered rules, attached to a **subnet and/or NIC**. A rule has priority (100–4096, lower wins), source, destination, port, protocol and Allow/Deny.
- **Default rules** (priority 65000+): allow VNet-to-VNet, allow Azure Load Balancer probes, allow all outbound to the internet, deny all other inbound.
- **Service Tags** (`Storage`, `AzureLoadBalancer`, `Internet`, `AzureActiveDirectory`) and **ASGs** (Application Security Groups: group NICs by role, e.g. `asg-web`) keep rules readable and free of IPs.
- **VNet flow logs / NSG flow logs** go to Storage and Traffic Analytics (Log Analytics) for visibility. Traffic is evaluated at both the subnet NSG and the NIC NSG.

### 4. Route Tables and User-Defined Routes (UDR)
- Azure creates **system routes** (VNet local, internet, peering, gateway). A **UDR** overrides them with a custom route, e.g. `0.0.0.0/0 → Virtual appliance 10.0.1.4`.
- **Next hop types**: Virtual network gateway, Virtual network, Internet, Virtual appliance, None (blackhole). Route selection is **longest prefix match**. Ties are broken by UDR > BGP > system.
- A route table is associated with **subnets**. Used for **forced tunneling** through Azure Firewall/NVA in a hub-spoke design.
- **Azure Route Server** exchanges routes with NVAs through BGP, so you do not need to maintain UDRs by hand.

### 5. VNet Peering
- A **low-latency, private** connection over the Microsoft backbone between two VNets. It works within a region (regional peering) and across regions (**Global VNet peering**), and also across subscriptions and tenants.
- It is **non-transitive** (A↔B and B↔C does not give A↔C). Options: **Allow forwarded traffic**, **Allow gateway transit** (hub) and **Use remote gateway** (spoke). Address spaces must not overlap.
- Created in **both directions** (the Portal creates both sides in one wizard). Standard **hub-spoke**: shared services, firewall and gateway in the hub, workloads in the spokes.

### 6. Service Endpoints
- Extends the VNet identity to Azure PaaS (Storage, SQL, Key Vault) over the backbone, and lets the PaaS firewall allow **only this subnet**. The PaaS service keeps its **public IP** (traffic does not leave Azure).
- Free and simple, but **not reachable from on-prem** and not tied to a specific instance. Private Endpoint is the preferred option for most production uses.

### 7. Private Endpoint and Private Link
- A **NIC with a private IP** in your subnet mapped to one specific PaaS resource (a storage account's `blob`, SQL server, Key Vault, ACR, AKS API server) or your own **Private Link Service** (behind a Standard LB).
- It needs **Private DNS** (`privatelink.blob.core.windows.net`) linked to the VNet so the FQDN resolves to the private IP. The most common cause of failures is DNS.
- It is reachable from on-prem (VPN/ExpressRoute with DNS forwarding), and protects against data exfiltration. After creating it, you can set the PaaS public network access to **Disabled**.

### 8. NAT Gateway
- A managed **outbound-only SNAT** service attached to a subnet. It gives one or more **static public IPs** (or a prefix) for all outbound traffic. Each IP offers about **64k SNAT ports**, and up to 16 IPs can be attached.
- It prevents **SNAT port exhaustion** and gives partners a stable allow-list IP. It is zonal or zone-redundant (Standard SKU). Idle timeout is 4 minutes by default (configurable up to 120).
- Takes precedence over LB outbound rules and default outbound access for that subnet.

### 9. Public IP Addresses and Prefixes
- **Standard SKU**: static, zone-redundant, **secure by default** (closed to inbound traffic until an NSG allows it). The Basic SKU is being retired, so do not use it for new work.
- A **Public IP Prefix** is a contiguous block of public IPs (for allow-listing). **Custom IP prefix** (BYOIP) brings your own range.

### 10. Network Interface (NIC)
- Attaches a VM to a subnet. It holds private IPs (static/dynamic), an optional public IP, an NSG, **accelerated networking** (SR-IOV for lower latency and CPU use) and **IP forwarding** (needed for NVAs).
- A VM size limits the number of NICs. **Secondary IP configs** are used by pods in Azure CNI.

### 11. Azure Virtual Network Manager (AVNM)
- Central management of **many VNets at scale** across subscriptions: **Network groups**, connectivity configs (hub-spoke/mesh), and **Security Admin Rules** that are evaluated **before NSGs** and cannot be overridden by app teams.
- Used by platform teams as a governance layer on top of the NSGs owned by workload teams.

### 12. Network Watcher
- Diagnostic toolkit: **IP flow verify** (which NSG rule allows or denies), **Next hop**, **Effective security rules / Effective routes** (on the NIC), **Connection troubleshoot / Connection monitor**, **Packet capture**, **Topology**, and **NSG diagnostics**.
- It is the first stop for any connectivity incident.

### 13. Related Networking Pieces (covered in later notes)
- **Load balancing** (note #4), **DNS** (note #5), **VPN Gateway / ExpressRoute** (note #6), **Azure Firewall / Bastion / DDoS** (note #7).
- **DDoS Protection** can be enabled on a VNet to protect public IPs inside it. **VNet Integration** lets App Service and Functions reach private resources.

---

## Interview Questions – Product-Company Mindset

**Q1. Design the network for a product company with prod/non-prod, multiple regions and on-prem connectivity.**
**A:** Use **hub-spoke** per region (or **Virtual WAN** for large scale). The hub VNet holds Azure Firewall, VPN/ExpressRoute gateway, Bastion and the DNS Private Resolver. Each workload gets a **spoke VNet** in its own subscription, peered to the hub with gateway transit. UDRs on spokes send `0.0.0.0/0` to the firewall. Plan a **non-overlapping IPAM** (e.g., `/16` per region, `/20` per spoke) and keep it in a central register. Build all of it with Terraform/Bicep modules, and apply guardrails with AVNM Security Admin Rules and Policy (deny public IPs).

**Q2. How do you create a VNet with subnets from the Azure Portal? Step by step.**
**A:** Search **"Virtual networks"** → **+ Create**. On **Basics**, select the Subscription, Resource group, Name and Region. On the **Security** tab, optionally enable Bastion, Firewall or DDoS. On **IP addresses**, edit the address space (e.g., `10.10.0.0/16`) and click **+ Add a subnet** to create `snet-app` (`10.10.1.0/24`) and `snet-data` (`10.10.2.0/24`). Add tags in **Tags** → **Review + create** → **Create**. In real projects this is Terraform, but the Portal flow shows that you understand the model.

**Q3. How do you create an NSG and allow only HTTPS from the internet to a web subnet? Step by step.**
**A:** Search **"Network security groups"** → **+ Create** (Subscription, RG, Name, Region) → **Review + create**. Open the NSG → **Settings → Inbound security rules → + Add**: Source `Service Tag: Internet`, Source port `*`, Destination `Any` (or an ASG), Service `HTTPS`, Action **Allow**, Priority `100`, Name `allow-https-in` → **Add**. Attach it under **Settings → Subnets → + Associate** → pick the VNet and subnet. Keep the default deny, and never open 22/3389 to the internet (use Bastion or JIT).

**Q4. Two VMs in different subnets of the same VNet cannot talk. How do you troubleshoot?**
**A:** Go to **Network Watcher → IP flow verify** with source/destination IP, port and protocol. It tells you exactly which **NSG rule** allows or denies. Then **Next hop** shows whether a **UDR** sends traffic to a firewall or blackhole, and **Effective routes/security rules** on the NIC give the merged view. Also check the OS firewall, the app listener, and a firewall appliance that may be dropping traffic. Use **Connection troubleshoot** for end-to-end testing. In summary: NSGs (both subnet and NIC), UDR, appliance, OS.

**Q5. How do you set up VNet peering between two VNets, and why can't spoke A reach spoke B?**
**A:** Open **VNet A → Settings → Peerings → + Add**. Name the **This virtual network** link, allow **virtual network access**, choose forwarded traffic and gateway options. Then name the **Remote virtual network** link, pick the subscription and VNet B → **Add**. This creates both directions. Peering is **non-transitive**, so spokes cannot see each other through the hub. The fix is a **UDR in each spoke → next hop Azure Firewall/NVA in the hub** (with **Allow forwarded traffic** enabled), or direct spoke-to-spoke peering or AVNM mesh for high-volume traffic.

**Q6. Service Endpoint vs Private Endpoint: which do you choose and why?**
**A:** A **Service Endpoint** keeps the public IP of the PaaS service and just allows your subnet in its firewall. It is free and easy, but it cannot be reached from on-prem and applies to the whole service type. A **Private Endpoint** gives a **private IP in your VNet** for one specific resource, works from on-prem, and lets you **disable public access** (best for exfiltration control and compliance). A product company standard is **Private Endpoint + Private DNS zones** for everything with sensitive data. The costs are per-endpoint charges and DNS complexity.

**Q7. How do you create a Private Endpoint for a Storage Account? Step by step.**
**A:** Open the **Storage account → Security + networking → Networking → Private endpoint connections → + Private endpoint**. On **Basics**, choose Name and Region (same as the VNet). On **Resource**, the target sub-resource is **blob** (or file/queue/table/dfs). On **Virtual Network**, pick the VNet and subnet. On **DNS**, set **Integrate with private DNS zone = Yes** (`privatelink.blob.core.windows.net`) → **Review + create**. Finally set **Public network access = Disabled** under the Networking tab. Test with `nslookup account.blob.core.windows.net`, which must return a private IP.

**Q8. Your app makes many outbound calls and sometimes fails with connection timeouts. What do you suspect?**
**A:** **SNAT port exhaustion**: the shared outbound IP of a Load Balancer or default outbound access has a limited number of ports per VM. Check **SNAT Connections** metrics on the LB, or on the App Service/Functions diagnostics. The fix is a **NAT Gateway** on the subnet: **NAT gateways → + Create** → Outbound IP: add public IPs or a prefix → Subnet: select the subnets → **Create**. Also use connection pooling and keep-alive in the app, and use Private Endpoints for Azure PaaS traffic, so it does not use SNAT at all.

**Q9. How do you force all outbound internet traffic from spokes through Azure Firewall? Step by step.**
**A:** Search **"Route tables"** → **+ Create** (set **Propagate gateway routes = No** for a spoke) → open it → **Settings → Routes → + Add**: Name `default-to-fw`, Destination type **IP Addresses**, `0.0.0.0/0`, Next hop type **Virtual appliance**, Next hop address = the firewall's private IP → **Add**. Then **Settings → Subnets → + Associate** the spoke subnets. On the firewall, allow the required FQDN/network rules. Check with **Effective routes** and **Next hop**. A common mistake is asymmetric routing when a public IP is also on the VM.

**Q10. How are NSG rules evaluated, and what is the effect when there are NSGs on both the subnet and the NIC?**
**A:** Rules are evaluated by **priority (lowest number first)** and processing stops at the first match. Inbound traffic hits the **subnet NSG first, then the NIC NSG**, and **both must allow** it. For outbound it is the reverse (NIC first, then subnet). NSGs are **stateful**, so the response is allowed automatically. Best practice: one NSG per subnet, rules written with ASGs and service tags, and no NIC-level NSGs unless needed (they make troubleshooting hard).

**Q11. How do you size subnets for AKS and avoid IP exhaustion?**
**A:** With **Azure CNI (traditional)** every pod gets a VNet IP, so you need roughly `nodes × (max-pods + 1)` IPs, plus extra for upgrade surge. For example, 50 nodes × 31 = ~1,550 IPs → a `/21`. With **Azure CNI Overlay** pods use a private overlay CIDR, and only nodes consume VNet IPs, which is why it is the default for new clusters. Also reserve room for private endpoints, ILBs and Application Gateway. Subnet resizing is limited, so plan generously and use a **dedicated subnet** for each node pool group.

**Q12. How do you prevent address-space overlap across hundreds of VNets and on-prem?**
**A:** Maintain a central **IPAM** (Azure Virtual Network Manager IPAM, Infoblox, or a Git-managed CIDR registry) and allocate blocks through **IaC modules** (pipeline-based vending, with checks that fail on overlap). Allocate from a master plan: e.g. `10.0.0.0/8` split by region and environment, and leave on-prem ranges reserved. If an overlap is already there, use **Private Link** or NAT-based connectivity as a workaround (peering and VPN cannot route overlapping ranges). Test connectivity with **Connection Monitor** before cutover.
