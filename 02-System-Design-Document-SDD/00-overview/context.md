# D1: System Context
Status: Draft    Owner: Backend lead (everyone reviews)    Version: 0.3
Updated 2026-12-03 (the camera moved inside the App box)
PRD refs: `01-Product-Overview/system-flow.md`, `03-Users-and-Roles/user-roles.md`, OQ-1, OQ-2, OQ-6, OQ-7

## The question this diagram answers

Who uses AgroScout AI, and what sits outside it that talks to it?

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#FFFFFF','lineColor':'#333333','textColor':'#111111','primaryTextColor':'#111111','primaryBorderColor':'#333333','edgeLabelBackground':'#FFFFFF','clusterBkg':'#F7F7F7','clusterBorder':'#9A9A9A','titleColor':'#111111'}}}%%
flowchart LR
  owner(["Farm Owner"]):::other
  manager(["Farm Manager"]):::other
  agro(["Agronomist"]):::other
  worker(["Worker"]):::other
  esp["ESP32 Node<br/>temp, humidity, soil moisture"]:::embedded
  drone["Drone<br/>image files"]:::other
  maps["Map Provider"]:::other

  subgraph SYS["AgroScout AI"]
    direction TB
    subgraph APP["App (Flutter)"]
      cam["Field Camera<br/>phone camera, primary"]:::flutter
    end
    core["Backend + AI Service + AI Agent"]:::backend
    cam -->|"I6 (via App, then I1)"| core
  end

  owner --- APP
  manager --- APP
  agro --- APP
  worker --- APP
  esp -->|"I3"| core
  drone -.->|"I7 (TBD)"| core
  SYS -->|"I8"| maps

  classDef flutter fill:#DCEBFF,stroke:#1E66D0,color:#0B2E63
  classDef backend fill:#DDF3E1,stroke:#2E8B3E,color:#123D1A
  classDef ai fill:#FFE8CC,stroke:#E07B00,color:#5A2E00
  classDef embedded fill:#EBDDF7,stroke:#7B3FB5,color:#34144F
  classDef other fill:#EEEEEE,stroke:#777777,color:#222222
```

**Legend**: solid line = present in the PRD (Confirmed) or Resolved by the 2026-12-01 decision. Dashed line = TBD (I7 only). Flutter = blue, and the camera is blue because it is inside the App. Backend = green, AI = orange, Embedded = purple, grey = people and external systems. The "AgroScout AI" box is the boundary. Inside it sit the App box (which holds the camera) and Backend + AI Service + AI Agent. Element count: 7 outside the boundary plus 3 inside (the App box, the camera, and the core).

PRD refs: `system-flow.md`, `user-roles.md`, `product-scope.md`. Owner: Backend lead.

## Actors

The four roles from §4 F19 (status Proposed in the PRD). Permission details are in `06-cross-cutting/auth-and-roles.md`.

| Actor | What it does | Status |
| :-- | :-- | :-- |
| Farm Owner | Full management of farms, accounts and roles (detection review is not in v1, 2026-12-03) | Proposed (F19) |
| Farm Manager | Sets up farms, fields and sensors, and manages missions | Proposed (F19) |
| Agronomist | Creates missions and reports, and reads detections (detection review is not in v1, 2026-12-03) | Proposed (F19) |
| Worker | Captures and uploads images, and works through the mission checklist | Proposed (F19) |

## Systems and devices outside the boundary

| Name | Relationship to the system | Integration | Status |
| :-- | :-- | :-- | :-- |
| ESP32 Node | Sends temperature, humidity and soil moisture (plus optional readings) every 5 to 15 minutes over HTTP REST POST | I3 | Resolved (OQ-6) |
| Drone | Produces images. Its path and its GPS source are TBD. There is no flight control. | I7 | TBD (OQ-2) |
| Map Provider | Map tiles (OpenStreetMap through `flutter_map`) | I8 | Resolved (OQ-7) |

**The Field Camera is deliberately not in this table.** The phone camera is part of the App (OQ-1, ADR-008), so it is drawn inside the App box, inside the system boundary, in Flutter blue. I6 runs from it to the App, and the App uploads to the Backend over I1: the same path as `01-integration/contracts/I6-field-camera.md`. The weather forecast (FR-DASH-06) is proposed and conditional in the PRD, so it is not in the diagram.

## Open TBDs

OQ-2 (the drone path and its GPS source). OQ-1, OQ-6 and OQ-7 were settled on 2026-12-01 (ADR-006, ADR-007 and ADR-008, accepted 2026-12-08).

## Related ADRs

ADR-006 (telemetry), ADR-007 (map provider), ADR-008 (camera), ADR-002 (drone).
