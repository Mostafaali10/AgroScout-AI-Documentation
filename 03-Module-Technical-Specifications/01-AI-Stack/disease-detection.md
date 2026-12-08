# Crop Disease Detection Model Specification

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

> **Note 2026-12-08:** the model and the crop taxonomy are **not settled**. `OQ-04` in `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` keeps the architecture, the class list, the datasets, the accuracy targets and the GPU hosting open, and `ADR-003` (accepted 2026-12-08) keeps the model open inside it. The YOLOv11 topology and the 38 categories below are a proposal written before the SDD, not a decision. The lines are kept as written.

Deep learning model architecture, backbone selections, and detection heads.

## Model Topology

YOLOv11 object detection with decoupled classification and bounding-box regression heads. Supports 38 disease categories including Early/Late Blight, Powdery Mildew, Leaf Rust, and Bacterial Spot.
