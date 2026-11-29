# NovaCorp ERP starter — Security Findings
*Scanned 29 Nov 2026 · gitleaks 8.30.1 · Semgrep 1.186.0 (397 rules) · Trivy 0.76.2 · plus manual logic review. Paths relative to the repo root. No secret values reproduced here.*

## Scanner summary
| Tool | Result |
|---|---|
| gitleaks (files + all 4 commits) | No leaks of high-entropy keys found |
| Semgrep | 4 findings: generic secret `docker-compose.yml:121` · bcrypt hash in seed migration `identity-service/.../V1__init.sql:31` · frontend container runs as root `frontend/Dockerfile:14` · nginx header redefinition `frontend/nginx.conf:9` |
| Trivy (offline mode — Maven Central rate-limited the venue IP) | 1 HIGH: `frontend/Dockerfile` has no non-root `USER` (DS-0002). 0 HIGH/CRITICAL CVEs in npm lockfile; pom.xml showed 0 but **offline mode can't resolve Spring Boot BOM versions, so Java CVEs are unverified** — add Trivy image scanning in CI (scan built images) |
| Clean | No SQL injection (all `@Query` are bound JPQL), every repository lookup is tenant-scoped, roles can't be self-assigned at register, no stack traces leaked, `ddl-auto: validate`, all service images run as non-root, `.env` is git-ignored |

## Findings — ranked
| # | Sev | Issue | Where | ERP impact | Fix (Azure / code) |
|---|---|---|---|---|---|
| 1 | **Critical** | Services trust `X-Tenant-Id` / `X-User-Id` / `X-Roles` headers with no token check; service ports 18081–18087 are published → bypass the gateway and impersonate any tenant/role | `services/*/config/TenantContextFilter.java:35-48`, `docker-compose.yml` ports | Cross-tenant read/write of ledgers, POs, customer PII | **Container Apps internal-only ingress** (only gateway public) in a VNet; services validate JWT / mTLS |
| 2 | **Critical** | Known default JWT secret used if `JWT_SECRET` unset; seed migration creates an `admin` (ROLE_ADMIN) account with a known password | `api-gateway/.../application.yml:113`, `identity-service/.../application.yml:40`, `identity-service/.../V1__init.sql:24-31` | Forge tokens for any tenant; known admin login | **Key Vault + Managed Identity**, no fallback (fail fast); remove seed admin; long-term Entra ID / RS256 |
| 3 | High | Hard-coded secrets in tracked compose: identity JWT secret literal (also mismatches the gateway's `${JWT_SECRET}`), all `DB_PASSWORD`s, `postgres/postgres` | `docker-compose.yml:19-20,119-121,134,153,171,186,202,219` | Credential leak in a public repo (−5 rule) | Container Apps secrets → Key Vault references; Postgres Entra/MI auth |
| 4 | High | Postgres 5432 (superuser), Redis 6379 (no password), Kafka 9092 (PLAINTEXT, no auth) published | `docker-compose.yml:22,36,56,61-62` | Data theft; forged ledger events | **PostgreSQL Flexible Server private access / private endpoint**, Azure Cache for Redis private endpoint + TLS, **Event Hubs (Kafka API) + Entra RBAC** |
| 5 | High | No role-based authorization anywhere (`X-Roles` parsed, never checked; no `@PreAuthorize`) | `*/config/TenantContext.java` | Any logged-in user can do admin actions | Gateway route role checks + `@PreAuthorize`; Entra app roles |
| 6 | High | No segregation of duties: same user creates (sets `unitCost`), submits and receives a PO; no APPROVED state | `procurement-service/.../PurchaseOrderService.java:49-112`, `PurchaseOrderController.java:27-51` | Procurement fraud (posts Dr Inventory / Cr AP) | `APPROVED` state, approver role, `approver != createdBy` |
| 7 | High | Internal saga endpoints `/api/v1/stock/receive|reserve|release` exposed via gateway | `api-gateway/.../application.yml:44-47` | Add stock without a PO, manipulate valuation | Remove from public routes; service-to-service identity |
| 8 | High | Kafka consumers trust `tenantId`/amounts in payload, `trusted.packages: "*"`, idempotency key lacks tenant, failed payloads logged and dropped (no DLQ) | `finance-service/.../LedgerService.java:44-72`, `SalesEventConsumer.java:26-30`, finance/reporting `application.yml:47` | Forged ledger entries; PII in logs | Event Hubs Entra auth/ACLs, DLQ, no payload logging, tenant in idempotency key |
| 9 | Medium | Self-registration into any tenant by slug; "Unknown tenant" error enables enumeration | `identity-service/.../AuthService.java:36-56,105` | Outsider joins a tenant and reads its data | Invite-only / Entra B2B; generic errors |
| 10 | Medium | No rate limit / lockout on login route | `api-gateway/.../application.yml:29-32` | Credential stuffing vs the known admin | **App Gateway WAF / Front Door WAF** rate rules, lockout |
| 11 | Medium | Refresh tokens: 7-day, no rotation/revocation; gateway doesn't check `typ`, so refresh token works as bearer | `JwtService.java:57-69`, `GatewayJwtService.java:30-37` | Stolen token = 7 days access | Check `typ=access`; rotate + store refresh tokens (Redis) |
| 12 | Medium | Rate-limit key uses client-supplied `X-User-Id` / `X-Forwarded-For` | `api-gateway/.../RateLimiterConfig.java:20-27` | Rate limit bypass | Key on verified claim / trusted proxy IP |
| 13 | Medium | Actuator open (identity `permitAll`, gateway exposes `prometheus` + `gateway` route table) | `identity-service/.../SecurityConfig.java:33`, `api-gateway/.../application.yml:124` | Info disclosure of internal routes | Separate internal management port |
| 14 | Medium | Access + refresh tokens in `localStorage` | `frontend/src/lib/auth.jsx:60,85` | XSS steals 7-day token | httpOnly Secure cookie (BFF) or MSAL in-memory |
| 15 | Medium | nginx: no CSP/HSTS/X-Frame-Options, no TLS, runs as root; images tag-pinned only | `frontend/nginx.conf`, `frontend/Dockerfile:8-14` | Clickjacking/XSS amplification | Front Door/App Gateway TLS + headers; `nginx-unprivileged` |
| 16 | Low | CORS `allowedHeaders: '*'` + credentials (origin from env) | `api-gateway/.../application.yml:23-26` | Misconfig risk | Pin exact frontend origin |
| 17 | Low | Weak password policy; distinct "disabled" error (enumeration) | `SecurityConfig.java:18`, `AuthService.java:65-70` | Easier cracking | Entra ID |

## Top 5 to fix in the 90-minute thin slice
1. **Only the gateway is public** — Container Apps internal ingress for services; no published DB/Redis/Kafka/service ports (#1, #4, #7).
2. **Secrets out of git** — remove compose literals + default JWT fallback; JWT key and DB password from **Key Vault via Managed Identity** (#2, #3). ← architectural proof #1
3. **Database private** — PostgreSQL Flexible Server with public access disabled (VNet/private endpoint) (#4). ← architectural proof #2
4. Drop the seed admin; check `typ=access` at the gateway (#2, #11).
5. Gateway role check + PO approval rule (`approver != createdBy`) if time allows (#5, #6).

## Threat model (paste into the notes sheet)
- **Assets:** employee PII (`identity_db.users`, customers), auth tokens/JWT signing key, financial ledgers (`finance_db`), POs and inventory valuation.
- **Trust boundary:** Internet → WAF (Front Door / App Gateway) → API gateway is the only public path; all services, databases, cache and event streaming are private (VNet, internal ingress, private endpoints).
- **Threats → controls:** token forgery → Key Vault-held signing key, no defaults, Entra ID; gateway bypass/tenant spoofing → network isolation + per-service token validation; data theft → private endpoints, TLS, encryption at rest; forged events → Event Hubs with Entra RBAC, idempotent tenant-keyed consumers, DLQ; credential stuffing → WAF rate limits + lockout; insider fraud → role-gated actions + procurement segregation of duties + audit logs.
- **Secrets:** JWT key, DB credentials, Redis/Event Hubs keys in Key Vault; workloads use Managed Identity; CI/CD uses GitHub Secrets (OIDC target).
- **Monitoring:** Application Insights + Log Analytics; no PII payloads in logs; actuator on internal port only.
