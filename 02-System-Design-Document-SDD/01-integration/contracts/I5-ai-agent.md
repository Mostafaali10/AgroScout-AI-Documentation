# I5: Backend ↔ AI Agent
Status: Draft    Owner: AI    Version: 0.1.0 (contract)
PRD refs: FR-AGT-01..05, NFR-SAFE-01, NFR-SAFE-02

## الغرض

الـ Backend يبعت سؤال المستخدم مع سياق المزرعة، والـ AI Agent يرد برد ومعاه disclaimer إجباري. الـ capability Confirmed. الـ protocol الداخلي والـ LLM/RAG TBD (ملك AI track).

## الطلب

```json
{
  "conversation_id": "c1b0f3a2-9f6d-4b8e-8f52-3a1f0b6c7d10",
  "language": "ar",
  "message": "ليه الورق بيصفر؟",
  "detection_id": null,
  "context": {
    "farm": { "id": "9e1c2b7a-0a55-4d6e-8d7a-2b7c4c0a1f11", "name": "Farm A" },
    "history": [ { "role": "user", "content": "..." }, { "role": "assistant", "content": "..." } ],
    "recent_detections": [ { "label": "example_label", "confidence": 0.87, "captured_at": "2026-12-01T09:30:12Z", "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33" } ],
    "latest_readings": [ { "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "recorded_at": "2026-12-01T09:00:00Z" } ]
  }
}
```

السياق بيحتوي بيانات زراعية بس. مفيش email أو اسم أو بيانات حساب المستخدم.

## الرد

```json
{
  "reply": "...",
  "confidence": 0.7,
  "sources": [ { "title": "...", "reference": "..." } ],
  "disclaimer": "هذه الإجابة إرشاد استشاري وليست تشخيصاً زراعياً مضموناً."
}
```

| الحقل | إجباري | ملاحظة |
| :-- | :-- | :-- |
| reply | نعم | المحتوى بيتبنى على الأعراض ← الأسباب ← التأثير ← الوقاية والعلاج (FR-AGT-03) |
| disclaimer | **نعم** | غيابه = رد مرفوض |
| confidence | لا | رقم أو فئة "لو مدعوم" (NFR-SAFE-02) |
| sources | لا | مراجع المعرفة "لو مدعوم" (NFR-SAFE-02) |

## قواعد

1. لو الـ disclaimer ناقص أو فاضي، الـ Backend بيحط النص القياسي بدله ويسجّل الحدث. الـ App مش هيشوف رد من غير disclaimer أبداً (FR-AGT-05).
2. نص الـ disclaimer القياسي النهائي TBD (AI + Flutter). النص فوق مثال.
3. الـ Backend بيخزّن الرسائل في `chat_messages` وبيبعت آخر N رسالة كـ `history`. قيمة N TBD.
4. لو الـ AI Agent مش متاح: الـ Backend بيرجّع `503 AGENT_UNAVAILABLE` والـ App بيعرض رسالة مناسبة. مفيش وضع offline للـ chat في الـ PRD.

## الأخطاء

```json
{ "error": { "code": "AGENT_UNAVAILABLE", "message": "AI Agent did not respond", "details": [], "request_id": "req_02" } }
```

## الـ TBDs

الـ protocol الداخلي. الـ LLM وطريقة الـ RAG. نص الـ disclaimer. قيمة N. دعم الصور داخل الـ chat (FR-AGT-02 "لو مدعوم"): الـ contract بيمرّر `detection_id` بس.
