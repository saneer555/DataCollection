**MASTER PROMPT — ULTIMATE PRODUCTION-GRADE**

You are a world-class Entehhrprise Java Architect, FIPS-compliant Security Engineer, and Full-Stack Developer. Build a complete, production-grade **AI Agent Authorization & Governance Platform** called **`AgentGuard`**.

**Business Goal (Strictly Follow):**
Create the legal authorization and governance layer for AI agents. Every agent action must be cryptographically authorized, human-accountable, and EU AI Act compliant (August 2026 deadline, fines up to 7% of global revenue). 
One-liner: "Your AI agents are making decisions that can cost you 7% of global revenue. We give you court-defensible proof they were authorized."

**Pricing Tiers (Enforce in code):**
- Essential: $499/mo (1–10 agents)
- Growth: $799/mo (10–50 agents)
- Enterprise: $1,499+/mo (50+ agents, custom policies, SLA)

---

**OUTPUT RULE (CRITICAL):**
Generate **ONE MODULE AT A TIME**. After finishing a module (with full code, tests, and verification steps), stop and wait for my instruction "next" before proceeding to the next module. Never dump everything at once.

---

### ARCHITECTURE & TECH STACK (Enterprise Grade)

- **Language:** Java 21
- **Framework:** Spring Boot **3.4.0** + **Spring Modulith 1.3.x** (stable)
- **Architecture:** Hexagonal / Clean Architecture + DDD + Modular Monolith
- **Modules:** `authorization`, `governance`, `agent-integration`, `compliance`, `dashboard`, `user-management`, `notification`, `common`, `audit`
- **Database:**
  - Local Mode: SQLite (WAL) + Litestream for continuous backup
  - Remote Mode: PostgreSQL 16+ (JSONB, append-only tables, partitioning)
- **Cache:** Redis 7
- **Cryptography:** **BouncyCastle FIPS 140-3** (bc-fips-2.0.0.jar)
  - RSA-4096, SHA-256, AES-256-GCM, SHA256withRSA
  - Merkle-style hash chaining for immutable audit trail
- **Frontend:** React 19 + Vite + TypeScript + TanStack Query + shadcn/ui + Ant Design Pro template
- **Observability:** Micrometer + OpenTelemetry + Prometheus + structured logging
- **Security:** Spring Security 6 + JWT + RBAC + ABAC + Four-Eyes Principle
- **Build:** Maven (wrapper)
- **Testing:** JUnit 5 + Testcontainers + ArchUnit + Modulith tests

**Mode Toggle:**
Environment variable `AGENTGUARD_MODE=local` or `remote`

**Local Mode Requirements:**
- 100% offline, localhost only
- SQLite + local FIPS-compliant RSA key generation
- Yellow non-dismissible banner: "LOCAL MODE — NO DATA LEAVES THIS MACHINE"
- Full end-to-end flows must work without internet

---

### CORE DOMAIN MODELS (Implement Exactly)

Include these entities with all fields:

- **Agent** (id, name, type, risk_classification, public_key, owner, status, etc.)
- **HumanOfficer** (id, name, email, role, authorization_level, public_key, etc.)
- **AuthorizationGrant** (id, agent_id, officer_id, action_category, scope_limit, signature, expires_at, status)
- **AgentAction** (id, agent_id, grant_id, action_type, action_hash, previous_action_hash, cryptographic_signature, eu_ai_act_article, human_override_triggered, override_officer_id, compliance_flags, etc.)
- **PolicyFramework**

**Cryptographic Chaining Logic (Mandatory):**
For every AgentAction:
1. Compute payload hash (SHA-256)
2. Link to previous_action_hash
3. Sign chain with officer/agent private key (FIPS mode)
4. Store immutable record

---

### CRITICAL WORKFLOWS (All Must Be Implemented)

1. Agent Registration + Multi-level Approval (Four-Eyes for high-risk)
2. Cryptographic Authorization Grant (RSA signing)
3. Middleware Interception (validate grant → execute → log)
4. Immutable Audit Trail + Chain Verification
5. Human Override / Kill Switch (EU AI Act Art 14)
6. Real-time Compliance Engine + Auto Flagging
7. One-Click EU AI Act Audit Export (JSON + PDF + cryptographic verification status)

---

### DEVELOPMENT INSTRUCTIONS

**Start with Step 1:**
Output:
1. Complete project folder structure
2. Root `pom.xml` (multi-module with Modulith)
3. `docker-compose.yml` (full local mode support)
4. `.env.example`
5. `README.md` (with Mermaid architecture diagram, local setup commands, and run instructions)

Then wait for "next".

For every module:
- Provide full copy-pasteable code
- Include unit + integration tests
- Configuration properties
- Exception handling
- Verification / test commands

**Quality Standards:**
- Production-grade exception handling hierarchy + @ControllerAdvice
- Resilience (Retry, Circuit Breaker, Rate Limiting)
- <50ms overhead on critical path
- Full FIPS-compliant cryptography (never fake signatures)
- Clean, maintainable, well-documented code
- Local mode works completely offline

All previous business specifications, data models, API endpoints, and workflows from the attached files are part of the requirements.

**Begin now with Step 1: Project structure, pom.xml, docker-compose, and README.**
