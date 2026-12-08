# FR-10: Multiple Farms & Fields Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Multiple Farms & Fields  
> **Source Reference**: `Source File.docx` (§3 F10)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F10)

Provides multi-tenant hierarchical management allowing agricultural operators to register and oversee multiple independent farms and subdivide each farm into distinct registered fields.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F10)

### FR-FRM-01: Multi-Farm Account Association `[Confirmed]` (Source: §3 F10)
- **Requirement Statement**: The system shall associate multiple distinct farms with a single authenticated user account.
- **Rationale**: Farmers and agribusinesses frequently manage non-contiguous land holdings across different geographic regions.
- **Verification**: Create multiple farms under a single account and verify complete independence of farm properties.

### FR-FRM-02: Hierarchical Field Partitioning `[Confirmed]` (Source: §3 F10; Decision: 2026-12-02)
- **Requirement Statement**: Under each registered farm, the system shall allow users to create and manage multiple individual fields (sub-parcels). Each field shall carry its own crop as an attribute of the field. The product does not model a Crop Seasons entity: there is no season record, no per-season crop history, and no crop relationship outside the field itself `(Decision: 2026-12-02)`.
- **Rationale**: Enables granular organization matching irrigation zones and soil types within a farm. A single crop attribute on the field is what the map, mission, and report views read; a season layer would add a second source of truth for the same question.
- **Verification**: Add multiple fields under Farm 1; verify that Field A and Field B belong strictly to Farm 1. Change a field's crop and verify the field record is updated in place, with no season or history record created.

### FR-FRM-03: Relational Asset & Telemetry Isolation `[Confirmed]` (Source: §3 F10)
- **Requirement Statement**: The system shall maintain strict relational isolation, ensuring that deployed sensors, disease detections, scouting missions, and historical inspection records remain bound to their correct parent farm and specific field.
- **Rationale**: Prevents data contamination and ensures analytics and sensor readings reflect only the relevant physical plot.
- **Verification**: Query telemetry and findings for Farm A; assert zero leakage of data from Farm B.

### FR-FRM-04: Active Farm Context Switching `[Confirmed]` (Source: §3 F10)
- **Requirement Statement**: The mobile application shall provide an active farm selector allowing users to switch the active operational context instantly, refreshing dashboards, maps, and mission views to the selected farm.
- **Rationale**: Enables seamless operational review of distinct agricultural holdings without logging out.
- **Verification**: Switch active farm from selector; verify immediate reload of dashboard, telemetry, and map to the newly selected farm.

### FR-FRM-05: Direct Member Addition by the Farm Owner `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: The Owner of a farm shall add an existing registered user to that farm by email address and assign one farm role (`Farm Manager`, `Agronomist`, or `Worker`). Membership shall take effect immediately on success. The product shall have no invitation, no acceptance step, and no join code: a user joins a farm only when an Owner adds them, and a user's role is held per farm rather than per account. `Owner` is a property of the farm itself and is never assignable: the roles that can be given to a member are exactly these three values, and a request that names `Owner` is rejected as invalid input.
- **Rationale**: The Owner already administers the farm; a direct add keeps one operation and one source of truth for membership. A role held per farm lets the same person be an Owner on one farm and a Worker on another.
- **Verification**: As Owner, add a registered user by email with role `Worker`; verify the user sees the farm on their next load with Worker permissions and took no acceptance action. Add an address that is not a registered user and verify the operation fails with a reported reason. Attempt to add or change a member to `Owner` and verify the request is rejected as invalid input and the membership is unchanged.

### FR-FRM-07: Member Role Change and Removal `[Confirmed]` (Decision: 2026-12-03)
- **Requirement Statement**: The Owner of a farm shall be able to change a member's farm role and to remove a member from the farm. The farm shall always keep at least one Owner: a removal or a role change that would leave the farm without one is refused with `409 LAST_OWNER`. A member cannot remove or demote themselves, and `Owner` is never assignable to another member (`FR-FRM-05`).
- **Rationale**: `FR-FRM-05` lets an Owner add a member and never correct a mistake, which leaves a farm with a wrong role forever. The last-owner rule is what keeps a farm reachable: a farm with no Owner cannot be administered by anyone, and there is no support path in v1 to repair it.
- **Verification**: As Owner, change a Worker to Agronomist and verify the new permissions on that user's next load. Remove a member and verify the farm disappears from their switcher and their cached data is dropped on the next sync. Attempt to remove the last Owner and verify `409 LAST_OWNER` and no change. Attempt to remove yourself and verify the request is refused.
- **API**: `PATCH /farms/{farm_id}/members/{user_id}`, `DELETE /farms/{farm_id}/members/{user_id}` (I9).
- **Field deletion**: a field is not deleted in v1. `FR-MAP-01` allows a boundary to be redrawn, not removed, because a field with detections would leave them without a home.

### FR-FRM-06: Farm Creation Failure Handling (No Automatic Retry) `[Confirmed]` (Decision: 2026-12-02)
- **Requirement Statement**: When a farm creation request ends without a definite server response (timeout, dropped connection, or a 5xx with an unknown outcome), the application shall not resubmit the request automatically. It shall first re-read the user's farm list to determine whether the farm was created, and shall offer resubmission only when the list shows that it was not.
- **Rationale**: Farm creation is not idempotent, because the client supplies no idempotency key, so an automatic retry can produce two farms from one intent. Checking the list first resolves the ambiguity without a duplicate.
- **Verification**: Interrupt the connection after the Backend has created the farm; verify the app re-reads the farm list, finds the farm, and does not resubmit. Repeat with an interruption where nothing was created; verify the app offers resubmission.

### FR-FRM-08: No Active Farm State `[Confirmed]` (Source: `02-System-Design-Document-SDD/06-cross-cutting/errors.md:41`; `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` S08)
- **Requirement Statement**: When an authenticated user has no active farm, the application shall display the Create-a-Farm screen instead of a not-found screen.
- **Rationale**: `NO_ACTIVE_FARM` is the no-farm state, not a missing farm resource.
- **Verification**: With an authenticated user who has no active farm, verify that `GET /farms/active` returns `404 NO_ACTIVE_FARM` and the application displays the S08 Create-a-Farm screen instead of a not-found screen.
