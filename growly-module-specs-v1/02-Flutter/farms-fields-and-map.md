# Farms, fields and the map

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mahmoud.
> Requirements: FR-FRM-01 to FR-FRM-08, FR-MAP-01 to FR-MAP-04. Decision: ADR-007.

## What this file is for

The part of the app that decides where a photo belongs: the farm list, the active farm, the fields
drawn on a map, the markers that carry detections, and the roles a member holds. It is also the
first screen a new user meets, because a user with no farm has nowhere else to go.

## Questions it must answer

1. How is a field drawn: tap to add a point, close the polygon, edit, or redraw? FR-MAP-01 fixes
   the rule; this file turns it into interaction.
2. What does the map show at each zoom, and what is clustered when there are many markers?
3. How does the active farm switch, and what reloads when it does (FR-FRM-04 says the Backend is
   the source of truth)?
4. What is the no-farm state, and which screen replaces the dashboard for it?
5. How are member roles shown and changed, and what does the last-owner rule do to the buttons?
6. What happens to a field with detections when someone tries to delete it?

## Required sections

1. `## Screens`: farm list, farm create/edit, field editor, map, member list, each with its states.
2. `## Drawing a field`: the interaction, the validation, and the GeoJSON that is sent.
3. `## Map layers`: fields, markers, hotspots if any, and the tile source.
4. `## Active farm`: switching, persistence, and what a switch invalidates.
5. `## Roles in the UI`: who sees which button, from the role table.
6. `## Errors`: the codes this area can produce, from `errors.md` line 31.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-10-multiple-farms-and-fields.md`:
  FR-FRM-01 to FR-FRM-08, including the last-owner rule and the delete rules.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-02-farm-map.md`:
  FR-MAP-01 to FR-MAP-04, including tap-to-draw and the marker detail sheet.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`: `flutter_map` with
  OpenStreetMap tiles, not Mapbox, not Google Maps.
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: `/farms` (282), `/farms/{farm_id}` (336),
  `/farms/active` (406), members (470 and 535), fields (597 and 648), map markers (1080).
- `02-System-Design-Document-SDD/02-data/erd.md` line 98: a field's boundary is GeoJSON in a jsonb
  column, and there is no PostGIS.
- `02-System-Design-Document-SDD/06-cross-cutting/auth-and-roles.md` line 74: the roles the UI
  respects, and line 102 for the `x-roles` values per operation.

## What you hand to the other tracks

- To Backend: the exact polygon payload the app sends and the validation it expects back, before
  either side writes code.
- To Backend: whether the app needs a field list without detections, which changes what the
  endpoint returns.
- To the AI track: nothing directly, but a field is the unit a detection belongs to, so the field
  id in a photo upload comes from here.

## Done means

- [ ] Every FR-FRM and FR-MAP requirement maps to a screen or a rule in this file.
- [ ] The polygon interaction is described well enough to build without asking a question.
- [ ] The no-farm state is designed as a screen, not as an error toast.
- [ ] Each role's visible actions match `auth-and-roles.md` line 74 and the `x-roles` table.
- [ ] The delete rules for a field and a farm state what the user sees when refused.
- [ ] The tile source and the attribution line are named.

## Watch out

- `03-Module-Technical-Specifications/03-Flutter/map-integration.md` says Mapbox. That contradicts
  ADR-007, which chose `flutter_map` with OpenStreetMap because the product is free.
- There is no farm polygon: a farm is a group of fields (feature catalog FEAT-02, and the
  2026-12-02 decision).
- Do not add a Crop Seasons entity. The crop is an attribute of the field (FEAT-10).

## Open items, do not invent an answer

- Whether field deletion is allowed at all, which the PRD decisions left narrow; confirm the
  current rule before designing the button.
- OQ-10: how a retained sensor node is reactivated, which changes the node list on the field screen.
