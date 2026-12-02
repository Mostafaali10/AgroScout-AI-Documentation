# AgroScout AI / Growly AI: System Design Document (SDD)
Status: Draft    Owner: Backend lead (الكل بيراجع)    Version: 0.7    Date: 2026-12-03 (مراجعة الـ SDD: 5 مشاكل + حاجات صغيرة، ثم مطابقة الـ PRD الجديد، ثم الرسمات: ألوان + معرض، ثم الكاميرا جوه الـ App وحد العناصر 12)
PRD refs: كل الـ PRD (`01-Product-Requirements-Document-PRD`)

## إيه ده

ده الـ SDD بتاع مشروع التخرج، مبني حسب الـ playbook (arc42-lite + C4، Docs-as-code). مش مستند رسمي طويل، هو **العقد** اللي بيربط التراكات الأربعة: Flutter، Backend، AI، Embedded. التركيز على 3 حاجات: رسمة Overview مع جدول Integration، الـ ERD، والـ API contracts.

كل الملفات **Draft**. الـ ADRs كلها **Proposed**: دي اقتراحات، مش قرارات الفريق.

## القاعدة الأولى: الـ PRD هو مصدر الحقيقة

- أي حاجة في الـ SDD لازم ترجع لـ requirement أو TBD في الـ PRD.
- أي TBD في الـ PRD بيفضل TBD هنا. مبيتحولش لقرار من غير ADR والفريق يوافق عليه.
- **استثناء مسجّل (2026-12-01):** مصطفى حسم 6 من الـ 8 OQ (OQ-1، OQ-2 جزئياً، OQ-3، OQ-5، OQ-6، OQ-7). اتسجّلوا Resolved في `scope-and-drivers.md` وفي ADR-005..008 (لسه Proposed). **OQ-4 وOQ-8 لسه مفتوحين**، ومسار الدرون (I7) لسه TBD.
- **استثناء مسجّل (2026-12-02):** مراجعة الـ SDD طلعت 5 مشاكل وحاجات صغيرة، والقرارات اللي اتاخدت فيها مسجّلة في `scope-and-drivers.md` تحت «قرارات 2026-12-02» (D-01..D-06). وبعدها في نفس اليوم جولة مطابقة مع الـ PRD الجديد ضافت D-07..D-10 (تأكيد الإيميل، active farm، حالة معنديش مزرعة، وقاعدة إعادة الإرسال على إنشاء المزرعة). دي القرارات الوحيدة اللي مش جاية من الـ PRD نفسه.
- مفيش تقنية في المستند إلا لو الـ PRD ذكرها أو ADR بيبررها (FastAPI، PostgreSQL، JWT، SQLite، OpenStreetMap، Render/Railway جايين من ADR-001 وADR-004 وADR-005 وADR-007 وحالتهم Proposed؛ الـ LLM والـ RAG بتاع الـ Agent بقى ليهم ADR-009).

## الفولدر ده هو الـ SDD في الـ repo (2026-12-02)

المستند ده بقى هو محتوى فولدر `02-System-Design-Document-SDD` في الـ repo. الفولدر اللي كان قبله كان placeholder مولّد: `openapi.yaml` فيه 3 عمليات بس، و12 رسمة `.drawio` كل واحدة 8 خلايا، ونصوص 400-1200 بايت للقسم، وكلها بتقول إن الـ inference بيحصل على الموبايل بـ TFLite وبتتكلم عن rover وmTLS. ده كله بيتعارض مع الـ PRD. الفولدر القديم اتشال، وكل حاجة فيه ليها مكان هنا:

| كان في الفولدر القديم | بقى هنا |
| :-- | :-- |
| `06-API-Architecture/openapi.yaml` (3 عمليات) | `03-api/openapi.yaml` (39 path، 53 operation) |
| `06-API-Architecture/api-*.md` | `03-api/conventions.md` + `01-integration/contracts/I9-core-api.md` |
| `07-Security-Architecture/authentication-authorization.md` (mTLS rover) | `06-cross-cutting/auth-and-roles.md` |
| `05-Data-Architecture/*` | `02-data/erd.md` + `02-data/data-dictionary.md` |
| `03-System-Integration-Architecture/*` | `01-integration/integration-table.md` + الـ contracts |
| `08-Deployment-Architecture/*` | `06-cross-cutting/deployment.md` |
| `09-UML-Technical-Diagrams/*.drawio` | رسمات Mermaid جوه الملفات نفسها (D1..D13)، وفهرسها في `00-overview/diagram-gallery.md` |
| `10-Architecture-Decisions/*` | `07-adr/ADR-001..009` |
| `01-System-Overview/*`, `02-System-Architecture/*`, `04-Software-Architecture/*` | `00-overview/*` |

أي حد عنده لينك قديم لملف جوه الفولدر القديم، مكانه في الجدول ده. التاريخ في git بيحفظ النسخة القديمة لو احتاجها حد.

## الفريق وملكية الـ tracks (6 طلبة)

| Track | العدد | ملكيته في الـ SDD | اللون في الرسمات | اسم الـ owner |
| :-- | :-: | :-- | :-- | :-- |
| Flutter | 2 | App، Local DB، Sync Queue، D5، D8، I1، I6، I8، ADR-004، ADR-007 | أزرق | TBD |
| Backend | 1 (مبتدئ) | Backend، Database، Object Store، D2، D3، API، I2، I6، I9، I10، deployment، ADR-001، ADR-005، ADR-006 | أخضر | TBD |
| AI | 2 | AI Service، AI Agent، D7، I4، I5، ADR-003، ADR-009 | برتقالي | TBD |
| Embedded | 1 | ESP32 Node، D6، I3، ADR-002، ADR-006 | بنفسجي | TBD |

أسماء الأعضاء ماتكتبتش لأنها مش في الـ PRD. تتملى عند أول review.

## حالة كل ملف

| الملف | المرحلة | الـ Owner | الحالة |
| :-- | :-- | :-- | :-- |
| `README.md` | 8 | Backend lead | Draft |
| `00-overview/scope-and-drivers.md` | 0 | الكل | Draft |
| `00-overview/context.md` (D1) | 1 | Backend lead | Draft |
| `00-overview/overview.md` (D2 + جدول I1-I10) | 2 | Backend lead + كل track | Draft |
| `00-overview/diagram-gallery.md` | 0 | Backend lead | Draft |
| `01-integration/integration-table.md` | 2 | Backend lead | Draft |
| `01-integration/contracts/I1, I2, I3, I4, I5, I6, I9, I10` | 4 | owner كل contract | Draft (Confirmed أو Resolved) |
| `02-data/erd.md` (D3) | 3 | Backend + Flutter | Draft |
| `02-data/data-dictionary.md` | 3 | Backend + Flutter | Draft |
| `03-api/conventions.md` | 4 | Backend | Draft |
| `03-api/openapi.yaml` | 4 | Backend | Draft (OpenAPI 3.0.3 valid، متراجع آلياً 2026-12-02) |
| `04-flows/D4-image-to-result.md` | 5 | Flutter + Backend + AI | Draft |
| `04-flows/D5-offline-sync.md` | 5 | Flutter | Draft |
| `04-flows/D6-telemetry.md` | 5 | Embedded | Draft |
| `04-flows/D7-ai-agent.md` | 5 | AI | Draft |
| `04-flows/D8-sync-state-machine.md` | 5 | Flutter | Draft |
| `06-cross-cutting/auth-and-roles.md` | 7 | Backend | Draft |
| `06-cross-cutting/errors.md` | 7 | Backend | Draft |
| `06-cross-cutting/deployment.md` (D13) | 7 | Backend | Draft |
| `07-adr/ADR-001..009` | 8 | حسب الـ ADR | Proposed (ADR-002 وADR-004: Superseded جزئياً) |
| `08-traceability/matrix.md` | 8 | الكل | Draft (2026-12-02) |

## سجل التغييرات

| الإصدار | التاريخ | اللي اتغير |
| :-- | :-- | :-- |
| 0.1 | 2026-12-01 | النسخة الأولى اللي اتبنت من الـ PRD (مراحل 0..8). |
| 0.2 | 2026-12-01 | قرارات OQ-1/2/3/5/6/7: الـ sensors مستقلة، الـ risk ratio بقى TBD-RISK-01، وتصحيح `recorded_at` المركّب في `sensor_readings`. |
| 0.3 | 2026-12-02 | مراجعة كاملة: (1) `POST /farms` بقى transaction بيفحص الهوية بس فمفيش 403 لأول مستخدم، و`x-roles` بقى ليها قاموس؛ (2) اتشال اختصار `Uploading → Completed` من D8؛ (3) اتكتبت مصفوفة التتبع كاملة في `08-traceability/matrix.md`، وعلامات الصح في الـ README بقت مطابقة للواقع؛ (4) اتضافوا password reset، قايمة conversations للشات، `PATCH`/`DELETE` للـ sensor nodes، و`409`/`401` للـ register والـ login؛ (5) الـ disclaimer بقى حقل في `detections`؛ وحاجات صغيرة: `x-status` اتشال، `DetectionSource` اتصلحت، بانرات Superseded على ADR-002/004، ADR-009 للـ AI Agent. |
| 0.4 | 2026-12-02 | مطابقة الـ PRD الجديد: (1) `POST /auth/email-verification/resend` + `users.email_verified_at` (FR-AUTH-05)؛ (2) `GET/PUT /farms/active` + `users.active_farm_id` وحالة `404 NO_ACTIVE_FARM` (FR-FRM-04، FR-FRM-05)؛ (3) قاعدة مفيش retry تلقائي على `POST /farms` والأول قراءة `GET /farms` (FR-FRM-06)؛ (4) قسم دورة حياة الـ session والأربع نقط بتاعة FR-AUTH-08 في `auth-and-roles.md`؛ (5) المصفوفة بقت فيها FR-AUTH-01..08 وFR-FRM-05/06 واتشال FR-SETT-02؛ (6) الفولدر ده بقى هو الـ SDD في الـ repo بدل الـ placeholder. |
| 0.5 | 2026-12-03 | (1) جولة إزالة المعطّلات: `PUT /detections/{id}/review` و`detection_reviews` اتشالوا (D-13)، تفاصيل التشخيص بترجع `nearby_readings` (D-12)، الـ QR بقى عملية الربط بـ `hardware_id` + `409 NODE_ALREADY_PAIRED` (D-14)، `AssignmentRole` من غير owner (D-15)، والداشبورد بلا priority/severity (D-11). (2) جولة تأكيد الإيميل: `POST /auth/email-verification/confirm` + `400 VERIFICATION_TOKEN_INVALID`، فدورة FR-AUTH-05 اتقفلت (D-16). |
| 0.6 | 2026-12-03 | الرسمات: ألوان ثابتة في التسع (D3 وD4–D8 كانوا من غير لون)، و`00-overview/diagram-gallery.md` فهرس كل الرسمات وألوانها، واتشالت ملفات StarUML لأنها كانت نسخة قديمة من D1 وD2 وD3. |
| 0.7 | 2026-12-03 | (1) الكاميرا بقت جوه صندوق الـ App في D1 وD2 بلون Flutter بدل ما كانت صندوق خارجي بلون Embedded، والـ I6 بقى رايح للـ App وبعده I1 زي الـ contract (السبب: `context.md` نفسه بيقول إنها جزء من الـ App، والـ integration table بيقول «عن طريق App»)؛ (2) حد عناصر الرسمة بقى 12 بدل 10 في `deployment.md` لأن D2 بيرسم 12 عنصر من غير ما يتشال interface؛ (3) `UC-05` بقى ليه ملف مواصفات في الـ PRD. |

**قاعدة الإصدارات:** رقم `Version` في أول كل ملف = إصدار **الملف نفسه** (بيزيد لما الملف يتغير). رقم الإصدار في الـ README = إصدار **المجموعة**. اللي مش اتغير في 0.3 لسه على 0.1، وده مقصود مش سهو.

## مش مكتوب لسه (عن قصد)

| الملف / الرسمة | Owner | ليه لسه |
| :-- | :-- | :-- |
| `05-tracks/flutter` + **D9** Flutter layers (C4-L3) | Flutter | الـ internals بيرسمها صاحب الـ track بعد الـ contracts (المرحلة 6) |
| `05-tracks/ai` + **D10** AI pipeline | AI | نفس السبب. ومعتمدة على OQ-4 |
| `05-tracks/embedded` + **D11** Firmware cycle | Embedded | نفس السبب. ومعتمدة على OQ-6 |
| `05-tracks/backend` + **D12** Backend components | Backend | نفس السبب |
| Contract لـ I7 (الدرون) | Backend / Flutter | الـ Status لسه TBD، فمفيش contract (القاعدة 5 في الـ playbook). I8 اتحسم من غير contract (ADR-007) |
| ADR لمسار الدرون (OQ-2) | Backend + Flutter | لسه TBD |
| الـ sensor-derived risk ratio (**TBD-RISK-01**) | مصطفى (بحث) + Backend | الـ PRD بيطلبه، لكن المعادلة والـ thresholds والـ calibration لكل نوع تربة لسه مش معروفين. متسجل في `00-overview/scope-and-drivers.md`، ومفيش endpoint ولا عمود ولا حقل |

## ترتيب القراءة

1. `00-overview/scope-and-drivers.md` ثم `context.md` ثم `overview.md`.
2. `01-integration/integration-table.md` وبعدها الـ contract بتاع الـ track بتاعك.
3. `02-data/erd.md` ثم `03-api/conventions.md` و`openapi.yaml`.
4. `04-flows/` ثم `06-cross-cutting/` ثم `07-adr/` (ADR-005 لـ 009 هم قرارات 2026-12-01 و2026-12-02).
5. `08-traceability/matrix.md` قبل أي review: منه بتعرف مطلبك فين.

## الأسماء الثابتة

نفس الاسم لنفس الشيء في كل الملفات والرسمات: **Backend** (مش Server)، **App**، **AI Service**، **AI Agent**، **ESP32 Node**، **Local DB**، **Database**، **Object Store**.

> **ملفات StarUML اتشالت (2026-12-03):** `agroscout-sdd.mdj` و`agroscout-sdd-model-only.mdj` كانوا نسخة StarUML من D1 وD2 وD3. الرسمات بقت Mermaid في مكانها، والنسخة دي كانت لسه فيها `detection_reviews` و`users` من غير الأعمدة الجديدة — يعني كانت بتقول حاجة غير اللي المستند بيقوله. اتشالوا من الفولدر، والتاريخ في git بيحفظهم لو احتاجهم حد.

## ألوان الرسمات

Flutter أزرق (ومنه الكاميرا، لأنها جوه الـ App)، Backend أخضر، AI برتقالي، Embedded بنفسجي، الباقي رمادي. سهم متصل = Confirmed في الـ PRD أو Resolved بقرار 2026-12-01، سهم متقطع = TBD (I7 بس). الرسمات Mermaid، كل واحدة أقل من 25 عنصر والـ containers فيها 12 كحد أقصى (السبب في `06-cross-cutting/deployment.md`)، وتتعرض في GitHub أو أي viewer بيدعم Mermaid. اللون مكتوب جوه الرسمة نفسها (`classDef` للـ flowcharts، `box` للـ sequence، `themeVariables` للـ ERD)، وفهرس كل رسمة وألوانها في `00-overview/diagram-gallery.md`.

## Checklist الإنجاز (playbook §12) حالياً

- [x] كل FR وNFR مربوط بعنصر SDD — `08-traceability/matrix.md` (2026-12-02).
- [x] كل سهم بين تراكين له I-number وصف في الجدول وowner. (I7 موصوف في الجدول بحالة TBD ومفيش contract ليه — ده اللي القاعدة 5 بتطلبه)
- [x] كل TBD في الـ PRD إما ADR أو مكتوب TBD صراحة.
- [ ] شخص من برّه الفريق قرا D2 وفهم النظام في 5 دقايق (لسه).
- [ ] Flutter جرّب mock من الـ OpenAPI (لسه).
- [x] مفيش تقنية في الـ SDD مش في الـ PRD إلا بـ ADR.
- [x] الرسمات والجداول بنفس الأسماء والألوان.
