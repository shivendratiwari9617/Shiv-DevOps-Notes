# 5. Cloud NAT and Cloud Router

## Main Service – Cloud Router
Cloud Router is a fully managed, distributed **BGP control-plane** service. It **exchanges routes dynamically** between your VPC and peer networks (HA VPN, Interconnect, Router appliance/NCC). It is **not in the data path**: it only programs learned routes into the VPC's SDN (Andromeda). It is regional, and with **global dynamic routing mode** the learned routes spread to all regions. Cloud NAT also runs on top of a Cloud Router as its configuration anchor.

## Main Service – Cloud NAT
Cloud NAT is a **software-defined, distributed** managed NAT (no proxy VMs and no chokepoint). It lets resources **without external IPs** (VMs, GKE nodes/pods, serverless with VPC egress) make **outbound** connections to the internet or other networks. NAT is done in Andromeda on each host, so it scales automatically and has **no single point of failure**. It allows **egress only**: unsolicited inbound connections are never allowed.

---

## Entities and Sub-Entities – Cloud Router

### 1. Cloud Router Resource
- A regional resource bound to **one VPC and one region**, identified by a **private ASN** (64512–65534 or 4200000000–4294967294) for BGP.
- Has **two software tasks** across Google's infrastructure for HA. In-place maintenance is handled with **BGP graceful restart**.

### 2. BGP Sessions (BGP Peers)
- A BGP peering between Cloud Router and a peer (on-prem router, other cloud, or appliance) over a **VPN tunnel** or **Interconnect VLAN attachment**, using link-local `169.254.x.x/30` addresses.
- **Peer ASN, advertised route priority (MED), BFD**: BFD gives **sub-second failure detection** (instead of a 60s hold timer), which matters for fast failover on Interconnect.
- **MD5 authentication**: optional per-session authentication, often required by enterprise network teams.

### 3. Interfaces
- A logical interface on the Cloud Router attached to a VPN tunnel or VLAN attachment, carrying the BGP link-local IP. Each BGP session uses one interface.

### 4. Route Advertisement
- **Default mode**: advertises **all subnet routes** of the VPC (all regions in global mode, local only in regional mode).
- **Custom mode**: advertise specific **custom IP ranges** (e.g., a PSA range for Cloud SQL, a summary aggregate, or `199.36.153.4/30` for restricted Google APIs to on-prem).
- **Custom learned routes**: manually inject routes as if they were learned from a peer (useful with Router appliances).

### 5. Learned Routes and Dynamic Routing Mode
- Routes received from peers are installed as **dynamic routes** in the VPC route table. They follow longest prefix match, then priority/MED.
- **Regional mode**: learned routes are usable only by resources in the same region. **Global mode**: usable in every region, with an inter-region cost added to MED. Set this at the VPC level.
- **Route policies / import-export filters**: control which prefixes are accepted or advertised, e.g. to avoid route leaks from on-prem.

---

## Entities and Sub-Entities – Cloud NAT

### 6. NAT Gateway
- A NAT config attached to a **Cloud Router in a specific region/VPC**. One gateway serves subnets in **that region only**, so you need **one NAT per region** where workloads run.
- **Public NAT**: private IP → public internet. **Private NAT**: private-to-private translation for **overlapping CIDRs** between VPCs/NCC spokes or hybrid networks.

### 7. Source Subnet Mapping
- Chooses which ranges use NAT: **all subnets, all primary + secondary ranges** (covers GKE pods), or **specific subnets/ranges**.
- VMs that have an external IP **do not use NAT** for that NIC. NAT applies only to resources without a public IP.

### 8. NAT IP Address Allocation
- **Automatic**: Google allocates and scales the external IPs. They can change, which is a problem if partners **allowlist your egress IPs**.
- **Manual**: you reserve **static external IPs** and assign them. Required for stable partner allowlisting. You must also plan capacity (ports per IP).
- **Drain NAT IPs**: gracefully take an IP out of service without dropping existing connections (used for IP rotation).

### 9. Port Allocation
- Each NAT IP has **64,512 source ports** (1024–65535). Each VM gets a slice of ports per destination IP:port/protocol.
- **Static port allocation**: a fixed **min ports per VM** (default 64). Simple, but high-connection workloads can hit **port exhaustion**.
- **Dynamic Port Allocation (DPA)**: starts at the minimum and **scales up per VM to the max** (e.g., 32 → 65536) based on demand. Recommended for GKE and bursty microservices.
- **Endpoint-Independent Mapping (EIM)**: reuses the same IP:port for a source regardless of destination (needed by some P2P/gaming apps). It limits port reuse, so it is often **disabled with DPA**.

### 10. NAT Timeouts
- Idle timeouts per protocol: **TCP established (default 1200s)**, TCP transitory (30s), TCP TIME_WAIT (120s), UDP (30s), ICMP (30s).
- Lowering **TCP TIME_WAIT** frees ports faster for high-churn short-lived connections, which reduces port exhaustion.

### 11. NAT Rules (Rules-based NAT)
- Choose **which NAT IP to use based on destination** (CEL match, e.g. `destination.ip == '203.0.113.10'`). Used when one partner allowlists IP-A and another allowlists IP-B.

### 12. NAT Logging and Metrics
- **Logs**: `TRANSLATIONS_ONLY`, `ERRORS_ONLY` or ALL, written to Cloud Logging (shows VM, NAT IP/port, destination).
- **Key metrics**: `nat/dropped_sent_packets_count` (reason **OUT_OF_RESOURCES** = port exhaustion), `nat/allocated_ports`, `nat/port_usage`, `nat/open_connections`. **Alert on OUT_OF_RESOURCES drops.**

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Cloud NAT gateway from the Console? Step by step.**
**A:** ☰ **Network services → Cloud NAT** → **CREATE CLOUD NAT GATEWAY**. Enter a **Gateway name**, select the **Network** and **Region**. Under **Cloud Router**, choose **Create new router** → give it a name → **CREATE**. **NAT type: Public**. Under **Source** (internal), choose **Primary and secondary ranges for all subnets** (to include GKE pods). Under **Cloud NAT IP addresses**, choose **Manual** → **reserve static IPs** if partners need allowlisting. Open **ADVANCED CONFIGURATIONS**: enable **Dynamic port allocation**, enable **Logging (Errors only)** → **CREATE**.

**Q2. How do you create a Cloud Router for HA VPN BGP from the Console?**
**A:** ☰ **Network Connectivity → Cloud Routers** → **+ CREATE ROUTER**. Enter a Name, select the **Network** and **Region**, set a **Google ASN** (e.g., 65001). Set **BGP peer keepalive** (20s default). Choose **Advertise all subnets** (default) or **Create custom routes** to also advertise extra ranges (e.g., PSA range) → **CREATE**. BGP sessions are added when you create the VPN tunnels/VLAN attachments: **ADD BGP SESSION** with the peer ASN and link-local IPs, and **enable BFD**.

**Q3. Partners need to allowlist our egress IPs. How do you design this?**
**A:** Use Cloud NAT with **manual allocation of reserved static external IPs**. Calculate the count: `required IPs = (VMs × min ports per VM) ÷ 64,512`, with headroom. For different partners needing different IPs, use **NAT rules** (destination-based IP selection). Use **one NAT gateway per region** with stable IPs, and document them. Rotate IPs safely by **adding the new IP, sharing it with partners, then draining the old IP**. Never rely on automatic allocation for allowlisted flows.

**Q4. GKE pods get intermittent connection timeouts to an external API. NAT is suspected. How do you troubleshoot?**
**A:** Check the metric **`nat/dropped_sent_packets_count` with reason OUT_OF_RESOURCES**: that is **port exhaustion**. Many pods on a node share the node's port allocation when calling the **same destination IP:port**. Fixes: enable **Dynamic Port Allocation** (raise max ports), **add more NAT IPs**, lower **TCP TIME_WAIT** timeout, disable EIM, and use **HTTP keep-alive/connection pooling** in the app. Enable NAT **ERRORS_ONLY logs** to confirm which VMs are affected.

**Q5. Why use Cloud NAT instead of giving VMs external IPs or running NAT VMs?**
**A:** **Security**: no public IPs on workloads means no inbound attack surface. You can enforce Org Policy `compute.vmExternalIpAccess`. **Reliability**: Cloud NAT is distributed in the SDN with **no SPOF and no bandwidth bottleneck**, unlike NAT instances that need HA scripts, patching and scaling. **Operations**: fully managed, with built-in logging/metrics and centralized egress IPs. NAT VMs only make sense for **deep packet inspection** egress (better handled by Secure Web Proxy/NGFW).

**Q6. Does Cloud NAT allow inbound traffic? How do you expose a private VM?**
**A:** **No**. Cloud NAT is egress-only and only allows response traffic for connections started from inside. To expose a private workload, use a **Load Balancer** (external Application/Network LB) with the private VMs as backends. For admin access, use **IAP TCP forwarding** (SSH/RDP), no public IP needed. For partners or other VPCs, use **PSC**. This keeps a zero-public-IP posture on compute.

**Q7. On-prem cannot reach Cloud SQL private IP over VPN, even though BGP is up. Why?**
**A:** Cloud SQL lives in a Google-managed VPC reached through **PSA VPC peering**. By default, the PSA range is **not advertised** to on-prem, and peering does not export the routes onward. Fix: 1) On the Cloud Router, use **custom route advertisement** to also advertise the **PSA allocated range**. 2) Enable **export custom routes** on the `servicenetworking` peering so the producer VPC knows how to return traffic to on-prem. Also check on-prem firewalls and VPC firewall rules.

**Q8. How do you design hybrid connectivity routing for HA across two regions?**
**A:** Set the VPC to **global dynamic routing**. Use HA VPN/Interconnect in **two regions**, each with its own **Cloud Router (unique ASN or the same ASN by design)** and **BFD enabled**. Control path preference with **advertised route priority (MED)**: primary region gets a lower MED, secondary a higher one, which gives **active/passive**. Equal MED gives **ECMP active/active**. On-prem should advertise summarized routes with matching preferences. Test failover by shutting down tunnels or attachments during game days.

**Q9. How do you monitor and alert on Cloud NAT and Cloud Router health?**
**A:** NAT: alert on **`dropped_sent_packets_count` (OUT_OF_RESOURCES / ENDPOINT_INDEPENDENCE_CONFLICT)**, port utilization above 80% of max, and NAT IP count. Router: alert on **BGP session state = down** (`router/bgp/session_up`), changes in learned route count (route leak or withdrawal), and **VPN tunnel status**. Build a hybrid-connectivity dashboard in Cloud Monitoring that pages on-call through PagerDuty. Add **Connectivity Tests** to post-change validation.

**Q10. What is Private NAT and when do you use it?**
**A:** **Private NAT** translates **private-to-private** traffic. It lets subnets with **overlapping or non-routable CIDRs** (e.g., Class E pod ranges, M&A networks with duplicate 10.x space) talk to other VPCs (through **NCC spokes**) or on-prem (through hybrid NAT). Set it up with **Cloud NAT → CREATE → NAT type: Private** and pick the source subnets, NCC hub or hybrid destination. This avoids a costly re-IP during acquisitions or IP exhaustion events.
