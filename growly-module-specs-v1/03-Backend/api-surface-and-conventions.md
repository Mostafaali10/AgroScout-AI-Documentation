# API surface and conventions

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Source: `03-api/openapi.yaml` (39 paths, 52 operations) and `03-api/conventions.md`.

## What this file is for

The API is the contract with the App. The OpenAPI file already defines it; this file decides how it
is implemented and kept true: versioning, pagination, error shape, request ids, and the rule that
the file is generated from the code rather than edited by hand.

## Questions it must answer

1. How is the OpenAPI file produced from the code, and what happens when they disagree?
2. What is the versioning rule for a breaking change, and who has to agree before it ships?
3. What is the pagination shape, and which list operations use it?
4. What does every error response look like, and which fields are mandatory?
5. How is `request_id` generated, returned and logged?
6. Which operations are public, which need authentication, and which need a role?

## Required sections

1. `## Generation`: the tool, the command, and where the generated file lives.
2. `## Versioning`: the path prefix, the rule for a breaking change, and the review step.
3. `## Pagination and filtering`: the parameters, the defaults, and the response envelope.
4. `## Errors`: the envelope, the code list, and the rule that codes are never sentences.
5. `## Request ids`: generation, propagation, and what is logged with them.
6. `## The operation inventory`: the 39 paths grouped by module, with the module that owns each.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/03-api/conventions.md`: rules (11), status values (37), the mock
  for Flutter (47), open TBDs (51).
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: the header and the decisions recorded in the
  description (line 1 to 30), then the paths. Run `grep -n "^  /" openapi.yaml` to get all 39 with
  their line numbers before writing the inventory.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md`: the code table (31), the farm
  creation case (59), the AI errors inside a detection (72), the open TBDs (93).
- `02-System-Design-Document-SDD/01-integration/contracts/I9-core-api.md`: groups (11), the login
  example (24), the error example (38), the rules (44).
- `02-System-Design-Document-SDD/07-adr/ADR-005-fastapi-backend.md`: FastAPI generates the file,
  and any difference from the committed file is a contract change.

## What you hand to the other tracks

- To Flutter: the generated client contract and the error envelope, which the app maps to message
  keys.
- To Flutter: any proposed change, before it is merged, because I9 rule 4 requires the App to agree.
- To the AI track: the internal shapes are not part of this surface; the AI Service is called by
  the worker, not exposed.

## Done means

- [ ] The generation command exists and is in the README of the code repository.
- [ ] The inventory lists all 39 paths with the module that owns each, and none is unowned.
- [ ] The error envelope matches the examples in I9 and in `errors.md`.
- [ ] Pagination is defined once and used by every list operation that needs it.
- [ ] `request_id` is generated per request, returned in every error, and logged.
- [ ] The versioning rule names who approves a breaking change.

## Watch out

- `03-Module-Technical-Specifications/04-Backend/backend-overview.md` and `file-storage.md` are
  three-line stubs; they describe no conventions at all.
- The OpenAPI file is a contract, not a wish list. Do not add an operation to make a screen easier;
  that is a contract change with the App's agreement.
- Codes are stable strings the app maps to text (I9 rule 3). Never return a sentence in `code`.

## Open items, do not invent an answer

- Rate limiting: `429 RATE_LIMITED` exists in the error table but is marked TBD.
- The pagination defaults, which `conventions.md` line 51 lists among the open TBDs.
- Whether the version prefix stays `/api/v1` through the whole project.
