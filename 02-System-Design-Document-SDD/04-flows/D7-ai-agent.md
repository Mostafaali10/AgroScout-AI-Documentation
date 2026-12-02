# D7: AI Agent
Status: Draft    Owner: AI    Version: 0.3
Updated 2026-12-02 (the same standard text is used on the detection result, and the Agent got ADR-009) and 2026-12-03 (lane colours)
PRD refs: FR-AGT-01..05, NFR-SAFE-01/02
Integrations: I9, I5

## The question this diagram answers

How does the user's question reach the AI Agent with the farm context, and who guarantees the disclaimer is visible?

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A'}}}%%
sequenceDiagram
  actor User
  box rgb(220, 235, 255) Flutter
    participant App
  end
  box rgb(221, 243, 225) Backend
    participant Backend
    participant Database
  end
  box rgb(255, 232, 204) AI
    participant Agent as AI Agent
  end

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

**Legend**: every arrow is Confirmed. Lane count: 5, against a maximum of 5. Colour: blue = Flutter (the App), green = Backend (the Backend and the Database), orange = AI (the AI Agent).

PRD refs: above. Owner: AI.

## Rules

1. **The disclaimer is mandatory** (FR-AGT-05, NFR-SAFE-01). The Agent is expected to return it. The Backend checks, and substitutes the standard text when it is missing. The App shows it clearly. The playbook's UI test checks that it is visible.
   - The same standard text (`DISCLAIMER_TEXT` in the Backend) is also written into `detections.disclaimer` when a detection completes (2026-12-02). One source for the notice: the chat reply and the detection record.
   - The notice is required on the **detection detail screen** as well, not only in the chat (NFR-SAFE-01 verification: "disclaimer visibility on diagnostic detail views and chat screens").
2. The context carries agronomic data only (history, recent detections, latest readings). No user account data.
3. Multi-turn: `conversation_id` groups the messages, and the Backend sends the last N messages (FR-AGT-04). The value of N is TBD.
4. Confidence and sources are shown "if supported" (NFR-SAFE-02).
5. An image in the chat (FR-AGT-02, "if supported"): the contract passes only `detection_id`.
6. Agent unavailable: `503 AGENT_UNAVAILABLE`. The chat needs a connection, and there is no offline chat in the PRD.

## Open TBDs

The LLM and the RAG: **ADR-009 (Proposed)** carries the free options and a recommendation, and the final decision belongs to the AI track. The final disclaimer text, and the value of N.

## Related ADRs

ADR-009 (the LLM and RAG behind the Agent, Proposed 2026-12-02).
