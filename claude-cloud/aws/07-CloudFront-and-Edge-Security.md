# 7. Amazon CloudFront and Edge Security (WAF, Shield)

## Main Service – Amazon CloudFront
CloudFront is AWS's **global CDN** with 600+ edge locations and **Regional Edge Caches**. It terminates the viewer's TLS connection at the nearest edge, serves cacheable content from cache, and forwards misses to your **origin** over the optimized AWS backbone. It is used for **static/dynamic acceleration, API protection, origin offload, and edge compute**. Security at the edge is added through **AWS WAF** (L7 filtering) and **AWS Shield** (DDoS protection), so that bad traffic never reaches your VPC.

---

## Entities and Sub-Entities

### 1. Distribution
- The top-level CloudFront config with a unique domain (`d111111abcdef8.cloudfront.net`), alternate domain names (**CNAMEs/aliases**), origins, behaviors, TLS settings, logging and a WAF web ACL. Changes **deploy globally in a few minutes** (status `Deploying → Enabled`).
- Settings: **price class** (all/200/100 edge regions, to trade cost vs reach), **HTTP/2 and HTTP/3**, IPv6, **default root object** (`index.html`) and **custom error responses** (e.g., SPA: 403/404 → `/index.html` with 200).

### 2. Origins and Origin Groups
- An **origin** is where CloudFront fetches content: **S3 bucket**, **ALB/NLB/EC2/any HTTP server (custom origin)**, **API Gateway**, **Lambda function URL**, MediaPackage. **VPC origins** allow CloudFront to reach **private** ALB/NLB/EC2 in a private subnet with no public IP.
- **Origin group** = primary + secondary origin with **automatic failover** on specified status codes (5xx, 403, 404) or timeouts. This covers GET/HEAD only.
- Settings: **origin path**, **custom headers** (e.g., a secret header to prove traffic came via CloudFront), connection attempts/timeouts, keep-alive, **origin protocol policy** (HTTPS-only to the origin).

### 3. Cache Behaviors
- A **behavior** matches a **path pattern** (`/api/*`, `/static/*`, default `*`) and decides the origin, **viewer protocol policy** (redirect HTTP→HTTPS), **allowed methods**, **cache policy**, **origin request policy**, **response headers policy**, function associations and compression.
- The most specific pattern wins in order of precedence. Typical split: `/static/*` → S3 (long TTL), `/api/*` → ALB (no cache or short TTL), default → web origin.

### 4. Cache Policy, Origin Request Policy and Cache Key
- **Cache key** = the request attributes that identify a cached object (path + chosen **headers, cookies, query strings**). Every extra value in the key lowers the **cache hit ratio**, so include only what changes the response.
- **Cache policy** defines the cache key and **TTLs (min/default/max)**, and honours `Cache-Control`/`Expires` from the origin. **Origin request policy** forwards additional values to the origin **without** adding them to the cache key. Managed policies: `CachingOptimized`, `CachingDisabled`, `AllViewer`.
- **Response headers policy** adds security headers (HSTS, CSP, X-Frame-Options) and CORS at the edge.

### 5. Invalidation and Versioning
- **Invalidation** removes objects from edge caches (`/index.html`, `/images/*`). The first **1,000 paths per month are free**, and after that it costs per path. It takes about a minute to a few minutes.
- Best practice is **versioned/hashed file names** (`app.3f9a1c.js`) with a long TTL, and invalidate only `index.html`. This is cheaper, atomic and faster than mass invalidation.

### 6. Origin Access Control (OAC) for S3
- **OAC** lets CloudFront sign requests to a **private S3 bucket** (SigV4, supports SSE-KMS and all regions). The bucket policy allows only the service principal `cloudfront.amazonaws.com` with `AWS:SourceArn` = the distribution ARN. It replaces the legacy **OAI**.
- The result: **no public S3 access**, which forces all traffic to go through CloudFront (and WAF, logging, caching).

### 7. Restricting Access to Content: Signed URLs/Cookies, Geo Restriction
- **Signed URLs / signed cookies** (using a **trusted key group** and key pair) give time-limited access to private content (paid video, downloads). Signed URL = a single file, signed cookie = many files.
- **Geo restriction** (allow/deny list of countries) at the CloudFront level, and **field-level encryption** protects specific sensitive form fields (e.g., card numbers) with a public key at the edge so only the backend can decrypt.

### 8. TLS, Certificates and Custom Domains
- For custom domain names, request/import the certificate in **ACM in `us-east-1`** (a CloudFront requirement), attach it to the distribution, and add a Route 53 **alias A/AAAA** to the distribution. It uses **SNI** (free), and dedicated IP is legacy.
- Set the **minimum TLS version/security policy** (e.g., `TLSv1.2_2021`). Use **HTTPS to the origin** with a valid certificate, and **mTLS (viewer)** is available for client certificate authentication.

### 9. Edge Compute: CloudFront Functions, Lambda@Edge, KeyValueStore
- **CloudFront Functions**: lightweight **JavaScript** at the edge (viewer request/response), **sub-millisecond**, massively scalable and cheap. Used for URL rewrites, redirects, header manipulation, simple auth tokens, A/B routing.
- **Lambda@Edge**: Node.js/Python at **regional edge caches**, with all four events (viewer request/response, origin request/response), network access and a longer run (5–30 s). It is created in `us-east-1` and replicated. Use it for heavier logic (auth against an external IdP, dynamic origin selection, image resizing).
- **CloudFront KeyValueStore**: low-latency key-value data readable from CloudFront Functions (feature flags, redirects without redeploy).

### 10. Origin Shield, Regional Edge Caches and Performance
- **Regional edge caches** sit between edge locations and the origin. **Origin Shield** is an optional additional centralized caching layer in one region, which **collapses duplicate requests** (one request to the origin per object), raises the hit ratio and reduces origin load. Choose the region closest to the origin.
- Performance tuning: **Brotli/gzip compression**, **HTTP/3**, keep-alive, **cache hit ratio** and **`OriginLatency`**, **request collapsing**, and pre-warm is not needed.

### 11. Logging, Monitoring and Continuous Deployment
- **Standard logs** (to S3, delayed), **real-time logs** (to Kinesis Data Streams, seconds), and metrics in CloudWatch (`Requests`, `BytesDownloaded`, `4xxErrorRate`, `5xxErrorRate`, `CacheHitRate`, `OriginLatency`). Additional metrics must be enabled (extra cost).
- **Continuous deployment**: a **staging distribution** receives a % of production traffic (or by header) with its own config to test changes safely, and then **promote** to production with no downtime.

### 12. AWS WAF (Web Application Firewall)
- A **web ACL** (attached to CloudFront, ALB, API Gateway, AppSync, Cognito, App Runner) holds ordered **rules** that **Allow/Block/Count/CAPTCHA/Challenge** requests. The CloudFront-scoped web ACL is created in **`us-east-1`** (Global scope).
- **Rule types**: **AWS Managed Rule Groups** (Core rule set, Known bad inputs, SQLi, Linux/Unix, IP reputation, Anonymous IP), **rate-based rules** (per IP/aggregation key, for brute-force/DDoS L7), **IP sets, regex sets, geo match, size constraints**, **custom rules with labels** and **Bot Control**, **ATP** (account takeover) and **ACFP** (fake account fraud).
- **WCU capacity** limits each web ACL (default 1,500). Always start new rules in **Count mode**, review the sampled requests, then switch to Block. Logs go to **S3, CloudWatch Logs or Firehose**, with field redaction.

### 13. AWS Shield and Firewall Manager
- **Shield Standard**: free, automatic L3/L4 DDoS protection for all AWS customers. **Shield Advanced** (paid, per org): enhanced detection, **health-based detection** (via Route 53 health checks), **24×7 Shield Response Team (SRT)**, **DDoS cost protection** (credits for scaling charges), and automatic L7 mitigation with WAF.
- **AWS Firewall Manager** enforces WAF, Shield Advanced, security group and Network Firewall policies **across all accounts** in the Organization, so new resources automatically get protection.

### 14. Securing the Origin (Defense in Depth)
- Make the origin reachable **only** from CloudFront: for ALB, allow inbound from the **AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`** in the SG, plus validate a **secret custom header** (rotated through Secrets Manager) in an ALB rule or WAF. Better still, use **VPC origins** with a private ALB.
- Use OAC for S3, HTTPS-only to the origin, and WAF on **both** CloudFront (global) and API Gateway/ALB if the origin could be reached directly.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you serve a private S3 static website (SPA) via CloudFront securely? Step by step.**
**A:** **CloudFront → Create distribution** → **Origin domain**: choose the S3 bucket → **Origin access: Origin access control settings (recommended) → Create new OAC** (sign requests, always) → **Viewer protocol policy: Redirect HTTP to HTTPS** → **Cache policy: CachingOptimized** → **Web Application Firewall: Enable** → **Settings**: add **Alternate domain name**, choose the ACM certificate (**us-east-1**), **Default root object** `index.html` → **Create distribution**. Copy the generated **bucket policy** into **S3 → Permissions → Bucket policy**, keep **Block Public Access ON**, add custom error responses (403/404 → `/index.html`, 200), and a Route 53 **alias** to the distribution.

**Q2. Your cache hit ratio is low and the origin is overloaded. How do you fix it?**
**A:** Check `CacheHitRate` and the **cache statistics report**. Typical causes: cache key includes too much (all query strings, cookies, `Authorization`, `User-Agent` headers), TTLs too short, or the origin sends `Cache-Control: no-store`. Fix: use a **cache policy that only includes needed keys**, move the rest to an **origin request policy**, normalize the query string order, set sensible TTLs and honour `Cache-Control`, **enable compression**, and enable **Origin Shield** to collapse misses. Separate static and dynamic paths into different behaviors, and use hashed asset names.

**Q3. How do you deploy a new frontend version with no stale content and no big invalidation bill?**
**A:** Build with **content-hashed file names** (`main.8f3a.js`) and upload the new files first to S3 with `Cache-Control: max-age=31536000, immutable`. Upload `index.html` last with a short TTL (or no-cache) and **invalidate only `/index.html`** (**CloudFront → Distribution → Invalidations → Create invalidation → `/index.html`**). Old clients continue to work with old assets until they reload, so rollbacks are just re-uploading the previous `index.html`. Automate it in the CI/CD pipeline with a smoke test on the distribution domain.

**Q4. How do you make sure users can't bypass CloudFront and hit your ALB directly?**
**A:** Layers: (1) Best: **CloudFront VPC origin** to an internal ALB (no public path at all). (2) Otherwise allow the **CloudFront managed prefix list** in the ALB's SG (**EC2 → Security groups → Edit inbound rules → Source: prefix list `com.amazonaws.global.cloudfront.origin-facing`**). (3) Add a **secret header** from CloudFront (**Origin → Custom headers**) and an ALB listener rule that forwards only when the header matches (otherwise return 403), and rotate the secret. (4) Use HTTPS-only to the origin. (5) WAF at the ALB as a second layer.

**Q5. Explain CloudFront Functions vs Lambda@Edge. When do you pick each?**
**A:** **CloudFront Functions** run in JavaScript at the edge locations, **sub-millisecond**, only on viewer request/response, with no network access, and are ideal for URL rewrites, redirects, header normalization, simple JWT/cookie checks and cache-key tweaks at very low cost. **Lambda@Edge** runs at regional edge caches, supports **origin request/response** events, network calls, larger code and longer runtime, and is used for auth with an external IdP, dynamic origin routing, SSR and image transformation. Use Functions by default, and Lambda@Edge only when you need its extra power.

**Q6. How do you protect an API from bots, scraping and L7 DDoS using WAF? Click by click.**
**A:** **WAF & Shield → Web ACLs → Create web ACL** → Resource type **Amazon CloudFront distributions** (Global, region `us-east-1`) → **Add AWS resources** → select the distribution → **Add rules → Add managed rule groups**: *Core rule set*, *Known bad inputs*, *SQL database*, *Amazon IP reputation list*, and optionally *Bot Control* → **Add rules → Add my own rules → Rate-based rule** (e.g., 1,000 requests / 5 min per IP, scoped to `/login`) → set the default action **Allow** → **Create**. First set the rules to **Count**, review **sampled requests** and **CloudWatch metrics**, then switch to **Block/Challenge**. Enable **logging to S3/CloudWatch** (redact auth headers).

**Q7. Users report 502/504 errors and "origin timeout" through CloudFront. How do you troubleshoot?**
**A:** Check **`5xxErrorRate`** and the response header **`X-Cache`** (`Error from cloudfront`) with `x-amz-cf-id`. 502 = the origin/connection/TLS problem (the cert name mismatch, unsupported cipher, origin closes the connection, origin protocol policy mismatch). 503 = capacity/throttling of the origin. 504 = **origin response timeout** (default 30 s, adjustable up to 60 s and more by request) or an unreachable origin (SG not allowing the CloudFront prefix list). Look at the **real-time logs** (`x-edge-detailed-result-type`), origin access logs and `OriginLatency`. Add **origin failover** and increase the timeout only if the backend legitimately needs it.

**Q8. How do you serve private content (paid videos) to authenticated users only?**
**A:** Keep S3 private with OAC, and in the distribution behavior set **Restrict viewer access: Yes → Trusted key groups**. Create a key pair, upload the public key (**CloudFront → Public keys → Create**) and a **key group**. After the app authenticates the user, its backend generates a **signed URL or signed cookies** (with the private key from **Secrets Manager**) with an **expiry, and optionally an IP limit**. Use signed cookies for HLS/DASH, as they cover many segment files. Keep the TTL short and rotate keys.

**Q9. How do you do safe blue/green or canary at the CDN layer?**
**A:** Use **CloudFront continuous deployment**: **Distribution → Continuous deployment → Create staging distribution**, change its config (new origin/behavior/function), route **5%** of traffic (weight-based, or by a header like `aws-cf-cd-staging: true`) and monitor 4xx/5xx and latency. Then **Promote** to copy the config to production in one step, which is atomic with a rollback by re-promoting. Alternative: an **origin group** or a weighted ALB target group for backend canaries, and a **CloudFront Function** + KeyValueStore to route by cookie or header.

**Q10. Shield Standard vs Advanced: when is Advanced worth it?**
**A:** **Standard** (free) auto-protects against common L3/L4 attacks (SYN floods, reflection). **Advanced** adds protection for ALB/CloudFront/Route 53/Global Accelerator/EIP with **application-layer DDoS detection and automatic WAF rule mitigation**, **health-based detection**, the 24×7 **Shield Response Team**, **DDoS cost protection** (credits for scaling bills during an attack) and Firewall Manager integration. It is worth it for revenue-critical, internet-facing products with compliance/SLA requirements, since it has a significant monthly commitment. Complement with a **runbook**, rate limiting and over-provisioned autoscaling.

**Q11. How do you reduce CloudFront and data-transfer cost?**
**A:** Raise the **cache hit ratio** (clean cache key, longer TTLs, versioned assets), use **compression** (Brotli), pick the right **price class** (e.g., Class 100/200 if your users aren't global), enable **Origin Shield** only when the origin egress/compute savings pay for it, move to **CloudFront security savings bundle/flat-rate plans** if suitable, and use **committed-use pricing** for large traffic. Data transfer from AWS origins to CloudFront is free, so serve S3/ALB through CloudFront instead of directly. Track using **Cost Explorer (by usage type)** and the **CloudFront reports**.

**Q12. How would you do a global application with API on CloudFront, WAF and multi-region origins?**
**A:** CloudFront as the single entry (`app.example.com`, ACM `us-east-1` cert, Route 53 alias), **WAF + Shield Advanced** attached, static assets from S3 (OAC) with CRR/Multi-Region Access Point, and `/api/*` to a **latency-routed origin** (an alias record such as `api-origin.example.com` of Route 53 latency policy pointing to regional ALBs) or an **origin group** for failover. APIs use `CachingDisabled` or short TTLs with a custom cache key, and forward `Authorization` only via the origin request policy. Use a **CloudFront Function** for redirects/headers, **real-time logs → Kinesis/OpenSearch** for observability, and SLOs on `5xxErrorRate` and `OriginLatency`.
