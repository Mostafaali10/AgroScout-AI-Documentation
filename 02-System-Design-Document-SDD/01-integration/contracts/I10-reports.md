# I10: Backend → App (PDF Reports)
Status: Draft    Owner: Backend    Version: 0.1.0 (contract)
PRD refs: FR-REP-01..05

## Purpose

A PDF inspection report generated on demand and downloaded to the phone; the App then saves it and opens the share sheet (FR-REP-05).

## Request

`POST /api/v1/farms/{farm_id}/reports`, `Authorization: Bearer <access_token>`, `Accept-Language: ar` or `en` (defaults to `ar`, as in I2).

```json
{ "field_id": null, "period_days": 30, "include_sensor_data": true }
```

- `field_id` = null means the whole farm; a value means one field (FR-REP-04).
- `period_days`: the report covers the last 7, 30, or 90 days, ending when the report is generated (FR-REP-01). No custom date range is accepted.
- `include_sensor_data`: when true, the report contains readings whose stored `field_id` matches the selected field and whose `recorded_at` falls within the report period (FR-REP-03, 2026-12-03). The readings are read from `sensor_readings` when the report is generated; re-pairing a node does not change the field association of historical readings, and no reading is bound to a particular detection (ADR-006).
- The PDF content language is selected from `Accept-Language`; when the header is absent, the Backend uses Arabic (`ar`), as in I2.

## Response

`200 OK`, `Content-Type: application/pdf`, `Content-Disposition: attachment; filename="agroscout-report-<date>.pdf"`.

Mandatory content (FR-REP-02): the detection images, the disease name, the capture date and time, and GPS coordinates where present.

## Errors

```json
{ "error": { "code": "NO_DATA_IN_RANGE", "message": "no detections in the selected range", "details": [], "request_id": "req_04" } }
```

| HTTP | Code |
| :-- | :-- |
| 403 | FORBIDDEN (the Worker role is not permitted, per the role table) |
| 404 | NOT_FOUND |
| 422 | VALIDATION_ERROR / NO_DATA_IN_RANGE |
| 500 | REPORT_FAILED |

## Rules

1. v1 is synchronous: one request, the PDF in the response. If large reports become slow, it moves to async in a new contract.
2. The report is generated from data on the Backend, so it needs a connection. There is no offline report.

## TBDs

The PDF generation library (Backend), the maximum number of images in a report, the page design.
