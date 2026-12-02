# D5: Offline Sync
Status: Draft    Owner: Flutter    Version: 0.3
Updated: 2026-12-02 (المسار بقى متسلسل: مفيش `uploading → completed`) و2026-12-03 (ألوان الـ lanes)
PRD refs: FR-SYNC-01..05, NFR-REL-01/02/03, FR-DASH-05
Integrations: I1, I2

## السؤال اللي الرسمة بتجاوب عليه

إيه اللي بيحصل لما الشبكة تقطع وترجع، وإزاي الـ retry مبيعملش سجلات مكررة؟

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A'}}}%%
sequenceDiagram
  actor Worker
  box rgb(220, 235, 255) Flutter
    participant App
    participant LocalDB as Local DB
  end
  box rgb(221, 243, 225) Backend
    participant Backend
  end
  box rgb(255, 232, 204) AI
    participant AIService as AI Service
  end

  Note over App: no network
  Worker->>App: capture photo 1, 2, 3
  App->>LocalDB: save each (pending_upload, own client_uuid)
  App-->>Worker: result pending (awaiting Backend)
  Note over App: network is back
  loop each pending_upload item
    App->>LocalDB: mark uploading
    App->>Backend: POST detection (client_uuid)
    alt response received
      Backend-->>App: 202 or 200 (processing, or completed for an old record)
      App->>LocalDB: mark processing
      opt response says completed
        App->>LocalDB: store result, then mark completed
      end
    else timeout or error
      App->>LocalDB: mark failed
      App->>LocalDB: back to pending_upload (retry, same client_uuid)
    end
  end
  Backend->>AIService: infer (background)
  App->>Backend: GET /detections/{id}
  Backend-->>App: completed + result
  App->>LocalDB: mark completed
```

**Legend**: الـ loop بيشتغل على كل عنصر `pending_upload` بالترتيب. الحالات = D8. اللون: أزرق = Flutter (الـ App والـ Local DB)، أخضر = Backend، برتقالي = AI.

PRD refs: فوق. Owner: Flutter. عدد الـ lanes: 5 (الحد 7).

## القواعد

1. **مفيش نتيجة AI للصورة offline** قبل ما تترفع وتتعالج (FR-SYNC-05). الـ UI بيعرض "Awaiting Backend Upload/Processing" لحد `completed`.
2. الـ `client_uuid` بيتولد مرة واحدة وقت الالتقاط ومبيتغيرش في أي retry.
3. الـ retry بعد timeout ممكن يوصل لسجل الـ Backend خزّنه فعلاً. الـ Backend يرجّع السجل (200). ده اللي بيحقق NFR-REL-02: نفس الـ payload 5 مرات = سجل واحد. لو السجل رجع `completed`، العنصر بيعدي `processing` الأول وبعدين `completed` — خطوتين ورا بعض في نفس الدورة، مش خطوة واحدة (D8، AC-06.3).
4. الـ token ممكن ينتهي وإحنا offline. الـ App يعمل refresh قبل الرفع. لو الـ refresh فشل، العناصر تفضل `pending_upload` والمستخدم يتطلب منه login. **مفيش عنصر بيتمسح**. ده جزء من FR-AUTH-08: المستخدم اللي دخل قبل كده بيوصل للداتا المخزنة بتوكن منتهي، والشاشات بتفضل تقرا من الـ Local DB بمؤشر offline، ومفيش ادعاء إن الـ session أونلاين. الصلاحيات بتتراجع على السيرفر عند أول sync (العضوية اتشالت ← `404`، والـ farm بتتشال والعنصر بيتعلم `failed`)، وكل صف محلي مربوط بـ `user_id` فمفيش داتا حساب بتتسرب لحساب تاني. التفاصيل في `06-cross-cutting/auth-and-roles.md`.
5. لو الـ App اتقفل وهو `uploading`، عند الفتح بيرجّع العنصر لـ `pending_upload`.
6. فترة الـ retry (backoff) وعدد المحاولات: TBD (Flutter).

## الـ TBDs المفتوحة

backoff، حد أقصى للمحاولات قبل ما يبقى الـ retry يدوي، حجم الـ queue الأقصى على الموبايل.

## الـ ADRs المرتبطة

ADR-004 (Local DB)، ADR-001 (الـ idempotency على الـ Backend).
