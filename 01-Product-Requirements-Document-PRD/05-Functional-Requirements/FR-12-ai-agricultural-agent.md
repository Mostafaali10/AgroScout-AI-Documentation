# FR-12: AI Agricultural Agent Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / AI Agricultural Agent  
> **Source Reference**: `Source File.docx` (§3 F12, §4 F13-F16)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F12)

Provides an interactive conversational AI advisor specialized in plant pathology, crop management guidance, symptom interpretation, and preventative agricultural advice, operating under explicit uncertainty communication rules.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F12)

### FR-AGT-01: Conversational Agronomic Inquiry `[Confirmed]` (Source: §3 F12)
- **Requirement Statement**: The AI Agent shall accept natural language inquiries regarding foliar crop diseases, pest infestations, and suspected crop anomalies.
- **Rationale**: Farmers require an intuitive, low-barrier interface to seek immediate agronomic explanations without requiring specialized pathology training.
- **Verification**: Submit varied plant pathology inquiries and verify that the conversational agent responds with relevant agronomic explanations.

### FR-AGT-02: "Ask Agro" — Detection and Image Inside the Conversation `[Confirmed]` (Source: §3 F12; Decision: 2026-12-03)
- **Requirement Statement**: The detection detail shall offer an action labelled **Ask Agro**. Invoking it opens the AI Agent conversation with that detection attached. The conversation sends the detection result (label, confidence, and the bounding boxes where present) **and** the image the detection was made on. The Agent answers from its own data: the attached detection, the attached image, the farm context, and its own knowledge. The attachment stays part of the conversation, so a follow-up question about the same plant does not need a second upload.
- **Rationale**: The agent exists to explain a specific result on a specific photo in plain language, which is what FR-AGT-03 already requires an answer to contain. Sending the image is what makes the explanation about the user's actual plant instead of about a label, and keeping it attached is what makes a follow-up question possible.
- **Verification**: From a completed detection, press Ask Agro and verify the conversation opens with the detection and its image attached. Verify the reply refers to the attached image and the detected label. Then ask a follow-up that depends on the same image and verify the Agent answers from the attachment without a second upload.
- **Limits and open values**: the maximum image size the Agent accepts, the retention period of the attached image, and whether the attachment is re-sent on every turn or referenced by id are specified in `I5-ai-agent.md`. The size limit and the retention period are **[TBD]**.

### FR-AGT-03: Symptom, Cause, Effect & Treatment Guidance `[Confirmed]` (Source: §3 F12)
- **Requirement Statement**: The Agent shall structure guidance to explain:
  1. *Observed Symptoms*: Physical manifestations on leaves, stems, or fruits.
  2. *Underlying Causes*: Environmental, fungal, viral, or bacterial etiologies.
  3. *Anticipated Effects*: Potential crop damage, yield reduction, or spread rate.
  4. *Prevention & Targeted Treatment*: Recommended cultural practices, sanitary steps, and targeted intervention strategies.
- **Rationale**: Structured agronomic guidance empowers farmers to remediate existing infections and prevent recurrence.
- **Verification**: Review agent responses across standard disease classes and assert the presence of symptoms, causes, and treatment sections.

### FR-AGT-04: Multi-Turn Context & Historical Record Continuity `[Confirmed]` (Source: §3 F12)
- **Requirement Statement**: The AI Agent shall maintain conversation history across multi-turn interactions and may incorporate past detection records and environmental telemetry from the active farm to contextualize advice.
- **Rationale**: Allows users to ask iterative follow-up questions (e.g., "What if humidity remains high for three more days?").
- **Verification**: Execute a multi-turn dialogue with contextual follow-ups; confirm coherence and contextual memory.

### FR-AGT-05: Uncertainty Communication & Advisory Guardrail `[Confirmed]` (Source: §3 F12, §4 F16)
- **Requirement Statement**: The AI Agent shall explicitly communicate diagnosis uncertainty in all outputs, and shall not state a diagnosis as certain. Every diagnostic response shall carry the standard advisory notice, which is the Backend constant `DISCLAIMER_TEXT` in the language of the request `(Decision: 2026-12-03, NFR-USE-01)`; the Agent does not compose or supply that text itself.
- **Rationale**: Protects farmers from misapplication of chemicals and establishes clear liability boundaries for experimental AI guidance. One constant, attached by the Backend, is what stops the chat and the detection detail showing two different warnings.
- **Verification**: Assert that every agent response reaches the App with the notice attached and that no response asserts a certain diagnosis. Request the same reply in Arabic and in English and verify the notice matches the corresponding entry of `DISCLAIMER_TEXT`.
