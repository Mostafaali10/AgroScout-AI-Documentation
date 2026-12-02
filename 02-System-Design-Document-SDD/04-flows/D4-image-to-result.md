# D4: Image → Result
Status: Draft    Owner: Flutter + Backend + AI    Version: 0.2
Updated 2026-12-01 (OQ-1/2/3) و2026-12-02 (disclaimer على الـ detection)
PRD refs: FR-CAM-01..03, FR-SYNC-03/05, FR-MON-04, CAP-AI-01..04, NFR-REL-01/02
Integrations: I1, I2, I4

## السؤال اللي الرسمة بتجاوب عليه

مين بيعمل إيه، وبأنهي ترتيب، من لحظة التصوير لحد ما النتيجة تظهر؟

```mermaid
sequenceDiagram
  actor Worker
  participant App
  participant Backend
  participant ObjectStore as Object Store
  participant Database
  participant AIService as AI Service

  Worker->>App: capture photo (GPS captured at that moment + time)
  App->>App: save to Local DB (pending_upload, client_uuid)
  App->>Backend: I1 POST /fields/{id}/detections (uploading)
  Backend->>Database: find by client_uuid
  Backend->>ObjectStore: store image (key from client_uuid)
  Backend->>Database: insert detection (processing)
  Backend-->>App: 202 + detection (processing)
  Backend->>AIService: I4 infer(image) in background
  AIService-->>Backend: predictions (label, confidence, bbox)
  Backend->>Database: update (completed, predictions, disclaimer)
  App->>Backend: I2 GET /detections/{id} (polling)
  Backend-->>App: completed + result
  App->>App: update Local DB, show result + disclaimer
  Note over App,Backend: failure: status failed, App retries with the same client_uuid
```

**Legend**: سهم متصل = Confirmed. الحالات بين الأقواس هي حالات D8. الـ polling في I2 هو القرار (2026-12-01). الصورة بتروح App ← Backend والنتيجة بتتقرا من الـ Backend.

PRD refs: فوق. Owner: Flutter + Backend + AI. عدد الـ lanes: 6 (الحد 7).

## الخطوات

1. الـ App بيكتب الصورة والـ metadata في Local DB **قبل** أي إرسال (NFR-REL-01). الحالة `pending_upload`.
2. الـ App بيرفع الصورة (I1). الحالة `uploading`.
3. الـ Backend بيدوّر على `client_uuid`. لو موجود بيرجّع السجل الموجود (200) من غير تكرار. لو مش موجود بيخزّن الصورة وبيعمل السجل بحالة `processing` وبيرد `202`.
4. الـ worker (جوه الـ Backend) بيستدعي الـ AI Service (I4) بعد الرد، فالـ upload ميتعلّقش على الـ inference.
5. النتيجة بتتخزن في `detections` (`predictions`, `disease_label`, `confidence`, `model_version`, `disclaimer`) والحالة `completed`. الـ `disclaimer` بيتكتب من ثابت واحد في الـ Backend (`DISCLAIMER_TEXT`) في نفس الـ update، ومستحيل يسيب سجل `completed` من غيره (CHECK في الـ schema). **مفيش أي ربط بين الـ detection وأي sensor reading**: الـ sensors stream مستقل تماماً عن الصور (OQ-3، ADR-006).
6. الـ App بيجيب النتيجة (I2). الـ `disclaimer` جاي جوه الـ Detection نفسه، فالـ App بيعرضه على شاشة تفاصيل التشخيص زي ما هو (NFR-SAFE-01). مفيش نسخة تانية من النص في الـ App، عشان أي تغيير في النص يحصل في مكان واحد.

## الأخطاء

| الحالة | اللي بيحصل |
| :-- | :-- |
| مفيش شبكة وقت الرفع | الـ App يفضل `pending_upload`. D5 |
| الـ Backend مات بعد التخزين والـ App ماخدش رد | الـ App يعيد بنفس `client_uuid`، الـ Backend يرجّع السجل. مفيش تكرار |
| الـ AI Service فشل أو timeout | `status = failed` مع `failure_code`. الـ App يعيد الـ POST بنفس `client_uuid` فالـ Backend يعيد الـ inference على الصورة المخزّنة |
| صورة بدون GPS | تتحفظ وتظهر في History، ومتظهرش على الخريطة |

## الـ TBDs المفتوحة

فترة الـ polling لنتيجة الـ detection، الـ timeout للـ inference، الحجم الأقصى للصورة، الموديل (OQ-4).

## الـ ADRs المرتبطة

ADR-001، ADR-003.
