# 19. Azure API Management (APIM)

## Main Service – Azure API Management
APIM is a managed **API gateway, management plane and developer portal** that publishes backend services (App Service, Functions, AKS, Container Apps, on-prem) as secure, governed APIs. The **gateway (data plane)** applies **policies** to every request and response (authentication, rate limiting, transformation, caching, routing). The **management plane** (Portal/ARM/REST) configures APIs, products and policies, and the **developer portal** lets consumers discover APIs, read docs and get subscription keys. It centralizes **cross-cutting concerns** (security, throttling, observability, versioning) so backend teams don't each rebuild them. It also acts as an **AI gateway** in front of LLM endpoints (token limits, semantic caching, metrics).

---

## Entities and Sub-Entities

### 1. Service Instance and Tiers
- An APIM instance (`<name>.azure-api.net` gateway, `<name>.portal.azure-api.net` developer portal, `<name>.management.azure-api.net`). **Classic tiers**: **Consumption** (serverless, pay per call, scales to zero), **Developer** (non-production, no SLA), **Basic**, **Standard**, **Premium** (multi-region, availability zones, VNet injection, self-hosted gateways, workspaces). **v2 tiers** (**Basic v2, Standard v2**, newer Premium v2) deploy in minutes, support outbound VNet integration and private endpoints and have faster scaling.
- Capacity is added in **units** (scale units), and classic provisioning/updates can take 30–60+ minutes. Choose the tier by **SLA, networking needs, throughput, and multi-region**.

### 2. APIs and Operations
- An **API** is a set of **operations** (method + URL template) mapped to a **backend service URL**. Import from **OpenAPI, WSDL, GraphQL**, Azure Function/App Service/Logic App/Container App, or define manually. Also supports **WebSocket** and **gRPC (self-hosted gateway)**, plus **synthetic GraphQL**.
- Each API has a **URL suffix** (`/orders`), a protocol set (HTTPS only) and settings such as subscription requirement, header name, and version info.

### 3. Products, Subscriptions and Groups/Users
- A **Product** bundles one or more APIs with **terms, quotas/rate limits, approval and visibility**. A **Subscription** (key pair, primary and secondary) grants access to a product, an API or all APIs, passed in the `Ocp-Apim-Subscription-Key` header.
- **Subscription keys identify and meter consumers, they are not authentication**. Use OAuth/JWT for real authentication. **Groups** (Administrators, Developers, Guests, custom) control developer portal visibility.

### 4. Policies
- **XML pipeline** with four sections: `<inbound>`, `<backend>`, `<outbound>` and `<on-error>`, applied at scopes **global → workspace → product → API → operation**, with `<base />` controlling inheritance order. **Policy expressions** (C# in `@(...)`) and **policy fragments** (reusable snippets).
- **Common policies**: `validate-jwt`, `rate-limit` / `rate-limit-by-key`, `quota` / `quota-by-key`, `ip-filter`, `cors`, `set-header`, `set-backend-service`, `rewrite-uri`, `cache-lookup` / `cache-store`, `validate-content`, `validate-parameters`, `mock-response`, `retry`, `choose`, `send-request`, `return-response`, `authentication-managed-identity`, `log-to-eventhub`, `limit-concurrency`.
- **AI gateway policies**: `llm-token-limit`, `llm-emit-token-metric`, semantic caching for Azure OpenAI/LLM backends.

### 5. Backends and Named Values
- A **Backend** entity stores the target URL, credentials, TLS settings, **circuit breaker** rules and **load-balancing pools** (weighted, priority, round-robin), and is referenced with `set-backend-service`.
- **Named values** hold config and secrets (plain, secret, or a **Key Vault reference** resolved with APIM's managed identity), so promotion across environments only swaps the values.

### 6. Versions and Revisions
- **Versions** (breaking changes) use a **versioning scheme**: path (`/v2/orders`), header or query string, grouped in a **version set**. **Revisions** (non-breaking changes) let you edit and test safely, then **make current** with a change log, and roll back.
- Strategy: add revisions for compatible changes, new versions for breaking ones, and deprecate old versions with sunset headers and communication.

### 7. Gateways: Managed, Regional and Self-Hosted
- The **managed gateway** runs in Azure (multi-region in Premium: additional locations with a regional gateway URL, where traffic is routed to the nearest). The **self-hosted gateway** is a Docker/Kubernetes container (Helm chart) you run on-prem, in other clouds or AKS, configured from the cloud management plane, which gives **hybrid and low-latency/data-residency** scenarios.
- **Workspaces** (Premium) let different teams manage their own APIs, products and policies within one APIM instance (federated governance), with their own gateways.

### 8. Networking
- **VNet injection (classic Developer/Premium)**: **External** (public gateway, private reach to backends) or **Internal** (private VIP, usually fronted by **Application Gateway/Front Door**). Needs a dedicated subnet with NSG rules (management endpoint on port **3443** from the `ApiManagement` service tag, **6390** load balancer, 443 clients, outbound to Storage/SQL/Key Vault/Event Hubs).
- **Private Endpoint** (inbound private access, supported in newer tiers) and **outbound VNet integration** (Standard v2) to reach private backends. **Custom domains** with TLS certificates from Key Vault, and **client certificate** (mTLS) settings.

### 9. Authentication and Security Features
- **Client to APIM**: `validate-jwt` with **Entra ID/OIDC**, client certificates, IP filtering, subscription keys (identification only), and the developer portal's identity providers. **APIM to backend**: **managed identity** (`authentication-managed-identity`), client certificate, basic or token from the **Credential Manager (Authorizations)** for OAuth connections to third-party APIs.
- **Defender for APIs** (API threat detection and inventory), **OWASP API Top 10** controls (validation policies, rate limiting), WAF in front, and **backend lockdown** so only APIM (service tag or private network) can call the backend.

### 10. Caching and Performance
- **Built-in cache** (`cache-lookup`/`cache-store`, per-key variations with `vary-by`) or **external Azure Cache for Redis**. Other features: response compression, `limit-concurrency`, **retry**, **circuit breaker**, and request/response size limits.
- Overall latency adds a few ms per hop, so keep policies light and avoid heavy C# expressions on hot paths.

### 11. Observability
- **Application Insights logger** (request/response telemetry, dependency tracking, sampling), **Azure Monitor** diagnostic logs (`GatewayLogs`, `WebSocketConnectionLogs`) and metrics (**Requests, Failed Requests, Capacity, Duration of Gateway/Backend Request**). The **Trace** feature in the test console shows each policy step's result.
- Alert on **Capacity > 70–80%**, 5xx rates, backend latency, and gateway 429 (rate limits). Use `log-to-eventhub` for custom audit/analytics streams.

### 12. DevOps: APIOps and IaC
- Manage APIs as code: **APIOps** (the extractor pulls the config from a dev instance to Git, the publisher deploys it through pipelines to test/prod, with environment-specific named values) or Bicep/Terraform (`azurerm_api_management_*`), OpenAPI as the contract, policy fragments, and PR review of policies.
- Add **contract and security tests** (Spectral linting, Postman/Newman) to the pipeline.

---

## Interview Questions – Product-Company Mindset

**Q1. Why use APIM instead of exposing backends directly, and when is it overkill?**
**A:** APIM gives a **single, secured entry point** with centralized **authentication, throttling, quotas, validation, transformation, caching, versioning, analytics and a developer portal**, decoupling clients from backend changes (URL, protocol, version) and protecting backends from abuse. It is overkill for a **single internal API** with a simple auth model, or for pure L7 load balancing/WAF (Application Gateway or Front Door suffice). The trade-offs are **added cost, a latency hop and a platform component to operate**. Mention internal vs external APIs, partner monetization, and an **AI gateway** for LLM governance as strong use cases.

**Q2. How do you create an APIM instance and publish your first API? Step by step.**
**A:** Search **"API Management services" → + Create**. **Basics**: Subscription, RG, Region, **Resource name**, **Organization name**, **Administrator email**, **Pricing tier** (Developer for non-prod, Standard v2/Premium for production). **Monitor + secure**: enable **Application Insights**. **Virtual network**: choose None, **Virtual network (External/Internal)** or **Private endpoint**. **Managed identity**: **System assigned: On** → **Review + create** (classic tiers can take 30–60 min). Then **APIs → + Add API → OpenAPI** (or **App Service/Function App**): **Display name**, **API URL suffix** `orders`, **Web service URL** (backend), **Products** (add to one) → **Create**. Test under **Test → Trace**.

**Q3. How do you secure an API with Entra ID (OAuth 2.0) in APIM? Step by step.**
**A:** Register the backend API in Entra ID with an **Application ID URI** and **app roles/scopes**, and register the client app with permission to it. In APIM open **APIs → select the API → Design → Inbound processing → `</>` (policy editor)** and add: `<validate-jwt header-name="Authorization" failed-validation-httpcode="401" failed-validation-error-message="Unauthorized"><openid-config url="https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration" /><audiences><audience>api://orders-api</audience></audiences><issuers><issuer>https://sts.windows.net/{tenant}/</issuer></issuers><required-claims><claim name="roles" match="any"><value>Orders.Read</value></claim></required-claims></validate-jwt>` → **Save**. Keep subscription keys for metering only. Backends then trust only APIM.

**Q4. Design rate limiting and quotas for different consumer tiers.**
**A:** Put **products** per tier (Free, Standard, Premium) with their own policies: `rate-limit-by-key` (e.g., 100 calls per 60 s per **subscription key or per JWT claim/client IP**, counter key via `@(context.Subscription.Id)`) for burst control, and `quota-by-key` (e.g., 100,000 calls per month) for fairness and monetization. Return `429` with `Retry-After`, add `limit-concurrency` to protect slow backends, and use the **circuit breaker** on the backend entity. Note the counters are **per gateway instance/region** and approximate in multi-region setups. Publish the limits in the developer portal, and alert on **frequent 429s per consumer**.

**Q5. How do you ensure only APIM can call your backend, and APIM authenticates to it without secrets?**
**A:** **Network**: put backends on **private endpoints/VNet** reachable from APIM (VNet injection/integration), or restrict App Service/Function **access restrictions** to the **`ApiManagement` service tag** (weaker, shared tag) or the APIM's static IP. **Identity**: enable APIM's **managed identity**, grant it a role on the backend app (Entra app role), and add `<authentication-managed-identity resource="api://orders-backend" />` in the inbound policy, and make the backend validate the JWT (`aud`, `roles`). Optionally add **mTLS** (client certificate) or a secret header via a **Key Vault named value**. The pattern removes keys from config and blocks direct calls that bypass the gateway.

**Q6. Which APIM network topology do you choose for private APIs?**
**A:** For **internal-only** APIs: classic **Internal VNet mode** (private VIP; use Private DNS for the gateway hostname), often with **Application Gateway WAF in front** for a public entry, or the **v2 tiers** with **private endpoint inbound + VNet integration outbound** (simpler, faster deployments). For **public APIs reaching private backends**: **External VNet mode** or v2 outbound integration. Subnet requirements: dedicated subnet, NSG allowing **3443 (management, from ApiManagement tag), 6390, 443**, and outbound to Storage, SQL, Key Vault, Event Hubs and Monitor. DNS and certificates (custom domains with Key Vault) are the usual stumbling blocks, along with UDR/firewall rules blocking the management traffic.

**Q7. Versions vs revisions: how do you evolve APIs without breaking clients?**
**A:** **Revisions** are for **non-breaking, safe edits**: create a revision (**APIs → Revisions → + Add revision**), test it using its own URL (`;rev=2`), then **Make current** with a change log, and roll back by promoting the old one. **Versions** are for **breaking changes**: **APIs → ⋯ → Add version**, choose the **versioning scheme** (Path `/v2`, Header or Query) → **Create**. Run both versions concurrently, publish **deprecation and sunset headers**, track usage per version in analytics, and retire when traffic is gone. Keep the OpenAPI spec in Git as the contract and use linting/contract tests in CI.

**Q8. How do you structure policies so they stay maintainable and safe?**
**A:** Apply **common policies at global or product scope** (CORS, correlation ID, JWT validation, rate limits), and **API/operation-specific policies** only where needed, always including `<base />` so inherited policies run in the intended order. Extract repeated logic into **policy fragments**, keep secrets in **named values (Key Vault)**, and avoid heavy C# expressions on hot paths. Add an **`<on-error>`** section that returns consistent error bodies and logs correlation IDs. Review policies in PRs, test with **Trace**, and use `mock-response` for contract-first development. Document the effective policy order, since it is the top cause of "why is my header missing?" bugs.

**Q9. How do you run CI/CD for APIM across dev, test and prod?**
**A:** Use **APIOps**: the **extractor** exports the dev instance (APIs, products, policies, named values) into a Git repo, developers change files via PRs, and the **publisher** pipeline deploys to test and prod with **environment-specific overrides** (backend URLs, named values pointing to each environment's Key Vault). The pipeline runs **OpenAPI linting (Spectral), policy checks, contract tests and security scans**, with approvals before prod. Alternatively manage APIM resources with **Bicep/Terraform** and import APIs from the spec during deployment. Use **revisions** for safe rollout. Avoid editing production in the Portal (drift), and use RBAC and Policy to enforce it.

**Q10. Clients get 401/500/502 through APIM. How do you troubleshoot?**
**A:** Reproduce in **APIs → Test** with **Trace** on: the trace shows each policy step, the **backend URL**, backend status and timings, so you can tell **a gateway policy failure** (401 from `validate-jwt`, 429 from rate limits, 500 from a policy expression error) from a **backend error** (5xx/timeouts). In **Application Insights** or **Log Analytics (`ApiManagementGatewayLogs`)** filter by `CorrelationId`/`Request-Id` and see `BackendResponseCode`, `ResponseCode`, `LastErrorReason`. Check backend reachability (DNS/NSG/firewall/private endpoint), TLS certificate trust, backend timeouts (`forward-request timeout`), and the **Capacity** metric (high capacity means throttling and latency, so scale out).

**Q11. How do you make APIM highly available and scale it?**
**A:** Use **Premium (or a v2 tier with zones)** with **Availability Zones** for in-region resilience and **additional locations** (multi-region) with automatic routing to the nearest healthy region. Scale by **units** and enable **autoscale on Capacity metric** (Standard/Premium), keeping steady-state capacity under about 70%. For global edge entry, put **Front Door** in front for TLS/WAF/caching. For hybrid or data-residency, deploy **self-hosted gateways** on AKS/on-prem, which keep running with the last configuration if the cloud management plane is unreachable (with limits). Back up configuration (backup/restore or IaC), and test regional failover.

**Q12. How do you govern many teams on one APIM, control cost and use it as an AI gateway?**
**A:** Use **workspaces** (Premium) for federated ownership (each team manages its APIs and policies, platform keeps global policies), products and RBAC, with **APIOps** for consistency and **Defender for APIs** for inventory and threats. **Cost**: pick the lowest tier meeting the SLA/network needs, Consumption for spiky low volumes, units based on capacity metrics, caching to reduce backend load, and charge back by subscription/product with analytics. As an **AI gateway** for Azure OpenAI: authenticate with managed identity, apply `llm-token-limit` per consumer, emit token metrics (`llm-emit-token-metric`) for chargeback, use semantic caching and backend pools with circuit breakers to spread load across regions/deployments.
