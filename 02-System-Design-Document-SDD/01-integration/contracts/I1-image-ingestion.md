# I1: App → Backend (Image Ingestion)
Status: Draft    Owner: Flutter    Version: 0.1.0 (contract)
PRD refs: FR-CAM-01..03, FR-SYNC-03/04, NFR-REL-02

## الغرض

رفع صورة واحدة مع GPS وtimestamp وclient UUID. التكرار بنفس الـ UUID مبيعملش سجل جديد.

Provider: Backend. Consumer: App (Sync Queue). مسار الصورة للموبايل: App ← Backend ← App (النتيجة بتتقرا من الـ Backend بـ I2). المصدر الكامل: `03-api/openapi.yaml` (`POST /fields/{field_id}/detections`).

## الطلب

`POST /api/v1/fields/{field_id}/detections`، `multipart/form-data`، `Authorization: Bearer <access_token>`.

| الحقل | النوع | إجباري | ملاحظة |
| :-- | :-- | :-- | :-- |
| image | ملف (JPEG) | نعم | الصيغ والحجم الأقصى TBD |
| client_uuid | UUID | نعم | بيتولد في الـ App وقت الالتقاط. بيتخزّن في Local DB وبيتعاد استخدامه في كل retry |
| captured_at | ISO-8601 UTC | نعم | وقت الالتقاط، مش وقت الرفع |
| lat, lon | number | لا | "لو متاح" (FR-CAM-02). الموبايل بيسجّلهم لحظة الالتقاط. الدرون محتاج GPS خاص بيه (OQ-2، TBD) |
| source | `phone` أو `drone_file` | نعم | `phone` هو الأساسي (OQ-1). `drone_file` محجوز، ومسار الدرون TBD (I7) |
| mission_id | UUID | لا | لو الصورة جزء من mission |

## النجاح

- `202 Accepted`: سجل جديد، أو سجل `failed` اتعمله retry. الـ `status` = `processing`.
- `200 OK`: الـ `client_uuid` موجود بالفعل وحالته `processing` أو `completed`. بيرجّع السجل الموجود ومفيش تكرار.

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

## الأخطاء

```json
{ "error": { "code": "CLIENT_UUID_CONFLICT", "message": "client_uuid already used for a different field", "details": [], "request_id": "req_01" } }
```

| HTTP | code | الـ App يعمل إيه |
| :-- | :-- | :-- |
| 401 | UNAUTHENTICATED | refresh للـ token وبعدها يعيد. لو فشل يسيب العنصر `pending_upload` |
| 403 | FORBIDDEN | العنصر `failed` بدون retry تلقائي (الدور مش مسموح) |
| 404 | NOT_FOUND | الـ field اتمسح. العنصر `failed` |
| 409 | CLIENT_UUID_CONFLICT | نفس UUID مع field تاني. العنصر `failed`، وده bug لازم يتبلّغ |
| 413 / 415 | PAYLOAD_TOO_LARGE / UNSUPPORTED_MEDIA_TYPE | `failed`، بدون retry |
| 422 | VALIDATION_ERROR | `failed`، بدون retry |
| 5xx / timeout | INTERNAL_ERROR | `failed` ثم retry بنفس `client_uuid` |

## قواعد

1. الـ Backend بيخزّن الصورة بمفتاح مشتق من `client_uuid` عشان الـ retry الجزئي مياخدش نسخة تانية.
2. فيه unique index على `detections.client_uuid`.
3. الـ retry لسجل `failed` بيعيد تشغيل الـ inference على الصورة المخزّنة. الصورة في الـ retry بتتجاهل.

## الـ TBDs

مسار الدرون ومصدر الـ GPS بتاعه (OQ-2، I7). الحجم الأقصى للصورة. (I6 اتحسم، شوف `I6-field-camera.md`.)
