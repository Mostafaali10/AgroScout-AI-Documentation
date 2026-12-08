# ADR-005: FastAPI Backend
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: Backend     Version: 0.2
PRD refs: OQ-5, CAP-AI-01, NFR-REL-02, FR-FRM-03

> This decision came from Mostafa on 2026-12-01 (OQ-5). The ADR itself stays Proposed until the team agrees to it.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "stays Proposed until the team agrees" note above is superseded, and so is the note below that lists the ADR-001 items as Proposed: ADR-001 was accepted the same day.

## Context

The PRD leaves the Backend stack open (OQ-5). ADR-001 had proposed a modular monolith with FastAPI and mentioned Supabase as an alternative. The framework is now settled.

## The decision

**The Backend is FastAPI.**

1. `03-api/openapi.yaml` (39 paths, 52 operations: 18 POST, 23 GET, 7 PATCH, 3 DELETE, 1 PUT; OpenAPI 3.0.3) is the **contract** FastAPI is meant to implement.
2. From here on FastAPI generates the OpenAPI from the code. Any difference between the generated file and the SDD copy is treated as a contract change and goes through the consumers before it is merged (rule 4 in `integration-table.md`).
3. Supabase as the Backend, option B in ADR-001, is not the choice.

## What is still open (not part of this decision)

- Postgres, JWT, the modular monolith, Render/Railway and the Object Store: all still as ADR-001 has them (Proposed).
- The middle path in ADR-001 (Supabase as managed Postgres and Storage only, with FastAPI) is neither decided nor rejected.
- Auth on FastAPI is primary. The Firebase fallback is optional only (ADR-007).

## Consequences

**Positive**
- One language (Python) shared with the AI Service.
- The OpenAPI is generated and verified automatically.

**Negative, and accepted**
- The Backend owner has to write and maintain auth and role checks personally, the same risk ADR-001 names.
- Someone has to watch that the generated OpenAPI does not drift from the contract unnoticed.

## Related ADRs

ADR-001 (the Backend shape), ADR-006 (telemetry), ADR-007 (Firebase fallback).
