# D2: Overview (Containers)
Status: Draft    Owner: Backend lead + ممثل كل track    Version: 0.3
PRD refs: `01-Product-Overview/system-flow.md`, `02-Scope/constraints-and-assumptions.md`, CAP-AI-01, NFR-REL-01, OQ-1..OQ-7. Updated 2026-12-01، و2026-12-03 (الكاميرا والـ Local DB جوه صندوق الـ App)

## السؤال اللي الرسمة بتجاوب عليه

إيه الأجزاء الكبيرة في النظام، ومين بيكلم مين؟

```mermaid
flowchart LR
  user(["Field User<br/>Owner / Manager / Agronomist / Worker"]):::other

  subgraph APPBOX["App (Flutter)"]
    direction TB
    app["App<br/>Flutter"]:::flutter
    localdb[("Local DB<br/>SQLite")]:::flutter
    cam["Field Camera<br/>phone camera, primary"]:::flutter
    cam -->|"I6"| app
    app --> localdb
  end

  backend["Backend<br/>FastAPI + background worker"]:::backend
  db[("Database<br/>PostgreSQL, ADR-001")]:::backend
  store[("Object Store<br/>images")]:::backend
  ai["AI Service<br/>image to class + bbox"]:::ai
  agent["AI Agent<br/>chat advisor"]:::ai
  esp["ESP32 Node"]:::embedded
  drone["Drone image files"]:::other
  maps["Map Provider"]:::other

  user --> app
  app -->|I1| backend
  backend -->|I2| app
  app -->|I9| backend
  backend -->|I10| app
  backend -->|I4| ai
  backend <-->|I5| agent
  backend --> db
  backend --> store
  esp -->|I3| backend
  drone -.->|I7| app
  app -->|I8| maps

  classDef flutter fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef backend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef ai fill:#FFE8CC,stroke:#E07B00,color:#5A2E00
  classDef embedded fill:#EBDDF7,stroke:#7B3FB5,color:#34144F
  classDef other fill:#EEEEEE,stroke:#777777,color:#222222
```

**Legend**: خط متصل = Confirmed في الـ PRD أو Resolved بقرار 2026-12-01. خط متقطع = TBD (I7 بس). Flutter أزرق (ومنه الكاميرا والـ Local DB، الاتنين جوه صندوق الـ App)، Backend أخضر، AI برتقالي، Embedded بنفسجي، رمادي = أشخاص وأنظمة خارجية. الرقم على السهم هو الـ Integration ID، والتفاصيل في الجدول تحت (مش على السهم). الأسهم اللي بدون رقم جوه نفس الـ track.

PRD refs: `system-flow.md`, `constraints-and-assumptions.md`. Owner: Backend lead. عدد العناصر: 12 (منهم الكاميرا والـ Local DB جوه صندوق الـ App). الحد الأقصى لأي رسمة 12 عنصر — `06-cross-cutting/deployment.md`.

## الـ Containers

| الاسم | الـ track | المسؤولية | ملاحظة |
| :-- | :-- | :-- | :-- |
| App | Flutter | UI، التقاط الصور، Sync Queue، عرض النتائج والخريطة | Clean Architecture وBLoC (NFR-ARCH-01/02) |
| Local DB | Flutter | بيخزّن الصور وmetadata وحالة كل عنصر قبل أي إرسال (NFR-REL-01) | SQLite (drift أو sqflite). مش Hive (ADR-007) |
| Backend | Backend | الـ API، auth، ingestion، بيستدعي AI Service وAI Agent، استقبال الـ telemetry وتخزينها كـ stream مستقل عن الصور، تجميع analytics، توليد PDF | FastAPI (ADR-005). الشكل modular monolith لسه مقترح (ADR-001). الـ background worker جواه |
| Database | Backend | مصدر الحقيقة للـ farms والـ detections والـ readings | PostgreSQL مقترح (ADR-001) |
| Object Store | Backend | ملفات الصور | المزوّد TBD |
| AI Service | AI | image ← label + confidence + bbox | server-side بس (ADR-003). الموديل TBD |
| AI Agent | AI | chat advisor مع disclaimer إجباري | الـ LLM / RAG في ADR-009 (Proposed، خيارات مجانية)، والقرار النهائي ملك AI track |
| ESP32 Node | Embedded | بيقرا sensors وبيبعت readings | C++/Arduino (NFR-ARCH-03) |
| Field Camera | Flutter + Backend | كاميرا الموبايل هي الأساسية (جزء من الـ App، ومرسومة جوه صندوق الـ App). الـ model source-agnostic | Resolved (OQ-1، ADR-008). مسار الدرون TBD |
| Drone image files | خارجي | صور الدرون | TBD (OQ-2). محتاج مصدر GPS خاص بيه (EXIF أو telemetry log) |
| Map Provider | خارجي | tiles | OpenStreetMap عن طريق `flutter_map` (OQ-7، ADR-007) |

## جدول الـ Integration

| ID | From | To | Protocol | Payload | Owner | Status |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| I1 | App (Sync Queue) | Backend (Image Ingestion API) | REST/HTTPS | صورة + GPS + timestamp + client UUID | Flutter | Confirmed (موبايل). الدرون: TBD (I7) |
| I2 | Backend | App | REST polling | الحالة + النتيجة + map markers | Backend | Confirmed (المحتوى) / Resolved (polling) |
| I3 | ESP32 Node | Backend (Telemetry API) | HTTP REST POST كل 5 لـ 15 دقيقة | temperature, humidity, soil moisture (+ اختياري) | Embedded | Resolved (OQ-6) |
| I4 | Backend (worker) | AI Service | داخلي (TBD) | صورة ← label + confidence + bbox | AI | Confirmed (الموديل TBD) |
| I5 | Backend | AI Agent | داخلي (TBD) | سؤال + سياق المزرعة ← رد + disclaimer | AI | Confirmed |
| I6 | Field Camera (كاميرا الموبايل) | Backend (عن طريق App، نفس I1) | REST/HTTPS | صور + location لحظة الالتقاط | Flutter + Backend | Resolved (OQ-1) |
| I7 | Drone image files | App أو Backend | TBD | صور (+ GPS خاص بالدرون من EXIF أو log) | Backend / Flutter | TBD |
| I8 | App | Map Provider | `flutter_map` + OSM tiles | map tiles | Flutter | Resolved (OQ-7) |
| I9 | App | Backend | REST/HTTPS | auth, farms/fields, missions, history, analytics, chat | Backend | Confirmed |
| I10 | Backend | App (Reports) | REST (ملف) | PDF | Backend | Confirmed |

الـ I6 في الرسمة: الكاميرا جوه صندوق الـ App، والسهم بينها وبين الـ App، والـ App بيرفع بـ I1. يعني الـ I6 بيخلص عند الـ App والباقي I1 — نفس المسار اللي في `contracts/I6-field-camera.md` (App ← Backend ← App).

الجدول الكامل (PRD refs، الـ ADR المرتبط، ملف الـ contract) في `01-integration/integration-table.md`.

## الـ TBDs المفتوحة

اللي لسه TBD في عمود Status فوق: I7 (الدرون). OQ-4 وOQ-8 مفتوحين. اللي Resolved جاي من قرارات 2026-12-01، والـ ADRs المقابلة لسه Proposed.

## الـ ADRs المرتبطة

ADR-001 (Backend)، ADR-002 (الدرون)، ADR-003 (AI inference)، ADR-004 (map + local DB، اتحسم في ADR-007)، ADR-005 (FastAPI)، ADR-006 (telemetry وpolling)، ADR-007 (Flutter stack)، ADR-008 (الكاميرا)، ADR-009 (الـ AI Agent).
