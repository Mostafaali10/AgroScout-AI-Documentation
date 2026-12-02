# I4: Backend → AI Service (Inference)
Status: Draft    Owner: AI    Version: 0.1.0 (contract)
PRD refs: CAP-AI-01, CAP-AI-02, CAP-AI-03, CAP-AI-05, OQ-4

## الغرض

endpoint واحد: صورة داخلة، class وconfidence وbbox خارجين. الحالة Confirmed للـ capability. الموديل والـ protocol الداخلي TBD.

## الشكل

الـ Backend (الـ worker) هو الـ consumer الوحيد. المقترح في v1 (ADR-003) إن الـ AI Service يشتغل جوه نفس الـ container، فالـ "protocol" ممكن يبقى function call بنفس الشكل. لو اتفصل بعدين يبقى `POST /infer` داخلي. الـ contract ثابت في الحالتين.

### الطلب

| الحقل | النوع | ملاحظة |
| :-- | :-- | :-- |
| image | bytes + content type | نفس الصورة المخزّنة |
| request_id | string | لتتبع الـ logs |

### الرد (نجاح)

```json
{
  "model_version": "TBD",
  "image": { "width": 1280, "height": 960 },
  "predictions": [
    { "label": "example_label", "confidence": 0.87, "bbox": [0.21, 0.30, 0.64, 0.72] }
  ]
}
```

- `bbox` = `[x_min, y_min, x_max, y_max]` مقيّسة من 0 لـ 1 (CAP-AI-03). مسموح null لو الموديل مبيدعمش.
- `predictions` مرتبة بالـ confidence نزولي. فاضية = مفيش finding.
- `label` string مفتوح (OQ-4). مفيش enum في الـ contract.

### الرد (خطأ)

```json
{ "error": { "code": "UNSUPPORTED_IMAGE", "message": "image could not be decoded" } }
```

الأكواد: `UNSUPPORTED_IMAGE`, `MODEL_ERROR`, `TIMEOUT`. الـ Backend بيحوّلهم لـ `detections.status = failed` مع `failure_code`.

## قواعد

1. الـ inference غير متزامن مع الـ upload (الـ Backend بيرد 202 قبل ما يستدعي AI Service).
2. الـ timeout TBD.
3. تغيير الموديل (YOLOv8 أو YOLOv11 أو غيره) مبيغيّرش الـ contract. بس `model_version` بيتغير.

## الـ TBDs

الموديل والـ taxonomy (OQ-4)، الـ protocol الداخلي، الـ timeout، CPU/GPU.
