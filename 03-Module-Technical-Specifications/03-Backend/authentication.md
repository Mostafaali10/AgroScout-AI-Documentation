# Backend Authentication & RBAC Implementation

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. Auth is designed in `growly-module-specs-v1/03-Backend/auth-sessions-and-roles.md`.
- Carry the two rules every other module depends on into the pack file: the permission check order (`auth-and-roles.md` line 115) and the `POST /farms` exception (line 131).
- Mark the JWT scope detail as open: `expires_in` is a placeholder (`I9` line 24), and nothing says whether refresh tokens rotate.
- Keep Argon2id as a proposal, and let the pack file record the hashing choice as a decision with its reason.

**Read first:**
- `growly-module-specs-v1/03-Backend/auth-sessions-and-roles.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md` lines 11, 25, 36, 53, 74, 98, 102, 115, 131.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-00-authentication.md`.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` lines 38 to 242, and `data-dictionary.md` line 17.

**Done when:**
- No token lifetime here reads as fixed.
- The permission order and the `POST /farms` exception are written in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Password hashing (Argon2id), JWT generation, and OAuth2 security scopes.

## Security Implementation

Passlib with Argon2id for password hashes; PyJWT for token generation; dependencies enforcing role scopes.
