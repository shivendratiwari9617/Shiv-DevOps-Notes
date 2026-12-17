# 7. Azure Network Security – Firewall, DDoS Protection, WAF and Bastion

## Main Service – Azure Network Security Services
These services form the **defense-in-depth layers** around a VNet.
- **Azure Firewall** is a managed, stateful, cloud-native firewall for centralized L3–L7 east-west and egress control.
- **DDoS Protection** absorbs L3/L4 volumetric and protocol attacks on public IPs.
- **WAF** (on Application Gateway/Front Door) blocks L7 web attacks (see note #4).
- **Bastion** provides browser or native-client RDP/SSH to VMs over TLS 443 with **no public IP** on the VM.

NSGs (note #3) remain the **baseline micro-segmentation** at the subnet/NIC level. The firewall adds central policy, FQDN filtering, threat intelligence and logging.

---

## Entities and Sub-Entities

### 1. Azure Firewall
- A fully managed, **stateful, zone-redundant, auto-scaling** firewall with built-in HA. SKUs: **Basic** (SMB), **Standard** (L3–L7, FQDN filtering, threat intelligence) and **Premium** (TLS inspection, IDPS, URL filtering, web categories).
- Deployed in a dedicated **`AzureFirewallSubnet` (`/26`)**, plus an **`AzureFirewallManagementSubnet` (`/26`)** for the Basic SKU and forced tunneling. It has a **private IP** (the UDR next hop) and one or more **public IPs** (SNAT/DNAT).
- Typically placed in the **hub VNet** or the **Virtual WAN secured hub**. Traffic is steered to it using **UDRs** (`0.0.0.0/0` → firewall private IP).

### 2. Firewall Policy and Rule Collection Groups
- A top-level ARM resource that holds all firewall configuration (rules, DNS, threat intelligence, TLS, IDPS), reusable across many firewalls and regions. Supports **parent/child inheritance** (a base policy from the security team, a child policy from app teams).
- Hierarchy: **Policy → Rule Collection Group (priority) → Rule Collection (priority, action) → Rules**. **Azure Firewall Manager** manages policies centrally across hubs and subscriptions.

### 3. Rule Types and Processing Order
- **DNAT rules**: inbound (public IP:port → private IP:port). **Network rules**: L3/L4 by IP, service tag, IP Group or FQDN (needs DNS proxy). **Application rules**: L7 by FQDN, **FQDN tags** (WindowsUpdate, AzureKubernetesService), URL and web categories (Premium), for HTTP/HTTPS/MSSQL.
- **Order**: **DNAT → Network → Application**, then by collection priority (100–65000, lower first). Default is **deny all** non-matching traffic. Once a network rule allows a flow, application rules are not evaluated for it.
- **IP Groups** hold reusable address sets. **Service tags / FQDN tags** keep rules maintainable as Microsoft IPs change.

### 4. DNS Proxy, Threat Intelligence and IDPS
- **DNS proxy**: the firewall acts as a DNS forwarder for the VNets (set as the VNet's custom DNS). It is required for **FQDN-based network rules** to resolve consistently.
- **Threat Intelligence**: filters traffic to or from known malicious IPs and domains (Microsoft feed) in *Alert* or *Alert and deny* mode.
- **IDPS** (Premium): signature-based detection with 67,000+ rules across many categories, for both inbound and outbound traffic and encrypted traffic (with TLS inspection).

### 5. TLS Inspection and URL Filtering (Premium)
- The firewall terminates and re-encrypts outbound (and east-west) TLS using an **intermediate CA certificate stored in Key Vault**. It lets IDPS and URL filtering see inside encrypted traffic. Clients must trust the CA.
- **Web categories** (e.g., "Gambling", "Social networking") allow or block by category.

### 6. SNAT, Public IPs and Forced Tunneling
- Outbound traffic is **SNATed to the firewall's public IPs** (each IP supplies about 2,496 SNAT ports per backend instance). Add more public IPs, or attach a **NAT Gateway** to the AzureFirewallSubnet, to avoid SNAT exhaustion.
- **Forced tunneling** sends internet-bound traffic to an on-prem NVA or another firewall through the management subnet. **SNAT private ranges** controls which destinations are not SNATed.

### 7. Logging and Monitoring
- **Structured (resource-specific) logs** in Log Analytics: `AZFWNetworkRule`, `AZFWApplicationRule`, `AZFWNatRule`, `AZFWDnsQuery`, `AZFWThreatIntel`, `AZFWIdpsSignature`. The **Firewall workbook** gives rule hit counts and top talkers.
- Key metrics: **Throughput, SNAT port utilization, Firewall health state, Latency probe**. Alert on health below 100% and SNAT utilization above 80%.

### 8. DDoS Protection
- **Infrastructure protection** (free, default): protects Azure's own platform. **DDoS Network Protection** (per plan, covers up to 100 public IPs across VNets) and **DDoS IP Protection** (per public IP) add **adaptive tuning** based on your traffic profile, attack analytics, **telemetry**, rapid-response support (Network Protection), and **cost protection** (credits for scale-out costs during an attack).
- Mitigates **L3/L4** attacks (volumetric, protocol, TCP SYN floods). **L7 attacks** are handled by WAF and rate limits. Protects resources with public IPs: VM NICs, Load Balancer, Application Gateway, Azure Firewall, Bastion.

### 9. WAF Policy (summary, details in note #4)
- A WAF policy holds **managed rules** (DRS/CRS), **custom rules** (geo, IP, rate-limit), **bot protection** and **exclusions**, in Detection or Prevention mode. It attaches to Application Gateway (regional) or Front Door (global).
- Pair it with DDoS Network Protection and Firewall: **DDoS (L3/4) → WAF (L7) → Firewall/NSG (network)**.

### 10. Azure Bastion
- A **PaaS jump service** deployed in `AzureBastionSubnet` (`/26`+) with a Standard public IP. It gives RDP/SSH to VMs in the same or **peered** VNets, over **TLS 443** through the Portal or a native client. VMs need only private IPs.
- SKUs: **Developer** (free, one VM at a time, shared pool), **Basic**, **Standard** (native client, IP-based connect, shareable links, scale up to 50 instances, file transfer) and **Premium** (session recording, private-only deployment).
- Authentication: username/password or **SSH key from Key Vault** and Entra ID sign-in for supported OS. Access is protected by **RBAC** (Reader on VM/NIC/VNet) and logged in `BastionAuditLogs`.

### 11. Just-in-Time (JIT) VM Access and Other Controls
- **JIT** (Defender for Servers P2) keeps management ports (22/3389/5985) closed with NSG/Firewall **deny** rules, and opens them for a limited time, for a specific source IP and user on request (RBAC-controlled and audited).
- **Network Security Perimeter (NSP)** puts a logical boundary around PaaS resources (Storage, Key Vault, SQL, Event Hubs) for inbound and outbound control, which helps stop data exfiltration. **Defender for Cloud** gives network hardening recommendations, and **Adaptive network hardening** suggests NSG rules.

---

## Interview Questions – Product-Company Mindset

**Q1. NSG vs Azure Firewall vs WAF: when do you use each?**
**A:** **NSG** is a free, distributed, stateful **L3/L4 filter** on subnets/NICs for micro-segmentation (tiered apps), with no FQDN or threat intel. **Azure Firewall** is a **central, L3–L7 firewall** with FQDN/URL filtering, threat intelligence, IDPS and one policy and log stream for egress and east-west traffic. **WAF** protects **HTTP(S) apps** against OWASP attacks, bots and rate abuse. In production we use **all three layers**: WAF at the edge, Firewall in the hub, NSGs in each subnet, and DDoS Protection on public IPs.

**Q2. Design centralized egress and ingress security for a hub-spoke environment.**
**A:** **Egress**: spokes have a UDR `0.0.0.0/0 → Azure Firewall` in the hub, application rules allow only approved FQDNs (e.g., package registries, `*.azurecr.io`, AKS FQDN tag), and logs flow to Log Analytics/Sentinel. **Ingress (web)**: Front Door Premium with WAF → Private Link → internal App Gateway/ingress. **Ingress (non-HTTP)**: Firewall DNAT or Standard LB with NSGs. **Admin access**: Bastion + JIT + PIM, no public IPs on VMs. Everything is built with IaC and one **Firewall Policy** inherited from a base policy, with team-level child policies for app-specific rules.

**Q3. How do you deploy Azure Firewall from the Portal? Step by step.**
**A:** First add an **`AzureFirewallSubnet` (`/26`)** to the hub VNet. Search **"Firewalls" → + Create**: Subscription, RG, Name, Region, **Availability zone** (select all 3), **Firewall SKU: Premium/Standard**, **Firewall management: Use a Firewall Policy** → **Add new** (name, region, Policy tier). Choose the **Virtual network** (use existing), a new **Public IP address**, and optionally enable forced tunneling → **Review + create** (about 5–10 minutes). Note the **private IP** on the Overview page and create the UDR `0.0.0.0/0` → that IP on the spoke subnets. Remember the cost is a fixed hourly rate plus data processing.

**Q4. How do you allow a spoke subnet to reach only `*.github.com` and `mcr.microsoft.com` outbound? Step by step.**
**A:** Open the **Firewall Policy → Settings → Application rules → + Add a rule collection**: Name `allow-dev-egress`, Type **Application**, Priority `200`, Action **Allow**, Rule collection group `DefaultApplicationRuleCollectionGroup`. Add a rule: Name, Source type **IP Group** (the spoke), Protocol `http:80,https:443`, Destination type **FQDN**, `*.github.com, mcr.microsoft.com` → **Add**. Because the firewall denies by default, everything else is blocked. Make sure the UDR sends spoke traffic to the firewall, and check the hits with the **AZFWApplicationRule** table.

**Q5. A rule is allowing traffic but the connection is still blocked. How does rule processing work?**
**A:** The order is **DNAT → Network → Application**. Within a type, the lowest **priority number** (collection group first, then collection) wins, and the first match stops processing. A **network rule deny** will therefore block traffic before an application rule can allow it, and an unmatched flow hits the implicit deny. Also check that **FQDN in network rules needs DNS proxy**, that **HTTPS FQDN filtering uses SNI** (no TLS inspection means no URL path filtering), and that the **UDR is symmetric** (return traffic through the same firewall). Look at the log row to see the **matching rule or "Deny: no rule matched"**.

**Q6. How do you place Azure Firewall and Application Gateway together for inbound web traffic?**
**A:** There are two patterns. **WAF first (Internet → App Gateway WAF → Firewall → backend)**: WAF sees the real client IP and inspects before anything else, and the firewall controls the backend path with UDRs on the App Gateway subnet. **Firewall first (Internet → Firewall DNAT → App Gateway → backend)**: the firewall hides the app, but WAF sees the **firewall's SNAT IP** as the client, unless you use `X-Forwarded-For`. The common product-company choice is **WAF first (or Front Door WAF first)**, since L7 attack inspection needs the true client IP. Keep both ingress and return paths symmetric.

**Q7. How do you deploy Azure Bastion and connect to a private VM? Step by step.**
**A:** Search **"Bastions" → + Create** (or VM → **Connect → Bastion → Deploy Bastion**): Subscription, RG, Name, Region, **Tier: Standard**, **Virtual network**, **Subnet: `AzureBastionSubnet` (`/26`)**, new Standard **Public IP**. On **Advanced**, enable **Native client support** and the instance count → **Review + create** (about 10 minutes). Then open the VM → **Connect → Connect via Bastion** → enter username with password or an SSH key (stored in Key Vault) → **Connect**. The session opens in the browser over 443. Use `az network bastion ssh` for native clients, and RBAC to control who can connect.

**Q8. How do you protect a public-facing app from DDoS? Step by step.**
**A:** Search **"DDoS protection plans" → + Create** (Subscription, RG, Name, Region) → **Create**. Open the VNet → **Settings → DDoS protection → Enable**, choose **DDoS Network Protection**, select the plan → **Save**. (For a few IPs, enable **IP Protection** per public IP under **Public IP → Configuration/Properties**.) Create a **metric alert** on `Under DDoS attack or not` and send diagnostic logs to Log Analytics. Add **WAF with rate limiting** for L7, autoscale for the front tier, and run a **DDoS simulation** with an approved partner (BreakingPoint Cloud, RedWolf) to validate the runbook.

**Q9. How do you manage firewall rules across many hubs and teams without chaos?**
**A:** Use **Azure Firewall Policy hierarchy**. A **base policy** owned by the security team (global denies, threat intelligence, mandatory allows such as AKS FQDN tags) is inherited by **child policies** per region/environment, where app teams can add rules via PR with limited rule-collection-group ranges. Manage it with Terraform/Bicep + **Azure Firewall Manager**, and **IP Groups** for reuse. Governance: PR review, CI validation (conftest/OPA for forbidden `*` rules), a rule-hit-count review to remove unused rules (workbook), and tagging by owner.

**Q10. An app suddenly can't reach an external API. How do you find out whether the firewall is blocking it?**
**A:** Query the logs in Log Analytics: `AZFWApplicationRule | where TimeGenerated > ago(1h) | where Action == "Deny" | where SourceIp == "10.x.x.x" | project TimeGenerated, Fqdn, Action, Policy, Rule`. Use the equivalent `AZFWNetworkRule` for IP rules, and `AZFWDnsQuery` for DNS. Use **Network Watcher Next hop** to check that the traffic really goes to the firewall. If it is a deny, add a narrow rule through a PR. If there is **no log at all**, the UDR or DNS (not the firewall) is the problem. Also check **SNAT port exhaustion** metrics for intermittent failures.

**Q11. What does Azure Firewall Premium add, and when is it worth the cost?**
**A:** **TLS inspection** (decrypt/re-encrypt using your CA from Key Vault), **IDPS** (signature-based detection and blocking), **URL filtering** (full paths) and **web categories**. It is worth it for regulated workloads (PCI, finance, health), for zero-trust egress where you must see inside HTTPS, and for inspecting east-west traffic. Trade-offs are higher cost, TLS-inspection exclusions (certificate-pinned apps, banking and update endpoints), CA distribution to clients, and some added latency. Many teams use Standard for dev and Premium for prod.

**Q12. How do you handle Azure Firewall scale, SNAT limits and cost?**
**A:** It scales automatically (watch the **Throughput** metric). For SNAT, add **multiple public IPs** or attach a **NAT Gateway** to `AzureFirewallSubnet` (up to ~64k ports per IP), and use Private Endpoints so PaaS traffic bypasses SNAT. For cost: **one shared firewall in the hub** (not one per spoke), **Basic SKU** for small environments, Standard for dev and Premium only where inspection is required, **deallocate dev firewalls** outside working hours, and avoid sending large east-west traffic through the firewall unless required. Track data-processing charges per subscription.
