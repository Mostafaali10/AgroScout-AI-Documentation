# Error Handling
Status: Draft    Owner: Backend    Version: 0.5
Updated: 2026-12-08 (FARM_HAS_ACTIVE_MISSIONS for farm deletion, FR-FRM-01; LAST_OWNER for the member role change and removal, FR-FRM-07); 2026-12-03 (NODE_ALREADY_PAIRED for QR node pairing, FR-MON-06; VERIFICATION_TOKEN_INVALID for the email-verification loop, FR-AUTH-05)
PRD refs: NFR-REL-02, NFR-REL-03, NFR-USE-01, FR-SYNC-03/04, FR-SETT-01, FR-AUTH-05, FR-AUTH-06, FR-FRM-01, FR-FRM-06, FR-FRM-07, FR-MON-06

## Purpose

One shape for every API error, and what the App and the ESP32 Node should do with each one.

## Shape

Every error returns the same body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "captured_at is required",
    "details": [ { "field": "captured_at", "issue": "required" } ],
    "request_id": "req_01"
  }
}
```

- `code` is fixed and machine-readable. The App translates it (Arabic or English, NFR-USE-01). `message` is for developers and is never shown to the user.
- `request_id` is written to the logs, so a user's complaint can be tied to one log line.
- **`401` does not always mean the same thing.** `UNAUTHENTICATED` means the token is bad (the App refreshes). `INVALID_CREDENTIALS` means the credentials themselves are wrong, has nothing to do with the token, and gets no refresh. Both are `401` because the convention (RFC 9110) says so, and the `code` carries the difference.
- **`409 EMAIL_ALREADY_REGISTERED` is not a leak.** An email address is not a secret: a user registering already learns whether their address is taken from the login screen. `POST /auth/password-reset/request` does the opposite and always returns `202` without saying anything, so it cannot become an account-discovery tool.

## Codes

| HTTP | Code | Meaning | Does the App retry? |
| :-- | :-- | :-- | :-- |
| 400 | BAD_REQUEST | The request is unreadable (broken JSON) | No |
| 400 | RESET_TOKEN_INVALID | The reset token is wrong, expired or already used | No. Request a new reset |
| 400 | VERIFICATION_TOKEN_INVALID | The email verification token is wrong, expired or already used (FR-AUTH-05) | No. Request a new notice from the banner |
| 401 | UNAUTHENTICATED | Token missing, expired or revoked | Refresh once, then log in |
| 401 | INVALID_CREDENTIALS | Wrong email or password on `POST /auth/login` | **No refresh.** Show a message and let the user retype |
| 403 | FORBIDDEN | The role is not permitted | No |
| 404 | NOT_FOUND | Not there, or the user is not a member of the farm | No |
| 404 | NO_ACTIVE_FARM | The user is not a member of any farm (`GET /farms/active`). This is not really an error, it is the "no farm yet" state | No. Show the create-a-farm screen |
| 409 | CLIENT_UUID_CONFLICT | The same `client_uuid` against a different field | No (bug) |
| 409 | EMAIL_ALREADY_REGISTERED | The address is taken on `POST /auth/register` | No. Message on the email field |
| 409 | CONFLICT | Another conflict, such as a reserved name | No |
| 409 | NODE_ALREADY_PAIRED | The `hardware_id` read from the QR code is assigned to an active node (FR-MON-06). An inactive retained row may be re-paired under FR-MON-07. | No. Show that the code is assigned to an active node and let the user scan another code or open the existing node. |
| 409 | FARM_HAS_ACTIVE_MISSIONS | A mission on the farm is not completed, so `DELETE /farms/{farm_id}` is refused | No. Show that a mission on the farm is not completed |
| 409 | LAST_OWNER | The change would leave the farm with no Owner, on `PATCH` and `DELETE /farms/{farm_id}/members/{user_id}` (FR-FRM-05, FR-FRM-07) | No. Show that a farm keeps at least one Owner |
| 413 | PAYLOAD_TOO_LARGE | The image is over the limit (TBD) | No |
| 415 | UNSUPPORTED_MEDIA_TYPE | Unsupported image format | No |
| 422 | VALIDATION_ERROR | A missing field or a bad value | No |
| 422 | NO_DATA_IN_RANGE | A report with no data | No |
| 429 | RATE_LIMITED | If rate limiting is enabled (TBD) | After a delay |
| 500 | INTERNAL_ERROR | A Backend error | Yes, with backoff |
| 500 | REPORT_FAILED | PDF generation failed | Yes, manually |
| 502/503 | AGENT_UNAVAILABLE | The AI Agent is unavailable | Yes, manually |
| 503 | SERVICE_UNAVAILABLE | The Backend is not ready (for example during startup) | Yes, with backoff |

## `POST /farms` failing with no clear answer (FR-FRM-06)

Farm creation is not idempotent (there is no idempotency key). So any failure whose outcome is unknown is **not** treated as a failure, because a second send could turn one intention into two farms:

| Case | What the App does |
| :-- | :-- |
| `201` | Created. Open it |
| `401` | The token. Refresh once, then log in |
| `422` | The request itself is wrong. Message on the field, no retry |
| `5xx`, timeout, connection dropped | **No automatic retry.** Re-read `GET /farms`, look for the farm, and if it is there open it and tell the user it was created; if it is not there show "Retry" and let the user press it |

The rule lives on the App, not the Backend: the Backend cannot know the client doubted the outcome. That is why the fix is reading the list before any resubmission, not a blind retry. The same rule is in `06-cross-cutting/auth-and-roles.md` and in the operation description in `03-api/openapi.yaml`.

## AI errors (inside the detection, not in HTTP)

The POST answers 202 before inference, so an AI failure never shows up as an HTTP error. It shows up in the record:

| failure_code | Meaning |
| :-- | :-- |
| INFERENCE_FAILED | The AI Service returned an error (`MODEL_ERROR`) |
| INFERENCE_TIMEOUT | The timeout (value TBD) |
| UNSUPPORTED_IMAGE | The image could not be decoded |

The detection goes `failed` with that `failure_code`. The App shows Failed (NFR-REL-03) and retries with the same `client_uuid`.

## The ESP32 Node (I3)

| HTTP | What the node does |
| :-- | :-- |
| 201 | Normal |
| 401 | Stop sending. The key is wrong or the node was revoked |
| 422 | Drop this reading (it carries a bad value) |
| 5xx / no response | Try again on the next cycle. Allow pending readings to upload before re-pairing (G64) |

## Open TBDs

The rate limit, the inference timeout, the maximum image size.

## Related ADRs

ADR-001.
