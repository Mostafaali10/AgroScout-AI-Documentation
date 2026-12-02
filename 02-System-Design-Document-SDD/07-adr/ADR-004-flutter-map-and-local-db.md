# ADR-004: Flutter Map and Local DB
Status: **Superseded (partly)** — see ADR-007     Date: 2026-12-01 (updated 2026-12-02)     Owner: Flutter     Version: 0.2
PRD refs: OQ-7, FR-MAP-01..04, FR-SYNC-01..04, NFR-REL-01, NFR-ARCH-01/02

> **بانر Superseded (2026-12-02):** اختيار الخريطة (OQ-7) واختيار SQLite بدل Hive اتحسموا في **ADR-007**. اللي لسه مفتوح هنا: `drift` ولا `sqflite` — وده قرار Flutter track. **الباقي تاريخ اقتراح، للسياق بس.**

> ده اقتراح مش قرار. الفريق هو اللي يوافق عليه. القرار فيه جزئين: الخريطة (OQ-7)، والـ local DB (OQ-7).

> **تحديث 2026-12-01:** OQ-7 اتحسم في **ADR-007**: `flutter_map` مع OpenStreetMap، SQLite (`drift` أو `sqflite`، مش Hive)، وFirebase fallback اختياري للـ auth والـ push بس. I8 اتقفل. الاختيار بين `drift` و`sqflite` بقى للـ Flutter track. الباقي في الملف ده تاريخ الاقتراح الأصلي.

## السياق

الـ PRD سايب مكتبة الخريطة (Google Maps vs Mapbox، `google_maps_flutter` vs `flutter_map`) والـ local DB (SQLite vs Hive) وحدود Firebase TBD. الـ Local DB هو اللي بيحقق NFR-REL-01 (الحفظ قبل الإرسال) وبيشغّل الـ Sync Queue (D5, D8) والـ filters في الـ History (FR-HIST-02).

## الخيارات

### الجزء 1: الخريطة

**A. `flutter_map` مع OpenStreetMap tiles**: من غير API key أو حساب فوترة، ومفتوحة، وتشتغل مع markers وpolygons للحدود (FR-MAP-01/02). جودة الخريطة أبسط. OSM عنده tile usage policy للسيرفرات العامة، فلازم نراجعها قبل أي استخدام فعلي، ولو الاستخدام زاد ننقل لـ tile provider تاني (ممكن نفس `flutter_map`).

**B. `flutter_map` مع Mapbox tiles**: جودة أعلى، لكن حساب وkey وحدود استخدام.

**C. `google_maps_flutter`**: جودة وتجربة معروفة، لكن محتاج key وفوترة وإعداد بالمنصة.

### الجزء 2: الـ Local DB

**A. SQLite عن طريق `drift`**: queries علاقية بتناسب الـ Sync Queue (بالحالة والتاريخ) وفلاتر الـ History، وmigrations، وtype-safe.

**B. SQLite الخام (`sqflite`)**: نفس المحرك من غير الـ abstraction، كود SQL يدوي أكتر.

**C. Hive**: key-value سريع وسهل، لكن الـ queries (فلاتر + ترتيب + joins) أصعب.

## القرار المقترح (التوصية)

1. **الخريطة**: `flutter_map` مع OpenStreetMap tiles (I8). ده الأبسط من غير keys. الـ I8 اتقفل في ADR-007.
2. **الـ Local DB**: SQLite عن طريق **drift** للـ offline queue والـ cache (NFR-REL-01، FR-SYNC-01). الـ schema المحلي بيتفصّل في ملف الـ Flutter track (D9).
3. **Firebase**: مش مطلوب. (اتحسم لاحقاً في ADR-007: fallback اختياري للـ auth والـ push بس، وStorage مش مستخدم.)

## النتايج

**إيجابية**
- مفيش حساب أو فوترة للخريطة في v1.
- الـ Sync Queue والـ History filters بتتكتب بـ queries مباشرة.
- نفس الـ Local DB بيخدم الـ offline كله.

**سلبية / بنتحملها**
- `drift` بيضيف code generation ومكتبة للفريق يتعلمها.
- الخريطة أقل تفصيلاً من Google، وبنعتمد على tile server عام مفتوح له سياسة استخدام (نراجعها).
- أي offline map tiles (تحميل الخريطة مسبقاً) مش في الـ PRD ومش في الاقتراح ده.

## ADRs مرتبطة

ADR-001 (الـ Backend اللي الـ queue بترفع له)، ADR-002 (استيراد صور الدرون من الـ App).
