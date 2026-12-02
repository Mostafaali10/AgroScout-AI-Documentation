# I3: ESP32 Node → Backend (Telemetry)
Status: Draft    Owner: Embedded    Version: 0.1.0 (contract)
PRD refs: CAP-IOT-01/02/05, FR-MON-01/02/05, NFR-PERF-02, NFR-ARCH-03

## الغرض

الـ ESP32 Node يبعت قراءات الـ sensors للـ Backend. القرار: OQ-6 للبروتوكول والـ cadence، وOQ-3 إن القراءات مستقلة عن الصور (2026-12-01)، ADR-006 (Proposed). المصدر الكامل: `03-api/openapi.yaml` (`POST /telemetry`).

Provider: Backend. Consumer: ESP32 Node.

## القرار في سطور

- **HTTP REST POST** بس. مفيش MQTT ولا broker ولا اتصال دايم.
- كل **5 لـ 15 دقيقة** تقريباً. الـ ESP32 بيعمل **deep sleep** بين الإرسال والتاني.
- الـ App بيقرا القراءات من الـ Backend بـ polling (I2). مفيش websockets.
- القراءات مستقلة تماماً عن الصور: مفيش ربط بين أي reading وأي detection أو نتيجة AI.

## الطلب

`POST /api/v1/telemetry`، `Content-Type: application/json`، header `X-Node-Key: <node key>` (الـ header من ADR-002، الـ Proposed).

```json
{
  "schema_version": "1.0",
  "readings": [
    { "recorded_at": "2026-12-01T09:00:00Z", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "battery_v": 3.9, "leaf_wetness": null, "soil_temp_c": null }
  ]
}
```

| الحقل | نوع | إجباري | ملاحظة |
| :-- | :-- | :-: | :-- |
| schema_version | string | نعم | حالياً `1.0` |
| readings | array (1 أو أكتر) | نعم | قراءة واحدة أو batch |
| recorded_at | ISO-8601 UTC | لا | لو الـ node مفيهوش ساعة، الـ Backend بيستخدم وقت الاستلام |
| temperature_c, humidity_pct, soil_moisture_pct | number أو null | لا | الـ core الثلاثة. أي واحد nullable (CAP-IOT-02) |
| battery_v, leaf_wetness, soil_temp_c | number أو null | لا | اختياري |

## النجاح

`201 Created`:

```json
{ "stored": 1, "duplicates": 0 }
```

القراءة المكررة (نفس الـ node ونفس `recorded_at`) بتتعدّ في `duplicates` ومبتتخزنش تاني.

## الأخطاء

```json
{ "error": { "code": "UNAUTHENTICATED", "message": "invalid node key", "details": [], "request_id": "req_01" } }
```

| HTTP | الـ node يعمل إيه |
| :-- | :-- |
| 401 | يقف عن الإرسال. المفتاح غلط أو الـ node اتلغى |
| 422 | يتجاهل القراءة دي (فيها قيمة غلط) |
| 5xx / مفيش رد | يحاول في الدورة اللي بعدها. الـ buffering قرار الـ Embedded |

## الاستقلال عن الصور (OQ-3)

1. الـ sensors مستقلة تماماً عن تحليل الصور. مفيش ربط بين أي reading وأي detection أو نتيجة AI.
2. الـ Backend بيخزّن كل reading كسجل لوحدها في `sensor_readings`، وبيقراها كـ stream لوحدها بالـ `node_id` والوقت.
3. مفيش عمود ربط على `detections`، ولا جدول وسيط، ولا join بين `sensor_readings` و`detections` وقت القراءة.
4. الكاميرا event-driven، والـ sensors periodic. الاتنين مبيتزامنوش ومش محتاجين يتزامنوا.

## الـ TBDs

عتبة offline (لازم تبقى أكبر من 15 دقيقة)، الـ buffering على الـ node، نوع الاتصال الشبكي للـ node، والـ sensor-derived risk ratio (TBD-RISK-01: مفيش معادلة ولا thresholds).
