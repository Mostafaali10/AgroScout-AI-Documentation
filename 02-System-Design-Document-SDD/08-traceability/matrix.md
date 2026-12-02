# Requirements Traceability Matrix

Status: Draft    Owner: الكل (كل track بيغطي صفوفه)    Version: 0.4
Date: 2026-12-03
PRD refs: `01-Product-Requirements-Document-PRD/10-Traceability/requirements-traceability-matrix.md`, `09-Acceptance-Criteria/acceptance-criteria.md`, `05-Functional-Requirements/FR-00-authentication.md` (FR-AUTH-01..08), FR-01..FR-12, CAP-AI-01..05, CAP-IOT-01..05, NFR-*

## الغرض

ده الملف اللي بيجاوب على سؤال واحد: **كل مطلب في الـ PRD، فين مكانه في الـ SDD، وإزاي بنتأكد إنه اتنفّذ؟**

المرحلة 8 في الـ playbook، وآخر بند في checklist الإنجاز. قبل الملف ده كان فيه جدول تغطية تقريبي في `02-data/erd.md` بيغطي الـ FRs اللي ليها جدول في الداتابيز بس، ومفيش حاجة بتغطي الـ UI ولا الـ NFRs. الجدول ده هو البديل الكامل.

## إزاي تقرا الجدول

| العمود | معناه |
| :-- | :-- |
| ID | رقم المطلب زي ما هو في الـ PRD بالحرف |
| المتطلب | سطر واحد بملخص المطلب (الصياغة الكاملة في ملف الـ PRD) |
| عنصر SDD | الملف / الـ endpoint / الجدول اللي بينفّذ المطلب. ده اللي الـ Backend والـ Flutter بيشتغلوا منه |
| الاختبار | رقم الـ AC من الـ PRD + نوع الاختبار |
| الحالة | شوف تحت |

| الحالة | معناها |
| :-- | :-- |
| ✅ مغطى | فيه عنصر SDD بيغطيه وفيه AC بيتأكد منه |
| 📱 App فقط | مطلب UI بحت. مكانه `05-tracks/flutter` (D9) اللي لسه مش مكتوب، ومش من حق الـ SDD يحدد شكله |
| ⏳ TBD | متسجل TBD في الـ PRD أو في الـ SDD، ومفيش تنفيذ قبل ما القرار يتاخد |
| ⛔ خارج النطاق | الـ PRD نفسه بيقول عنه مقترح/مشروط، ومش في v1 |

---

## 1. الـ Functional Requirements

### F0: Authentication (FR-AUTH)

الـ PRD بقى فيه متطلبات auth رسمية (`FR-00-authentication.md`). القسم ده اتضاف 2026-12-02 مع إضافة الـ operations اللي كانت ناقصة.

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-AUTH-01 | دخول بإيميل وباسورد | `POST /auth/login` ← `AuthTokens`؛ `401 INVALID_CREDENTIALS` من غير refresh | AC-AUTH-01 | ✅ مغطى |
| FR-AUTH-02 | تسجيل حساب بيدخل على طول | `POST /auth/register` ← `201` + tokens؛ `409 EMAIL_ALREADY_REGISTERED` | AC-AUTH-02 | ✅ مغطى |
| FR-AUTH-03 | استرجاع الـ session وتجديد الـ token | `POST /auth/refresh`؛ refresh مرة واحدة على `401 UNAUTHENTICATED` | AC-AUTH-03 | ✅ مغطى |
| FR-AUTH-04 | logout بيبطّل التوكنز | `POST /auth/logout` + `users.token_version` | AC-AUTH-04 | ✅ مغطى |
| FR-AUTH-05 | دورة تأكيد الإيميل غير المعطّلة | `POST /auth/email-verification/resend` (اتضاف 2026-12-02) + `POST /auth/email-verification/confirm` (اتضاف 2026-12-03، `{token}` ← `UserProfile`، `400 VERIFICATION_TOKEN_INVALID`) + `UserProfile.email_verified` + `users.email_verified_at` | AC-AUTH-05 | ✅ مغطى (كان Blocked قبل الإضافة) |
| FR-AUTH-06 | طلب استعادة الباسورد | `POST /auth/password-reset/request` ← `202` دايماً | AC-AUTH-06 | ✅ مغطى |
| FR-AUTH-07 | إتمام الاستعادة | `POST /auth/password-reset/confirm` ← `204` / `400 RESET_TOKEN_INVALID` | AC-AUTH-07 | ✅ مغطى |
| FR-AUTH-08 | سلوك الـ session أوفلاين | `04-flows/D5-offline-sync.md` + قسم «الـ offline والـ tokens» في `auth-and-roles.md` + `GET /farms/active` | AC-AUTH-08 | ✅ مغطى |

### F1: Dashboard (FR-DASH)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-DASH-01 | اسم المزرعة النشطة وملخصها | `GET /farms/{farm_id}/dashboard` → `Dashboard.farm` | AC-01.1 (UI + integration) | ✅ مغطى |
| FR-DASH-02 | آخر التشخيصات مرتبة بالأحدث، من غير ترتيب بأولوية ولا درجة خطورة (2026-12-03) | `GET /farms/{farm_id}/dashboard` → `Dashboard.recent_detections`، جدول `detections` | AC-01.1 | ✅ مغطى |
| FR-DASH-03 | آخر قراءات الـ sensors، والتعليم على اللي رطوبتها فوق 90% | `Dashboard.latest_readings` + `GET /fields/{field_id}/sensor-readings/latest`، جدول `sensor_readings`. التعليم قاعدة عرض في الـ App (`FUNGAL_RISK_HUMIDITY_PCT = 90`)، مفيش عمود ولا درجة خطورة | AC-01.1 | ✅ مغطى |
| FR-DASH-04 | الست اختصارات للتنقل | App فقط (D9) | AC-01.2 (UI) | 📱 App فقط |
| FR-DASH-05 | عدّاد العناصر اللي لسه مترفعتش | App فقط (D9) + الحالات الخمسة في `D8` | AC-01.3 (offline test) | 📱 App فقط |
| FR-DASH-06 | لوحة توقعات الطقس | مفيش. `scope-and-drivers.md`: خارج v1 baseline (مقترح ومشروط) | AC-01.4 | ⛔ خارج النطاق |

### F2: Farm Map (FR-MAP)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-MAP-01 | Farm View: تجميع بصري لحقول المزرعة النشطة، وحدود كل حقل | `fields.boundary` (jsonb GeoJSON) + `GET /farms/{farm_id}/fields` + `flutter_map`/OSM (ADR-007، I8). مفيش polygon للمزرعة نفسها ولا حقل في الداتابيز ليه (قرار 2026-12-02) | AC-02.1 (geospatial) | ✅ مغطى |
| FR-MAP-02 | ماركرات التشخيصات اللي ليها GPS | `GET /farms/{farm_id}/map-markers` (I2) | AC-02.2 | ✅ مغطى |
| FR-MAP-03 | تفاصيل الماركر (صورة، اسم المرض، وقت، ثقة) | `GET /detections/{detection_id}` + `GET /detections/{id}/image` | AC-02.3 | ✅ مغطى |
| FR-MAP-04 | زوم وpan جوه الـ Farm View، والتنقل بين المزارع بمبدّل المزرعة | App فقط (D9) + `GET/PUT /farms/active` للتبديل (قرار 2026-12-02: مفيش pan من مزرعة لمزرعة) | AC-02.4 (gestural) | 📱 App فقط |

### F3: Live Monitoring (FR-MON)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-MON-01 | عرض حرارة/رطوبة/رطوبة التربة | `GET /fields/{field_id}/sensor-readings/latest`، `sensor_readings` | AC-03.1 | ✅ مغطى |
| FR-MON-02 | حالة الـ node أونلاين/أوفلاين | `SensorNode.online` من `sensor_nodes.last_seen_at` (العتبة TBD) | AC-03.1 | ✅ مغطى (العتبة TBD) |
| FR-MON-03 | عرض صور الكاميرا الحية | I6 (كاميرا الموبايل، ADR-008) + `POST /fields/{field_id}/detections` | AC-03.2 | ✅ مغطى |
| FR-MON-04 | نتائج التحليل بتظهر في المراقبة | `GET /detections/{detection_id}` (I2، polling) | AC-03.3 | ✅ مغطى |
| FR-MON-05 | الـ polling كل 10 لـ 15 ثانية | ADR-006 + `latestSensorReadings` (الوصف في openapi) | AC-03.4 | ✅ مغطى |
| FR-MON-06 | ربط عقدة بالحقل بمسح الـ QR، والكود المربوط مرة ميتكررش | `POST /fields/{field_id}/sensor-nodes` بـ `hardware_id`، `sensor_nodes.hardware_id` UK، `409 NODE_ALREADY_PAIRED` | AC-03.5 | ✅ مغطى |

### F4: History & Details (FR-HIST)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-HIST-01 | سجل كامل: مرض، صورة، وقت، GPS، ثقة، وقراءات قريبة من نفس الحقل | `GET /farms/{farm_id}/detections`، `detections`، `GET /detections/{id}/image`، و`GET /detections/{detection_id}` → `DetectionDetail.nearby_readings` (2026-12-03) | AC-04.1 (DB query) | ✅ مغطى |
| FR-HIST-02 | فلترة بالمزرعة/الحقل/الفترة/المرض | query params على `GET /farms/{farm_id}/detections` (`field_id`, `status`, `disease_label`, `from`, `to`, `min_confidence`) | AC-04.2 | ✅ مغطى |
| FR-HIST-03 | "افتح على الخريطة" | `detections.lat/lon` + `GET /farms/{farm_id}/map-markers` | AC-04.3 (cross-module) | ✅ مغطى |

### F5: Settings & Profile (FR-SETT)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-SETT-01 | عرض وتعديل البروفايل | `GET/PATCH /me`، جدول `users` | AC-05.1 | ✅ مغطى |
| ~~FR-SETT-02~~ | ~~إعدادات التنبيهات~~ **اتشال من الـ PRD في 2026-12-02** (تومبستون في `FR-05-settings-and-profile.md`، الـ ID مش هيتعاد استخدامه) | مفيش، ومش مطلوب. `users.preferred_language` باقي لأنه بتاع اللغة مش التنبيهات | ~~AC-05.2~~ (اتشال) | ⛔ مش في v1 |
| FR-SETT-03 | حالة الاتصال وحالة الـ sync queue | App فقط (D9) + `D8` | AC-05.3 | 📱 App فقط |
| FR-SETT-04 | logout آمن | `POST /auth/logout` + `users.token_version` | AC-05.3 (session) | ✅ مغطى |

### F6: Offline Mode & Sync (FR-SYNC)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-SYNC-01 | كتابة كل حاجة محلياً قبل الإرسال | `D5`، Local DB (ADR-004)، NFR-REL-01 | AC-06.1 (airplane mode) | ✅ مغطى |
| FR-SYNC-02 | رفع تلقائي لما الشبكة ترجع | `D5` (network state listener) | AC-06.2 | ✅ مغطى |
| FR-SYNC-03 | الخمس حالات والانتقال المتسلسل | `D8` (الجدول والرسمة، اتشال الاختصار 2026-12-02) | AC-06.3 (state machine) | ✅ مغطى |
| FR-SYNC-04 | مفيش تكرار عند إعادة الرفع | `detections.client_uuid` UK + `I1` (200 للسجل الموجود) | AC-06.4 (idempotency، 5 مرات = سجل) | ✅ مغطى |
| FR-SYNC-05 | مفيش نتيجة AI قبل الرفع والمعالجة | `D5` قاعدة 1، `D8` | AC-06.5 | ✅ مغطى |

### F7: Farm Analytics (FR-ANL)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-ANL-01 | مقارنة عدد التشخيصات باليوم والأسبوع | `GET /farms/{farm_id}/analytics/trends` (GROUP BY على `detections`) | AC-07.1 | ✅ مغطى |
| FR-ANL-02 | أكتر الأمراض انتشاراً | `GET /farms/{farm_id}/analytics/pathogens` | AC-07.2 | ✅ مغطى |
| FR-ANL-03 | المناطق المتكررة المشكلة | `GET /farms/{farm_id}/analytics/hotspots` | AC-07.2 | ✅ مغطى |
| FR-ANL-04 | فلترة التحليلات بالمزرعة/الحقل | query params على الثلاث endpoints | AC-07.3 | ✅ مغطى |

### F8: Scouting Missions (FR-MSN)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-MSN-01 | إنشاء مهمة بحدود مكانية | `POST /farms/{farm_id}/missions`، `missions.target_area`/`field_id` | AC-08.1 | ✅ مغطى |
| FR-MSN-02 | checklist قابلة للتأشير | `mission_tasks`، `POST /missions/{id}/tasks`، `PATCH …/tasks/{task_id}` | AC-08.2 | ✅ مغطى |
| FR-MSN-03 | دورة حياة المهمة (Pending/In Progress/Completed) | `missions.status` + `PATCH /missions/{mission_id}` | AC-08.3 | ✅ مغطى |
| FR-MSN-04 | مفيش أوامر طيران ذاتي | حدود النظام في `scope-and-drivers.md`، مفيش أي endpoint ولا حقل طيران | AC-08.4 (architectural guardrail) | ✅ مغطى |

### F9: Export Reports (FR-REP)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-REP-01 | PDF فيه صور ونتائج | `POST /farms/{farm_id}/reports` (I10) | AC-09.1 (PDF parsing) | ✅ مغطى |
| FR-REP-02 | اسم المرض والوقت وGPS في الـ PDF | نفس الـ endpoint، بيانات من `detections` | AC-09.1 | ✅ مغطى |
| FR-REP-03 | قراءات الـ sensors في الـ PDF | `ReportRequest.include_sensor_data` + `sensor_readings` | AC-09.2 | ✅ مغطى |
| FR-REP-04 | تقرير لمزرعة كاملة أو حقل | `ReportRequest.field_id` (null = المزرعة) | AC-09.1 | ✅ مغطى |
| FR-REP-05 | الحفظ والمشاركة من الموبايل | App فقط (share sheet، D9) | AC-09.3 | 📱 App فقط |

### F10: Multiple Farms & Fields (FR-FRM)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-FRM-01 | إنشاء وإدارة أكتر من مزرعة وحقل | `POST /farms` (transaction + owner، قرار 2026-12-02)، `POST /farms/{id}/fields`، `farms`/`fields` | AC-10.1 | ✅ مغطى |
| FR-FRM-02 | أكتر من حقل تحت المزرعة | `fields.farm_id` + `GET /farms/{farm_id}/fields` | AC-10.1 | ✅ مغطى |
| FR-FRM-03 | عزل البيانات بين المزارع | `farm_members` + قاعدة الـ 404 في `auth-and-roles.md` + كل query مقيدة بالـ farm | AC-10.2 (multi-tenant) | ✅ مغطى |
| FR-FRM-04 | تبديل المزرعة النشطة | `GET /farms/active` + `PUT /farms/active` + `users.active_farm_id` (اتحسم 2026-12-02: الـ Backend مصدر الحقيقة، كان في الـ App بس) + الشاشة في D9 | AC-10.3 | ✅ مغطى |
| FR-FRM-05 | الـ Owner بيضيف عضو بالإيميل والدور، من غير دعوة ولا قبول ولا كود | `POST /farms/{farm_id}/members` (إضافة مباشرة)، `farm_members.role` | AC-10.4 | ✅ مغطى |
| FR-FRM-06 | إنشاء مزرعة من غير رد واضح: مفيش إعادة إرسال تلقائية، والأول قراءة القائمة | `POST /farms` (مفيش idempotency key) + قاعدة الـ App في `errors.md` و`auth-and-roles.md` | AC-10.5 | ✅ مغطى |

### F11: Camera & Submission (FR-CAM)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-CAM-01 | التقاط صورة بكاميرا الموبايل | I6 (ADR-008)، `POST /fields/{field_id}/detections` | AC-11.1 | ✅ مغطى |
| FR-CAM-02 | GPS لحظة الالتقاط (لو متاح) | `lat`/`lon` nullable في `detections` و`I1` | AC-11.2 | ✅ مغطى |
| FR-CAM-03 | مسار الإرسال للـ Backend | `I1` (multipart + client_uuid)، 202/200 | AC-11.3 | ✅ مغطى |

### F12: AI Agent (FR-AGT)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| FR-AGT-01 | أسئلة بلغة طبيعية | `POST /farms/{farm_id}/chat/messages` (I5) | AC-12.1 | ✅ مغطى |
| FR-AGT-02 | تفسير الصور (لو مدعوم) | `ChatRequest.detection_id` + `I5` context (الصورة نفسها مش بتتبعت) | AC-12.2 | ✅ مغطى |
| FR-AGT-03 | أعراض ← أسباب ← تأثير ← وقاية وعلاج | `ChatReply.reply` + قاعدة 4 في `D7` (الترتيب ملك الـ prompt) | AC-12.3 | ✅ مغطى |
| FR-AGT-04 | سياق متعدد الأدوار وتاريخ المزرعة | `chat_messages`، `conversation_id`، `GET /farms/{id}/chat/conversations` + `…/messages` | AC-12.4 | ✅ مغطى |
| FR-AGT-05 | disclaimer إجباري في كل رد تشخيصي | `ChatReply.disclaimer` + `detections.disclaimer` (2026-12-02)، `D7`، `I5` | AC-12.5 + UI test على شاشة التفاصيل | ✅ مغطى |

---

## 2. الـ Cross-Cutting Capabilities

### CAP-AI (disease-detection.md)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| CAP-AI-01 | الـ inference على الـ Backend بس | `ADR-003`، `I4`، الـ background worker في `D13` | AC-03.3 (e2e) | ✅ مغطى |
| CAP-AI-02 | صورة ← label + confidence | `I4` (Backend ↔ AI Service)، `detections.disease_label`/`confidence` | AC-03.3 | ✅ مغطى |
| CAP-AI-03 | bbox لو الموديل بيدعمها | `Prediction.bbox` nullable (0..1) | AC-03.3 | ✅ مغطى |
| CAP-AI-04 | النتيجة تظهر في كل الشاشات | `detections` + `I2` (dashboard، history، map، reports) | AC-03.3، AC-04.1 | ✅ مغطى |
| CAP-AI-05 | الموديل وGPU لسه مش محددين | TBD في `ADR-003` و`D13` (`model_version` حقل حر) | — | ⏳ TBD |

### CAP-IOT (sensor-data.md)

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| CAP-IOT-01 | استقبال الحرارة والرطوبة ورطوبة التربة | `POST /telemetry` (`X-Node-Key`)، `sensor_readings`، `I3` | AC-03.1 | ✅ مغطى |
| CAP-IOT-02 | دعم sensors اختيارية | أعمدة nullable في `sensor_readings` (`battery_v`, `leaf_wetness`, `soil_temp_c`) | AC-03.1 | ✅ مغطى |
| CAP-IOT-03 | firmware بـ C++/Arduino على ESP32 | `NFR-ARCH-03`، `I3`، `ADR-002` | — (بناء firmware) | ✅ مغطى |
| CAP-IOT-04 | القراءات تظهر في كل الشاشات | `latestSensorReadings`، `sensor-readings`، `Dashboard.latest_readings`، `ReportRequest.include_sensor_data` | AC-03.1، AC-09.2 | ✅ مغطى |
| CAP-IOT-05 | البروتوكول والـ cadence | `ADR-006`: HTTP REST POST كل 5 لـ 15 دقيقة + deep sleep، `I3` | AC-03.4 | ✅ مغطى |

---

## 3. الـ Non-Functional Requirements

| ID | المتطلب | عنصر SDD | الاختبار | الحالة |
| :-- | :-- | :-- | :-- | :-- |
| NFR-ARCH-01 | Clean Architecture في الـ App | App فقط (D9). الـ SDD بيحدد الـ contracts بس | مراجعة معمارية | 📱 App فقط |
| NFR-ARCH-02 | BLoC / Cubit | App فقط (D9) | مراجعة كود | 📱 App فقط |
| NFR-ARCH-03 | firmware بـ C++/Arduino | ESP32 Node، `I3`، `ADR-002` | بناء firmware | ✅ مغطى |
| NFR-REL-01 | صفر فقدان داتا offline | `D5`، Local DB (ADR-004)، قاعدة "مفيش صورة بتتمسح بسبب token" في `auth-and-roles.md` | AC-06.1 | ✅ مغطى |
| NFR-REL-02 | الرفع idempotent | `detections.client_uuid` UK + `I1` + `D5` قاعدة 3 | AC-06.4 | ✅ مغطى |
| NFR-REL-03 | الحالة الخمسة ظاهرة للمستخدم | `D8` + `detections.status` + `conventions.md` (جدول الـ status values) | AC-06.3 | ✅ مغطى |
| NFR-SAFE-01 | تنبيه صريح على كل تشخيص وعلى رد الـ Agent | `ChatReply.disclaimer`، `detections.disclaimer` (2026-12-02)، `D7`، `I2`، `D4` | AC-12.5 + UI test على شاشة تفاصيل التشخيص والشات | ✅ مغطى |
| NFR-SAFE-02 | المصادر والـ confidence لو مدعومين | `ChatReply.sources` + `confidence`، `D7` قاعدة 4 | AC-12.3 | ✅ مغطى |
| NFR-USE-01 | عربي وإنجليزي | الـ API بيرجع codes مش نصوص (`conventions.md`، `errors.md`)، والـ App بيترجم. استثناء مقصود: نص الـ `disclaimer` جاي جاهز من الـ Backend | toggle test على اللغة + مراجعة نصوص الواجهة (AC-05.2 اتشال مع FR-SETT-02، فمفيش AC مخصص للغة) | ✅ مغطى |
| NFR-PERF-01 | حدود الكاميرا البصرية | `ADR-008` (كاميرا الموبايل) + `scope-and-drivers.md` (DRV-08). تفصيلة hardware مش من حق الـ SDD | قياس صورة | ⛔ برّه حدود الـ SDD |
| NFR-PERF-02 | استقبال telemetry بـ cadences مختلفة | `ADR-006` + `TelemetryBatch.readings[]` (batch أو قراءة واحدة) | AC-03.4 + قياس بطارية | ✅ مغطى |

---

## 4. اللي مش مغطى (وعن قصد)

| المطلب / البند | ليه |
| :-- | :-- |
| FR-DASH-04، FR-DASH-05، FR-MAP-04، FR-SETT-03، FR-REP-05، FR-FRM-04، NFR-ARCH-01/02 | UI جوه الـ App. مكانها `05-tracks/flutter` (D9) اللي لسه مش مكتوب، والـ SDD مش بيحدد internals الـ track |
| FR-DASH-06 (الطقس) | مقترح ومشروط في الـ PRD، وبرّه v1 baseline |
| ~~FR-SETT-02~~ (إعدادات التنبيهات) | اتشال من الـ PRD نفسه في 2026-12-02، مش من الـ SDD. مش محتاج قرار بقى |
| CAP-AI-05، OQ-4 (الموديل والـ taxonomy) | TBD في الـ PRD نفسه. الـ contract ثابت (`label` نص حر + `model_version`) |
| I7 (مسار صور الدرون) | TBD (OQ-2). مفيش contract، ومفيش حقل GPS للدرون |
| TBD-RISK-01 (risk ratio من الـ sensors) | مش متصمم. مفيش endpoint ولا عمود (مسجّل في `scope-and-drivers.md`) |
| الـ 24 feature المقترحة (FEAT-REC) | برّه النطاق الأساسي (12 feature)، ما عدا F17 (ربط الـ QR) اللي دخل v1 كـ FR-MON-06 في 2026-12-03 |
| مراجعة التشخيص (F-04، `PUT /detections/{id}/review`) | خرجت من v1 في 2026-12-03: الـ endpoint والجدول اتشالوا من الـ contract، والتأجيل مسجل في `00-overview/scope-and-drivers.md` |

---

## 5. الاختبارات اللي بتغطي أكتر من مطلب

دي الاختبارات اللي بتتكرر في أكتر من صف فوق، وبتتجرّب مرة واحدة على مستوى النظام:

| الاختبار | بيغطي |
| :-- | :-- |
| Idempotency: نفس الـ payload 5 مرات = سجل واحد | NFR-REL-02، FR-SYNC-04، AC-06.4 |
| State machine: كل صف في جدول D8، ومفيش انتقال برّه الجدول | NFR-REL-03، FR-SYNC-03، AC-06.3 |
| Offline: صوّر والشبكة مقفولة، اقفل الـ App، شغّله، رجّع الشبكة | NFR-REL-01، FR-SYNC-01/02، AC-06.1/06.2 |
| عزل المزارع: مستخدم من مزرعة تانية على نفس الـ IDs = 404 مش 403 | FR-FRM-03، AC-10.2 |
| أول مزرعة: حساب جديد يعمل مزرعة (2026-12-02) | FR-FRM-01، D-01 |
| معنديش مزرعة: حساب جديد يفتح التطبيق | FR-FRM-05، FR-AUTH-08، AC-AUTH-08 (شاشة فاضية + `404 NO_ACTIVE_FARM`) |
| إعادة إرسال إنشاء مزرعة: اقطع الاتصال بعد ما الـ Backend عمل المزرعة | FR-FRM-06، AC-10.5، D-10 |
| disclaimer: كل رد شات وكل detection مكتمل معاه نص غير فاضي | NFR-SAFE-01، FR-AGT-05، AC-12.5 |
| التتبع الكامل: صورة من الكاميرا لحد ما تظهر في الـ PDF | CAP-AI-04، FR-HIST-01، FR-REP-01/02، AC-03.3/04.1/09.1 |

---

## 6. إزاي المصفوفة تتحدث

1. أي مطلب جديد في الـ PRD: صف جديد هنا في نفس الـ commit اللي بيضيفه في الـ SDD.
2. أي endpoint أو عمود جديد: يتكتب في عمود "عنصر SDD" في نفس صف المطلب اللي بيخدمه.
3. لو مطلب بقى `⏳ TBD` أو `⛔ خارج النطاق`، السبب يتكتب في القسم 4 مش بس في الخلية.
4. المصفوفة دي مش جزء من الـ contract. اللي بيتغير في الـ API بيتغير في `03-api/openapi.yaml` الأول.

## 7. مقابل checklist الإنجاز (playbook §12)

- [x] كل FR وNFR مربوط بعنصر SDD — المصفوفة دي.
- [x] كل سهم بين تراكين له I-number وصف في الجدول وowner (`integration-table.md`؛ I7 لسه TBD ومكتوب كده).
- [x] كل TBD في الـ PRD إما ADR أو مكتوب TBD صراحة.
- [ ] شخص من برّه الفريق قرا D2 وفهم النظام في 5 دقايق.
- [ ] Flutter جرّب mock من الـ OpenAPI.
- [x] مفيش تقنية في الـ SDD مش في الـ PRD إلا بـ ADR.
- [x] الرسمات والجداول بنفس الأسماء والألوان.

## الـ TBDs المفتوحة

الصفوف اللي حالتها `⏳ TBD` (CAP-AI-05) والـ I7 وTBD-RISK-01. أي صف `📱 App فقط` بيتقفل لما D9 يتكتب.

## الـ ADRs المرتبطة

ADR-001..009.
