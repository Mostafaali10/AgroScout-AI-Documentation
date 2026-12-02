# FR-04: History & Details Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / History & Details  
> **Source Reference**: `Source File.docx` (§3 F4)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F4)

Stores, indexes, and presents an immutable audit history of all prior crop inspections, plant pathogen detections, captured imagery, and environmental sensor readings.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F4)

### FR-HIST-01: Comprehensive Record Ingestion & Storage `[Confirmed]` (Source: §3 F4)
- **Requirement Statement**: The system shall persistently store and display historical inspection records, each containing the identified disease name, foliage photo, timestamp, GPS coordinates, AI confidence score, and the sensor readings recorded in the same field within a time window around the capture time. The readings are read from the field's telemetry stream when the record is opened; the product stores no link between a reading and an inspection record.
- **Rationale**: Long-term agronomic analysis requires a historical audit trail of crop health and environmental conditions over time. A stored link would contradict the independence of the two streams recorded in `OQ-03`, and the same field plus a time window answers the question without one.
- **Verification**: Query a past inspection and verify all core metadata fields render correctly, and that the readings shown belong to the same field and fall inside the window around its capture time. Verify that a record whose field has no readings in that window still renders, with the readings section empty rather than an error.

### FR-HIST-02: Multi-Factor Filtering & Search `[Confirmed]` (Source: §3 F4)
- **Requirement Statement**: The interface shall allow users to filter historical inspection records by active farm, registered field/parcel, date interval, and specific plant disease classification where supported.
- **Rationale**: Enables farmers and agronomists to isolate specific disease outbreaks across historical seasons and distinct fields.
- **Verification**: Apply individual and combined filter parameters (e.g., Farm A + Field 2 + Date Range) and verify that the results list matches criteria.

### FR-HIST-03: Geospatial Map Linkage `[Confirmed]` (Source: §3 F4)
- **Requirement Statement**: The system shall allow users to select any historical inspection finding and navigate directly to its corresponding geotagged location on the interactive Farm Map.
- **Rationale**: Re-inspecting problem locations requires fast spatial localization of where the historical symptom was recorded.
- **Verification**: Tap "Open on Map" from a historical record and verify the Farm Map centers on the specific GPS coordinates with the finding pin highlighted.
