# NovaCorp ERP on Azure: Architecture Notes

**Team:** TheByteForce · **Primary region:** Southeast Asia (3 Availability Zones) · **DR region:** East Asia (paired)

![NovaCorp ERP architecture](architecture-diagram.png)

*Editable source: [`architecture-diagram.drawio`](architecture-diagram.drawio). Numbers 1–10 follow one request from the browser to the data tier. Letters mark the platform flows: A = secrets, B = telemetry, C = CI/CD, D = disaster recovery.*

**Request path:**
1. A user reaches **Azure Front Door** over HTTPS.
2. The user signs in with **Microsoft Entra ID** (SSO + MFA).
3. Front Door forwards the request over **Private Link** into an internal **Container Apps** environment: `/*` goes to the frontend, `/api/*` to the api-gateway.
4. The gateway verifies the JWT, which identity-service issued, and rate-limits each user in **Redis**.
5. The gateway routes the request to a domain service, adding trusted tenant and user headers.
6. Services call each other over REST, with circuit breakers.
7. Each service uses its own database on **PostgreSQL Flexible Server**.
8. Sales, inventory and procurement publish domain events to **Event Hubs** (Kafka protocol).
9. Finance and reporting consume those events to build the ledger and the read model.
10. PDF invoices, purchase orders and reports are stored in private **Blob Storage**.

## 1. Top 5 architectural decisions

| # | Decision | Why it fits NovaCorp | Rejected alternative |
|---|---|---|---|
| 1 | **Azure Container Apps** (workload-profile environment, VNet-injected, internal, zone-redundant) | Runs all 9 existing containers without changes and needs no Kubernetes operations team. KEDA autoscaling and per-second billing match the month-end spikes: it scales on HTTP load and Event Hubs lag, can drop consumers to zero, and gives blue/green deploys through revisions. | **AKS:** always-on node pools plus cluster upgrades and patching are costly for a 9-service app. **App Service:** no event-driven scaling and pays per plan even when idle. |
| 2 | **Front Door Premium + WAF + Private Link** as the only public entry point | Managed OWASP rules (DRS 2.1), bot protection, rate limiting, TLS 1.2+ and edge DDoS absorption in one service. Private Link means the VNet has **no public IP at all**. | **App Gateway WAF v2:** similar cost but regional, needs a public IP, and has no edge caching. **Front Door Standard:** no managed OWASP rules and no Private Link to origins. |
| 3 | **PostgreSQL Flexible Server**, General Purpose, **zone-redundant HA**, one database per service | Keeps each service's data separate (each service's own login can reach only its own DB) without paying for 7 servers. The standby in another AZ fails over automatically (RPO 0). Built-in PgBouncer absorbs the connection storm when Container Apps scale out. The app already uses PostgreSQL with Flyway migrations. | **One server per service:** about 7× the cost. **Azure SQL / Cosmos DB:** would need code and schema rewrites. |
| 4 | **Event Hubs Standard (Kafka endpoint)** + **Azure Managed Redis** | The Spring Kafka services connect by configuration only (bootstrap server, SASL_SSL). Auto-inflate adds throughput units at month-end and removes them afterwards. Redis supports the gateway's per-user rate limiter and a token deny-list. | **Self-managed Kafka on VMs/AKS:** ZooKeeper/KRaft operations and patching. **Confluent Cloud:** a second vendor and contract. **Service Bus:** would mean rewriting the Kafka producers and consumers. |
| 5 | **Identity-based access instead of stored secrets:** Entra ID for users, a **managed identity per service**, **Key Vault**, **GitHub OIDC** | Removes every hard-coded secret in the starter repo (see §2). Services get Entra tokens for PostgreSQL, Event Hubs, Redis, Storage and Key Vault. CI/CD has no stored cloud credentials. | **Connection strings and passwords in app settings or GitHub Secrets:** they leak, never get rotated, and fail the data-protection requirement. |

**Supporting choices:**
- **Blob Storage (ZRS)** holds documents, with versioning, soft delete, WORM retention for finance records, and lifecycle rules (hot → cool → archive).
- **Container Registry Premium** gives private access and geo-replication.
- **Application Insights + Log Analytics** provide observability.

## 2. Threat model and security posture

**Assets to protect:** employee PII (identity database); credentials and JWTs; the financial ledger (finance database plus the events that feed it); supplier invoices (Blob); and the deployment pipeline.

| Threat | Control in this design |
|---|---|
| Web exploits (SQL injection, XSS, RCE), bots, credential stuffing, DDoS | Front Door WAF in Prevention mode (OWASP DRS 2.1, Bot Manager, per-IP rate limit, geo-filter); gateway rate limit per user in Redis; edge DDoS absorption. There's no public IP to flood, so the ~US$2.9k/month DDoS Network Protection SKU isn't needed. |
| Account takeover, token theft | Entra SSO with MFA and Conditional Access (factory-site named locations, compliant devices). Short-lived access tokens (15 min) with refresh tokens. JWT signing moves from the starter's shared HS256 secret to **RS256 with the key held in Key Vault**. Redis deny-list for revoked tokens. |
| Spoofed identity headers / lateral movement | Every service except the gateway is internal-only. The gateway removes and re-sets `X-Tenant-Id` / `X-User-Id`, so services trust only headers that came through it. NSGs on every subnet; peer-to-peer TLS inside the environment. |
| Data exfiltration from data stores | PostgreSQL, Redis, Event Hubs, Storage, Key Vault and ACR are reachable **only through private endpoints**, with public network access disabled and Private DNS zones linked. Entra (managed identity) authentication; Storage shared keys disabled. |
| Insider / excessive privilege | Least-privilege Azure RBAC per managed identity (for example, finance can read only the finance DB and the sales-events consumer group). PIM for admin roles. Key Vault and PostgreSQL audit logs go to Log Analytics. |
| Data at rest / in transit | AES-256 at rest everywhere, with **customer-managed keys** in Key Vault for PostgreSQL and Storage. TLS 1.2+ end to end: Front Door → Private Link → peer TLS → PostgreSQL `require_secure_transport`, Redis TLS, Kafka SASL_SSL. |
| Supply chain (malicious dependency or image) | CodeQL + Dependabot on pull requests; Trivy image scan in CI; Defender for Cloud scans ACR images. Images are pulled only by managed identity (AcrPull). |
| Ransomware / accidental deletion | PostgreSQL PITR (35 days) plus geo-redundant backups; Blob versioning, soft delete and immutability; Key Vault soft delete and purge protection; resource locks on production data. |

**Problems in the starter repo, and the fixes:**
- **Hard-coded secrets:** `JWT_SECRET` and database passwords in `docker-compose.yml`, the Postgres init script and `application.yml` defaults. They move to Key Vault and are injected at runtime through managed identity.
- **Default admin login:** the identity migration seeds an `admin` user with a published password. It is disabled or rotated at first deployment and replaced by Entra SSO.
- **Gateway actuator:** the `gateway` actuator endpoint is reachable by any authenticated user and lets them change routes. It is turned off through configuration.

## 3. High availability, scaling and FinOps

| Failure | How the system survives it | Recovery time / data loss |
|---|---|---|
| Container or instance crash | Liveness and readiness probes (`/actuator/health/*`) restart the replica; ≥2 replicas for gateway, identity, sales and inventory; Resilience4j circuit breakers and retries already in the code | seconds / none |
| Availability Zone outage | Zone-redundant Container Apps environment; PostgreSQL zone-redundant HA (synchronous standby); Event Hubs, Redis, Storage (ZRS), Key Vault and ACR are all zone-redundant | < 2 min / **RPO 0** |
| Bad deployment | Container Apps revisions: send 10% of traffic first, roll back in one click | < 1 min |
| Accidental deletion or corruption | PITR restore, Blob versioning and soft delete, resource locks | minutes to an hour |
| Region outage | Geo-redundant DB backups (or a cross-region read replica), ACR geo-replication, RA-GZRS documents; Terraform recreates the environment in East Asia; Front Door fails over on health probes | **RTO 4 h / RPO ≤ 1 h** |

**Elastic scaling for month-end close:**
- **APIs** scale on HTTP concurrency (for example, 2 → 10 replicas).
- **Finance and reporting** scale on Event Hubs consumer lag, so they can run at zero overnight and burst while ledgers post.
- **A KEDA cron rule** pre-warms the gateway and the order and finance services on the last 3 business days of each month.
- **Event Hubs auto-inflate** grows from 2 to 6 throughput units only during the spike.
- **PgBouncer** handles the extra connections, so the database doesn't need to be up-sized.

**FinOps levers:**
- Consumption billing means idle replicas outside working hours cost very little.
- Nothing is sized for peak all month.
- A 1-year reservation on PostgreSQL saves about 35%.
- Log Analytics has a daily cap, 30-day retention and adaptive sampling.
- Blob lifecycle tiering.
- Budgets alert at 50/80/100% with anomaly alerts, and every resource is tagged by module for show-back.

## 4. Monthly cost estimate (production, pay-as-you-go, USD, approximate)

| Service | Sizing | ~US$/month |
|---|---|---|
| Front Door Premium + WAF | base fee + ~50 GB egress / 20M requests | 350 |
| Container Apps (Consumption) | ~6.5 vCPU / 13 GiB baseline, mostly idle off-hours, month-end burst | 300 |
| PostgreSQL Flexible | GP D2ds_v5, zone-redundant HA, 128 GB, geo-backup | 300 |
| Azure Managed Redis | small, HA | 60 |
| Event Hubs Standard | 2 TU, auto-inflate to 6 | 50 |
| Container Registry Premium | 1 replica (+ DR replica later) | 50 |
| App Insights + Log Analytics | ~1 GB/day with sampling | 90 |
| Private endpoints + Private DNS | 6 endpoints, 7 zones | 50 |
| Blob Storage, Key Vault, Defender plans, alerts | ZRS 500 GB; selected Defender plans | 55 |
| Document Intelligence (optional AI) | ~5,000 invoice pages | 50 |
| **Total** | | **≈ 1,350** (≈ 1,050 with a PostgreSQL reservation and an ACA savings plan) |

That's about **US$0.55–0.70 per employee per month**. The biggest controllable items are Front Door Premium and HA PostgreSQL. We keep both because the business named data protection and availability as hard constraints. Without them (Front Door Standard, non-HA database) the bill would be about US$650, but the database would lose zone failover and the backends would need public endpoints.

**Optional AI (practical, not decorative):** supplier invoices arrive as PDFs and pile up at month-end. **Document Intelligence** (prebuilt-invoice model, private endpoint, managed identity) extracts supplier, amounts and line items when a PDF lands in Blob. procurement-service then matches the invoice against the PO and goods receipt automatically (3-way match), and accounts-payable clerks review only the mismatches. Cost is about US$10 per 1,000 pages.

## 5. What we build live vs. what is design only

The diagram is the target production design. The live slice (Part B) proves part of it, and the README's Built Status Table records exactly what is Built, Partly Built or Planned Only.
- **Live slice:** frontend → api-gateway → identity-service on Container Apps, using a private PostgreSQL Flexible Server, Key Vault secrets via managed identity, GitHub Actions CI/CD and App Insights alerts.
- **Entra ID:** our Azure for Students account doesn't let us configure an Entra tenant for workforce SSO (app registrations, Conditional Access). So the slice keeps identity-service's own login, with secrets in Key Vault, and we mark Entra SSO **Planned Only**. In production NovaCorp's existing Microsoft 365 / Entra tenant would provide it.
- **Front Door Premium, zone-redundant HA, Event Hubs, Redis and DR** are costed and designed, but outside the slice because of the event budget.
