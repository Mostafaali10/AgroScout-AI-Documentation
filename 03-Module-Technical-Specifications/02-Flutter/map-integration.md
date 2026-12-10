# Geospatial Map Integration (Mapbox / Flutter Map)

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The map is designed in `growly-module-specs-v1/02-Flutter/farms-fields-and-map.md`.
- Mark Mapbox out: the decision is `flutter_map` with OpenStreetMap tiles (`ADR-007`). The title of this file still names Mapbox, so say in your block that the title is the old proposal.
- Carry the drawing interaction into the pack file: tap to add a point, close the polygon, edit, redraw (`FR-MAP-01`).
- Note how a boundary is stored: GeoJSON in a jsonb column, with no PostGIS (`erd.md` line 98).
- Keep offline tiles as an open question. No document fixes them, and the offline work in `D5` is about the capture queue.

**Read first:**
- `growly-module-specs-v1/02-Flutter/farms-fields-and-map.md`.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-02-farm-map.md` and `FR-10-multiple-farms-and-fields.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`.
- `02-System-Design-Document-SDD/02-data/erd.md` line 98.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` lines 597, 648 and 1080.

**Done when:**
- The map engine named in the pack file is `flutter_map` with OpenStreetMap tiles.
- Offline tiles is written as an open item, not as a feature.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Polygon rendering, tile caching, and offline GPS tracking.

## Mapping Engine

`flutter_map` with Vector Tile Provider and MBTiles offline storage for zero-connectivity field mapping.
