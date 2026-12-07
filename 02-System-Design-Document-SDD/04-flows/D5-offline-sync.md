# D5: Offline Sync
Status: Draft    Owner: Flutter    Version: 0.4
Updated 2026-12-02 (the path became sequential: no `uploading → completed`) and 2026-12-03 (lane colours)
PRD refs: FR-SYNC-01..05, NFR-REL-01/02/03, FR-DASH-05
Integrations: I1, I2

## The question this diagram answers

What happens when the network drops and comes back, and how a retry avoids duplicate records?

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','labelTextColor':'#111111','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','noteTextColor':'#111111','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A','background':'#FFFFFF','edgeLabelBackground':'#FFFFFF','sequenceNumberColor':'#111111'}}}%%
sequenceDiagram
  box rgb(220, 235, 255) Flutter
  actor Worker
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

**Legend**: the loop runs over every `pending_upload` item in order. The states are D8. Colour: blue = Flutter (the App and the Local DB), green = Backend, orange = AI.

PRD refs: above. Owner: Flutter. Lane count: 5, against a maximum of 7.

## Rules

1. **There is no AI result for an image offline** before it is uploaded and processed (FR-SYNC-05). The UI shows "Awaiting Backend Upload/Processing" until `completed`.
2. The `client_uuid` is generated once at capture and never changes on any retry.
3. A retry after a timeout can hit a record the Backend already stored. The Backend returns that record (200). That is what delivers NFR-REL-02: the same payload five times gives one record. If the returned record is already `completed`, the item passes through `processing` first and then `completed`: two steps in the same cycle, not one shortcut (D8, AC-06.3).
4. The token can expire while offline. The App refreshes before uploading. If the refresh fails, the items stay `pending_upload` and the user is asked to log in again. **No item is deleted.** This is part of FR-AUTH-08: a user who signed in earlier still reaches the stored data with an expired token, the screens keep reading from the Local DB with an offline marker, and nothing claims the session is online. Permissions are re-checked on the server at the first sync (membership removed means `404`, the farm is dropped and the item is marked `failed`), and every local row is bound to a `user_id`, so no account data leaks into another account. Details in `06-cross-cutting/auth-and-roles.md`.
5. If the App is closed while an item is `uploading`, opening it again returns the item to `pending_upload`.
6. The retry backoff and the attempt count are TBD (Flutter).

## Open TBDs

Backoff, the maximum number of attempts before a retry becomes manual, the maximum queue size on the phone.

## Related ADRs

ADR-004 (Local DB), ADR-001 (idempotency on the Backend).
