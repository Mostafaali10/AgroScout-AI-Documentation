# I2: Backend → App (Results delivery)
Status: Draft    Owner: Backend    Version: 0.2.0 (contract)
Updated: 2026-12-03 (القراءات القريبة في تفاصيل التشخيص، FR-HIST-01)
PRD refs: FR-MON-04, FR-MAP-02/03, FR-HIST-01..03, CAP-AI-04, FR-SYNC-03, FR-DASH-02/03, NFR-SAFE-01

## الغرض

الـ App يعرف حالة كل صورة ويستلم النتيجة وmap markers. المحتوى Confirmed. طريقة التوصيل اتحسمت (2026-12-01): **الـ App بيقرا من الـ Backend بـ polling**.

## القرار الحالي في الـ contract

الـ contract بيعرّف **pull endpoints بس**، والـ App هو اللي بيسأل. القرار (ADR-006):

- شاشة "live monitoring" بتعمل polling للـ Backend **كل 10 لـ 15 ثانية**. **مفيش websockets.**
- النتيجة بتتقرا من الـ Backend (App ← Backend ← App). الصور مبتتبعتش App لـ App.
- Websockets أو MQTT مؤجّلين، وبيبقوا مهمين بس لو live video من الدرون دخل النطاق (OQ-8 بيخليه برّه الإصدار الأول).
- Firebase push اختياري كـ fallback بس (ADR-007). لو اتفعّل بيبعت إشارة والـ App يعمل نفس الـ GET.
- فترة الـ polling لنتيجة الـ detection نفسها (برّه شاشة المراقبة) لسه TBD (Flutter + Backend).

## الـ Endpoints

| Endpoint | بيرجّع | PRD |
| :-- | :-- | :-- |
| `GET /api/v1/detections/{id}` | الحالة + النتيجة + `nearby_readings` (قراءات نفس الحقل في نافذة حول `captured_at`) | FR-SYNC-03, FR-MON-04, FR-HIST-01 |
| `GET /api/v1/farms/{farm_id}/map-markers` | markers للـ detections اللي ليها GPS | FR-MAP-02 |
| `GET /api/v1/farms/{farm_id}/dashboard` | آخر detections وآخر sensor readings | FR-DASH-02/03 |
| `GET /api/v1/fields/{field_id}/sensor-readings/latest` | آخر قراءة لكل node (الـ Live monitoring بتعمل polling عليه كل 10 لـ 15 ثانية) | FR-MON-01/02 |

> **TBD-RISK-01 (placeholder):** الـ PRD بيطلب sensor-derived risk ratio في الـ dashboard، ولسه مش متصمم. مفيش endpoint ولا حقل ليه في الـ contract دلوقتي، والشكل والـ scale مفتوحين. التفاصيل في `00-overview/scope-and-drivers.md`.

## مثال: نجاح (completed)

```json
{
  "id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01",
  "status": "completed",
  "disease_label": "example_label",
  "confidence": 0.87,
  "predictions": [
    { "label": "example_label", "confidence": 0.87, "bbox": [0.21, 0.30, 0.64, 0.72] }
  ],
  "model_version": "TBD",
  "failure_code": null,
  "disclaimer": "هذه النتيجة إرشاد استشاري وليست تشخيصاً زراعياً مضموناً.",
  "completed_at": "2026-12-01T09:30:20Z"
}
```

`example_label` مثال شكلي. أسماء الأمراض مفتوحة (OQ-4). نص الـ `disclaimer` فوق مثال شكلي كمان (النص النهائي TBD، AI + Flutter)؛ اللي مثبت إنه **مش فاضي** لما `status = completed`.

## مثال: marker

```json
{ "detection_id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01", "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33", "lat": 29.0661, "lon": 31.0994, "disease_label": "example_label", "confidence": 0.87, "captured_at": "2026-12-01T09:30:12Z" }
```

## مثال: فشل

```json
{ "id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01", "status": "failed", "failure_code": "INFERENCE_FAILED", "predictions": [] }
```

## قواعد

1. `status` على الـ server واحد من `processing`, `completed`, `failed`. الحالتين `pending_upload` و`uploading` بتتولّد في الـ App بس.
2. صورة من غير GPS مبتظهرش في map-markers لكن بتظهر في History.
3. الـ App مبيعرضش تشخيص إلا لما `status` = `completed` (FR-SYNC-05).
4. **`disclaimer` جزء من الـ Detection نفسه** (2026-12-02، NFR-SAFE-01). أي رد فيه detection مكتمل بيجي معاه النص، فالـ App بيعرضه في شاشة تفاصيل التشخيص من غير ما يبني نص من عنده. `null` وهو `processing` أو `failed`.
5. الـ MapMarker **مفيهوش** `disclaimer`: الماركر ملخص، والضغط عليه بيفتح تفاصيل الـ detection اللي فيها النص (AC-02.3).
6. الـ `200` اللي بيرجع `completed` في retry (I1) معناه إن النتيجة موجودة، بس العنصر في الـ App لسه بيمر بـ `processing` الأول (D8).
7. **القراءات القريبة مش رابط مخزّن** (2026-12-03، FR-HIST-01). `GET /detections/{id}` بيرجع `nearby_readings`: قراءات نفس الحقل اللي `recorded_at` بتاعها جوه النافذة `[from, to]`، والنافذة الافتراضية `captured_at` ± 30 دقيقة. الاستعلام بيحصل وقت الطلب على `(field_id, recorded_at)`، ومفيش أي عمود بيربط قراءة بتشخيص (ADR-006، OQ-3). لو مفيش قراءات في النافذة بيرجع مصفوفة فاضية مش `null`، والتطبيق بيعرض القسم فاضي.

## الـ TBDs

فترة الـ polling لنتيجة الـ detection. هل "no finding" معناها صحي؟ (OQ-4).
