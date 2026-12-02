# D7: AI Agent
Status: Draft    Owner: AI    Version: 0.2
Updated: 2026-12-02 (نفس النص القياسي بيتستخدم في نتيجة التشخيص، والـ Agent ليه ADR-009)
PRD refs: FR-AGT-01..05, NFR-SAFE-01/02
Integrations: I9, I5

## السؤال اللي الرسمة بتجاوب عليه

إزاي سؤال المستخدم بيوصل للـ AI Agent ومعاه سياق المزرعة، ومين بيضمن إن الـ disclaimer ظاهر؟

```mermaid
sequenceDiagram
  actor User
  participant App
  participant Backend
  participant Database
  participant Agent as AI Agent

  User->>App: type a question
  App->>Backend: I9 POST /farms/{id}/chat/messages
  Backend->>Database: load history, recent detections, latest readings
  Backend->>Agent: I5 question + farm context
  Agent-->>Backend: reply + confidence + sources + disclaimer
  Backend->>Backend: disclaimer present? if not, add the standard one
  Backend->>Database: save both messages
  Backend-->>App: reply + disclaimer
  App-->>User: show reply with a visible disclaimer
```

**Legend**: كل الأسهم Confirmed. عدد الـ lanes: 5 (الحد 5).

PRD refs: فوق. Owner: AI.

## القواعد

1. **الـ disclaimer إجباري** (FR-AGT-05, NFR-SAFE-01). الـ Agent المفروض يرجّعه. الـ Backend يتأكد، ولو ناقص يحط النص القياسي. الـ App يعرضه بشكل واضح. الـ UI test في الـ playbook بيتأكد إنه ظاهر.
   - نفس النص القياسي (`DISCLAIMER_TEXT` في الـ Backend) هو اللي بيتكتب كمان في `detections.disclaimer` لما الـ detection يخلص (2026-12-02). مصدر واحد للتنبيه: رد الشات وسجل التشخيص.
   - التنبيه مطلوب على **شاشة تفاصيل التشخيص** كمان مش الشات بس (NFR-SAFE-01 verification: "disclaimer visibility on diagnostic detail views and chat screens").
2. السياق بيحتوي بيانات زراعية بس (history، آخر detections، آخر readings). مفيش بيانات حساب المستخدم.
3. الـ multi-turn: الـ `conversation_id` بيجمّع الرسائل، والـ Backend بيبعت آخر N رسالة (FR-AGT-04). قيمة N TBD.
4. confidence وsources بيظهروا "لو مدعومين" (NFR-SAFE-02).
5. صورة في الـ chat (FR-AGT-02 "لو مدعوم"): الـ contract بيمرّر `detection_id` بس.
6. الـ Agent مش متاح: `503 AGENT_UNAVAILABLE`. الـ chat محتاج اتصال، ومفيش offline للـ chat في الـ PRD.

## الـ TBDs المفتوحة

الـ LLM والـ RAG: **ADR-009 (Proposed)** فيه الخيارات المجانية والتوصية، والقرار النهائي ملك AI track. نص الـ disclaimer النهائي، قيمة N.

## الـ ADRs المرتبطة

ADR-009 (الـ LLM والـ RAG بتاع الـ Agent، Proposed 2026-12-02).
