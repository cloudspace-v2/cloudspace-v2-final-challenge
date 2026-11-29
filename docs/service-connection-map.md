# NovaCorp ERP — Service Connection Map (verified locally)
*Built and run locally with Docker Compose on 29 Nov 2026 (all 9 images built in 4 min; 12 containers; ~3.4 GB RAM). Every arrow below was confirmed with a live end-to-end test unless marked "config only".*

## Diagram
```mermaid
flowchart LR
  U([Browser]) -->|1. HTTP :18090| FE[frontend<br/>React + nginx]
  U -->|2. REST + Bearer JWT :18080| GW[api-gateway<br/>Spring Cloud Gateway<br/>JWT check + rate limit]
  GW -->|rate-limit counters| R[(Redis)]
  GW -->|/api/v1/auth/**| ID[identity-service :8081]
  GW -->|/items/** /stock/**| INV[inventory-service :8082]
  GW -->|/orders/**| SAL[sales-service :8083]
  GW -->|/customers /vendors /prices| MD[master-data-service :8084]
  GW -->|/reports/**| REP[reporting-service :8085]
  GW -->|/purchase-orders/**| PRO[procurement-service :8086]
  GW -->|/finance/**| FIN[finance-service :8087]

  SAL -->|REST GET /prices/id| MD
  SAL -->|REST POST /stock/reserve·release| INV
  PRO -->|REST POST /stock/receive| INV

  SAL -. sales-events .-> K{{Kafka}}
  PRO -. procurement-events .-> K
  INV -. inventory-events .-> K
  K -. sales-events .-> FIN
  K -. procurement-events .-> FIN
  K -. sales-events .-> REP
  K -. inventory-events .-> REP

  ID --> D1[(identity_db)]
  INV --> D2[(inventory_db)]
  SAL --> D3[(sales_db)]
  MD --> D4[(master_data_db)]
  REP --> D5[(reporting_db)]
  PRO --> D6[(procurement_db)]
  FIN --> D7[(finance_db)]
```
*(Open in VS Code with the Mermaid preview extension, or paste into mermaid.live.)*

## 1. Synchronous connections (HTTP/REST)
| From | To | Call | Purpose | Verified |
|---|---|---|---|---|
| Browser | frontend (nginx) | GET static files | React SPA; API URL injected at start via `env-config.js` | ✅ |
| Browser | api-gateway | REST + `Authorization: Bearer` | Single API entry; validates JWT, strips & re-adds `X-Tenant-Id/X-User-Id/X-Roles` | ✅ (no token → 401) |
| api-gateway | identity-service | `/api/v1/auth/**` (public) | register, login, refresh → issues HS256 JWT (15 min) + refresh (7 days) | ✅ |
| api-gateway | 6 domain services | path-based routes | rate-limited via Redis (50–200 req/s per user) | ✅ |
| sales-service | master-data-service | `GET /api/v1/prices/{itemId}` | server-side authoritative price (client can't set price) | ✅ (order total 25.00 = 10 × 2.50) |
| sales-service | inventory-service | `POST /api/v1/stock/reserve` / `release` | saga step: reserve stock for an order (Resilience4j circuit breaker/retry) | ✅ (reserved 10) |
| procurement-service | inventory-service | `POST /api/v1/stock/receive` | goods receipt increases on-hand stock | ✅ (on-hand 100) |

## 2. Asynchronous connections (Kafka, PLAINTEXT, 1 partition each)
| Topic | Producer | Consumers (group) | Effect | Verified |
|---|---|---|---|---|
| `sales-events` | sales-service | finance-service, reporting-service | Dr Accounts Receivable / Cr Revenue; monthly revenue summary | ✅ lag 0 |
| `procurement-events` | procurement-service | finance-service | Dr Inventory / Cr Accounts Payable | ✅ lag 0 |
| `inventory-events` | inventory-service | reporting-service | stock movement log (StockReceived, StockReserved…) | ✅ lag 0 |

Finance and reporting have **no REST dependencies** — they only consume events (loosely coupled, can lag without breaking sales).

## 3. Data stores
| Store | Used by | Notes |
|---|---|---|
| PostgreSQL 16 — **7 databases, one per service** (`identity_db`, `inventory_db`, `sales_db`, `master_data_db`, `reporting_db`, `procurement_db`, `finance_db`) | each service owns its DB; schema by Flyway on startup | Database-per-service = no cross-service SQL joins |
| Redis 7 | **api-gateway only** (rate limiter) | inventory-service has the Redis library + config but never uses it (config only) |
| Kafka 3.8 (KRaft, single broker) | sales, procurement, inventory (produce); finance, reporting (consume) | no auth, no TLS, no DLQ |

## 4. Verified business flows
**Procure-to-pay:** create PO (DRAFT) → submit (SUBMITTED) → receive (RECEIVED) → procurement **REST** → inventory (+100 on hand) → `procurement-events` → finance posts **Dr Inventory 120 / Cr AP 120**.
**Order-to-cash:** create order → sales **REST** → master-data (price 2.50) → sales **REST** → inventory (reserve 10, available 90) → order CONFIRMED (25.00) → `sales-events` → finance posts **Dr AR 25 / Cr Revenue 25** and reporting updates **revenue-summary** (1 order, 25.00); `inventory-events` → reporting movement log.

## 5. Security observations confirmed live
- ✅ Gateway rejects calls without a token (401).
- ❌ **Gateway bypass works:** calling `inventory-service` directly on its published port with a forged `X-Tenant-Id` / `X-Roles: ROLE_ADMIN` header and **no token** returned HTTP 200 with tenant data. → In Azure, only the gateway (and frontend) may have external ingress; all services internal-only.
- Minor: unknown paths return HTTP 500 instead of 404 (exception handler catches `NoResourceFoundException`).

## 6. What this means for Azure (diagram mapping)
| Local component | Azure target | Why |
|---|---|---|
| frontend (nginx container) | Container Apps (external ingress) behind Front Door / App Gateway WAF | TLS, WAF, global edge |
| api-gateway | Container Apps (external ingress, only public API) — or APIM in front | sole public API; JWT validation, rate limit |
| 7 domain services | Container Apps, **internal ingress only**, one environment in a VNet | fixes gateway-bypass; scale to zero / KEDA autoscale for month-end |
| PostgreSQL (7 DBs) | **Azure Database for PostgreSQL Flexible Server**, private access (VNet), zone-redundant HA in prod | database-per-service kept as separate DBs on one server (cost) |
| Kafka | **Azure Event Hubs (Kafka endpoint)** — same Kafka client, just config change | managed, Entra auth, no broker to run |
| Redis | **Azure Cache for Redis** / Azure Managed Redis, private endpoint | gateway rate limiting |
| JWT secret, DB passwords | **Key Vault** via **Managed Identity** (Container Apps secret references) | zero secrets in git |
| Docker images | **Azure Container Registry** built by GitHub Actions | CI/CD + image scanning |
| Logs/metrics (actuator, Micrometer) | **Application Insights + Log Analytics** (Container Apps built-in) | traces across gateway → services → Kafka |

## 7. Thin-slice implications (Part B)
- **Cleanest slice: `frontend` + `api-gateway` + `identity-service` + PostgreSQL** — identity only needs Postgres + the JWT secret (no Kafka/REST deps). Login through the gateway = "one verified backend call".
- api-gateway needs `JWT_SECRET` (same value as identity), service URLs, `CORS_ALLOWED_ORIGINS`, and **Redis** for rate-limited routes (the `/auth/**` route has no rate limiter, so login works even without Redis — verify before relying on it).
- Adding inventory-service pulls in Kafka (stock events) — use Event Hubs or leave it out of the slice.
- The two JWT secrets must match: the tracked compose file has identity's secret hard-coded and different from the gateway's `${JWT_SECRET}`; locally we used a git-ignored `docker-compose.override.yml` + `.env`.
