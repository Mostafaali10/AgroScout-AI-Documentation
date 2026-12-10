# Farms, fields and members

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Requirements: FR-FRM-01 to FR-FRM-08, FR-MAP-01. Reference: `06-cross-cutting/auth-and-roles.md`.

## What this file is for

The domain the whole product hangs off. Every detection, mission and reading belongs to a field,
and every field belongs to a farm. This file designs the operations, the isolation rule between
farms, and the membership rules that decide who may do what.

## Questions it must answer

1. What happens on the very first `POST /farms` by a user who belongs to nothing yet, and why is
   there no `403` there?
2. How is farm isolation enforced on every query, and what does a non-member see?
3. What is the active farm, where is it stored, and what happens when it points at a farm the user
   left?
4. What are the member rules: adding by email, changing a role, removing someone, and the
   last-owner rule?
5. What blocks deleting a farm or a field, and what error does the caller get?
6. What is the shape of a field boundary, and what validation happens on it?

## Required sections

1. `## The first farm`: the transaction, the owner membership, and the FR-FRM-06 no-retry rule.
2. `## Isolation`: the rule every query follows, with the one exception.
3. `## Active farm`: storage, the `NO_ACTIVE_FARM` state, and the fallback when it is stale.
4. `## Members`: add, change role, remove, and the `LAST_OWNER` refusal.
5. `## Deleting`: what blocks it, and the mission check behind `FARM_HAS_ACTIVE_MISSIONS`.
6. `## Fields`: creation, the GeoJSON boundary, and what may be changed afterwards.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-10-multiple-farms-and-fields.md`:
  FR-FRM-01 to FR-FRM-08.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md`: the permission check order
  (115) and the `POST /farms` rule (131).
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: `/farms` (282), `/farms/{farm_id}` (336),
  `/farms/active` (406), members (470, 535), fields (597, 648).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: `LAST_OWNER`,
  `FARM_HAS_ACTIVE_MISSIONS`, `NO_ACTIVE_FARM`, `EMAIL_ALREADY_REGISTERED`.
- `02-System-Design-Document-SDD/02-data/erd.md` line 98: farm isolation, and the fields row.

## What you hand to the other tracks

- To Flutter: the exact responses and refusals, especially `NO_ACTIVE_FARM` as a state and the
  `LAST_OWNER` refusal message on a member screen.
- To the AI track: nothing directly, but the field id is what a detection hangs off, so the upload
  path depends on this module.
- To the Backend worker: the farm isolation rule, so a detection is never processed for a field the
  user cannot see.

## Done means

- [ ] The first-farm transaction is described step by step, including the owner membership row.
- [ ] The isolation rule is one sentence plus the one exception, and every operation follows it.
- [ ] `NO_ACTIVE_FARM` is distinguished from `404` before the generic handler runs.
- [ ] Every member operation names its role requirement and its refusal code.
- [ ] The delete rules name what blocks them and which code is returned.
- [ ] The boundary validation rule is stated (GeoJSON, coordinates, minimum points).

## Watch out

- `03-Module-Technical-Specifications/03-Backend/database-implementation.md` and `file-storage.md`
  say nothing about this domain; the requirements are the source.
- There is no invitation, no acceptance step and no join code anywhere in the product
  (2026-12-02 decision). A member is added directly by email.
- There is no farm polygon: a farm is a view over its fields.

## Open items, do not invent an answer

- Whether a field can be deleted at all, given the narrow rules the PRD decisions left.
- The role names and whether they are final, since `auth-and-roles.md` line 74 marks them Proposed.
- What happens to detections of a deleted field, which no document states.
