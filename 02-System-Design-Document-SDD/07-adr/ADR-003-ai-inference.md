# ADR-003: AI Inference
Status: Proposed     Date: 2026-12-01     Owner: AI     Version: 0.1
PRD refs: OQ-4, CAP-AI-01..05, FR-SYNC-05, FR-MON-04

> ده اقتراح مش قرار. الفريق هو اللي يوافق عليه.

## السياق

الـ PRD مؤكد إن الـ inference بيتم على الـ Backend (CAP-AI-01) ومش على الموبايل. الموديل النهائي (YOLOv8 candidate) والـ taxonomy والـ datasets ونسب الدقة ومكان الـ GPU لسه TBD (CAP-AI-05, OQ-4). الفريق فيه مهندسين AI اتنين بيقارنوا الموديلات. الـ Backend لازم يتعامل مع حاجة ثابتة مهما كان الموديل.

## الخيارات

**A. Server-side بس، endpoint واحد بـ contract ثابت (الصورة ← class + bbox + confidence)، والموديل يتغير ورا الـ contract**
- الـ Backend والـ Flutter مش بيتأثروا بتغيير الموديل. الـ AI team بيقارن بحرية.
- لازم نكتب الـ contract (I4) قبل ما الموديل يخلص.

**B. نقرر الموديل الأول (YOLOv8) ونبني الـ contract حواليه**
- أسرع في البداية.
- لو الموديل اتغير، الـ contract والـ Backend ممكن يتغيروا. وده بيحوّل OQ-4 لقرار ضمني.

**C. On-device inference على الموبايل**
- مخالف للـ PRD (CAP-AI-01، FR-SYNC-05). مرفوض.

## القرار المقترح (التوصية)

**الخيار A.**

1. الـ inference على الـ server بس. مفيش موديل على الموبايل.
2. **endpoint واحد**: صورة داخلة ← `label` + `confidence` + `bbox` خارجين (`contracts/I4-ai-inference.md`). bbox مسموح null.
3. **الموديل مفتوح**: YOLOv8 (مرشح الـ PRD) أو YOLOv11 أو غيره. الـ AI team بيقارنهم على **mAP** بنفس validation split، وبيقرر. القرار ده يتسجّل في ADR منفصل بعد القياس. ADR ده **مبيختارش** الموديل.
4. الـ Backend بيعامل `label` كـ string مفتوح و`model_version` كـ string. مفيش enum أمراض في الـ API (OQ-4).
5. **الاستضافة (مقترح v1)**: الـ AI Service module جوه نفس الـ container (D13). لو اتفصل بعدين، بيبقى `POST /infer` داخلي بنفس الـ contract. CPU أو GPU لسه TBD.

## النتايج

**إيجابية**
- الـ contract ثابت فالـ Flutter والـ Backend يشتغلوا قبل ما الموديل يجهز (ممكن mock للـ AI Service).
- تغيير الموديل = تغيير `model_version` فقط.

**سلبية / بنتحملها**
- الـ inference على CPU جوه الـ container ممكن يبقى بطيء. لازم نقيس زمنه بالموديل المختار قبل ما نقفل الـ hosting.
- ملف الموديل جوه الـ container image أو بيتحمّل وقت الـ startup. حجمه بيأثر على الـ cold start.
- `bbox` nullable يعني الـ UI لازم يتعامل مع غياب الـ box (CAP-AI-03 "لو مدعوم").
- "healthy" كـ class أو "no finding" كـ predictions فاضية: قرار الـ taxonomy (OQ-4).

## ADRs مرتبطة

ADR-001 (الـ container)، ADR-002 (الصور اللي بتدخل).
