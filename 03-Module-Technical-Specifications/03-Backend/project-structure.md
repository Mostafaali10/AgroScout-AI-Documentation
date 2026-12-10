# Backend Project Structure

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The module layout is decided in `growly-module-specs-v1/03-Backend/backend-architecture.md`, question 1: the modules and what each one owns.
- Keep the directory tree below as the starting point, and change it only if the module decision in the pack file requires it.
- Check the tree against the nine backend pack files: every module should map to one of them, and no module should exist without a pack file behind it.
- Add no separate queue or worker package: the worker runs in the same container (`deployment.md` line 58).

**Read first:**
- `growly-module-specs-v1/03-Backend/backend-architecture.md`.
- `growly-module-specs-v1/README.md`, "Files in this pack".
- `02-System-Design-Document-SDD/07-adr/ADR-001-backend-shape.md` and `ADR-005-fastapi-backend.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 58.

**Done when:**
- Every folder in the tree maps to a pack file or is marked shared.
- No package exists that no pack file covers.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Modular layout dividing domain routers, schemas, services, and tasks.

## Directory Layout

`app/api/` (routers), `app/core/` (config, security), `app/models/` (SQLAlchemy), `app/services/` (business logic), `app/workers/` (Celery).
