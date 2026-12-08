# ADR-001: Backend Shape
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: Backend     Version: 0.2
PRD refs: OQ-5, CAP-AI-01, NFR-REL-02, FR-FRM-03, FR-SETT-04

> This is a proposal, not a decision. The team is what approves it.

> **Update 2026-12-01:** the framework is settled: **FastAPI** (OQ-5, ADR-005). The rest of the proposal (PostgreSQL, JWT, modular monolith, Render/Railway) is still Proposed. Option B (Supabase as the Backend) is not the choice. The middle path (Supabase as managed Postgres and Storage only) is not decided yet.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "proposal, not a decision" note above and the 2026-12-01 update that left the rest of the proposal Proposed are superseded by this acceptance; the middle path (Supabase as managed Postgres and Storage only) is still not decided.

## Context

The PRD leaves the Backend stack open (OQ-5): the framework, the database, object storage, hosting. The Backend engineer is one junior developer, and this is a graduation project with a fixed timeline. What the PRD requires the Backend to do:

- auth, roles and isolation between farms,
- idempotent image ingestion and calling the AI Service,
- storing readings from the ESP32 Node,
- simple analytics, and PDF generation,
- a proxy for the AI Agent.

Nothing in the PRD needs an independent scale for any part (playbook decision 5).

## Options

### A. Modular monolith: FastAPI + PostgreSQL + JWT, one container

One Backend in Python, the same language as the AI team, split into modules (auth, farms, detections, sensors, chat, reports). Postgres for data and an Object Store for images. The AI Service is a module in the same process.

- **Gives:** full control over idempotency, sync, PDF and roles. One language shared with the AI Service, so no second server. The business logic is unit-testable.
- **Costs:** the Backend engineer has to write and maintain auth, role checks and upload handling, which is the largest possible source of security bugs in a junior's hands.

### B. Supabase (auth, storage and Postgres in one place)

The App talks to Supabase directly for most things.

- **Saves:** signup, login and refresh out of the box, storage with access rules, managed Postgres, and automatic REST over the tables. That removes the part that wears a junior down most: auth and basic server administration.
- **Hides:**
  1. **Permissions turn into SQL policies** (row-level security). Farm isolation (FR-FRM-03) and the four roles have to be written as policies, which is harder to debug and test than ordinary Python code.
  2. **A server is still needed.** The AI Service (Python), PDF generation and the AI Agent proxy do not run inside Supabase. So we would still run a second Backend, and end up with two systems instead of one.
  3. Idempotency by `client_uuid` and the state machine still need server-side logic.
  4. The schema, the policies and the limits are controlled by an outside platform. The current free plan limits would have to be checked before relying on it, and they are not verified here.
  5. Platform lock-in: leaving later costs work.

### C. Firebase (Auth + Storage + Firestore)

The PRD mentions Firebase as TBD (OQ-7). It is a poor fit as the main Backend here: the data in the ERD is relational (farms to fields to detections) and the analytics (group by day, disease or field) are far easier in SQL. It may remain a candidate for push notifications only, which is a separate decision (OQ-7).

## Proposed decision (recommendation)

**Option A**: a modular monolith with FastAPI + PostgreSQL + JWT, one container on Render or Railway (D13), and an Object Store for images.

The reason: the Backend needs custom logic (idempotency, roles, AI orchestration, PDF) and all of it is written in Python anyway, alongside the AI Service. Option B removes auth only and replaces it with the RLS burden.

**The middle path if the Backend engineer falls behind:** use Supabase as **managed Postgres and Storage only**, and keep FastAPI and JWT as they are. That saves database and storage administration without giving up the logic. The team revisits this at the review point below.

## Consequences

**Positive**
- One Backend and one deployment (D13), and nothing splits before the load asks for it.
- The same API and OpenAPI work whatever the hosting.
- Idempotency (NFR-REL-02) and roles (§4 F19) are tested with ordinary unit tests.

**Negative, and accepted**
- The Backend owner has to write auth and get it right. The mitigation: use established libraries, have another member review the code, and never invent crypto.
- If load grows a lot we will have to split (playbook decision 5).
- The AI Service runs on CPU in the same container (ADR-003, D13).

## Review point

If by the end of the first milestone, as agreed in the team, auth, farms and detections are not working, we fall back to B or to the middle path.

## Related ADRs

ADR-003 (AI Service in the same container), ADR-002 (telemetry endpoint).
