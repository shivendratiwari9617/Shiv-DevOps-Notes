# 21. Amazon API Gateway

## Main Service – Amazon API Gateway
API Gateway is a **fully managed service to create, publish, secure, throttle, monitor and scale APIs** (REST, HTTP and WebSocket) in front of **Lambda, HTTP backends (ALB/NLB/ECS/EKS via VPC Link), AWS services and mock responses**. It scales automatically to very high request rates and offers **authentication/authorization, request validation and transformation, rate limiting, caching, API keys/usage plans, custom domains, canary releases and observability**. It is the usual **front door for serverless and microservice APIs**, and **HTTP APIs** are the lower-cost, lower-latency choice when you don't need the advanced REST API features.

---

## Entities and Sub-Entities

### 1. API Types: REST, HTTP and WebSocket
- **REST API**: full-featured (**API keys & usage plans, request/response validation and VTL transformation, caching, AWS WAF, resource policies, private APIs, canary deployments, X-Ray, client certs**). **HTTP API**: simpler and about **~70% cheaper** with **lower latency** (**JWT/OIDC authorizers, Lambda/HTTP proxy, automatic deployments, CORS config**), but without usage plans, caching, request validation and WAF integration.
- **WebSocket API**: persistent two-way connections with **routes** (`$connect`, `$disconnect`, `$default`, custom routes by a **route selection expression**), and the backend pushes to clients through the **`@connections` management API** (chat, live dashboards). Pick the type from your feature needs and cost.

### 2. Endpoint Types
- **Edge-optimized** (the default for REST): routed through **CloudFront edge locations** (lower latency for global clients, with the TLS terminated at the edge, ACM cert in `us-east-1` for custom domains). **Regional**: for clients in the same region/other services (you can add your own CloudFront). **Private**: reachable **only from your VPC** via an **interface VPC endpoint (`execute-api`)**, controlled by a **resource policy** (internal microservice APIs).
- HTTP APIs are regional (and can be private through a VPC link plus an internal setup).

### 3. Resources, Routes, Methods and Stages
- **REST**: **resources** (`/orders/{id}`) with **methods** (GET/POST), each having the **method request, integration request, integration response and method response** stages. **HTTP**: **routes** (`GET /orders/{id}`, `$default`) with integrations (simpler).
- A **stage** (`dev`, `staging`, `prod`) is a named deployment snapshot with its own URL (`https://{id}.execute-api.{region}.amazonaws.com/{stage}`), settings (throttling, caching, logging, WAF), **stage variables** (config such as Lambda alias or backend URL) and canary settings. REST requires an explicit **Deploy API** action, while HTTP APIs support **auto-deploy**.

### 4. Integrations
- **Lambda proxy** (the whole request passed to the function and the function returns `{statusCode, headers, body}`, the most common), **Lambda custom**, **HTTP proxy/HTTP** (public endpoints), **AWS service integration** (direct SQS/SNS/DynamoDB/Step Functions/EventBridge calls with an IAM role and VTL mapping, no Lambda), **Mock**, and **VPC link** integrations for private backends (**REST: VPC Link to an NLB; HTTP API: VPC link to ALB/NLB/Cloud Map**).
- **Direct service integrations** reduce latency/cost (e.g., `POST /events` → EventBridge/SQS `SendMessage` with an async 202 response), but need careful mapping templates and error handling.

### 5. Request/Response Mapping and Validation (REST)
- **Mapping templates (VTL)** transform the incoming request to the backend format and vice-versa, **models (JSON Schema)** and **request validators** reject invalid bodies/parameters at the edge (400 before reaching the backend), saving cost and protecting the backend.
- Gateway responses (customize 4XX/5XX payloads and CORS headers), **binary media types**, **content handling**, and **OpenAPI** import/export (API as code, with `x-amazon-apigateway-*` extensions).

### 6. Authentication and Authorization
- **IAM authorization (SigV4)** for service-to-service/internal callers, **Amazon Cognito user pool authorizer** (REST) / **JWT authorizer** (HTTP API: any OIDC provider such as Cognito, Auth0, Okta), **Lambda authorizer** (custom logic: token- or request-based, returns an **IAM policy** that API Gateway caches for up to 1 hour) and **mutual TLS (mTLS)** on custom domains (client certificates, truststore in S3).
- **Resource policies** (REST) restrict by source IP, VPC/VPC endpoint, or account. **API keys** identify clients for **usage plans/metering**, but are **not an authentication mechanism**. Combine with **WAF** (REST) for L7 protection and Shield Advanced for DDoS.

### 7. Throttling, Usage Plans and Quotas
- **Account-level** limits per region (default **10,000 requests/s steady with a 5,000 burst**, adjustable), **stage/method-level throttling** and **usage plans** (per API key: rate, burst and daily/weekly/monthly quota) to protect backends and meter customers. Exceeding returns **429 Too Many Requests**.
- Token-bucket algorithm. The **integration timeout is 29 s by default for REST** (can be increased for Regional/private APIs by quota request) and **30 s for HTTP APIs**, with a **10 MB payload limit**, so long jobs must be asynchronous (return 202 + status endpoint/webhook).

### 8. Caching (REST)
- A managed **stage-level cache** (0.5 GB–237 GB, **TTL default 300 s, up to 3,600 s**) keyed by method and optionally **headers/query/path parameters**, reducing backend load and latency. Per-method overrides, **cache invalidation** (clients with `Cache-Control: max-age=0` if authorized) and encryption at rest.
- Billed hourly by cache size, and best for **read-heavy, cacheable GETs**. For global caching/CDN features put **CloudFront** in front, and use ElastiCache/DAX for application-level caching.

### 9. Custom Domains, Base Path Mappings and Certificates
- **Custom domain name** (`api.example.com`) with an **ACM certificate** (regional endpoint → cert in the same region, edge-optimized → `us-east-1`), a Route 53 **alias** record to the API Gateway domain name, and **API mappings/base path mappings** (e.g., `/v1` → API A stage prod, `/v2` → API B) to version and compose multiple APIs under one domain.
- Set the **minimum TLS version (1.2)** in the domain configuration, and enable **mTLS** if the clients need certificate authentication. Use **disable default execute-api endpoint** to force traffic through your domain (+WAF/CloudFront).

### 10. Deployment Strategies: Stages, Canary and Versioning
- **REST canary release**: a **canary deployment on a stage** sends a percentage (e.g., 5%) of the traffic to the new deployment, with separate settings/stage variables and CloudWatch metrics, then **promote canary** or roll back. Use **stage variables + Lambda aliases** (`${stageVariables.alias}`) to point stages at the right function version.
- Versioning options: path (`/v1`, `/v2`) with separate APIs/mappings, header-based, or compatibility-first evolution. Manage APIs as code (**OpenAPI + SAM/CDK/Terraform**), and gate deployments via CI/CD with contract tests.

### 11. Observability: Logs, Metrics and Tracing
- **CloudWatch metrics**: `Count`, `4XXError`, `5XXError`, **`Latency`** (end-to-end) and **`IntegrationLatency`** (backend), `CacheHitCount/CacheMissCount`, and per-route detailed metrics (optional). **Access logs** (structured JSON with `$context.requestId`, `$context.status`, `$context.integrationErrorMessage`, `$context.identity.sourceIp`) and **execution logs** (REST, detailed, use only for debugging as they can log sensitive data).
- **X-Ray tracing** (REST) and correlation IDs (`x-amzn-RequestId`) tie the API logs to Lambda/backend logs. Latency minus IntegrationLatency = the API Gateway overhead (authorizer, mapping, network).

### 12. Private Integrations and Networking (VPC Link)
- **VPC Link** exposes **private resources** (ECS/EKS services behind an NLB or ALB, EC2) to API Gateway without public IPs. The **REST VPC Link (v1)** targets **NLBs**, the **HTTP API VPC Link (v2)** targets **ALB/NLB/Cloud Map** and uses ENIs in your subnets (SGs apply).
- **Private REST API** + interface endpoint gives an internal-only API. Consider that API Gateway → ALB → pods adds hops, so for pure internal L7 traffic an internal ALB/Service Connect/VPC Lattice may be simpler.

### 13. Security Best Practices
- Use **authorizers** on every route (no open APIs), **least-privilege execution roles**, **WAF** with rate-based and managed rules on REST (or CloudFront/ALB in front for HTTP APIs), **request validation** and payload size limits, **TLS 1.2+**, restrict **CORS** origins, enable **access logging**, **resource policies**/private APIs for internal use, **mTLS** for B2B, and secrets via Secrets Manager (not stage variables for secrets).
- Defend against abuse: **throttling + usage plans**, **bot control (WAF)**, and **cost protection** (a public API can generate big Lambda/API bills under attack).

### 14. API Gateway vs Alternatives
- **ALB**: cheaper at very high steady throughput, L7 routing to containers/Lambda, no usage plans/authorizer features. **Lambda Function URL**: simplest single-function HTTPS endpoint (IAM auth or public, no throttling/usage plan). **AppSync**: managed **GraphQL** with real-time subscriptions. **CloudFront + origin**: caching/edge security. **App Mesh/VPC Lattice**: service-to-service networking.
- Choose API Gateway when you need **managed auth, throttling, API productization (keys/plans), request validation/transformation, WebSockets, or direct AWS service integrations**.

---

## Interview Questions – Product-Company Mindset

**Q1. REST API vs HTTP API: how do you choose?**
**A:** **HTTP API** by default for simple proxy APIs to Lambda/HTTP backends: ~70% cheaper, lower latency, **JWT/OIDC authorizers**, CORS, auto-deploy. Choose **REST API** when you need **usage plans/API keys, request validation/VTL mapping, caching, WAF on the API, resource policies/private endpoints, canary deployments, client certificates or X-Ray**. Choose **WebSocket** for push/real-time. For HTTP APIs that need WAF, put **CloudFront+WAF** in front. In an interview, state that the decision is feature-driven and cost-aware.

**Q2. How do you create a REST API with a Lambda proxy integration and deploy it? Step by step.**
**A:** **API Gateway → Create API → REST API → Build** → **New API**, name, **API endpoint type: Regional** → **Create API**. **Actions/Create resource** `/orders` (check **CORS** if needed) → **Create method → GET → Integration type: Lambda function → Use Lambda Proxy integration → select the function** → **Save** (grant invoke permission). Add the **Authorizer** under **Authorizers → Create new authorizer** (Cognito/Lambda) and attach it to the method (**Method request → Authorization**). Then **Deploy API → New stage `prod`** → copy the **Invoke URL**. Configure **Stage settings** (throttling, logging, tracing), a **custom domain**, and test with curl/Postman.

**Q3. How do you create an HTTP API with JWT authorization? Click by click.**
**A:** **API Gateway → Create API → HTTP API → Build** → **Add integration → Lambda** (or HTTP/ALB via VPC link) → name → **Next → Configure routes** (`GET /orders`, `POST /orders`) → **Next → Stages** (`$default` with **auto-deploy** on) → **Create**. Then **Authorization → Manage authorizers → Create → JWT** → **Issuer URL** (e.g., the Cognito user pool `https://cognito-idp.<region>.amazonaws.com/<poolId>`), **Audience** (app client ID) → **Create**, and **Attach authorizer to routes** with the required **scopes**. Configure **CORS** (allowed origins/headers/methods), **access logging**, and a **custom domain + API mapping**.

**Q4. You see 502, 504, 403 and 429 errors. How do you diagnose each?**
**A:** **502 Bad Gateway**: malformed integration response (Lambda proxy must return `statusCode`/`body` as a string), the backend closed the connection, or a Lambda error, so check the execution/access log `integrationErrorMessage` and Lambda logs. **504**: the integration timed out (backend slower than 29 s/30 s, a VPC link/SG problem), so make long jobs async. **403**: missing/invalid auth token (`Forbidden`/`Missing Authentication Token` also appears for wrong path/stage), a resource policy or WAF block, an authorizer denial, or an IP restriction. **429**: throttling (account/stage/usage plan limits), so raise limits, add client backoff and caching. Use **access logs + `x-amzn-RequestId` + X-Ray** to correlate.

**Q5. How do you design authentication for a public SaaS API and for internal service-to-service APIs?**
**A:** **Public/mobile/web**: **OIDC (Cognito or corporate IdP) with JWT authorizer (HTTP API)** or Cognito/Lambda authorizer (REST), scopes per route, short-lived access tokens, **WAF** and per-customer **usage plans/API keys** for metering (not for authN). **B2B partners**: **mTLS** (custom domain truststore) + API keys for quotas or OAuth client credentials. **Internal services**: **IAM auth (SigV4)** with least-privilege roles (Pod Identity/task role) on a **private API** (VPC endpoint + resource policy). Cache **Lambda authorizer** results (TTL 300 s) to cut the latency and cost, and keep authorizer code lean.

**Q6. How do you implement rate limiting and monetization (tiers) with API Gateway?**
**A:** Create **usage plans** (**Usage plans → Create**: *Free* 10 rps, burst 20, quota 10k/month; *Pro* 100 rps, burst 200, quota 1M/month) → **Add API stage** → create **API keys** and associate them with the plans (each customer gets a key), and require keys on the methods (**Method request → API Key Required**). The `x-api-key` header identifies the customer for **throttling and quotas**, and the usage data feeds billing (CloudWatch/usage export). Combine with authN (JWT/Lambda authorizer) because keys aren't secure on their own, plus **WAF rate-based rules** per IP for abuse, and client retry guidance on 429 (`Retry-After`).

**Q7. How do you expose private services (ECS/EKS) securely through API Gateway?**
**A:** Put the service behind an **internal NLB/ALB** in private subnets, then create a **VPC Link**: **HTTP API → VPC links → Create** (select subnets + SGs) and add an **HTTP integration (private resource) → ALB listener ARN** (for REST: a **VPC Link to the NLB**). The SG on the ALB allows traffic from the VPC link's SG only. Add authorizers, throttling and WAF at the API layer, and TLS to the backend if required. For internal-only consumers use a **Private REST API** with an `execute-api` interface endpoint, and the **resource policy** restricting to the VPC endpoint.

**Q8. How do you handle long-running operations behind API Gateway's timeout?**
**A:** Make the API **asynchronous**: `POST /jobs` returns **202 Accepted** with a job ID, and the work is queued (**API Gateway → SQS/Step Functions/EventBridge direct integration**, or Lambda → SQS). The client polls `GET /jobs/{id}` (status in DynamoDB), or receives results via **WebSocket API/SNS/webhook callback**. Add **idempotency keys** (`Idempotency-Key` header) to avoid duplicates on retries. Raising the REST timeout limit beyond 29 s is possible via a quota request for Regional/private APIs, but it's still a poor client experience for minutes-long jobs.

**Q9. How do you do canary deployments and versioning for APIs?**
**A:** **REST**: use **stage canary** (**Stages → select stage → Canary → Create canary** → **percent traffic 5%**, canary stage variables) then **Promote canary** after watching `5XXError/Latency` in CloudWatch, or delete it to roll back. Backed by **Lambda aliases with weighted routing/CodeDeploy** for the function code. **Versioning**: major versions in separate APIs/stages mapped under the **custom domain's base paths** (`/v1`, `/v2`), non-breaking changes only within a version, deprecation headers/sunset policy, and OpenAPI contracts tested in CI (Dredd/Schemathesis) before a deploy.

**Q10. How do you reduce latency and cost for a read-heavy API?**
**A:** Enable **stage caching** on REST (**Stages → Settings → Enable API cache**, size 0.5 GB, TTL 300 s, cache key params) or put **CloudFront** in front with proper cache headers (also gives global edge, WAF). Use **HTTP API** where possible (cheaper), **direct service integrations** (e.g., DynamoDB `GetItem`) instead of Lambda, trim the response payload and enable **compression**, cache **authorizer results**, keep Lambdas warm (Provisioned Concurrency) for latency-critical routes, and review `Latency` vs `IntegrationLatency` to find where the time is spent. Compare against **ALB + containers** for sustained very high RPS, where per-request pricing hurts.

**Q11. How do you secure an API Gateway against abuse and common attacks?**
**A:** Layers: **TLS 1.2+, mTLS where appropriate**, authorizers on all routes, **request validation** (schemas, size limits), **WAF** (managed rule groups: Core, Known Bad Inputs, SQLi; **rate-based rules**, geo/IP lists; Bot Control), **throttling/usage plans**, **resource policies** (IP/VPC), disable the default `execute-api` endpoint, strict **CORS**, no secrets in stage variables, **least-privilege roles**, access logs to CloudWatch/S3 with alerts on 4XX/5XX/429 spikes, and **Shield Advanced** for DDoS with cost protection. Test with OWASP API Top 10 scenarios in CI.

**Q12. How do you manage API Gateway as code and observe it in production?**
**A:** Define APIs with **OpenAPI + SAM/CDK/Terraform** (stages, authorizers, throttling, logging, domain mappings, WAF association) and deploy via CI/CD with **canary stages** and automatic rollback on alarms. Observability: **access logs (JSON)** into CloudWatch Logs Insights/OpenSearch, metrics dashboards (`Count`, `4XXError`, `5XXError`, `Latency`, `IntegrationLatency`, per-route), **X-Ray** tracing, and SLOs (e.g., 99.9% availability, p99 < 500 ms) with **burn-rate alarms** to the on-call. Add synthetic checks (CloudWatch Synthetics) from multiple regions, and track the cost per million requests by API/stage with tags.
