# Auth and Roles
Status: Draft    Owner: Backend    Version: 0.6
Updated: 2026-12-03 (the assignment role became `AssignmentRole` with three values and `owner` cannot be assigned, detection review left v1, and the email-verification loop was closed by `POST /auth/email-verification/confirm`)
PRD refs: FR-AUTH-01..08, FR-SETT-01, FR-SETT-04, FR-FRM-01, FR-FRM-03, FR-FRM-05, FR-FRM-06, FR-MON-06, §4 F19 (Proposed), `03-Users-and-Roles/user-roles.md`, NFR-REL-01

## Purpose

Who can do what, and how the Backend identifies the user. The PRD set no authentication technology. The Backend is FastAPI (ADR-005) and carries the primary auth. The JWT shape here comes from ADR-001, which is Accepted (2026-12-08). Firebase is an optional fallback only (below). The roles themselves are Proposed in the PRD (§4 F19).

## Authentication (ADR-001, accepted 2026-12-08)

| Topic | Decision |
| :-- | :-- |
| Sign-in | email plus password (`POST /auth/login`) |
| Tokens | A short-lived access token plus a longer refresh token, both JWT. Lifetimes TBD (Backend owner) |
| Password | Stored as a slow salted hash. The algorithm is the Backend owner's choice |
| Logout (FR-SETT-04) | `POST /auth/logout` increments `users.token_version`. Both tokens are then dead: an old refresh token is rejected, and an access token carrying the old `token_version` is refused with `401 UNAUTHENTICATED` on its next request (see the permission check below). The App clears the tokens from the device |
| Signing secret | An environment variable in the container, never in the repo |
| ESP32 Node | `X-Node-Key` in the header. The key is generated when the node is registered and shown once. Only its hash is stored (`sensor_nodes.node_key_hash`). The I3 protocol is settled (HTTP REST POST, ADR-006); the `X-Node-Key` mechanism comes from ADR-002, which is Superseded (partly); the node key is one of the parts that still stands |
| AI Service / AI Agent | Internal. Never exposed to the internet. They talk to the Backend only |
| Images | No public links. `GET /detections/{id}/image` needs a token and membership |
| Transport | HTTPS only |

### Offline and tokens (FR-AUTH-08)

The App can stay offline for days. When the network returns, the access token is usually expired. The App refreshes first. If the refresh is also expired or revoked, the items stay `pending_upload` and the user logs in again. **No image is ever deleted because of a token** (NFR-REL-01). The queue in the Local DB is bound to a `user_id`, so if a different user signs in on the same device they do not upload the first user's items under their own account. The detail of that belongs to the Flutter track.

The four points FR-AUTH-08 asks for, each in its place:

1. **A user who signed in earlier reaches the stored data with an expired token.** The App opens on the Local DB (dashboard, fields, saved detections) without waiting for the network, and shows an offline marker plus the last sync time. An expired token does not block display; it only blocks new requests.
2. **Nothing claims the session is online when it is not.** Every screen that reads from the Local DB carries the connection marker, and the queue shows its real state (`pending_upload`, not "done"). If the refresh fails, the state stays explicitly offline until the login completes.
3. **Permissions are re-checked on the server at the first sync.** The first request after the network returns goes through the same identity and membership check (below). If the user was removed from the farm, requests return `404`, the farm is dropped from the device, and the queued items are marked `failed` with the local reason `membership_revoked` rather than being turned into `synced`. There is no silent sync of farm data for a user who is no longer in that farm.
4. **No account data leaks into another account.** Every local row is bound to a `user_id`, the queue is locked to its owner, and logout and reset clear the local account data. `active_farm_id` is read from the Backend after login, so a second user on the same device sees only their own farms.

## Session lifecycle (FR-AUTH-01..04)

The PRD now carries formal auth requirements (`FR-AUTH-01..08` in `FR-00-authentication.md`). This table ties each requirement to the operation that implements it, with the behaviour beside it:

| Requirement | Operation | Behaviour |
| :-- | :-- | :-- |
| FR-AUTH-01 | `POST /auth/login` | `200` plus `AuthTokens`. A wrong password gives `401 INVALID_CREDENTIALS` and no refresh at all (the problem is the credentials, not the token). An unverified email does not block login |
| FR-AUTH-02 | `POST /auth/register` | `201` plus tokens: the user is signed in immediately, with no verification step before entry. A taken address gives `409 EMAIL_ALREADY_REGISTERED` |
| FR-AUTH-03 | `POST /auth/refresh` | New tokens. The App attempts a refresh **once** on `401 UNAUTHENTICATED`. If the refresh itself is rejected it clears the tokens and returns to the login screen, with no password prompt |
| FR-AUTH-04 | `POST /auth/logout` | `204` plus `users.token_version++`, so every old refresh token is rejected. The App clears the tokens from the device |
| FR-AUTH-05 | `POST /auth/email-verification/resend` plus `POST /auth/email-verification/confirm` | Below, in its own section |
| FR-AUTH-06 | `POST /auth/password-reset/request` | `202` always, whether or not the address exists |
| FR-AUTH-07 | `POST /auth/password-reset/confirm` | `204`, or `400 RESET_TOKEN_INVALID` |
| FR-AUTH-08 | No new operation | The App's offline session behaviour, in the "Offline and tokens" section below |

**The App's order of operations on open (FR-AUTH-03/08):** read the tokens from secure storage; with none, the login screen; if the access token is expired, refresh once; read `GET /farms/active`; `404 NO_ACTIVE_FARM` means the "no farm yet" screen; with no network, show the Local DB with the offline marker and wait for nothing.

## Email verification (FR-AUTH-05, added 2026-12-02, loop closed 2026-12-03)

Verification is **not a gate** on anything. The user registers, gets a full session, and every module is open. What happens is that the App shows a non-blocking banner ("verify your email") with a button that resends the notice. If the email never arrives or the network drops, nothing is blocked.

| Item | Behaviour |
| :-- | :-- |
| The notice | `POST /auth/email-verification/resend`, `x-roles: authenticated` |
| Response | `202` always, whether the address is verified or not. The uniform response stops the endpoint being used to probe an account's state |
| Confirmation | `POST /auth/email-verification/confirm` takes `{token}` from the link in the email and returns `UserProfile`, the same shape as `GET /me`. `x-roles: public`: the link opens on a device that may or may not hold a session, and the token itself is the proof |
| The token | Checked by hash and expiry. Correct gives `200`: `email_verified_at` is written, the token and its expiry are cleared, and the banner disappears with no second request. Wrong, expired or already used gives `400 VERIFICATION_TOKEN_INVALID` with no change at all |
| Storage | `users.email_verified_at` (`null` means not yet). The verification token is stored as a **hash** with an expiry, exactly like the reset token |
| In the App | `UserProfile.email_verified` drives the banner. No blocking screen and no redirect |
| Rate limit | TBD. The proposal is the same limit as the reset request: one request per minute per address |
| If it stays unverified | No functional effect in v1. The one case that hurts is a lost password plus a wrong address, which needs manual support. TBD and out of scope |

### Firebase (decision 2026-12-01, ADR-007)

- Firebase is an **optional fallback only**, for **auth and push notifications**, and only if the team cannot do auth and notifications on FastAPI. It is not the default.
- **Firebase Storage is not used.** Images go to the Object Store and are read through `GET /detections/{id}/image` with the token and membership.
- If Firebase Auth is enabled, the Backend still decides the role from `farm_members`; roles and isolation are not delegated to Firebase.

## Roles (from the PRD, Proposed)

The same table as `user-roles.md`:

| Action | Owner | Farm Manager | Agronomist | Worker | Endpoints |
| :-- | :-: | :-: | :-: | :-: | :-- |
| Create / delete farms | Yes | Yes | View only | View only | `POST/PATCH/DELETE /farms…` |
| Create / manage fields; no field deletion or deactivation in v1 | Yes | Yes | View only | View only | `POST/PATCH /fields…` |
| Switch active farm | Yes | Yes | Yes | Yes | `GET /farms/active`, `PUT /farms/active` (FR-FRM-04) |
| Create mission & checklist | Yes | Yes | Yes | No | `POST /farms/{id}/missions`, `POST /missions/{id}/tasks` |
| Execute & complete checklist | Yes | Yes | Yes | Yes | `PATCH /missions/{id}`, `PATCH /missions/{id}/tasks/{id}` |
| Capture / submit photos & GPS | Yes | Yes | Yes | Yes | `POST /fields/{id}/detections` |
| View offline sync queue status | Yes | Yes | Yes | Yes | App only |
| View AI detections | Yes | Yes | Yes | Yes | `GET /detections…`, `/map-markers` |
| Confirm / correct AI diagnosis | — | — | — | — | Out of v1 (F-04 deferred, 2026-12-03). No endpoint and no table |
| Consult AI Agent | Yes | Yes | Yes | Yes | `POST /farms/{id}/chat/messages` |
| View live sensor readings | Yes | Yes | Yes | Yes | `GET /fields/{id}/sensor-…` |
| Pair nodes (QR) | Yes | Yes | No | No | `POST /fields/{id}/sensor-nodes` (FR-MON-06, takes the `hardware_id` from the QR code), `PATCH`/`DELETE /sensor-nodes/{node_id}` (FR-MON-07) |
| Export PDF reports | Yes | Yes | Yes | No | `POST /farms/{id}/reports` |
| Longitudinal analytics | Yes | Yes | Yes | View only | `GET /farms/{id}/analytics/…` |
| Manage roles & permissions | Yes | No | No | No | `/farms/{id}/members…` |

`openapi.yaml` carries `x-roles` on every operation, matching this table.

### Assignment role versus account role (2026-12-03)

The table above says what each role **owns**. Only three roles can be assigned to a farm: `farm_manager`, `agronomist` and `worker`. `owner` belongs to the farm itself: the Backend writes it at creation inside the same transaction (D-01), and it is never assigned to anyone through the member operations. That is why `openapi.yaml` has a second enum, `AssignmentRole`, with those three values, used in `POST /farms/{id}/members` and `PATCH /farms/{id}/members/{user_id}`; the four-value `Role` remains in `Farm.my_role` and in `Member.role` so that the owner still appears in the member list. A request that sends `owner` as an assignment returns `422 VALIDATION_ERROR`, and the PRD says the same thing in `FR-FRM-05`.

## `x-roles` values (decision 2026-12-02)

`x-roles` states what an operation actually **needs**. There are three kinds:

| Value | Meaning | Examples | Required check |
| :-- | :-- | :-- | :-- |
| `public` | No token at all (confirm carries a token in the body, not a Bearer) | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/password-reset/*`, `/auth/email-verification/confirm`, `/health` | None |
| `authenticated` | Any signed-in user, **with no farm membership requirement** | `POST /auth/logout`, `POST /auth/email-verification/resend`, `GET/PATCH /me`, `GET /farms`, `GET/PUT /farms/active`, `POST /farms` | Identity from the token only |
| `node` | An ESP32 Node with `X-Node-Key`, not a user | `POST /telemetry` | The node key hash plus `is_active` |
| Role names (`owner, farm_manager, agronomist, worker`) | Farm membership plus one of those roles | Every other endpoint | Identity, membership, role |

**Why this was added:** every operation used to carry farm roles, including `POST /farms` and `POST /auth/register`. That made the Backend look in `farm_members` for operations where no farm exists yet, which produced `403` for every new user (see below). The check is now graduated and written out explicitly.

## The permission check in the Backend (order)

The check lives in one place (shared dependencies), not repeated in every endpoint. That is what supports FR-FRM-03.

1. **Identity:** extract the user from the `Bearer` token (the `current_user` dependency). No valid token, an expired one, or an old `token_version` gives `401 UNAUTHENTICATED`.
2. If the operation is `authenticated` and not tied to an existing farm: **stop here**. There is no lookup in `farm_members`.
3. If the operation is tied to a farm: resolve `farm_id`, from the path, or from `field_id` through `fields.farm_id`, or from `node_id` through the node's current `sensor_nodes.field_id` to `fields.farm_id`. For `PATCH`/`DELETE /sensor-nodes/{node_id}`, the Backend verifies the node's current field belongs to that farm before applying the existing membership and role checks.
4. Look up `(farm_id, user_id)` in `farm_members`. Missing gives `404`, not `403`, so the existence of the farm does not leak.
5. Compare `role` against the operation's `x-roles`. Not permitted gives `403`.

For `PATCH` and `DELETE /sensor-nodes/{node_id}`, the caller must be a member of the farm containing the node's current field and have the `Owner` or `Farm Manager` role. A node ID alone does not grant access to the node.

The `node` case (`POST /telemetry`) is outside this path: the ESP32 uses no Bearer token and is checked by `X-Node-Key` to hash to `sensor_nodes.is_active` (I3).

This order is what prevents the false 403: no step asks "are you a member?" before a farm exists to ask about.

## Creating a farm: `POST /farms` (decision 2026-12-02)

**The problem was:** the operation carried `x-roles: owner, farm_manager`, and the check looked in `farm_members` before allowing it. A new user has no row in `farm_members`, because that row is created with the farm that does not exist yet, so passing the check was impossible. The result: **the first farm in the whole system could never be created.**

**The decision:**

- `POST /farms` stops at step 1, identity. No membership check and no role check.
- The whole operation runs in **one transaction**:

```sql
BEGIN;
INSERT INTO farms (id, name, location_label, created_by)
     VALUES ($1, $2, $3, current_user.id)
     RETURNING id;
INSERT INTO farm_members (farm_id, user_id, role)
     VALUES ($new_farm_id, current_user.id, 'owner');
COMMIT;
```

- The role is set **by the Backend** (`owner`), not by the client. `FarmCreate` has no `role` field, and a request that sends one has it ignored.
- If any step fails, the whole transaction rolls back: **no farm without an owner, and no owner without a farm**.
- Any registered user can create a farm and becomes its Owner (settled; this was open item 1 below).
- **There is no idempotency key for a farm** (not in the PRD). If the App retried after a timeout, two farms could be created. The rule sits on the App (FR-FRM-06, 2026-12-02): **no automatic retry on `POST /farms`**. When a request ends without a clear answer (timeout, dropped connection, or a `5xx` whose outcome is unknown):
  1. The App does not resend on its own, and does not show "failed" straight away as if it knew.
  2. It re-reads `GET /farms` and looks for the farm it was sending (by name, or by id if one came back).
  3. If it finds it, the operation actually succeeded: it opens it and tells the user it was created. Nothing is resent.
  4. If it does not find it, only then does it offer "Retry", and the user is the one who presses it.

  The same rule is in `errors.md` and in the operation description in `openapi.yaml`. If retrying becomes a real problem, a `client_uuid` for the farm is added in a later release.

### The same problem in `POST /auth/register`

`POST /auth/register` used to carry farm roles. Registration is what **creates** the user, so there is no role to check. It is now `x-roles: public`, returns `201` with tokens (the user is signed in immediately), and returns `409 EMAIL_ALREADY_REGISTERED` when the address is taken. A new user comes out with **zero rows** in `farm_members`, which is normal: `GET /farms` returns an empty list and `GET /farms/active` returns `404 NO_ACTIVE_FARM`, which is the definition of the "no farm yet" state whose screen in the App carries nothing but a create-farm button.

## Forgotten password: reset (decision 2026-12-02)

Not in the PRD, but without it an account is locked forever when the password is forgotten. The addition is recorded in `00-overview/scope-and-drivers.md` (decisions of 2026-12-02) and counted in the contract.

| Step | Endpoint | Behaviour |
| :-- | :-- | :-- |
| 1 | `POST /auth/password-reset/request` `{email}` | Returns **`202` always**, whether or not the address exists (no account enumeration). When it exists, a random token is generated (single use, lifetime TBD ~30 minutes), its **hash** is stored in `users.password_reset_token_hash` with `password_reset_expires_at`, overwriting any older token. The Backend sends it by SMTP |
| 2 | `POST /auth/password-reset/confirm` `{token, new_password}` | Verifies the hash and the expiry. Correct gives `204`: the password changes, `password_reset_token_hash` and `password_reset_expires_at` are cleared, and `token_version` increments, which kills every old session. Wrong, expired or already used gives `400 RESET_TOKEN_INVALID` |

- **Email is free:** plain SMTP from environment variables (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`). Any SMTP provider with a free plan is enough (Brevo or Gmail SMTP, for example). The provider itself is TBD, and the condition is that it is free. Details in `deployment.md`.
- If email is not configured in a development environment, the Backend logs the event and nothing more, without the token itself, so testing is not blocked.
- Rate limiting on the request is TBD (not in the PRD). The proposal is one request per minute per address.
- The reset touches neither `farm_members` nor any farm data.

## Role questions still open (the PRD is silent)

1. ~~**Who can create a farm**~~: **settled (2026-12-02).** Any registered user can create a farm and becomes its Owner, in one transaction. See above.
2. ~~**Whether the Worker can update a mission's status**~~: **settled (2026-12-03).** Every farm member may tick a checklist item and change a mission's status; `assigned_to` is informational and is not a permission. Every other edit of a mission belongs to Owner, Farm Manager and Agronomist. See `FR-MSN-03`.
3. **The Worker and "Longitudinal Analytics (View Only)"**: read only. There is no write endpoint in analytics at all.
4. **A member holds one role per farm.** The same user can be Owner in one farm and Worker in another. Settled 2026-12-03: the interface follows the role of the active farm, so switching the farm switches the role with it (`ui-behaviour.md` row 5).
5. ~~**Whether the Worker can pair a sensor node**~~: **settled (2026-12-03).** No. Pairing changes the farm's registry rather than doing field work, so it stays with Owner and Farm Manager as the matrix says. The Worker in the field reports the node to their Farm Manager; the App does not invent a request flow for it.
6. ~~**Member role change and removal**~~: **settled (2026-12-03).** `PATCH` and `DELETE /farms/{farm_id}/members/{user_id}` belong to the Owner alone, and the farm always keeps at least one Owner (`409 LAST_OWNER`). See `FR-FRM-07`.
7. ~~**A farm whose only Owner leaves**~~: **settled (2026-12-03).** There is no ownership transfer in v1. The last-owner rule stops a farm reaching zero Owners, and a locked-out Owner recovers through the password reset. A farm whose only Owner loses the mailbox itself is not recoverable in v1, and that is a stated limit, not an oversight.

## Open TBDs

Token lifetimes, point 3 above, the reset token lifetime, rate limiting on the reset and on the email-verification notice, social login (not in the PRD), and whether the team needs the Firebase fallback at all.

## Related ADRs

ADR-001 (JWT), ADR-005 (FastAPI), ADR-007 (Firebase fallback).
