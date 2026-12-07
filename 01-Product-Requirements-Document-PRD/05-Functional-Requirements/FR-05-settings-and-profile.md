# FR-05: Settings & Profile Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Settings & Profile  
> **Source Reference**: `Source File.docx` (§3 F5)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F5)

Provides user account administration, network and synchronization diagnostic indicators, and secure session termination.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F5)

### FR-SETT-01: Profile & Account Information Management `[Confirmed]` (Source: §3 F5)
- **Requirement Statement**: The system shall enable authenticated users to view and update their personal profile information and manage account settings.
- **Rationale**: Ensures accurate account ownership and contact information across agricultural tenancies.
- **Verification**: Update user profile fields (e.g., name, contact details) and verify immediate persistence across client and backend.

### FR-SETT-02: Application & Notification Preferences (REMOVED `2026-12-02`)
- **Status**: Removed. No requirement is defined here.
- **Reason**: The source file lists application visual preferences and alert notification thresholds under `§3 F5`, but nothing in the platform stores or applies them: there is no preference model, no notification pipeline in the baseline, and no interface for the Flutter client to call. Keeping the requirement would specify a screen that cannot be implemented `(Decision: 2026-12-02)`.
- **ID handling**: `FR-SETT-02` is retired and is not reused. `FR-SETT-03` and `FR-SETT-04` keep their existing numbers.
- **Downstream**: `US-05.2`, `AC-05.2`, and the `§3 F5.2` traceability row are removed with it.
- **Successor**: notifications came back as a decided capability on 2026-12-03 under a new ID, `FR-SETT-05`. What was retired here is the preference screen for a pipeline that did not exist; `FR-SETT-02` itself stays retired and is not revived.

### FR-SETT-03: Connectivity & Synchronization Diagnostics `[Confirmed]` (Source: §3 F5)
- **Requirement Statement**: The settings interface shall display real-time diagnostics of client network connectivity and the operational status of the offline synchronization engine (e.g., active connection state, pending upload queue size, and last sync timestamp).
- **Rationale**: Provides field workers with visibility into whether their mobile device is connected and whether background synchronization is operating normally.
- **Verification**: Simulate network disconnections and verify that the connectivity status indicator changes state accordingly.

### FR-SETT-04: Secure Session Logout `[Confirmed]` (Source: §3 F5)
- **Requirement Statement**: The system shall provide a secure logout mechanism that terminates the active user session and clears sensitive in-memory credentials on the device.
- **Rationale**: Prevents unauthorized access when mobile devices are shared among farm personnel.
- **Verification**: Trigger logout action, verify session invalidation, and confirm the app redirects to the authentication entry screen.
- **Session mechanism**: Server-side token revocation and local credential clearing are defined in `FR-AUTH-04`; this requirement defines where logout is offered, `FR-AUTH-04` defines what it does.

### FR-SETT-05: Notifications — Capability Decided, Event List TBD `[Confirmed / TBD]` (Source: §3 F5; Decision: 2026-12-03)
- **Requirement Statement**: The system shall deliver notifications to the user's device for a defined set of farm events. The capability is decided `(Decision: 2026-12-03)`. The list of events that produce a notification, the delivery provider, and whether the user can switch categories on or off are **[TBD]** and are tracked as `OQ-09` in `02-Scope/open-questions.md`.
- **Rationale**: Field work happens away from the phone. A notification is what lets an owner learn that something needs attention without holding the app open, and the team wants the capability in the design now even though the event list is still being chosen.
- **Verification**: With the event list still TBD, verification covers the transport only: trigger a test notification from the Backend and verify it reaches the device and opens the screen it refers to. Event-specific verification is added when `OQ-09` is closed.
- **ID note**: `FR-SETT-02` was retired on 2026-12-02 and is not reused. This requirement supersedes its intent without reviving the ID.
- **Boundary**: this requirement does not bring back a preferences screen. Until `OQ-09` fixes the categories, there is nothing for a preference screen to control.
