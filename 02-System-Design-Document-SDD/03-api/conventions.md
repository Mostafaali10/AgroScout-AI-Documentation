# API Conventions
Status: Draft    Owner: Backend    Version: 0.3
Updated: 2026-12-02 (قيم `x-roles`، إزالة `x-status`، ثم جولة مطابقة الـ PRD: active farm وإعادة الإرسال على إنشاء المزرعة)
PRD refs: NFR-REL-02, NFR-REL-03, NFR-USE-01, FR-FRM-03, FR-HIST-02

## الغرض

القواعد اللي كل endpoint في `openapi.yaml` ماشي عليها، عشان Flutter يعمل mock ويكتب الـ client مرة واحدة.

## القواعد

| الموضوع | القاعدة |
| :-- | :-- |
| Base path | `/api/v1`. الـ version في الـ path. أي تغيير بيكسر الـ consumer = `/api/v2` |
| Transport | HTTPS. JSON (`application/json`) إلا في رفع الصور (`multipart/form-data`) وتحميل الصور (image/jpeg) والتقارير (`application/pdf`) |
| Naming | `snake_case` في الـ JSON وفي الـ query params |
| IDs | uuid. الـ App بيولّد `client_uuid` للـ detections بس |
| الوقت | ISO-8601 بـ UTC (`2026-12-01T09:30:12Z`). الـ App بيحوّل للتوقيت المحلي في العرض |
| الإحداثيات | `lat` و`lon` أرقام عشرية (WGS84). nullable لما مفيش GPS (FR-CAM-02) |
| bbox | `[x_min, y_min, x_max, y_max]` من 0 لـ 1 (نسبة من أبعاد الصورة) |
| Auth | `Authorization: Bearer <access_token>`. الـ ESP32 Node بيستخدم `X-Node-Key`. التفاصيل في `06-cross-cutting/auth-and-roles.md` |
| عزل البيانات | أي resource تابع لمزرعة بيتفحص بعضوية المستخدم. لو مش عضو: `404` (مش `403`) عشان وجود الـ resource ميتسربش (FR-FRM-03) |
| Pagination | cursor-based في الـ lists الكبيرة (`limit` + `cursor` ← `next_cursor`). الـ lists الصغيرة (farms, fields, members) بترجّع `items` كلها |
| Filtering | query params. الـ History: `field_id`, `status`, `disease_label`, `from`, `to`, `min_confidence` (FR-HIST-02) |
| Idempotency | `POST /fields/{field_id}/detections` idempotent بـ `client_uuid`. `PUT /farms/active` idempotent بطبيعته (نفس الـ `farm_id` مرتين = نفس الحالة). `POST /farms` **مش** idempotent ومفيش عليه retry تلقائي: اقرا `GET /farms` قبل أي إعادة إرسال (FR-FRM-06). التفاصيل في `contracts/I1-image-ingestion.md` و`errors.md` |
| Status codes | `200` ok، `201` اتعمل، `202` اتقبل ولسه بيتعالج، `204` من غير body، والأخطاء في `errors.md` |
| الحقول اللي مالهاش معنى قبل نهاية العملية | بترجع `null` صريح ومبتختفيش. مثال: `detections.disclaimer` بيبقى `null` وهو `processing`، وبقى نص غير فاضي لما `status = completed` |
| Localization | الـ API مبيرجّعش نصوص مترجمة. بيرجّع codes (`error.code`, `disease_label`, `status`) والـ App بيترجم (NFR-USE-01). الاستثناء: رد الـ AI Agent و`disclaimer` |
| Null vs absent | الحقل nullable بيرجع `null`. مفيش حقول بتختفي |
| Rate limiting | TBD (مش في الـ PRD) |
| الحد الأقصى لحجم الصورة | TBD |
| الـ openapi والـ FastAPI | الـ `openapi.yaml` هو العقد اللي الـ FastAPI المفروض ينفّذه (OQ-5، ADR-005). من هنا ورايح FastAPI يولّده من الكود، وأي فرق بين المتولّد وملف الـ SDD يعدّي على الـ consumers قبل الدمج |
| `x-` extensions | في openapi: `x-roles` (إيه المطلوب للـ operation: `public` أو `authenticated` أو أدوار مزرعة)، `x-prd` (الـ requirements)، `x-integration` (I-number). **مفيش `x-status`**: كل الـ endpoints الحالية محسومة؛ الـ TBDs بتتكتب كـ تعليق `# TBD-…` جوه الملف وفي قسم الـ TBDs في كل مستند. لو endpoint جديد دخل وهو TBD، يتكتب `x-status: TBD` من يومها |
| `x-roles` | `public` = مفيش token. `authenticated` = أي مستخدم داخل بدون شرط عضوية. أسماء الأدوار = عضوية في المزرعة + الدور. التفاصيل والترتيب في `06-cross-cutting/auth-and-roles.md` |

## الـ status values

| القيمة | بيعيش فين | معناها |
| :-- | :-- | :-- |
| `pending_upload` | App بس | محفوظ Local وبينتظر شبكة أو دوره |
| `uploading` | App بس | الرفع شغال |
| `processing` | Backend + App | الـ Backend استلم، والـ AI Service بيحلل |
| `completed` | Backend + App | النتيجة متخزنة وجاهزة |
| `failed` | Backend + App | في خطأ ومحتاج retry |

## Mock لـ Flutter

الـ `openapi.yaml` فيه schemas لكل response. أي أداة mock بتقرا OpenAPI 3.0 تقدر تشغّله. أمثلة الـ JSON الكاملة للنجاح والخطأ في ملفات `01-integration/contracts/`.

## الـ TBDs المفتوحة

- حد الـ rate limiting، حجم الصورة الأقصى، صيغ الصور المدعومة.
- فترة الـ polling لنتيجة الـ detection (I2). طريقة التسليم نفسها اتحسمت: polling (ADR-006).
- الـ host الفعلي (`servers` في openapi لسه placeholder).
- هل `POST /farms` محتاج idempotency key. سلوك الـ App اتحسم (2026-12-02، FR-FRM-06): مفيش retry تلقائي، وقراءة `GET /farms` قبل أي إعادة إرسال. الـ idempotency key نفسه لسه TBD ومش مطلوب في v1.

## الـ ADRs المرتبطة

ADR-001 (الـ stack)، ADR-002 (telemetry endpoint).
