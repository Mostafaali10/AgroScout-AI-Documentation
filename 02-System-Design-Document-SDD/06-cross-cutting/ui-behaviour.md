# UI Behaviour: states, copy, and the screens the PRD left open

Status: Draft    Owner: Flutter (everyone reviews)    Version: 0.1    Date: 2026-12-03
PRD refs: NFR-USE-01, NFR-USE-02, FR-AUTH-04, FR-AUTH-08, FR-CAM-01/02, FR-MON-02/03/07, FR-MSN-01/03, FR-REP-01/04/05, FR-SETT-03/04/05, FR-FRM-07

## Why this file exists

The app-journey review of 2026-12-03 walked the product screen by screen and found that the PRD says what each screen does but almost never what it shows while it is loading, empty, failing or offline, and never what the words are. Writing those rules 34 times would produce 34 different answers. This file writes them **once**, as rules that apply to every screen, plus the screen-level decisions that were genuinely missing (field selection, boundary drawing, the queue on logout, the report setup). Where a rule here and a requirement in the PRD disagree, the PRD wins and this file is wrong; where the PRD is silent, this is the answer.

`05-tracks/flutter` (D9) is still not written. When it is, it inherits these rules and does not restate them.

## 1. The four states, on every screen

Every screen that reads data implements all four.

| State | Rule | What the user sees |
| :-- | :-- | :-- |
| **Loading** | A skeleton or a centred spinner within 200 ms of the request. A screen never renders blank while it waits | The shell (S32) stays visible, so the connection indicator never disappears during a load |
| **Empty** | Every empty list says what would be here and offers the one action that creates the first item. An empty state with no action is allowed only where the user genuinely cannot act, and then it says why | History with no records reads "No inspections yet" with a button to the camera |
| **Error** | One sentence in the user's language from the map in §2, plus a retry action where the operation is safe to retry | `409` and `422` appear at the field or the button that caused them, not as a screen-wide banner |
| **Offline** | The screen keeps showing what the Local DB has, with a "last updated <time>" line. Anything that needs the server is disabled with a one-line explanation | Capture is the only write that always stays enabled; the queue handles it (D8) |

**The shell (S32)** carries the connection state and the pending-upload counter on every screen. Offline is a state of the shell, not a screen of its own.

## 2. The error-code map

The Backend returns codes, never sentences (`errors.md`, `conventions.md`). Each code maps to a message key, and the App renders the key in the active language (NFR-USE-01). Tone rule: what happened, then what the user can do, in one sentence, no blame, no jargon.

| Code family | Key | Where it is shown | Retry |
| :-- | :-- | :-- | :-- |
| `400`, `422` | `err.invalid_request` | At the field or the action | No: the request itself is wrong |
| `401` | `err.session_expired` | Shell banner, then sign-in | Once, through the refresh in FR-AUTH-03 |
| `403` | `err.not_allowed` | On the action | No |
| `NO_ACTIVE_FARM` | — (state, not an error) | S08 create-a-farm screen | No: show the create-a-farm screen |
| `404` on a farm resource | `err.not_found` | The screen that asked | No. Shown as not found, never as forbidden (FR-FRM-03) |
| `409` | per operation (`err.email_taken`, `err.node_already_paired`) | The field or the button | No |
| `413`, `415` | `err.image_rejected` | The queue item (D8 `rejected`) | No: terminal, the user retakes or deletes |
| `429` | `err.too_many_requests` | Shell banner | After the wait the response states |
| `500`, `503` | `err.server_problem` | The screen that asked | Yes, one manual retry |
| `AGENT_UNAVAILABLE` | `err.agent_unavailable` | The chat | Yes, manual |
| `NO_DATA_IN_RANGE` | `err.no_data_in_range` | The report screen | No: the user changes the period |
| `REPORT_FAILED` | `err.report_failed` | The report screen | Yes, manual |

Every key exists in both languages. No screen hard-codes a user-visible string: the strings live in the App's bilingual catalog and the Flutter track owns them.

Match `NO_ACTIVE_FARM` before the generic `404` on a farm resource row; it is the S08 no-farm state, not a missing resource.

## 3. Screen-level decisions the PRD left open

| # | Screen or step | Decision | Why this is the simple one |
| :-- | :-- | :-- | :-- |
| 1 | **S01 launch check** | A splash with the app mark, held until the session check finishes, hard-capped at 3 s, then the outcome of F1 | No new screen, and the check gets something to show |
| 2 | **S08 no farm** | Empty state "You are not a member of any farm yet" with a create action. The same screen serves a user removed from every farm | One screen, two messages, no new flow |
| 3 | **S06 verification banner** | One line under the app bar on every screen: the reminder, a resend action, a dismiss. Not a gate (FR-AUTH-05) | It already exists in the PRD; this fixes where and what |
| 4 | **S05 reset completion** | Two fields (new, confirm) and the rule: minimum 8 characters, no composition rules. Mismatch caught on the device | The simplest rule that is not security theatre |
| 5 | **S10 farm switcher** | Dropdown in the app bar, hidden when the user has one farm. Changing it changes the role with it, because the role is per farm (`farm_members.role`) | No new screen, and it settles the dual-role case: the role follows the farm |
| 6 | **S34 field boundary / mission area** | Drawn on the farm map by tapping points: 3 or more points close a polygon, stored as GeoJSON in `fields.boundary` (FR-MAP-01). The same component draws a mission sub-area (FR-MSN-01). No coordinate entry and no drawing library beyond `flutter_map` | One component, free, and it is what the map already is |
| 7 | **S15 camera: which field** | A field selector at the top of the camera screen, defaulting to the last field used in the active farm, preselected when the farm has one field | Closes FR-CAM-01's missing `field_id` without a new step in the journey |
| 8 | **S16 upload status** | A list of the queue, one row per photo, with the D8 state. Reachable from the dashboard counter and from S27 | It is the counter's natural destination |
| 9 | **S27 sync diagnostics** | Connection state, pending count, last successful sync, and the failed items with their reason | FR-SETT-03 already names these four |
| 10 | **S30 QR scan / S31 nodes** | S30 is the camera in QR mode; a successful scan asks for the field in the same sheet. S31 lists the farm's nodes with rename and remove (FR-MON-07). | The scanner is the phone camera, which already exists |
| 11 | **S33 logout** | A confirm sheet: sign out / cancel. If the queue is not empty it adds "N photos are still uploading". Signing out keeps the queue on the device and resumes it on the next sign-in of the same user | No data loss and no new screen |
| 12 | **S24 conversations** | Newest first, titled by the first message, tap to open. No rename, no delete | The endpoint already returns them |
| 13 | **S28 farm & fields** | Fields with add, rename and redraw. **No delete of a field in v1**: a field with detections would orphan them | Removing a capability beats defining cascade rules nobody asked for |
| 14 | **S26 / S07 profile and verify** | Profile shows name, email and language, editable. S07 shows one success line and a button back into the app | Nothing new to build |
| 15 | **S22 create mission** | Title, field, optional sub-area (§3 row 6), checklist items, optional assignee | Exactly what FR-MSN-01/02 name |
| 16 | **S21 mission detail** | Ticking a task and changing the mission status are both allowed to every farm member; `assigned_to` is informational | It is what the endpoint already allows; restricting it needs a rule the PRD does not have |
| 17 | **Photo inside a mission** | Capture started from a mission stamps `mission_id` on the detection. No separate gallery inside the mission | One field on the existing path, no new screen |
| 18 | **S18 filters** | Field, status, disease, period (default: last 30 days), minimum confidence. Applied on change; clear resets to the defaults. No results shows the empty state with the clear action | The six filters the PRD names, with the defaults fixed |
| 19 | **S18 long history** | Cursor pagination, 20 per page, "load more" at the end (conventions) | It is the convention already written |
| 20 | **S19 analytics** | Line chart for the trend (day or week), bar chart for disease counts, hotspot circles on the map. No data reads "Not enough data yet: a report needs at least one completed detection" | Three visuals for the three questions FR-ANL asks |
| 21 | **Hotspot shape** | A circle: the centroid of the detections in the group, radius scaled by count, 50 m to 300 m | A circle needs no new geometry type and reads on a phone |
| 22 | **S23 chat** | Opens with a one-line hint, no sample questions. Under each reply: confidence as a band (high ≥ 0.75, medium 0.50-0.75, low < 0.50) and sources as a collapsed list of titles | NFR-SAFE-02 says "if supported"; a band reads where a raw number does not |
| 23 | **S25 reports** | Scope (whole farm or one field), period preset (last 7 / 30 / 90 days), language follows the app. No custom date range in v1. The file is saved to the app's documents directory as `agroscout-<farm>-<from>-<to>.pdf` and shared with the system share sheet; it stays until the user deletes it | Closes UC-05's open period question by removing the custom range instead of designing a date picker |
| 24 | **Map with no network** | No tile pre-download in v1. When tiles fail the map draws field polygons and markers on a blank canvas with one line: "Map unavailable offline". Markers come from the Local DB | Caching OSM tiles is a policy question (ADR-007) and a feature nobody asked for |
| 25 | **No-GPS photo** | Kept, listed in History with "no location", absent from the map (I2 rule 2). Nothing is blocked at capture | It is what the contract already says; this fixes the silence |
| 26 | **Rejected photo** | `413`/`415`/`422` moves the item to `failed` with `failure_code` set, and the queue stops retrying it automatically: retry becomes manual only. The row offers retake or delete | Keeps D8 at the five states FR-SYNC-03 requires, and stops the infinite retry without a sixth state |
| 27 | **Stale session with stored data** | With an expired refresh token and data in the Local DB the app opens read-only on that data, the shell says "Showing saved data, sign in to sync", and capture stays enabled into the queue. Reports, chat, members and node pairing are disabled until sign-in | It keeps the field worker working and states the truth instead of an empty screen |
| 28 | **Reinstall or new device** | The Local DB is device-local: after a reinstall the queue is empty and the app follows the normal first launch (F1). Nothing is restored beyond the account's own data | No restore feature is implied |
| 29 | **Deep link while signed out** | The link opens the app; if the session is absent or expired the user signs in first, then the pending action runs once (verify, or open the detection). An expired link shows one line and no dead end | One deferred action, no new state machine |
| 30 | **Adding a member who has no account** | `404` on the add: "No account with this email. Ask them to register first." No invitation email in v1 | Matches the direct-add decision (2026-12-02); invitations would be a new service |
| 31 | **Member joins** | The farm appears in the new member's switcher on the next load. No notification in v1; `OQ-09` may add one | No pipeline is invented ahead of the notification decision |
| 32 | **S04 forgot password** | One sentence in every case: "If an account exists for this address, a reset link is on its way". The screen does not change on success or failure | The endpoint already hides the difference; the screen must not undo it |
| 33 | **S11 dashboard, empty farm** | The four metric cards at zero, the map with the farm's field polygons, and one card in place of the lists: "No inspections yet" with a capture button. If the farm has no field yet the same card says "Draw your first field" and opens the map in draw mode | One card covers both empty cases and no new screen |
| 34 | **Capture with no field** | The camera button is disabled with one line pointing to the map. The App never creates a field from the camera | It keeps field creation where the boundary is drawn |
| 35 | **Reports and analytics for a Worker** | Analytics is visible read-only; the reports entry is hidden, because export is not a Worker permission | It follows the role matrix instead of inventing a screen rule |

## 4. What is still open here

`OQ-09` (the notification event list, provider and categories). Everything else in this file is decided, and a change to any row is a change to the Flutter track's contract, so it goes past the Backend and the AI tracks before it is merged.
