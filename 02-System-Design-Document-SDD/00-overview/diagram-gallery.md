# معرض الرسمات

Status: Draft    Owner: Backend lead    Version: 0.2
Updated: 2026-12-03 (أول إصدار: فهرس الرسمات، الألوان، واللي لسه مش في الـ SDD؛ وبعدها الكاميرا جوه صندوق الـ App في D1 وD2 وحد العناصر بقى 12)
PRD refs: كل الـ PRD (`01-Product-Requirements-Document-PRD`)

## إيه ده

صفحة واحدة فيها كل رسمة في الـ SDD ومكانها، عشان تلاقي اللي بتدور عليه من غير ما تفتح تسع ملفات.

**الرسمة عايشة في القسم اللي بتشرحه، ومفيش نسخة تانية منها هنا — بالقصد.** لو الصفحة دي كانت بتعرض نسخة من كل رسمة، كان أي تعديل هيتعمل مرتين وواحدة منهم هتتنسى، وده بالظبط اللي خلّى الرسمات القديمة تبقى قديمة. فالصفحة دي فهرس: بتقولك الرسمة فين وتوديك عليها.

## الرسمات (9)

| # | الرسمة | النوع | بتجاوب على إيه | الحجم | مكانها |
| :-- | :-- | :-- | :-- | :-- | :-- |
| D1 | System Context (C4 L1) | flowchart | مين بيستخدم النظام وإيه اللي بيكلمه من بره | 7 برّه الحدود + 3 جوه | [context.md](context.md) |
| D2 | Containers (C4 L2) | flowchart | الأجزاء الكبيرة جوه النظام، وربطها بالـ I1–I10 | 12 عنصر (الحد 12) | [overview.md](overview.md) |
| D3 | ERD | erDiagram | شكل الداتا وربط الجداول | 10 جداول، 11 علاقة | [erd.md](../02-data/erd.md) |
| D4 | Image → Result | sequence | مسار الصورة من التصوير لحد النتيجة | 6 lanes | [D4-image-to-result.md](../04-flows/D4-image-to-result.md) |
| D5 | Offline Sync | sequence | إيه اللي بيحصل لما الشبكة تقطع وترجع | 5 lanes | [D5-offline-sync.md](../04-flows/D5-offline-sync.md) |
| D6 | Telemetry | sequence | من الـ ESP32 node للداشبورد | 4 lanes | [D6-telemetry.md](../04-flows/D6-telemetry.md) |
| D7 | AI Agent | sequence | مسار سؤال الشات والـ disclaimer | 5 lanes | [D7-ai-agent.md](../04-flows/D7-ai-agent.md) |
| D8 | Sync Lifecycle | stateDiagram | الحالات الخمسة والانتقالات بينهم | 5 حالات، 9 انتقالات | [D8-sync-state-machine.md](../04-flows/D8-sync-state-machine.md) |
| D13 | Deployment | flowchart | إيه اللي بيشتغل فين | 7 عناصر | [deployment.md](../06-cross-cutting/deployment.md) |

الترقيم فيه فراغ (D9–D12) بالقصد: دول رسمات جوه الـ tracks ولسه مش مكتوبة، والسبب في آخر الصفحة.

## الألوان

| اللون | الكود | معناه |
| :-- | :-- | :-- |
| أزرق | `#DCEBFF` | Flutter: الـ App والـ Local DB والكاميرا (الكاميرا جوه الـ App) |
| أخضر | `#DDF3E1` | Backend: الـ Backend والـ Database والـ Object Store، والداتا في الـ ERD |
| برتقالي | `#FFE8CC` | AI: الـ AI Service والـ AI Agent |
| بنفسجي | `#EBDDF7` | Embedded: الـ ESP32 Node |
| رمادي | `#EEEEEE` | أشخاص وأنظمة خارجية |
| أحمر | `#FBE3E3` | حالة فشل (D8 بس) |

اللون مكتوب جوه الرسمة نفسها: الـ flowcharts بـ `classDef`، والـ sequence diagrams بـ `box` حوالين الـ lanes، والـ state diagram بـ `classDef`، والـ ERD بـ `themeVariables`. كلهم بنفس القيم اللي فوق، فأي رسمة جديدة تاخد نفس الستة.

## إزاي تعدّل رسمة

1. افتح ملفها من الجدول فوق — من GitHub أو من النسخة اللي عندك.
2. عدّل الكود اللي جوه الرسمة — اللي بين سطر البداية وسطر الإغلاق بتاعها. ده نص عادي، مش صورة.
3. اعمل commit. جيت هاب بيرسمها من جديد لوحده.

مفيش خطوة تصدير ومفيش ملف صورة بيتحدث. الصورة للسلايدات بتتصدّر من نفس الـ block وقت الحاجة.

## رسمات كانت موجودة كـ PNG ولسه مش في الـ SDD (7)

| الرسمة | هي إيه | ليه مش في الـ SDD |
| :-- | :-- | :-- |
| D3B — Class Diagram | نفس الجداول بشكل كلاسات UML | مكررة على D3: موديل واحد برسمتين بيتباعدوا مع الوقت، والـ ERD هو النسخة الوحيدة |
| UC — Use Case | الـ 5 use cases (UC-01..UC-05، وخمسهم ليهم مواصفات في `08-Use-Cases/use-case-specifications/`) | دي بتاعة الـ PRD: الكتالوج والمواصفات في `08-Use-Cases/`، والـ SDD مش بيرسم متطلبات |
| ACT — Detection Activity | مسار الصورة كـ activity بـ 9 actions و3 قرارات | نفس مسار D4 + D8 بالظبط |
| D9 — Flutter Layers | Presentation / Domain / Data + الـ sync queue | مش مكتوبة بقرار (في `../README.md`): ملك Flutter track |
| D10 — AI Pipeline | dataset → training → evaluation → weights → inference | ملك AI track، ومعلقة على OQ-4 |
| D11 — Firmware Cycle | wake → read → POST → sleep | ملك Embedded track، ومعلقة على OQ-6 |
| D12 — Backend Components | routers / services / repositories + الـ worker | ملك Backend track |

D9–D12 مش متروكين نسيان: كل واحد فيهم بيترسمه صاحب الـ track بعد ما الـ contracts تستقر. لما يتكتبوا، مكانهم في جدول الرسمات فوق.

## قواعد الرسم

- سهم متصل = Confirmed في الـ PRD أو Resolved بقرار. سهم متقطع = TBD.
- كل رسمة أقل من 25 عنصر، والـ containers في الرسمة الواحدة 12 كحد أقصى (D2 هو اللي بيوصلهم، والسبب في `../06-cross-cutting/deployment.md`). الـ sequence diagram بين 5 و7 lanes.
- تحت كل رسمة سطر **Legend** بيشرح الألوان والأسهم.
- الأسماء زي ما هي في «الأسماء الثابتة» في `../README.md`.
