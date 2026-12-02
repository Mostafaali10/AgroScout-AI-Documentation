# FR-02: Farm Map Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Geospatial Farm Map  
> **Source Reference**: `Source File.docx` (§3 F2)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F2)

Delivers interactive geospatial visualization of the active **Farm View** (the registered fields of the selected farm and their boundaries), deployed sensor nodes, and geotagged plant-disease detections. A farm has no geographic outline of its own; the Farm View is a grouping of its fields `(Decision: 2026-12-02)`.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F2)

### FR-MAP-01: Farm View & Field Boundary Rendering `[Confirmed]` (Source: §3 F2; Decision: 2026-12-02)
- **Requirement Statement**: The system shall render every registered field of the active farm as a geographic polygon on an interactive geospatial canvas, and shall present the active farm as a **Farm View**: a visual grouping of its fields. A farm has no polygon and no boundary of its own; the map is scoped by the active farm selection (`FR-FRM-04`), not by a farm outline.
- **Rationale**: Fields are the only geographic unit the platform records; a field carries its own boundary, crop, and area. Drawing a farm outline would require a boundary the data model does not hold, and the operator selects a farm by name rather than by its shape.
- **Verification**: Map layer verification confirming that every field of the active farm renders its polygon and label, and that no farm-level outline is drawn or expected.

### FR-MAP-02: Geotagged Disease Detection Markers `[Confirmed]` (Source: §3 F2)
- **Requirement Statement**: The map shall plot distinct visual markers for recorded disease detections wherever valid GPS coordinates or mapped field zones are available.
- **Rationale**: Pinpointing exact infection locations enables precision targeted treatment instead of blanket spraying.
- **Verification**: Verify that inspection records with valid coordinate metadata plot at the correct geographic location.

### FR-MAP-03: Finding Detail Modal `[Confirmed]` (Source: §3 F2)
- **Requirement Statement**: Upon selecting a disease marker, the system shall display a finding details view showing the foliage photo, diagnosed disease label, capture timestamp, and AI confidence score when supplied.
- **Rationale**: Enables field operators to verify visual evidence and diagnostic certainty before taking action.
- **Verification**: Click marker interaction test verifying that the modal displays all required metadata fields.

### FR-MAP-04: Multi-Level Geospatial Navigation `[Confirmed]` (Source: §3 F2; Decision: 2026-12-02)
- **Requirement Statement**: The map interface shall support panning and zooming within the active Farm View, between individual fields, and into identified problem areas. Moving between farms is performed by changing the active farm (`FR-FRM-04`), not by panning from one farm outline to another.
- **Rationale**: Rapid switching between macro and micro views is needed inside a farm; between farms the selector is faster and unambiguous than a pan across an unbounded canvas.
- **Verification**: Gesture and UI control testing confirming smooth transitions between field polygons and problem areas within one farm, and confirming that changing the active farm reloads the map to the new farm's fields.
