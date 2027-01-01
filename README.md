## Selected work

- **A task port went to whoever asked** ([#5900](https://github.com/tiann/iDroid/pull/5900), v0.15.0): a task port is the process, and it was handed out for any pid to any caller. It answers only for the caller's own task now, or for uid 0.
- **One app could write into another app's bundle** ([#5895](https://github.com/tiann/iDroid/pull/5895), v0.15.0): the path policy protected a Data container but not a bundle. A bundle is protected the same way now.
- **A malformed image killed the process** ([#5723](https://github.com/tiann/iDroid/pull/5723), v0.15.0): the segment range check never ran for thin images, so a segment past the end of the file ended in SIGBUS. It compares against the file's own size now.

Ten fixes in all, each with the release it shipped in: [work.md](work.md)

Available for work

I fix bugs and ship features in Android/Java and Godot projects.
If there's an issue that's been open too long, I'll take a look.

- Java · Android
- GDScript · Godot 4
- Python
- Fixes come with tests

Open an issue in any of my repos and I'll reply.

---

Developer. Small, focused fixes and tools in open-source projects: Android/Java and Godot, each change with a test and a measured number.

## من أنا

مطوّر. بشتغل على إصلاحات وأدوات صغيرة في مشاريع مفتوحة المصدر في أندرويد وجافا وأدوات Godot: أفهم المشكلة، أقيسها، وأصلّحها في تغيير واحد صغير معاه اختبار.

## مساهمات مدموجة

١١٠ طلب دمج مدموج في مشاريع مفتوحة المصدر:

- [tiann/iDroid](https://github.com/tiann/iDroid): ٨٠
- [MEXO-web/nawah](https://github.com/MEXO-web/nawah): ٣
- مستودعاتي: ٢٧

كلهم إصلاحات صغيرة.

أحدث ٢٠ طلب دمج في iDroid (مختارين، مش القائمة كلها):

| # | الوصف |
|---:|---|
| [#6172](https://github.com/tiann/iDroid/pull/6172) | panel: ينسى علامة «اتعمل، لسه ما اتحفظش» لمستند اتمسح — مدموج 31/12/2026 |
| [#6158](https://github.com/tiann/iDroid/pull/6158) | panel: يطلب الصلاحيتين لما يشارك ملف مع الضيف — مدموج 31/12/2026 |
| [#6156](https://github.com/tiann/iDroid/pull/6156) | panel: يعرض الحجم بالوحدة التالية لما الأصغر يقرأ 1000 — مدموج 31/12/2026 |
| [#6141](https://github.com/tiann/iDroid/pull/6141) | guest/audio: مايكتبش نبضة haptic على descriptor ثريد تاني قفله — مدموج 31/12/2026 |
| [#6155](https://github.com/tiann/iDroid/pull/6155) | translations: يكمل الترجمة التركية — مدموج 31/12/2026 |
| [#6154](https://github.com/tiann/iDroid/pull/6154) | translations: السبع سلاسل اللي أضافتهم آخر ميزتين — مدموج 31/12/2026 |
| [#6114](https://github.com/tiann/iDroid/pull/6114) | app/camera: يكتب handshake البث من ثريد المُرسل — مدموج 31/12/2026 |
| [#6102](https://github.com/tiann/iDroid/pull/6102) | Bengali: يكمل ترجمة البنغالية (131 سلسلة) — مدموج 31/12/2026 |
| [#6101](https://github.com/tiann/iDroid/pull/6101) | Hindi: يكمل ترجمة الهندية (131 سلسلة) — مدموج 31/12/2026 |
| [#6095](https://github.com/tiann/iDroid/pull/6095) | Spanish: يترجم آخر موجة مزايا للإسبانية (198 سلسلة) — مدموج 31/12/2026 |
| [#6091](https://github.com/tiann/iDroid/pull/6091) | French: يترجم آخر موجة مزايا للفرنسية (164 سلسلة) — مدموج 31/12/2026 |
| [#6090](https://github.com/tiann/iDroid/pull/6090) | translations: يترجم آخر موجة مزايا للألمانية — مدموج 31/12/2026 |
| [#6097](https://github.com/tiann/iDroid/pull/6097) | Thai: يكمل ترجمة التايلاندية (131 سلسلة) — مدموج 31/12/2026 |
| [#6079](https://github.com/tiann/iDroid/pull/6079) | translations: يكمل الترجمة العربية — مدموج 31/12/2026 |
| [#6142](https://github.com/tiann/iDroid/pull/6142) | guest/dns: مايموتش على مستمِع DNS-SD فاضي — مدموج 31/12/2026 |
| [#6140](https://github.com/tiann/iDroid/pull/6140) | guest/camera: مايفرّغش طابور الإنكودر وهو محجوب عليه — مدموج 31/12/2026 |
| [#6111](https://github.com/tiann/iDroid/pull/6111) | app/kernel: حقل process متطاير وذيل log مايحسبش طوله غلط — مدموج 31/12/2026 |
| [#6161](https://github.com/tiann/iDroid/pull/6161) | tests: يبعت الـpid لـtask_port_name بعد #5900 — مدموج 31/12/2026 |
| [#5900](https://github.com/tiann/iDroid/pull/5900) | kernel: يعطي منفذ المهمة للمهمة نفسها أو لـuid 0 فقط — مدموج 31/12/2026 |
| [#6121](https://github.com/tiann/iDroid/pull/6121) | Filipino: يكمل ترجمة الفلبينية (131 سلسلة) — مدموج 31/12/2026 |

## أدوات

Android · Java · Godot 4 · C++ · Python · Git · Linux
