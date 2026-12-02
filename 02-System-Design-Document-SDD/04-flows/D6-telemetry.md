# D6: Telemetry
Status: Draft    Owner: Embedded    Version: 0.2
Updated 2026-12-01 (OQ-3/6) و2026-12-03 (ألوان الـ lanes، ونص الـ note بقى إنجليزي زي باقي الرسمة)
PRD refs: CAP-IOT-01/02/04/05, FR-MON-01/02/05, NFR-PERF-02, NFR-ARCH-03
Integrations: I3, I2

## السؤال اللي الرسمة بتجاوب عليه

إزاي القراءة بتوصل من الـ ESP32 Node لحد الـ Dashboard؟

> **I3 اتحسم (OQ-3 وOQ-6، 2026-12-01).** HTTP REST POST كل 5 لـ 15 دقيقة، الـ ESP32 بيعمل deep sleep بين الإرسال والتاني. مفيش MQTT ولا broker ولا اتصال دايم. التفاصيل في `01-integration/contracts/I3-telemetry.md` وADR-006 (Proposed).

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A'}}}%%
sequenceDiagram
  box rgb(235, 221, 247) Embedded
    participant Node as ESP32 Node
  end
  box rgb(221, 243, 225) Backend
    participant Backend
    participant Database
  end
  box rgb(220, 235, 255) Flutter
    participant App
  end

  Node->>Node: wake up (every 5-15 min), read sensors
  Node->>Backend: I3 POST /telemetry (X-Node-Key, readings)
  Backend->>Database: resolve node by key hash
  Backend->>Database: insert readings, update last_seen
  Backend-->>Node: 201 stored
  Node->>Node: deep sleep
  loop every 10-15 s while monitoring screen is open
    App->>Backend: I2 GET latest sensor readings
    Backend-->>App: readings + node status
  end
  Note over Backend,App: sensor risk ratio (TBD-RISK-01): not designed yet - no equation, no thresholds
```

**Legend**: كل الأسهم متصلة (Resolved). اللون: بنفسجي = Embedded (الـ ESP32 Node)، أخضر = Backend (الـ Backend والـ Database)، أزرق = Flutter (الـ App). الـ polling هو معنى "live monitoring". مفيش websockets. عدد الـ lanes: 4 (الحد 5).

PRD refs: فوق. Owner: Embedded.

## الـ payload (مقترح في ADR-002)

```json
{
  "schema_version": "1.0",
  "readings": [
    { "recorded_at": "2026-12-01T09:00:00Z", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "battery_v": 3.9, "leaf_wetness": null, "soil_temp_c": null }
  ]
}
```

## القواعد

1. الـ core الثلاثة (temperature, humidity, soil moisture) والـ optional (battery, leaf wetness, soil temp) كلهم nullable. الـ sensor اللي فشل في قراءة مبيمنعش الباقي (CAP-IOT-02).
2. `readings` مصفوفة عشان الـ node يبعت batch أو قراءة واحدة. الـ cadence كل 5 لـ 15 دقيقة (OQ-6).
3. `recorded_at` اختياري. لو الـ node مفيهوش ساعة، الـ Backend بيستخدم وقت الاستلام.
4. القراءة المكررة (نفس `node_id` و`recorded_at`) بتتعدّ duplicate ومبتتخزنش تاني.
5. الـ Backend بيحدّث `last_seen_at` عشان حالة online/offline (FR-MON-02). العتبة لازم تبقى أكبر من 15 دقيقة، والقيمة TBD.
6. اللي بيحصل لو الـ node مقدرش يبعت (buffer ولا لأ): قرار الـ Embedded track.
7. الـ sensors مستقلة تماماً عن الصور (OQ-3): مفيش ربط بين أي reading وأي detection. القراءات بتتخزن وبتتقرا كـ stream لوحدها.
8. الكاميرا event-driven، والـ sensors periodic.
9. الـ sensor-derived risk ratio اللي الـ PRD بيطلبه (OQ-03) لسه TBD-RISK-01: مفيش معادلة ولا thresholds، ومفيش حقل في الـ API ولا في الـ dashboard لسه.

## الـ TBDs المفتوحة

نوع الاتصال الشبكي للـ node (مش محدد في الـ PRD)، عتبة offline، الـ buffering على الـ node، والـ sensor-derived risk ratio (TBD-RISK-01).

## الـ ADRs المرتبطة

ADR-006 (القرار)، ADR-002 (الاقتراح الأصلي).
