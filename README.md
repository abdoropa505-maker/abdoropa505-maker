## Selected work

- **A task port went to whoever asked** ([#5900](https://github.com/tiann/iDroid/pull/5900), v0.15.0): a task port is the process, and it was handed out for any pid to any caller. It answers only for the caller's own task now, or for uid 0.
- **One app could write into another app's bundle** ([#5895](https://github.com/tiann/iDroid/pull/5895), v0.15.0): the path policy protected a Data container but not a bundle. A bundle is protected the same way now.
- **A malformed image killed the process** ([#5723](https://github.com/tiann/iDroid/pull/5723), v0.15.0): the segment range check never ran for thin images, so a segment past the end of the file ended in SIGBUS. It compares against the file's own size now.

Ten fixes in all, each with the release it shipped in: [work.md](work.md)

Available for work

I fix bugs and ship features in Android/Java projects.
If there's an issue that's been open too long, I'll take a look.

- Java · Android
- Python
- Fixes come with tests

Learning in the open: GDScript · Godot 4

Open an issue in any of my repos and I'll reply.

---

## من أنا

مطوّر. بشتغل على إصلاحات وأدوات صغيرة في مشاريع مفتوحة المصدر في أندرويد وجافا: أفهم المشكلة، أقيسها، وأصلّحها في تغيير واحد صغير معاه اختبار.

## مساهمات مدموجة

١٢٣ طلب دمج مدموج — ٩١ في مشاريع ناس تانية، و٣٢ في مستودعاتي:

- [tiann/iDroid](https://github.com/tiann/iDroid): ٨٨
- [MEXO-web/nawah](https://github.com/MEXO-web/nawah): ٣
- مستودعاتي: ٣٢

كلهم معاهم اختبار لما ينفع.

سبع إصلاحات أخرى في iDroid، كلهم نزلوا في إصدار:

| # | الوصف |
|---:|---|
| [#6073](https://github.com/tiann/iDroid/pull/6073) | kernel: نداءات Mach كانت بتعمل على task غلط لما يكون المنفذ مش task port — v0.15.0 |
| [#5845](https://github.com/tiann/iDroid/pull/5845) | kernel: `O_NOFOLLOW_ANY` كان بيضيع في الطريق، فالـopen كان بيتابع symlink في نص المسار — v0.15.0 |
| [#5896](https://github.com/tiann/iDroid/pull/5896) | kernel: أي تطبيق كان يفتح القرص الخام `/dev/disk0s1` — بقى يرد زي ما العقدة بتقول — v0.15.0 |
| [#5575](https://github.com/tiann/iDroid/pull/5575) | kernel: `task_info` كان بيعدّ صفحات مش بتاعة التطبيق في `phys_footprint` — v0.15.0 |
| [#6140](https://github.com/tiann/iDroid/pull/6140) | guest/camera: وقف التسجيل كان ممكن يعلّق على طابور هو نفسه شغال عليه — v0.15.0 |
| [#5609](https://github.com/tiann/iDroid/pull/5609) | panel: شريط الحالة كان بيقعد تحت الكاميرا في بعض الأجهزة — v0.14.0 |
| [#4715](https://github.com/tiann/iDroid/pull/4715) | kernel/kevent: socket كان ممكن يبطل يبلّغ عن الجاهزية — v0.14.0 |

## أدوات

Android · Java · C++ · Python · Git · Linux

بتعلّم: GDScript · Godot 4

## Work with me

**What I do**
- Find and fix bugs in Android/Java and C, in code I did not write.
- Systems-level work: the kernel side of iDroid — Mach ports, sandbox paths, file descriptors, the GPU present path.
- Small Python tools.

**What I don't do**
- Front-end and web design.
- Godot games. I am learning it, not selling it.
- Anything I cannot test. I will say that before I start, not after.

**Reaching me**
abdoropa505@gmail.com
