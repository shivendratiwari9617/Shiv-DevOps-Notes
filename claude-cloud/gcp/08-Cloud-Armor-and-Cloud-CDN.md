# 8. Cloud Armor and Cloud CDN

## Main Service – Cloud Armor
Cloud Armor is Google's **edge security service, providing WAF and DDoS protection**. It is enforced at the Google Front End (GFE) / Envoy proxies **before traffic reaches your VPC**. It protects backends behind **global/regional external Application LBs, proxy/passthrough Network LBs and Cloud CDN**. It does this with **security policies** made of prioritized rules: IP/geo allow-deny, **preconfigured OWASP ModSecurity CRS rules**, rate limiting, bot management and **Adaptive Protection** (an ML model of L7 DDoS attacks).

## Main Service – Cloud CDN
Cloud CDN caches content at **Google's global edge PoPs** (the same GFEs used by the global external Application LB). It serves cached responses close to users, which **cuts latency, origin load and egress cost**. It is enabled **per backend service or backend bucket** on the LB, and supports cache modes, cache keys, **signed URLs/cookies**, negative caching, invalidation, and origins on GCS, MIG, NEG, Cloud Run or external sites.

---

## Entities and Sub-Entities – Cloud Armor

### 1. Security Policy
- A named policy containing ordered rules, **attached to backend services (or backend buckets)**. One policy can protect many backends.
- **Policy types**: **Backend security policy** (full WAF/L7 rules on proxy LBs), **Edge security policy** (runs *before the CDN cache*: IP/geo filtering for cached content and GCS buckets), **Network edge security policy** (L3/L4 filtering for passthrough NLBs and VMs with public IPs).

### 2. Rules
- Each rule = **priority (0 = highest, 2147483647 = default rule) + match condition + action**. Rules are evaluated in **priority order, and the first match wins**.
- **Actions**: `allow`, `deny(403/404/502)`, `throttle`, `rate_based_ban`, `redirect` (to reCAPTCHA or a 302 URL) and header insertion.
- **Default rule**: the final rule at priority 2147483647. Set it to `allow` (deny-list model) or `deny` (allow-list model, e.g. for internal admin apps).
- **Preview mode**: logs what a rule *would* do without enforcing it. **Always use it to test new WAF rules in production first.**

### 3. Match Conditions
- **Basic matcher**: source IP ranges (`srcIpRanges`), up to 10 CIDRs per rule.
- **Advanced matcher (CEL expressions)**: match on `origin.region_code == 'CN'`, `request.headers['user-agent']`, `request.path.matches('/admin.*')`, ASN, JA3/JA4 TLS fingerprints, and more.
- **Named IP lists**: provider-maintained lists (e.g., Fastly/Cloudflare IPs, search engine crawlers) so you can allow trusted upstreams.
- **Address groups**: reusable centralized CIDR groups shared across policies.

### 4. Preconfigured WAF Rules (OWASP CRS)
- ModSecurity Core Rule Set signatures: **`sqli-v33-stable`, `xss-v33-stable`, `lfi`, `rfi`, `rce`, `scannerdetection`, `protocolattack`, `sessionfixation`, `methodenforcement`, `cve-canary` (Log4j)** and others.
- **Sensitivity levels (1–4)**: higher catches more attacks but gives more false positives. **Opt out of individual signatures** (`opt_out_rule_ids`) to tune false positives. Use **field exclusions** for request fields that legitimately contain such patterns.

### 5. Rate Limiting
- **Throttle**: allows up to N requests per interval per key (e.g., 100 req/min per IP). Extra requests get the `exceed_action` (deny 429).
- **Rate-based ban**: after the threshold is crossed, **bans the client for a duration** (e.g., 10 min). Used against brute force and scrapers.
- **Enforce-on keys**: `IP`, `ALL`, `HTTP_HEADER`, `XFF_IP`, `HTTP_COOKIE`, `HTTP_PATH`, `SNI`, `REGION_CODE`, `TLS_JA3_FINGERPRINT`, `USER_IP`, or **combined keys** (e.g., IP + path for login endpoints).

### 6. Bot Management
- **reCAPTCHA Enterprise integration**: redirect suspicious traffic to a challenge (`redirect` to Google reCAPTCHA), or score requests using **reCAPTCHA tokens** (`token.recaptcha_action.score < 0.5`).
- Used to protect **login, signup and checkout** flows from credential stuffing and automated abuse.

### 7. Adaptive Protection
- An **ML-based L7 DDoS detection** service that builds per-backend traffic baselines. When it sees an anomaly, it **alerts with an attack signature and a suggested rule**, including the estimated impact on legitimate traffic.
- **Auto-deploy**: automatically applies the suggested rule (in preview or enforce) when confidence passes a threshold. Fast mitigation without waiting for a human.

### 8. Threat Intelligence and Managed Protection Plus
- **Threat Intelligence lists**: block known malicious IPs, Tor exit nodes, public cloud ranges and crawlers (`evaluateThreatIntelligence('iplist-tor-exit-nodes')`).
- **Managed Protection Plus**: a subscription with **DDoS bill protection** (credits for attack-driven scaling costs), **DDoS Response Team** access, Adaptive Protection and Threat Intel. Recommended for internet-facing product platforms.

### 9. Logging and Monitoring
- Every LB request log includes `jsonPayload.enforcedSecurityPolicy` (name, matched rule priority, outcome: ACCEPT/DENY) and `previewSecurityPolicy`.
- Metrics and **Security Command Center** findings help with dashboards, alerting and incident investigation.

---

## Entities and Sub-Entities – Cloud CDN

### 10. CDN-enabled Backend (Origin)
- Cloud CDN is a **checkbox on a backend service/bucket** of the Global External Application LB. The **origin** can be GCS, a MIG, a zonal NEG, a serverless NEG, or an **Internet NEG** (external origin).

### 11. Cache Modes
- **`CACHE_ALL_STATIC`** (default): caches static file types (css/js/images/fonts) and responses with valid cache headers. Dynamic content is not cached.
- **`USE_ORIGIN_HEADERS`**: caches only according to the origin's `Cache-Control`/`Expires` headers. **Gives the origin team full control.**
- **`FORCE_CACHE_ALL`**: caches every successful response and ignores `private`/`no-store`. **Dangerous: it can cache user-specific data.** Use it only for purely public content.

### 12. TTL Settings
- **Default TTL** (when the origin sends no TTL), **Max TTL** (cap on origin TTLs), **Client TTL** (the TTL sent to browsers). Used to balance freshness against hit ratio.
- **Serve-while-stale**: serves stale content while revalidating in the background, or while the **origin is down**, which improves availability.

### 13. Cache Key Policy
- Decides which request parts make up the cache key: **protocol, host, query string (include/exclude list), headers, named cookies**.
- **Removing unnecessary query params** (e.g., `utm_*`) **raises the cache hit ratio** a lot. Missing a key component (e.g., `lang`) can serve the **wrong variant** to users.

### 14. Signed URLs and Signed Cookies
- Give **time-limited access to private cached content** (paid videos, downloads) without exposing the origin, using an **HMAC signing key** set on the backend.
- **Signed cookies**: authorize a **URL prefix** (e.g., all HLS segments of a video) with one cookie instead of signing each URL.

### 15. Cache Invalidation
- Removes cached objects by **path pattern** (`/images/*`) or host. It is **rate-limited and eventually consistent** (minutes).
- Best practice: use **versioned/hashed file names** (`app.3f9a.js`) instead of invalidations for deployments, and keep invalidation for emergencies.

### 16. Negative Caching, Compression and Request Coalescing
- **Negative caching**: caches error codes (404/301/410) with set TTLs to protect the origin from repeated miss storms.
- **Dynamic compression** (gzip/Brotli) at the edge, and **request coalescing (collapsing)**: concurrent misses for the same object produce **one origin fetch**, which protects the origin during traffic spikes.

### 17. Media CDN (Related)
- A separate high-scale product for **video streaming and large downloads**, built on YouTube's edge infrastructure. Cloud CDN is for web/API acceleration; Media CDN is for media delivery.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Cloud Armor security policy and attach it to a load balancer from the Console? Step by step.**
**A:** ☰ **Network Security → Cloud Armor policies** → **+ CREATE POLICY**. Name it, **Policy type: Backend security policy**, **Default rule action: Allow** → **NEXT STEP**. **+ ADD A RULE**: **Mode: Advanced**, match `evaluatePreconfiguredWaf('sqli-v33-stable', {'sensitivity': 1})`, **Action: Deny 403**, Priority `1000`, tick **Enable preview** → **DONE**. Add more rules (XSS, rate limit). **NEXT STEP → Apply policy to targets**: **+ ADD TARGET** → choose the LB **backend service** → **CREATE POLICY**. Check the logs, then turn off preview.

**Q2. How do you enable Cloud CDN for a website from the Console?**
**A:** ☰ **Network services → Load balancing** → open the Global external Application LB → **EDIT** → **Backend configuration** → edit the backend service/bucket (pencil icon) → tick **Enable Cloud CDN**. Set **Cache mode** (`Cache static content` or `Use origin settings based on Cache-Control headers`), **Default/Client/Max TTL** → under **Cache key**, **exclude unnecessary query strings** → **UPDATE**. Check the response headers for `Age` and the `cacheHit` field in LB logs.

**Q3. Your site is under an L7 DDoS attack (HTTP flood). Walk through your response.**
**A:** 1) **Detect**: Adaptive Protection alert or an LB QPS/5xx spike → open an incident and set roles. 2) **Mitigate fast**: apply the **Adaptive Protection suggested rule**, or add **rate-based ban** rules (per IP/JA3), **geo blocks** for attack regions, or **reCAPTCHA redirects** on hot paths. 3) Turn on **CDN caching** for cacheable paths to absorb load, and make sure autoscaling limits are safe. 4) **Contact the DDoS Response Team** under Managed Protection Plus and claim **bill protection**. 5) **Postmortem**: keep the tuned rules and add load-shedding.

**Q4. How do you roll out WAF rules without blocking legitimate users?**
**A:** Deploy new rules in **preview mode** and analyze logs for `previewSecurityPolicy.outcome=DENY` over 1–2 weeks of real traffic. Find **false positives** by signature ID, then **opt out** of noisy signatures or add **field exclusions**. Start at **sensitivity 1** and increase step by step. Then enforce gradually, one rule at a time with monitoring, and **manage rules in Terraform** with PR review. Keep a documented **emergency bypass rule** for quick rollback.

**Q5. How do you protect a login API from credential stuffing?**
**A:** Add a Cloud Armor **rate-based ban** on `request.path == '/login'` keyed on **IP + JA3 fingerprint** (e.g., 20 req/min, then a 10-minute ban). Add **reCAPTCHA Enterprise** action tokens with a score threshold rule (`token.recaptcha_action.score < 0.5` → deny/redirect). Block **Tor and known-bad IP lists**. At the app level, use account lockout/backoff, MFA, and **credential breach checks**. Monitor login failure rates and Armor deny metrics.

**Q6. Cache hit ratio is only 20%. How do you improve it?**
**A:** 1) Fix the **cache key**: exclude irrelevant query params (`utm_*`, `fbclid`), and don't include headers or cookies unless needed. 2) Make sure the origin sends correct **`Cache-Control: public, max-age`** headers and **no `Set-Cookie`** on static responses, and that `Vary` headers aren't over-fragmenting the cache. 3) Raise **TTLs** for immutable, versioned assets. 4) Enable **negative caching** and **serve-while-stale**. 5) Check the `cacheHit/cacheLookup` fields and the CDN dashboard per path to find the biggest misses.

**Q7. How do you serve paid or private content through CDN securely?**
**A:** Create a **signing key** on the CDN backend (**Cloud CDN → backend → ADD SIGNING KEY**). The app backend authenticates the user and issues a **signed URL** (for single files) or **signed cookies** (for a URL prefix, e.g. HLS segments) with a short expiry. Lock down the origin (GCS bucket private, accessed only through the LB, or a Cloud Run origin with ingress restricted to the LB). Rotate signing keys periodically, keeping two active keys during the rotation.

**Q8. After a deployment, users see the old JS/CSS. How do you fix it and prevent it?**
**A:** **Immediate fix**: run a **cache invalidation**: LB → **Caching** tab → **CACHE INVALIDATION** → path `/static/*` → **INVALIDATE**. Expect a few minutes to propagate, and browser caches may still need the client TTL to expire. **Prevention**: **content-hashed file names** (`main.8c1d.js`) with long TTLs plus an `index.html` with a short TTL or `no-cache`. Each deploy then references new URLs, so no invalidation is needed.

**Q9. How do you restrict an internal admin portal to corporate IPs and specific countries?**
**A:** Create a Cloud Armor policy with **default rule = deny(403)** (allow-list model). Add an **allow rule for the corporate egress CIDRs** (priority 1000) and an advanced rule like `origin.region_code == 'IN'` if needed. Better still, put **IAP** on the backend service for **identity-based zero-trust access**: Cloud Armor handles network-level filtering and IAP enforces user authentication and group membership. Log and alert on denied access attempts.

**Q10. How do you make sure attackers can't bypass Cloud Armor/CDN by hitting the origin directly?**
**A:** Origins must **only accept traffic from the LB**. For VMs/GKE, firewall ingress allows only the **GFE ranges `130.211.0.0/22`, `35.191.0.0/16`** (and the proxy-only subnet), and VMs have **no public IPs**. For Cloud Run, set **ingress to "Internal and Cloud Load Balancing"**. For GCS, use a private bucket with backend-bucket access, or signed URLs. For external origins (Internet NEG), use **custom request headers with a secret** or mTLS, and check them at the origin. Audit this regularly with external scans.
