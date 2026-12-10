# Database Implementation & Migrations

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The schema and the migrations are designed in `growly-module-specs-v1/03-Backend/data-model-and-migrations.md`.
- Mark PostGIS out: a field boundary is GeoJSON in a jsonb column, and there is no spatial extension (`erd.md` line 98). GeoAlchemy2 goes with it.
- Note that no migration tool is named in the SDD. The pack file has to choose one and record it as a decision.
- Carry the two transactions the pack file asks for into it: farm creation (`auth-and-roles.md` line 131) and image upload (`I1` line 63, the `client_uuid` unique rule).

**Read first:**
- `growly-module-specs-v1/03-Backend/data-model-and-migrations.md`.
- `02-System-Design-Document-SDD/02-data/erd.md` lines 7, 98, 111, 132.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` lines 17 to 208.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 63.

**Done when:**
- No spatial type is named as part of the design.
- The migration order is written down in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Alembic migration workflow, PostGIS geometry types, and connection pooling.

## Database Details

Asyncpg connection pool with SQLAlchemy 2.0; Alembic migrations with GeoAlchemy2 spatial type support.
