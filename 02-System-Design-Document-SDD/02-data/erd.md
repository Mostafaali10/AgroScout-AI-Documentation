# D3: ERD
Status: Draft    Owner: Backend + Flutter    Version: 0.5
Updated: 2026-12-03 (حذف detection_reviews من v1، و`hardware_id` في sensor_nodes لربط الـ QR، وألوان الرسمة)
PRD refs: FR-FRM-01..04, FR-CAM-02, FR-SYNC-03/04, FR-MSN-01..03, FR-MON-01/02, CAP-IOT-01/02, FR-AGT-04/05, NFR-REL-02, NFR-SAFE-01

## السؤال اللي الرسمة بتجاوب عليه

شكل الداتا المشترك وإزاي الجداول مربوطة. كل FR له جدول أو حقل أو endpoint بيغطيه، والمصفوفة الكاملة في `08-traceability/matrix.md` (الجدول تحت ملخص سريع).

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#DDF3E1','primaryBorderColor':'#2E8B3E','primaryTextColor':'#123D1A','lineColor':'#2E8B3E','tertiaryColor':'#F4FBF5'}}}%%
erDiagram
  users ||--o{ farm_members : has
  farms ||--o{ farm_members : has
  farms ||--o{ fields : contains
  farms ||--o{ missions : plans
  missions ||--o{ mission_tasks : has
  missions |o--o{ detections : collects
  fields ||--o{ detections : has
  fields ||--o{ sensor_nodes : has
  sensor_nodes ||--o{ sensor_readings : sends
  users ||--o{ chat_messages : writes
  farms ||--o{ chat_messages : scopes
  users {
    uuid id PK
    text email UK
    text full_name
    timestamptz email_verified_at
    uuid active_farm_id FK
  }
  farms {
    uuid id PK
    text name
  }
  farm_members {
    uuid farm_id PK, FK
    uuid user_id PK, FK
    text role
  }
  fields {
    uuid id PK
    uuid farm_id FK
    text name
  }
  missions {
    uuid id PK
    uuid farm_id FK
    text title
    text status
  }
  mission_tasks {
    uuid id PK
    uuid mission_id FK
    text title
    bool is_done
  }
  detections {
    uuid id PK
    uuid client_uuid UK
    uuid field_id FK
    uuid mission_id FK
    timestamptz captured_at
    double lat
    double lon
    text status
    text disease_label
    real confidence
    text disclaimer
  }
  sensor_nodes {
    uuid id PK
    uuid field_id FK
    text name
    text hardware_id UK
  }
  sensor_readings {
    bigint id PK
    uuid node_id FK
    timestamptz recorded_at
    real temperature_c
    real humidity_pct
    real soil_moisture_pct
  }
  chat_messages {
    uuid id PK
    uuid farm_id FK
    uuid user_id FK
    uuid conversation_id
  }
```

**Legend**: PK = primary key، FK = foreign key، UK = unique. اللون: أخضر = الداتا (نفس لون الـ Backend في باقي الرسمات). الرسمة بتعرض الأعمدة المهمة بس والباقي في `data-dictionary.md`. الـ FKs الاختيارية اللي مش مرسومة كخط: `missions.field_id`, `missions.assigned_to`, `chat_messages.detection_id`, `users.active_farm_id`, `*.created_by/submitted_by/done_by` (كلهم بيشاوروا على `users` أو `farms` أو الجدول المذكور). عدد الجداول: 10 (الحد الأقصى 12).

PRD refs: فوق. Owner: Backend.

## قرارات الشكل

- **`detections.client_uuid` unique**: ده اللي بيحقق NFR-REL-02. نفس الـ payload 5 مرات = صف واحد.
- **`detections.status`** بيخزّن 3 حالات بس (`processing`, `completed`, `failed`). `pending_upload` و`uploading` موجودين في الـ App بس لأن الـ Backend مفيش عنده سجل قبل الوصول (D8).
- **`predictions` كـ jsonb** عشان الموديل ممكن يرجّع أكتر من bbox. `disease_label` و`confidence` بيتنسخوا من أعلى prediction عشان الفلترة والـ analytics.
- **`detections.disclaimer`** (2026-12-02): النص القياسي للتنبيه بيتخزن مع كل سجل `completed` (NFR-SAFE-01). السبب إن الـ PRD بيطلب التنبيه على **شاشة تفاصيل التشخيص** كمان مش الشات بس. لو النص كان في الـ App بس، كل شاشة كانت هتنساه؛ ولو كان في الشات بس، الـ detection مالوش نص يظهر. القيد `CHECK (status <> 'completed' OR disclaimer IS NOT NULL)` بيمنع سجل مكتمل من غير تنبيه. التفاصيل في `02-data/data-dictionary.md` وفي `04-flows/D4-image-to-result.md`.
- **مفيش جدول analytics**. FR-ANL-01..04 بتتحسب من `detections` وقت الطلب (GROUP BY على اليوم/الأسبوع/المرض/الـ field).
- **مفيش PostGIS ولا geometry types**. `lat/lon` أرقام عادية و`boundary` GeoJSON في jsonb. ده بسيط وكفاية للـ MVP. (البلاي بوك اقترح PostGIS في OQ-5، لكن ADR-001 مبيحتاجوش في v1.)
- **عزل الـ farms (FR-FRM-03)**: `detections` و`sensor_nodes` مربوطين بـ `field_id`، والـ field بـ `farm_id`. كل query لازم تعدي على `farm_members` للمستخدم.
- **الـ sensors مستقلة عن الصور (OQ-3)**: اتحسم (2026-12-01، ADR-006). مفيش أي عمود ولا علاقة بتربط `sensor_readings` بأي detection أو بنتيجة الـ AI. القراءة بتتخزن كسجل لوحدها وبتتقرا كـ stream لوحدها بالـ `node_id` والوقت. **ماتضيفش عمود ربط.** القراءات القريبة اللي بتظهر في تفاصيل التشخيص (FR-HIST-01، 2026-12-03) بتتقرا بنفس الطريقة: استعلام على الحقل والوقت (`sensor_nodes.field_id` + `sensor_readings.recorded_at`)، مش عمود ربط.
- **مفيش `detection_reviews` في v1** (2026-12-03): مراجعة التشخيص (F-04) مؤجلة، فالجدول اتشال من الـ ERD ومن الـ data dictionary. رجوعه في إصدار تاني بياخد endpoint و`AC` كمان، مش جدول لوحده.
- **`sensor_readings` unique مركّب**: القيد `UNIQUE (node_id, recorded_at)` مش `UNIQUE (recorded_at)`. `recorded_at` لوحده مش unique، عشان node تاني يبقى قادر يبعت نفس التوقيت.

## تغطية الـ FRs

| FR / NFR | الجدول / الحقل |
| :-- | :-- |
| FR-FRM-01..03 | `farms`, `farm_members`, `fields` |
| FR-FRM-04 | `users.active_farm_id` + `GET/PUT /farms/active` (اتحسم 2026-12-02: الـ Backend هو مصدر الحقيقة، كان في الـ App بس) |
| FR-FRM-05 | `farm_members` (إضافة مباشرة من الـ Owner، مفيش دعوة ولا قبول ولا كود) |
| FR-FRM-06 | مفيش عمود. قاعدة على الـ App: مفيش retry تلقائي على `POST /farms` (مفيش idempotency key) |
| FR-AUTH-01..08 | `users.email_verified_at`, `users.token_version`, `users.password_reset_*`, `users.active_farm_id` |
| FR-CAM-01/02 | `detections.image_key`, `captured_at`, `lat`, `lon` |
| FR-SYNC-03, NFR-REL-03 | `detections.status` + D8 |
| FR-SYNC-04, NFR-REL-02 | `detections.client_uuid` UK |
| FR-MSN-01..03 | `missions`, `mission_tasks` |
| FR-MON-01/02, FR-MON-06, CAP-IOT-01/02 | `sensor_nodes` (`hardware_id` هو الربط بالـ QR)، `sensor_readings` |
| FR-HIST-01..03, CAP-AI-04 | `detections` + indexes، والقراءات القريبة استعلام وقت الطلب على `sensor_readings` (مفيش عمود) |
| FR-ANL-01..04 | استعلامات على `detections` |
| FR-AGT-04/05, NFR-SAFE-01 | `chat_messages.disclaimer` + `detections.disclaimer` (شاشة تفاصيل التشخيص وشاشة الشات) |
| FR-REP-01..05 | بتتولّد من `detections` و`sensor_readings`. مفيش جدول |
| §4 F19 (Proposed) | `farm_members.role` |
| FR-SETT-01/04 | `users` |

## الـ TBDs المفتوحة

- OQ-3 اتقفل (الاستقلال: مفيش ربط بالصور). الـ sensor-derived risk ratio لسه TBD-RISK-01، ومفيش عمود ليه. OQ-4 (taxonomy: `disease_label` و`crop` نصوص حرة لحد ما يتقرر). OQ-5 اتقفل (FastAPI).

## الـ ADRs المرتبطة

ADR-001 (Postgres)، ADR-003 (شكل `predictions`).
