# Notification & Alert Dispatch Engine

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- Do not design this in this round. Notifications are deferred: the events and the transport are both open (`I11`, `OQ-09`).
- Mark FCM, Twilio and SendGrid out as a stack: no provider is chosen, and the zero-budget rule rules out paid SMS.
- Keep the one designed surface: an in-app notification fed by the same payload (`I11` rule 4, and `ui-behaviour.md`).
- If an event list is needed, it goes to Mostafa as a product decision with the event ids from the PRD. Do not invent events here.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I11-notifications.md`.
- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md`: `OQ-09`.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` and `errors.md` line 93.

**Done when:**
- No provider is named as chosen.
- The file points at `OQ-09` for the open list.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

FCM (Firebase Cloud Messaging) push notifications and SMS alerts.

## Alert Channels

FCM for urgent mobile push notifications, Twilio for critical SMS frost/heat alerts, and SendGrid for PDF reports.
