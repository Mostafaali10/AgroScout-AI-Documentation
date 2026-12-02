# ADR-006: Periodic Sensor Telemetry over HTTP REST, Sensors Independent of Images, App Polling
Status: Proposed     Date: 2026-12-01     Owner: Embedded + Backend     Version: 0.1
PRD refs: OQ-3, OQ-6, CAP-IOT-01/02/05, FR-MON-01/02/04/05, NFR-PERF-02, NFR-ARCH-03

> القرار ده جاي من Mostafa يوم 2026-12-01 (OQ-3 وOQ-6). الـ ADR نفسه لسه Proposed لحد ما الفريق يوافق. بيحسم الجزء الأول من ADR-002 (telemetry).

## السياق

الـ PRD سايب البروتوكول والـ cadence (OQ-6) وعلاقة الـ sensors بتحليل الصور (OQ-3) مفتوحين. ADR-002 اقترح HTTP POST وأجّل MQTT وساب الـ cadence TBD.

## القرار

1. **الـ sensors بتبعت periodically**، تقريباً كل **5 لـ 15 دقيقة**، بـ **HTTP REST POST** للـ Backend (`POST /api/v1/telemetry`، `I3`). الـ ESP32 بيعمل deep sleep بين كل إرسال والتاني.
2. **مفيش MQTT ولا broker ولا اتصال دايم** في الإصدار الأول.
3. **التقاط الكاميرا event-driven**، مش مجدول.
4. **الـ sensors مستقلة تماماً عن تحليل الصور** (OQ-3): مفيش أي ربط بين قراءة sensor وأي detection أو نتيجة AI. القراءة بتتخزن كسجل لوحدها في `sensor_readings`، وبتتقرا كـ stream لوحدها (`/fields/{id}/sensor-readings` و`/sensor-readings/latest`). مفيش عمود ربط على `detections` ولا join بين الجدولين.
5. **"Live monitoring" في الـ App** معناها إن شاشة المراقبة بتعمل **polling للـ Backend كل 10 لـ 15 ثانية**. **مفيش websockets**.
6. **Websockets أو MQTT مؤجّلين**. بيبقوا مهمين بس لو live video من الدرون دخل النطاق، وOQ-8 بيخليه برّه الإصدار الأول.
7. **الـ sensor-derived risk ratio** اللي الـ PRD بيطلبه لسه TBD (TBD-RISK-01). الـ ADR ده مبيحددش معادلة ولا thresholds ولا شكل للحقل.

القرار ده بيقفل `POST /telemetry` اللي كان `x-status: TBD` في الـ openapi.

## الخيارات اللي اتشافت

- **HTTP REST POST periodic** (المختار): firmware بسيط، debugging بـ curl، مفيش component جديد. الـ deep sleep بيحافظ على البطارية.
- **MQTT مع broker** (مرفوض للإصدار الأول): محتاج broker نشغّله ونأمنه واتصال دايم. مفيش حاجة في الـ PRD بتحتاجه.
- **Websockets للـ App** (مرفوض للإصدار الأول): الـ cadence بتاع الـ sensors بالدقايق، فالـ polling كل 10 لـ 15 ثانية كفاية.

## تفاصيل التنفيذ

- الـ payload ثابت (`TelemetryBatch`)، شوف `01-integration/contracts/I3-telemetry.md` وD6.
- الـ `X-Node-Key` مأخود من ADR-002 زي ما هو، مش قرار جديد.
- التخزين: صف لكل قراءة في `sensor_readings`، والـ unique **مركّب على `(node_id, recorded_at)`** مش على `recorded_at` لوحده، عشان أكتر من node يقدروا يبعتوا نفس التوقيت.
- مفيش ربط بالصور: مفيش عمود على `detections`، ولا جدول وسيط، ولا join وقت القراءة بين `sensor_readings` و`detections`.

## النتايج

**إيجابية**
- مفيش broker ولا websocket server. الـ deployment يفضل container واحد (D13).
- الـ ESP32 firmware بسيط.
- فصل الـ streams معناه إن تأخير أو فشل الـ sensors مش بيأثر على نتيجة الـ AI، والعكس.

**سلبية / بنتحملها**
- الـ dashboard مش real-time حقيقي: بيتأخر لحد 15 دقيقة (cadence) + 10 لـ 15 ثانية (polling).
- الـ risk ratio مش موجود في التصميم دلوقتي (TBD-RISK-01)، فالـ dashboard بيعرض قراءات خام لحد ما يتحدد.
- عتبة offline للـ node لازم تبقى أكبر من 15 دقيقة. القيمة TBD.
- الـ polling بيعمل طلبات متكررة على الـ Backend طول ما شاشة المراقبة مفتوحة.

## ADRs مرتبطة

ADR-002 (الجزء 1 اتحسم هنا)، ADR-005 (FastAPI)، ADR-008 (الكاميرا).
