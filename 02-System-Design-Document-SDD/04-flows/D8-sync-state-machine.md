# D8: Sync Lifecycle (State Machine)
Status: Draft    Owner: Flutter    Version: 0.3
Updated: 2026-12-02 (اتشال اختصار `Uploading → Completed`؛ المسار بقى متسلسل زي FR-SYNC-03 وAC-06.3) و2026-12-03 (ألوان الحالات)
PRD refs: FR-SYNC-03, FR-SYNC-04, FR-SYNC-05, NFR-REL-03

## السؤال اللي الرسمة بتجاوب عليه

إيه الحالات الخمسة اللي كل عنصر في الـ queue بيمر بيها، وإيه اللي بينقله من واحدة للتانية؟

```mermaid
stateDiagram-v2
  classDef onDevice fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef onBackend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef failed fill:#FBE3E3,stroke:#C0392B,color:#5A1414
  class PendingUpload,Uploading onDevice
  class Processing,Completed onBackend
  class Failed failed

  [*] --> PendingUpload : photo saved to Local DB
  PendingUpload --> Uploading : network up, queue picks item
  Uploading --> Processing : 202, or 200 with status processing or completed
  Uploading --> Failed : timeout or error
  Uploading --> PendingUpload : app restart
  Processing --> Completed : result stored (server returned completed)
  Processing --> Failed : server inference failed
  Failed --> PendingUpload : retry with same client_uuid
  Completed --> [*]

  PendingUpload : Pending Upload
  Uploading : Uploading
  Processing : Processing
  Completed : Completed
  Failed : Failed
```

**Legend**: 5 حالات بالظبط زي FR-SYNC-03. اللون: أزرق = الحالة على الموبايل (`pending_upload`, `uploading`)، أخضر = عند الـ Backend (`processing`, `completed`)، أحمر = `failed`. الأسماء المعروضة للمستخدم: Pending Upload, Uploading, Processing, Completed, Failed. الـ codes في الـ API والـ DB: `pending_upload`, `uploading`, `processing`, `completed`, `failed`.

PRD refs: فوق. Owner: Flutter.

## جدول الانتقالات

| من | إلى | الشرط |
| :-- | :-- | :-- |
| (جديد) | Pending Upload | الصورة اتحفظت في Local DB |
| Pending Upload | Uploading | فيه شبكة والـ queue وصل لدور العنصر |
| Uploading | Processing | الـ Backend رد `202`، أو رد `200` بحالة `processing`، أو رد `200` بحالة `completed` (retry لسجل خلص قبل كده) |
| Uploading | Failed | timeout أو خطأ شبكة أو خطأ من الـ Backend |
| Uploading | Pending Upload | الـ App اتقفل أثناء الرفع (recovery عند الفتح) |
| Processing | Completed | النتيجة اتخزنت. الـ GET رجّع `completed`، أو الـ `200` رجّع `completed` فالعنصر عدّى الخطوتين ورا بعض |
| Processing | Failed | الـ GET رجّع `failed` |
| Failed | Pending Upload | retry تلقائي أو يدوي بنفس `client_uuid` |

**مفيش انتقال تاني غير اللي في الجدول.** أي انتقال مش موجود هنا = bug، وميتنفذش.

## ليه اتشال اختصار `Uploading → Completed` (قرار 2026-12-02)

النسخة السابقة كانت فيها سهم زيادة: `Uploading → Completed` لما الـ Backend يرد `200` بحالة `completed` (يعني العنصر ده اترفع قبل كده وخلص). الاختصار ده كان بيخالف حاجتين:

- **FR-SYNC-03** بيطلب "انتقال متسلسل" بين الخمس حالات.
- **AC-06.3** شرط النجاح بتاعه: "Every sync item logs each of the five states **without illegal state skips**". الاختصار ده هو نفسه الـ skip اللي الـ AC بيمنعه.

**الحل اللي اتاخد:** الـ App بيمر بالحالتين دايماً، بس من غير ما يستنى حاجة. لما الـ `200` يرجع `completed`:

1. `uploading → processing` (الـ Backend قبل العنصر والنتيجة موجودة).
2. النتيجة بتتخزن في Local DB في نفس الدورة.
3. `processing → completed`.

خطوتين ورا بعض في نفس الـ tick، مش خطوة واحدة. مفيش شغل زيادة على الشبكة (مفيش GET إضافي، النتيجة جاية في نفس الـ `200`)، ومفيش skip في السجل. الاختصار كان بيوفّر سطر كود واحد ومكانش بيوفّر أي وقت للمستخدم.

## ملاحظات

1. الـ Backend بيخزّن `processing`, `completed`, `failed` بس (`detections.status`). الحالتين `pending_upload` و`uploading` في الـ App بس، لأن الـ Backend مفيش عنده سجل قبل ما الطلب يوصله.
2. العنصر في أي حالة غير `completed` بيظهر في مؤشر الـ pending على الـ Dashboard (FR-DASH-05).
3. مفيش حالة اسمها "Offline". الـ offline هو `pending_upload` عادي (FR-SYNC-05).
4. كل انتقال بيتكتب في **سجل انتقالات append-only** في Local DB (الاسم والشكل على Flutter track، D9). السجل ده هو اللي بيتقرأ في الـ test، وهو اللي بيخلي AC-06.3 قابل للتحقق.
5. الحالة النهائية `Failed` مش نهائية فعلياً: `Failed → Pending Upload` هو الـ retry. الـ `Completed` هو الوحيد النهائي.

## Test (من الـ traceability)

**State-transition test (AC-06.3):** كل صف في الجدول فوق يتجرّب لوحده، ويتأكد إن السجل فيه الحالتين بالترتيب ومفيهوش أي انتقال برّه الجدول.

**حالة الـ retry لسجل خلص (السهم اللي كان اختصار):** ارفع صورة، استنى `completed`، رجّع العنصر يدوياً لـ `Failed` ثم `Pending Upload`، وأعد الـ POST بنفس `client_uuid`. الـ Backend هيرد `200` بحالة `completed`. المتوقع في السجل: `pending_upload → uploading → processing → completed` (أربع خطوات بالترتيب)، ومفيش `uploading → completed` مباشرة. وعلى الـ Backend: سجل واحد بس.

**عنصر `Failed` يتعاد 5 مرات بنفس `client_uuid`** = سجل واحد على الـ Backend (NFR-REL-02، AC-06.4).

## الـ TBDs المفتوحة

backoff وعدد المحاولات (Flutter).

## الـ ADRs المرتبطة

ADR-004 (Local DB).
