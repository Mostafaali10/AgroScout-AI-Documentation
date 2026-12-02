# I10: Backend → App (PDF Reports)
Status: Draft    Owner: Backend    Version: 0.1.0 (contract)
PRD refs: FR-REP-01..05

## الغرض

تقرير فحص بصيغة PDF يتولّد on demand ويتحمّل على الموبايل، وبعدها الـ App يحفظه ويفتح share sheet (FR-REP-05).

## الطلب

`POST /api/v1/farms/{farm_id}/reports`، `Authorization: Bearer <access_token>`.

```json
{ "field_id": null, "from": "2026-11-01T00:00:00Z", "to": "2026-12-01T23:59:59Z", "include_sensor_data": true }
```

- `field_id` = null يعني المزرعة كلها، وقيمة يعني field واحد (FR-REP-04).
- `include_sensor_data`: لو true وفيه sensors مربوطة بالحقل، التقرير بيحتوي قراءات نفس الحقل جوه الفترة `[from, to]` (FR-REP-03، 2026-12-03). القراءات بتتقرا وقت توليد التقرير من `sensor_readings`، ومفيش أي قراءة مربوطة بتشخيص بعينه (ADR-006).

## الرد

`200 OK`، `Content-Type: application/pdf`، `Content-Disposition: attachment; filename="agroscout-report-<date>.pdf"`.

المحتوى الإجباري (FR-REP-02): صور الـ detections، اسم المرض، تاريخ ووقت الالتقاط، إحداثيات GPS لو موجودة.

## الأخطاء

```json
{ "error": { "code": "NO_DATA_IN_RANGE", "message": "no detections in the selected range", "details": [], "request_id": "req_04" } }
```

| HTTP | code |
| :-- | :-- |
| 403 | FORBIDDEN (Worker مش مسموح له، حسب جدول الأدوار) |
| 404 | NOT_FOUND |
| 422 | VALIDATION_ERROR / NO_DATA_IN_RANGE |
| 500 | REPORT_FAILED |

## قواعد

1. v1 متزامن (طلب واحد، PDF في الرد). لو التقارير الكبيرة بقت بطيئة، نعمله async في contract جديد.
2. التقرير بيتولّد من البيانات على الـ Backend، فمحتاج اتصال (مفيش تقرير offline).

## الـ TBDs

مكتبة توليد الـ PDF (Backend)، الحد الأقصى لعدد الصور في التقرير، تصميم الصفحة.
