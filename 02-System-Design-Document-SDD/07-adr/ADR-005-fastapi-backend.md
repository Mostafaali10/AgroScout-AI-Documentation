# ADR-005: FastAPI Backend
Status: Proposed     Date: 2026-12-01     Owner: Backend     Version: 0.1
PRD refs: OQ-5, CAP-AI-01, NFR-REL-02, FR-FRM-03

> القرار ده جاي من Mostafa يوم 2026-12-01 (OQ-5). الـ ADR نفسه لسه Proposed لحد ما الفريق يوافق.

## السياق

الـ PRD سايب الـ Backend stack مفتوح (OQ-5). ADR-001 كان اقترح modular monolith بـ FastAPI وذكر Supabase كبديل. دلوقتي الـ framework اتحسم.

## القرار

**الـ Backend بـ FastAPI.**

1. الـ `03-api/openapi.yaml` (33 path، 45 operation، OpenAPI 3.0.3) هو **العقد** اللي الـ FastAPI المفروض ينفّذه.
2. من هنا ورايح الـ FastAPI يولّد الـ OpenAPI من الكود. أي فرق بين الملف المتولّد وملف الـ SDD يتعامل معاه كتغيير في الـ contract، ويعدّي على الـ consumers قبل الدمج (قاعدة 4 في `integration-table.md`).
3. Supabase كـ Backend بديل (الخيار B في ADR-001) مش هو الاختيار.

## اللي لسه مفتوح (مش جزء من القرار ده)

- Postgres وJWT وmodular monolith وRender/Railway وObject Store: لسه زي ما هي في ADR-001 (Proposed).
- المسار الوسط في ADR-001 (Supabase كـ Postgres وStorage مُدار بس مع الـ FastAPI) ماتقرّرش ولا اترفض.
- الـ auth على الـ FastAPI هو الأساس. Firebase fallback اختياري بس (ADR-007).

## النتايج

**إيجابية**
- لغة واحدة (Python) مع الـ AI Service.
- الـ OpenAPI بيتولّد ويتتأكد منه آلياً.

**سلبية / بنتحملها**
- الـ Backend owner لازم يكتب ويصون auth وrole checks بنفسه (نفس مخاطرة ADR-001).
- لازم نراقب إن الـ OpenAPI المتولّد ميبعدش عن الـ contract من غير ما حد ياخد باله.

## ADRs مرتبطة

ADR-001 (شكل الـ Backend)، ADR-006 (telemetry)، ADR-007 (Firebase fallback).
