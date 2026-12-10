# Backend Architecture Overview

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The backend shape is designed in `growly-module-specs-v1/03-Backend/backend-architecture.md`.
- Mark the stack lines that are out: PostGIS and TimescaleDB (a boundary is GeoJSON in a jsonb column, `erd.md` line 98), Redis and Celery (no broker, `ADR-001` and `ADR-006`), and EMQX (no MQTT).
- Keep the parts that survive: Python, FastAPI, SQLAlchemy async, Postgres (`ADR-005`, `ADR-001`).
- Answer the pack file's module question here as a list: which modules exist, and what each one owns.

**Read first:**
- `growly-module-specs-v1/03-Backend/backend-architecture.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-001-backend-shape.md` and `ADR-005-fastapi-backend.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` lines 44, 52, 58, 62, 66.
- `02-System-Design-Document-SDD/02-data/erd.md` line 98.

**Done when:**
- No broker, second database engine or spatial extension is named as part of the stack.
- The module list matches the pack file's module list.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

FastAPI high-performance asynchronous microservice backend.

## Core Technologies

Python 3.11, FastAPI, SQLAlchemy 2.0 (async), PostGIS, TimescaleDB, Redis, Celery, EMQX MQTT broker.
