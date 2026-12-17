# 5. Azure DNS and Private DNS

## Main Service – Azure DNS, Azure Private DNS and DNS Private Resolver
**Azure DNS** hosts DNS zones on Microsoft's global **anycast** name-server network (`ns1-xx.azure-dns.com/.net/.org/.info`) and is managed through ARM (RBAC, locks, IaC). **Private DNS zones** provide name resolution **inside VNets** without running DNS servers. **DNS Private Resolver** is a managed service that provides **hybrid resolution** (on-prem ↔ Azure) through inbound endpoints and outbound forwarding rules. Azure DNS is a hosting service only. It is not a domain registrar, and the registrar's NS records must point to Azure's name servers.

---

## Entities and Sub-Entities

### 1. Public DNS Zone
- A container for all records of a domain (e.g., `example.com`). Azure allocates **4 name servers** per zone. You delegate the domain by setting these NS records at the **registrar**.
- Supports A, AAAA, CAA, CNAME, MX, NS, PTR, SOA, SRV and TXT. The zone has default **NS and SOA** records (do not delete them). **DNSSEC signing** is supported for public zones.
- **Child-zone delegation**: create `dev.example.com` as a separate zone and add its NS records in the parent. This lets each team own its subdomain with its own RBAC.

### 2. Record Sets and TTL
- A **record set** = records of the same name and type (e.g., 3 A records for `www`, giving round-robin). **TTL** controls resolver caching (the default is 3600 s). Lower it **before** migrations or cutovers (e.g., 60 s).
- A **CNAME cannot coexist** with other records at the same name, and cannot be at the zone apex. Use **alias records** for the apex.

### 3. Alias Records
- A record set that points to an **Azure resource** (public IP, Traffic Manager profile, Front Door endpoint, CDN endpoint) instead of a fixed value. The record **updates automatically** when the resource IP changes.
- Allows **apex (`example.com`) pointing to Front Door/Traffic Manager**, which a CNAME cannot do. It also **prevents dangling records** because deleting the target resource is blocked or handled.

### 4. Private DNS Zone
- A zone that is **resolvable only from linked VNets** (e.g., `corp.internal`, or `privatelink.blob.core.windows.net` for Private Endpoints). It is global, so it is not tied to a region.
- **Virtual Network Link**: connects a VNet to the zone for resolution. A zone can have many links (up to ~1,000 resolution links), but **auto-registration** is limited (a VNet can be auto-registered in only one zone, and a zone supports up to ~100 auto-registration links).
- **Auto-registration**: VM NICs in the linked VNet automatically get A records, and they are removed when the VM is deleted.
- Zones are read by Azure DNS (`168.63.129.16`) from inside the VNet. They are not visible from the internet or from on-prem without a resolver or forwarder.

### 5. Azure-Provided DNS and Custom DNS
- Default VNet DNS is **Azure-provided** at `168.63.129.16` (a virtual IP, available from every VNet). It resolves VM names in the VNet, public names and linked private zones.
- **Custom DNS servers** (set on the VNet) are used when you run your own DNS (AD DS, BIND). They must forward Azure names to `168.63.129.16`. Changing VNet DNS needs a **VM restart or DHCP renewal** to take effect.

### 6. DNS Private Resolver
- A fully managed, highly available DNS forwarder inside a VNet that replaces self-managed DNS VMs. It has no servers to patch.
- **Inbound endpoint**: a private IP in a dedicated subnet that **on-prem DNS servers forward to** (to resolve Azure private zones/Private Endpoints).
- **Outbound endpoint**: a dedicated subnet (delegated to `Microsoft.Network/dnsResolvers`) from which Azure sends queries to external DNS servers.
- **DNS Forwarding Ruleset**: rules `domain → target DNS server IPs` (e.g., `corp.contoso.com.` → `10.200.0.10:53`), linked to one or many VNets, which makes the setup centrally manageable.

### 7. Private Endpoint DNS Integration
- A Private Endpoint creates a **DNS record in a `privatelink.*` zone** (e.g., `privatelink.database.windows.net`). The public FQDN `x.database.windows.net` is a CNAME to `x.privatelink.database.windows.net`, which resolves to the private IP when the zone is linked.
- Without the zone link, the name resolves to the **public IP** and the traffic fails, or it bypasses the private path. This is a very common production problem.
- **Hub-centralized pattern**: one set of `privatelink.*` zones in the connectivity subscription, linked to all VNets, with Azure Policy (DINE) that registers private endpoints into the right zone.

### 8. DNS Security Policy (DNS Firewall) and Logging
- **DNS Security Policy** attaches to VNets, with **DNS traffic rules** (allow, block, alert) based on domain lists and **Threat Intelligence feed**, and **query logging** to Log Analytics/Storage.
- Provides visibility and exfiltration control (DNS tunneling, known-bad domains) for VNet queries.

### 9. RBAC, Locks and Governance
- Roles: **DNS Zone Contributor**, **Private DNS Zone Contributor** (manage zones/records without managing other resources), and **Network Contributor** to link VNets.
- Apply a **CanNotDelete lock** to production zones. Use ETags for optimistic concurrency. Manage zones as IaC (Terraform `azurerm_dns_zone` / `azurerm_private_dns_zone`), so records are in code and reviewed.

### 10. Domain Registration and Certificates
- **App Service Domains** (registrar service) or an external registrar. Records used for validation: `asuid` TXT (App Service domain ownership), TXT/CNAME for Front Door managed certificates, and **CAA** records to limit which CAs may issue certificates for the domain.
- **Subdomain takeover risk**: a CNAME that points to a deleted Azure resource (e.g., `x.azurewebsites.net`) can be claimed by an attacker. Prevent this with alias records or by cleaning up DNS first when you delete a resource.

---

## Interview Questions – Product-Company Mindset

**Q1. Design DNS for a hub-spoke network with on-prem connectivity and many Private Endpoints.**
**A:** Create all `privatelink.*` **private DNS zones centrally** in the hub or connectivity subscription and **link them to every VNet**. Deploy a **DNS Private Resolver** in the hub: the **inbound endpoint** receives queries from on-prem conditional forwarders for Azure zones, and an **outbound endpoint + forwarding ruleset** sends `corp.contoso.com` queries to on-prem DNS. Spokes use default Azure DNS plus the ruleset link. Use **Azure Policy (DeployIfNotExists)** to auto-register Private Endpoint records into the central zones. All of it is IaC, with zone and link changes controlled through PR review.

**Q2. How do you host a public domain in Azure DNS and make it live? Step by step.**
**A:** Search **"DNS zones"** → **+ Create** → select Subscription, RG, **Name** (`example.com`) → **Review + create** → **Create**. Open the zone and copy the **4 name servers** from the **Overview**. At your **registrar**, replace the NS records with these 4 servers. Back in the zone click **+ Record set** → Name `www`, Type `A` (or CNAME), TTL, IP → **OK**. Verify with `nslookup -type=NS example.com` and `nslookup www.example.com`. Lower the TTL **before** a cutover, and remember to copy all existing records first.

**Q3. How do you create an alias record pointing the apex domain to Front Door? Step by step.**
**A:** Open the DNS zone → **+ Record set** → leave **Name** empty (apex `@`), **Type: A** (or AAAA), **Alias record set: Yes**, **Alias type: Azure resource**, choose the subscription and the **Front Door endpoint** (or Traffic Manager/Public IP) → **OK**. A CNAME is not allowed at the apex, but the alias record is resolved by Azure DNS and follows the resource automatically. Then add the domain in Front Door (**Domains → + Add**) and complete the validation TXT record. Add a `www` CNAME to the same endpoint.

**Q4. How do you create a Private DNS Zone and link it to a VNet? Step by step.**
**A:** Search **"Private DNS zones"** → **+ Create** → Subscription, RG, **Name** (`corp.internal`, or `privatelink.blob.core.windows.net`) → **Review + create**. Open the zone → **DNS Management → Virtual network links → + Add** → enter a **Link name**, select the **Virtual network**, and tick **Enable auto registration** only if VMs should register themselves → **OK**. Then add record sets manually or use auto-registration. Test from a VM in the linked VNet with `nslookup vm1.corp.internal`, which must return the private IP.

**Q5. Your app resolves a storage account to a public IP even though you created a Private Endpoint. What is wrong?**
**A:** It is almost always **DNS**: the `privatelink.blob.core.windows.net` zone is missing, not **linked to the VNet** the client uses, or has no A record for the endpoint. Fix it in **Private DNS zone → Virtual network links**, or in the Private Endpoint's **DNS configuration** tab. If the client sits **on-prem** or uses custom DNS, it needs a **conditional forwarder** for `blob.core.windows.net` (or the privatelink zone) to the Private Resolver inbound IP / `168.63.129.16` via a VNet DNS server. Verify with `nslookup account.blob.core.windows.net` (expecting a `10.x` address and the CNAME chain).

**Q6. How do you let on-prem servers resolve Azure private names, and Azure resolve on-prem names? Step by step.**
**A:** Search **"DNS Private Resolvers"** → **+ Create** → choose the hub VNet. Add an **Inbound endpoint** (+ Add endpoint: name, dedicated subnet `/28`+) and an **Outbound endpoint** (dedicated delegated subnet). Create a **Ruleset** tied to the outbound endpoint. Open the ruleset → **Rules → + Add**: domain `corp.contoso.com.`, destination `10.200.0.10:53`, state Enabled → **Add**. Then **Virtual Network Links → + Add** for the spokes. On the on-prem DNS add a **conditional forwarder** for the Azure zones to the **inbound endpoint IP**. Test both directions with `nslookup`.

**Q7. Private Resolver vs DNS forwarder VMs: why prefer one?**
**A:** The Private Resolver is **PaaS**: zone-redundant HA, auto-scale, no OS patching, no BIND/Windows DNS to run, and rules are managed centrally and linked to many VNets. VMs need at least two instances in different zones, patching, monitoring, and the VNet DNS settings pointing to them. **Use custom DNS servers only when you must** (AD-integrated DNS, advanced policies) and keep them forwarding to `168.63.129.16`. The answer shows that you reduce operational toil.

**Q8. How do you do DNS-based failover for a non-HTTP service, and what are the risks?**
**A:** Use **Traffic Manager (Priority/Performance)** with a health-probed endpoint, and a CNAME or **alias record** from your domain. **Risks**: resolvers and clients cache answers for the **TTL** (and some ignore it), so failover takes minutes, and a long-lived connection will not re-resolve. Mitigations: **TTL 30–60 s**, client-side retries with re-resolution, and keeping the app endpoint idempotent. For HTTP workloads, use **Front Door** instead, since it fails over without DNS caching.

**Q9. How do you prevent a subdomain takeover?**
**A:** Never leave **dangling CNAMEs**: when decommissioning an App Service, Front Door, Storage or Traffic Manager endpoint, remove its DNS record first (or in the same pipeline). Use **alias records** for Azure targets, which are protected. Require **domain verification** (`asuid` TXT, custom domain verification ID) and add a scheduled **Azure Resource Graph / script check** that finds CNAMEs resolving to NXDOMAIN or unclaimed `*.azurewebsites.net` names. Also use a **CAA** record and review changes through PRs on the DNS repository.

**Q10. How do you let each product team manage its own subdomain safely?**
**A:** Delegate subdomains: create a child zone `payments.example.com` (in the team's subscription) and add its **4 NS records** to the parent zone. Give the team the **DNS Zone Contributor** role **on that child zone only**. The platform team keeps the parent zone with a **CanNotDelete lock**, and an Azure Policy / pipeline guardrail restricts record types. Everything is managed through Terraform with remote state, so the audit trail is the Git history and the Activity Log.

**Q11. How do you troubleshoot DNS resolution issues from a VM or AKS pod?**
**A:** Start at the client: `nslookup name` / `dig +trace`, then check which server answered (`/etc/resolv.conf`, VNet DNS settings, `168.63.129.16`). Check **Private DNS zone links**, record existence, TTL, and custom DNS forwarding. In AKS, test with a debug pod and check **CoreDNS** logs/config (`kubectl logs -n kube-system -l k8s-app=kube-dns`), the CoreDNS custom config map for forwarders, and **NodeLocal DNSCache**. Enable **DNS Security Policy query logs** to Log Analytics to see queries and responses across the VNet.

**Q12. A DNS change must go live at a specific time with minimum risk. What is your process?**
**A:** Several days before, **lower the TTL** (e.g., to 60 s) and wait for the old TTL to expire. Prepare and review the change in Git (Terraform plan), and validate the new target (health, certificate, Host header) **before** switching. Make the change in the maintenance window, verify from multiple resolvers (`nslookup @8.8.8.8`, `@1.1.1.1`), and monitor errors and traffic on both sides. Keep the **rollback record ready** and raise the TTL again after it is stable.
