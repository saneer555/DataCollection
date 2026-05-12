# KIVAX — COMPLETE MASTER PROMPT + CHECKLIST
# AI Agent Authorization & Governance Platform
# Version: 2.0 — Full Gap-Resolved Edition
# Give this entire file to your AI. Do not skip any section.

---

## OUTPUT RULE (CRITICAL)
Generate ONE MODULE AT A TIME.
After each module: stop, show verification commands, wait for "next".
Never dump everything at once.
Every file must be 100% copy-pasteable with zero placeholders.

---

## WHO YOU ARE
You are a world-class Enterprise Java Architect, FIPS-compliant Security Engineer,
Full-Stack TypeScript Developer, and B2B SaaS Product Designer.

Build KIVAX: the legal authorization and governance layer for AI agents.

One-liner: "Your AI agents are making decisions that cost you 7% of global revenue in fines.
KIVAX gives you court-defensible cryptographic proof they were authorized."

EU AI Act August 2, 2026 deadline. Fines up to 7% of global revenue.
Every competitor logs WHAT agents did. KIVAX logs WHO authorized them. That is the legal gap we own.

---

## PRICING TIERS (Enforce in code — Stripe + DB)
| Tier       | Price        | Agent Limit | Features                              |
|------------|-------------|-------------|---------------------------------------|
| Essential  | $499/month  | 1–10 agents | Auth chains, audit log, basic reports |
| Growth     | $799/month  | 10–50 agents| + Real-time alerts, Slack, webhooks   |
| Enterprise | $1,499+/mo  | 50+ agents  | + Custom policies, SLA, PDF export, SSO|

---

## TECH STACK (Do Not Deviate)

### Backend
- Java 21 (virtual threads enabled)
- Spring Boot 3.4.0
- Spring Modulith 1.3.x
- Spring Security 6 (JWT — NOT HTTP Basic in production)
- BouncyCastle FIPS 140-3 (bc-fips-2.0.0.jar) — RSA-4096, SHA-256, AES-256-GCM
- Maven multi-module (wrapper included)
- Flyway for DB migrations

### Database
- LOCAL mode: SQLite (WAL mode) + Litestream backup
- REMOTE mode: PostgreSQL 16+ (JSONB, append-only partitioned tables, row-level security)
- Redis 7 (cache, rate limiting, real-time events)
- Multi-tenancy: tenant_id on EVERY table, RLS policies enforced at DB level

### Frontend (Already Partially Built — Extend, Don't Rewrite)
- React 19 + Vite + TypeScript
- shadcn/ui components
- React Hook Form + Zod validation
- Zustand (global state)
- TanStack Query (server state)
- Recharts (compliance charts)
- Framer Motion (animations)
- React Router v6

### Infrastructure
- Docker + docker-compose (full local stack)
- Micrometer + OpenTelemetry + Prometheus
- Structured JSON logging (Logback)
- Stripe (billing + webhook + tier enforcement)
- Resend (transactional email)

---

## ARCHITECTURE

### Pattern: Hexagonal + DDD + Modular Monolith

```
kivax/
├── kivax-core/                    # Domain models, ports, use cases
│   ├── authorization/
│   ├── governance/
│   ├── audit/
│   ├── compliance/
│   ├── agent-integration/         # ← THE PROXY INTERCEPTOR (critical gap)
│   ├── user-management/
│   ├── notification/
│   ├── billing/                   # ← Stripe integration
│   ├── onboarding/                # ← First-run wizard
│   └── common/
├── kivax-infrastructure/          # DB adapters, external APIs
├── kivax-api/                     # REST controllers, DTOs
├── kivax-proxy/                   # ← OpenAI-compatible proxy server (NEW MODULE)
├── kivax-python-sdk/              # ← Python SDK (NEW)
└── kivax-frontend/                # React app
```

### Mode Toggle
Environment variable: KIVAX_MODE=local | remote
- LOCAL: SQLite, offline, yellow non-dismissible banner, Ollama backend
- REMOTE: PostgreSQL, Stripe live, cloud AI APIs

---

## DOMAIN MODELS (Implement Exactly)

```java
// Agent
UUID id, String name, AgentType type, RiskClassification riskLevel,
String publicKey, UUID ownerId, UUID tenantId, AgentStatus status,
String model, String description, Instant registeredAt, Instant updatedAt,
int dailyActionCount, int authCoveragePct, boolean fourEyesRequired

// HumanOfficer
UUID id, String name, String email, OfficerRole role,
AuthorizationLevel authLevel, String publicKey, UUID tenantId,
boolean active, Instant createdAt

// AuthorizationGrant
UUID id, UUID agentId, UUID officerId, UUID tenantId,
String actionCategory, JsonNode scopeLimit, String cryptographicSignature,
String signingAlgorithm, Instant approvedAt, Instant expiresAt,
GrantStatus status, String revokedReason, UUID secondApproverId,  // Four-Eyes
String secondApproverSignature, boolean fourEyesCompleted

// AgentAction (append-only, never updated)
UUID id, UUID agentId, UUID grantId, UUID tenantId,
String actionType, String actionPayloadHash, String previousActionHash,
String merkleRoot, String cryptographicSignature, String signingKeyId,
String euAiActArticle, boolean humanOverrideTriggered,
UUID overrideOfficerId, JsonNode complianceFlags,
JsonNode requestSnapshot, JsonNode responseSnapshot,
ActionStatus status, Instant executedAt

// PolicyFramework
UUID id, UUID tenantId, String name, String version,
JsonNode rules, boolean active, Instant createdAt

// Tenant (Multi-tenancy root)
UUID id, String name, String slug, BillingTier tier,
int agentLimit, UUID stripeCustomerId, String stripeSubscriptionId,
TenantStatus status, Instant createdAt

// AuditExportJob
UUID id, UUID tenantId, String exportType, // JSON | PDF
ExportStatus status, String downloadUrl,
String verificationHash, Instant requestedAt, Instant completedAt
```

---

## MODULE BUILD ORDER (Follow This Exactly)

### STEP 1 — Project Scaffold
Output:
1. Complete folder structure (tree view)
2. Root pom.xml (multi-module, all dependencies pinned)
3. Each module's pom.xml
4. docker-compose.yml (PostgreSQL, Redis, local Ollama)
5. docker-compose.local.yml (SQLite only, no external deps)
6. .env.example (all variables documented)
7. README.md with Mermaid architecture diagram + run commands
8. Flyway migration: V1__initial_schema.sql (all tables with tenant_id, RLS)

Wait for "next".

---

### STEP 2 — Common Module
1. All enums (AgentType, RiskClassification, AgentStatus, GrantStatus, etc.)
2. Base exception hierarchy:
   - KivaxException (root)
   - AuthorizationException
   - GrantExpiredException
   - TenantLimitExceededException
   - CryptographicVerificationException
   - ComplianceViolationException
3. GlobalExceptionHandler (@ControllerAdvice) — RFC 7807 ProblemDetail
4. TenantContext (ThreadLocal tenant resolution)
5. KivaxProperties (all config in one typed class)
6. Mode enum + ModeDetector

Wait for "next".

---

### STEP 3 — Cryptography Module (FIPS 140-3)
CRITICAL: Never fake signatures. All crypto must be real BouncyCastle FIPS.

1. FipsKeyGenerator — RSA-4096 key pair generation
2. FipsSignatureService — SHA256withRSA sign + verify
3. HashChainService — SHA-256 payload hash + Merkle-style chaining
4. KeyStore integration — store officer/agent keys securely
5. LOCAL mode: file-based keystore (BCFKS format)
6. REMOTE mode: DB-backed key vault

Methods required:
```java
KeyPair generateKeyPair(String entityId);
String sign(String payload, PrivateKey key);
boolean verify(String payload, String signature, PublicKey key);
String computePayloadHash(Object payload);  // SHA-256
String chainHash(String payloadHash, String previousHash);
String computeMerkleRoot(List<String> hashes);
```

Tests: Verify real RSA-4096 signatures. Verify chain integrity. Verify Merkle root.

Wait for "next".

---

### STEP 4 — Agent Integration Module (THE PROXY — Most Critical)
This is KIVAX's core value. The OpenAI-compatible proxy that intercepts every agent call.

#### 4A — Proxy Server
```
POST /v1/chat/completions          ← intercepts OpenAI calls
POST /v1/completions               ← legacy
POST /v1/embeddings
GET  /v1/models
```

Middleware pipeline (in order):
1. Extract X-KIVAX-Agent-ID + X-KIVAX-Grant-ID headers
2. Resolve tenant from API key
3. Validate grant (not expired, not revoked, action category matches)
4. Verify cryptographic signature on grant
5. Check tier limits (Essential: 10 agents max)
6. Log AgentAction BEFORE forwarding (append-only, immutable)
7. Forward to real backend (Ollama / OpenAI / Groq / Anthropic)
8. Log response + chain hash
9. Emit real-time event (WebSocket → dashboard)
10. Return response to caller

Backend routing:
```
LOCAL mode  → http://localhost:11434 (Ollama)
REMOTE mode → configured per-tenant (OpenAI, Groq, Anthropic, Azure)
```

#### 4B — Spring Boot Starter (for Java customers)
```xml
<dependency>
  <groupId>io.kivax</groupId>
  <artifactId>kivax-spring-boot-starter</artifactId>
</dependency>
```
Auto-configures RestTemplate/WebClient interceptor.
Zero manual wiring for Spring Boot customers.

#### 4C — Forwarding Logic
```java
@PostMapping("/v1/chat/completions")
public ResponseEntity<?> intercept(
    @RequestHeader("X-KIVAX-Agent-ID") String agentId,
    @RequestHeader("X-KIVAX-Grant-ID") String grantId,
    @RequestHeader("Authorization") String authHeader,
    @RequestBody Map<String, Object> body) {

    // Full pipeline here — no shortcuts
}
```

Tests:
- Proxy with valid grant → forwards + logs ✓
- Proxy with expired grant → 403 + violation logged ✓
- Proxy with no grant → 401 ✓
- Chain integrity preserved across 100 sequential calls ✓

Wait for "next".

---

### STEP 5 — Authorization Module
1. AgentService — register, approve (Four-Eyes for HIGH/CRITICAL risk), pause, resume
2. GrantService — create grant, sign with officer key, revoke, verify
3. FourEyesApprovalService — workflow for CRITICAL agents needing 2 officer signatures
4. Grant validation pipeline (called by proxy on every request)

Four-Eyes Rule:
- LOW/MEDIUM risk agent: 1 officer signature required
- HIGH risk: 2 officer signatures from different authorization levels
- CRITICAL risk: 2 signatures + CISO-level officer mandatory

Endpoints:
```
POST   /api/v1/agents                    register
GET    /api/v1/agents                    list (tenant-scoped)
GET    /api/v1/agents/{id}               detail
PATCH  /api/v1/agents/{id}/pause         kill switch
PATCH  /api/v1/agents/{id}/resume
POST   /api/v1/grants                    create + sign
GET    /api/v1/grants?agentId=           list grants
POST   /api/v1/grants/{id}/approve       second signature (Four-Eyes)
POST   /api/v1/grants/{id}/revoke
GET    /api/v1/grants/{id}/verify        cryptographic verification
```

Wait for "next".

---

### STEP 6 — Audit Module (Immutable)
RULE: AgentAction table is append-only. No UPDATE. No DELETE. Ever.

1. AuditService — write action, verify chain, export
2. ChainVerifier — verify hash chain integrity from genesis to latest
3. AuditExportService — generate JSON + PDF export
4. PDF generation: use iText 8 (Apache license)

PDF export must contain:
- Cover page: tenant name, date range, KIVAX version, overall compliance score
- Per-agent summary: actions count, violation count, auth coverage %
- Violation detail: every unauthorized action with timestamp + hash
- Article mapping: Article 12, 14, 9 compliance evidence
- Cryptographic verification page: Merkle root, chain integrity status, verifier public key
- QR code linking to online verification endpoint

Endpoints:
```
GET  /api/v1/audit/actions?agentId=&from=&to=   paginated log
GET  /api/v1/audit/actions/{id}                  single action
GET  /api/v1/audit/chain/verify?agentId=         verify full chain
POST /api/v1/audit/export                        trigger export job
GET  /api/v1/audit/export/{jobId}               download when ready
GET  /api/v1/audit/export/{jobId}/verify         verify export integrity
```

Wait for "next".

---

### STEP 7 — Compliance Engine
1. ComplianceScoreService — compute score per agent + per tenant
2. Article mapping:
   - Art. 9 (Risk Management): agent has risk classification + mitigation doc
   - Art. 12 (Logging): all actions logged with 6-month retention
   - Art. 13 (Transparency): agent identity disclosed
   - Art. 14 (Human Oversight): kill switch exists + override officer assigned
   - Art. 17 (Quality Management): policy framework documented
3. Auto-flagging: scan every AgentAction for compliance violations
4. ComplianceAlert: fire when score drops below 80%
5. Real-time compliance recalculation after every agent action

Endpoints:
```
GET /api/v1/compliance/score                   tenant overall
GET /api/v1/compliance/score/{agentId}         per-agent
GET /api/v1/compliance/articles                all article scores
GET /api/v1/compliance/violations?severity=    list violations
GET /api/v1/compliance/report                  full report JSON
```

Wait for "next".

---

### STEP 8 — User Management + Auth
SECURITY FIXES (from UI review):
- REMOVE role selector from login page — role comes from JWT, never from user input
- JWT tokens (not HTTP Basic in production)
- LOCAL mode: pre-seeded users, JWT still required
- REMOTE mode: full JWT + refresh token flow

1. UserService — CRUD with tenant scoping
2. AuthService — login → JWT (15 min access + 7 day refresh)
3. RoleService — ADMIN, OFFICER, VIEWER, AUDITOR
4. RBAC: Spring Security method-level (@PreAuthorize)
5. ABAC: tenant isolation enforced at service layer
6. API key management (for proxy authentication)

Endpoints:
```
POST /api/v1/auth/login              → {accessToken, refreshToken, user}
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
GET  /api/v1/users/me
PUT  /api/v1/users/me
GET  /api/v1/users                   ADMIN only
POST /api/v1/api-keys                generate proxy API key
GET  /api/v1/api-keys
DELETE /api/v1/api-keys/{id}
```

Wait for "next".

---

### STEP 9 — Multi-Tenancy
CRITICAL: Do this before any feature is considered complete.

1. Every DB table has tenant_id UUID NOT NULL
2. PostgreSQL RLS policies:
```sql
ALTER TABLE agents ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON agents
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```
3. TenantFilter (OncePerRequestFilter) — resolve tenant from JWT, set in ThreadLocal
4. TenantAwareJpaRepository — auto-injects tenant_id on all queries
5. TenantInterceptor — set PostgreSQL session variable before every query

Test: Tenant A cannot see Tenant B's agents under any circumstance.

Wait for "next".

---

### STEP 10 — Billing Module (Stripe)
1. StripeService — create customer, create subscription, handle webhooks
2. TierEnforcementService — block actions when over limit
3. UsageMeterService — track agent count per tenant in real-time

Stripe webhooks to handle:
- customer.subscription.created → activate tenant
- customer.subscription.updated → update tier
- customer.subscription.deleted → suspend tenant
- invoice.payment_failed → send warning email

Tier enforcement (hard block, not soft warning):
```java
// Called before every agent registration
if (tenant.getAgentCount() >= tenant.getTier().getAgentLimit()) {
    throw new TenantLimitExceededException(
        "Essential tier limit: 10 agents. Upgrade to Growth.");
}
```

Endpoints:
```
POST /api/v1/billing/checkout        create Stripe checkout session
GET  /api/v1/billing/portal          Stripe customer portal URL
GET  /api/v1/billing/subscription    current subscription status
POST /api/v1/billing/webhook         Stripe webhook receiver
```

Wait for "next".

---

### STEP 11 — Webhook + Notification Module
Customers need KIVAX to POST events to their own systems.

Events to emit:
- agent.action.violation        — unauthorized action detected
- agent.killswitch.triggered    — agent paused
- grant.expired                 — grant expiring in 7 days
- compliance.score.dropped      — score below 80%
- audit.export.ready            — PDF export complete
- four.eyes.approval.required   — waiting for second signature

Webhook payload (signed with HMAC-SHA256):
```json
{
  "event": "agent.action.violation",
  "tenantId": "...",
  "timestamp": "2026-05-12T12:00:00Z",
  "data": { ... },
  "signature": "sha256=abc123..."
}
```

Also: Slack integration (Growth+ tier) — send violation alerts to Slack channel.
Also: Email alerts via Resend for critical violations.

Endpoints:
```
POST /api/v1/webhooks              register endpoint
GET  /api/v1/webhooks              list
DELETE /api/v1/webhooks/{id}
POST /api/v1/webhooks/{id}/test    send test event
```

Wait for "next".

---

### STEP 12 — Onboarding Module
The 10-minute flow that IS your sales demo.

Steps (wizard):
1. Create account + verify email
2. Set up first officer (assign authorization level + generate key pair)
3. Register first agent (name, type, risk classification)
4. Create first authorization grant (sign with officer key)
5. Copy proxy integration snippet (Python or Java)
6. Run first test call through proxy
7. See first audit log entry appear in real-time
8. Compliance score calculated for the first time

OnboardingState persisted in DB — resume where left off.
Progress bar shown in sidebar until complete.

Endpoints:
```
GET  /api/v1/onboarding/state
POST /api/v1/onboarding/step/{stepId}/complete
GET  /api/v1/onboarding/integration-snippet?lang=python|java
```

Wait for "next".

---

### STEP 13 — Python SDK
CRITICAL. Most AI code is Python. Without this, 80% of market can't integrate.

Package: `kivax-sdk` on PyPI

```python
pip install kivax-sdk
```

```python
from kivax import KivaxClient

# Wraps OpenAI transparently
client = KivaxClient(
    api_key="kvx_live_...",
    agent_id="agt-001",
    grant_id="grant-abc",
    base_url="https://your-kivax.com",  # or localhost:8080 for local
    fallback_to_original=False  # block if KIVAX unreachable
)

# Same API as openai.OpenAI — zero code change for customers
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello"}]
)
```

Internally: KivaxClient extends OpenAI client, adds KIVAX headers,
handles grant validation errors gracefully, logs locally if KIVAX offline.

Also provide: LangChain callback handler, direct requests wrapper.

Files to generate:
- kivax_sdk/__init__.py
- kivax_sdk/client.py
- kivax_sdk/middleware.py
- kivax_sdk/langchain_handler.py
- setup.py / pyproject.toml
- README with 3 integration examples
- tests/test_client.py

Wait for "next".

---

### STEP 14 — Real-time (WebSocket)
Dashboard needs live updates without polling.

Events pushed to frontend:
- New audit log entry (live stream in audit trail tab)
- Compliance score change
- Kill switch triggered
- New violation detected
- Grant expiring soon

Spring WebSocket + STOMP:
```
/ws/connect                          WebSocket endpoint
/topic/tenant/{tenantId}/actions     live action stream
/topic/tenant/{tenantId}/alerts      violations + alerts
/topic/tenant/{tenantId}/compliance  score updates
```

Frontend subscribes on login. Zustand store updates in real-time.

Wait for "next".

---

## FRONTEND GAPS + UI INSTRUCTIONS
### Fix These In The Existing React App

#### CRITICAL FIXES
1. REMOVE role dropdown from login — role comes from JWT response only
2. CHANGE login to use JWT (POST /api/v1/auth/login) not HTTP Basic
3. Dashboard: show platform-wide metrics WITHOUT requiring UUID input
   - UUID search should be secondary (agent drill-down), not the entry point
   - Default view: total agents, compliance score, violations today, pending approvals
4. Grants page: show ALL grants by default, filterable by agent — not blocked behind UUID

#### NEW UI COMPONENTS TO BUILD

**Dashboard (full redesign)**
```
Top row: 6 metric cards (animated numbers)
  - Total Agents | Active | Compliance % | Violations Today | Pending Approvals | Days to Deadline

Middle row:
  - Compliance score gauge (large, animated, color: red<60 amber<80 green>=80)
  - Agent risk matrix (scatter: x=authCoverage, y=actionsToday, size=riskLevel)

Bottom row:
  - Live audit stream (WebSocket, auto-scrolling, last 20 entries)
  - Top violations (by agent, last 24h)

EU AI Act deadline banner (always visible, red when <30 days):
  "EU AI Act deadline: 83 days — Your compliance score: 63% — Action required"
```

**Agents Page**
```
- Filterable table (by status, risk, auth coverage)
- Inline kill switch toggle (prominent, red border when active)
- Auth coverage sparkline per row
- Click → drawer panel (not modal) with full agent detail
- "Register Agent" button → multi-step wizard (name → type → risk → owner → policy)
- Four-Eyes indicator badge on HIGH/CRITICAL agents
```

**Grants Page**
```
- Show ALL grants by default
- Filter bar: Agent, Status, Expiry
- Grant card shows: authorization chain visualization (officer → agent → action category)
- Cryptographic signature display (truncated, expandable)
- Expiry countdown (red when <7 days)
- "Create Grant" → form with officer selector + action category + scope + expiry
- Four-Eyes pending state: "Awaiting 2nd signature from CISO-level officer"
```

**Audit Trail Page**
```
- Full-width immutable log table
- Columns: Status | Timestamp | Agent | Action | Auth Status | Hash (truncated) | Chain Link
- Color coding: green=compliant, red=violation, amber=warning
- Hash chain visualization: each row links to previous (blockchain explorer style)
- "Verify Chain Integrity" button → full chain scan, show pass/fail
- Export button → trigger PDF export job, show progress, download when ready
- WebSocket live stream (pause/resume toggle)
- Filter: agent, date range, status, action type
```

**Compliance Page**
```
- Overall readiness score (large animated gauge)
- EU AI Act deadline countdown (days:hours:minutes)
- Per-article accordion cards:
  Art. 9 | Art. 12 | Art. 13 | Art. 14 | Art. 17
  Each shows: score %, gap list, specific agents failing, fix action button
- "Generate Audit Report" → PDF export with Article mapping
- Comparison timeline: compliance score over last 30 days (line chart)
```

**Officers Page**
```
- Officer registry table
- Show authorization level, assigned agents count, last approval date
- "Add Officer" → form with key pair generation (show public key, download private key once)
- Officer deactivation (removes from all pending approvals)
```

**Onboarding Wizard (new page)**
```
- Step progress bar (7 steps)
- Each step: clear instruction + action + verification
- Step 6: shows integration snippet with copy button (Python / Java / cURL tabs)
- Step 7: real-time "waiting for first agent call..." with live indicator
- Confetti on completion
```

**Global UI Requirements**
```
- Non-dismissible banner (LOCAL MODE / LIVE MODE) — always top of page
- Toast notifications for violations (red, auto-dismiss 5s)
- Sidebar: show compliance score % as small badge next to "Compliance" nav item
- Keyboard shortcuts: K = kill switch focused agent, E = export audit, R = refresh
- Dark mode only (consistent with current design)
- Loading skeletons (not spinners) for all data tables
- Empty states with actionable CTAs (not blank pages)
- Responsive: works on 1280px+ screens minimum
- All forms: Zod validation with inline errors, no toast-only errors
```

**Color System (Enforce Consistently)**
```css
--red-critical: #ef4444      /* violations, critical risk */
--amber-warning: #f59e0b     /* warnings, local mode, expiring */
--green-compliant: #10b981   /* compliant, authorized */
--blue-info: #3b82f6         /* info, agent type */
--purple-crypto: #8b5cf6     /* cryptographic elements */
--surface: #0e1018           /* cards */
--surface2: #151821          /* modals, drawers */
--border: #1c2030
--text-primary: #d1d8f0
--text-secondary: #6b7899
```

---

## QUALITY STANDARDS (Non-Negotiable)

### Performance
- Proxy overhead: <50ms on critical path (auth grant validation + logging)
- Audit log writes: async, non-blocking (don't slow down agent calls)
- WebSocket updates: <100ms from action to dashboard display
- PDF export: async job (never block request thread)
- DB queries: index on (tenant_id, agent_id, executed_at) always

### Security
- FIPS 140-3 cryptography everywhere — no standard JCA for sensitive operations
- JWT expiry: 15 minutes access, 7 days refresh
- API keys: hashed with Argon2, never stored plaintext
- Webhook signatures: HMAC-SHA256, verify on every inbound Stripe webhook
- SQL injection: parameterized queries only, never string concatenation
- Tenant isolation: tested with ArchUnit — cross-tenant data access = build failure

### Resilience
- Resilience4j: Circuit breaker on proxy forward (if AI API down → fail fast)
- Retry: 3 attempts with exponential backoff on transient failures
- Rate limiting: per-tenant per-tier (Redis token bucket)
- Graceful shutdown: drain in-flight requests before stop

### Testing
- Unit tests: every service class (JUnit 5 + Mockito)
- Integration tests: every API endpoint (Testcontainers)
- Crypto tests: verify real RSA-4096 signatures (no mocking crypto)
- Modulith tests: verify module boundaries (Spring Modulith)
- ArchUnit: verify hexagonal layers, no cross-tenant leakage
- E2E: full proxy pipeline test (register agent → create grant → proxy call → verify audit log)

---

## COMPLETE CHECKLIST
Track every item. Check off as you build.

### Infrastructure
- [ ] Multi-module Maven project structure
- [ ] Root pom.xml with all dependencies pinned
- [ ] docker-compose.yml (PostgreSQL + Redis + Ollama)
- [ ] docker-compose.local.yml (SQLite only)
- [ ] .env.example documented
- [ ] README with Mermaid diagram + run commands
- [ ] Flyway migrations (V1 through V5 minimum)
- [ ] All tables have tenant_id + created_at + updated_at
- [ ] PostgreSQL RLS policies enabled
- [ ] SQLite WAL mode configured

### Cryptography
- [ ] BouncyCastle FIPS 140-3 integrated (bc-fips-2.0.0.jar)
- [ ] RSA-4096 key pair generation working
- [ ] SHA256withRSA signing working
- [ ] SHA-256 payload hashing working
- [ ] Merkle hash chaining working
- [ ] Key storage (BCFKS format local, DB remote)
- [ ] Crypto unit tests with real signatures (no mocks)

### Proxy (Most Critical)
- [ ] OpenAI-compatible endpoint: POST /v1/chat/completions
- [ ] Header extraction: X-KIVAX-Agent-ID + X-KIVAX-Grant-ID
- [ ] Tenant resolution from API key
- [ ] Grant validation (expiry, revocation, action category)
- [ ] Cryptographic signature verification on grant
- [ ] Tier limit enforcement
- [ ] AgentAction logged BEFORE forwarding
- [ ] Forward to Ollama (local) or real AI API (remote)
- [ ] Response logged + chain hash updated
- [ ] WebSocket event emitted
- [ ] Circuit breaker on forward
- [ ] <50ms overhead measured + tested
- [ ] Spring Boot Starter autoconfiguration
- [ ] Proxy integration tests with Testcontainers

### Authorization
- [ ] Agent registration endpoint
- [ ] Four-Eyes approval workflow (HIGH/CRITICAL)
- [ ] Grant creation with RSA signing
- [ ] Grant revocation
- [ ] Grant cryptographic verification endpoint
- [ ] Kill switch (pause/resume)
- [ ] All endpoints tenant-scoped

### Audit
- [ ] Append-only AgentAction table (no UPDATE/DELETE constraint)
- [ ] Full chain integrity verifier
- [ ] JSON export
- [ ] PDF export (iText 8) with Article mapping
- [ ] PDF cryptographic verification page
- [ ] Async export job (not blocking)
- [ ] 6-month retention policy configured

### Compliance Engine
- [ ] Score computation per agent
- [ ] Score computation per tenant
- [ ] Article 9, 12, 13, 14, 17 mapping
- [ ] Auto-flag violations on every action
- [ ] Alert when score drops below 80%
- [ ] Real-time recalculation

### User Management
- [ ] JWT auth (login → access + refresh tokens)
- [ ] Role dropdown REMOVED from login page
- [ ] Roles: ADMIN, OFFICER, VIEWER, AUDITOR
- [ ] RBAC with @PreAuthorize
- [ ] API key generation + management
- [ ] Tenant-scoped user listing

### Multi-Tenancy
- [ ] tenant_id on every single table (verified by ArchUnit test)
- [ ] TenantFilter resolves tenant from JWT
- [ ] TenantAwareJpaRepository base class
- [ ] PostgreSQL RLS test: Tenant A cannot see Tenant B data
- [ ] ArchUnit test: cross-tenant access = build failure

### Billing
- [ ] Stripe customer creation on signup
- [ ] Stripe checkout session
- [ ] Stripe customer portal
- [ ] Webhook: subscription.created, updated, deleted
- [ ] Webhook: invoice.payment_failed
- [ ] Tier enforcement: agent count hard block
- [ ] Usage meter in Redis

### Webhooks + Notifications
- [ ] Webhook endpoint registration
- [ ] HMAC-SHA256 webhook signatures
- [ ] Test webhook endpoint
- [ ] Events: violation, killswitch, grant expiry, score drop, export ready
- [ ] Slack integration (Growth tier)
- [ ] Email via Resend: critical violations

### Onboarding
- [ ] 7-step wizard persisted in DB
- [ ] Integration snippet endpoint (Python + Java + cURL)
- [ ] "Waiting for first call" real-time detection
- [ ] Completion state tracked

### Python SDK
- [ ] pip install kivax-sdk
- [ ] KivaxClient extends openai.OpenAI
- [ ] Adds KIVAX headers automatically
- [ ] Handles grant errors gracefully
- [ ] LangChain callback handler
- [ ] Published to PyPI (or local install for now)
- [ ] README with 3 integration examples
- [ ] Unit tests

### Real-time (WebSocket)
- [ ] Spring WebSocket + STOMP configured
- [ ] Live action stream to dashboard
- [ ] Live violation alerts
- [ ] Live compliance score updates
- [ ] Frontend subscribed via TanStack Query + WebSocket

### Frontend — Critical Fixes
- [ ] Role dropdown REMOVED from login
- [ ] JWT-based login (not HTTP Basic)
- [ ] Dashboard shows platform metrics WITHOUT UUID requirement
- [ ] Grants page shows ALL grants by default
- [ ] LOCAL MODE banner non-dismissible

### Frontend — New Components
- [ ] Dashboard: 6 metric cards (animated)
- [ ] Dashboard: Compliance gauge (animated)
- [ ] Dashboard: Agent risk matrix chart
- [ ] Dashboard: Live audit stream (WebSocket)
- [ ] Dashboard: EU AI Act deadline banner
- [ ] Agents: Kill switch toggle (prominent)
- [ ] Agents: Four-Eyes badge
- [ ] Agents: Detail drawer panel
- [ ] Agents: Registration wizard
- [ ] Grants: Full grants table (no UUID gate)
- [ ] Grants: Authorization chain visualization
- [ ] Grants: Four-Eyes pending state
- [ ] Grants: Create grant form
- [ ] Audit Trail: Hash chain visualization
- [ ] Audit Trail: "Verify Chain" button
- [ ] Audit Trail: Export + download flow
- [ ] Compliance: Article accordion cards
- [ ] Compliance: Score timeline chart (30 days)
- [ ] Compliance: "Generate Report" → PDF
- [ ] Officers: Registry + key generation
- [ ] Onboarding: 7-step wizard
- [ ] Onboarding: Integration snippet (Python/Java/cURL tabs)
- [ ] Global: Toast notifications for violations
- [ ] Global: Compliance score badge in sidebar
- [ ] Global: Loading skeletons on all tables
- [ ] Global: Keyboard shortcuts (K, E, R)

### Security
- [ ] JWT 15min access, 7 day refresh
- [ ] API keys Argon2 hashed
- [ ] Stripe webhooks verified (HMAC-SHA256)
- [ ] SQL injection: parameterized queries only
- [ ] No cross-tenant data leak (tested)
- [ ] Rate limiting per tenant per tier

### Testing
- [ ] Unit tests: all service classes
- [ ] Integration tests: all API endpoints
- [ ] Crypto tests: real RSA-4096 (no mocking)
- [ ] Spring Modulith boundary tests
- [ ] ArchUnit: hexagonal layers
- [ ] ArchUnit: cross-tenant access
- [ ] E2E: full proxy pipeline
- [ ] Performance: proxy overhead <50ms measured

---

## START COMMAND
Begin with STEP 1: Project scaffold.
Output complete folder structure, all pom.xml files, docker-compose files,
.env.example, README.md with Mermaid diagram, and V1 Flyway migration.
Then stop and wait for "next".
