# D13: Deployment (Simple)
Status: Draft    Owner: Backend    Version: 0.4
Updated 2026-12-01 (OQ-5/6), 2026-12-02 (SMTP for password reset) and 2026-12-03 (the diagram element limit became 12)
PRD refs: OQ-5, CAP-AI-01, CAP-AI-05, NFR-PERF-02

## The question this diagram answers

What runs where?

> The Backend is FastAPI (OQ-5, ADR-005). Hosting is still TBD. This is the shape in ADR-001, which is Accepted (2026-12-08).

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#FFFFFF','lineColor':'#333333','textColor':'#111111','primaryTextColor':'#111111','primaryBorderColor':'#333333','edgeLabelBackground':'#FFFFFF','clusterBkg':'#F7F7F7','clusterBorder':'#9A9A9A','titleColor':'#111111'}}}%%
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

**Legend**: solid = Confirmed, Resolved, or part of the accepted decision. Dashed = TBD (I5 only). Element count: 7, against a limit of 12.

**The 12-element limit (2026-12-03):** the number written here used to be 10 and is now 12, because D2 legitimately draws 12 elements: 6 containers inside the system (App, Backend, Database, Object Store, AI Service, AI Agent), the camera and the Local DB inside the App box, the ESP32, the drone, the Map Provider and the user. No two of them merge without deleting an interface or a real container, so the limit is 12, and D13 (7 elements) and D1 (7 outside plus 3 inside) sit under it.

PRD refs: above. Owner: Backend.

## The shape (ADR-001, accepted 2026-12-08)

- **One container** on Render **or** Railway (the choice is TBD). Inside it: the Backend, the AI Service as a module in the same process, and the background worker.
- **One managed Postgres** from the same provider.
- **One Object Store** for images (provider TBD). The reason: the container's filesystem is temporary, and any image stored on it can be lost when the container restarts.
- **No broker (MQTT) and no websocket server** (ADR-006). The ESP32 POSTs every 5 to 15 minutes, and the App polls every 10 to 15 seconds while the monitoring screen is open. All of that traffic is plain HTTP against the same container.
- No load balancer, no separate queue, no cache, no Kubernetes. The PRD asks for none of them (playbook §13).

## Configuration

All of it is environment variables in the container, never in the repo: the Database address, the Object Store credentials, the JWT signing secret, the model files path, the AI Agent address, and the standard disclaimer text (`DISCLAIMER_TEXT`). The names are the Backend owner's call.

**SMTP for password reset (2026-12-02):** `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`. Any SMTP provider with a free plan is enough (Brevo or Gmail SMTP, for example); the provider is TBD and the condition is that it is free, and the provider's daily limit must be checked before use. If SMTP is not configured in a development environment, the Backend logs that the request happened and nothing more, without the token, so the flow is not blocked.

## The worker and restarts

The worker runs in the same process. If the container restarts while inference is running, the record stays `processing`. So on startup the Backend looks for `processing` records and reruns them; the image is stored, so a rerun is safe. That is what makes a separate queue unnecessary.

## Health check

`GET /health` (present in openapi).

## Risks and constraints (not verified in this document)

| Risk | Effect | Step |
| :-- | :-- | :-- |
| Inference on CPU | Slow, especially with a large model | Measure inference time with the chosen model before closing the hosting choice. GPU is not in this shape (CAP-AI-05 leaves it TBD) |
| Free plans may stop the container when idle or cap memory | The ESP32 and the App find the Backend slow on the first request, and the model may not fit. The ESP32 sends every 5 to 15 minutes and sleeps in between, so the node must tolerate a slow first request | **Review the current plan limits when choosing.** Those numbers change and are not verified here |
| Backups | Undefined | Check the managed Postgres backup options when choosing the provider |
| CI/CD and environments (dev, staging) | Undefined | TBD (Backend owner) |

## Open TBDs

Render or Railway, the Object Store provider, CPU versus GPU for the AI Service, where the AI Agent runs (LLM), CI/CD, the domain and the certificate.

## Related ADRs

ADR-001 (shape and hosting), ADR-003 (inference).
