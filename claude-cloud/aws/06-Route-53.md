# 6. Amazon Route 53

## Main Service – Amazon Route 53
Route 53 is AWS's **highly available, globally distributed authoritative DNS service** (with a 100% availability SLA), plus **domain registration, health checking and DNS-based traffic management**. It answers queries from a global anycast network of name servers, supports **routing policies** (latency, weighted, failover, geo and others) and integrates natively with AWS resources through **Alias records**. For VPCs it also provides **Route 53 Resolver** for private DNS and hybrid (on-prem ↔ AWS) name resolution.

---

## Entities and Sub-Entities

### 1. Hosted Zones (Public and Private)
- A **hosted zone** is the container of DNS records for one domain (e.g., `example.com`). A **public hosted zone** answers internet queries and gets **4 name servers (NS)** that you must set at the registrar. **Private hosted zone (PHZ)** answers only inside the **associated VPCs**.
- **Split-horizon DNS**: the same domain name in a public zone and a private zone returns different answers (public IP externally and private IP internally). PHZ requires VPC settings **`enableDnsSupport` and `enableDnsHostnames`**.
- A PHZ can be associated with VPCs in other accounts/regions (via CLI/API `create-vpc-association-authorization` then `associate-vpc-with-hosted-zone`). Costs: about $0.50 per hosted zone per month plus per-query charges.

### 2. Records and Record Types
- Each record has a **name, type, value(s), TTL** and optionally a routing policy. Common types: **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias to another name, not allowed at the zone apex), **MX**, **TXT** (SPF, DKIM, domain verification), **NS**, **SOA**, **SRV**, **CAA** (restrict which CAs issue certificates), **PTR**, **DS** (DNSSEC).
- **TTL** controls caching. Lower it (e.g., 60 s) before a migration/cutover, and raise it after the cutover to cut query cost and latency.

### 3. Alias Records
- A Route 53-specific record type that **maps a name to an AWS resource** (ALB/NLB, CloudFront, API Gateway, S3 website, Global Accelerator, VPC endpoint, another Route 53 record). It works at the **zone apex** (`example.com`), queries to AWS targets are **free**, and it has no TTL (it follows the target).
- **Evaluate target health** makes Route 53 return the alias only if the target (e.g., ALB) is healthy. Prefer Alias over CNAME for AWS resources.

### 4. Routing Policies
- **Simple** (one or more values), **Weighted** (traffic split by weight, for canary/blue-green), **Latency-based** (to the region with lowest latency to the user), **Failover** (active-passive with a health check), **Geolocation** (by user's country/continent, for compliance or content localisation), **Geoproximity** (by distance with a **bias**, via Traffic Flow), **IP-based** (by client CIDR, e.g., send an ISP to a specific endpoint), **Multivalue answer** (up to 8 healthy records, simple client-side balancing).
- Policies can be **nested** (alias records that point to other policy record sets), e.g., latency → per-region weighted. Use **Traffic Flow (traffic policies)** to build them visually and version them.

### 5. Health Checks
- Route 53 health checkers (from multiple regions worldwide) probe an **endpoint** (HTTP/HTTPS/TCP, with an optional string match in the first 5,120 bytes), a **calculated health check** (AND/OR of other checks), or a **CloudWatch alarm** state (the only way to check **private** resources, since checkers are on the public internet).
- Interval: 30 s standard or 10 s fast. **Failure threshold** (default 3). Health check + routing policy = automated **DNS failover**. A private resource needs a CloudWatch alarm-based check (or a public NLB).
- Health status can trigger **SNS notifications** through the CloudWatch alarm.

### 6. Route 53 Resolver (VPC DNS)
- Every VPC has a built-in Resolver at the **VPC base + 2** address (`169.254.169.253`). It resolves **private hosted zones, VPC-internal names (`ip-10-0-1-5.ec2.internal`), VPC endpoints private DNS** and public names.
- **Inbound endpoint**: ENIs in your VPC that on-prem DNS servers can send queries to (on-prem → AWS). **Outbound endpoint** + **Forwarding rules**: send queries for specific domains (e.g., `corp.example.com`) to on-prem DNS servers (AWS → on-prem).
- **Rules can be shared via RAM** and associated to many VPCs. Endpoints should span at least 2 AZs, and are charged per ENI-hour.

### 7. Route 53 Resolver DNS Firewall and Query Logging
- **DNS Firewall**: rule groups with domain lists (AWS managed lists for malware/botnet or your own) that **ALLOW / BLOCK / ALERT** outbound DNS queries from the VPC. It blocks DNS exfiltration and command-and-control lookups.
- **Resolver query logging**: logs every DNS query made from the VPC (to CloudWatch Logs, S3 or Firehose). It is used for security forensics and for finding who is calling a deprecated name. **Public DNS query logging** also exists (the CloudWatch log group must be in `us-east-1`).

### 8. DNSSEC
- **DNSSEC signing** for public zones protects against DNS spoofing/cache poisoning. Route 53 uses a **KSK backed by an asymmetric KMS key** (in `us-east-1`) and manages the ZSK. After enabling, you add the **DS record** in the parent zone/registrar to establish the chain of trust.
- Operational risk: a mis-set DS record or an expired/deleted KMS key breaks resolution for the whole domain, so monitor with the `DNSSECInternalFailure` and `DNSSECKeySigningKeysNeedingAction` metrics.

### 9. Domain Registration and Delegation
- Route 53 is an **ICANN-accredited registrar**: register/transfer domains, auto-renew, domain lock and WHOIS privacy. A domain can be registered at any registrar and hosted in Route 53, which only needs the NS records updated.
- **Subdomain delegation** is common in multi-account setups. The root zone (`example.com`) owns the NS records for `dev.example.com`, which are delegated to a hosted zone in the dev account, so teams manage their own DNS.

### 10. Application Recovery Controller (ARC)
- **Routing controls** (on/off switches with safety rules) that shift traffic between cells/regions during failures through **ARC health checks**, and a highly available **cluster of 5 regional endpoints** for the data plane. **Readiness checks** audit that the standby region has the same quotas and capacity.
- It is for **DR and multi-region failover** of critical systems, because it works without depending on the control-plane availability of one region.

### 11. Integration with Kubernetes and Certificates
- **ExternalDNS** (in EKS) creates and updates Route 53 records automatically from `Ingress`/`Service` annotations (needs IAM through IRSA/Pod Identity, and a hosted zone filter). **cert-manager** can complete the **DNS-01 challenge** in Route 53 to issue Let's Encrypt certificates (wildcards).
- **ACM DNS validation** adds a CNAME in the hosted zone (one-click with Route 53), and keeps the certificate renewed automatically.

### 12. Operational Aspects and Limits
- Max **10,000 records per hosted zone** (adjustable), the **DNS propagation** speed depends on TTL, and Route 53 updates its name servers in **~60 seconds** (change status `PENDING → INSYNC`).
- Use **Terraform** (`aws_route53_zone`, `aws_route53_record`) with state and PR review. Protect critical zones with **IAM policies/SCPs** (deny `route53:DeleteHostedZone`, `ChangeResourceRecordSets` for non-platform roles) to avoid accidental or malicious changes (**subdomain takeover** risk with dangling records).
- **CloudWatch metrics**: `DNSQueries`, `HealthCheckStatus`, `HealthCheckPercentageHealthy`, `ConnectionTime`.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a public hosted zone and point a domain to an ALB? Step by step.**
**A:** **Route 53 → Hosted zones → Create hosted zone** → enter the **Domain name** (`example.com`), **Type: Public hosted zone** → **Create hosted zone**. Copy the **4 NS values** into your registrar's name server settings (if registered elsewhere). Then **Create record** → **Record name** `app` (or blank for the apex) → **Record type A** → turn on **Alias** → **Route traffic to: Alias to Application and Classic Load Balancer** → pick the region and the ALB → keep **Evaluate target health** on → **Create records**. Verify with `dig app.example.com`.

**Q2. Why Alias instead of CNAME? When can't you use CNAME?**
**A:** A **CNAME can't coexist at the zone apex** (`example.com`) because the apex must hold the SOA/NS records, while an **Alias** is an A/AAAA-type record that works at the apex. Alias queries to AWS resources are **free**, there's no TTL to manage (it follows the target's IP changes), and it supports **Evaluate target health**. Use CNAME only for non-AWS targets in subdomains, and use Alias for ALB/CloudFront/API Gateway.

**Q3. Design multi-region active-active with automatic failover using Route 53.**
**A:** Deploy the stack in two regions, each with its own ALB. Create **latency-based alias records** (`api.example.com`), one per region, each with **Evaluate target health** or a **Route 53 health check** that probes a deep `/health` endpoint. Users go to the nearest healthy region, and if a region fails its record is withdrawn automatically. Keep **TTL low (30–60 s)**, replicate data (DynamoDB Global Tables/Aurora Global), and for critical systems use **ARC routing controls** so that failover doesn't rely on one region's control plane. Test with **game days** (FIS).

**Q4. How do you configure active-passive failover? Click by click.**
**A:** First **Route 53 → Health checks → Create health check** → name, **Endpoint** (domain/IP, HTTPS, port, path `/health`), **Advanced: request interval 10 s, failure threshold 3** → optionally **Create alarm** → **Create**. Then **Hosted zones → Create record** → name `api`, type A, **Routing policy: Failover**, **Failover record type: Primary**, alias/value of the primary, **Health check ID**, record ID `primary` → **Add another record** with **Secondary** (e.g., a static S3 maintenance page or the DR ALB) → **Create records**. Test by failing the primary's health endpoint.

**Q5. How do you do a gradual migration/canary using DNS?**
**A:** Create two **weighted** records with the same name `app.example.com`: old (weight 95) and new (weight 5), each with a unique **Set ID** and health check. Increase the weights stepwise (5 → 25 → 50 → 100) while monitoring the error rate and latency. Lower the **TTL (60 s)** before starting, as resolver caching delays shifts. DNS weighting is approximate (client caching) and is not session-aware, so for precise L7 splitting use **ALB weighted target groups** or a service mesh.

**Q6. How do you set up private DNS across multiple VPCs/accounts and with on-prem?**
**A:** Create a **private hosted zone** (**Create hosted zone → Type: Private hosted zone → select Region + VPC**) such as `internal.example.com`, and associate the other VPCs (cross-account: create the association authorization from the owner account, then associate from the other account via CLI). For on-prem: create a Resolver **inbound endpoint** (**Route 53 → Resolver → Inbound endpoints → Create** → VPC, SG allowing TCP/UDP 53, two IPs in two AZs) so that on-prem DNS forwards `internal.example.com` to it, and an **outbound endpoint + forwarding rule** (**Resolver → Rules → Create rule → Forward**, domain `corp.example.com`, target IPs on-prem) so AWS can resolve on-prem names. Share the rules via **RAM**.

**Q7. A record was changed, but some users still hit the old IP. Why, and how do you prevent it?**
**A:** Resolvers and clients **cache the answer for the TTL** (and some ignore low TTLs, and JVM caching `networkaddress.cache.ttl` can be forever). Prevention: **lower the TTL (e.g., 60 s) at least one old-TTL period before the change**, make the change, verify with `dig @ns-xxx.awsdns` (authoritative) vs public resolvers, and then raise the TTL. For apps, configure DNS cache limits (JVM, nginx resolver), and for instant cutovers prefer load-balancer-level switching (weighted target groups) over DNS.

**Q8. How do you secure DNS: prevent exfiltration, spoofing and subdomain takeover?**
**A:** **Exfiltration/C2**: attach **Resolver DNS Firewall** rule groups (AWS managed malware domain lists + allow-list for strict environments) to VPCs through **Route 53 → Resolver → DNS Firewall → Rule groups**, and enable **Resolver query logging**. **Spoofing**: enable **DNSSEC signing** for public zones and add the DS record at the registrar. **Subdomain takeover**: automate cleanup of dangling CNAME/alias records (when the S3 bucket/CloudFront/Elastic Beanstalk target is deleted), and restrict who can change records with IAM/SCP and Config rules. Also set **CAA** records to limit certificate issuers.

**Q9. How do teams in different accounts manage their own subdomains safely?**
**A:** The platform account owns `example.com`. Each team gets a hosted zone in its own account (`payments.example.com`), and the platform adds an **NS record** set in the parent zone with the child zone's four name servers (**Create record → type NS → paste the four values**). Teams then self-serve records in their own zone, using ExternalDNS/Terraform, while IAM/SCPs limit what the parent zone allows. The delegation is managed as code, and an alarm monitors unexpected NS or apex changes.

**Q10. How do you automate DNS for Kubernetes workloads on EKS?**
**A:** Deploy **ExternalDNS** with `--provider=aws`, `--domain-filter=example.com`, `--txt-owner-id=<cluster>` and an IAM role (IRSA/Pod Identity) allowing `route53:ChangeResourceRecordSets` on the zone and `ListHostedZones/ListResourceRecordSets`. It watches Ingress/Service objects (`external-dns.alpha.kubernetes.io/hostname`) and creates alias A records plus TXT ownership records automatically. Combine it with the **AWS Load Balancer Controller** (ALB) and **cert-manager** (DNS-01) or ACM for end-to-end automatic DNS and TLS. Use a `policy=upsert-only` or `sync` choice deliberately to avoid accidental deletions.

**Q11. What are the Route 53 health check limits, and how do you check a private endpoint?**
**A:** Route 53 health checkers are **on the public internet**, so they can't reach private IPs or internal ALBs. For private resources create a **CloudWatch alarm** (e.g., on `UnHealthyHostCount` or a Synthetics canary result) and a Route 53 health check of type **"State of CloudWatch alarm"** (**Create health check → Monitor the state of a CloudWatch alarm**). Remember to allow the Route 53 health checker IP ranges for public endpoints, and to use **calculated health checks** to combine signals and avoid flapping (set the **inverted** option or thresholds carefully).

**Q12. How would you decide between Route 53 failover, Global Accelerator and CloudFront for multi-region resilience?**
**A:** **Route 53** is DNS-based, so failover speed is bound by TTL and resolver caching (30–120 s), and it is cheap and flexible with rich routing policies. **Global Accelerator** gives **2 static anycast IPs** and moves traffic at the network layer in **seconds** (no DNS caching), and it's ideal for TCP/UDP and non-cacheable APIs/gaming. **CloudFront** is for caching/edge delivery with **origin failover** groups. For the most critical systems, combine them: CloudFront or GA at the edge, health-checked regional ALBs, and **ARC** for controlled, tested failover.
