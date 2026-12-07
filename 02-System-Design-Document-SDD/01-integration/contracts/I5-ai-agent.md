# I5: Backend ↔ AI Agent
Status: Draft    Owner: AI    Version: 0.2.0 (contract)
Updated: 2026-12-03 (Ask Agro: the attached image and its detection travel with the question; the disclaimer is a two-language Backend constant)
PRD refs: FR-AGT-01..05, NFR-SAFE-01, NFR-SAFE-02, NFR-USE-01

## Purpose

The Backend sends the user's question, the farm context, and — when the question starts from a result — the attached detection with its image. The AI Agent replies with the answer. The advisory notice is not the Agent's text: it is one Backend constant in two languages (NFR-USE-01) and the Backend attaches it to every reply. The internal protocol and the LLM/RAG stay TBD and belong to the AI track (ADR-009).

## What changed on 2026-12-03

Before this, the chat passed only `detection_id` and the image itself never reached the Agent. **Ask Agro** (`FR-AGT-02`) changes that: pressing it on a detection opens the conversation with the detection result **and** the image attached, and the Agent answers from its own data — the attached detection, the attached image, the farm context and its own knowledge. This contract carries the attachment; the storage, size and retention rules below are what make it affordable.

## Request

```json
{
  "conversation_id": "c1b0f3a2-9f6d-4b8e-8f52-3a1f0b6c7d10",
  "language": "ar",
  "message": "ليه الورق بيصفر؟",
  "attachment": {
    "detection_id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01",
    "turn_attached": 1,
    "image": {
      "url": "https://api.example/api/v1/detections/0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01/image?sig=short-lived",
      "mime": "image/jpeg",
      "bytes": 412800,
      "width": 1024,
      "height": 768
    },
    "result": {
      "label": "example_label",
      "confidence": 0.87,
      "bboxes": [[0.21, 0.30, 0.64, 0.72]],
      "captured_at": "2026-12-01T09:30:12Z",
      "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33"
    }
  },
  "context": {
    "farm": { "id": "9e1c2b7a-0a55-4d6e-8d7a-2b7c4c0a1f11", "name": "Farm A" },
    "history": [ { "role": "user", "content": "..." }, { "role": "assistant", "content": "..." } ],
    "recent_detections": [ { "label": "example_label", "confidence": 0.87, "captured_at": "2026-12-01T09:30:12Z", "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33" } ],
    "latest_readings": [ { "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "recorded_at": "2026-12-01T09:00:00Z" } ]
  }
}
```

`attachment` is present only in a conversation that started from a detection. `turn_attached` says which turn brought the image in, so the Agent knows whether this request is the turn that carries it. The context carries agronomic data only: no email, no name, no account data.

## Response

```json
{
  "reply": "...",
  "confidence": 0.7,
  "sources": [ { "title": "...", "reference": "..." } ]
}
```

| Field | Required | Note |
| :-- | :-- | :-- |
| reply | yes | The content follows symptoms, then causes, then impact, then prevention and treatment (FR-AGT-03) |
| confidence | no | A number or a band, "if supported" (NFR-SAFE-02) |
| sources | no | Knowledge references, "if supported" (NFR-SAFE-02) |

**The reply carries no `disclaimer` field any more.** The notice is `DISCLAIMER_TEXT` in the Backend, held in `ar` and `en`, and the Backend attaches it to every reply and to every completed detection in the language of the request (NFR-USE-01). One source for the notice, so the chat and the detection detail cannot drift apart. An Agent that returns its own disclaimer text has it ignored, not merged: two notices on one screen is worse than one.

## The image: size, storage and retention

| Question | Rule | Why |
| :-- | :-- | :-- |
| Where does the image come from? | The stored detection image. The App does not upload it again; the Backend resolves it from `detection_id` | One copy of every photo, no second upload path, no second storage bill |
| What size reaches the Agent? | The Backend downsizes to a maximum of **1024 px on the long edge** and sends JPEG quality 80 | Vision tokens scale with pixels; 1024 px is enough to read a leaf, and a 12 MP phone photo is roughly 40 times the tokens for no extra information |
| How big can the stored original be? | The I1 limit applies (maximum upload size still TBD) | No new limit is invented here |
| Is there a second copy? | No. The chat holds a reference, not bytes | Storage and deletion stay tied to the detection |
| Retention | As long as the detection is kept. Deleting the detection deletes the image, and the chat attachment becomes a dangling reference that the App renders as "image no longer available" | One retention rule for the product instead of two |
| Metadata | EXIF is stripped when the image is ingested (I1); the GPS lives in the row, not in the file | A photo that leaves the system cannot leak a location through its EXIF |
| Access to the URL | A short-lived signed URL, TTL TBD | The Agent is internal, but the URL should not be a permanent public link |

## How many turns carry the image

The image is sent on the turn it is attached. Later turns carry the attachment reference and the detection result, and the Agent answers from the conversation so far.

**Risk, stated rather than hidden:** models do not always carry an image reliably across turns. If the AI track finds the follow-up answers degrade, the fallback is to re-send the image on every turn of that conversation. That is a cost decision, not a contract change: every turn with an image costs vision tokens on top of the text, so a long conversation about one photo multiplies cost. This is the one place where Ask Agro can become expensive, and it is why the attachment is one photo and not a gallery.

## Rules

1. The notice is attached by the Backend from `DISCLAIMER_TEXT`, in the request language, to every reply and to every completed detection (NFR-SAFE-01, NFR-USE-01). A reply is never delivered without it.
2. The Agent must not assert certainty about a diagnosis (FR-AGT-05); the notice is the fixed part, the Agent's wording is its own.
3. The Backend stores messages in `chat_messages` and sends the last N messages as `history`. The value of N is TBD.
4. If the AI Agent is unavailable, the Backend returns `503 AGENT_UNAVAILABLE` and the App shows a suitable message. There is no offline chat in the PRD.
5. The attachment is resolved server-side from `detection_id`; a `detection_id` outside the user's farm is `404`, not `403` (conventions).
6. An attachment on a detection whose status is not `completed` is rejected by the App before it reaches the Backend: Ask Agro is only offered on a completed detection (FR-AGT-02).

## Errors

```json
{ "error": { "code": "AGENT_UNAVAILABLE", "message": "AI Agent did not respond", "details": [], "request_id": "req_02" } }
```

## TBDs

The internal protocol. The LLM and the RAG approach. The value of N. The maximum upload size (inherited from I1). The signed-URL TTL. Whether the image is re-sent on every turn (see the risk above).

## Related ADRs

ADR-009 (the LLM and the RAG behind the Agent), ADR-008 (the phone camera is the only image source), ADR-007 (no Firebase Storage: images live in the object store).
