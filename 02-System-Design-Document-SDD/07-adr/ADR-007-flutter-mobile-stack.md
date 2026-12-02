# ADR-007: Flutter Mobile Stack (Maps, Offline Storage, Firebase)
Status: Proposed     Date: 2026-12-01     Owner: Flutter     Version: 0.1
PRD refs: OQ-7, FR-MAP-01..04, FR-SYNC-01..04, NFR-REL-01, NFR-ARCH-01/02

> القرار ده جاي من Mostafa يوم 2026-12-01 (OQ-7). الـ ADR نفسه لسه Proposed لحد ما الفريق يوافق. بيحسم ADR-004 وبيحدد حدود Firebase.

## القرار

1. **الخريطة**: `flutter_map` مع **OpenStreetMap tiles**. مش Mapbox ومش Google Maps.
2. **Offline storage**: **SQLite** (`drift` أو `sqflite`). مش Hive. الاختيار بين `drift` و`sqflite` يرجع للـ Flutter track (ADR-004 كان رشّح `drift`).
3. **Firebase**: **fallback اختياري بس**، لـ auth وpush notifications، ولو الفريق مقدرش يعمل auth وnotifications على FastAPI. **Firebase Storage مش مستخدم**. الصور بتروح للـ Object Store.

## اللي ده بيقفله

- I8 (App ← Map Provider): `flutter_map` مع OSM tiles.
- حدود Firebase اللي كانت TBD في ADR-004 وauth-and-roles.

## ملاحظات

- OSM عنده tile usage policy للسيرفرات العامة. تتراجع قبل أي استخدام فعلي (من ADR-004).
- Offline map tiles (تحميل مسبق) مش في القرار ده ومش في الـ PRD.
- لو Firebase اتستخدم للـ push، بيبعت إشارة بس والـ App يعمل نفس الـ GET. ملوش أثر على الـ contracts (I2).

## النتايج

**إيجابية**
- مفيش API key أو فوترة للخريطة.
- الـ Sync Queue وفلاتر الـ History بتتكتب بـ queries علاقية.
- مفيش dependency إجبارية على Firebase.

**سلبية / بنتحملها**
- الخريطة أقل تفصيلاً من Google.
- لو Firebase اتفعّل كـ fallback، بيبقى فيه جهة تانية للـ auth ولازم تتوافق مع الأدوار (auth-and-roles).

## ADRs مرتبطة

ADR-004 (اتحسم هنا)، ADR-005 (FastAPI)، ADR-001.
