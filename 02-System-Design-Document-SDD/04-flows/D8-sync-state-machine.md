# D8: Sync Lifecycle (State Machine)
Status: Draft    Owner: Flutter    Version: 0.4
Updated 2026-12-02 (removed the `Uploading → Completed` shortcut; the path is now sequential as FR-SYNC-03 and AC-06.3 require) and 2026-12-03 (state colours)
PRD refs: FR-SYNC-03, FR-SYNC-04, FR-SYNC-05, NFR-REL-03

## The question this diagram answers

Which five states does every item in the queue pass through, and what moves it from one to the next?

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#FFFFFF','lineColor':'#333333','textColor':'#111111','primaryTextColor':'#111111','primaryBorderColor':'#333333','edgeLabelBackground':'#FFFFFF','clusterBkg':'#F7F7F7','clusterBorder':'#9A9A9A','titleColor':'#111111'}}}%%
stateDiagram-v2
  classDef onDevice fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef onBackend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef failed fill:#FBE3E3,stroke:#C0392B,color:#5A1414
  class PendingUpload,Uploading onDevice
  class Processing,Completed onBackend
  class Failed failed

  [*] --> PendingUpload : photo saved to Local DB
  PendingUpload --> Uploading : network up, queue picks item
  Uploading --> Processing : 202, or 200 with status processing or completed
  Uploading --> Failed : timeout or error
  Uploading --> PendingUpload : app restart
  Processing --> Completed : result stored (server returned completed)
  Processing --> Failed : server inference failed
  Failed --> PendingUpload : retry with same client_uuid
  Completed --> [*]

  PendingUpload : Pending Upload
  Uploading : Uploading
  Processing : Processing
  Completed : Completed
  Failed : Failed
```

**Retry rule for a rejected item** (2026-12-03): an upload that fails with `413`, `415` or `422` moves the item to `failed` with `failure_code` set, and the queue stops retrying it automatically. Retry becomes manual only, and the row offers retake or delete. The five states do not change: what changes is that `failed` is not always retried.

**Legend**: exactly 5 states, as FR-SYNC-03 requires. Colour: blue = the state lives on the phone (`pending_upload`, `uploading`), green = the state lives at the Backend (`processing`, `completed`), red = `failed`. The names shown to the user: Pending Upload, Uploading, Processing, Completed, Failed. The codes in the API and the DB: `pending_upload`, `uploading`, `processing`, `completed`, `failed`.

PRD refs: above. Owner: Flutter.

## Transition table

| From | To | Condition |
| :-- | :-- | :-- |
| (new) | Pending Upload | The image was saved to the Local DB |
| Pending Upload | Uploading | There is a network and the queue reached this item's turn |
| Uploading | Processing | The Backend answered `202`, or `200` with status `processing`, or `200` with status `completed` (a retry of a record that already finished) |
| Uploading | Failed | Timeout, network error, or an error from the Backend |
| Uploading | Pending Upload | The App was closed during the upload (recovery on open) |
| Processing | Completed | The result was stored. The GET returned `completed`, or the `200` returned `completed` and the item walked both steps in order |
| Processing | Failed | The GET returned `failed` |
| Failed | Pending Upload | An automatic or manual retry with the same `client_uuid` |

**There is no transition outside this table.** Any transition not listed here is a bug, and must not be implemented.

## Why the `Uploading → Completed` shortcut was removed (decision 2026-12-02)

The previous version had one extra arrow: `Uploading → Completed` when the Backend answered `200` with status `completed`, meaning the item had already been uploaded and finished. That shortcut broke two things:

- **FR-SYNC-03** requires a sequential path through the five states.
- **AC-06.3** has this as its pass condition: "Every sync item logs each of the five states **without illegal state skips**". The shortcut was exactly the skip the acceptance criterion forbids.

**What was done instead:** the App always walks both states, without waiting on anything. When the `200` returns `completed`:

1. `uploading → processing` (the Backend accepted the item and the result already exists).
2. The result is stored in the Local DB in the same cycle.
3. `processing → completed`.

Two steps in the same tick, not one. No extra network traffic (no additional GET, the result arrives in the same `200`), and no skip in the log. The shortcut saved one line of code and saved the user no time at all.

## Notes

1. The Backend stores only `processing`, `completed` and `failed` (`detections.status`). `pending_upload` and `uploading` exist in the App only, because the Backend has no record before the request arrives.
2. The dashboard pending indicator counts only records stored locally and still awaiting upload. Failed uploads are shown separately and are never included in the pending badge (FR-DASH-05).
3. There is no state called "Offline". Offline is simply `pending_upload` (FR-SYNC-05).
4. Every transition is written to an **append-only transition log** in the Local DB (name and shape belong to the Flutter track, D9). That log is what the test reads, and what makes AC-06.3 verifiable.
5. `Failed` is not really final: `Failed → Pending Upload` is the retry. `Completed` is the only final state.

## Test (from traceability)

**State-transition test (AC-06.3):** every row in the table above is exercised on its own, and the log is checked for both states in order with no transition outside the table.

**Retry of an already-finished record (the arrow that used to be a shortcut):** upload an image, wait for `completed`, move the item back to `Failed` then `Pending Upload` by hand, and re-send the POST with the same `client_uuid`. The Backend answers `200` with status `completed`. Expected in the log: `pending_upload → uploading → processing → completed` (four steps in order), with no direct `uploading → completed`. On the Backend: one record only.

**A `Failed` item retried 5 times with the same `client_uuid`** gives one record on the Backend (NFR-REL-02, AC-06.4).

## Open TBDs

Backoff and the attempt count (Flutter).

## Related ADRs

ADR-004 (Local DB).
