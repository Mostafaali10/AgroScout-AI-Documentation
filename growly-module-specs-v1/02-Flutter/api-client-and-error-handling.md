# API client and error handling

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mahmoud.
> Contracts: I9 (core API), I1 (upload), I2 (results), I10 (reports), I11 (notifications).

## What this file is for

One place where the app talks to the Backend. This file decides how the client is generated, how
tokens are attached, how errors become user-facing messages, and how a retry is decided. Every
screen depends on it, so it is written once and used everywhere.

## Questions it must answer

1. Is the client generated from `openapi.yaml` or hand-written? If generated, which generator, and
   how generated code is kept apart from hand edits?
2. What is the base URL and the version prefix, and how is the environment chosen?
3. How is the token attached, and what happens on `401` (refresh once, then sign in)?
4. How does an error body become a typed failure: which codes are terminal, which are retried, and
   which are shown at a field rather than as a banner?
5. What is logged, with which `request_id`, and what is never logged?
6. What does a timeout do, and where is the timeout value set?

## Required sections

1. `## Client`: generation, structure, and the layer that wraps it.
2. `## Authentication headers`: where the token comes from and how it is refreshed.
3. `## Error mapping`: a table from HTTP code and `code` to the app's failure type and the UI key.
4. `## Retry policy`: which failures retry, how many times, with what backoff, and which never do.
5. `## Timeouts and cancellation`: the values and who sets them.
6. `## Logging`: what is recorded and what must never be.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/03-api/conventions.md`: rules (line 11), status values (line 37),
  the mock for Flutter (line 47), open TBDs (line 51).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: the complete code table, with
  the retry column the app must honour.
- `02-System-Design-Document-SDD/01-integration/contracts/I9-core-api.md`: groups (line 11), the
  login example (line 24), the error envelope (line 38), the rules (line 44).
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 47: the
  upload error table, the one place where retry rules differ per code.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 26: the error-code map to
  message keys, including where each one is shown.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 38 onward: the operations the client
  wraps, and the security scheme block for the token.

## What you hand to the other tracks

- To Backend: any place where the contract is ambiguous for a client, raised as a contract change
  before the code is written, never worked around in the app.
- To the Flutter track: the single error type every screen handles, so the four states are
  implemented once.

## Done means

- [ ] The generation decision is made, with the command that regenerates the client.
- [ ] Every code in `errors.md` line 31 has a row in the mapping table.
- [ ] The retry policy matches the retry column of that table exactly.
- [ ] `401` is a single-flight refresh, and a failed refresh ends at the sign-in screen.
- [ ] The logging section says what is never written to a log.
- [ ] Timeouts have numbers, or an open item with an owner.

## Watch out

- `03-Module-Technical-Specifications/03-Flutter/api-integration.md` is a three-line stub. It names
  no client library and no policy.
- The Backend returns codes, never sentences (I9 rule 3). The app owns the text, in two languages.
- Do not retry `403`, `409`, `413`, `415` or `422`. `errors.md` line 31 says so for each of them.

## Open items, do not invent an answer

- Rate limiting, if it is enabled at all (`429 RATE_LIMITED` is marked TBD in `errors.md`).
- Token lifetime: `expires_in` is a placeholder in the login example (I9 line 24).
- The polling interval for a detection result outside the monitoring screen (I2 line 81).
