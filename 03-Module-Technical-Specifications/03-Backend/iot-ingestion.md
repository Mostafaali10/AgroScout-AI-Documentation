# IoT Ingestion Engine & MQTT Consumer

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- Do not design this in this round. The pack README defers telemetry ingestion with the embedded track, and the endpoints stay in the contract untouched (`openapi.yaml` lines 1136 to 1377).
- Mark MQTT and the EMQX broker out: the decision is an HTTP REST POST from the node every 5 to 15 minutes, with deep sleep between sends (`ADR-006`, `I3`).
- Keep the parts that bind: the `X-Node-Key` header, the payload shape in `I3`, and the duplicate rule on node and `recorded_at`.
- Note that the backend side of the ingest still has to exist eventually. When it does, it is a design in the next pack round, not here.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`: the whole file.
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` lines 150 and 168.

**Done when:**
- No broker or MQTT consumer is named as part of the design.
- The file points at `I3` for the payload shape.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

EMQX broker integration, message deduplication, and bulk batch inserts.

## Ingestion Flow

Async MQTT consumer buffering sensor readings into Redis batches before bulk executing SQL `INSERT INTO iot_telemetry`.
