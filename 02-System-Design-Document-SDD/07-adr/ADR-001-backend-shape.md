# ADR-001: Backend Shape
Status: Proposed     Date: 2026-12-01     Owner: Backend     Version: 0.1
PRD refs: OQ-5, CAP-AI-01, NFR-REL-02, FR-FRM-03, FR-SETT-04

> ده اقتراح مش قرار. الفريق هو اللي يوافق عليه.

> **تحديث 2026-12-01:** الـ framework اتحسم: **FastAPI** (OQ-5، ADR-005). باقي الاقتراح (PostgreSQL، JWT، modular monolith، Render/Railway) لسه Proposed. الخيار B (Supabase كـ Backend) مش هو الاختيار. المسار الوسط (Supabase كـ Postgres وStorage مُدار بس) لسه مش متقرر.

## السياق

الـ PRD سايب الـ Backend stack مفتوح (OQ-5): الـ framework، قاعدة البيانات، object storage، الـ hosting. الـ Backend engineer واحد ومبتدئ، والمشروع تخرج بمدة محدودة. اللي لازم الـ Backend يعمله حسب الـ PRD:

- auth وأدوار وعزل بين المزارع،
- استقبال صور idempotent واستدعاء AI Service،
- تخزين readings من الـ ESP32 Node،
- analytics بسيطة، وتوليد PDF،
- وسيط للـ AI Agent.

مفيش في الـ PRD حاجة بتحتاج scale مستقل لأي جزء (playbook قرار 5).

## الخيارات

### A. Modular monolith: FastAPI + PostgreSQL + JWT، container واحد

Backend واحد بـ Python (نفس لغة فريق الـ AI) مقسّم لـ modules (auth, farms, detections, sensors, chat, reports). Postgres للداتا وObject Store للصور. الـ AI Service module في نفس الـ process.

- **بيدّي**: تحكم كامل في الـ idempotency والـ sync والـ PDF والـ roles. لغة واحدة مع الـ AI Service فمفيش سيرفر تاني. الـ business logic قابلة للـ unit test.
- **بيكلّف**: الـ Backend engineer لازم يكتب ويصون auth وrole checks وupload handling بنفسه، وده أكبر مصدر ممكن يطلع منه bug أمني عند مبتدئ.

### B. Supabase (auth + storage + Postgres في مكان واحد)

الـ App يتكلم مع Supabase مباشرة في معظم الحالات.

- **بيوفّر**: signup/login/refresh جاهزين، storage مع access rules، Postgres مُدار، وREST تلقائي على الجداول. ده بيشيل أكتر حتة بتتعب مبتدئ (auth وإدارة السيرفر الأساسية).
- **بيخبّي**: 
  1. **الصلاحيات بتتحوّل لـ SQL policies** (row-level security). عزل المزارع (FR-FRM-03) والأدوار الأربعة لازم تتكتب كـ policies، وده أصعب في الـ debugging والـ testing من كود Python عادي.
  2. **لسه محتاجين سيرفر**: الـ AI Service (Python) والـ PDF والـ AI Agent proxy مش هيشتغلوا جوه Supabase. يعني هنفضل نشغّل Backend تاني، فالنتيجة أنظمة اتنين مش واحد.
  3. الـ idempotency بـ `client_uuid` والـ state machine محتاجين منطق server-side برضه.
  4. الـ schema والـ policies والـ limits بتتحكم فيها منصة خارجية. لازم نتحقق من حدود الـ plan المجاني الحالية قبل الاعتماد عليه (مش متحقق منها هنا).
  5. الربط بالمنصة: الخروج منها لاحقاً بيكلّف شغل.

### C. Firebase (Auth + Storage + Firestore)

الـ PRD بيذكر Firebase كـ TBD (OQ-7). مش مناسب كـ Backend أساسي هنا: الداتا في الـ ERD علاقية (farms ← fields ← detections) والـ analytics (group by يوم / مرض / field) أسهل بكتير على SQL. ممكن يفضل مرشح لـ push notifications فقط، وده قرار منفصل (OQ-7).

## القرار المقترح (التوصية)

**الخيار A**: modular monolith بـ FastAPI + PostgreSQL + JWT، container واحد على Render أو Railway (D13)، وObject Store للصور.

السبب: الـ Backend محتاج منطق مخصص (idempotency، roles، AI orchestration، PDF) وكله بيتكتب بـ Python على أي حال، ومعاه الـ AI Service. B بيشيل الـ auth بس وبيدّي بدلها عبء الـ RLS.

**المسار الوسط لو الـ Backend engineer اتأخر**: نستخدم Supabase كـ **Postgres + Storage مُدار بس**، ونفضّل الـ FastAPI والـ JWT زي ما هو. بنوفّر إدارة الـ database والـ storage من غير ما نتنازل عن الـ logic. ده بيتراجع عنه الفريق في نقطة المراجعة تحت.

## النتايج

**إيجابية**
- Backend واحد وdeployment واحد (D13)، ومفيش حاجة تنقسم قبل ما الحمل يطلب.
- نفس الـ API والـ OpenAPI شغالين مهما كان الـ hosting.
- الـ idempotency (NFR-REL-02) والـ roles (§4 F19) بيتختبروا بـ unit tests عادية.

**سلبية / بنتحملها**
- الـ Backend owner لازم يكتب auth ويتأكد منه. الحل: استخدام مكتبات جاهزة ومراجعة الكود من عضو تاني، وعدم اختراع crypto.
- لو الحمل زاد كتير هنضطر نقسّم (playbook قرار 5).
- الـ AI Service على CPU في نفس الـ container (ADR-003، D13).

## نقطة المراجعة

لو لحد نهاية الـ milestone الأول (المتفق عليه في الفريق) الـ auth والـ farms والـ detections مش شغالين، نرجع لـ B أو للمسار الوسط.

## ADRs مرتبطة

ADR-003 (AI Service في نفس الـ container)، ADR-002 (telemetry endpoint).
