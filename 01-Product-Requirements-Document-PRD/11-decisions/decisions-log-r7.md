# Decisions Log: r7

Status: Draft    Owner: Backend lead (everyone reviews)    Version: 1.0    Date: 2026-12-03
PRD refs: the whole PRD. SDD refs: `06-cross-cutting/ui-behaviour.md`, `06-cross-cutting/auth-and-roles.md`, `01-integration/contracts/`

## What this is

The app-journey review of 2026-12-03 walked 15 flows and 34 screens and found 63 gaps: screens with no definition, steps with no behaviour, states with no treatment, roles that cannot finish their own path, and contradictions between the PRD and the SDD.

Five of them (G57 to G60, and G63) were answered by the product owner on 2026-12-03. The rest were delegated with one rule: **pick the most suitable and the simplest solution for each**, preferring to remove an undefined requirement over inventing a feature, preferring the option that adds no new endpoint, no new screen and no new external service, and never inventing behaviour that changes what the app does for the user without flagging it.

This log is the record of that. One row per gap. Where a row is marked **least sure**, that is a decision the product owner should look at first: it is the one most likely to be the wrong kind of simple.

## The log

| Gap | Screen or step | Decision | Why this is the simplest |
| :-- | :-- | :-- | :-- |
| **G01** | S01 launch | A splash with the app mark, held until the session check finishes, capped at 3 s | No new screen; the existing check gets something to show |
| **G02** | S08, S30, S31, S27 | Each named screen got one definition: no-farm empty state, QR mode of the camera, node list, sync diagnostics | They already existed in the PRD and the API; only the screen text was missing |
| **G03** | S25 reports | A setup row: scope (farm or field), period preset (7/30/90 days), language follows the app | No date picker; the three presets cover the use case |
| **G04** | S06 verification banner | One line under the app bar on every screen: reminder, resend, dismiss | It already existed in FR-AUTH-05; this fixes where and what |
| **G05** | S05 reset completion | Two fields (new, confirm), minimum 8 characters, mismatch caught on the device | Simplest rule that is not security theatre |
| **G06** | S34 field boundary | Tap points on the map, 3 or more close a polygon, stored as GeoJSON | One free component (`flutter_map`), no drawing library, no coordinate entry |
| **G07** | Camera: which field | Field selector at the top of the camera, defaulting to the last field used in the active farm | Closes the missing `field_id` without adding a step to the journey |
| **G08** | S10 farm switcher | Dropdown in the app bar, hidden when the user has one farm | No new screen; the role follows the farm |
| **G09** | S16 upload status | The queue as a list, one row per photo with its D8 state | Natural destination of the counter that already exists |
| **G10** | S33 logout | Confirm sheet: sign out or cancel | One sheet, no new screen |
| **G11** | S24 conversations | Newest first, titled by the first message, no rename and no delete | The endpoint already returns them; renaming is a feature nobody asked for |
| **G12** | S22 create mission | Title, field, optional sub-area, checklist items, optional assignee | Exactly what FR-MSN-01/02 name, nothing more |
| **G13** ⚠️ **least sure** | S28 farm and fields | Add, rename and redraw a field. No field deletion in v1 | Deleting a field with detections needs cascade rules nobody asked for |
| **G14** | S26, S07 | Profile shows name, email and language, editable; S07 shows one success line | Nothing new to build |
| **G15** | Interface copy | One bilingual string catalog owned by the Flutter track; no screen hard-codes a string | One place, two languages, testable with a static check |
| **G16** | Error display | Every code family maps to one key, one place to show it, one retry rule | Written once as a table instead of 34 times as sentences |
| **G17** | S04 forgot password | One sentence in every case: if the account exists, a link is on its way | The endpoint already hides the difference; the screen must not undo it |
| **G18** | S18 filters | Field, status, disease, period (default 30 days), minimum confidence; applied on change; clear resets | The six filters the PRD names, with the defaults fixed |
| **G19** | S18 no results | Empty state with a clear-filters action | One rule covers every filtered list |
| **G20** | S19 charts | Line chart for the trend, bar chart for disease counts, circles on the map | Three visuals for the three questions FR-ANL asks |
| **G21** | Hotspots | A circle: centroid of the group, radius scaled by count, 50 m to 300 m | No new geometry type and it reads on a phone |
| **G22** | Mission status | Every farm member may tick a checklist item and change the status; `assigned_to` is informational | It is what the endpoint already allows; restricting it needs a rule the PRD does not have |
| **G23** | Mission area | The same polygon component as the field boundary | One component, reused |
| **G24** ⚠️ **least sure** | Photo inside a mission | Capture started from a mission stamps `mission_id` on the detection; no separate gallery | One field on the existing path, no new screen |
| **G25** | Sources and confidence | Confidence as a band (high, medium, low) and sources as a collapsed list of titles | A band reads where a raw number does not |
| **G26** | Photo without GPS | Kept, listed as "no location", absent from the map; nothing blocked at capture | It is what the contract already says; this fixes the silence |
| **G27** ⚠️ **least sure** | Queue on logout | The queue stays on the device and resumes when the same user signs in again | No data loss and no new screen |
| **G28** | Rejected photo | `413`/`415`/`422` moves the item to `failed` with a reason and stops the automatic retry; retake or delete | Keeps D8 at five states and stops the infinite retry |
| **G29** ⚠️ **least sure** | Member added | The farm appears in the new member's switcher on the next load; no notification in v1 | No pipeline invented ahead of the notification decision |
| **G30** ⚠️ **least sure** | Deep link while signed out | Sign in first, then the pending action runs once | One deferred action, no new state machine |
| **G31** ⚠️ **least sure** | Report file | PDF named `agroscout-<farm>-<from>-<to>.pdf` in the documents directory, shared through the share sheet, kept until deleted | No report library to build or expire |
| **G32** | Unverified email | No functional restriction at all; resend once per 60 seconds | FR-AUTH-05 already says verification is not a gate |
| **G33** ⚠️ **least sure** | Member with no account | `404` shown as "No account with this email. Ask them to register first." No invitation email | Invitations would be a new service and a new flow |
| **G34** | Loading states | Skeleton or spinner within 200 ms on every screen that reads data | One rule for all screens |
| **G35** ⚠️ **least sure** | Empty dashboard | Cards at zero, the map with the field polygons, and one card: "No inspections yet" with a capture button | One card covers both empty cases |
| **G36** ⚠️ **least sure** | Map offline | No tile pre-download in v1; polygons and markers draw on a blank canvas with one line | Tile caching is a policy question (ADR-007) and a feature nobody asked for |
| **G37** | Connection indicator | It lives in the shell (S32), so it is on every screen | One component instead of a per-screen element |
| **G38** | Long history | Cursor pagination, 20 per page, "load more" at the end | It is the convention already written in the SDD |
| **G39** | Analytics without data | "Not enough data yet: a report needs at least one completed detection" | One sentence, no new screen |
| **G40** | Node offline threshold | Offline when no reading has arrived for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`) | The state was unbuildable while the threshold was TBD |
| **G41** | Empty chat | A one-line hint, no sample questions | No content to author and nothing to translate twice |
| **G42** | No data in range | The error map's sentence on the report screen; the user changes the period | It is already an error code, so it is a key, not a new flow |
| **G43** | Report generation failed | The error map's sentence plus one manual retry | Same treatment as any server error |
| **G44** | General errors | `500`, `503` and `429` all appear in the error map with their retry rule | Three rows in a table that already exists |
| **G45** ⚠️ **least sure** | Reinstall or new device | The Local DB is device-local: the queue starts empty and the app follows the normal first launch | No restore feature is implied |
| **G46** | Expired token with stored data | Read-only on the stored data, the shell says so, capture still queues | Keeps the field worker working and states the truth |
| **G47** ⚠️ **least sure** | Worker and node pairing | The Worker cannot pair a node; it stays with Owner and Farm Manager | Keeps the role matrix as it is instead of adding a permission |
| **G48** | Worker and capture | The Worker captures in any field of the farm; with no field the camera is disabled with one line | Field creation stays where the boundary is drawn |
| **G49** ⚠️ **least sure** | Agronomist and reports | The Agronomist exports, as the role matrix already says | No change to the matrix |
| **G50** ⚠️ **least sure** | A farm with one Owner | No ownership transfer in v1; the last-owner rule stops a farm reaching zero Owners; recovery is the password reset | Transfer is a new flow; this states the limit instead of hiding it |
| **G51** | Dual role | The interface follows the role of the active farm | The role is already per farm in the data |
| **G52** ⚠️ **least sure** | Field boundary edits | Owner and Farm Manager draw and redraw; Agronomist and Worker read only | Matches the matrix's View Only on farm management |
| **G53** | Member role change and removal | Owner only, `PATCH` and `DELETE /farms/{farm_id}/members/{user_id}`, `409 LAST_OWNER` | The endpoints exist; only the requirement was missing |
| **G54** | Worker and analytics | Visible read-only | There is no write endpoint in analytics at all |
| **G55** | Worker and mission status | The Worker may close a mission | Same as G22; the PATCH is already open to every role |
| **G56** | Removed from every farm | The same no-farm screen with a different message | One screen, two messages |
| **G57** | Live camera images | Removed: stills only, no live stream | The user's decision (2026-12-03); ADR-008 already said so |
| **G58** | Image interpretation | "Ask Agro": the detection and its image travel into the conversation | The user's decision (2026-12-03); it is what the chat already does |
| **G59** | Language and notice | Bilingual app; the notice is one Backend constant in `ar` and `en` | The user's decision (2026-12-03); one constant, no stored column |
| **G60** | Push notifications | The capability is decided, the event list stays TBD under OQ-09; contract I11 written | The user's decision (2026-12-03); no provider committed |
| **G61** | I6 path | The camera is a screen inside the App; the contract title and text say so | D1 and D2 already drew it that way |
| **G62** | Farm boundary | No polygon for the farm in v1; the map frames its fields | One geometry per level, no outline that has to agree with its fields |
| **G63** | UX folder | Reference for visual style only; the "Approved Baseline" label is removed from all 17 files that carried it; the SDD is the source of behaviour | The folder was never approved and cannot be followed as written |
| **G64** | Buffered readings after a re-pair | No user-facing warning in v1. The Backend cannot observe the node's buffer, and no API or firmware signal is added. The operating instruction is to allow pending readings to upload before re-pairing | A warning cannot be enforced without a buffer signal, which is not added in v1. The procedural instruction is the v1 mitigation |
| **G65** | No-GPS image attribution | A no-GPS image is attributed only to the field selected in the camera; there is no separate sub-field zone identifier in v1 | This records the FR-CAM-02 no-location interpretation without adding a separate zone identifier |
## Where each decision lives

- The screen-level rules (the four states, the error map, the 35 screen decisions) are in `SDD/06-cross-cutting/ui-behaviour.md`. That file is the one place to change them.
- The role decisions are in `PRD/03-Users-and-Roles/user-roles.md` and `SDD/06-cross-cutting/auth-and-roles.md`.
- The requirement changes are in the PRD: `FR-MON-02/03/07`, `FR-CAM-01/02`, `FR-MAP-01/03`, `FR-MSN-01/03`, `FR-ANL-03`, `FR-REP-01/05`, `FR-AUTH-04/05/06/08`, `FR-FRM-07`, `FR-SETT-05`, `NFR-USE-01/02`.
- The contract changes are in the SDD: `I2` v0.3.0, `I5` v0.2.0, `I6`, the new `I11`, `D8`, `D7`, `ADR-007`, `ADR-008`.

## The 14 rows to read first

`G13`, `G24`, `G27`, `G29`, `G30`, `G31`, `G33`, `G35`, `G36`, `G45`, `G47`, `G49`, `G50`, `G52`.

Most of them share one shape: **a capability is left out of v1** (field deletion, tile caching, invitations, ownership transfer, queue restore after a reinstall). Leaving it out is the simplest answer, and it is the one that is hardest to notice later, which is why they are marked.
