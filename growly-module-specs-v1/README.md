# Growly AI: module design specifications, v1

Written 2026-12-10 against commit `7c04ae1` of `Mostafaali10/AgroScout-AI-Documentation`
(the last push, `origin/main`). Nothing in this folder exists in the repository yet: it is a
brief pack for the team, not a document set.

## What this folder is

Four tracks (Computer Vision, RAG System, Flutter, Backend) each get a folder of files. The two AI
tracks are two separate folders with no file shared between them: Computer Vision turns a photo
into a detection, the RAG System turns a question into an answer with sources, and the Backend is
the only thing that connects them. Every file is a brief, not a specification: it says what that
file must answer, what to read before writing it, what it hands to the other tracks, and when it
counts as done. The team writes the design inside these files.

The embedded track and everything drone-related are out of this round, by the product owner's
decision on 2026-12-10. Their material is listed under "Deferred" below.

## The rule

1. The PRD (`01-Product-Requirements-Document-PRD/`) and the SDD
   (`02-System-Design-Document-SDD/`) are the only sources for what the system does. A design
   here that disagrees with either of them is wrong, not an alternative.
2. Design starts from the contracts, not from the old stub folder
   `03-Module-Technical-Specifications/`. Those 44 files are pre-SDD notes marked "Reference
   only", about 400 bytes each. Several contradict settled decisions; the list is at the end.
3. Anything the PRD or SDD leaves open stays open here, written as an `OQ-xx` or `TBD-xx`
   question with the id it already has. Do not close an open question by writing a design.
4. No new endpoint, table, column or technology enters the SDD through this folder. If a design
   needs one, it is a change request to the SDD, with the ADR that justifies it.

## The order to work in

1. **Read the contracts first, all four tracks, in this order:** `01-integration/integration-table.md`
   (I1 to I11), then the contracts that belong to your track, then `02-data/erd.md` and
   `02-data/data-dictionary.md`, then `03-api/openapi.yaml` for the operations you touch.
   Computer Vision owns I4. The RAG System owns I5. The Backend owns I1, I2, I9 and I10 and serves
   both AI sides. The two AI sides work in parallel: neither waits on the other.
2. **Write the interface line before the design.** For each file, fill in "what you hand to the
   other tracks" first. If two tracks disagree there, stop and settle it before writing anything else.
3. **Then write the design**, one file at a time, in the order the file lists give.
4. **One cross-track review in the middle**, with all four tracks in the room. Every open item
   on the four lists gets an owner and a date, or it is dropped from this round.

## Who delivers what to whom

| From | To | What | Contract |
| :-- | :-- | :-- | :-- |
| Flutter | Backend | The upload payload: `client_uuid`, `captured_at`, `lat`/`lon`, `source`, image bytes and format | I1 |
| Backend | Flutter | The API surface and the error codes the app maps to messages | I9, `03-api/conventions.md`, `06-cross-cutting/errors.md` |
| Backend | Flutter | Detection status, result, `nearby_readings`, map markers, dashboard, latest readings | I2 |
| Backend | Flutter | The PDF report response, its filename and its failure codes | I10 |
| Computer Vision | Backend | The inference shape: image in, `label`, `confidence`, `bbox`, `model_version`, and the three error codes | I4 |
| Backend | Computer Vision | The stored image bytes with `request_id`; the detection row it must fill | I4, D4 |
| RAG System | Backend | The reply shape: `reply`, `confidence`, `sources`, with the attachment block | I5 |
| Backend | RAG System | The question, the farm context, the attached detection and image, the language | I5 |
| Computer Vision | RAG System | Nothing direct. A detection reaches the agent only through the Backend, inside I5 | I5 |
| All four | Mostafa | The design for sign-off, before it is merged | this folder |

The App never talks to the AI Service directly. Every AI result reaches the phone through the
Backend, over I2 or I9 (I4 and I5 are internal). The two AI tracks never call each other: the
detection Computer Vision produces reaches the RAG System as part of the Backend's I5 request.

## Files in this pack

**01-AI-Stack/Computer-Vision/ (6 files)**, owner Mostafa with Omnia
1. `ai-service-architecture.md`
2. `dataset-and-taxonomy.md`
3. `training-pipeline.md`
4. `evaluation-protocol.md`
5. `inference-contract.md`
6. `deployment-and-versioning.md`

**01-AI-Stack/RAG-System/ (4 files)**, owner Mostafa with Omnia
1. `agent-service.md`
2. `knowledge-library-and-ingestion.md`
3. `retrieval-and-grounding.md`
4. `answer-quality-and-evaluation.md`

**02-Flutter/ (9 files)**, owner Mahmoud with Noureen
1. `app-architecture.md`
2. `api-client-and-error-handling.md`
3. `auth-and-session.md`
4. `farms-fields-and-map.md`
5. `capture-and-upload.md`
6. `results-and-detection-detail.md`
7. `offline-sync-and-local-db.md`
8. `reports-and-agent-chat.md`
9. `ui-states-and-bilingual-copy.md`

**03-Backend/ (9 files)**, owner Nour
1. `backend-architecture.md`
2. `auth-sessions-and-roles.md`
3. `data-model-and-migrations.md`
4. `api-surface-and-conventions.md`
5. `farms-fields-and-members.md`
6. `image-ingestion-and-storage.md`
7. `detection-pipeline-and-worker.md`
8. `ai-agent-proxy.md`
9. `reports-pdf.md`

## Deferred out of this round

| Topic | Where it lives now | Why deferred |
| :-- | :-- | :-- |
| The embedded track and the ESP32 node | `04-Embedded-System` stubs, contract I3, ADR-006 | Out by the owner's decision, 2026-12-10 |
| Drone image path and its GPS source | OQ-02, I7, ADR-008 (the drone part is still Proposed) | Out by the owner's decision, 2026-12-10 |
| Sensor-derived risk ratio | TBD-RISK-01 in `00-overview/scope-and-drivers.md` | No approved formula exists |
| Telemetry ingestion (`POST /telemetry`, sensor readings, node pairing) | I3, `openapi.yaml` lines 1136 to 1377 | Depends on the deferred embedded track; the endpoints stay in the contract untouched |
| Notifications | I11, OQ-09 | Transport and event list are both open |
| Detection review | Removed from v1 on 2026-12-03 | Deferred by decision, not by this pack |

The `03-Backend` stubs `iot-ingestion.md` and the sensor parts of `service-design.md`, and the
`01-AI-Stack` stub `sensor-fusion.md`, are therefore not carried into this pack at all.

## Assumptions in the old stubs that contradict settled decisions

Read this before opening `03-Module-Technical-Specifications/`, or the same mistakes come back.

| Old stub | It says | What is settled |
| :-- | :-- | :-- |
| `02-Computer-Vision/disease-detection.md` | YOLOv11, 38 disease categories | The model and the taxonomy are open (OQ-04); ADR-003 keeps the model open inside a fixed contract |
| `02-Computer-Vision/model-evaluation.md` | mAP@0.5:0.95 88.4%, top-1 96.2%, false positives under 2.1% | No measurement exists. No accuracy target is agreed anywhere in the PRD |
| `ai-system-overview.md` | ConvNeXt-Base ensembles on cloud GPU | No GPU is in the deployment shape (`06-cross-cutting/deployment.md` line 44) and the budget is zero (ADR-009) |
| `01-RAG-System/knowledge-base-design.md` | 12,000 curated papers, BGE-M3, ChromaDB, hybrid BM25 | ADR-009 puts the chunks in Postgres with CPU embeddings and needs no vector service; the library is still being collected (SCRUM-7) |
| `02-Computer-Vision/explainable-ai.md` | Grad-CAM reviewed by a certified agronomist | No agronomist reviews outputs and no requirement asks for Grad-CAM |
| `03-Flutter/local-storage.md` | Hive and Isar | `sqflite` (ADR-007, accepted 2026-12-08) |
| `03-Flutter/map-integration.md` | Mapbox | `flutter_map` with OpenStreetMap (ADR-007) |
| `04-Backend/iot-ingestion.md`, `04-Backend/service-design.md` | MQTT consumer, ingestion daemon | Periodic HTTP REST POST, no broker (ADR-006) |
| `04-Backend/ai-integration.md` | Triton inference client | The AI Service is a module in the same container behind I4 (ADR-003) |
| `05-Embedded-System/*` | Scouting rover, Raspberry Pi CM4, GPS/RTK | Out of scope this round |

## How a file counts as done

Every brief ends with its own checklist. The folder-level bar, on top of those:

- Every claim about the system traces to a line in the PRD or the SDD, and the file names that line.
- Every interface the file touches matches its contract in `01-integration/contracts/`, or the file
  says which contract change it needs and who agreed to it.
- Every open question carries an `OQ-` or `TBD-` id from the documents, never an invented one.
- Nothing in the file re-decides a settled decision, and nothing invents an endpoint, a table, a
  column, a library or a number that the documents do not carry.
