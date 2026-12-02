# FR-01: Dashboard Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Dashboard  
> **Source Reference**: `Source File.docx` (§3 F1)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F1)

Provides an executive and operational overview of the active farm: recent disease detections, the latest ground sensor telemetry with any reading above the documented humidity baseline marked, and offline synchronization status.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F1)

### FR-DASH-01: Farm Context & Activity Overview `[Confirmed]` (Source: §3 F1)
- **Requirement Statement**: The dashboard shall display the profile of the selected active farm, including its name and recent field activity summary.
- **Rationale**: Farmers need instant visibility into current farm operations without navigating deep into sub-menus.
- **Verification**: Functional UI verification and farm switcher testing.

### FR-DASH-02: Recent Disease Detections `[Confirmed]` (Source: §3 F1; Decision: 2026-12-03)
- **Requirement Statement**: The dashboard shall list the most recent plant-disease detections of the selected farm, newest first. The list is ordered by capture time: the dashboard does not rank detections, and carries no severity, priority, or alert score.
- **Rationale**: Rapid awareness of foliar infections enables timely containment before pathogen propagation. A ranking would need a severity model, and there is no data yet on which to define one; ordering by capture time is what the stored records already support.
- **Verification**: Integration testing confirming newly processed backend detections appear at the top of the dashboard list, ordered by capture time, with no severity or priority value attached.

### FR-DASH-03: Latest Sensor Telemetry Panel `[Confirmed]` (Source: §3 F1; Decision: 2026-12-03)
- **Requirement Statement**: The dashboard shall display the most recently ingested telemetry readings from ground nodes, including ambient temperature, relative humidity, and soil moisture, and shall mark any reading whose relative humidity is above 90%, the fungal-risk baseline already recorded in `UC-02`. The mark is a display rule on the reading itself; it is not a risk score, and no risk ratio is computed in v1 (`OQ-03`).
- **Rationale**: Immediate awareness of microclimate conditions helps assess plant stress and disease susceptibility. The one threshold the product already records is enough to point at a reading that matters, without inventing a model the team has no data for.
- **Verification**: Verify that the latest sensor telemetry matches database records for connected ESP32 nodes, that a reading above 90% humidity is marked, and that a reading below it is not.

### FR-DASH-04: Module Navigation Shortcuts `[Confirmed]` (Source: §3 F1)
- **Requirement Statement**: The dashboard shall provide one-tap shortcuts to the Farm Map, Live Monitoring, Scouting Missions, History, Farm Analytics, and Export Reports.
- **Rationale**: Ensures rapid navigation for field workers performing urgent multi-step workflows.
- **Verification**: UI navigation testing validating route transitions.

### FR-DASH-05: Pending Synchronization Indicator `[Confirmed]` (Source: §3 F1)
- **Requirement Statement**: The dashboard shall display a visible pending synchronization status indicator and item count whenever offline inspection records or images are stored locally awaiting upload.
- **Rationale**: Prevents accidental data loss and informs field workers that local findings are pending backend upload.
- **Verification**: Test offline photo capture and confirm badge visibility and count on the dashboard.

### FR-DASH-06: Integrated Weather Forecast `[Proposed / Contingent]` (Source: §3 F1)
- **Requirement Statement**: The dashboard may display weather forecasts and ambient conditions when a suitable external meteorological data source is integrated into the platform.
- **Rationale**: Provides environmental context for pest risks and field work planning.
- **Verification**: Verify weather widget rendering when the weather API integration is active.
