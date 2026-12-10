# Auth and session

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mahmoud.
> Requirements: FR-AUTH-01 to FR-AUTH-08. Design reference: `06-cross-cutting/auth-and-roles.md`.

## What this file is for

Everything between opening the app and having a usable session: register, sign in, refresh, sign
out, the email-verification banner, the password reset, and what the app does when the token dies
while the user is offline in a field. Eight requirements, one design.

## Questions it must answer

1. Where are the tokens kept, and what protects them on the device?
2. What is the refresh flow, including the case where the refresh token itself has expired?
3. What does the app do with the pending upload queue on sign-out (FR-AUTH-04 says the queue
   survives logout: say exactly what that means for the local database)?
4. Which screens exist in the flow, and which of the four states does each one need?
5. How does the app show the email-verification banner, and does anything block on it?
6. What is the "no farm yet" state, and how is it told apart from a plain `404`?

## Required sections

1. `## Token storage`: what is stored, where, and what happens on app reinstall.
2. `## Flows`: register, sign in, refresh, sign out, reset, verify, each as a numbered sequence.
3. `## Offline behaviour`: what is allowed with an expired refresh token (FR-AUTH-08).
4. `## Screens`: the list, with the state each one implements.
5. `## Errors`: which code produces which message, mapped to `errors.md`.
6. `## What is not here`: the Backend's role model and the permission check belong to Backend.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-00-authentication.md`:
  FR-AUTH-01 to FR-AUTH-08, the requirements this file implements.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md`: authentication (line 11),
  offline and tokens (line 25), session lifecycle (line 36), email verification (line 53), the
  permission check order (line 115).
- `02-System-Design-Document-SDD/01-integration/contracts/I9-core-api.md` line 11: the auth group
  and which operations are public.
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: register (38), login (69), refresh (100),
  logout (131), reset request (145), reset confirm (168), verification resend (192), verification
  confirm (210), `/me` (242).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: `INVALID_CREDENTIALS` (no
  refresh), `UNAUTHENTICATED` (refresh once), `NO_ACTIVE_FARM` (a state, not an error).

## What you hand to the other tracks

- To Backend: the exact client behaviour for each auth code, so the server's error codes match what
  the app can act on.
- To the Flutter track: the session object every other feature reads, and the rule that no feature
  refreshes a token on its own.

## Done means

- [ ] Every FR-AUTH requirement has a row somewhere in the flows, and none is skipped silently.
- [ ] The refresh is single-flight: five parallel requests produce one refresh call.
- [ ] Sign-out behaviour for the queue matches FR-AUTH-04 exactly, and the local data rule is stated.
- [ ] `INVALID_CREDENTIALS` never triggers a refresh (`errors.md` line 31).
- [ ] The "no farm yet" state is distinguished from `404` before the generic handler runs.
- [ ] Token storage is named, and its limits on this platform are stated.

## Watch out

- `03-Module-Technical-Specifications/02-Flutter/local-storage.md` suggests storing tokens in a
  secure store but also proposes Hive for the rest. Hive is out (ADR-007). Say which store holds
  tokens and which holds data, and keep them apart.
- Firebase auth is a fallback only (ADR-007 item 3). Do not design the primary flow around it.
- The verification banner is not a gate: I9 line 11 says verification is not required for any
  operation.

## Open items, do not invent an answer

- Token lifetimes: `expires_in` is a placeholder (I9 line 24).
- Whether refresh tokens rotate on use, which the SDD does not say.
- OQ-09, if push is ever used for the verification notice.
