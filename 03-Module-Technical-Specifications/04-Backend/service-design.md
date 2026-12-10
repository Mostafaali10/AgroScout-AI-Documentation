# Microservices & Domain Design

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The service boundaries are decided in `growly-module-specs-v1/03-Backend/backend-architecture.md`, and the domain detail in `growly-module-specs-v1/03-Backend/farms-fields-and-members.md` and `growly-module-specs-v1/03-Backend/api-surface-and-conventions.md`.
- Mark the microservice split out: one container, one database, one worker (`ADR-001`, `deployment.md` line 44). There is no separate ingestion daemon and no separate AI dispatcher.
- Keep the responsibility list below as the module list the pack file needs, with the ingestion daemon replaced by the deferred `I3` endpoint.
- Carry the isolation rule into `growly-module-specs-v1/03-Backend/farms-fields-and-members.md`: every query is scoped to a farm the caller belongs to.

**Read first:**
- `growly-module-specs-v1/03-Backend/backend-architecture.md`, `growly-module-specs-v1/03-Backend/farms-fields-and-members.md` and `growly-module-specs-v1/03-Backend/api-surface-and-conventions.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-001-backend-shape.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md` line 115.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44.

**Done when:**
- No separate service is named as part of the design.
- Every responsibility here appears as a module in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Service separation between Core API, Ingestion Daemon, and AI Dispatcher.

## Service Responsibilities

- Core API: User management, farm polygons, report generation.
- IoT Ingestion: High-throughput MQTT packet consumer.
- AI Dispatcher: Asynchronous image triage and inference queue.
