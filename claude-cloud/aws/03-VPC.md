# 3. Amazon VPC (Virtual Private Cloud)

## Main Service – Amazon VPC
VPC is a **logically isolated, software-defined virtual network** in one AWS Region that you define with your own CIDR range. It spans all **Availability Zones (AZs)** of the region, but each **subnet lives in exactly one AZ**. Traffic is controlled by **route tables** (where packets go) and by **Security Groups and NACLs** (what is allowed). Network layers are implemented on the AWS **Nitro** hypervisor/Hyperplane, so there is no appliance to size or patch. A good VPC design is the foundation of every EC2, EKS, RDS and Lambda-in-VPC workload.

---

## Entities and Sub-Entities

### 1. VPC and CIDR Blocks
- A VPC has a primary IPv4 CIDR (**/16 to /28**, e.g. `10.0.0.0/16`) and up to 5 secondary CIDRs (adjustable quota). CIDRs of **peered, TGW-connected or VPN-connected networks must not overlap**, so plan IP space centrally (**VPC IPAM**).
- Optional IPv6 CIDR (Amazon-provided /56 or BYOIP). A **default VPC** exists in every region (public subnets only). Delete or ignore it in production accounts.
- **Secondary CIDR `100.64.0.0/10`** is commonly used to give EKS pods a large non-routable range when `10.x` is exhausted.

### 2. Subnets (Public / Private / Isolated)
- A subnet is a CIDR slice inside **one AZ**. **AWS reserves 5 IPs per subnet** (network, VPC router, DNS, future use, broadcast). Design with at least 2–3 AZs.
- **Public subnet** = route table has `0.0.0.0/0 → Internet Gateway` (and instances have public/Elastic IPs). **Private subnet** = no direct IGW route, and egress goes via a NAT Gateway. **Isolated/data subnet** = no internet route at all (RDS, ElastiCache).
- Typical tiers per AZ: `public (ALB, NAT)`, `private-app (EC2/EKS nodes)`, `private-data (databases)`, optionally `tgw-attach` and `endpoint` subnets.

### 3. Route Tables
- Contain routes in `destination → target` form. The **most specific (longest prefix) route wins**. Every route table has an implicit **`local` route** for the VPC CIDR that cannot be removed.
- Each subnet is associated with exactly one route table (or the VPC **main route table** by default). Best practice: **explicit associations** and a separate table per tier/AZ (so each AZ uses its own NAT).
- Targets: IGW, NAT GW, VGW/TGW, peering connection, VPC endpoint, ENI, Egress-only IGW. **Gateway route tables** (edge associations) route traffic through inspection appliances.

### 4. Internet Gateway (IGW) and Egress-Only IGW
- **IGW** is a horizontally scaled, highly available, AWS-managed component (no bandwidth limit, no cost) that gives two-way internet access and does the 1:1 NAT for public IPv4 addresses.
- **Egress-only IGW** gives **IPv6 outbound-only** access (IPv6 addresses are public, so this is the "NAT" equivalent).
- Public IPv4 addresses are **charged per hour** (since 2024), so reduce public IPs and use private subnets plus ALB/NAT.

### 5. NAT Gateway
- A managed, **AZ-scoped** NAT that lets private subnets reach the internet outbound only (patches, third-party APIs). It lives in a **public subnet**, has an **Elastic IP**, and scales automatically (up to 100 Gbps). It is charged per hour plus per GB processed.
- For HA create **one NAT per AZ**, and route each private subnet to the NAT in its own AZ (avoids cross-AZ charges and AZ failure impact). **Private NAT Gateway** handles overlapping or on-prem private ranges.
- NAT data-processing cost is a classic cost trap. Reduce it with **VPC endpoints** (S3, ECR, STS, CloudWatch) so that traffic does not flow through NAT.

### 6. Elastic IP and ENI
- **Elastic IP (EIP)**: static public IPv4 address owned by the account, which can be remapped between instances or NAT gateways.
- **Elastic Network Interface (ENI)**: virtual NIC with a primary private IP, secondary IPs, security groups, MAC and an optional EIP. Lambda, RDS, interface endpoints, ELB nodes and EKS pods (VPC CNI) all consume ENIs and IPs, so watch subnet IP exhaustion.

### 7. Security Groups (SG)
- **Stateful**, instance/ENI-level virtual firewall. It has **allow rules only** (implicit deny). Return traffic is automatically allowed. Rules can reference **CIDRs, prefix lists or other security groups** (SG-to-SG referencing is the best practice).
- The default outbound is allow-all. A default SG exists in each VPC, so don't use it. Quotas: **60 inbound + 60 outbound rules per SG** and 5 SGs per ENI (adjustable).
- In EKS: **Security Groups for Pods** assign SGs to individual pods (via branch ENIs).

### 8. Network ACLs (NACL)
- **Stateless**, subnet-level filter with **numbered rules** (evaluated lowest first), supports both **allow and deny**. Because it is stateless, you must allow return traffic on **ephemeral ports (1024–65535)** explicitly.
- The default NACL allows everything. Use custom NACLs for coarse controls such as **blocking a malicious CIDR** (SGs can't deny), and rely on SGs for everyday rules.

### 9. VPC Endpoints (PrivateLink)
- **Gateway endpoints** (**S3 and DynamoDB only**): free, target in the route table via a **prefix list**, and support an **endpoint policy**.
- **Interface endpoints**: ENIs with private IPs in your subnets (powered by **PrivateLink**) for most AWS services (ECR, STS, SSM, CloudWatch, Secrets Manager) and for your own or SaaS services. They cost per hour per AZ plus per GB, support **private DNS**, SGs and endpoint policies.
- **Gateway Load Balancer endpoints** send traffic to third-party firewalls/inspection appliances. Cross-VPC service sharing via PrivateLink is covered in note #4.

### 10. DHCP Option Sets and VPC DNS
- **DHCP option set** defines the domain name, DNS servers and NTP for a VPC. VPC DNS (**Route 53 Resolver**, the `.2` address, e.g. `10.0.0.2` / `169.254.169.253`) resolves internal names and private hosted zones.
- Enable both **`enableDnsSupport`** and **`enableDnsHostnames`**, which are required for interface endpoints with private DNS and for private hosted zones. Hybrid DNS needs **Resolver inbound/outbound endpoints** (note #6).

### 11. VPC Flow Logs and Traffic Mirroring
- **Flow Logs** capture metadata (src/dst IP, ports, protocol, bytes, **ACCEPT/REJECT**) at the VPC, subnet or ENI level, and publish it to **CloudWatch Logs, S3 or Firehose**. They are essential for troubleshooting rejected traffic and security forensics. They do not capture packet payloads.
- **Traffic Mirroring** copies actual packets from an ENI to a monitoring appliance (NLB/ENI) for deep inspection.

### 12. Network Diagnostics and Inspection
- **Reachability Analyzer**: a static analysis of the path between two resources (shows the blocking SG/NACL/route). **Network Access Analyzer** finds unintended access paths.
- **AWS Network Firewall** (managed stateful/stateless firewall with Suricata rules, deployed in dedicated subnets) and **Route 53 Resolver DNS Firewall** provide egress filtering and domain allow/deny lists.

### 13. IPAM, Prefix Lists and BYOIP
- **VPC IP Address Manager (IPAM)** plans, tracks and allocates CIDRs across accounts and regions with org-wide pools, and prevents overlaps.
- **Managed Prefix Lists** are named sets of CIDRs that you reference in SGs and route tables and share through RAM. **BYOIP** brings your own public IP range.

### 14. Tenancy and Multi-Account Network Patterns
- VPC **instance tenancy** (`default` vs `dedicated`) is for compliance-driven hardware isolation (costly).
- **VPC sharing (via RAM)** lets a central network account own the VPC/subnets and share subnets with workload accounts, which keeps networking centralized. Hub-and-spoke patterns with Transit Gateway are in note #4.

---

## Interview Questions – Product-Company Mindset

**Q1. Design a production VPC for a three-tier application across 3 AZs.**
**A:** Use a `/16` (from IPAM) with 3 AZs and four subnet tiers per AZ: **public** (ALB, NAT Gateway), **private-app** (EC2/EKS nodes), **private-data** (RDS/ElastiCache with no internet route) and a small **endpoint/TGW** subnet. Add **one NAT per AZ** with per-AZ private route tables, **gateway endpoints** for S3/DynamoDB, and **interface endpoints** for ECR, STS, SSM and CloudWatch. Security: SG-to-SG rules (ALB SG → app SG → DB SG), **NACLs only for coarse blocks**, Flow Logs to S3, and everything in Terraform. Size the app subnets generously (`/20`), since EKS pods and Lambda ENIs consume many IPs.

**Q2. How do you create a VPC with public and private subnets from the console? Step by step.**
**A:** Open **VPC → Your VPCs → Create VPC** → choose **VPC and more**. Enter the **Name tag** prefix, **IPv4 CIDR** (`10.0.0.0/16`), **Number of AZs: 3**, **public subnets: 3**, **private subnets: 3**. For **NAT gateways** choose **1 per AZ** (or *In 1 AZ* for non-prod cost saving), and for **VPC endpoints** choose **S3 Gateway**. Keep DNS hostnames and DNS resolution ticked → **Create VPC**. The wizard creates the IGW, NATs, route tables and associations for you. Review them in **Route tables**.

**Q3. What makes a subnet "public"? An instance in it still can't reach the internet. Debug it.**
**A:** A subnet is public only when its route table has `0.0.0.0/0 → igw-xxx`. Checklist: the **IGW is attached** to the VPC → the subnet's **route table association** is correct → the instance has a **public IPv4/EIP** → the **SG outbound** allows the traffic → the **NACL** allows outbound and the ephemeral inbound return → the OS firewall/DNS is fine. **Reachability Analyzer** (**VPC → Reachability Analyzer → Create and analyze path**, source: instance, destination: Internet Gateway) points to the exact blocking component.

**Q4. Security Group vs NACL: differences and when do you use each?**
**A:** An SG is **stateful**, at the ENI level, allow-only and can reference other SGs, so it is the primary control. A NACL is **stateless**, at the subnet level, has numbered allow/deny rules and needs explicit ephemeral-port return rules, so we use it for coarse subnet-wide denies (e.g., block a bad CIDR) or compliance defense in depth. Evaluation: traffic must pass **both** NACL (subnet boundary) and SG (instance).

**Q5. Your AWS bill shows a large NAT Gateway data-processing cost. How do you reduce it?**
**A:** Find the top talkers with **VPC Flow Logs** (Athena) or **CloudWatch NAT metrics** (`BytesOutToDestination`). Typically the traffic is S3, ECR image pulls, DynamoDB or CloudWatch. Add a free **S3/DynamoDB gateway endpoint** and **interface endpoints** for ECR (api, dkr), STS, Logs and SSM, or use an ECR pull-through cache. Keep the traffic in the same AZ (NAT per AZ) to avoid cross-AZ charges, and use dual-stack/egress-only IGW for IPv6 traffic. Create a **Budget/Anomaly alert** for this line item.

**Q6. How do you create a gateway endpoint for S3 and make sure only your bucket is reachable through it?**
**A:** **VPC → Endpoints → Create endpoint** → **Service category: AWS services** → search `com.amazonaws.<region>.s3` and select the type **Gateway** → choose the **VPC** → tick the **route tables** of the private subnets → set **Policy: Custom** and allow only your buckets' ARNs → **Create endpoint**. The route table gets a prefix-list route automatically. To enforce it, add a bucket policy that denies access unless `aws:SourceVpce` matches this endpoint (and use the SCP/data-perimeter pattern for the org).

**Q7. How do you enable VPC Flow Logs and use them to find why a connection is rejected?**
**A:** Select the VPC (or subnet/ENI) → **Actions → Create flow log** → **Filter: All** (or Reject) → **Destination: Send to an S3 bucket** (cheaper) or CloudWatch Logs → choose a **custom log format** with `pkt-srcaddr`, `pkt-dstaddr`, `tcp-flags`, `flow-direction`, `az-id` → **Create flow log**. Query in Athena: filter `action='REJECT'` with the source and destination. A reject on the inbound request means an SG/NACL block, and a reject only on the return path points to a stateless **NACL** ephemeral-port problem.

**Q8. Your EKS cluster nodes run out of IP addresses. What are the options?**
**A:** The VPC CNI assigns a VPC IP to every pod, so a small subnet drains fast. Options: add a **secondary CIDR (`100.64.0.0/10`)** and enable **CNI custom networking** (pods use the secondary subnets), enable **prefix delegation** (`/28` prefixes per ENI, more pods per node), use **IPv6 clusters**, or add larger subnets. Prevent it by planning `/20` or bigger subnets per AZ and monitoring free IPs per subnet with CloudWatch/IPAM.

**Q9. How do you let private instances be managed (SSM) with no internet access and no bastion?**
**A:** Create **interface endpoints** for `ssm`, `ssmmessages` and `ec2messages` (plus `logs` and `s3` gateway endpoint if you use session logging) in the private subnets, with **private DNS enabled** and an SG that allows 443 from the instances. Attach an instance profile with `AmazonSSMManagedInstanceCore`. Use **Session Manager** (**Systems Manager → Session Manager → Start session**) with logging to S3/CloudWatch, so there is no open port 22, no bastion host and a full audit trail.

**Q10. How do you plan CIDRs for 200 accounts without conflicts, given future TGW/VPN connections?**
**A:** Use **VPC IPAM** with a top-level pool for the company (e.g., `10.0.0.0/8`), regional pools, and per-environment pools shared through **RAM**. VPC creation requests a fixed-size CIDR (e.g., `/20`) from the pool, so overlaps are impossible, and IPAM monitors usage and compliance. Reserve ranges for on-prem and partners, and use secondary `100.64.0.0/10` or private NAT for overlap that cannot be avoided.

**Q11. What is the difference between a gateway endpoint, an interface endpoint and a NAT Gateway for reaching S3?**
**A:** A **gateway endpoint** is a free route-table target for S3/DynamoDB (it works only inside the VPC, not from on-prem or other regions). An **interface endpoint** for S3 gives a private IP via PrivateLink, so it is reachable from on-prem over VPN/Direct Connect and from peered VPCs, but it costs per hour and per GB. A **NAT Gateway** sends traffic out to the public S3 endpoint and costs per GB processed. We default to a gateway endpoint inside the VPC and add an interface endpoint only when we need the private access from on-prem.

**Q12. How would you give a central network team control of networking while app teams own their workloads?**
**A:** Use a **Network account** that owns the VPCs and shares **subnets via AWS RAM** (**RAM → Create resource share → Subnets → principals: OU/account**). App teams launch EC2/EKS/RDS in the shared subnets from their own accounts, but cannot change route tables, NACLs or the VPC. Centralize egress (NAT/Network Firewall), DNS and Transit Gateway in the same account, and give app teams their own SGs. This keeps IP management, inspection and cost under platform control while teams stay autonomous.
