# ADR-004: Flutter Map and Local DB
Status: **Superseded (partly)**: see ADR-007     Date: 2026-12-01 (updated 2026-12-08)     Owner: Flutter     Version: 0.3
PRD refs: OQ-7, FR-MAP-01..04, FR-SYNC-01..04, NFR-REL-01, NFR-ARCH-01/02

> **Superseded banner (2026-12-02):** the map choice (OQ-7) and the choice of SQLite over Hive were settled in **ADR-007**. What is still open here is `drift` versus `sqflite`, which is a Flutter track decision. **The rest is proposal history, kept for context only.**

> **Update 2026-12-08:** the `drift` versus `sqflite` choice is closed. ADR-007 was accepted on 2026-12-08 with **`sqflite`** as the local storage, so nothing in this file is open any more. The status stays Superseded (partly).

> This is a proposal, not a decision. The team is what approves it. The decision has two parts: the map (OQ-7) and the local DB (OQ-7).

> **Update 2026-12-01:** OQ-7 was settled in **ADR-007**: `flutter_map` with OpenStreetMap, SQLite (`drift` or `sqflite`, not Hive), and Firebase as an optional fallback for auth and push only. I8 is closed. The choice between `drift` and `sqflite` belongs to the Flutter track. The rest of this file is the history of the original proposal.

## Context

The PRD leaves the map library (Google Maps versus Mapbox, `google_maps_flutter` versus `flutter_map`), the local DB (SQLite versus Hive) and the Firebase boundaries TBD. The Local DB is what delivers NFR-REL-01 (save before sending) and it runs the sync queue (D5, D8) and the History filters (FR-HIST-02).

## Options

### Part 1: The map

**A. `flutter_map` with OpenStreetMap tiles**: no API key, no billing account, open, and it handles markers and boundary polygons (FR-MAP-01/02). Map quality is plainer. OSM has a tile usage policy for its public servers, so that has to be reviewed before any real use, and if usage grows we move to another tile provider, possibly still through `flutter_map`.

**B. `flutter_map` with Mapbox tiles**: better quality, but an account, a key and usage limits.

**C. `google_maps_flutter`**: good quality and a familiar experience, but a key, billing and per-platform setup.

### Part 2: The Local DB

**A. SQLite through `drift`**: relational queries that suit the sync queue (by state and time) and the History filters, plus migrations and type safety.

**B. Raw SQLite (`sqflite`)**: the same engine without the abstraction, and more hand-written SQL.

**C. Hive**: fast and easy key-value, but queries with filters, ordering and joins are harder.

## Proposed decision (recommendation)

1. **Map**: `flutter_map` with OpenStreetMap tiles (I8). It is the simplest option with no keys. I8 was closed in ADR-007.
2. **Local DB**: SQLite through **drift** for the offline queue and the cache (NFR-REL-01, FR-SYNC-01). The local schema is detailed in the Flutter track file (D9).
3. **Firebase**: not required. Settled later in ADR-007: an optional fallback for auth and push only, with Storage not used.

## Consequences

**Positive**
- No map account or billing in v1.
- The sync queue and the History filters are written as direct queries.
- The same Local DB serves all of the offline behaviour.

**Negative, and accepted**
- `drift` adds code generation and a library the team has to learn.
- The map is less detailed than Google, and we depend on a public open tile server with a usage policy to review.
- Offline map tiles, meaning pre-downloading the map, are not in the PRD and not in this proposal.

## Related ADRs

ADR-001 (the Backend the queue uploads to), ADR-002 (drone image import from the App).
