# D7: AI Agent
Status: Draft    Owner: AI    Version: 0.4
Updated 2026-12-02 (the same standard text is used on the detection result, and the Agent got ADR-009) and 2026-12-03 (lane colours)
PRD refs: FR-AGT-01..05, NFR-SAFE-01/02
Integrations: I9, I5

## The question this diagram answers

How does the user's question reach the AI Agent with the farm context, and who guarantees the disclaimer is visible?

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','labelTextColor':'#111111','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','noteTextColor':'#111111','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A','background':'#FFFFFF','edgeLabelBackground':'#FFFFFF','sequenceNumberColor':'#111111'}}}%%
sequenceDiagram
  box rgb(220, 235, 255) Flutter
  actor User
    participant App
  end
  box rgb(221, 243, 225) Backend
    participant Backend
    participant Database
  end
  box rgb(255, 232, 204) AI
    participant Agent as AI Agent
  end

  User->>App: press Ask Agro on a detection
  App->>Backend: I9 POST /farms/{id}/chat/messages (detection_id)
  Backend->>Database: load history, recent detections, latest readings, the detection image
  Backend->>Agent: I5 question + attachment (image + result) + farm context
  Agent-->>Backend: reply + confidence + sources
  Backend->>Backend: attach DISCLAIMER_TEXT[lang]
  Backend->>Database: save both messages
  Backend-->>App: reply + notice
  App-->>User: show the reply with the notice and the attached photo
```

**Legend**: every arrow is Confirmed. Lane count: 5, against a maximum of 5. Colour: blue = Flutter (the App), green = Backend (the Backend and the Database), orange = AI (the AI Agent).

PRD refs: above. Owner: AI.

## Rules

1. **The notice is mandatory and it is one constant** (FR-AGT-05, NFR-SAFE-01, NFR-USE-01, 2026-12-03). The Agent no longer returns it; the Backend attaches `DISCLAIMER_TEXT[lang]` to every reply and to every completed detection. The App shows it. The playbook's UI test checks that it is visible.
   - There is one source: `DISCLAIMER_TEXT` in the Backend, in `ar` and `en`. Nothing is written into the detection row or the message row (the columns were removed on 2026-12-03), so the chat reply, the detection detail and the report cannot disagree.
   - The notice is required on the **detection detail screen** as well, not only in the chat (NFR-SAFE-01 verification: "disclaimer visibility on diagnostic detail views and chat screens").
2. The context carries agronomic data only (history, recent detections, latest readings). No user account data.
3. Multi-turn: `conversation_id` groups the messages, and the Backend sends the last N messages (FR-AGT-04). The value of N is TBD.
4. Confidence and sources are shown "if supported" (NFR-SAFE-02).
5. **Ask Agro** (FR-AGT-02, decided 2026-12-03): pressing the action on a completed detection attaches that detection **and its image** to the conversation. The App sends `detection_id`; the Backend resolves the stored image, downsizes it to 1024 px on the long edge and sends it to the Agent (I5). The image is sent on the turn it is attached, and the attachment stays in the conversation.
6. Agent unavailable: `503 AGENT_UNAVAILABLE`. The chat needs a connection, and there is no offline chat in the PRD.

## Open TBDs

The LLM and the RAG: **ADR-009 (Accepted 2026-12-08)** carries the free options and the recommendation, and the provider and the model still belong to the AI track. The literal notice text is the DISCLAIMER_TEXT configuration, one entry per language, not a document TBD. The value of N is TBD.

## Related ADRs

ADR-009 (the LLM and RAG behind the Agent, Accepted 2026-12-08).
