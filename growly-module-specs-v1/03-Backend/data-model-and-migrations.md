# Data model and migrations

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Sources: `02-data/erd.md` and `02-data/data-dictionary.md`. These are the contract; this file is
> the implementation design behind them.

## What this file is for

The database is the one place where a wrong decision is expensive. The ERD and the data dictionary
already fix the tables, the keys and the shape decisions. This file turns them into something a
junior developer can build: the migration order, the constraints, the indexes, and the queries that
matter.

## Questions it must answer

1. In what order are the tables created, and what does the first migration contain?
2. Which constraints carry a rule from the PRD, and which are just structural?
3. Which indexes exist because of a real query, and which query each one serves?
4. How are the jsonb columns used, and what is validated before a write?
5. What does a transaction cover for the two operations that need one (farm creation, image upload)?
6. How does a schema change reach production, and who approves it?

## Required sections

1. `## Migration order`: the sequence, with the dependency that forces it.
2. `## Tables and constraints`: one row per table, with the constraints that matter.
3. `## Indexes`: each index with the query it serves.
4. `## jsonb columns`: what goes in, what is validated, and what is queried.
5. `## Transactions`: the operations that need one, and the boundary.
6. `## Changing the schema`: the rule, the review, and the effect on the OpenAPI file.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/02-data/erd.md`: the diagram (line 7), the shape decisions (98),
  the FR coverage table (111), the open TBDs (132). Read the shape decisions twice: they are the
  reasons behind the columns.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md`: `users` (17), `farms` (40),
  `farm_members` (54), `fields` (67), `missions` (83), `mission_tasks` (104), `detections` (120),
  `sensor_nodes` (150), `sensor_readings` (168), `chat_messages` (188), indexes (208).
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 868: the upload operation, whose
  uniqueness rule lives in the database (`client_uuid`).
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 63: the rules
  the schema must enforce, including the unique index.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md` line 131: the farm creation
  transaction.

## What you hand to the other tracks

- To Flutter: nothing directly, but a nullable column is a nullable field on screen, so the
  nullability decisions here reach the UI.
- To the AI track: the `detections` row the inference result fills, and which fields are copied
  from the top prediction.
- To Backend itself: the one place where a new column is allowed to be born.

## Done means

- [ ] Every table in the data dictionary appears in the migration order.
- [ ] Every constraint that carries a PRD rule names the requirement it enforces.
- [ ] Every index names the query it serves, and there is no index without one.
- [ ] The two transactions have a stated boundary and a stated failure behaviour.
- [ ] The `detections.client_uuid` unique index is present, with the reason.
- [ ] Nothing in the file adds a table or a column that the ERD does not have.

## Watch out

- `03-Module-Technical-Specifications/03-Backend/database-implementation.md` is a three-line stub.
  The ERD and the data dictionary are the only sources.
- Do not add a `disclaimer` column. It was removed on 2026-12-03; the notice is the Backend
  constant `DISCLAIMER_TEXT` (ERD line 98).
- Do not add a link column between a reading and a detection. Sensors are independent of images
  (OQ-3, ADR-006), and the ERD says so explicitly.
- No PostGIS and no geometry types: `lat` and `lon` are numbers, a boundary is GeoJSON in jsonb.

## Open items, do not invent an answer

- OQ-10: the route that reactivates a retained sensor node, which changes `sensor_nodes` handling.
- The indexes marked proposed at `data-dictionary.md` line 208, which are not yet agreed.
- The migration tool: none is named in the SDD, so choose one and record it as a decision.
