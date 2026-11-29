# Review: `architecture` branch — diagram + notes
*Reviewed at commit 42bb60a; still applies to 953494d (notes moved to LaTeX/PDF, same content). Line references point to the original `architecture-notes.md`.*
*Reviewed against (1) our security scan of the starter code ([`docs/security-findings.md`](security-findings.md)) and (2) the stack built and run locally with every connection verified by a live order-to-cash and procure-to-pay test ([`docs/service-connection-map.md`](service-connection-map.md)).*

**Overall: very strong.** Front Door Premium + Private Link with no public IP, internal zone-redundant Container Apps, database-per-service on one HA Flexible Server, Event Hubs via the Kafka endpoint, a managed identity per service, revisions for safe deploys, KEDA lag-based scaling, an honest "built vs designed" section and a practical AI case (invoice 3-way match). The comments below are what would make it accurate against the real code and close gaps a judge could probe.

---

## 🔴 A. Diagram connections that don't match the running code (fix before lock)
Verified locally: every arrow below appeared in a live test (Kafka consumer lag 0, ledger entries posted).

| # | Diagram today | What the code actually does | Change |
|---|---|---|---|
| A1 | Arrow **6** only shows **sales → inventory** | Also **sales → master-data** (`GET /api/v1/prices/{itemId}`, server-side price) and **procurement → inventory** (`POST /api/v1/stock/receive`) | Add both REST arrows (label "6 REST + circuit breaker") |
| A2 | Arrow **8 publish** comes only from **sales** | **3 producers:** sales → `sales-events`, procurement → `procurement-events`, inventory → `inventory-events` | Add publish arrows from procurement and inventory; label the topic names |
| A3 | Arrow **9 consume** only goes into **reporting** | **finance** consumes `sales-events` + `procurement-events` (posts the ledger: Dr AR/Cr Revenue, Dr Inventory/Cr AP); reporting consumes `sales-events` + `inventory-events` | Add a consume arrow into finance (it's the ledger — the most sensitive flow) |
| A4 | Steps **2** (Entra sign-in) and **4** (gateway → identity "auth") read as two different identity providers | Code: identity-service issues the JWT; gateway validates it | State one model clearly, e.g. "Target: Entra ID issues the user token; gateway validates it; identity-service maps Entra groups → ERP roles + tenant. Slice: identity-service JWT (signing key in Key Vault)". Notes line 43 (RS256 key in Key Vault, identity still issuer) and line 105 (Entra planned) should say the same thing |
| A5 | Redis shown for rate limit only | Correct — only the gateway uses Redis. (inventory-service has the Redis library + config but never uses it) | No diagram change; drop "token deny-list" from line 28/43 or mark it "planned" — it doesn't exist in code |

## 🟠 B. Security findings missing from the threat model (§2)
| # | Finding (from scan) | Where in code | Suggested addition to notes |
|---|---|---|---|
| B1 | **No role-based authorization anywhere** — `X-Roles` is parsed but never checked; no `@PreAuthorize` | `services/*/config/TenantContext.java` | Insider row: "Entra app roles → `X-Roles` → enforced at gateway routes and `@PreAuthorize` in services" |
| B2 | **No segregation of duties** — one user can create (setting `unitCost`), submit and receive their own PO, which posts Dr Inventory/Cr AP | `procurement-service/.../PurchaseOrderService.java:49-112` | Add an `APPROVED` state, `PROCUREMENT_APPROVER` role, rule `approver ≠ createdBy`, audit log. Judges love this for an ERP |
| B3 | **Internal saga endpoints are publicly routed** — gateway exposes `/api/v1/stock/**`, so any user can call `/stock/receive` (stock without a PO) | `api-gateway/.../application.yml:44-47` | "Internal-only ingress" doesn't fix this, because the gateway forwards it. Add: remove `/stock/receive|reserve|release` from public routes; service-to-service only |
| B4 | **Header trust only protected by the network** — verified live: calling inventory directly with a forged `X-Tenant-Id` + `X-Roles: ROLE_ADMIN` and **no token returned HTTP 200** | `services/*/config/TenantContextFilter.java:35-48` | Line 44 relies on "internal-only + gateway strips headers". Add defence in depth: any compromised app inside the environment can still forge headers, so services should validate the JWT (or a gateway-signed internal token). "Peer TLS" encrypts but doesn't authenticate the caller |
| B5 | **Kafka consumers trust `tenantId` and amounts in the payload**, `trusted.packages: "*"`, idempotency key lacks tenant, no DLQ | `finance-service/.../LedgerService.java:44-72`, finance/reporting `application.yml:47` | Event integrity row: Event Hubs RBAC split (Data Sender for producers, Data Receiver for consumers per managed identity), DLQ, idempotency key `tenant + eventId`, no payload logging |
| B6 | **Self-registration into any tenant** by slug + tenant enumeration via error message | `identity-service/.../AuthService.java:36-56,105` | "Public `/register` disabled in production; users provisioned from Entra" |
| B7 | **Gateway accepts a refresh token as a bearer token** (`typ` not checked); refresh tokens 7 days, no rotation/revocation | `api-gateway/.../GatewayJwtService.java:30-37`, `JwtAuthenticationFilter.java:62-72` | Token-theft row: "gateway accepts only `typ=access`; refresh tokens rotated and revocable" |
| B8 | **Login route has no rate limiter**; rate-limit key uses client-supplied `X-User-Id`/`X-Forwarded-For` | `api-gateway/.../application.yml:29-32`, `RateLimiterConfig.java:20-27` | WAF per-IP limit covers part of it; add "rate-limit key = verified token claim" |
| B9 | **Tokens stored in `localStorage`** (access + 7-day refresh) | `frontend/src/lib/auth.jsx:60,85` | "MSAL in-memory tokens / httpOnly cookie via the gateway" |
| B10 | **nginx: no security headers, frontend container runs as root** (Trivy DS-0002, Semgrep) | `frontend/nginx.conf`, `frontend/Dockerfile:14` | "Front Door rules engine adds HSTS/CSP/X-Frame-Options; frontend image non-root (`nginx-unprivileged`)" |
| B11 | Default JWT secret fallback is in **both** gateway and identity `application.yml` | `api-gateway/.../application.yml:113`, `identity-service/.../application.yml:40` | Already covered in line 52 — add "no fallback: the app fails to start if the Key Vault secret is missing" |

Already well covered: hard-coded compose secrets, seed admin, gateway actuator, private endpoints for every data store, supply-chain scanning.

## 🟡 C. Feasibility / consistency points a judge may ask about
| # | Point | Suggestion |
|---|---|---|
| C1 | **Live slice region.** Our student policy allows only `southeastasia, centralindia, indonesiacentral, malaysiawest, austriaeast`. **East Asia (DR) is not allowed** for us — fine for NovaCorp's production design, but say so | Add one line: "DR region shown for production; the event subscription restricts regions" |
| C2 | Southeast Asia for the slice: **Container Apps env + public app verified working there**; App Service is quota-blocked there (doesn't matter, design uses ACA). **PostgreSQL Flexible Server, Key Vault private endpoint and ACR are not yet tested in SEA** | Run a quick quota test before relying on them (Diagram ↔ Portal consistency is penalised) |
| C3 | "Entra tokens for PostgreSQL" (line 29/45) — Spring JDBC needs the Azure passwordless JDBC plugin (dependency change) | Slice: DB password from Key Vault via managed identity; passwordless = Planned. Keep the claim but mark the slice honestly |
| C4 | "Event Hubs by configuration only" — true for SASL_SSL with a connection string; with managed identity Kafka needs an OAUTHBEARER callback library | Same honesty note; config via `SPRING_KAFKA_PROPERTIES_*` env vars works without code |
| C5 | Redis on Azure needs TLS + auth; gateway config only sets host/port | Needs `spring.data.redis.ssl.enabled` + password/Entra — env vars, small change |
| C6 | KEDA consumer scaling is capped by **partition count** (topics are 1 partition locally) | Say "Event Hubs with 4+ partitions per topic so finance/reporting can scale out at month-end" |
| C7 | Telemetry: services expose Micrometer/Prometheus but have **no App Insights agent** | Slice proof: Container Apps console logs → Log Analytics + an alert, or add the App Insights Java agent via `JAVA_TOOL_OPTIONS` |
| C8 | Starter JWT mismatch: compose hard-codes identity's secret differently from the gateway's `${JWT_SECRET}` — tokens won't verify as written (we had to override locally) | In Azure both apps read the same Key Vault secret — mention as a found-and-fixed issue |
| C9 | The gateway's rate-limited routes fail without Redis; `/api/v1/auth/**` has no limiter, so login works without Redis | Slice frontend + gateway + identity can skip Redis; mark Redis "Planned Only" |
| C10 | Files are on the `architecture` branch, not `main` | Merge to `main` (or confirm the organisers snapshot this branch) **before the lock** |
| C11 | Notes length | Check the rendered notes + diagram fit the **3-page** limit |

## ✅ D. Practical notes from running it locally (useful for the slice + Q&A)
- All 9 images build in ~4 min; full stack ~3.4 GB RAM, 8 services healthy in ~40 s.
- Cleanest slice = **frontend + api-gateway + identity-service + PostgreSQL** (identity needs only Postgres + the JWT secret; no Kafka/REST deps).
- Gateway env needed: `JWT_SECRET` (same Key Vault secret as identity), `IDENTITY_SERVICE_URL` (internal ACA FQDN), `CORS_ALLOWED_ORIGINS`, Redis host only if other routes are used.
- Each service needs `DB_HOST/DB_NAME/DB_USER/DB_PASSWORD` → Container Apps secrets backed by Key Vault references.
- Unknown paths return HTTP 500 instead of 404 (minor).
- Demo-worthy evidence: the live gateway-bypass result (HTTP 200 with a forged header, no token) → fixed in Azure by internal ingress.
