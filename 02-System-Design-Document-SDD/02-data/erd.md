# D3: ERD
Status: Draft    Owner: Backend + Flutter    Version: 0.6
Updated: 2026-12-03 (removed `detection_reviews` from v1, added `hardware_id` to `sensor_nodes` for QR pairing, and coloured the diagram)
PRD refs: FR-FRM-01..04, FR-CAM-02, FR-SYNC-03/04, FR-MSN-01..03, FR-MON-01/02, CAP-IOT-01/02, FR-AGT-04/05, NFR-REL-02, NFR-SAFE-01

## The question this diagram answers

The shape of the shared data, and how the tables are linked. Every FR has a table, a field or an endpoint that covers it; the full matrix is in `08-traceability/matrix.md` and the table below is a quick summary.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#DDF3E1','primaryBorderColor':'#2E8B3E','primaryTextColor':'#123D1A','lineColor':'#2E8B3E','tertiaryColor':'#F4FBF5','background':'#FFFFFF','textColor':'#111111'}}}%%
erDiagram
  users ||--o{ farm_members : has
  farms ||--o{ farm_members : has
  farms ||--o{ fields : contains
  farms ||--o{ missions : plans
  missions ||--o{ mission_tasks : has
  missions |o--o{ detections : collects
  fields ||--o{ detections : has
  fields ||--o{ sensor_nodes : has
  sensor_nodes ||--o{ sensor_readings : sends
  fields ||--o{ sensor_readings : records
  users ||--o{ chat_messages : writes
  farms ||--o{ chat_messages : scopes
  users {
    uuid id PK
    text email UK
    text full_name
    timestamptz email_verified_at
    uuid active_farm_id FK
  }
  farms {
    uuid id PK
    text name
  }
  farm_members {
    uuid farm_id PK, FK
    uuid user_id PK, FK
    text role
  }
  fields {
    uuid id PK
    uuid farm_id FK
    text name
  }
  missions {
    uuid id PK
    uuid farm_id FK
    text title
    text status
  }
  mission_tasks {
    uuid id PK
    uuid mission_id FK
    text title
    bool is_done
  }
  detections {
    uuid id PK
    uuid client_uuid UK
    uuid field_id FK
    uuid mission_id FK
    timestamptz captured_at
    double lat
    double lon
    text status
    text disease_label
    real confidence
  }
  sensor_nodes {
    uuid id PK
    uuid field_id FK
    text name
    text hardware_id UK
  }
  sensor_readings {
    bigint id PK
    uuid node_id FK
    uuid field_id FK
    timestamptz recorded_at
    real temperature_c
    real humidity_pct
    real soil_moisture_pct
  }
  chat_messages {
    uuid id PK
    uuid farm_id FK
    uuid user_id FK
    uuid conversation_id
  }
```

**Legend**: PK = primary key, FK = foreign key, UK = unique. Colour: green means data, the same green the Backend carries in the other diagrams. The diagram shows the important columns only; the rest are in `data-dictionary.md`. Optional foreign keys that are not drawn as a line: `missions.field_id`, `missions.assigned_to`, `chat_messages.detection_id`, `users.active_farm_id`, and `*.created_by/submitted_by/done_by`, which all point at `users`, `farms` or the table named. Table count: 10, against a maximum of 12.

PRD refs: above. Owner: Backend.

## Shape decisions

- **`detections.client_uuid` is unique**: that is what delivers NFR-REL-02. The same payload five times gives one row.
- **`detections.status`** stores only three states (`processing`, `completed`, `failed`). `pending_upload` and `uploading` exist in the App only, because the Backend has no record before the image arrives (D8).
- **`predictions` as jsonb** because the model may return more than one bbox. `disease_label` and `confidence` are copied from the top prediction for filtering and analytics.
- **No `disclaimer` column** (2026-12-03, replacing the 2026-12-02 decision): the notice is the Backend constant `DISCLAIMER_TEXT` in `ar` and `en`, attached to every response that carries a completed detection or an Agent reply, in the language of the request (NFR-USE-01, NFR-SAFE-01). A stored copy froze one language and could disagree with the chat; a constant cannot. The column and its `CHECK` constraint were removed, and the API field is still non-empty on a completed detection because the Backend attaches it at response time. Details in `02-data/data-dictionary.md` and `04-flows/D4-image-to-result.md`.
- **No analytics table.** FR-ANL-01..04 are computed from `detections` at request time (GROUP BY on day, week, disease or field).
- **No PostGIS and no geometry types.** `lat` and `lon` are plain numbers and `boundary` is GeoJSON in jsonb. That is simple and enough for the MVP. The playbook suggested PostGIS in OQ-5, but ADR-001 does not need it in v1.
- **Farm isolation (FR-FRM-03)**: `detections` and `sensor_nodes` hang off `field_id`, and a field hangs off `farm_id`. Every query must pass through the user's `farm_members` row.
- **Sensors are independent of images (OQ-3)**: settled (2026-12-01, ADR-006). There is no column and no relationship linking `sensor_readings` to any detection or AI result. A reading is stored as its own record and read as its own stream by `node_id`, its recorded `field_id`, and time. The Backend records the node's current field association with each reading; re-pairing changes the node's current `field_id` but never changes existing readings' `field_id`. **Do not add a link column to detections.** Nearby readings use the recorded field and time, not the node's current field association.
- **No `detection_reviews` in v1** (2026-12-03): detection review (F-04) is deferred, so the table was removed from the ERD and from the data dictionary. Bringing it back in a later release needs an endpoint and an acceptance criterion too, not just a table.
- **`sensor_readings` has a composite unique constraint**: `UNIQUE (node_id, recorded_at)`, not `UNIQUE (recorded_at)`. `recorded_at` alone is not unique, so that another node can send the same timestamp.

## FR coverage

| FR / NFR | Table / field |
| :-- | :-- |
| FR-FRM-01..03 | `farms`, `farm_members`, `fields` |
| FR-FRM-04 | `users.active_farm_id` plus `GET/PUT /farms/active` (settled 2026-12-02: the Backend is the source of truth; it used to live in the App only) |
| FR-FRM-05 | `farm_members` (the Owner adds directly; no invitation, no acceptance, no code) |
| FR-FRM-06 | No column. An App rule: no automatic retry on `POST /farms` (there is no idempotency key) |
| FR-AUTH-01..08 | `users.email_verified_at`, `users.token_version`, `users.password_reset_*`, `users.active_farm_id` |
| FR-CAM-01/02 | `detections.image_key`, `captured_at`, `lat`, `lon` |
| FR-SYNC-03, NFR-REL-03 | `detections.status` plus D8 |
| FR-SYNC-04, NFR-REL-02 | `detections.client_uuid` UK |
| FR-MSN-01..03 | `missions`, `mission_tasks` |
| FR-MON-01/02, FR-MON-06, CAP-IOT-01/02 | `sensor_nodes` (`hardware_id` is the QR pairing), `sensor_readings` |
| FR-HIST-01..03, CAP-AI-04 | `detections` plus indexes, and nearby readings as a request-time query on `sensor_readings` (no column) |
| FR-ANL-01..04 | Queries on `detections` |
| FR-AGT-04/05, NFR-SAFE-01, NFR-USE-01 | No column: the notice is the constant `DISCLAIMER_TEXT`, attached by the Backend to the chat reply and to the completed detection (2026-12-03) |
| FR-REP-01..05 | Generated from `detections` and `sensor_readings`. No table |
| §4 F19 (Proposed) | `farm_members.role` |
| FR-SETT-01/04 | `users` |

## Open TBDs

- OQ-3 is closed (independence: no link to images). The sensor-derived risk ratio is still TBD-RISK-01, and there is no column for it. OQ-4 is open (taxonomy: `disease_label` and `crop` stay free text until it is decided). OQ-5 is closed (FastAPI).

## Related ADRs

ADR-001 (Postgres), ADR-003 (the shape of `predictions`).
