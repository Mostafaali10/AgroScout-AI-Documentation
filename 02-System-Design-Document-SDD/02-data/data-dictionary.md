# Data Dictionary
Status: Draft    Owner: Backend + Flutter    Version: 0.4
Updated: 2026-12-03 (removed `detection_reviews` from v1, and added `hardware_id` to `sensor_nodes` for QR pairing)
PRD refs: see the PRD column of each table

## Purpose

The columns and types of every table in D3. The types are logical and written with PostgreSQL names (ADR-001). Every `id` is a uuid. All times are UTC.

## General rules

- Names are `snake_case` and plural. The same names appear in `openapi.yaml` and in `02-data/erd.md`.
- `created_at` is set by the Backend.
- Enums are stored as text with a CHECK constraint; the values are in the Notes column.

## users

A user account. The Backend is FastAPI (ADR-005). If the team later chooses Supabase Auth or Firebase Auth as a fallback (ADR-007), this table is revisited.

PRD: FR-SETT-01/04, FR-FRM-01/04, FR-AUTH-01..08

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| email | text | no | UK |  |
| password_hash | text | no |  | A slow salted hash. The algorithm is the Backend owner's call |
| full_name | text | no |  |  |
| phone | text | yes |  |  |
| preferred_language | text | yes |  | ar or en (NFR-USE-01) |
| token_version | int | no |  | Incremented on logout so old tokens stop working (FR-SETT-04). Also incremented on a password reset |
| password_reset_token_hash | text | yes |  | Hash of the reset token. `null` means no open request. A new request overwrites the old one (2026-12-02) |
| password_reset_expires_at | timestamptz | yes |  | Token lifetime. When this is `null`, `password_reset_token_hash` must be `null` too. The duration is TBD (~30 minutes) |
| email_verification_token_hash | text | yes |  | Hash of the email verification token (FR-AUTH-05). `null` means no open notice. A new notice overwrites the old one |
| email_verification_expires_at | timestamptz | yes |  | Verification token lifetime. The duration is TBD; the proposal is 24 hours, longer than the reset because email is not urgent |
| email_verified_at | timestamptz | yes |  | When the email was verified (FR-AUTH-05). `null` means not yet verified. **Not a login condition**: login and every operation work without it, and the App shows a non-blocking banner |
| active_farm_id | uuid | yes | FK | farms.id. The active farm (FR-FRM-04). `null` means no active farm, or no membership at all. `ON DELETE SET NULL` so deleting a farm does not break the user |
| created_at | timestamptz | no |  |  |

## farms

A farm. The base unit of data isolation (FR-FRM-03).

PRD: FR-FRM-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| name | text | no |  |  |
| location_label | text | yes |  | A textual description of the place |
| created_by | uuid | no | FK | users.id |
| created_at | timestamptz | no |  |  |

## farm_members

A user's membership of a farm and their role in it. The primary key is composite (farm_id, user_id).

PRD: §4 F19 (Proposed), FR-FRM-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| farm_id | uuid | no | PK, FK | farms.id |
| user_id | uuid | no | PK, FK | users.id |
| role | text | no |  | owner / farm_manager / agronomist / worker |
| created_at | timestamptz | no |  |  |

## fields

A parcel of land inside a farm.

PRD: FR-FRM-02, FR-MAP-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| name | text | no |  |  |
| crop | text | yes |  | Free text. The taxonomy is still TBD (OQ-4) |
| area_ha | real | yes |  |  |
| boundary | jsonb | yes |  | GeoJSON Polygon for drawing the boundary (FR-MAP-01). No PostGIS in v1 |
| created_at | timestamptz | no |  |  |

## missions

An inspection mission. There is no field that controls drone flight (FR-MSN-04).

PRD: FR-MSN-01..04

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| field_id | uuid | yes | FK | fields.id. null means the whole farm or coordinates |
| title | text | no |  |  |
| description | text | yes |  |  |
| target_area | jsonb | yes |  | GeoJSON Point or Polygon for coordinates or a sub-area (FR-MSN-01) |
| status | text | no |  | pending / in_progress / completed (FR-MSN-03) |
| assigned_to | uuid | yes | FK | users.id |
| created_by | uuid | no | FK | users.id |
| due_at | timestamptz | yes |  |  |
| created_at | timestamptz | no |  |  |
| completed_at | timestamptz | yes |  |  |

## mission_tasks

The checklist items inside a mission.

PRD: FR-MSN-02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| mission_id | uuid | no | FK | missions.id |
| title | text | no |  |  |
| position | int | no |  | Display order |
| is_done | bool | no |  |  |
| done_by | uuid | yes | FK | users.id |
| done_at | timestamptz | yes |  |  |

## detections

One inspection record: one image and its result. The central table of the system.

PRD: FR-CAM-01..03, FR-SYNC-03/04, FR-HIST-01..03, CAP-AI-02..04, NFR-REL-02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| client_uuid | uuid | no | UK | Generated in the App. The unique index is what makes upload idempotent (NFR-REL-02) |
| field_id | uuid | no | FK | fields.id |
| mission_id | uuid | yes | FK | missions.id |
| submitted_by | uuid | no | FK | users.id |
| source | text | no |  | phone / drone_file. `phone` is the primary source (OQ-1). `drone_file` is reserved and the drone path is TBD |
| image_key | text | no |  | The image key in the Object Store, derived from client_uuid |
| captured_at | timestamptz | no |  | The capture time, not the upload time |
| lat | double | yes |  | Nullable (FR-CAM-02) |
| lon | double | yes |  | Nullable |
| status | text | no |  | processing / completed / failed. The two states pending_upload and uploading exist in the App only |
| disease_label | text | yes |  | The top prediction. Used for filtering and analytics |
| confidence | real | yes |  | Confidence of the top prediction |
| predictions | jsonb | no |  | [{label, confidence, bbox}]. Defaults to [] |
| model_version | text | yes |  |  |
| failure_code | text | yes |  | INFERENCE_FAILED or another code |
| ~~disclaimer~~ | derived | — | — | **Not a column since 2026-12-03.** The notice is the Backend constant `DISCLAIMER_TEXT` held in `ar` and `en`, attached to every response that carries a completed detection, in the language of the request (NFR-USE-01, NFR-SAFE-01, FR-AGT-05). Storing it per row froze one language and let the chat and the detail drift apart; the `CHECK` constraint went with the column |
| created_at | timestamptz | no |  | When the request reached the Backend |
| completed_at | timestamptz | yes |  |  |

**There is no review table in v1** (2026-12-03): detection review (F-04) is deferred, so `detection_reviews` was removed from the contract and from the data model. The nearby readings shown in the detection detail (FR-HIST-01) are neither a column nor a table: they are read at request time from `sensor_readings` filtered by field and time, and no stored link exists between a reading and a detection (ADR-006).

## sensor_nodes

An ESP32 Node registered to a field.

PRD: FR-MON-02, FR-MON-06/07, CAP-IOT-01/02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| field_id | uuid | no | FK | fields.id. Current field association; updated when a removed node is re-paired |
| name | text | no |  |  |
| hardware_id | text | no | UK | The code printed on the QR label on the node body (FR-MON-06). Unique system-wide: an active code cannot be paired twice and returns `409 NODE_ALREADY_PAIRED`; a code on an inactive retained row is re-paired by reactivating that row (FR-MON-07) |
| node_key_hash | text | no |  | Hash of the node key, which the node sends in the telemetry header. The key itself is never stored |
| is_active | bool | no |  | `false` means the node is disabled (its key is not accepted on `/telemetry`). `DELETE /sensor-nodes/{node_id}` sets it to `false` and deletes neither the row nor the readings. Re-pairing the same `hardware_id` reactivates this row with a new key and the selected current field |
| last_seen_at | timestamptz | yes |  | The last send. The node is offline when no reading has arrived for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`, FR-MON-02) |
| last_battery_v | real | yes |  |  |
| created_at | timestamptz | no |  |  |

## sensor_readings

One reading from one node. The three core values are nullable because a sensor can fail on a single reading.

PRD: CAP-IOT-01/02/04, FR-MON-01, FR-REP-03

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | bigint | no | PK |  |
| node_id | uuid | no | FK | sensor_nodes.id |
| field_id | uuid | no | FK | fields.id. Copied from the node's current field association when the Backend ingests this reading; immutable after insertion, including when the node is re-paired to another field |
| recorded_at | timestamptz | no |  | The unique constraint is **composite**: `UNIQUE (node_id, recorded_at)`, not on `recorded_at` alone. If the node sent no time, the Backend uses received_at |
| received_at | timestamptz | no |  |  |
| temperature_c | real | yes |  | DHT22 |
| humidity_pct | real | yes |  | DHT22 |
| soil_moisture_pct | real | yes |  | Capacitive probe. Calibration belongs to the Embedded track |
| battery_v | real | yes |  | Optional |
| leaf_wetness | real | yes |  | Optional |
| soil_temp_c | real | yes |  | DS18B20, optional |

## chat_messages

The messages of the chat with the AI Agent. `conversation_id` groups the messages; there is no separate table for conversations.

PRD: FR-AGT-01..05, NFR-SAFE-01/02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| user_id | uuid | no | FK | users.id |
| conversation_id | uuid | no |  |  |
| role | text | no |  | user / assistant |
| content | text | no |  |  |
| ~~disclaimer~~ | derived | — | — | **Not a column since 2026-12-03.** Same reason as `detections`: the notice is served from `DISCLAIMER_TEXT` in the language of the request, so a conversation read in English shows the English notice. The reply text itself is stored as written |
| confidence | real | yes |  |  |
| sources | jsonb | yes |  | [{title, reference}] |
| detection_id | uuid | yes | FK | detections.id |
| created_at | timestamptz | no |  |  |

## Proposed indexes

| Table | Index | Why |
| :-- | :-- | :-- |
| detections | UNIQUE (client_uuid) | NFR-REL-02 |
| detections | (field_id, captured_at DESC) | History, map and reports (FR-HIST-02) |
| detections | (status) | Finding the `processing` and `failed` items |
| detections | (field_id, disease_label) | Analytics (FR-ANL-02) |
| sensor_readings | UNIQUE (node_id, recorded_at) | Preventing a duplicate reading |
| sensor_readings | (node_id, recorded_at DESC) | The latest reading and time ranges |
| sensor_readings | (field_id, recorded_at) | Field-scoped reports and nearby readings use the field association stored on each reading; re-pairing a node does not move its historical readings |
| sensor_nodes | UNIQUE (hardware_id) | QR pairing: one code, one node (FR-MON-06) |
| farm_members | PK (farm_id, user_id) plus INDEX (user_id) | The permission check and the user's farm list |
| chat_messages | (conversation_id, created_at) | The chat history |
| chat_messages | (farm_id, user_id, conversation_id) | The user's conversation list in a farm (`GET /farms/{id}/chat/conversations`) |

## Open TBDs

- The disease and crop taxonomy (OQ-4). The retention period for sensor readings (not in the PRD). Account deletion and data removal (not in the PRD). The sensor-derived risk ratio (TBD-RISK-01): there is no column for it and none will be added before the design is settled.

## Related ADRs

ADR-001, ADR-003.
