# API Integration & Network Layer

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The network layer is designed in `growly-module-specs-v1/02-Flutter/api-client-and-error-handling.md`.
- Keep the retry policy open: the pack file takes the retry rule per error code from `errors.md` line 31, not one global exponential backoff.
- Mark the token refresh detail as open: `expires_in` is a placeholder (`I9` line 24), and no document says whether refresh tokens rotate.
- Do not design the client here. The generator question (generated from `openapi.yaml` or hand-written) is question 1 in the pack file.

**Read first:**
- `growly-module-specs-v1/02-Flutter/api-client-and-error-handling.md`.
- `02-System-Design-Document-SDD/03-api/conventions.md` lines 11, 37, 47, 51.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31 and `ui-behaviour.md` line 26.
- `02-System-Design-Document-SDD/01-integration/contracts/I9-core-api.md` lines 11, 24, 38, 44, and `I1-image-ingestion.md` line 47.

**Done when:**
- No client library or retry rule here reads as decided.
- The retry table in the pack file is per error code, not one global rule.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Dio HTTP client, interceptors, token refresh, and retry policies.

## Network Setup

Dio client with PrettyDioLogger, AuthInterceptor for automatic JWT rotation, and RetryInterceptor with exponential backoff.
