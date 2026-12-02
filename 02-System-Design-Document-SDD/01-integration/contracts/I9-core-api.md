# I9: App → Backend (Core API)
Status: Draft    Owner: Backend    Version: 0.4.1 (contract)
Updated: 2026-12-03 (ربط العُقد بالـ QR بـ `hardware_id`، والقراءات القريبة في تفاصيل التشخيص، ومراجعة التشخيص خرجت من الـ contract، و`POST /auth/email-verification/confirm` قفل دورة تأكيد الإيميل)
PRD refs: FR-AUTH-01..08, FR-FRM-01..06, FR-MSN-01..04, FR-HIST-01..03, FR-ANL-01..04, FR-SETT-01/04, FR-AGT-01..05, FR-DASH-01..05, FR-MON-01..06

## الغرض

باقي الـ API: auth، farms وfields، missions، history، analytics، chat. المصدر الكامل: `03-api/openapi.yaml`. القواعد العامة (pagination، errors، versioning) في `03-api/conventions.md`.

## المجموعات

| المجموعة | أمثلة | Roles |
| :-- | :-- | :-- |
| Auth | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/password-reset/request`, `/auth/password-reset/confirm`, `/auth/email-verification/resend`, `/auth/email-verification/confirm` (`{token}` ← `UserProfile`، `400 VERIFICATION_TOKEN_INVALID`)، `GET/PATCH /me` | `public` أو `authenticated` (مفيش شرط عضوية). التأكيد مش بوابة على أي عملية |
| Farms + Members | `/farms`, `/farms/active`, `/farms/{farm_id}/members` | حسب `auth-and-roles.md`. `GET/PUT /farms/active` بيقف عند الهوية + عضوية المزرعة المطلوبة |
| Fields | `/farms/{farm_id}/fields`, `/fields/{field_id}` | Owner, Farm Manager |
| Missions | `/farms/{farm_id}/missions`, `/missions/{mission_id}` | Owner, Farm Manager, Agronomist (إنشاء) |
| History | `GET /farms/{farm_id}/detections` + filters، و`GET /detections/{detection_id}` بيرجع `nearby_readings` (نافذة حول `captured_at`، قراءة وقت الطلب) | الكل |
| Analytics | `/farms/{farm_id}/analytics/trends`, `/pathogens`, `/hotspots` | Owner, Farm Manager, Agronomist, Worker (قراءة فقط) |
| Chat | `POST /farms/{farm_id}/chat/messages`, `GET /farms/{farm_id}/chat/conversations`, `GET …/conversations/{id}/messages` | الكل |
| Sensors | `GET/POST /fields/{field_id}/sensor-nodes`, `PATCH/DELETE …/sensor-nodes/{node_id}`. الـ `POST` هو عملية الربط (FR-MON-06): بياخد `hardware_id` المقروء من الـ QR، والكود المكرر بيرجع `409 NODE_ALREADY_PAIRED` | قراءة: الكل. كتابة: Owner, Farm Manager |

## مثال: login

```json
// POST /api/v1/auth/login
{ "email": "user@example.com", "password": "********" }
```

```json
// 200
{ "access_token": "<jwt>", "refresh_token": "<refresh-token>", "token_type": "Bearer", "expires_in": 0 }
```

`expires_in` = القيمة TBD (الـ Backend owner بيحددها). الرقم 0 هنا شكلي.

## مثال: خطأ

```json
{ "error": { "code": "FORBIDDEN", "message": "role not allowed", "details": [], "request_id": "req_03" } }
```

## قواعد

1. أي endpoint بيتعامل مع farm بيتأكد من عضوية المستخدم، ولو مش عضو بيرجّع 404. الاستثناء الوحيد: العمليات اللي `x-roles` بتاعتها `authenticated` (زي `POST /farms`) بتتفحص بالهوية بس، لأن المزرعة لسه مش موجودة. الترتيب الكامل في `06-cross-cutting/auth-and-roles.md`.
2. `x-roles` قيمها: `public` / `authenticated` / `node` / أسماء الأدوار الأربعة.
2. الـ responses بتحتوي codes مش نصوص مترجمة (NFR-USE-01).
3. أي تغيير في الـ openapi.yaml يعدي على Flutter قبل الدمج.
