# FR-11: Camera Image + Location Submission Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Image & Geolocation Submission  
> **Source Reference**: `Source File.docx` (§2, §3 F11, §5)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F11)

Captures or receives optical plant imagery, packages it with capture timestamps and spatial coordinate metadata, and transmits the resulting diagnostic payload through the agreed system pipeline to the Central Backend.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F11)

### FR-CAM-01: Optical Image Acquisition `[Confirmed]` (Source: §3 F11)
- **Requirement Statement**: The system shall capture high-resolution imagery of a suspected crop or diseased foliar area from the mobile device camera, the primary camera. Field-camera and external drone imports are **[TBD]**. The AI model shall remain source-agnostic so that it can later run on drone imagery `(Decision: 2026-12-01, OQ-01)`.
- **Rationale**: Visual leaf patterns are the primary raw data input required for computer vision disease detection.
- **Verification**: Capture image via mobile camera interface (drone import: TBD); verify proper byte array buffering.
- **Which field the photo belongs to** `(Decision: 2026-12-03)`: the camera screen carries a field selector, defaulting to the last field used in the active farm and preselected when the farm has one field. The chosen `field_id` travels with the upload (`POST /fields/{field_id}/detections`).

- **No field in the farm** `(Decision: 2026-12-03)`: the camera is the only screen that needs a field, so when the active farm has no field the capture action is disabled with one line, "This farm has no field yet. The Owner or Farm Manager draws one on the map." The App does not offer to create the field from the camera, and no role gains field creation by this rule.

### FR-CAM-02: Geolocation & Timestamp Metadata Packaging `[Confirmed]` (Source: §3 F11)
- **Requirement Statement**: The system shall automatically capture the device GPS coordinates (latitude/longitude) and timestamp at the moment the phone camera captures an image, and bind them to the detection when it returns as diseased. For a drone that captures on its own, the coordinates shall come from its own GPS source (EXIF or telemetry log), not the phone's; that source is **[TBD]** `(Decision: 2026-12-01, OQ-01, OQ-02)`.
- **Rationale**: Spatial and temporal metadata are essential for plotting findings on the Farm Map and evaluating outbreak progression over time.
- **Verification**: Capture photo with GPS enabled; inspect payload and verify presence of ISO-8601 timestamp and geographic coordinates.
- **When there is no GPS fix** `(Decision: 2026-12-03)`: the capture is not blocked. The photo is uploaded with `lat` and `lon` null, appears in History marked "no location", and does not appear on the map (`I2` rule 2). The user is told once, at capture, that this photo will not be placed on the map.

### FR-CAM-03: Multi-Path Pipeline Dispatch `[Confirmed / TBD]` (Source: §2, §3 F11, §5)
- **Requirement Statement**: The mobile app shall package and transmit the photographic payload and metadata to the Central Backend, and the result returns to the app (mobile app -> backend -> app). The drone image path is **[TBD]** `(Decision: 2026-12-01, OQ-02)`.
- **Rationale**: Keeps the pipeline source-agnostic so other capture devices can be added later.
- **Verification**: Execute submission and confirm payload reception, integrity validation, and persistence on the backend.
