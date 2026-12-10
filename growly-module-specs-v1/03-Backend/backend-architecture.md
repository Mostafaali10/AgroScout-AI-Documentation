# Backend architecture

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Decisions: ADR-001 (backend shape, accepted) and ADR-005 (FastAPI). Deployment:
> `06-cross-cutting/deployment.md`.

## What this file is for

One junior developer, one container, one database. This file decides how the Backend is organised
so that nine later files can be written without contradicting each other: the modules, the
boundaries between them, where the worker lives, and what runs at startup.

## Questions it must answer

1. What are the modules inside the app, and what does each own?
2. Where does the background worker live, how is it started, and how does it survive a restart?
3. How does the app talk to the database, and what is the transaction boundary for a request?
4. What is the request lifecycle: authentication, membership check, handler, response envelope?
5. What runs at startup, in what order, and what happens if one step fails?
6. What is deliberately absent: no broker, no separate queue, no microservice, no cache.

## Required sections

1. `## Modules`: one row per module, with its endpoints, tables and owner file.
2. `## Request lifecycle`: the middleware order and where each check happens.
3. `## The worker`: how a job is picked up, and the restart behaviour from `deployment.md`.
4. `## Database access`: the library, the session scope, and the migration rule.
5. `## Startup`: configuration validation, model loading, the processing-record sweep.
6. `## Not in v1`: the list of things a reader might expect and will not find.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/07-adr/ADR-001-backend-shape.md`: the accepted shape, the option
  that was rejected, and the one open point (Supabase as managed Postgres and Storage only).
- `02-System-Design-Document-SDD/07-adr/ADR-005-fastapi-backend.md`: FastAPI, and the rule that
  the OpenAPI file is generated from the code.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md`: the shape (44), configuration
  (52), the worker and restarts (58), the health check (62), the risks (66).
- `02-System-Design-Document-SDD/00-overview/overview.md` line 57: the containers, which are the
  Backend, the Database, the Object Store and the AI module.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 1: the version and the decisions
  recorded in the description, including that this file should be generated from code.

## What you hand to the other tracks

- To Flutter: the generated OpenAPI file, which is the contract, plus the error envelope shape.
- To the AI track: where the AI module is mounted and how the worker calls it.
- To whoever deploys: the environment variables, their names and their failure behaviour.

## Done means

- [ ] Every module has a stated owner file, so no two files describe the same code twice.
- [ ] The middleware order is written, and the membership check appears in it at the right place.
- [ ] The worker's restart behaviour matches `deployment.md` line 58 exactly.
- [ ] The startup sequence names what happens when the model is missing or the database is down.
- [ ] The "not in v1" list exists, so nobody plans around a queue that does not exist.
- [ ] Nothing in the file adds a technology that ADR-001 or ADR-005 did not accept.

## Watch out

- `03-Module-Technical-Specifications/03-Backend/backend-overview.md` is a three-line stub, and
  `service-design.md` splits the system into a core API, an MQTT ingestion daemon and an AI
  dispatcher. None of those exist: ADR-001 is a modular monolith in one container.
- `03-Module-Technical-Specifications/03-Backend/iot-ingestion.md` describes an MQTT consumer.
  ADR-006 settled periodic HTTP REST POST with no broker.
- Supabase as managed Postgres and Storage is still undecided (ADR-001). Do not build on it, and
  do not rule it out in this file.

## Open items, do not invent an answer

- Render or Railway (ADR-001, `deployment.md` line 44).
- The Object Store provider, which ADR-001 leaves open.
- Whether Supabase is used as managed Postgres and Storage only (ADR-001).
