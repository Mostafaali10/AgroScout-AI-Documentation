# I6: Field Camera → Backend (Image Source)
Status: Draft    Owner: Flutter + Backend    Version: 0.1.0 (contract)
PRD refs: OQ-1, OQ-2, FR-CAM-01..03, FR-MON-03

## الغرض

يحدد مصدر الصور وإزاي الصورة بتوصل للـ Backend. القرار: OQ-1 (2026-12-01)، ADR-008 (Proposed).

## القرار في سطور

- الكاميرا الأساسية: **كاميرا الموبايل** (جزء من الـ App).
- الـ **location بيتسجّل لحظة الالتقاط** وبيتربط بالـ detection.
- الـ model **source-agnostic**: أي مصدر صور لازم يدّي نفس الحقول.
- كاميرا الدرون: **TBD** (I7).

## مسار الصورة (موبايل)

**App ← Backend ← App** مش App لـ App:

1. الـ App يلتقط الصورة ويحفظها في Local DB مع الـ GPS (D4، D5).
2. الـ App يرفعها للـ Backend بـ **I1** (`POST /fields/{field_id}/detections`، `source = phone`).
3. الـ Backend يعالجها (I4).
4. الـ App يقرا النتيجة من الـ Backend بـ **I2** (polling).

مفيش endpoint جديد. I6 بيستخدم I1 وI2 زي ما هم.

## الحقول المطلوبة من أي مصدر صور

| الحقل | ملاحظة |
| :-- | :-- |
| image | JPEG (الحجم الأقصى TBD) |
| client_uuid | بيتولد وقت الالتقاط |
| captured_at | وقت الالتقاط |
| lat, lon | nullable. للموبايل بيتسجّلوا لحظة الالتقاط |
| source | `phone` للموبايل. `drone_file` محجوز ومسار الدرون TBD |

## اللي مش في الـ contract ده

- **الدرون (I7)**: لما الدرون بيصوّر لوحده محتاج مصدر GPS خاص بيه (EXIF أو telemetry log) مش GPS الموبايل. ده سبب إنه TBD.
- أي كاميرا تانية غير الموبايل مش مغطّاها القرار.
