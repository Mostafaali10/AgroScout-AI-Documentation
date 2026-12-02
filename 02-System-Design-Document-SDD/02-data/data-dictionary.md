# Data Dictionary
Status: Draft    Owner: Backend + Flutter    Version: 0.4
Updated: 2026-12-03 (حذف detection_reviews من v1، و`hardware_id` في sensor_nodes لربط الـ QR)
PRD refs: انظر عمود PRD لكل جدول

## الغرض

الأعمدة والأنواع لكل جدول في D3. الأنواع منطقية ومكتوبة بأسماء PostgreSQL (ADR-001). كل `id` من نوع uuid. كل الأوقات UTC.

## قواعد عامة

- الأسماء `snake_case` وجمع. نفس الأسماء في `openapi.yaml` وفي `02-data/erd.md`.
- `created_at` بيتحط من الـ Backend.
- الـ enums مخزّنة كـ text مع CHECK constraint (القيم في عمود الملاحظات).

## users

حساب المستخدم. الـ Backend FastAPI (ADR-005). لو الفريق اختار Supabase Auth لاحقاً أو Firebase Auth كـ fallback (ADR-007)، الجدول ده بيتراجع.

PRD: FR-SETT-01/04, FR-FRM-01/04, FR-AUTH-01..08

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| email | text | no | UK |  |
| password_hash | text | no |  | hash بطيء وبـ salt. الخوارزمية يحددها الـ Backend owner |
| full_name | text | no |  |  |
| phone | text | yes |  |  |
| preferred_language | text | yes |  | ar أو en (NFR-USE-01) |
| token_version | int | no |  | بيزيد عند logout عشان يبطّل الـ tokens القديمة (FR-SETT-04). بيزيد كمان عند reset الـ password |
| password_reset_token_hash | text | yes |  | hash لـ token الـ reset. `null` = مفيش طلب مفتوح. طلب جديد بيكتب فوق القديم (2026-12-02) |
| password_reset_expires_at | timestamptz | yes |  | صلاحية الـ token. `null` معاه لازم يكون `password_reset_token_hash` كمان `null`. المدة TBD (~30 دقيقة) |
| email_verification_token_hash | text | yes |  | hash توكن تأكيد الإيميل (FR-AUTH-05). `null` = مفيش تنبيه مفتوح. تنبيه جديد بيكتب فوق القديم |
| email_verification_expires_at | timestamptz | yes |  | صلاحية توكن التأكيد. المدة TBD (المقترح: 24 ساعة، أطول من الـ reset عشان الإيميل مش مستعجل) |
| email_verified_at | timestamptz | yes | وقت تأكيد الإيميل (FR-AUTH-05). `null` = لسه متأكدش. **مش شرط دخول**: الدخول وكل العمليات شغالة من غيره، والـ App بيوري بانر غير معطّل بس |
| active_farm_id | uuid | yes | FK | farms.id. المزرعة النشطة (FR-FRM-04). `null` = معندوش مزرعة نشطة أو معندوش عضوية خالص. `ON DELETE SET NULL` عشان مسح مزرعة ميكسرش المستخدم |
| created_at | timestamptz | no |  |  |

## farms

مزرعة. الوحدة الأساسية لعزل البيانات (FR-FRM-03).

PRD: FR-FRM-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| name | text | no |  |  |
| location_label | text | yes |  | وصف نصي للمكان |
| created_by | uuid | no | FK | users.id |
| created_at | timestamptz | no |  |  |

## farm_members

عضوية المستخدم في المزرعة ودوره فيها. المفتاح الأساسي مركّب (farm_id, user_id).

PRD: §4 F19 (Proposed), FR-FRM-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| farm_id | uuid | no | PK, FK | farms.id |
| user_id | uuid | no | PK, FK | users.id |
| role | text | no |  | owner / farm_manager / agronomist / worker |
| created_at | timestamptz | no |  |  |

## fields

قطعة أرض (parcel) جوه مزرعة.

PRD: FR-FRM-02, FR-MAP-01

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| name | text | no |  |  |
| crop | text | yes |  | نص حر. الـ taxonomy لسه TBD (OQ-4) |
| area_ha | real | yes |  |  |
| boundary | jsonb | yes |  | GeoJSON Polygon لرسم الحدود (FR-MAP-01). من غير PostGIS في v1 |
| created_at | timestamptz | no |  |  |

## missions

مهمة فحص. مفيش أي حقل بيتحكم في طيران درون (FR-MSN-04).

PRD: FR-MSN-01..04

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| field_id | uuid | yes | FK | fields.id. null = المزرعة كلها أو إحداثيات |
| title | text | no |  |  |
| description | text | yes |  |  |
| target_area | jsonb | yes |  | GeoJSON Point أو Polygon لإحداثيات أو sub-area (FR-MSN-01) |
| status | text | no |  | pending / in_progress / completed (FR-MSN-03) |
| assigned_to | uuid | yes | FK | users.id |
| created_by | uuid | no | FK | users.id |
| due_at | timestamptz | yes |  |  |
| created_at | timestamptz | no |  |  |
| completed_at | timestamptz | yes |  |  |

## mission_tasks

عناصر الـ checklist جوه الـ mission.

PRD: FR-MSN-02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| mission_id | uuid | no | FK | missions.id |
| title | text | no |  |  |
| position | int | no |  | ترتيب العرض |
| is_done | bool | no |  |  |
| done_by | uuid | yes | FK | users.id |
| done_at | timestamptz | yes |  |  |

## detections

سجل فحص واحد = صورة واحدة + نتيجتها. الجدول المركزي في النظام.

PRD: FR-CAM-01..03, FR-SYNC-03/04, FR-HIST-01..03, CAP-AI-02..04, NFR-REL-02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| client_uuid | uuid | no | UK | بيتولد في الـ App. unique index = idempotency (NFR-REL-02) |
| field_id | uuid | no | FK | fields.id |
| mission_id | uuid | yes | FK | missions.id |
| submitted_by | uuid | no | FK | users.id |
| source | text | no |  | phone / drone_file. `phone` هو الأساسي (OQ-1). `drone_file` محجوز ومسار الدرون TBD |
| image_key | text | no |  | مفتاح الصورة في Object Store، مشتق من client_uuid |
| captured_at | timestamptz | no |  | وقت الالتقاط (مش الرفع) |
| lat | double | yes |  | nullable (FR-CAM-02) |
| lon | double | yes |  | nullable |
| status | text | no |  | processing / completed / failed. الحالتين pending_upload و uploading في الـ App بس |
| disease_label | text | yes |  | أعلى prediction. للفلترة والـ analytics |
| confidence | real | yes |  | confidence لأعلى prediction |
| predictions | jsonb | no |  | [{label, confidence, bbox}]. الافتراضي [] |
| model_version | text | yes |  |  |
| failure_code | text | yes |  | INFERENCE_FAILED أو غيره |
| disclaimer | text | yes |  | نص التنبيه القياسي (NFR-SAFE-01، FR-AGT-05). `CHECK (status <> 'completed' OR disclaimer IS NOT NULL)`: أي سجل `completed` لازم يكون معاه نص. بيبقى `null` وهو `processing` أو `failed`. الـ Backend هو اللي بيكتبه من ثابت واحد (`DISCLAIMER_TEXT`)، والـ App بيعرضه ولا بيحتفظ بنسخة منه |
| created_at | timestamptz | no |  | وقت وصول الطلب للـ Backend |
| completed_at | timestamptz | yes |  |  |

**مفيش جدول مراجعات في v1** (2026-12-03): مراجعة التشخيص (F-04) مؤجلة، فالـ `detection_reviews` اتشال من الـ contract ومن الداتا موديل. والقراءات القريبة اللي بتظهر في تفاصيل التشخيص (FR-HIST-01) مش عمود ومش جدول: بتتقرا وقت الطلب من `sensor_readings` بفلتر على الحقل والوقت، ومفيش أي ربط مخزّن بين قراءة وتشخيص (ADR-006).

## sensor_nodes

ESP32 Node مسجّل على field.

PRD: FR-MON-02, FR-MON-06, CAP-IOT-01/02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| field_id | uuid | no | FK | fields.id |
| name | text | no |  |  |
| hardware_id | text | no | UK | الكود المطبوع على ملصق الـ QR على جسم العقدة (FR-MON-06). unique على مستوى النظام كله: نفس العقدة متتربطش مرتين، والتكرار بيرجع `409 NODE_ALREADY_PAIRED` |
| node_key_hash | text | no |  | hash لمفتاح الـ node (بيستخدمه في header الـ telemetry). المفتاح نفسه مش بيتخزّن |
| is_active | bool | no |  | `false` = الـ node مبطّل (key مش مقبول على `/telemetry`). `DELETE /fields/{field_id}/sensor-nodes/{node_id}` بيحطها `false` ومبيمسحش الصف ولا القراءات |
| last_seen_at | timestamptz | yes |  | آخر إرسال. منه بتتحسب حالة online/offline (العتبة TBD، لازم تبقى أكبر من 15 دقيقة) |
| last_battery_v | real | yes |  |  |
| created_at | timestamptz | no |  |  |

## sensor_readings

قراءة واحدة من node. الـ core الثلاثة nullable لأن الـ sensor ممكن يفشل في قراءة واحدة.

PRD: CAP-IOT-01/02/04, FR-MON-01, FR-REP-03

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | bigint | no | PK |  |
| node_id | uuid | no | FK | sensor_nodes.id |
| recorded_at | timestamptz | no |  | الـ unique **مركّب**: `UNIQUE (node_id, recorded_at)`، مش على `recorded_at` لوحده. لو الـ node مبعتش وقت، الـ Backend بيستخدم received_at |
| received_at | timestamptz | no |  |  |
| temperature_c | real | yes |  | DHT22 |
| humidity_pct | real | yes |  | DHT22 |
| soil_moisture_pct | real | yes |  | capacitive probe. الـ calibration على الـ Embedded |
| battery_v | real | yes |  | اختياري |
| leaf_wetness | real | yes |  | اختياري |
| soil_temp_c | real | yes |  | DS18B20، اختياري |

## chat_messages

رسائل الـ chat مع الـ AI Agent. الـ conversation_id بيجمّع الرسائل من غير جدول منفصل.

PRD: FR-AGT-01..05, NFR-SAFE-01/02

| Column | Type | Null | Key | Notes |
| :-- | :-- | :-- | :-- | :-- |
| id | uuid | no | PK |  |
| farm_id | uuid | no | FK | farms.id |
| user_id | uuid | no | FK | users.id |
| conversation_id | uuid | no |  |  |
| role | text | no |  | user / assistant |
| content | text | no |  |  |
| disclaimer | text | yes |  | إجباري لو role = assistant (FR-AGT-05) |
| confidence | real | yes |  |  |
| sources | jsonb | yes |  | [{title, reference}] |
| detection_id | uuid | yes | FK | detections.id |
| created_at | timestamptz | no |  |  |

## Indexes المقترحة

| Table | Index | ليه |
| :-- | :-- | :-- |
| detections | UNIQUE (client_uuid) | NFR-REL-02 |
| detections | (field_id, captured_at DESC) | History وMap وReports (FR-HIST-02) |
| detections | (status) | إيجاد العناصر `processing` و`failed` |
| detections | (field_id, disease_label) | analytics (FR-ANL-02) |
| sensor_readings | UNIQUE (node_id, recorded_at) | منع تكرار القراءة |
| sensor_readings | (node_id, recorded_at DESC) | آخر قراءة وفترات زمنية |
| sensor_readings | (recorded_at) + join على sensor_nodes.field_id | القراءات القريبة في تفاصيل التشخيص (FR-HIST-01): نافذة وقت على مستوى الحقل |
| sensor_nodes | UNIQUE (hardware_id) | ربط الـ QR: كود واحد لعقدة واحدة (FR-MON-06) |
| farm_members | PK (farm_id, user_id) + INDEX (user_id) | فحص الصلاحية وقائمة مزارع المستخدم |
| chat_messages | (conversation_id, created_at) | الـ history بتاع الـ chat |
| chat_messages | (farm_id, user_id, conversation_id) | قايمة الـ conversations بتاعة المستخدم في المزرعة (`GET /farms/{id}/chat/conversations`) |

## الـ TBDs المفتوحة

- taxonomy الأمراض والمحاصيل (OQ-4). فترة الاحتفاظ بقراءات الـ sensors (مش في الـ PRD). حذف الحساب وإزالة البيانات (مش في الـ PRD). الـ sensor-derived risk ratio (TBD-RISK-01): مفيش عمود ليه، ومش هيتضاف قبل ما التصميم يتحدد.

## الـ ADRs المرتبطة

ADR-001, ADR-003.
