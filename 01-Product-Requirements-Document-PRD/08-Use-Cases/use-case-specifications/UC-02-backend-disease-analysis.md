# Use Case Specification: UC-02 Backend AI Disease Analysis & Spatial Mapping

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Use Case Specifications  
> **Source Reference**: `Source File.docx` (§2, §3 F2, §3 F3, §3 F4, §5)

---

## 1. Actors
- **Primary System**: Central Backend Services
- **Secondary Systems**: AI Vision Engine (YOLOv8 candidate), Flutter Mobile Application, Relational/Object Database

---

## 2. Preconditions
- A foliage image and associated spatial/temporal metadata have been successfully ingested by the Backend `(Source: §2)`.
- The AI vision service is operational and reachable by the Backend.

---

## 3. Main Success Scenario (Nominal Flow)
1. Central Backend receives image payload, GPS coordinates, timestamp, and farm/field identifiers `(Source: §2, §3 F11)`.
2. Backend assigns a unique record identifier, persists the image binary to storage, and writes an initial inspection entry in the database `(Source: §2)`.
3. Backend dispatches an inference request to the AI Vision Engine `(Source: §2)`.
4. AI Vision Engine analyzes visual patterns, identifies the foliar pathogen class, computes a confidence score, and determines bounding box coordinates for localized leaf lesions where supported by the selected model architecture `(Source: §1, §5; CAP-AI-03)`.
5. AI Vision Engine returns diagnostic payload to the Backend `(Source: §2)`.
6. Backend records the diagnostic result from image analysis alone. Ground-node sensor readings follow a separate periodic path and are not linked to the image or the detection `(Source: §2, §3 F4; Decision: 2026-12-01, OQ-03)`.
7. Backend updates inspection record with pathogen name, confidence score, and bounding boxes where supported by the selected model architecture, transitioning status to `Completed` `(Source: §3 F4, §3 F6; CAP-AI-03)`.
8. Flutter mobile application receives updated data and renders:
   - The new detection at the top of the **Dashboard** list, ordered by capture time and carrying no severity or priority `(Source: §3 F1; Decision: 2026-12-03)`.
   - An interactive pin at the exact GPS coordinates on the **Farm Map** `(Source: §3 F2)`.
   - A diagnostic entry in the **Live Monitoring** feed `(Source: §3 F3)`.
   - An archived entry in the searchable **History & Details** catalog `(Source: §3 F4)`.

---

## 4. Alternative & Exception Flows
- **4a. AI Vision Model Fails or Times Out**:
  1. AI inference engine returns an error or exceeds response timeout threshold.
  2. Backend flags the inspection record status as `Failed` with diagnostic error code `(Source: §3 F6)`.
  3. Mobile client displays failure state in sync queue and offers manual or scheduled retry.
- **4b. Sensor-Derived Risk Path `[Confirmed]`**:
  1. Independently of image analysis, the Backend returns periodic sensor readings and the App displays them as received. No sensor-derived risk ratio is calculated in v1 because no approved formula or risk-ratio thresholds exist `(Source: §2, §4 F2; Decision: 2026-12-01, OQ-03)`.
  2. Backend surfaces an elevated risk advisory flag from this sensor path to the agronomist; it is not attached to an image detection `(Source: §4 F4)`. The advisory is not a review record: the review workflow is out of v1 `(Decision: 2026-12-03)`.
