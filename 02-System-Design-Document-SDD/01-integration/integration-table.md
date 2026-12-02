# Integration Table (I1-I10)
Status: Draft    Owner: Backend lead + ممثل كل track    Version: 0.1
PRD refs: `01-Product-Overview/system-flow.md`, FR-CAM-03, FR-MON-01..05, CAP-AI-01..05, FR-AGT-01..05, FR-REP-01..05

## الغرض

ده الجدول اللي بيحدد مين بيكلم مين وبإيه. كل سهم بيعدي حدود track في D2 ليه ID هنا وowner واحد. ماتتحولش حاجة لـ Confirmed غير لو الـ PRD أكدها.

## الجدول

| ID | From | To | Protocol | Payload | Owner | Status | PRD refs | Contract |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| I1 | App (Sync Queue) | Backend (Image Ingestion API) | REST/HTTPS | صورة + GPS + timestamp + client UUID | Flutter | Confirmed (موبايل). الدرون: TBD (I7) | FR-CAM-01..03, FR-SYNC-04, NFR-REL-02 | [I1](contracts/I1-image-ingestion.md) |
| I2 | Backend | App | REST polling (قرار 2026-12-01) | الحالة + النتيجة + map markers + آخر sensor readings | Backend | Confirmed (المحتوى) / Resolved (التوصيل: polling) | FR-MON-04, FR-MAP-02, CAP-AI-04, FR-SYNC-03 | [I2](contracts/I2-results-delivery.md) |
| I3 | ESP32 Node | Backend (Telemetry API) | HTTP REST POST كل 5 لـ 15 دقيقة (قرار 2026-12-01) | temperature, humidity, soil moisture (+ اختياري) | Embedded | Resolved (OQ-3، OQ-6) | CAP-IOT-01/02/05, FR-MON-01/05 | [I3](contracts/I3-telemetry.md) |
| I4 | Backend (worker) | AI Service | داخلي (TBD) | صورة ← label + confidence + bbox | AI | Confirmed (الموديل TBD) | CAP-AI-01..03, CAP-AI-05 | [I4](contracts/I4-ai-inference.md) |
| I5 | Backend | AI Agent | داخلي (TBD) | سؤال + سياق المزرعة ← رد + disclaimer | AI | Confirmed | FR-AGT-01..05, NFR-SAFE-01/02 | [I5](contracts/I5-ai-agent.md) |
| I6 | Field Camera (كاميرا الموبايل، الأساسية) | Backend (عن طريق App، نفس I1) | REST/HTTPS | صور + location لحظة الالتقاط | Flutter + Backend | Resolved (OQ-1) | OQ-1, FR-MON-03 | [I6](contracts/I6-field-camera.md) |
| I7 | Drone image files | App أو Backend | TBD | صور (+ GPS خاص بالدرون من EXIF أو telemetry log، مش GPS الموبايل) | Backend / Flutter | TBD | OQ-2, FR-CAM-01 | لا يوجد (TBD) |
| I8 | App | Map Provider | `flutter_map` + OpenStreetMap tiles (قرار 2026-12-01) | map tiles | Flutter | Resolved (OQ-7) | OQ-7, FR-MAP-01 | ADR-007 (مفيش contract: tiles من خارج النظام) |
| I9 | App | Backend | REST/HTTPS | auth (بما فيها password reset), farms/fields, members, missions, history, analytics, chat, sensors (pairing وتعديل/إلغاء الـ nodes) | Backend | Confirmed | FR-FRM-*, FR-MSN-*, FR-HIST-*, FR-ANL-*, FR-SETT-*, FR-AGT-* | [I9](contracts/I9-core-api.md) |
| I10 | Backend | App (Reports) | REST (ملف) | PDF | Backend | Confirmed | FR-REP-01..05 | [I10](contracts/I10-reports.md) |

## اللي اتحسم في 2026-12-01 واللي لسه مقترح

| ID | الحالة | في أنهي ADR |
| :-- | :-- | :-- |
| I3 | اتحسم: HTTP REST POST كل 5 لـ 15 دقيقة، من غير MQTT | ADR-006 |
| I6 | اتحسم: كاميرا الموبايل الأساسية، المسار App ← Backend ← App | ADR-008 |
| I7 | **لسه TBD.** الدرون محتاج مصدر GPS خاص بيه. لو الدرون هيبعت للـ Backend مباشرة، I7 يتفصل | ADR-008 |
| I8 | اتحسم: `flutter_map` مع OpenStreetMap | ADR-007 |

## قواعد الـ Contract (من الـ playbook)

1. كل contract له owner واحد.
2. فيه JSON example للنجاح وللأخطاء.
3. فيه version (حالياً 0.1.0 لكلهم).
4. أي تغيير يعدي على الـ consumer قبل الدمج.
5. الـ Status مبيبقاش Confirmed إلا لو الـ PRD أكّده. اللي مصطفى حسمه في 2026-12-01 بيتكتب Resolved (مش Confirmed)، والـ ADRs لسه Proposed.

## توقيع الـ tracks (المرحلة 2)

شرط الانتهاء: كل track يوقّع على الـ I اللي بتخصه. لسه ماحدش وقّع.

| Track | الـ I اللي بتخصه | التوقيع |
| :-- | :-- | :-- |
| Flutter | I1, I2, I7, I8, I9, I10 | لسه |
| Backend | I1, I2, I3, I4, I5, I7, I9, I10 | لسه |
| AI | I4, I5 | لسه |
| Embedded | I3, I6 | لسه |

## الـ TBDs المفتوحة

I7 (الدرون)، والـ protocol الداخلي لـ I4 وI5. فترة الـ polling لنتيجة الـ detection، وعتبة offline للـ ESP32 Node.

## الـ ADRs المرتبطة

ADR-001..009.
