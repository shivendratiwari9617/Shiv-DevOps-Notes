# 5. Elastic Load Balancing (ALB, NLB, GWLB)

## Main Service – Elastic Load Balancing (ELB)
ELB is a managed, **highly available and auto-scaling** service that distributes incoming traffic across targets (EC2, IPs, containers, Lambda) in **multiple AZs**, and only sends traffic to **healthy** targets. There are three modern types: **Application Load Balancer (ALB, Layer 7)**, **Network Load Balancer (NLB, Layer 4)** and **Gateway Load Balancer (GWLB, Layer 3 plus GENEVE)**. The Classic Load Balancer is deprecated for new designs. Under the hood, ELB creates **load balancer nodes (ENIs) in each enabled AZ**, and DNS resolves to those node IPs.

---

## Entities and Sub-Entities

### 1. Load Balancer Types (when to use which)
- **ALB (L7)**: HTTP/HTTPS/gRPC/WebSocket, content-based routing, TLS termination, WAF, OIDC/Cognito auth. Best for web apps, microservices and **EKS Ingress**.
- **NLB (L4)**: TCP/UDP/TLS, millions of requests/s, ultra-low latency, **static IP/Elastic IP per AZ**, preserves client source IP. Best for non-HTTP protocols, gaming, IoT, databases and **PrivateLink** services.
- **GWLB (L3)**: transparent insertion of third-party **virtual appliances** (firewalls, IDS/IPS) using the **GENEVE protocol on port 6081**, acting as a transparent bump-in-the-wire gateway plus a load balancer.

### 2. Scheme, IP Type and Subnet Mappings
- **Internet-facing** (public IPs, in public subnets) vs **internal** (private IPs only). IP address type: **IPv4**, **dualstack** (IPv4 + IPv6).
- You pick **at least 2 AZs** (one subnet per AZ). The LB scales by adding nodes, so each subnet needs free IPs (at least /27 recommended). The DNS name (`xxx.region.elb.amazonaws.com`) is the stable entry point, and you map your domain via Route 53 **alias record**.

### 3. Listeners
- A listener checks for connection requests on a **protocol and port** (e.g., HTTPS:443) and has **rules** with default action. ALB supports HTTP, HTTPS, (and gRPC over HTTPS). NLB supports TCP, UDP, TLS, TCP_UDP.
- **TLS termination** uses certificates from **ACM** (or IAM/imported), with **SNI** for multiple domains and a **security policy** (e.g., `ELBSecurityPolicy-TLS13-1-2-2021-06`) to define allowed protocols/ciphers. Supports **mutual TLS (mTLS)** on ALB.

### 4. Listener Rules and Actions (ALB)
- Rules are evaluated by **priority** and use **conditions**: host header, path pattern, HTTP header, query string, HTTP method and source IP.
- **Actions**: `forward` (to one or **weighted** target groups), `redirect` (e.g., HTTP→HTTPS 301), `fixed-response` (maintenance page), `authenticate-oidc` / `authenticate-cognito` (offload login to the ALB).
- Examples: `api.example.com → api-tg`, `/static/* → static-tg`, header `x-canary: true → canary-tg`.

### 5. Target Groups
- A logical group of targets with its own **protocol/port, health check and attributes**. **Target types**: **instance** (by instance ID), **ip** (any routable IP, including pods, on-prem via DX/VPN), **lambda** (ALB only), **alb** (NLB can front an ALB for a static IP).
- Key attributes: **deregistration delay** (connection draining, default 300 s), **slow start** (ramp up new targets), **stickiness** (LB cookie or app cookie), **load-balancing algorithm** (round robin, **least outstanding requests**, weighted random with anomaly mitigation), **preserve client IP** (NLB).
- **EKS**: the AWS Load Balancer Controller registers **pod IPs directly** (target-type `ip`) to skip the extra kube-proxy hop.

### 6. Health Checks
- The LB sends periodic probes (protocol, path, port, interval, timeout, **healthy/unhealthy thresholds**, success codes like `200-399`). Unhealthy targets are removed from rotation, and if **all** targets are unhealthy, the LB **fails open** and sends to all targets.
- Health check path must be lightweight and check true readiness (dependency awareness without cascading failures). Align with the Kubernetes readiness probe and the ASG health check (ELB health check type).

### 7. Cross-Zone Load Balancing
- Lets each LB node distribute traffic to targets in **all AZs**, not only its own. **ALB: always on** (no cross-AZ charge). **NLB/GWLB: off by default** (enable it, and inter-AZ data charges apply).
- Without it, uneven target counts per AZ cause **hot spots**. The best practice is to have **equal capacity per AZ**.

### 8. Security Groups for Load Balancers
- **ALB** has an SG (inbound 80/443 from the internet or CIDR, outbound to the app). The recommended chain is `ALB SG → app SG (allow only from ALB SG) → DB SG`. **NLB** now also supports SGs (older NLBs don't, and they pass client IP to the target SG).
- With NLB + client IP preservation, targets see the real client IP, so the target SG/NACL must allow the client CIDRs (or use `proxy protocol v2`).

### 9. Integration: AWS WAF, Shield and Global Accelerator
- **AWS WAF** can be attached to ALB (web ACL with managed rule groups, rate-based rules, bot control) to block SQLi/XSS and bad IPs. **Shield Standard** is automatic, and **Shield Advanced** adds DDoS response and cost protection.
- **Global Accelerator**: two **static anycast IPs** in front of ALB/NLB/EC2 for global, fast failover and TCP/UDP acceleration (note #7 covers CloudFront for caching content).

### 10. Observability: Access Logs and Metrics
- **Access logs** (per-request, to **S3**), **connection logs** (TLS details), and **request tracing** (`X-Amzn-Trace-Id`). Headers added: `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Port`.
- **CloudWatch metrics**: `RequestCount`, `TargetResponseTime`, `HTTPCode_ELB_5XX_Count` (LB-generated), `HTTPCode_Target_5XX_Count` (app-generated), `HealthyHostCount/UnHealthyHostCount`, `ActiveConnectionCount`, `RejectedConnectionCount`, `TargetTLSNegotiationErrorCount`. These are the base for **SLIs** (availability, latency).

### 11. Connection and Timeout Behaviour
- ALB **idle timeout default 60 s** (keep the app's keep-alive timeout **greater than** the ALB idle timeout, otherwise you will see sporadic 502s). NLB idle timeout is 350 s for TCP, 120 s for UDP.
- ALB supports **HTTP/2, gRPC, WebSockets**, desync mitigation mode, and header handling options (`drop invalid headers`). The request body limit is not capped, but the header size is (64 KB).

### 12. Deployment Patterns with ELB
- **Blue/green and canary**: two target groups behind one listener rule with **weighted forward** (e.g., 95/5 → 50/50 → 0/100), and instant rollback by flipping weights. CodeDeploy and Argo Rollouts integrate with this.
- **ASG integration**: attach the target group to an Auto Scaling group (health check type `ELB`), and use **Instance Refresh** for rolling updates, while **deregistration delay** drains connections.

### 13. Kubernetes Integration (AWS Load Balancer Controller)
- Runs in EKS (with IRSA/Pod Identity IAM permissions). **Ingress → ALB** (annotations: `alb.ingress.kubernetes.io/scheme`, `target-type: ip`, `certificate-arn`, `group.name` to **share one ALB across many Ingresses**). **Service `type: LoadBalancer` with `loadBalancerClass: service.k8s.aws/nlb` → NLB**.
- **TargetGroupBinding** CRD binds a Kubernetes Service to an existing target group. The **pod readiness gate** makes sure that pods are healthy in the target group before old pods are terminated (zero-downtime rollouts).

---

## Interview Questions – Product-Company Mindset

**Q1. ALB vs NLB vs GWLB: how do you choose?**
**A:** **ALB** for HTTP/HTTPS/gRPC with host/path routing, WAF, OIDC auth and microservices/EKS Ingress. **NLB** for TCP/UDP/TLS with ultra-low latency, millions of connections, **static/Elastic IPs** (partners whitelist the IPs), client IP preservation and as the front for **PrivateLink**. **GWLB** to scale third-party firewalls/IPS transparently (GENEVE) in a central inspection VPC. A common pattern: **NLB → ALB** when you need both static IPs and L7 routing.

**Q2. How do you create an internet-facing ALB with HTTPS from the console? Step by step.**
**A:** **EC2 → Load Balancers → Create load balancer → Application Load Balancer → Create**. Enter the name, **Scheme: Internet-facing**, IP type IPv4, select the **VPC** and **at least 2 AZs with public subnets**, and choose/create the **security group** (allow 80 and 443). In **Listeners and routing**, add **HTTPS:443**, click **Create target group** (type **Instances** or **IP**, protocol HTTP, port, health check path `/health`) → register targets → back at the ALB select this target group. Choose the **ACM certificate** and the TLS security policy → **Create load balancer**. Then add an HTTP:80 listener with a **redirect to HTTPS** action, and a Route 53 **alias** record to the ALB.

**Q3. Users randomly get 502 or 504 errors through the ALB. How do you troubleshoot?**
**A:** First split the **ELB-generated** (`HTTPCode_ELB_5XX`) from the **target-generated** (`HTTPCode_Target_5XX`) errors. **502** = bad gateway: the target closed the connection, sent a malformed response or **keep-alive timeout is lower than the ALB's idle timeout (60 s)**, so raise the app keep-alive above it. **503** = no healthy targets. **504** = the target did not respond within the idle timeout (slow backend, SG/NACL blocking, overloaded DB). Check the **access logs** (`elb_status_code`, `target_status_code`, `target_processing_time`), target health reason codes, and target SG rules from the ALB SG.

**Q4. How do you implement a zero-downtime canary or blue/green release behind ALB?**
**A:** Create two target groups (`app-blue`, `app-green`). On the HTTPS listener, edit the rule → **Forward to target groups** → add both with **weights** (e.g., 95/5) and optionally enable **group stickiness**. Watch `TargetResponseTime`, 5XX and business SLIs in CloudWatch, then shift to 50/50 → 100% (automatable via **CodeDeploy** or **Argo Rollouts**/Flagger). Rollback = set weights back to 100/0 instantly. Keep the **deregistration delay** large enough to drain in-flight requests.

**Q5. How do you expose an EKS application using ALB? What do you need?**
**A:** Install the **AWS Load Balancer Controller** (Helm) with an IAM role via **IRSA/Pod Identity**. Tag the subnets (`kubernetes.io/role/elb=1` for public, `kubernetes.io/role/internal-elb=1` for private). Create an `Ingress` with `ingressClassName: alb` and annotations: `alb.ingress.kubernetes.io/scheme: internet-facing`, `target-type: ip`, `certificate-arn`, `healthcheck-path` and `group.name` (share one ALB across many services to cut cost). The controller creates the ALB, listeners, rules and target groups, and registers pod IPs directly. Enable the **pod readiness gate** for zero-downtime rollouts.

**Q6. A partner needs to whitelist a fixed IP for your API. How do you do it?**
**A:** ALB IPs change, so use an **NLB with Elastic IPs** (one per AZ) in front. If you still need L7 routing/WAF, use **NLB → ALB** (target type `alb`). Another option is **Global Accelerator** with 2 static anycast IPs in front of the ALB, which also gives fast regional failover. In the console: create an NLB (**EC2 → Load Balancers → Create → Network Load Balancer**), under **Network mapping** select each subnet and **Use an Elastic IP address**, and then add a listener with the ALB target group.

**Q7. What is cross-zone load balancing, and why is it important for cost and balance?**
**A:** Each LB node normally sends only to targets in its own AZ, and with uneven counts (e.g., 2 targets in AZ-a, 8 in AZ-b) the small AZ gets overloaded. With **cross-zone enabled** every node spreads over all targets equally. It is always on for ALB (no charge), while on **NLB/GWLB it is off by default** and enabling it adds inter-AZ data charges. Option: keep capacity equal per AZ and leave it off for cost, or turn it on when AZ skew is expected (EKS pods spread unevenly).

**Q8. How do you secure traffic end-to-end and protect the app from attacks at the ALB?**
**A:** Terminate TLS 1.2/1.3 with an **ACM certificate** and a modern security policy, re-encrypt to the targets (HTTPS target group, or mTLS/service mesh) if compliance requires. Attach **WAF** (**WAF & Shield → Web ACLs → Create → Add AWS resources → ALB**) with managed rule groups (Core, SQLi, IP reputation), rate-based rules and bot control. Restrict the target SG to the ALB SG only, enable access logs to S3 and WAF logs, use **Shield Advanced** for critical apps, and drop invalid headers (`routing.http.drop_invalid_header_fields.enabled=true`).

**Q9. How do you design health checks so that they don't cause outages themselves?**
**A:** Use a **dedicated lightweight endpoint** (`/healthz`) that checks local readiness (process up, can serve) and optionally critical dependencies with a short cache, and avoid heavy deep checks that fail all instances at once when a downstream DB blips (cascading failure). Set thresholds (e.g., 2 healthy / 3 unhealthy, interval 10 s), success codes, and a sensible **slow start** and **deregistration delay**. Remember that when **all targets are unhealthy**, ALB fails open. Align the Kubernetes readiness probe, the ASG `ELB` health check grace period and the LB check.

**Q10. How do you route traffic by hostname/path and add a maintenance page?**
**A:** On the listener open **View/edit rules → Add rule**: **Conditions** (Host header `api.example.com`, Path `/v2/*`) → **Action: Forward to** `api-v2-tg`, and set the **priority**. For a maintenance page add a high-priority rule with **Return fixed response** (503, `text/html`, body) that you can toggle. For HTTP→HTTPS add a rule/listener with **Redirect to HTTPS:443 (301)**. All of these should be code (`aws_lb_listener_rule` in Terraform) with reviews.

**Q11. Which ELB metrics and alarms define your SLIs and how do you alert?**
**A:** Availability SLI = `1 − (HTTPCode_Target_5XX + HTTPCode_ELB_5XX) / RequestCount`. Latency SLI = `TargetResponseTime` p95/p99 (CloudWatch extended statistics). Capacity/health: `UnHealthyHostCount`, `RejectedConnectionCount`, `TargetConnectionErrorCount`. Create **CloudWatch alarms** (e.g., 5XX rate > 1% for 5 min, `UnHealthyHostCount` ≥ 1 for 3 datapoints) → **SNS/PagerDuty**, and use **multi-window burn-rate alerts** on the SLO. Keep access logs in S3 + Athena for forensic analysis.

**Q12. Your NLB targets can't see the real client IP, or the health checks fail. What do you check?**
**A:** With **instance targets**, NLB preserves the client IP by default, while with **IP targets** (and TLS listeners/PrivateLink) the source IP might be the NLB node, so enable **proxy protocol v2** or the client-IP-preservation attribute and make the app parse it. Health check failures usually come from the **target SG/NACL not allowing the NLB node IPs/VPC CIDR (or client IPs when preserved)**, wrong health check port/protocol, or the app binding to `127.0.0.1`. Also check the **hairpin issue** (an instance behind an NLB calling itself via the NLB with IP preservation fails). Verify using target health reason codes and Flow Logs.
