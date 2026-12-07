# User Stories Catalog

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Agile Artifacts  
> **Source Reference**: `Source File.docx` (§3, §4 F19)

---

## 1. User Story Mapping Overview

All user stories are derived directly from the twelve core features and explicit functional bullet points defined in Section 3 of `Source File.docx`, structured using standard Agile format:
`As a [Role], I want to [Capability], So that [Agronomic / Operational Benefit].`

---

## 2. Epics & User Stories

### Epic 0: Authentication & Session (`FEAT-00`) `(Decision: 2026-12-02)`
- **US-AUTH-01 (Sign In)**: As a registered user, I want to sign in with my email and password, so that I reach my farms without depending on any other provider.
- **US-AUTH-02 (Registration Without a Gate)**: As a new user, I want my account to be usable the moment I register, so that a verification email never blocks field work.
- **US-AUTH-03 (Staying Signed In)**: As a returning user, I want the app to restore my session without asking for my password again, so that opening the app is a single tap.
- **US-AUTH-04 (Secure Logout)**: As a user on a shared device, I want logout to end my session on the server and clear my credentials from the phone, so that the next person cannot act as me.
- **US-AUTH-05 (Verification Reminder & Confirmation)**: As a user who has not verified my email, I want a reminder I can dismiss and a link that actually marks my address verified, so that I can confirm it later without losing access now.
- **US-AUTH-06 (Forgot Password)**: As a user who cannot remember my password, I want to request a reset link without revealing whether my address is registered, so that my account is not discoverable by others.
- **US-AUTH-07 (Reset Password)**: As a user with a reset link, I want to set a new password and be told clearly when the link is no longer valid, so that I am not left guessing.
- **US-AUTH-08 (Offline Access)**: As a field scout with an expired token and no signal, I want to open the app on my cached data, see that I am offline, and keep my queued records private to my account, so that a day in the field is never lost.

---

### Epic 1: Dashboard & Operational Overview (`FEAT-01`)
- **US-01.1 (Farm Summary & Recent Detections)**: As a Farmer, I want to see my farm information, the most recent disease detections, and the latest sensor readings with any reading above the humidity baseline marked, so that I have an immediate snapshot of field conditions `(Source: §3 F1; Decision: 2026-12-03)`.
- **US-01.2 (Navigation Shortcuts)**: As a Field Worker, I want quick shortcuts to the map, monitoring, missions, history, analytics, and reports, so that I can navigate to active work with one tap `(Source: §3 F1)`.
- **US-01.3 (Pending Sync Counter)**: As a Field Scout, I want to see an indicator showing how many records are pending synchronization, so that I know whether my offline field records have reached the server `(Source: §3 F1)`.
- **US-01.4 (Weather Context)**: As a Farmer, I want to view weather information on the dashboard when a data feed is connected, so that I can anticipate weather-induced crop risks `(Source: §3 F1)`.

---

### Epic 2: Geospatial Farm Map (`FEAT-02`)
- **US-02.1 (Field Boundary Visualization)**: As a Farm Manager, I want to see every field of my active farm drawn on an interactive map, so that I can see each field's boundary clearly. A farm is a view that groups its fields and has no outline of its own `(Source: §3 F2; Decision: 2026-12-02)`.
- **US-02.2 (Geotagged Disease Pins)**: As an Agronomist, I want disease detections to appear as markers on the map when valid GPS or zones are available, so that I know exactly where infections are occurring `(Source: §3 F2)`.
- **US-02.3 (Marker Detail Inspection)**: As a Farmer, I want to tap a map marker to view the foliage photo, disease label, timestamp, and confidence score, so that I can inspect the visual evidence behind the detection `(Source: §3 F2)`.
- **US-02.4 (Spatial Navigation)**: As a Field Scout, I want to pan and zoom between fields and affected areas inside my active farm, and switch farms from the selector, so that I can plan my inspection walking route `(Source: §3 F2; Decision: 2026-12-02)`.

---

### Epic 3: Live Monitoring & Sensors (`FEAT-03`)
- **US-03.1 (Telemetry Dashboard)**: As a Farmer, I want to view current temperature, air humidity, and soil moisture readings along with device operational status, so that I can detect adverse environmental spikes `(Source: §3 F3)`.
- **US-03.2 (Captured Photo Review)**: As a Farm Manager, I want to see the photos captured in the field next to the diagnosis of each one, so that I can check crop conditions without walking the plot `(Source: §3 F3; Decision: 2026-12-03)`.
- **US-03.3 (Live Diagnosis Display)**: As an Agronomist, I want to see backend-generated disease results and open full detection details from the monitoring view, so that I can review incoming diagnoses immediately `(Source: §3 F3)`.
- **US-03.4 (Adaptive Update Cadence)**: As an Embedded Engineer, I want the client telemetry interface to poll the backend every 10 to 15 seconds while nodes report every ~5 to 15 minutes, so that device power is preserved `(Source: §3 F3)`.
- **US-03.5 (QR Node Pairing)**: As a Farm Manager, I want to link a new sensor node to a field by scanning the QR code on its enclosure, so that the node's readings land under the right field without typing serial numbers and without linking the same node twice `(Source: §4 F17; Decision: 2026-12-03)`.
- **US-03.6 (Correcting a Sensor Node)**: As a Farm Manager, I want to rename a node or remove it from its field, so that a mis-scanned code or a board moved to another field does not stay wrong forever `(Decision: 2026-12-03)`.

---

### Epic 4: History & Agronomic Auditing (`FEAT-04`)
- **US-04.1 (Historical Log Review)**: As an Agronomist, I want to review past inspection records showing disease name, photo, date/time, GPS coordinates, confidence score, and the sensor readings from the same field around the capture time, so that I have a complete diagnostic audit trail `(Source: §3 F4; Decision: 2026-12-03)`.
- **US-04.2 (Multi-Filter Auditing)**: As a Farm Manager, I want to filter historical records by farm, field, date range, and disease type, so that I can evaluate specific seasonal pathogen outbreaks `(Source: §3 F4)`.
- **US-04.3 (Map Re-Localization)**: As a Field Scout, I want to open any historical finding's location on the farm map, so that I can walk back to the exact physical spot for re-inspection `(Source: §3 F4)`.

---

### Epic 5: Settings & Preferences (`FEAT-05`)
- **US-05.1 (Profile Administration)**: As a User, I want to view and update my profile information and account settings, so that my contact details remain accurate `(Source: §3 F5)`.
- **US-05.3 (Sync Diagnostic & Logout)**: As a Field Worker, I want to check my connectivity/sync status and be able to log out securely, so that I know my device is operating safely `(Source: §3 F5)`.
- **US-05.4 (Notifications)**: As a Farm Manager, I want to be told when something on my farm needs attention, so that I do not have to keep the app open to find out `(Source: §3 F5; Decision: 2026-12-03)`.

> **US-05.2 was removed on 2026-12-02** with `FR-SETT-02`. The ID is retired and is not reused.

---

### Epic 6: Offline Mode & Synchronization (`FEAT-06`)
- **US-06.1 (Local Offline Caching)**: As a Field Scout, I want to capture photos and inspection records without internet connectivity, so that I can continue scouting in remote rural fields without interruption `(Source: §3 F6)`.
- **US-06.2 (Automated Upload on Reconnection)**: As a Field Scout, I want the application to automatically upload pending records when internet returns, so that I do not need to manually trigger sync `(Source: §3 F6)`.
- **US-06.3 (Five-State Sync Tracking)**: As a User, I want to see clear item statuses (`Pending Upload`, `Uploading`, `Processing`, `Completed`, `Failed`), so that I know the exact state of my submissions `(Source: §3 F6)`.
- **US-06.4 (Deduplication on Retry)**: As a Backend Engineer, I want the system to handle retries cleanly without creating duplicate records, so that data integrity is maintained `(Source: §3 F6)`.
- **US-06.5 (Inference Dependency Awareness)**: As a Farmer, I want the app to inform me that backend diagnosis requires upload and processing, so that I understand why an offline image has no immediate AI result `(Source: §3 F6)`.

---

### Epic 7: Farm Analytics (`FEAT-07`)
- **US-07.1 (Daily & Weekly Trend Comparison)**: As a Farmer, I want to compare disease detection counts by day and week, so that I can evaluate whether infections are spreading or receding `(Source: §3 F7)`.
- **US-07.2 (Frequent Pathogen Identification)**: As an Agronomist, I want to see the most frequently detected diseases and recurring problem areas, so that I can recommend preventative measures `(Source: §3 F7)`.
- **US-07.3 (Visual Chart Summaries)**: As a Farm Manager, I want to view analytical trends via visual charts and spatial map summaries filtered by farm or field, so that I can present findings to stakeholders `(Source: §3 F7)`.

---

### Epic 8: Scouting Missions (`FEAT-08`)
- **US-08.1 (Mission Area Scoping)**: As a Farm Manager, I want to select a target farm, field, inspection area, or coordinate location when creating a mission, so that scouts know where to go `(Source: §3 F8)`.
- **US-08.2 (Checklist Assignment)**: As a Field Scout, I want to view a clear checklist of required inspection tasks for my assigned mission, so that I do not miss any critical field steps `(Source: §3 F8)`.
- **US-08.3 (Three-State Lifecycle Tracking)**: As a Farm Manager, I want to track mission statuses across `Pending`, `In Progress`, and `Completed`, so that I know the progress of daily field scouting `(Source: §3 F8)`.
- **US-08.4 (Initial Autopilot Boundary)**: As a Product Owner, I want mission definitions to focus on human inspection routes without autonomous drone flight control, keeping initial delivery focused and safe `(Source: §3 F8, §7)`.

---

### Epic 9: Export Reports (`FEAT-09`)
- **US-09.1 (Comprehensive PDF Export)**: As an Agronomist, I want to export shareable PDF reports containing foliage photos, disease names, timestamps, and GPS coordinates, so that I can document field diagnoses formally `(Source: §3 F9)`.
- **US-09.2 (Telemetry Exhibit Inclusion)**: As a Farmer, I want the PDF report to include relevant sensor readings when available, so that agricultural advisors understand the environmental context `(Source: §3 F9)`.
- **US-09.3 (Save & Share Integration)**: As a Farm Manager, I want to save reports to my phone or share them via messaging and email for a selected farm or field, so that my team receives fast updates `(Source: §3 F9)`.

---

### Epic 10: Multiple Farms & Fields (`FEAT-10`)
- **US-10.1 (Multi-Farm & Field Hierarchy)**: As an Owner, I want to associate multiple farms with my account and create fields under each farm, so that I can manage my entire agricultural enterprise in one platform `(Source: §3 F10)`.
- **US-10.2 (Strict Relational Association)**: As a Farm Manager, I want sensors, detections, missions, and history to remain bound to their correct farm and field, so that data never gets mixed up `(Source: §3 F10)`.
- **US-10.3 (Instant Active Farm Switching)**: As a Farmer, I want to switch my active farm easily and review each farm independently, so that I can manage separate locations with zero confusion `(Source: §3 F10)`.
- **US-10.4 (Direct Member Addition)**: As an Owner, I want to add a registered user to my farm by email and give them a farm role, so that my team gets access without an invitation round-trip `(Decision: 2026-12-02)`.
- **US-10.5 (Safe Farm Creation Retry)**: As a Farm Owner, I want the app to check whether my farm was created before it tries again, so that one attempt never leaves me with two farms `(Decision: 2026-12-02)`.
- **US-10.6 (Correcting Farm Membership)**: As a Farm Owner, I want to change a member's role or remove them, so that a wrong role does not stay on someone's account, while the farm always keeps an Owner `(Decision: 2026-12-03)`.

---

### Epic 11: Camera Image & Location Submission (`FEAT-11`)
- **US-11.1 (Crop Problem Photo Capture)**: As a Field Scout, I want to capture an image of a plant exhibiting disease symptoms using the mobile phone camera, so that the system can analyze it. Other image imports remain TBD `(Source: §3 F11)`.
- **US-11.2 (Pipeline Dispatch)**: As a Mobile Developer, I want captured photos to be transmitted through the agreed camera/app/backend pipeline, so that central processing can take place `(Source: §3 F11)`.
- **US-11.3 (GPS & Time Metadata Tagging)**: As an Agronomist, I want images to have GPS coordinates and capture timestamps attached, so that findings can be plotted on the Farm Map `(Source: §3 F11)`.

---

### Epic 12: AI Agricultural Agent (`FEAT-12`)
- **US-12.1 (Conversational Disease Inquiry)**: As a Farmer, I want to ask questions about plant diseases and suspected crop problems in natural language, so that I can understand what is affecting my crops `(Source: §3 F12)`.
- **US-12.2 (Ask Agro)**: As a Field Scout, I want to press Ask Agro on a result and have the agent explain that photo and that result, so that I understand what it found on my plant and what to do about it `(Source: §3 F12; Decision: 2026-12-03)`.
- **US-12.3 (Actionable Prevention & Treatment)**: As a Farmer, I want the assistant to explain symptoms, causes, and effects and suggest practical treatment and prevention steps, so that I can take corrective action `(Source: §3 F12)`.
- **US-12.4 (Contextual Follow-Up Q&A)**: As an Agronomist, I want to ask follow-up questions using past detections as context, so that I can have an ongoing dialogue about problem areas `(Source: §3 F12)`.
- **US-12.5 (Explicit Uncertainty Communication)**: As a Farmer, I want the AI assistant to communicate uncertainty clearly and frame its output as guidance rather than guaranteed diagnosis, so that I make informed, cautious chemical choices `(Source: §3 F12)`.
