# Auth, sessions and roles

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Requirements: FR-AUTH-01 to FR-AUTH-08. Reference: `06-cross-cutting/auth-and-roles.md`.

## What this file is for

Who a request is, what they may do, and how that survives a lost connection. This is the module
every other module calls first, so it is designed before farms, detections or reports.

## Questions it must answer

1. What does the Backend store about a session, and what makes a logout actually revoke a token?
2. How is a token validated on every request, and where does `token_version` fit in?
3. What is the exact permission check order for a farm resource, and which case is the exception?
4. How do the four roles map to operations, and what does `x-roles` mean in the OpenAPI file?
5. What are the email-verification and password-reset flows, and what makes their tokens expire?
6. What does an expired refresh token still allow (FR-AUTH-08)?

## Required sections

1. `## Identity and tokens`: what is issued, what is stored, what is revoked and how.
2. `## The permission check`: the numbered order, including the `POST /farms` exception.
3. `## Roles`: the table from the PRD, and the assignment role versus the account role.
4. `## Email verification`: issue, resend limit, confirm, and the one-sentence message rule.
5. `## Password reset`: request, confirm, expiry, and the SMTP fallback behaviour.
6. `## Errors`: the codes this module owns, with their HTTP status.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md`: authentication (11), offline
  and tokens (25), session lifecycle (36), email verification (53), roles (74), assignment role
  versus account role (98), `x-roles` values (102), the permission check order (115), `POST /farms`
  (131).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-00-authentication.md`:
  FR-AUTH-01 to FR-AUTH-08.
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: the eight auth operations (lines 38 to 241)
  and `/me` (242).
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 17: the `users` table, including
  `email_verified_at`, `token_version` and the reset fields.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: every code this module
  returns, including the two that must never trigger a client refresh.

## What you hand to the other tracks

- To Flutter: the exact codes and what each means for the client, so a refresh is never attempted
  on `INVALID_CREDENTIALS`.
- To Flutter: the `NO_ACTIVE_FARM` case, which is a state and not an error.
- To every other Backend module: the membership check they must call, and the order it runs in.

## Done means

- [ ] Every FR-AUTH requirement maps to a flow or a rule in this file.
- [ ] Logout revokes in a way that is testable, and the file says how it is tested.
- [ ] The permission order is numbered, and the `POST /farms` exception is explained.
- [ ] The four roles are listed with the operations each may call, matching `x-roles`.
- [ ] Verification and reset tokens have an expiry and a single-use rule.
- [ ] The SMTP-not-configured behaviour matches `deployment.md` line 52.

## Watch out

- The PRD's roles are marked Proposed in `auth-and-roles.md` line 74. Check with the owner before
  treating them as final, and do not hard-code a role list that may change.
- Email verification is not a gate on any operation (I9 line 11). Do not make it one.
- The old stub `03-Module-Technical-Specifications/03-Backend/authentication.md` is a three-line
  placeholder; it names RBAC but no model.

## Open items, do not invent an answer

- Token lifetimes: `expires_in` is a placeholder in the login example (I9 line 24).
- Whether refresh tokens rotate on use, which no document states.
- The SMTP provider, which must be free (`deployment.md` line 52).
