# 6. Cloud DNS

## Main Service – Cloud DNS
Cloud DNS is Google's managed, **authoritative DNS service**. It serves from Google's global **anycast** name-server network with a **100% availability SLA** and low-latency lookups. It hosts **public zones** (internet-facing domains) and **private zones** (resolution only inside authorized VPCs). It also offers hybrid resolution through **forwarding, peering and inbound server policies**. Everything is API-driven (`dns.googleapis.com`) and manageable as code, and changes reach Google's name servers within seconds.

---

## Entities and Sub-Entities

### 1. Managed Zone
- A container of DNS records for one DNS suffix (e.g., `example.com.`). It is a project-level resource with an assigned set of **4 Google name servers** (`ns-cloud-xN.googledomains.com`).
- **Visibility**: `public` (internet) or `private` (only VPC networks listed in the zone's network bindings can query it).

### 2. Public Zone
- Authoritative for internet domains. You **delegate** to it by updating the **NS records at the registrar** with the zone's 4 name servers.
- Supports **DNSSEC**, **routing policies** and Cloud Logging of queries. Used for app endpoints, LB IPs, MX/TXT (SPF/DKIM/DMARC) and domain verification.

### 3. Private Zone
- Resolves only for **authorized VPCs** (`--networks`), and it can also be bound to **GKE clusters** for cluster-scoped DNS. Used for internal names like `db.prod.internal.`.
- **Split-horizon DNS**: a private zone with the same name as a public zone (e.g., `api.example.com`) returns **internal IPs to VPC clients** and public IPs to internet clients.
- Common use: a private zone for **`googleapis.com`** that sends `*.googleapis.com` to the `restricted.googleapis.com` VIP or a **PSC endpoint** (needed for VPC-SC and private Google API access).

### 4. Record Sets (Resource Record Sets)
- A record set = **name + type + TTL + rrdatas**. Types: **A/AAAA** (IP), **CNAME** (alias, not allowed at the zone apex), **MX**, **TXT**, **SRV**, **NS**, **SOA**, **CAA** (allowed cert authorities), **PTR**, **SVCB/HTTPS**.
- **TTL**: how long resolvers cache the answer. **Lower it (e.g., 60–300s) before a migration/cutover** so it takes effect fast, and raise it afterwards to cut query cost and latency.
- **Changes (transactions)**: record updates are applied atomically as a *change* (add/delete). `gcloud dns record-sets transaction` or Terraform handles this.

### 5. Routing Policies (DNS-based Traffic Steering)
- **Weighted Round Robin (WRR)**: returns answers by weight (e.g., 90/10). Used for canary releases or gradual migrations between endpoints.
- **Geolocation**: answers based on the **source region of the query** (nearest GCP region match). Used for latency-based or data-residency routing.
- **Failover (Primary-Backup)**: returns the primary target while it is healthy and the backup otherwise. Works with **health checks** on internal LBs (and external endpoints).
- **Health-checked routing**: answers include only healthy targets, using Cloud DNS health checks against ILB forwarding rules or external IPs.

### 6. Forwarding Zone
- A private zone that **forwards queries for a domain** (e.g., `corp.company.com`) to **target name servers** (on-prem DNS over VPN/Interconnect, or other resolvers).
- **Standard vs private routing**: with RFC1918 targets, traffic goes over the VPC through the hybrid link. Queries come **from `35.199.192.0/19`**, so on-prem firewalls must allow that range **and** the Cloud Router must advertise it to on-prem.

### 7. DNS Peering Zone
- A private zone that lets **VPC-A resolve names using VPC-B's DNS resolution order** (its private zones, forwarding and so on). No network peering is needed; it is DNS-only.
- Used in **hub-and-spoke**: spoke VPCs DNS-peer to the **hub VPC**, which holds the forwarding zones to on-prem. Centralized DNS without duplicating config in every spoke.

### 8. Response Policies (DNS Firewall / RPZ)
- **Policy-based overrides** of DNS answers for a VPC or GKE cluster, e.g. block a malicious domain (NXDOMAIN), or override `*.googleapis.com` to private IPs.
- Rules are evaluated **before** private zones. Useful for security (domain block lists) and for steering traffic without managing whole zones.

### 9. Server Policies (DNS Policies)
- **Inbound server policy**: creates **inbound forwarder IPs** in each subnet (from the subnet range) so **on-prem resolvers can forward queries into GCP** and resolve private zones.
- **Outbound server policy (alternative name servers)**: sends **all** VPC DNS queries to custom resolvers instead of Cloud DNS. Rarely used, because private zones would then be bypassed.
- **DNS logging**: a policy setting that logs queries from VMs in the VPC to Cloud Logging, for forensics and troubleshooting.

### 10. VPC Name Resolution Order and Internal DNS
- Every VM queries the metadata server **`169.254.169.254`**. Resolution order: **Response policies → private zones / forwarding / peering zones → Compute Engine internal DNS → public internet DNS**.
- **Compute Engine internal DNS**: automatic names like `VM.ZONE.c.PROJECT.internal` (zonal DNS, recommended over global DNS for reliability).

### 11. DNSSEC
- Cryptographically signs public zone records (**KSK/ZSK**, managed by Google with automatic key rotation) to prevent **DNS spoofing/cache poisoning**.
- Turning it on requires adding the **DS record at the registrar**. Turning it off needs care: **remove the DS record first**, or the domain stops resolving.

### 12. Cloud DNS for GKE
- A **replacement for kube-dns** in GKE: pod and service DNS resolution is served by Cloud DNS. There are no kube-dns pods to scale, giving lower latency and higher reliability.
- **Scopes**: *Cluster scope* (cluster-local `svc.cluster.local`), *Additive VPC scope* (services resolvable across the VPC, e.g. by other clusters).

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a public DNS zone and point a domain to a Load Balancer from the Console? Step by step.**
**A:** ☰ **Network services → Cloud DNS** → **+ CREATE ZONE**. **Zone type: Public**, enter a **Zone name** (`example-com`), **DNS name** (`example.com`), optionally turn **DNSSEC On** → **CREATE**. Copy the **4 NS records** from the zone details and update them at your **domain registrar**. Then click **+ ADD STANDARD** (record set) → DNS name `www`, **Resource record type: A**, TTL `300`, **IPv4 address** = the LB static IP → **CREATE**. Check with `dig www.example.com +short`.

**Q2. How do you create a private zone for internal service names?**
**A:** Cloud DNS → **+ CREATE ZONE** → **Zone type: Private** → Zone name `prod-internal`, DNS name `prod.internal.`. Under **Options: Default (private)** → **Networks**: select the VPC(s), or in Shared VPC the **host VPC** → **CREATE**. **+ ADD STANDARD** → `db` → A → the ILB/Cloud SQL private IP. VMs in those VPCs can now resolve `db.prod.internal`, and the name cannot be seen from the internet or from unauthorized VPCs.

**Q3. How do you set up bidirectional hybrid DNS between on-prem and GCP?**
**A:** **GCP → on-prem**: create a **forwarding zone** (`corp.company.com`) with the on-prem DNS IPs as targets. On-prem firewalls must allow **`35.199.192.0/19`**, and the Cloud Router must **advertise `35.199.192.0/19`** (custom advertisement). **On-prem → GCP**: create an **inbound server policy** on the VPC. It assigns forwarder IPs per subnet, and you configure on-prem conditional forwarders for `gcp.company.internal` to point to those IPs. In hub-and-spoke, put all of this in the **hub VPC**, and the **spokes use DNS peering zones** to the hub.

**Q4. How do you migrate a domain to Cloud DNS from another provider with zero downtime?**
**A:** 1) **Lower the TTLs** at the old provider (to 300s) 24–48h ahead. 2) Create the **public zone** in Cloud DNS and **import the records** (`gcloud dns record-sets import zonefile --zone-file-format`). 3) **Verify** with `dig @ns-cloud-x1.googledomains.com` that every record matches. 4) **Update the NS records at the registrar**. Keep the old provider live until NS caches expire (up to 48h). 5) If DNSSEC is used, **remove the old DS first**, migrate, then enable it on Cloud DNS and add the new DS. Raise TTLs afterwards.

**Q5. VMs can't resolve `*.googleapis.com` to private IPs inside the VPC-SC perimeter. How do you fix it?**
**A:** Create a **private zone `googleapis.com.`** bound to the VPC. Add an **A record `restricted.googleapis.com` → `199.36.153.4/30`** (4 IPs), or the PSC endpoint IP. Add a **CNAME `*.googleapis.com` → `restricted.googleapis.com.`**. Make sure **routes** to `199.36.153.4/30` go through the default internet gateway, and that firewall egress allows them. An alternative is a **response policy** that overrides only specific APIs. Check with `nslookup storage.googleapis.com` from the VM.

**Q6. How do you use DNS for a canary or blue-green migration between two environments?**
**A:** Create a **Weighted Round Robin routing policy** on the record (e.g., `api.example.com`): old LB IP weight 0.9, new LB IP weight 0.1. Use **low TTLs (30–60s)**. Shift weights gradually while watching SLIs, and roll back by resetting the weights. Know the limits: DNS caching makes the split **approximate and slow to roll back**. For precise, instant control, prefer **LB-level weighted traffic splitting** and use DNS for **coarse cross-LB or cross-provider migrations**.

**Q7. How do you implement DNS-based regional failover for an internal service?**
**A:** Create a **failover routing policy** on a private zone record. The **primary** is the internal LB forwarding rule in `asia-south1`, the **backup** is the ILB in `asia-south2`, and **health checking** is enabled. When the primary ILB backends become unhealthy, Cloud DNS returns the backup IP. Pair this with **low TTLs**, **global dynamic routing**, and replicated data layers. Test it in DR drills by draining the primary backends.

**Q8. Pods in GKE see slow or failed DNS lookups under load. What do you do?**
**A:** kube-dns is often the bottleneck (CPU throttling, conntrack races, `ndots:5` causing up to 5 lookups per query). Fixes: enable **Cloud DNS for GKE** (managed, no kube-dns pods) or **NodeLocal DNSCache** (a per-node caching agent). Lower `ndots` or use **FQDNs with a trailing dot** in app configs. Scale kube-dns with the autoscaler if you keep it. Watch DNS latency and error metrics and alert on SERVFAIL spikes.

**Q9. A user reports "site not reachable" right after a DNS change. How do you troubleshoot?**
**A:** 1) Ask the authoritative server directly: `dig @ns-cloud-a1.googledomains.com www.example.com`. If it is correct there, the problem is **resolver caching or TTL**, so wait out the old TTL. 2) Check **delegation**: `dig NS example.com +trace` should show the Google NS. 3) Check that **DNSSEC** is not broken (`dig +dnssec`, DS mismatch causes SERVFAIL). 4) Make sure the record type/value is correct (CNAME at the apex is invalid). 5) Check Cloud DNS **query logging** for private zones.

**Q10. How do you secure and govern DNS in a product company?**
**A:** Manage all zones and records as code (**Terraform, PR review**). Enable **DNSSEC** on public zones and add **CAA records** that limit which CAs may issue certs. Block **subdomain takeover** by auditing dangling CNAMEs/A records for deleted resources (automated scan). Use **response policies** as a DNS firewall for malicious domains and turn on **DNS query logging** for forensics. Restrict `roles/dns.admin` to the platform team, with app teams owning delegated subzones (`team.example.com`) through NS delegation.
