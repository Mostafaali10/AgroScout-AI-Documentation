# I9: App → Backend (Core API)
Status: Draft    Owner: Backend    Version: 0.4.1 (contract)
Updated: 2026-12-03 (QR node pairing by `hardware_id`, nearby readings in the detection detail, detection review removed from the contract, and `POST /auth/email-verification/confirm` closing the email-verification loop)
PRD refs: FR-AUTH-01..08, FR-FRM-01..06, FR-MSN-01..04, FR-HIST-01..03, FR-ANL-01..04, FR-SETT-01/04, FR-AGT-01..05, FR-DASH-01..05, FR-MON-01..07

## Purpose

The rest of the API: auth, farms and fields, missions, history, analytics, chat. The full source is `03-api/openapi.yaml`. The general rules (pagination, errors, versioning) are in `03-api/conventions.md`.

## Groups

| Group | Examples | Roles |
| :-- | :-- | :-- |
| Auth | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/password-reset/request`, `/auth/password-reset/confirm`, `/auth/email-verification/resend`, `/auth/email-verification/confirm` (`{token}` returns `UserProfile`, `400 VERIFICATION_TOKEN_INVALID`), `GET/PATCH /me` | `public` or `authenticated` (no membership requirement). Verification is not a gate on any operation |
| Farms + Members | `/farms`, `/farms/active`, `/farms/{farm_id}/members` | Per `auth-and-roles.md`. `GET/PUT /farms/active` stops at identity plus membership of the requested farm |
| Fields | `/farms/{farm_id}/fields`, `/fields/{field_id}` | Owner, Farm Manager |
| Missions | `/farms/{farm_id}/missions`, `/missions/{mission_id}` | Owner, Farm Manager, Agronomist (creation) |
| History | `GET /farms/{farm_id}/detections` with filters, and `GET /detections/{detection_id}`, which returns `nearby_readings` (a window around `captured_at`, read at request time) | Everyone |
| Analytics | `/farms/{farm_id}/analytics/trends`, `/pathogens`, `/hotspots` | Owner, Farm Manager, Agronomist, Worker (read only) |
| Chat | `POST /farms/{farm_id}/chat/messages`, `GET /farms/{farm_id}/chat/conversations`, `GET …/conversations/{id}/messages` | Everyone |
| Sensors | `GET/POST /fields/{field_id}/sensor-nodes`, `PATCH/DELETE /sensor-nodes/{node_id}`. The `POST` pairs by QR code (FR-MON-06): an active duplicate returns `409 NODE_ALREADY_PAIRED`; a code on an inactive retained row reactivates that row with a new credential and the selected field. Historical readings keep the field association recorded when each reading arrived. | Read: everyone. Write: Owner, Farm Manager |

## Example: login

```json
// POST /api/v1/auth/login
{ "email": "user@example.com", "password": "********" }
```

```json
// 200
{ "access_token": "<jwt>", "refresh_token": "<refresh-token>", "token_type": "Bearer", "expires_in": 0 }
```

`expires_in` is TBD (the Backend owner sets it). The 0 here is a placeholder.

## Example: error

```json
{ "error": { "code": "FORBIDDEN", "message": "role not allowed", "details": [], "request_id": "req_03" } }
```

## Rules

1. Every endpoint that touches a farm checks the user's membership and returns 404 when they are not a member. The one exception: operations whose `x-roles` is `authenticated` (such as `POST /farms`) are checked by identity only, because the farm does not exist yet. The full order is in `06-cross-cutting/auth-and-roles.md`.
2. `x-roles` values are `public` / `authenticated` / `node` / the four role names.
3. Responses carry codes, not translated text (NFR-USE-01).
4. Any change to `openapi.yaml` goes through Flutter before it is merged.
