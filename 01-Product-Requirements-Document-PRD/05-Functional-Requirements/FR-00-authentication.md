# FR-00: Authentication & Session Specification

> **Status**: Draft – Added by Team Decision  
> **Module**: Functional Requirements / Authentication & Session  
> **Source Reference**: `(Decision: 2026-12-02)`. `Source File.docx` contains no authentication section; this module records the approved decision, not a source-file statement.

---

## 1. Module Objective `[Confirmed]` (Decision: 2026-12-02)

Defines how a user enters the application, how the session is kept alive, how it ends, and how an already-authenticated user behaves when the device has no connectivity. Every other module in this PRD assumes an authenticated user with a resolved active farm; this module is the entry condition for all of them.

The model is **email address + password** against the FastAPI Backend, which is the primary authentication provider `(Decision: 2026-12-01, OQ-05, OQ-07)`. Google or any other social login is **deferred and is not a v1 requirement** `(Decision: 2026-12-02)`.

---

## 2. Fields Used in This Module

Requirements in this module carry two fields that the other FR modules do not:

- **Screen**: the interface the requirement is observable on. Screen names are the ones used across this PRD (`FR-SETT-04` already refers to the *authentication entry screen*).
- **API**: the operation in the SDD API contract (`openapi.yaml`) that implements it. `Pending Backend Implementation` marks a requirement that has **no operation in the current SDD**; the requirement stands, and the contract is not yet defined.

---

## 3. Detailed Functional Requirements

### FR-AUTH-01: Email & Password Login `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: The system shall authenticate a registered user with an email address and password and, on success, issue an access token and a refresh token that the application stores on the device. On failure the system shall distinguish invalid credentials from an invalid or expired token, and shall not attempt a token refresh when the credentials themselves are rejected.
- **Rationale**: Email and password is the only authentication method in scope; separating credential failure from token failure stops the client from retrying a request that cannot succeed.
- **Screen**: Authentication entry screen (Login).
- **API**: `POST /auth/login` → `AuthTokens` (`access_token`, `refresh_token`). Token lifetimes remain **[TBD]**.
- **Verification**: Sign in with valid credentials and assert both tokens are returned and the app reaches the authenticated shell. Sign in with a wrong password and assert `401 INVALID_CREDENTIALS` is shown as a field-level error with no refresh attempt and no token stored.

### FR-AUTH-02: Account Registration `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: The system shall allow a new user to register with full name, email address, and password, and shall return an authenticated session immediately on successful registration. Registration shall not be gated on email confirmation: the user reaches the application without waiting for, or completing, any verification step.
- **Rationale**: A verification gate would block a field user who registered minutes earlier; the account is usable from the moment it is created.
- **Screen**: Registration screen.
- **API**: `POST /auth/register` → `AuthTokens`.
- **Verification**: Register a new account and assert tokens are returned and the authenticated shell opens without a verification prompt. Register with an email that already exists and assert `409 EMAIL_ALREADY_REGISTERED` is attached to the email field.

### FR-AUTH-03: Session Restoration & Token Refresh `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: On application start, and before any authenticated request whose access token has expired, the application shall attempt a single token refresh using the stored refresh token. When the refresh succeeds the session continues without asking the user for credentials. When the refresh is rejected the application shall clear the stored tokens and present the authentication entry screen.
- **Rationale**: A returning user must not re-enter a password on every launch, and a revoked session must not be silently retried.
- **Screen**: Session check at launch (no user-facing screen); the failure path is the authentication entry screen.
- **API**: `POST /auth/refresh`; rejection surfaces as `401 UNAUTHENTICATED`.
- **Verification**: Expire the access token and assert the next request refreshes once and completes without a login prompt. Revoke the refresh token and assert the app clears both tokens and shows the authentication entry screen.

### FR-AUTH-04: Session Termination (Logout) `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: On logout the system shall terminate the session server-side by invalidating the user's refresh tokens, and the application shall delete the access token, the refresh token, and any cached credential material from the device. An access token carrying the old `token_version` is refused with `401 UNAUTHENTICATED` on its next request, so no screen shall treat a logged-out device as trusted.
- **Rationale**: Shared field devices change hands; revocation on the server is the only control that survives the device.
- **Screen**: Settings screen, per `FR-SETT-04`, which defines where logout is offered. This requirement defines what logout does.
- **API**: `POST /auth/logout`.
- **Unsynchronised work** `(Decision: 2026-12-03)`: when the upload queue is not empty, the logout confirmation states how many items are still uploading. Signing out does not delete the queue: the items stay on the device and resume when the same user signs in again. What is deleted is credential material, not field work.
- **Verification**: Log out and assert the refresh token is rejected on the next refresh attempt, the local tokens are gone, and the app shows the authentication entry screen (`AC-AUTH-04`).

### FR-AUTH-05: Non-Blocking Email Verification `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: After registration the application shall show a persistent, dismissible notification stating that the email address has not been verified. The notification shall not block navigation, capture, sync, or any other capability, and no requirement in this PRD shall be conditional on verification. The system shall complete the verification when the user opens the link sent to that address, consuming a single-use token and marking the address verified.
- **Rationale**: Verification is a courtesy prompt in v1, not a gate; a blocking gate would contradict `FR-AUTH-02`. A link that nothing consumes would leave every address permanently unverified, so the cycle needs the confirming operation as well as the reminder.
- **Screen**: Application shell notification banner, visible across the authenticated screens until dismissed.
- **API**: `POST /auth/email-verification/resend` (returns `202` whether or not the address is already verified), `POST /auth/email-verification/confirm` (`{token}` -> `UserProfile`; an invalid, expired, or already used token returns `400 VERIFICATION_TOKEN_INVALID`), and `UserProfile.email_verified`, which the SDD reads from `users.email_verified_at`. The banner is driven by that field alone.
- **Resend limit** `(Decision: 2026-12-03)`: the resend action is available once per 60 seconds per device; until then it is disabled and states when it becomes available again. Nothing else in the app is limited, because verification is not a gate.
- **Verification**: Register and assert the banner appears and every module is reachable while it is visible. Resend from the banner and assert `202` and that no capability changes. Open the verification link and assert `200` with `email_verified: true` and the banner gone on the next load; reuse the same token and assert `400 VERIFICATION_TOKEN_INVALID` and that the address stays unverified.

### FR-AUTH-06: Password Reset Request `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: The system shall let a user request a password reset link by email, and shall acknowledge the request without revealing whether the address belongs to a registered account.
- **Rationale**: An endpoint that reports whether an address exists becomes an account-discovery tool.
- **Copy** `(Decision: 2026-12-03)`: the screen shows one sentence in every case, "If an account exists for this address, a reset link is on its way", and nothing else changes on success or failure. The sentence lives in the App's catalog; the Backend returns `202` with no text.
- **Screen**: Forgot-password screen.
- **API**: `POST /auth/password-reset/request` → `202` for every well-formed request.
- **Verification**: Request a reset for a registered address and for an unregistered one; assert both return the same acknowledgement and the same response shape.

### FR-AUTH-07: Password Reset Completion `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: The system shall let a user set a new password using the token from the reset email. A token that is invalid, expired, or already used shall be rejected with a distinct error, and the user shall be asked to request a new link. On success the user is returned to the authentication entry screen and signs in with the new password.
- **Rationale**: A used or stale reset token must not silently fail.
- **Screen**: Reset-password screen (reached from the emailed link).
- **API**: `POST /auth/password-reset/confirm`; failure surfaces as `400 RESET_TOKEN_INVALID`.
- **Verification**: Complete a reset and sign in with the new password; reuse the same token and assert `RESET_TOKEN_INVALID` with a prompt for a new link.

### FR-AUTH-08: Offline Session Behaviour `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: For a user who authenticated on the device previously and whose access token has expired, the application shall:
  1. open on locally cached data without requiring connectivity, so field work is not blocked by an expired token;
  2. never present an offline session as an online one: the connectivity state and the time of the last successful sync shall be visible whenever the app is offline;
  3. revalidate server-side permissions on the first successful authenticated request after connectivity returns, and stop presenting any farm, field, or record the server no longer authorises;
  4. **when the refresh token is also expired or rejected** `(Decision: 2026-12-03)`, stay read-only on the cached data: the shell states that the data is saved and that signing in is needed to sync, capture remains enabled into the queue, and everything that needs the server (reports, chat, members, node pairing) is disabled until the user signs in again;
  5. keep local records scoped to the account that created them, so that a different account signing in on the same device neither sees nor uploads the previous account's records.
- **Rationale**: `NFR-REL-01` requires offline-first field work; an expired token must not delete queued work or block the app, and a shared device must not leak one account's records into another.
- **Screen**: All authenticated screens; the connectivity and queue state are surfaced on the sync diagnostics screen (`FR-SETT-03`), and the pending count on the dashboard (`FR-DASH-05`).
- **API**: None (client behaviour). Permission revalidation uses the existing authenticated operations and the `401` / `403` / `404` handling defined for them.
- **Verification**: (1) With airplane mode on and an expired access token, launch the app and assert cached dashboard and history open. (2) Assert the offline indicator and last-sync time are shown. (3) Revoke the user's farm membership server-side, restore connectivity, and assert the farm disappears and queued uploads are rejected rather than reported as synced. (4) Sign in with a second account on the same device and assert the first account's records are neither visible nor uploaded.

---

## 4. Out of Scope for This Module

- **Social / Google login**: deferred, not a v1 requirement `(Decision: 2026-12-02)`.
- **Multi-factor authentication**: not specified in the source file and not part of any recorded decision.
- **Self-service account deletion**: not specified in the source file and not part of any recorded decision.
- **Registration-time farm setup or role selection**: a user's role is per farm, not per account; see `FR-FRM-05`.
