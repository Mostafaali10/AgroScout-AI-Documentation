# Inference Pipeline & Runtime Optimization

## What you do in this file

**Owner:** Mostafa · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The runtime and the contract are designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/inference-contract.md`, and the packaging in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/deployment-and-versioning.md`.
- Stop treating the runtime list below as a decision: Triton, TensorRT, OpenVINO and TFLite assume hardware the project does not have (one container, no GPU, `deployment.md` line 44, `ADR-009`).
- Keep the three runtimes as options only, and note that the pack file must pick one call shape: a function call or an internal `POST /infer` (`I4` line 10).
- List the timeout and the retry rule as open items: `I4` line 51 leaves the timeout TBD.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/inference-contract.md` and `growly-module-specs-v1/01-AI-Stack/Computer-Vision/deployment-and-versioning.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md`: the whole file, 53 lines.
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44.

**Done when:**
- Nothing here names a serving stack as decided.
- The call shape and the timeout are listed as open items.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Edge TensorRT, ONNX Runtime, and TFLite execution environments.

## Runtime Strategy

- Cloud: NVIDIA Triton Inference Server using TensorRT FP16 engines.
- Edge Rover: ONNX Runtime with OpenVINO backend on Intel/ARM CM4.
- Mobile: TensorFlow Lite with INT8 post-training quantization.
