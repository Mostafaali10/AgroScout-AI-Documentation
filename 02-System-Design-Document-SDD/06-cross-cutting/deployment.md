# D13: Deployment (Simple)
Status: Draft    Owner: Backend    Version: 0.3
Updated 2026-12-01 (OQ-5/6) و2026-12-02 (SMTP الـ password reset) و2026-12-03 (حد عناصر الرسمة بقى 12)
PRD refs: OQ-5, CAP-AI-01, CAP-AI-05, NFR-PERF-02

## السؤال اللي الرسمة بتجاوب عليه

إيه اللي بيشتغل فين؟

> الـ Backend بقى FastAPI (OQ-5، ADR-005). الـ hosting لسه TBD. ده الشكل المقترح في ADR-001 وحالته Proposed.

```mermaid
flowchart LR
  app["App<br/>on phone"]:::flutter
  esp["ESP32 Node"]:::embedded
  container["Container<br/>FastAPI Backend + AI Service + background worker"]:::backend
  db[("Database<br/>PostgreSQL")]:::backend
  store[("Object Store<br/>images")]:::backend
  agent["AI Agent<br/>hosting TBD"]:::ai
  maps["Map Provider"]:::other

  app -->|"HTTPS (I1, I2, I9, I10)"| container
  esp -->|"I3 (HTTP POST, 5-15 min)"| container
  container --> db
  container --> store
  container -.->|"I5 (TBD)"| agent
  app -->|"I8 (OSM tiles)"| maps

  classDef flutter fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef backend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef ai fill:#FFE8CC,stroke:#E07B00,color:#5A2E00
  classDef embedded fill:#EBDDF7,stroke:#7B3FB5,color:#34144F
  classDef other fill:#EEEEEE,stroke:#777777,color:#222222
```

**Legend**: متصل = Confirmed أو Resolved أو جزء من الاقتراح الأساسي. متقطع = TBD (I5 بس). عدد العناصر: 7 (الحد 12).

**حد الـ 12 عنصر (2026-12-03):** الرقم اللي كان مكتوب هنا 10، واتغيّر لـ 12 لأن D2 بيرسم 12 عنصر بشكل شرعي: 6 containers جوه النظام (App، Backend، Database، Object Store، AI Service، AI Agent) + الكاميرا والـ Local DB جوه صندوق الـ App + ESP32 + الدرون + الـ Map Provider + المستخدم. مفيش اتنين فيهم يتدمجوا من غير ما يتشال interface أو container حقيقي، فالحد بقى 12 وD13 (7 عناصر) وD1 (7 برّه الحدود + 3 جوه) تحته.

PRD refs: فوق. Owner: Backend.

## الشكل المقترح

- **Container واحد** على Render **أو** Railway (الاختيار TBD). جواه الـ Backend والـ AI Service (كـ module بنفس الـ process) والـ background worker.
- **Postgres واحد** managed من نفس المزوّد.
- **Object Store واحد** للصور (المزوّد TBD). السبب: الـ filesystem في الـ container مؤقت، وأي صورة تتخزن عليه ممكن تضيع مع إعادة التشغيل.
- **مفيش broker (MQTT) ولا websocket server** (ADR-006). الـ ESP32 بيعمل POST كل 5 لـ 15 دقيقة، والـ App بيعمل polling كل 10 لـ 15 ثانية طول ما شاشة المراقبة مفتوحة. الـ traffic ده كله HTTP عادي على نفس الـ container.
- مفيش load balancer، ولا queue منفصلة، ولا cache، ولا Kubernetes. الـ PRD مش بيطلب أي منهم (playbook §13).

## الـ configuration

كلها environment variables في الـ container (مش في الـ repo): عنوان الـ Database، بيانات الـ Object Store، سر توقيع الـ JWT، مسار ملفات الـ Model، عنوان الـ AI Agent، والنص القياسي للـ disclaimer (`DISCLAIMER_TEXT`). الأسماء بيحددها الـ Backend owner.

**SMTP الـ password reset (2026-12-02):** `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`. أي مزوّد SMTP بخطة مجانية يكفي (Brevo أو Gmail SMTP مثلاً) — المزوّد TBD والشرط إنه مجاني، والحد اليومي للمزوّد لازم يتأكد قبل الاستخدام. لو الـ SMTP مش متظبط في بيئة التطوير، الـ Backend بيسجّل إن الطلب حصل في الـ logs وبس (من غير الـ token)، فالـ flow ميتعطّلش.

## الـ worker والـ restarts

الـ worker بيشتغل في نفس الـ process. لو الـ container اتعمله restart والـ inference شغال، السجل يفضل `processing`. لذلك عند الـ startup الـ Backend بيدوّر على سجلات `processing` ويعيد تشغيلها (الصورة متخزنة، فالإعادة آمنة). ده بيغني عن queue منفصلة.

## الـ Health check

`GET /health` (موجود في openapi).

## المخاطر والقيود (مش متحقق منها في المستند ده)

| الخطر | الأثر | الخطوة |
| :-- | :-- | :-- |
| الـ inference على CPU | بطيء، خصوصاً لو الموديل كبير | قياس زمن الـ inference بالموديل المختار قبل ما نقفل الـ hosting. GPU مش في الشكل ده (CAP-AI-05 سايبها TBD) |
| الـ plans المجانية ممكن توقف الـ container لو مفيش استخدام أو تحدّ الذاكرة | الـ ESP32 والـ App يلاقوا الـ Backend بطيء أول طلب، وممكن الموديل ميتحمّلش. الـ ESP32 بيبعت كل 5 لـ 15 دقيقة وبينام، فلازم نتأكد إن الـ node بيستحمل أول طلب بطيء | **مراجعة حدود الـ plan الحالية عند الاختيار.** الأرقام دي بتتغير ومش متحقق منها هنا |
| الـ backups | مش متحددة | تتحقق من خيارات الـ Postgres المُدار عند اختيار المزوّد |
| الـ CI/CD والـ environments (dev / staging) | مش محددة | TBD (Backend owner) |

## الـ TBDs المفتوحة

Render أم Railway، مزوّد الـ Object Store، CPU مقابل GPU للـ AI Service، مكان الـ AI Agent (LLM)، الـ CI/CD، الـ domain والشهادة.

## الـ ADRs المرتبطة

ADR-001 (الشكل والـ hosting)، ADR-003 (inference).
