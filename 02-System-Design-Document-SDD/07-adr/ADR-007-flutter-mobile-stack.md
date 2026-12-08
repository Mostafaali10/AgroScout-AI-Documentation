# ADR-007: Flutter Mobile Stack (Maps, Offline Storage, Firebase)
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: Flutter     Version: 0.2
PRD refs: OQ-7, FR-MAP-01..04, FR-SYNC-01..04, NFR-REL-01, NFR-ARCH-01/02

> This decision came from Mostafa on 2026-12-01 (OQ-7). The ADR itself stays Proposed until the team agrees. It settles ADR-004 and fixes the Firebase boundaries.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "stays Proposed until the team agrees" note above is superseded. Item 2 is closed by this decision: the local storage is **`sqflite`**, and `drift` is not taken.

## The decision

1. **Map**: `flutter_map` with **OpenStreetMap tiles**. Not Mapbox and not Google Maps.
2. **Offline storage**: **SQLite** (`drift` or `sqflite`), not Hive. ~~The choice between `drift` and `sqflite` goes back to the Flutter track (ADR-004 recommended `drift`).~~ **Closed 2026-12-08: the local storage is `sqflite`; `drift` is not taken.**
3. **Firebase**: an **optional fallback only**, for auth and push notifications, and only if the team cannot do auth and notifications on FastAPI. **Firebase Storage is not used.** Images go to the Object Store.
4. **Notifications are in the product since 2026-12-03** (`FR-SETT-05`, `OQ-09`): the capability is decided, the event list is not. This ADR still fixes only the boundary: if push is used it is a signal, the App makes the same GET, and nothing in the contracts changes. The provider and the event list stay TBD with the notification decision, not here.

## What this closes

- I8 (App to Map Provider): `flutter_map` with OSM tiles.
- The Firebase boundaries that were TBD in ADR-004 and in auth-and-roles.

## Notes

- OSM has a tile usage policy for its public servers. Review it before any real use (from ADR-004).
- Offline map tiles, meaning pre-downloading, are not in this decision and not in the PRD.
- If Firebase is used for push, it sends a signal only and the App makes the same GET. It has no effect on the contracts (I2).

## Consequences

**Positive**
- No map API key and no billing.
- The sync queue and the History filters are written as relational queries.
- No forced dependency on Firebase.

**Negative, and accepted**
- The map is less detailed than Google.
- If Firebase is enabled as the fallback, there is a second party in auth, and it has to line up with the roles (auth-and-roles).

## Related ADRs

ADR-004 (settled here), ADR-005 (FastAPI), ADR-001.
