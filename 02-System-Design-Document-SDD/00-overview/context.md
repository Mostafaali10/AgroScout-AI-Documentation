# D1: System Context
Status: Draft    Owner: Backend lead (الكل بيراجع)    Version: 0.2
Updated 2026-12-03 (الكاميرا بقت جوه صندوق الـ App)
PRD refs: `01-Product-Overview/system-flow.md`, `03-Users-and-Roles/user-roles.md`, OQ-1, OQ-2, OQ-6, OQ-7

## السؤال اللي الرسمة بتجاوب عليه

مين بيستخدم AgroScout AI، وإيه اللي برّاه وبيكلمه؟

```mermaid
flowchart LR
  owner(["Farm Owner"]):::other
  manager(["Farm Manager"]):::other
  agro(["Agronomist"]):::other
  worker(["Worker"]):::other
  esp["ESP32 Node<br/>temp, humidity, soil moisture"]:::embedded
  drone["Drone<br/>image files"]:::other
  maps["Map Provider"]:::other

  subgraph SYS["AgroScout AI"]
    direction TB
    subgraph APP["App (Flutter)"]
      cam["Field Camera<br/>phone camera, primary"]:::flutter
    end
    core["Backend + AI Service + AI Agent"]:::backend
    cam -->|"I6 (via App, then I1)"| core
  end

  owner --- APP
  manager --- APP
  agro --- APP
  worker --- APP
  esp -->|"I3"| core
  drone -.->|"I7 (TBD)"| core
  SYS -->|"I8"| maps

  classDef flutter fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef backend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef ai fill:#FFE8CC,stroke:#E07B00,color:#5A2E00
  classDef embedded fill:#EBDDF7,stroke:#7B3FB5,color:#34144F
  classDef other fill:#EEEEEE,stroke:#777777,color:#222222
```

**Legend**: خط متصل = موجود في الـ PRD (Confirmed) أو Resolved بقرار 2026-12-01. خط متقطع = TBD (I7 بس). Flutter = أزرق (ومنه الكاميرا، لأنها جوه الـ App)، Backend = أخضر، AI = برتقالي، Embedded = بنفسجي، رمادي = أشخاص وأنظمة خارجية. الصندوق "AgroScout AI" هو الحدود، وجواه صندوق الـ App (وفيه الكاميرا) وBackend + AI Service + AI Agent. عدد العناصر: 7 برّه الحدود + 3 جوه (صندوق الـ App والكاميرا والـ core).

PRD refs: `system-flow.md`, `user-roles.md`, `product-scope.md`. Owner: Backend lead.

## الـ Actors

الأدوار الأربعة من §4 F19 (حالتها Proposed في الـ PRD). تفاصيل الصلاحيات في `06-cross-cutting/auth-and-roles.md`.

| Actor | بيعمل إيه | Status |
| :-- | :-- | :-- |
| Farm Owner | إدارة كاملة للمزارع والحسابات والأدوار (مراجعة التشخيص مش في v1، 2026-12-03) | Proposed (F19) |
| Farm Manager | إعداد المزارع والـ fields والـ sensors وإدارة الـ missions | Proposed (F19) |
| Agronomist | إنشاء missions، والتقارير، وقراءة التشخيصات (مراجعة التشخيص مش في v1، 2026-12-03) | Proposed (F19) |
| Worker | تصوير ورفع الصور، وتنفيذ checklist الـ mission | Proposed (F19) |

## الأنظمة والأجهزة اللي برّه الحدود

| الاسم | علاقته بالنظام | Integration | Status |
| :-- | :-- | :-- | :-- |
| ESP32 Node | بيبعت temperature وhumidity وsoil moisture (+ اختياري) كل 5 لـ 15 دقيقة بـ HTTP REST POST | I3 | Resolved (OQ-6) |
| Drone | بيطلّع صور. مسارها ومصدر الـ GPS بتاعها TBD. مفيش تحكم في الطيران | I7 | TBD (OQ-2) |
| Map Provider | tiles للخريطة (OpenStreetMap عن طريق `flutter_map`) | I8 | Resolved (OQ-7) |

**Field Camera مش في الجدول ده:** كاميرا الموبايل جزء من الـ App (OQ-1، ADR-008)، فمرسومة جوه صندوق الـ App جوه حدود النظام، بلون Flutter. الـ I6 بيمشي منها للـ App، والـ App بيرفع للـ Backend بـ I1 — نفس المسار اللي في `01-integration/contracts/I6-field-camera.md`. الـ Weather forecast (FR-DASH-06) مقترح ومشروط في الـ PRD فمش في الرسمة.

## الـ TBDs المفتوحة

OQ-2 (مسار الدرون ومصدر الـ GPS بتاعه). OQ-1 وOQ-6 وOQ-7 اتحسموا في 2026-12-01 (ADR-006، 007، 008 لسه Proposed).

## الـ ADRs المرتبطة

ADR-006 (telemetry)، ADR-007 (map provider)، ADR-008 (الكاميرا)، ADR-002 (الدرون).
