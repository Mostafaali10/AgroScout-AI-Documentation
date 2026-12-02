# Scope and Drivers
Status: Draft    Owner: Backend lead (مع ممثل من كل track)    Version: 0.2
Updated: 2026-12-01 (قرارات OQ-1/2/3/5/6/7) و2026-12-02 (قرارات مراجعة الـ SDD، ثم قرارات مطابقة الـ PRD الجديد) و2026-12-03 (جولة إزالة المعطّلات، ثم جولة تأكيد الإيميل D-16) — تصحيح 2026-12-01: الـ sensors مستقلة عن تحليل الصور، واتشال أي ربط بين قراءة sensor وأي detection
PRD refs: FR-SYNC-01..05, FR-FRM-03, FR-CAM-02, CAP-AI-01, CAP-IOT-01/02/05, NFR-REL-01..03, NFR-SAFE-01/02, NFR-ARCH-01..03, NFR-PERF-01/02, NFR-USE-01, OQ-1..OQ-8

## الغرض

ده ملف المرحلة 0 من الـ playbook. بيجمع الـ requirements والـ TBDs اللي **فعلاً بتحرّك المعمارية** بس. مش بنكرر الـ PRD كله. أي requirement مش موجود هنا معناه إنه تفصيلة UI أو منطق جوه track واحد ومش بيأثر على الـ contracts.

المصدر الوحيد للحقيقة هو الـ PRD (فولدر `01-Product-Requirements-Document-PRD`). الفولدر ده بقى هو محتوى `02-System-Design-Document-SDD` في الـ repo (2026-12-02)، بعد ما الـ placeholder اللي كان فيه اتشال. الخريطة بين القديم والجديد في README.

## الحدود (جوه / برّه)

| جوه النظام (v1) | برّه النظام |
| :-- | :-- |
| App (Flutter) + Local DB | تحكم autonomous في الدرون و flight path (OQ-8، الـ PRD بيأكد إنه برّه) |
| Backend + Database + Object Store | تدريب الموديل نفسه (بيحصل برّه النظام، والـ AI Service بياخد الـ weights الجاهزة) |
| AI Service (image → class + bbox + confidence) | الـ Map Provider (خدمة خارجية) |
| AI Agent (chat advisor) | الدرون نفسه وتصويره (مسار صور الدرون TBD، OQ-2) |
| ESP32 Node firmware وبياناته | Weather forecast (FR-DASH-06 مقترح ومشروط، مش في الـ v1 baseline) |

## الـ Drivers اللي بتشكّل المعمارية

| ID | من الـ PRD | الـ driver | أثره على المعمارية | فين بيتغطى |
| :-- | :-- | :-- | :-- | :-- |
| DRV-01 | CAP-AI-01, FR-SYNC-05 | الـ inference بيحصل على الـ Backend بس، مفيش موديل على الموبايل | الـ App مبيعرضش تشخيص قبل ما الصورة تترفع وتتعالج. فيه AI Service ورا الـ Backend | D2, I4, ADR-003 |
| DRV-02 | NFR-REL-01, FR-SYNC-01 | كل صورة وmetadata تتكتب Local قبل أي إرسال | Local DB جوه الـ App، والـ Sync Queue بتقرا منه | D5, ADR-004 |
| DRV-03 | NFR-REL-02, FR-SYNC-04 | الرفع idempotent، 5 مرات = سجل واحد | `client_uuid` بيتولد في الـ App + unique index في `detections` + الـ Backend بيرجّع السجل الموجود | I1, D3, D5 |
| DRV-04 | NFR-REL-03, FR-SYNC-03 | خمس حالات ظاهرة لكل عنصر | state machine مشترك بين App وBackend. الـ Backend بيخزّن 3 حالات، والـ App بيضيف حالتين | D8, `detections.status` |
| DRV-05 | NFR-SAFE-01, NFR-SAFE-02, FR-AGT-05 | disclaimer إجباري على كل تشخيص ورد من الـ Agent | حقل `disclaimer` إجباري في I5، و`detections.disclaimer` لنتيجة التشخيص نفسها، والـ Backend بيتأكد من الاتنين قبل ما يرجّع أي رد | D7, I5, D4 |
| DRV-06 | FR-FRM-03, FR-FRM-01/02 | عزل كامل بين المزارع والـ fields | كل query فيها `farm_id` ومقيّدة بعضوية المستخدم في المزرعة (`farm_members`) | ERD, auth-and-roles |
| DRV-07 | §4 F19 (Proposed) | 4 أدوار: Owner / Farm Manager / Agronomist / Worker | جدول `farm_members.role` وفحص الصلاحية في الـ Backend | auth-and-roles |
| DRV-08 | FR-CAM-02, OQ-2 | GPS "لو متاح". الموبايل بيسجّل الـ location لحظة الالتقاط. الدرون محتاج مصدر GPS خاص بيه (EXIF أو telemetry log) ومسار صوره TBD | `lat` و`lon` nullable في API وفي الـ DB | I1, I6, D3 |
| DRV-09 | CAP-IOT-01/02 | 3 sensors أساسية + 3 اختيارية | الـ schema فيه حقول اختيارية nullable ومينفعش يكسر node بسيطة | I3 (ADR-002), D3 |
| DRV-10 | CAP-IOT-05, NFR-PERF-02, FR-MON-05 | اتحسم (2026-12-01): HTTP REST POST كل 5 لـ 15 دقيقة مع deep sleep، من غير MQTT | الـ payload بيقبل `readings[]` (واحد أو batch). الـ App بيعمل polling كل 10 لـ 15 ثانية | I3, ADR-006 |
| DRV-11 | CAP-AI-05, OQ-4 | الموديل والـ taxonomy TBD | الـ I4 بيرجّع `label` كـ string مفتوح و`model_version`. مفيش enum للأمراض في الـ API | ADR-003 |
| DRV-12 | CAP-AI-03 | bbox "لو الموديل بيدعمها" | `bbox` مسموح يبقى null في الـ contract | I4 |
| DRV-13 | NFR-ARCH-01/02 | Clean Architecture + BLoC في Flutter | الـ App internals (D9) ملك Flutter track. الـ SDD بيحدد الـ contracts بس | README (not written) |
| DRV-14 | NFR-ARCH-03 | firmware بـ C++/Arduino على ESP32 | الـ ESP32 Node بيتكلم HTTP client بسيط ومحتاج payload صغير | I3 |
| DRV-15 | NFR-USE-01 | عربي (RTL) وإنجليزي | الـ API بيرجّع codes (error code, label) مش نصوص مترجمة. الترجمة في الـ App | errors.md, conventions.md |
| DRV-16 | FR-REP-01..05 | PDF يتولّد on demand ويتشارك من الموبايل | الـ Backend بيولّد الـ PDF (I10) والـ App بيحفظه ويفتح share sheet | I10 |
| DRV-17 | FR-ANL-01..04 | analytics يومي/أسبوعي + أكتر الأمراض + مناطق متكررة | بتتحسب من جدول `detections` وقت الطلب، مفيش جدول analytics منفصل في v1 | openapi (analytics) |
| DRV-18 | Playbook §2 (قيد فريق، مش من الـ PRD) | Backend engineer واحد مبتدئ | أبسط شكل ممكن: monolith واحد، container واحد، Postgres واحد | ADR-001, deployment |

## الـ Open Questions من الـ PRD وحالتها في الـ SDD

الـ 8 قرارات المفتوحة في `02-Scope/open-questions.md`. في **2026-12-01** مصطفى حسم 6 منهم (OQ-1, 2 جزئياً, 3, 5, 6, 7). **OQ-4 وOQ-8 لسه مفتوحين**. الـ ADRs لسه Status: Proposed والفريق هو اللي بيوافق عليها.

| OQ | الموضوع | الحالة في الـ SDD | ADR |
| :-- | :-- | :-- | :-- |
| OQ-1 | الكاميرا ونوع النقل | **Resolved (2026-12-01).** الكاميرا الأساسية كاميرا الموبايل. الـ location بيتسجّل لحظة الالتقاط وبيتربط بالنبات المصاب. الـ model source-agnostic، ومسار كاميرا الدرون TBD | ADR-008 |
| OQ-2 | استيراد صور الدرون ومصدر الـ GPS | **Partly resolved (2026-12-01).** مسار الموبايل: App ← Backend ← App (الـ App بيقرا النتيجة من الـ Backend، مفيش App لـ App). **مسار الدرون ومصدر الـ GPS بتاعه لسه TBD**: الدرون لو صوّر لوحده محتاج GPS خاص بيه (EXIF أو telemetry log) مش GPS الموبايل | ADR-008 |
| OQ-3 | الـ sensors مستقلة عن تحليل الصور | **Resolved (2026-12-01).** الـ sensors مستقلة تماماً عن تحليل الصور: مفيش أي ربط بين قراءة sensor وأي detection أو نتيجة AI. القراءات periodic، بتتخزن كسجلات لوحدها، وبتتقرا كـ stream لوحدها. الكاميرا event-driven. الـ sensor-derived risk ratio لسه TBD (TBD-RISK-01) | ADR-006 |
| OQ-4 | الموديل والـ taxonomy | **TBD.** الـ contract ثابت والموديل مفتوح (YOLOv8 candidate) | ADR-003 |
| OQ-5 | Backend stack | **Resolved (2026-12-01).** FastAPI. الـ `openapi.yaml` هو العقد اللي FastAPI بينفّذه، ومن هنا بيتولّد من الكود | ADR-005 |
| OQ-6 | بروتوكول الـ telemetry والـ cadence | **Resolved (2026-12-01).** HTTP REST POST كل 5 لـ 15 دقيقة، الـ ESP32 بيعمل deep sleep. مفيش MQTT ولا broker ولا اتصال دايم | ADR-006 |
| OQ-7 | Map / Local DB / Firebase | **Resolved (2026-12-01).** `flutter_map` مع OpenStreetMap. SQLite (drift أو sqflite) مش Hive. Firebase fallback اختياري للـ auth والـ push بس، وStorage مش مستخدم | ADR-007 |
| OQ-8 | Drone autonomous navigation | **خارج النطاق (الـ PRD بيأكد). لسه مفتوح** بالافتراض المؤقت: مفيش تحكم في الطيران في الإصدار الأول | لا يوجد |

## قرارات 2026-12-02 (مراجعة الـ SDD)

مصطفى راجع الـ SDD في 2026-12-02 وطلب إصلاح خمس مشاكل. القرارات اللي اتاخدت فيها مسجّلة هنا عشان الـ PRD كان ساكت عنها:

| # | القرار | ليه اتاخد | فين اتطبق |
| :-- | :-- | :-- | :-- |
| D-01 | **أي مستخدم مسجّل يعمل مزرعة ويبقى Owner فيها.** `POST /farms` بيفحص الهوية بس، وإنشاء المزرعة والعضوية في transaction واحدة، والدور بيتحطه الـ Backend | قبل كده الفحص كان بيدوّر في `farm_members` قبل ما المزرعة تكون موجودة، فأول مزرعة في النظام كانت مستحيلة | `06-cross-cutting/auth-and-roles.md`, `03-api/openapi.yaml` |
| D-02 | **`x-roles` بقى ليها قاموس**: `public` / `authenticated` / `node` / أسماء الأدوار الأربعة | كل operation كان مكتوب عليه أدوار مزرعة، حتى `POST /auth/register` اللي مالوش مزرعة أصلاً | `03-api/conventions.md`, `auth-and-roles.md` |
| D-03 | **الـ disclaimer بيتخزن مع الـ detection** (`detections.disclaimer`) من نفس الثابت القياسي بتاع الشات | NFR-SAFE-01 بيطلب التنبيه على شاشة تفاصيل التشخيص كمان، ومكانش فيه أي حقل الـ App يقدر يقرا منه | `02-data/erd.md`, `data-dictionary.md`, I2, D4, openapi |
| D-04 | **مسار الـ sync بقى متسلسل بالكامل**: اتشال اختصار `Uploading → Completed`، والـ `200 completed` بيعدي `processing` الأول | FR-SYNC-03 وAC-06.3 ("without illegal state skips") | `04-flows/D8-sync-state-machine.md`, D5 |
| D-05 | **`POST /auth/password-reset/request` و`/confirm` اتضافوا**، بـ SMTP مجاني وtoken بيتخزن hash | مش في الـ PRD، بس من غيره الحساب بيتقفل للأبد لو الباسورد اتنسي. التكلفة صفر | `auth-and-roles.md`, `errors.md`, `deployment.md`, openapi |
| D-06 | **`PATCH`/`DELETE` للـ sensor nodes، وقايمة conversations للشات** | كان في عمليات مطلوبة في الـ PRD (FR-MON-02، FR-AGT-04) ومفيش لها endpoint | openapi, `data-dictionary.md` |
| D-07 | **تأكيد الإيميل (FR-AUTH-05)**: `POST /auth/email-verification/resend` + `users.email_verified_at`. التنبيه غير معطّل: الدخول وكل العمليات شغالة قبل التأكيد | الـ PRD بقى فيه المتطلب، والـ SDD مكانش فيه أي operation للتأكيد، فكان لازم يتضاف بدل ما يفضل متطلب من غير contract | `auth-and-roles.md`, openapi, `data-dictionary.md` |
| D-08 | **المزرعة النشطة بقت على الـ Backend**: `GET /farms/active` و`PUT /farms/active` + `users.active_farm_id` | الـ PRD طلب endpoint، والـ SDD كان بيقول إن الاختيار في الـ App بس: مفيش مصدر حقيقة واحد، والاختيار مبيعيش بين الأجهزة ولا بعد إعادة التثبيت | openapi, `data-dictionary.md`, `erd.md`, `auth-and-roles.md` |
| D-09 | **حالة «معنديش مزرعة» معرّفة**: `GET /farms/active` ← `404 NO_ACTIVE_FARM`، و`GET /farms` ← قائمة فاضية | الحالة موجودة في الواقع (أي حساب جديد) ومكانتش معرّفة في أي مكان، فالـ Flutter كان هيعملها بالتخمين | openapi, `errors.md`, `auth-and-roles.md` |
| D-10 | **`POST /farms` من غير رد واضح**: مفيش إعادة إرسال تلقائية، والأول قراءة `GET /farms` (FR-FRM-06) | الإنشاء مش idempotent، فالـ retry الأعمى بيعمل مزرعتين من نية واحدة | `errors.md`, `auth-and-roles.md`, openapi, `conventions.md` |

## قرارات 2026-12-03 (جولة إزالة المعطّلات)

فحص التطابق بين الـ PRD والـ SDD طلّع خمس حاجات بتوقف الفريق. القرارات اللي اتاخدت فيها:

| # | القرار | ليه اتاخد | فين اتطبق |
| :-- | :-- | :-- | :-- |
| D-11 | **الداشبورد بلا أولوية ولا درجة خطورة**: اتشالت كلمة priority من الـ PRD، والداشبورد بيعرض آخر التشخيصات بالأحدث + القراءات اللي رطوبتها فوق 90% (خط الأساس اللي في UC-02). التعليم قاعدة عرض في الـ App (`FUNGAL_RISK_HUMIDITY_PCT = 90`)، مفيش عمود ولا موديل | الـ PRD كان بيطلب priority alerts ومفيش في الـ SDD أي عمود ولا حقل severity، يعني أول شاشة مستحيل تتبني زي ما هي مكتوبة. ومفيش داتا تتحدد عليها درجة خطورة | `FR-01-dashboard.md`, `AC-01.1`, openapi (`getDashboard`), I2 |
| D-12 | **القراءات القريبة**: تفاصيل التشخيص بترجع `nearby_readings` — قراءات نفس الحقل في نافذة حول `captured_at` (± 30 دقيقة افتراضي، أو `from`/`to`)، بتتقرا وقت الطلب. مفيش عمود ربط، وADR-006 زي ما هو | الـ PRD كان بيطلب concurrent sensor readings على كل سجل، والـ SDD بيمنع صراحة أي ربط بين `sensor_readings` وأي تشخيص. النافذة بتحل السؤال من غير ما تخالف القرار | `FR-04`, `AC-04.1`, `getDetection`/`DetectionDetail`, I2, `data-dictionary.md` |
| D-13 | **مراجعة التشخيص خرجت من v1**: `PUT /detections/{id}/review` و`detection_reviews` و`Review`/`ReviewRequest` اتشالوا من الـ contract، والتأجيل متسجل تحت | كانت ميزة مقترحة (F-04) بلا أي متطلب في الـ PRD، ومحتاجة شاشة مراجع وقاعدة دور للمراجع. شيلها بيشيل شغل مش بيضيفه | openapi, `data-dictionary.md`, `erd.md`, `auth-and-roles.md`, `matrix.md` |
| D-14 | **ربط العُقد بالـ QR دخل v1**: `FR-MON-06` + `AC-03.5`. الـ `POST /fields/{id}/sensor-nodes` بقى بياخد `hardware_id` المقروء من الـ QR (unique)، والتكرار `409 NODE_ALREADY_PAIRED` | كانت F17 مقترحة وبلا متطلب، بس من غيرها مفيش طريقة تربط عقدة بحقل، يعني التيليمتري كله مش بيوصل | openapi, `data-dictionary.md`, `erd.md`, `errors.md`, `matrix.md`, I9, PRD `FR-03` وRTM |
| D-15 | **دور التعيين منفصل عن دور الحساب**: `AssignmentRole` بتلات قيم (`farm_manager`, `agronomist`, `worker`)؛ الـ `owner` ملك للمزرعة ومش بيتعين | الـ `Role` كان فيه `owner` والـ `POST /members` كان بيقبله، فالـ PRD (اللي بيسمح بتلات أدوار) والـ API كانوا متضادين | openapi, `auth-and-roles.md`, PRD `FR-FRM-05` |

## قرارات 2026-12-03 (جولة إغلاق دورة تأكيد الإيميل)

| # | القرار | ليه اتخد | فين اتطبق |
| :-- | :-- | :-- | :-- |
| D-16 | **دورة تأكيد الإيميل بقت مكتملة**: `POST /auth/email-verification/confirm` بياخد `{token}` من اللينك اللي في الإيميل ويرجّع `UserProfile`. التوكن بيتحقق منه كـ hash، وبيتمسح هو وصلاحيته أول ما التأكيد ينجح، والغلط/المنتهي/المستخدم بيرجع `400 VERIFICATION_TOKEN_INVALID` | D-07 ضاف الإرسال بس: مفيش operation بيستهلك التوكن اللي في الإيميل، يعني `email_verified_at` كان مستحيل يتكتب والبانر مستحيل يختفي. دورة ناقصة مش ميزة ناقصة | openapi, `auth-and-roles.md`, `errors.md`, `matrix.md`, I9 |

## المؤجل (مش في v1)

| البند | ليه |
| :-- | :-- |
| مراجعة التشخيص (F-04) | ميزة مقترحة بلا متطلب. محتاجة شاشة مراجع، وقاعدة مين يراجع، وجدول. الـ endpoint والجدول اتشالوا من الـ contract في 2026-12-03 |
| درجة الخطورة / priority alerts | محتاجة داتا حقيقية من موسم أو من تجارب النموذج. الداشبورد بيعرض الأحدث + القراءات اللي عدّت خط الأساس لحد ساعتها |

القاعدتين اللي متغيروش: الـ PRD لسه مصدر الحقيقة، وأي حاجة مش فيه بتتسجل هنا كقرار مش كمتطلب.

## TBDs تانية اتلاقت أثناء الكتابة (مش في جدول الـ OQ)

- **I2 delivery**: اتحسم (2026-12-01): الـ App بيقرا من الـ Backend بـ polling، وشاشة المراقبة بتعمل polling كل 10 لـ 15 ثانية. مفيش websockets. فترة الـ polling لنتيجة الـ detection نفسها لسه TBD (Flutter + Backend).
- **حجم الصورة الأقصى وصيغها**: مش محددة في الـ PRD. القيمة TBD (AI + Backend).
- **مكان استضافة الـ AI Service وهل فيه GPU**: CAP-AI-05 بيقول GPU hosting TBD. الـ deployment المقترح بيفترض CPU على نفس الـ container.
- **الـ LLM / RAG بتاع الـ AI Agent**: ملك AI track، ومش مذكور في الـ PRD. بقى ليه **ADR-009 (Proposed، 2026-12-02)** فيه الخيارات المجانية والتوصية؛ القرار النهائي لسه على AI track. الـ SDD بيحدد الـ contract (I5) بس.
- **أسماء الـ taxonomy** (crops وpathogens): OQ-4.
- **notification preferences**: FR-SETT-02 اتشال من الـ PRD في 2026-12-02 (مفيش متطلب تنبيهات في v1، ومفيش عمود ولا endpoint ليه). الـ push نفسه لسه مؤجّل، وFirebase fallback اختياري بس لو الفريق مقدرش يعمل notifications على FastAPI (ADR-007). اللي موجود في الـ API هو `preferred_language` بتاع لغة الواجهة، مش التنبيهات.
- **عتبة offline للـ ESP32 Node**: لازم تبقى أكبر من 15 دقيقة (الـ cadence). القيمة TBD.
- **الـ sensor-derived risk ratio**: مسجّل تحت كـ TBD-RISK-01.

## TBD-RISK-01: الـ sensor-derived risk ratio (مسجّل 2026-12-01)

**الحالة:** TBD. مش هيتصمم دلوقتي. مصطفى قرر (2026-12-01) إنه محتاج يبحث في الداتا الصح والعلاقة الزراعية بين قراءات الـ sensors والتربة قبل أي تصميم.

**اللي معروف**
- الـ PRD بيطلب إن الـ Backend يشتق risk ratio من القراءات الدورية (`sensor-data.md` §1، `system-flow.md` stage 5، OQ-03). المثال اللي في الـ PRD: رطوبة هواء عالية = خطر فطري (UC-02).
- المدخلات المتاحة: air temperature و air humidity من الـ DHT22، soil moisture من الـ capacitive probe، و soil temperature من الـ DS18B20 (اختياري).
- بيتحسب من القراءات الدورية بس (كل 5 لـ 15 دقيقة)، ومستقل تماماً عن الصور: مفيش أي ربط بأي detection.

**اللي مجهول**
- المعادلة نفسها.
- الـ thresholds.
- الـ calibration لكل نوع تربة.
- هل الـ ratio بيختلف per-crop ولا واحد لكل المزارع.

**المالك:** مصطفى (البحث في الأساس الزراعي). الـ Backend owner بينفّذ بعد ما القرار يتحدد.

**الأثر على الـ SDD دلوقتي:** صفر على الـ contracts. مفيش endpoint ولا عمود ولا حقل في الـ API ولا في الـ DB. الـ placeholder الوحيد تعليق في `03-api/openapi.yaml` (مسارات الـ Sensors و`Dashboard`) وفي `01-integration/contracts/I2-results-delivery.md`.
