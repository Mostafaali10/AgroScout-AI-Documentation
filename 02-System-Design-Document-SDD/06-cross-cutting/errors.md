# Error Handling
Status: Draft    Owner: Backend    Version: 0.4
Updated: 2026-12-03 (NODE_ALREADY_PAIRED لربط العُقد بالـ QR، FR-MON-06؛ VERIFICATION_TOKEN_INVALID لدورة تأكيد الإيميل، FR-AUTH-05)
PRD refs: NFR-REL-02, NFR-REL-03, NFR-USE-01, FR-SYNC-03/04, FR-SETT-01, FR-AUTH-05, FR-AUTH-06, FR-FRM-06, FR-MON-06

## الغرض

شكل واحد للأخطاء في الـ API، وإيه اللي الـ App والـ ESP32 Node يعملوه لكل خطأ.

## الشكل

كل خطأ بيرجع بنفس الـ body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "captured_at is required",
    "details": [ { "field": "captured_at", "issue": "required" } ],
    "request_id": "req_01"
  }
}
```

- `code` ثابت ومقروء للآلة. الـ App بيترجمه (عربي / إنجليزي، NFR-USE-01). `message` للمطوّر ومش بيتعرض للمستخدم.
- `request_id` بيتكتب في الـ logs، عشان نربط شكوى مستخدم بسطر في الـ log.
- **`401` مش معناه واحد دايماً.** `UNAUTHENTICATED` معناها الـ token وحش (الـ App يعمل refresh). `INVALID_CREDENTIALS` معناها بيانات الدخول نفسها غلط، وملهاش أي علاقة بالـ token، فمفيش refresh. الاتنين `401` لأن الاتفاقية (`RFC 9110`) بتقول كده، والفرق في الـ `code`.
- **`409 EMAIL_ALREADY_REGISTERED` مش تسريب.** الإيميل مش سر: المستخدم اللي بيسجّل بيعرف لو الإيميل بتاعه مسجّل ولا لأ من شاشة الـ login أصلاً. الـ `POST /auth/password-reset/request` بالعكس بيرجّع `202` دايماً ومبيقولش حاجة، عشان مايتحولش لأداة اكتشاف حسابات.

## الأكواد

| HTTP | code | معناه | الـ App يعيد؟ |
| :-- | :-- | :-- | :-- |
| 400 | BAD_REQUEST | طلب مش مفهوم (JSON باظ) | لا |
| 400 | RESET_TOKEN_INVALID | token الـ reset غلط أو منتهي أو مستخدم قبل كده | لا. يطلب reset جديد |
| 400 | VERIFICATION_TOKEN_INVALID | token تأكيد الإيميل غلط أو منتهي أو مستخدم قبل كده (FR-AUTH-05) | لا. يطلب تنبيه جديد من البانر |
| 401 | UNAUTHENTICATED | token مفقود أو منتهي أو مبطّل | refresh مرة، ثم login |
| 401 | INVALID_CREDENTIALS | إيميل أو باسورد غلط في `POST /auth/login` | **لا refresh**. يعرض رسالة ويخلي المستخدم يعيد الكتابة |
| 403 | FORBIDDEN | الدور مش مسموح | لا |
| 404 | NOT_FOUND | مش موجود، أو المستخدم مش عضو في المزرعة | لا |
| 404 | NO_ACTIVE_FARM | المستخدم مش عضو في أي مزرعة (`GET /farms/active`). دي مش حالة خطأ في الحقيقة، دي حالة «معنديش مزرعة» | لا. يعرض شاشة إنشاء مزرعة |
| 409 | CLIENT_UUID_CONFLICT | نفس `client_uuid` على field تاني | لا (bug) |
| 409 | EMAIL_ALREADY_REGISTERED | الإيميل مستخدم في `POST /auth/register` | لا. رسالة على حقل الإيميل |
| 409 | CONFLICT | تعارض تاني (مثلاً اسم محجوز) | لا |
| 409 | NODE_ALREADY_PAIRED | الـ `hardware_id` المقروء من الـ QR مربوط بنود تاني (FR-MON-06) | لا. يعرض إن العقدة مربوطة خلاص، ويخلي المستخدم يمسح كود تاني أو يفتح النود الموجودة |
| 413 | PAYLOAD_TOO_LARGE | الصورة أكبر من الحد (TBD) | لا |
| 415 | UNSUPPORTED_MEDIA_TYPE | صيغة صورة مش مدعومة | لا |
| 422 | VALIDATION_ERROR | حقل ناقص أو قيمة غلط | لا |
| 422 | NO_DATA_IN_RANGE | تقرير من غير بيانات | لا |
| 429 | RATE_LIMITED | (لو اتفعّل rate limit، TBD) | بعد مهلة |
| 500 | INTERNAL_ERROR | خطأ في الـ Backend | نعم، backoff |
| 500 | REPORT_FAILED | فشل توليد PDF | نعم، يدوي |
| 502/503 | AGENT_UNAVAILABLE | الـ AI Agent مش متاح | نعم، يدوي |
| 503 | SERVICE_UNAVAILABLE | الـ Backend مش جاهز (مثلاً startup) | نعم، backoff |

## فشل `POST /farms` من غير رد واضح (FR-FRM-06)

إنشاء المزرعة مش idempotent (مفيش idempotency key). فأي فشل مش معروف نتيجته **مش** بيتعامل كفشل، عشان لو الـ App بعت تاني ممكن يبقى فيه مزرعتين من نية واحدة:

| الحالة | الـ App يعمل إيه |
| :-- | :-- |
| `201` | اتعملت. يفتحها |
| `401` | التوكن. refresh مرة، وبعد كده login |
| `422` | الطلب نفسه غلط. رسالة على الحقل، ومفيش إعادة |
| `5xx`، timeout، اتصال اتقطع | **مفيش إعادة تلقائية**. يقرا `GET /farms` تاني، يدوّر على المزرعة، ولو لقاها يفتحها ويقول للمستخدم إنها اتعملت؛ لو مش موجودة يعرض «إعادة المحاولة» والمستخدم هو اللي يدوس |

القاعدة على الـ App مش على الـ Backend: الـ Backend مبيعرفش إن العميل شك في النتيجة. عشان كده الحل قراءة القائمة قبل أي إعادة إرسال، مش retry أعمى. نفس القاعدة في `06-cross-cutting/auth-and-roles.md` وفي وصف العملية في `03-api/openapi.yaml`.

## أخطاء الـ AI (جوه الـ detection مش في الـ HTTP)

الـ POST بيرد 202 قبل الـ inference، فخطأ الـ AI مش بيظهر كـ HTTP error. بيظهر في السجل:

| failure_code | معناه |
| :-- | :-- |
| INFERENCE_FAILED | الـ AI Service رجّع خطأ (`MODEL_ERROR`) |
| INFERENCE_TIMEOUT | الـ timeout (القيمة TBD) |
| UNSUPPORTED_IMAGE | الصورة متفكّتش |

الحالة `failed` في الـ detection + `failure_code`. الـ App يعرض Failed (NFR-REL-03) ويعمل retry بنفس `client_uuid`.

## الـ ESP32 Node (I3)

| HTTP | الـ node يعمل إيه |
| :-- | :-- |
| 201 | عادي |
| 401 | يقف عن الإرسال. المفتاح غلط أو الـ node اتلغى |
| 422 | يتجاهل القراءة دي (فيها قيمة غلط) |
| 5xx / مفيش رد | يحاول في الدورة اللي بعدها. هل يخزّن القراءة (buffer)؟ قرار الـ Embedded |

## الـ TBDs المفتوحة

حد الـ rate limit، الـ timeout للـ inference، حجم الصورة الأقصى.

## الـ ADRs المرتبطة

ADR-001.
