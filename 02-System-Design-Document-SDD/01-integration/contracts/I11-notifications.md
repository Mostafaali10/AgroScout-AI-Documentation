# I11: Backend → App (Notifications)
Status: Draft    Owner: Backend + Flutter    Version: 0.1.0 (contract)
PRD refs: FR-SETT-05, NFR-USE-01
Updated: 2026-12-03 (new: notifications are a decided capability, the event list is TBD under OQ-09)

## Purpose

The Backend tells the user's device that something on the farm needs attention. The capability is decided (`FR-SETT-05`, 2026-12-03). What is not decided is which events produce a notification, who provides the transport, and whether the user can switch categories off — all three are `OQ-09`.

## What this contract fixes and what it leaves open

| Item | State | Note |
| :-- | :-- | :-- |
| The capability | **Decided** | The product notifies the user about farm events |
| The event list | **TBD** (OQ-09) | No event is named here. Naming one would be inventing a feature |
| The transport | **TBD** (OQ-09) | The candidate is FCM through Firebase, which ADR-007 already allows as an optional fallback for push. It is free at this scale and it is the only push option that needs no new paid service |
| The payload | **Decided in shape** | A signal plus the screen to open, never the data itself |
| User preferences | **TBD** (OQ-09) | Until the categories exist there is nothing to switch off, which is why `FR-SETT-02` stays retired |
| Device registration | **TBD** | No endpoint is added by this contract. When the transport is chosen, the device token needs one operation, and it will be added then with its own `x-status: TBD` |

## The payload

```json
{
  "notification_id": "n_01",
  "type": "TBD",
  "title": { "ar": "…", "en": "…" },
  "body": { "ar": "…", "en": "…" },
  "deep_link": "agroscout://detections/0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01"
}
```

The title and the body travel in both languages and the device picks one by the app language (NFR-USE-01). The notification carries **no farm data**: it is a signal and a link. The App opens the screen and reads the data through the normal authenticated GET (I2 or I9). A notification that lands on a signed-out device opens the login screen and then the target screen.

## Rules

1. A notification is a signal, never a data channel. If the App cannot fetch the target, it shows the usual error state and not a stale copy.
2. The device token is per device and per user; signing out unregisters it.
3. No notification carries a photo, a diagnosis label, or a coordinate. The lock screen is public.
4. If the transport is not chosen yet, the contract is satisfied by an in-app notification surface fed by the same payload, so the capability can be built before OQ-09 closes.

## TBDs

The event list, the transport, the preference categories, and the device-registration operation (all `OQ-09`).

## Related ADRs

ADR-007 (Firebase is an optional fallback for push only; Firebase Storage is not used).
