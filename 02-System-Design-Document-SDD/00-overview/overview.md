# D2: Overview (Containers)
Status: Draft    Owner: Backend lead + one representative per track    Version: 0.4
PRD refs: `01-Product-Overview/system-flow.md`, `02-Scope/constraints-and-assumptions.md`, CAP-AI-01, NFR-REL-01, OQ-1..OQ-7. Updated 2026-12-01, and 2026-12-03 (the camera and the Local DB moved inside the App box)

## The question this diagram answers

What are the large parts of the system, and who talks to whom?

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#FFFFFF','lineColor':'#333333','textColor':'#111111','primaryTextColor':'#111111','primaryBorderColor':'#333333','edgeLabelBackground':'#FFFFFF','clusterBkg':'#F7F7F7','clusterBorder':'#9A9A9A','titleColor':'#111111'}}}%%
flowchart LR
  user(["Field User<br/>Owner / Manager / Agronomist / Worker"]):::other

  subgraph APPBOX["App (Flutter)"]
    direction TB
    app["App<br/>Flutter"]:::flutter
    localdb[("Local DB<br/>SQLite")]:::flutter
    cam["Field Camera<br/>phone camera, primary"]:::flutter
    cam -->|"I6"| app
    app --> localdb
  end

  backend["Backend<br/>FastAPI + background worker"]:::backend
  db[("Database<br/>PostgreSQL, ADR-001")]:::backend
  store[("Object Store<br/>images")]:::backend
  ai["AI Service<br/>image to class + bbox"]:::ai
  agent["AI Agent<br/>chat advisor"]:::ai
  esp["ESP32 Node"]:::embedded
  drone["Drone image files"]:::other
  maps["Map Provider"]:::other

  user --> app
  app -->|I1| backend
  backend -->|I2| app
  app -->|I9| backend
  backend -->|I10| app
  backend -->|I4| ai
  backend <-->|I5| agent
  backend --> db
  backend --> store
  esp -->|I3| backend
  drone -.->|I7| app
  app -->|I8| maps

  classDef flutter fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef backend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef ai fill:#FFE8CC,stroke:#E07B00,color:#5A2E00
  classDef embedded fill:#EBDDF7,stroke:#7B3FB5,color:#34144F
  classDef other fill:#EEEEEE,stroke:#777777,color:#222222
```

**Legend**: solid line = Confirmed in the PRD or Resolved by the 2026-12-01 decision. Dashed line = TBD (I7 only). Flutter = blue, which covers the camera and the Local DB because both sit inside the App box. Backend = green, AI = orange, Embedded = purple, grey = people and external systems. The number on an arrow is its integration ID; the detail lives in the table below, not on the arrow. Arrows without a number are internal to one track.

PRD refs: `system-flow.md`, `constraints-and-assumptions.md`. Owner: Backend lead. Element count: 12, of which the camera and the Local DB are inside the App box. The maximum for any diagram is 12 elements, set in `06-cross-cutting/deployment.md`.

## Containers

| Name | Track | Responsibility | Note |
| :-- | :-- | :-- | :-- |
| App | Flutter | UI, image capture, sync queue, showing results and the map | Clean Architecture and BLoC (NFR-ARCH-01/02) |
| Local DB | Flutter | Stores images, metadata and the state of every item before anything is sent (NFR-REL-01) | SQLite via `sqflite`, not Hive (ADR-007, accepted 2026-12-08) |
| Backend | Backend | The API, auth, ingestion, calls the AI Service and the AI Agent, receives telemetry and stores it as a stream independent of the images, aggregates analytics, generates PDFs | FastAPI (ADR-005). The modular monolith shape is ADR-001, accepted 2026-12-08. The background worker runs inside it |
| Database | Backend | Source of truth for farms, detections and readings | PostgreSQL (ADR-001, accepted 2026-12-08) |
| Object Store | Backend | Image files | Provider TBD |
| AI Service | AI | image to label + confidence + bbox | server-side only (ADR-003). Model TBD |
| AI Agent | AI | chat advisor; the Backend attaches the mandatory advisory notice | The LLM / RAG options are in ADR-009 (Accepted 2026-12-08, free options); the provider and the model are still TBD in the AI track |
| ESP32 Node | Embedded | Reads sensors and sends readings | C++/Arduino (NFR-ARCH-03) |
| Field Camera | Flutter + Backend | The phone camera is the primary source (part of the App, drawn inside the App box). The model is source-agnostic | Resolved (OQ-1, ADR-008). Drone path TBD |
| Drone image files | External | Drone images | TBD (OQ-2). Needs its own GPS source (EXIF or a telemetry log) |
| Map Provider | External | Tiles | OpenStreetMap through `flutter_map` (OQ-7, ADR-007) |

## Integration table

| ID | From | To | Protocol | Payload | Owner | Status |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| I1 | App (sync queue) | Backend (Image Ingestion API) | REST/HTTPS | image + GPS + timestamp + client UUID | Flutter | Confirmed (phone). Drone: TBD (I7) |
| I2 | Backend | App | REST polling | status + result + map markers | Backend | Confirmed (content) / Resolved (polling) |
| I3 | ESP32 Node | Backend (Telemetry API) | HTTP REST POST every 5 to 15 minutes | temperature, humidity, soil moisture (plus optional) | Embedded | Resolved (OQ-6) |
| I4 | Backend (worker) | AI Service | internal (TBD) | image to label + confidence + bbox | AI | Confirmed (model TBD) |
| I5 | Backend | AI Agent | internal (TBD) | question + farm context to Agent; reply + confidence + sources to Backend; Backend attaches disclaimer to App response | AI | Confirmed |
| I6 | Field Camera (phone camera) | Backend (via the App, same as I1) | REST/HTTPS | images + location at the moment of capture | Flutter + Backend | Resolved (OQ-1) |
| I7 | Drone image files | App or Backend | TBD | images (plus the drone's own GPS from EXIF or a log) | Backend / Flutter | TBD |
| I8 | App | Map Provider | `flutter_map` + OSM tiles | map tiles | Flutter | Resolved (OQ-7) |
| I9 | App | Backend | REST/HTTPS | auth, farms/fields, missions, history, analytics, chat | Backend | Confirmed |
| I10 | Backend | App (Reports) | REST (file) | PDF | Backend | Confirmed |

I6 in the drawing: the camera sits inside the App box, the arrow runs from it to the App, and the App uploads over I1. So I6 terminates at the App and the rest of the path is I1, the same route as `contracts/I6-field-camera.md` (App to Backend to App).

The full table (PRD refs, related ADR, contract file) is in `01-integration/integration-table.md`.

## Open TBDs

Still TBD in the Status column above: I7 (the drone). OQ-4 and OQ-8 are open. Everything marked Resolved comes from the 2026-12-01 decisions, and the matching ADRs are Accepted (2026-12-08).

## Related ADRs

ADR-001 (Backend), ADR-002 (drone), ADR-003 (AI inference), ADR-004 (map + local DB, superseded by ADR-007), ADR-005 (FastAPI), ADR-006 (telemetry and polling), ADR-007 (Flutter stack), ADR-008 (camera), ADR-009 (AI Agent).
