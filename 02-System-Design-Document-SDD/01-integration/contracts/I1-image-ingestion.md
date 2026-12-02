# I1: App → Backend (Image Ingestion)
Status: Draft    Owner: Flutter    Version: 0.1.0 (contract)
PRD refs: FR-CAM-01..03, FR-SYNC-03/04, NFR-REL-02

## Purpose

Upload one image with its GPS, timestamp and client UUID. A repeat with the same UUID does not create a second record.

Provider: Backend. Consumer: App (sync queue). The phone image path is App to Backend to App: the result is read back from the Backend over I2. The full source is `03-api/openapi.yaml` (`POST /fields/{field_id}/detections`).

## Request

`POST /api/v1/fields/{field_id}/detections`, `multipart/form-data`, `Authorization: Bearer <access_token>`.

| Field | Type | Required | Note |
| :-- | :-- | :-- | :-- |
| image | file (JPEG) | yes | Formats and maximum size TBD |
| client_uuid | UUID | yes | Generated in the App at the moment of capture. Stored in the Local DB and reused on every retry |
| captured_at | ISO-8601 UTC | yes | The capture time, not the upload time |
| lat, lon | number | no | "Where available" (FR-CAM-02). The phone records them at the moment of capture. The drone needs its own GPS (OQ-2, TBD) |
| source | `phone` or `drone_file` | yes | `phone` is the primary source (OQ-1). `drone_file` is reserved, and the drone path is TBD (I7) |
| mission_id | UUID | no | When the image is part of a mission |

## Success

- `202 Accepted`: a new record, or a `failed` record that was retried. `status` is `processing`.
- `200 OK`: the `client_uuid` already exists and its status is `processing` or `completed`. It returns the existing record and creates nothing.

```json
{
  "id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01",
  "client_uuid": "7d3f1a52-0c52-4f0e-8a54-1c2f6f3b9e10",
  "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33",
  "status": "processing",
  "captured_at": "2026-12-01T09:30:12Z",
  "lat": 29.0661,
  "lon": 31.0994,
  "source": "phone",
  "image_url": "/api/v1/detections/0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01/image",
  "predictions": [],
  "disease_label": null,
  "confidence": null
}
```

## Errors

```json
{ "error": { "code": "CLIENT_UUID_CONFLICT", "message": "client_uuid already used for a different field", "details": [], "request_id": "req_01" } }
```

| HTTP | Code | What the App does |
| :-- | :-- | :-- |
| 401 | UNAUTHENTICATED | Refresh the token and retry. If that fails, leave the item `pending_upload` |
| 403 | FORBIDDEN | The item goes `failed` with no automatic retry (the role is not permitted) |
| 404 | NOT_FOUND | The field was deleted. The item goes `failed` |
| 409 | CLIENT_UUID_CONFLICT | The same UUID against a different field. The item goes `failed`, and this is a bug to report |
| 413 / 415 | PAYLOAD_TOO_LARGE / UNSUPPORTED_MEDIA_TYPE | `failed`, no retry |
| 422 | VALIDATION_ERROR | `failed`, no retry |
| 5xx / timeout | INTERNAL_ERROR | `failed`, then a retry with the same `client_uuid` |

## Rules

1. The Backend stores the image under a key derived from `client_uuid`, so a partial retry never ends up with a second copy.
2. There is a unique index on `detections.client_uuid`.
3. A retry of a `failed` record restarts inference on the stored image. The image sent with the retry is ignored.

## TBDs

The drone path and its GPS source (OQ-2, I7). The maximum image size. (I6 is settled; see `I6-field-camera.md`.)
