# API Conventions
Status: Draft    Owner: Backend    Version: 0.3
Updated: 2026-12-02 (`x-roles` values, removal of `x-status`, then the PRD match round: active farm and resubmission on farm creation)
PRD refs: NFR-REL-02, NFR-REL-03, NFR-USE-01, FR-FRM-03, FR-HIST-02

## Purpose

The rules every endpoint in `openapi.yaml` follows, so Flutter can build a mock and write the client once.

## Rules

| Topic | Rule |
| :-- | :-- |
| Base path | `/api/v1`. The version is in the path. Any change that breaks a consumer means `/api/v2` |
| Transport | HTTPS. JSON (`application/json`) except for image upload (`multipart/form-data`), image download (image/jpeg) and reports (`application/pdf`) |
| Naming | `snake_case` in JSON and in query parameters |
| IDs | uuid. The App generates `client_uuid` for detections only |
| Time | ISO-8601 in UTC (`2026-12-01T09:30:12Z`). The App converts to local time for display |
| Coordinates | `lat` and `lon` are decimal numbers (WGS84), nullable when there is no GPS (FR-CAM-02) |
| bbox | `[x_min, y_min, x_max, y_max]` from 0 to 1, as a fraction of the image dimensions |
| Auth | `Authorization: Bearer <access_token>`. The ESP32 Node uses `X-Node-Key`. Details in `06-cross-cutting/auth-and-roles.md` |
| Data isolation | Any resource belonging to a farm is checked against the user's membership. A non-member gets `404`, not `403`, so the existence of the resource does not leak (FR-FRM-03) |
| Pagination | Cursor-based on large lists (`limit` plus `cursor` returning `next_cursor`). Small lists (farms, fields, members) return all their `items` |
| Filtering | Query parameters. History: `field_id`, `status`, `disease_label`, `from`, `to`, `min_confidence` (FR-HIST-02) |
| Idempotency | `POST /fields/{field_id}/detections` is idempotent through `client_uuid`. `PUT /farms/active` is idempotent by nature (the same `farm_id` twice gives the same state). `POST /farms` is **not** idempotent and gets no automatic retry: read `GET /farms` before any resubmission (FR-FRM-06). Details in `contracts/I1-image-ingestion.md` and `errors.md` |
| Status codes | `200` ok, `201` created, `202` accepted and still processing, `204` no body; errors are in `errors.md` |
| Fields with no meaning before the operation finishes | They return an explicit `null` and never disappear. Example: `Detection.disease_label` is `null` while `processing` and becomes a non-empty string once `status = completed` |
| Localization | The API returns no translated text. It returns codes (`error.code`, `disease_label`, `status`) and the App translates them (NFR-USE-01). Two exceptions, both deliberate: the AI Agent reply, and `DISCLAIMER_TEXT`, which the Backend serves already in the request language (2026-12-03) |
| Null vs absent | A nullable field returns `null`. No field disappears |
| Rate limiting | TBD (not in the PRD) |
| Maximum image size | TBD |
| openapi and FastAPI | `openapi.yaml` is the contract FastAPI is meant to implement (OQ-5, ADR-005). From here on FastAPI generates it from the code, and any difference between the generated file and the SDD copy goes through the consumers before it is merged |
| `x-` extensions | In openapi: `x-roles` (what the operation needs: `public`, `authenticated` or a farm role), `x-prd` (the requirements), `x-integration` (the I number). **There is no `x-status`**: every current endpoint is settled; TBDs are written as a `# TBD-…` comment inside the file and in each document's TBD section. If a new endpoint arrives while still TBD, it carries `x-status: TBD` from that day |
| `x-roles` | `public` = no token. `authenticated` = any signed-in user with no membership requirement. A role name = membership of the farm plus that role. Details and order of checks in `06-cross-cutting/auth-and-roles.md` |

## Status values

| Value | Lives in | Meaning |
| :-- | :-- | :-- |
| `pending_upload` | App only | Saved locally and waiting for a network or for its turn |
| `uploading` | App only | The upload is running |
| `processing` | Backend + App | The Backend received it and the AI Service is analysing it |
| `completed` | Backend + App | The result is stored and ready |
| `failed` | Backend + App | Something failed and it needs a retry |

## Mock for Flutter

`openapi.yaml` carries a schema for every response. Any mock tool that reads OpenAPI 3.0 can run it. Full JSON examples for success and failure are in the `01-integration/contracts/` files.

## Open TBDs

- The rate limit, the maximum image size, the supported image formats.
- The polling interval for the detection result (I2). Delivery itself is settled: polling (ADR-006).
- The real host (`servers` in openapi is still a placeholder).
- Whether `POST /farms` needs an idempotency key. The App behaviour is settled (2026-12-02, FR-FRM-06): no automatic retry, and `GET /farms` is read before any resubmission. The idempotency key itself is still TBD and is not required in v1.

## Related ADRs

ADR-001 (the stack), ADR-002 (telemetry endpoint).
