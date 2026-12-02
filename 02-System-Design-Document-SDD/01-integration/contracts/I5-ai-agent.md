# I5: Backend ↔ AI Agent
Status: Draft    Owner: AI    Version: 0.1.0 (contract)
PRD refs: FR-AGT-01..05, NFR-SAFE-01, NFR-SAFE-02

## Purpose

The Backend sends the user's question with the farm context, and the AI Agent replies with a reply and a mandatory disclaimer. The capability is Confirmed. The internal protocol and the LLM/RAG are TBD and belong to the AI track.

## Request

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

The context carries agronomic data only. No email, no name, no account data of the user. The example `message` is left in Arabic because it is a specimen of user input; the interface language is NFR-USE-01, which is still Proposed.

## Response

```json
{
  "reply": "...",
  "confidence": 0.7,
  "sources": [ { "title": "...", "reference": "..." } ],
  "disclaimer": "هذه الإجابة إرشاد استشاري وليست تشخيصاً زراعياً مضموناً."
}
```

| Field | Required | Note |
| :-- | :-- | :-- |
| reply | yes | The content follows symptoms, then causes, then impact, then prevention and treatment (FR-AGT-03) |
| disclaimer | **yes** | A reply without it is rejected |
| confidence | no | A number or a band, "if supported" (NFR-SAFE-02) |
| sources | no | Knowledge references, "if supported" (NFR-SAFE-02) |

## Rules

1. If the disclaimer is missing or empty, the Backend substitutes the standard text and logs the event. The App never sees a reply without a disclaimer (FR-AGT-05).
2. The final standard disclaimer text is TBD (AI + Flutter). The text above is an example, left in Arabic for the same reason as the request example.
3. The Backend stores messages in `chat_messages` and sends the last N messages as `history`. The value of N is TBD.
4. If the AI Agent is unavailable, the Backend returns `503 AGENT_UNAVAILABLE` and the App shows a suitable message. There is no offline mode for the chat in the PRD.

## Errors

```json
{ "error": { "code": "AGENT_UNAVAILABLE", "message": "AI Agent did not respond", "details": [], "request_id": "req_02" } }
```

## TBDs

The internal protocol. The LLM and the RAG approach. The disclaimer text. The value of N. Image support inside the chat (FR-AGT-02, "if supported"): the contract passes only `detection_id`.
