# ADR-002: Telemetry, Camera and Drone Imagery
Status: **Superseded (partly)** — the telemetry half by ADR-006, the camera half by ADR-008     Date: 2026-12-01 (updated 2026-12-02)     Owner: Embedded + Backend     Version: 0.2
PRD refs: OQ-1, OQ-2, OQ-6, CAP-IOT-01/02/05, FR-MON-01/03/05, NFR-PERF-01/02, NFR-ARCH-03, FR-CAM-01..03

> **بانر Superseded (2026-12-02):** القرارين اللي في الملف ده اتحسموا في ADRs تانية، فمتبنيش عليهم كقرارات شغالة. اللي لسه ساري منه: شكل الـ JSON بتاع الـ telemetry (الـ schema نفسها مش البروتوكول)، وإن الـ node محتاج مفتاح. اللي اتشال: MQTT كخيار مفتوح (ADR-006 حسمه لصالح HTTP REST)، والدرون كمسار من الـ App (ADR-008 ساب مسار الدرون TBD). **الباقي تاريخ اقتراح، للسياق بس.**

> ده اقتراح مش قرار. الفريق هو اللي يوافق عليه. القرار فيه جزئين مرتبطين: الـ telemetry (OQ-6)، والكاميرا والدرون (OQ-1 وOQ-2).

> **تحديث 2026-12-01:** الجزء 1 (telemetry) اتحسم في **ADR-006**: HTTP REST POST كل 5 لـ 15 دقيقة، من غير MQTT، والـ cadence مبقاش TBD. الجزء 2 (الكاميرا) اتحسم في **ADR-008**: كاميرا الموبايل هي الأساسية. **الدرون لسه TBD** (I7)، وصور الدرون مش هتتحمّل بالضرورة من الـ App: المسار ومصدر الـ GPS بتاعه مفتوحين. الـ schema تحت لسه سارية. الباقي في الملف ده تاريخ الاقتراح الأصلي.

## السياق

- الـ ESP32 Node (C++/Arduino) لازم يبعت temperature وhumidity وsoil moisture (+ اختياري). الـ PRD سايب البروتوكول والـ cadence TBD (HTTP أو MQTT).
- الكاميرا: ESP32-CAM أو الموبايل أو RPi Zero 2 W (تقدير فريق ~8,000 EGP). الـ PRD مش حاسم.
- الدرون: طريقة وصول الصور ومصدر الـ GPS غير مؤكدة، والتحكم في الطيران برّه النطاق (OQ-8).

## الخيارات

### الجزء 1: Telemetry

**A. HTTP POST من الـ ESP32 بـ JSON schema مستقل عن الـ protocol** 
- أبسط في الـ firmware والـ debugging (curl يكفي). مفيش broker. نفس endpoint-style زي باقي الـ API.
- البطارية أعلى من MQTT في بعض الحالات، ومفيش push حقيقي للـ node (مش محتاجينه في الـ PRD).

**B. MQTT من اليوم الأول**
- أخف على الشبكة والبطارية لو الاتصال مستمر، وفيه publish/subscribe.
- محتاج broker (component جديد نشغّله ونأمنه)، وlibrary وإعدادات أكتر على الـ ESP32، وdebugging أصعب. مفيش في الـ PRD حاجة بتحتاج push للـ node.

**C. HTTP batch مع deep sleep**: ده مش خيار منفصل. هو الـ cadence (كل N دقيقة) فوق الخيار A، وبيتحدد بالقياس (NFR-PERF-02).

### الجزء 2: الكاميرا والدرون

**A. كاميرا الموبايل في v1. صور الدرون بتتحمّل كملفات من الـ App** 
- أعلى جودة وGPS جاهز وصفر hardware (NFR-PERF-01). صور الدرون بتدخل بنفس I1، والـ GPS من EXIF لو موجود وإلا null.
- مش بتحاكي كاميرا الدرون. مفيش stream.

**B. ESP32-CAM كمصدر الصور**: رخيصة وبتجرّب الـ pipeline كامل، لكن جودتها وإضاءتها ضعيفة وملهاش GPS (محتاج module). 

**C. RPi Zero 2 W + Camera Module 3**: أقرب لكاميرا الدرون وautofocus. تكلفة (~8,000 EGP تقدير) وطاقة، ومحتاج قرار ميزانية.

## القرار المقترح (التوصية)

1. **Telemetry**: HTTP POST بـ schema مستقل عن الـ protocol. **MQTT مؤجّل** (يتراجع عنه لو البطارية أو الـ latency بقت مشكلة بالقياس). الـ cadence **اتحسم لاحقاً: 5 لـ 15 دقيقة (ADR-006)**.
2. **الكاميرا**: كاميرا الموبايل + صور ثابتة (مش فيديو) في v1.
3. **الدرون**: (الاقتراح الأصلي: ملفات من الـ App. اتعلّق: مسار الدرون TBD، شوف ADR-008.)
4. الـ ESP32-CAM والـ RPi يتراجعوا بعد تجربة الـ pipeline (OQ-1).

### الـ schema المقترح (protocol-agnostic)

`POST /api/v1/telemetry` بـ header `X-Node-Key`:

```json
{
  "schema_version": "1.0",
  "readings": [
    {
      "recorded_at": "2026-12-01T09:00:00Z",
      "temperature_c": 24.5,
      "humidity_pct": 61.2,
      "soil_moisture_pct": 38.0,
      "battery_v": 3.9,
      "leaf_wetness": null,
      "soil_temp_c": null
    }
  ]
}
```

- كل حقل قياس nullable، فالـ node اللي ناقصه sensor يشتغل عادي (CAP-IOT-02).
- `readings` مصفوفة: batch أو قراءة واحدة. ملهاش علاقة بالـ transport. لو MQTT اتقرر بعدين، نفس الـ JSON هو الـ payload.
- `recorded_at` اختياري (لو الـ node مفيهوش ساعة).
- `soil_moisture_pct` قيمة معايَرة. الـ calibration على الـ Embedded.

## النتايج

**إيجابية**
- الـ Embedded يقدر يبدأ firmware من أول يوم بـ HTTP client بسيط، من غير broker.
- أي تغيير في البروتوكول بعدين بيغيّر الـ transport بس.
- الـ pipeline كاملة (صورة ← AI ← bbox) بتتجرّب من غير ميزانية hardware.

**سلبية / بنتحملها**
- عتبة "offline" للـ node لسه ما اتحددتش (FR-MON-02)، بس لازم تبقى أكبر من 15 دقيقة.
- الـ HTTP ممكن يضغط على البطارية (متحقق منه بالقياس مش بالافتراض).
- الـ drone (I7) يفضل TBD ومفيش contract ليه. I6 اتحسم في ADR-008.

## ADRs مرتبطة

ADR-001 (الـ Backend اللي بيستقبل)، ADR-003 (الصور المتحمّلة بتروح للـ AI Service).
