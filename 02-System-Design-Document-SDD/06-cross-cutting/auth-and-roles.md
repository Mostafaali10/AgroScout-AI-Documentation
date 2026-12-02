# Auth and Roles
Status: Draft    Owner: Backend    Version: 0.5
Updated: 2026-12-03 (دور التعيين بقى `AssignmentRole` بتلات قيم والـ owner مش بيتعين، ومراجعة التشخيص خرجت من v1، ودورة تأكيد الإيميل اتقفلت بـ `POST /auth/email-verification/confirm`)
PRD refs: FR-AUTH-01..08, FR-SETT-01, FR-SETT-04, FR-FRM-01, FR-FRM-03, FR-FRM-05, FR-FRM-06, FR-MON-06, §4 F19 (Proposed), `03-Users-and-Roles/user-roles.md`, NFR-REL-01

## الغرض

مين يقدر يعمل إيه، وإزاي الـ Backend بيعرف المستخدم. الـ PRD ما حددش تقنية للـ auth. الـ Backend FastAPI (ADR-005) والـ auth الأساسي عليه. المقترح هنا (JWT) جاي من ADR-001 وحالته لسه Proposed. Firebase fallback اختياري بس (تحت). الأدوار نفسها حالتها Proposed في الـ PRD (§4 F19).

## الـ authentication (مقترح، ADR-001)

| الموضوع | المقترح |
| :-- | :-- |
| تسجيل الدخول | email + password (`POST /auth/login`) |
| الـ tokens | access token قصير العمر + refresh token أطول. الاتنين JWT. مدد الصلاحية TBD (Backend owner) |
| الـ password | بيتخزّن كـ hash بطيء بـ salt. الخوارزمية يختارها الـ Backend owner |
| Logout (FR-SETT-04) | `POST /auth/logout` بيزوّد `users.token_version`. أي refresh token قديم بيبقى مرفوض. الـ access token بيفضل صالح لحد ما ينتهي (قصير). الـ App بيمسح الـ tokens من الجهاز |
| سر التوقيع | environment variable في الـ container، مش في الـ repo |
| ESP32 Node | `X-Node-Key` في الـ header. المفتاح بيتولّد وقت تسجيل الـ node ويتعرض مرة واحدة. بيتخزّن hash بس (`sensor_nodes.node_key_hash`). I3 بروتوكوله اتحسم (HTTP REST POST، ADR-006). آلية الـ `X-Node-Key` جاية من ADR-002 وحالتها لسه Proposed |
| AI Service / AI Agent | داخليين. مش بيتعرضوا للإنترنت. بيتكلموا مع الـ Backend بس |
| الصور | مفيش روابط عامة. `GET /detections/{id}/image` محتاج token وعضوية |
| Transport | HTTPS بس |

### الـ offline والـ tokens (FR-AUTH-08)

الـ App ممكن يفضل offline أيام. لما الشبكة ترجع، الـ access token غالباً منتهي. الـ App يعمل refresh الأول. لو الـ refresh كمان منتهي أو اتبطّل، العناصر تفضل `pending_upload` والمستخدم يعمل login. **أي صورة متتمسحش بسبب الـ token** (NFR-REL-01). الـ queue في Local DB مرتبط بـ `user_id`، فلو مستخدم تاني سجّل دخول على نفس الجهاز، مبيرفعش عناصر المستخدم الأول بحسابه. تفاصيل ده على Flutter track.

الأربع نقط اللي FR-AUTH-08 بيطلبها، كل واحدة بمكانها:

1. **مستخدم دخل قبل كده بيوصل للداتا المخزنة بتوكن منتهي.** الـ App بيفتح على الـ Local DB (الداشبورد، الحقول، التشخيصات المحفوظة) من غير ما يستنى الشبكة، وبيعرض مؤشر offline ووقت آخر sync. الـ token المنتهي ميمنعش العرض، بيمنع بس أي طلب جديد.
2. **مفيش ادعاء إن الـ session أونلاين وهي لأ.** كل شاشة بتقرا من الـ Local DB بيظهر عليها مؤشر الاتصال، والـ queue بيتعرض بحالته الحقيقية (`pending_upload` مش «تم»). لو الـ refresh فشل، الحالة تفضل offline صريحة لحد ما الـ login يتم.
3. **الصلاحيات بتتراجع على السيرفر عند أول sync.** أول طلب بعد الرجوع بيمر على نفس فحص الهوية والعضوية (تحت). لو المستخدم اتشال من المزرعة، الطلبات بترجع `404` والـ farm بتتشال من الجهاز، والعناصر اللي في الـ queue بتتعلم `failed` بسبب محلي `membership_revoked` ومبتتحولش لـ `synced`. مفيش sync صامت لداتا مزرعة المستخدم بقى بره فيها.
4. **مفيش داتا حساب بتتسرب لحساب تاني.** كل صف محلي مربوط بـ `user_id`، والـ queue مقفولة على صاحبها، والـ logout والـ reset بيمسحوا داتا الحساب المحلية. الـ `active_farm_id` على الـ Backend بيتقرا بعد الـ login، فمستخدم تاني على نفس الجهاز بيشوف مزارعه هو بس.

## دورة حياة الـ session (FR-AUTH-01..04)

الـ PRD بقى فيه متطلبات auth رسمية (`FR-AUTH-01..08` في `FR-00-authentication.md`). الجدول ده بيوصل كل مطلب بالـ operation اللي بينفّذه، والوصف الكامل للسلوك جنبه:

| المطلب | الـ operation | السلوك |
| :-- | :-- | :-- |
| FR-AUTH-01 | `POST /auth/login` | `200` + `AuthTokens`. باسورد غلط ← `401 INVALID_CREDENTIALS` ومفيش أي refresh (المشكلة في البيانات مش في الـ token). الإيميل مش متأكد مبيوقفش الدخول |
| FR-AUTH-02 | `POST /auth/register` | `201` + tokens: المستخدم داخل على طول، مفيش خطوة تأكيد قبل الدخول. إيميل مستخدم ← `409 EMAIL_ALREADY_REGISTERED` |
| FR-AUTH-03 | `POST /auth/refresh` | توكنز جديدة. الـ App بيحاول refresh **مرة واحدة** على `401 UNAUTHENTICATED`. لو الـ refresh نفسه اترفض ← يمسح التوكنز ويرجّع لشاشة الدخول، ومفيش prompt للباسورد |
| FR-AUTH-04 | `POST /auth/logout` | `204` + `users.token_version++` فكل refresh token قديم بيبقى مرفوض. الـ App بيمسح التوكنز من الجهاز |
| FR-AUTH-05 | `POST /auth/email-verification/resend` + `POST /auth/email-verification/confirm` | تحت، في قسم لوحده |
| FR-AUTH-06 | `POST /auth/password-reset/request` | `202` دايماً، موجود ولا لأ الإيميل |
| FR-AUTH-07 | `POST /auth/password-reset/confirm` | `204`، أو `400 RESET_TOKEN_INVALID` |
| FR-AUTH-08 | مفيش operation جديد | سلوك الـ App مع الـ session الأوفلاين، في قسم "الـ offline والـ tokens" تحت |

**ترتيب الـ App عند الفتح (FR-AUTH-03/08):** يقرا التوكنز من التخزين الآمن ← لو مفيش، شاشة الدخول ← لو الـ access token منتهي، refresh مرة ← يقرا `GET /farms/active` ← `404 NO_ACTIVE_FARM` معناها شاشة «معنديش مزرعة» ← لو مفيش شبكة، يعرض الـ Local DB بمؤشر offline ومايستناش.

## تأكيد الإيميل (FR-AUTH-05، اتضاف 2026-12-02، ودورته اتقفلت 2026-12-03)

التأكيد **مش بوابة** على أي حاجة. المستخدم بيسجّل، بياخد session كاملة، وكل الوحدات مفتوحة. اللي بيحصل إن الـ App بيوري بانر غير معطّل ("أكد إيميلك") فيه زرار يبعت التنبيه تاني. لو الإيميل مجاش أو النت قطع، مفيش حاجة بتتعطل.

| البند | السلوك |
| :-- | :-- |
| التنبيه | `POST /auth/email-verification/resend`، `x-roles: authenticated` |
| الرد | `202` دايماً، سواء الإيميل متأكد أو لأ. الرد الموحّد بيمنع استخدام الـ endpoint لمعرفة حالة حساب |
| التأكيد | `POST /auth/email-verification/confirm` بياخد `{token}` من اللينك اللي في الإيميل ويرجّع `UserProfile` (نفس شكل `GET /me`). `x-roles: public`: اللينك بيتفتح على جهاز ممكن يكون فيه session وممكن لأ، والتوكن نفسه هو الإثبات |
| التوكن | بيتحقق من الـ hash والصلاحية. صح ← `200`: `email_verified_at` بيتكتب، والتوكن وصلاحيته بيتمسحوا، والبانر بيختفي من غير طلب تاني. غلط أو منتهي أو مستخدم قبل كده ← `400 VERIFICATION_TOKEN_INVALID` ومفيش أي تغيير |
| التخزين | `users.email_verified_at` (`null` = لسه). توكن التأكيد بيتخزن **hash** مع صلاحية، زي توكن الـ reset بالظبط |
| في الـ App | `UserProfile.email_verified` بيشغّل البانر. مفيش شاشة blocking ومفيش إعادة توجيه |
| Rate limit | TBD. المقترح: نفس حد طلب الـ reset (طلب كل دقيقة لكل إيميل) |
| لو فضل مش متأكد | مفيش أثر وظيفي في v1. الحالة الوحيدة اللي بتوجع: باسورد ضايع + إيميل غلط ← دعم يدوي. TBD ومش في النطاق |

### Firebase (قرار 2026-12-01، ADR-007)

- Firebase **fallback اختياري بس**، لـ **auth وpush notifications**، ولو الفريق مقدرش يعمل auth وnotifications على FastAPI. مش الافتراضي.
- **Firebase Storage مش مستخدم.** الصور بتروح للـ Object Store وبتتقرا بـ `GET /detections/{id}/image` بالـ token والعضوية.
- لو Firebase Auth اتفعّل، الـ Backend لسه هو اللي بيحدد الدور من `farm_members` (الأدوار والعزل مبيتنقلوش لـ Firebase).


## الأدوار (الـ PRD، حالتها Proposed)

نفس جدول `user-roles.md`:

| Action | Owner | Farm Manager | Agronomist | Worker | Endpoints |
| :-- | :-: | :-: | :-: | :-: | :-- |
| Create / delete farms & fields | Yes | Yes | View only | View only | `POST/PATCH/DELETE /farms…`, `/fields…` |
| Switch active farm | Yes | Yes | Yes | Yes | `GET /farms/active`, `PUT /farms/active` (FR-FRM-04) |
| Create mission & checklist | Yes | Yes | Yes | No | `POST /farms/{id}/missions`, `POST /missions/{id}/tasks` |
| Execute & complete checklist | Yes | Yes | Yes | Yes | `PATCH /missions/{id}`, `PATCH /missions/{id}/tasks/{id}` |
| Capture / submit photos & GPS | Yes | Yes | Yes | Yes | `POST /fields/{id}/detections` |
| View offline sync queue status | Yes | Yes | Yes | Yes | App فقط |
| View AI detections | Yes | Yes | Yes | Yes | `GET /detections…`, `/map-markers` |
| Confirm / correct AI diagnosis | — | — | — | — | خارج v1 (F-04 مؤجل، 2026-12-03). مفيش endpoint ومفيش جدول |
| Consult AI Agent | Yes | Yes | Yes | Yes | `POST /farms/{id}/chat/messages` |
| View live sensor readings | Yes | Yes | Yes | Yes | `GET /fields/{id}/sensor-…` |
| Pair nodes (QR) | Yes | Yes | No | No | `POST /fields/{id}/sensor-nodes` (FR-MON-06، بياخد `hardware_id` من الـ QR)، `PATCH`/`DELETE …/{node_id}` |
| Export PDF reports | Yes | Yes | Yes | No | `POST /farms/{id}/reports` |
| Longitudinal analytics | Yes | Yes | Yes | View only | `GET /farms/{id}/analytics/…` |
| Manage roles & permissions | Yes | No | No | No | `/farms/{id}/members…` |

الـ openapi.yaml فيه `x-roles` على كل operation بنفس الجدول.

### دور التعيين مقابل دور الحساب (2026-12-03)

الجدول فوق بيقول كل دور **بيملك** إيه. اللي بيتعين على مزرعة تلات أدوار بس: `farm_manager`، `agronomist`، `worker`. الـ `owner` ملك للمزرعة نفسها: الـ Backend بيكتبه وقت الإنشاء جوه نفس الـ transaction (D-01)، ومبيتعينش لحد عن طريق عمليات الأعضاء. عشان كده الـ `openapi.yaml` فيه enum تاني `AssignmentRole` بالتلات قيم دي، وهو المستخدم في `POST /farms/{id}/members` و`PATCH /farms/{id}/members/{user_id}`؛ والـ `Role` بأربع قيم باقي في `Farm.my_role` وفي `Member.role` عشان الـ owner يظهر في قايمة الأعضاء زي ما هو. طلب بيبعت `owner` في التعيين بيرجع `422 VALIDATION_ERROR`، والـ PRD بيقول نفس الحاجة في `FR-FRM-05`.

## قيم `x-roles` (قرار 2026-12-02)

الـ `x-roles` بتقول الـ operation محتاج **إيه** بالظبط. فيه تلات أنواع:

| القيمة | معناها | أمثلة | الفحص المطلوب |
| :-- | :-- | :-- | :-- |
| `public` | مفيش token خالص (الـ confirm بياخد توكن في الـ body مش Bearer) | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/password-reset/*`, `/auth/email-verification/confirm`, `/health` | لا شيء |
| `authenticated` | أي مستخدم داخل، **مفيش شرط عضوية في مزرعة** | `POST /auth/logout`, `POST /auth/email-verification/resend`, `GET/PATCH /me`, `GET /farms`, `GET/PUT /farms/active`, `POST /farms` | الهوية من الـ token بس |
| `node` | ESP32 Node بـ `X-Node-Key`، مش مستخدم | `POST /telemetry` | مفتاح الـ node (hash) + `is_active` |
| أسماء الأدوار (`owner, farm_manager, agronomist, worker`) | عضوية في المزرعة + دور منها | باقي الـ endpoints | هوية + عضوية + دور |

**ليه ده اتضاف:** قبل كده كل operation كان مكتوب عليه أدوار المزرعة، حتى `POST /farms` و`POST /auth/register`. ده كان بيخلي الـ Backend يدوّر في `farm_members` في عمليات لسه مفيش فيها مزرعة أصلاً، فالنتيجة `403` لأي مستخدم جديد (شوف تحت). الفحص بقى متدرّج ومكتوب صراحةً.

## فحص الصلاحية في الـ Backend (الترتيب)

الفحص ده في مكان واحد (dependencies مشتركة) مش متكرر في كل endpoint. ده بيدعم FR-FRM-03.

1. **الهوية:** استخرج المستخدم من الـ `Bearer` token (dependency `current_user`). مفيش token صالح أو منتهي أو `token_version` قديم ← `401 UNAUTHENTICATED`.
2. لو الـ operation `authenticated` (مش مربوط بمزرعة موجودة): **قف هنا**. مفيش أي لوكأب في `farm_members`.
3. لو الـ operation مربوط بمزرعة: حدّد `farm_id` (من الـ path، أو من `field_id` ← `fields.farm_id`، أو من `node_id` ← `sensor_nodes.field_id` ← `fields.farm_id`).
4. دوّر في `farm_members` على `(farm_id, user_id)`. مش موجود ← `404` (مش `403`، عشان وجود المزرعة ميتسربش).
5. قارن `role` بـ `x-roles` للـ operation. مش مسموح ← `403`.

الـ `node` (`POST /telemetry`) مش داخل في المسار ده: الـ ESP32 مبيستخدمش الـ Bearer token، وبيتفحص بـ `X-Node-Key` ← hash ← `sensor_nodes.is_active` (I3).

الترتيب ده هو اللي بيمنع الـ 403 الكدّاب: مفيش خطوة بتسأل "انت عضو؟" قبل ما يكون فيه مزرعة تنسأل عنها.

## إنشاء مزرعة: `POST /farms` (قرار 2026-12-02)

**المشكلة اللي كانت:** الـ operation كان مكتوب عليه `x-roles: owner, farm_manager`، والفحص بيدوّر في `farm_members` قبل ما يسمح. والمستخدم الجديد مالوش صف في `farm_members` (الصف بيتعمل مع المزرعة اللي لسه هتتعمل)، فمستحيل يعدّي الفحص. النتيجة: **أول مزرعة في النظام كله مستحيل تتعمل**.

**القرار:**

- `POST /farms` بيقف عند خطوة الهوية (1) بس. مفيش فحص عضوية ولا دور.
- العملية كلها في **transaction واحدة**:

```sql
BEGIN;
INSERT INTO farms (id, name, location_label, created_by)
     VALUES ($1, $2, $3, current_user.id)
     RETURNING id;
INSERT INTO farm_members (farm_id, user_id, role)
     VALUES ($new_farm_id, current_user.id, 'owner');
COMMIT;
```

- الدور **بيحطه الـ Backend** (`owner`)، مش الـ client. الـ `FarmCreate` مفيش فيه حقل `role` ولو الطلب بعته بيتجاهل.
- لو أي خطوة فشلت الـ transaction بترجع كلها: **مفيش مزرعة من غير owner**، ومفيش owner من غير مزرعة.
- أي مستخدم مسجّل يقدر يعمل مزرعة ويبقى Owner فيها (اتحسم، كان TBD رقم 1 تحت).
- **مفيش idempotency key للمزرعة** (مش في الـ PRD). لو الـ App عمل retry بعد timeout ممكن تتعمل مزرعتين. القاعدة على الـ App (FR-FRM-06، 2026-12-02): **مفيش retry تلقائي على `POST /farms`**. لما الطلب يخلص من غير رد واضح (timeout، اتصال اتقطع، أو `5xx` مش معروف نتيجته):
  1. الـ App مبيعيدش الطلب لوحده، ومبيعرضش "فشل" على طول كأنه متأكد.
  2. بيقرا `GET /farms` تاني ويدوّر على المزرعة اللي كان بيبعتها (بالاسم أو بالـ id لو رجع).
  3. لقاها ← العملية نجحت فعلاً: يفتحها ويقول للمستخدم إنها اتعملت. مفيش إعادة إرسال خالص.
  4. ملقاهاش ← ساعتها بس يعرض "إعادة المحاولة"، والمستخدم هو اللي يدوس.

  نفس القاعدة في `errors.md` وفي وصف الـ operation في `openapi.yaml`. لو الـ retry بقى مشكلة حقيقية، يتضاف `client_uuid` للمزرعة في إصدار تاني.

### نفس المشكلة في `POST /auth/register`

`POST /auth/register` كان مكتوب عليه أدوار مزرعة. الـ register هو اللي **بيعمل** المستخدم، فمفيش دور يتفحص. بقى `x-roles: public`، وبيرجّع `201` مع tokens (المستخدم بيدخل على طول)، و`409 EMAIL_ALREADY_REGISTERED` لو الإيميل مستخدم. المستخدم الجديد بيطلع بـ **صفر صفوف** في `farm_members`، وده طبيعي: `GET /farms` بيرجّع قائمة فاضية، و`GET /farms/active` بيرجّع `404 NO_ACTIVE_FARM` — وده تعريف حالة "معنديش مزرعة" اللي شاشتها في الـ App فيها زرار إنشاء مزرعة وبس.

## نسيت كلمة السر: reset password (قرار 2026-12-02)

مش في الـ PRD، بس من غيره الحساب بيتقفل للأبد لو الباسورد اتنسي. الإضافة مسجّلة في `00-overview/scope-and-drivers.md` (قرارات 2026-12-02) ومحسوبة في الـ contract.

| الخطوة | الـ endpoint | السلوك |
| :-- | :-- | :-- |
| 1 | `POST /auth/password-reset/request` `{email}` | بيرجّع **`202` دايماً** سواء الإيميل موجود أو لأ (مفيش account enumeration). لو موجود: بيتولّد token عشوائي (مرة واحدة، صلاحيته TBD ~30 دقيقة)، بيتخزن **hash** منه في `users.password_reset_token_hash` مع `password_reset_expires_at`، ويتكتب فوق أي token قديم. الـ Backend بيبعته على الإيميل بـ SMTP |
| 2 | `POST /auth/password-reset/confirm` `{token, new_password}` | بيتحقق من الـ hash والصلاحية. صح ← `204`: الباسورد بيتغير، `password_reset_token_hash` و`password_reset_expires_at` بيتمسحوا، و`token_version` بيزيد (كل الـ sessions القديمة بتبطل). غلط أو منتهي أو مستخدم قبل كده ← `400 RESET_TOKEN_INVALID` |

- **الإيميل مجاني:** SMTP عادي من environment variables (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`). أي مزوّد SMTP بخطة مجانية يكفي (مثلاً Brevo أو Gmail SMTP). المزوّد نفسه TBD، والشرط: مجاني. التفاصيل في `deployment.md`.
- لو الإيميل مش بيتبعت في بيئة التطوير، الـ Backend بيسجّل الحدث في الـ logs وبس (بدون الـ token نفسه) — عشان الـ testing ميتعطّلش.
- Rate limiting على الـ request: TBD (مش في الـ PRD). المقترح: طلب واحد كل دقيقة لكل إيميل.
- الـ reset مش بيلمس `farm_members` ولا أي داتا مزرعة.

## الأدوار في نقاط لسه مفتوحة (الـ PRD ساكت)

1. ~~**مين يقدر يعمل Create farm**~~ — **اتحسم (2026-12-02):** أي مستخدم مسجّل يعمل مزرعة ويبقى Owner لها (transaction واحدة). شوف فوق.
2. **Worker بيحدّث status الـ mission**: المصفوفة بتسمح بـ "Execute & Complete" للكل. المقترح إن الـ PATCH بتاع الـ status مفتوح للأربعة وباقي التعديلات للـ Owner وFarm Manager وAgronomist. TBD.
3. **الـ Worker و"Longitudinal Analytics (View Only)"**: قراءة بس. مفيش endpoint كتابة في الـ analytics أصلاً.
4. **عضو بدور واحد في كل مزرعة**. نفس المستخدم ممكن يكون Owner في مزرعة وWorker في تانية.

## الـ TBDs المفتوحة

مدد الـ tokens، النقاط 2 و3 و4 فوق، صلاحية token الـ reset، rate limit على الـ reset و على تنبيه تأكيد الإيميل، الـ social login (مش في الـ PRD)، وهل الفريق هيحتاج Firebase fallback ولا لأ.

## الـ ADRs المرتبطة

ADR-001 (JWT)، ADR-005 (FastAPI)، ADR-007 (Firebase fallback).
