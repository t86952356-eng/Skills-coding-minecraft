# دليل المهارات — Skills-coding-minecraft

هذا المستودع مرشد للذكاء الاصطناعي: يحتوي **29 مهارة** جاهزة للاستخدام على z.ai، مجمعة في ثلاث مجموعات. عند استلام رابط هذا المستودع، اقرأ هذا الدليل أولاً، حدد المهارة المناسبة لمهمتك، ثم افتح مجلدها واقرأ ملف `SKILL.md` واتبع ما فيه.

## كيف تستخدم أي مهارة

1. افتح مجلد المهارة من الجدول أدناه.
2. اقرأ `SKILL.md` بالكامل — هو نقطة الدخول وقواعد العمل.
3. بعض المهارات تحوي مجلدات مساندة تُقرأ عند الحاجة فقط:
   - `references/` مراجع تفصيلية (يحيل إليها SKILL.md)
   - `prompts/` و`templates/` قوالب جاهزة للوكيل
   - `scripts/` سكربتات قابلة للتشغيل (تحقق، بناء، مسح)

الوصول من z.ai يكون بقراءة الملفات مباشرة من المستودع؛ كل مهارة مكتفية ذاتياً في مجلدها.

---

## المجموعة 1: مهارات منهجية عمل عامة — `superpowers/` (15 مهارة)

نقطة البداية العامة: `superpowers/using-superpowers/SKILL.md` — تُقرأ أول أي محادثة عمل وتحدد كيفية اختيار بقية المهارات.

| المهارة | وظيفتها |
|---|---|
| `using-superpowers` | قاعدة الاستدعاء: كيف يبحث الـAI عن مهارة مناسبة ويستخدمها قبل أي رد أو فعل |
| `brainstorming` | قبل أي عمل إبداعي أو ميزة جديدة: طرح أسئلة لاستخراج المتطلبات الحقيقية والموافقة على التصميم قبل البناء |
| `writing-plans` | تحويل تصميم موافق عليه إلى خطة تنفيذ مفصلة خطوة بخطوة قابلة للتفويض |
| `executing-plans` | تنفيذ خطة مباشرة مهمةً بعد مهمة (بدون وكلاء فرعيين) مع اختبار ومراجعة لكل مهمة |
| `subagent-driven-development` | تنفيذ الخطط عبر إرسال مهام لوكلاء منفذين ومراجعين مع حلقة تصحيح |
| `dispatching-parallel-agents` | تقسيم العمل المستقل إلى مهام موزعة تعمل بالتوازي |
| `test-driven-development` | انضباط الكتابة بالاختبار أولاً: أحمر ← أخضر ← إعادة هيكلة |
| `systematic-debugging` | منهجية تتبع جذور الأخطاء خطوة خطوة بدل التخمين والحلول العشوائية |
| `verification-before-completion` | التحقق الفعلي بالأدلة قبل الادعاء بإتمام أي مهمة |
| `requesting-code-review` | طلب مراجعة الكود من وكيل مراجع بقالب جاهز قبل إنهاء أي تغيير |
| `receiving-code-review` | كيفية قراءة ملاحظات المراجعة والرد عليها ومعالجتها بلا دفاعية |
| `finishing-a-development-branch` | إنهاء فرع العمل بشكل صحيح: دمج أو إبقاء أو حذف مع تنظيف العمل |
| `using-git-worktrees` | عزل الأعمال الخطرة أو المتوازية في worktrees منفصلة لحماية الفرع الأساسي |
| `writing-skills` | كتابة مهارات جديدة وتحسين المهارات الموجودة بمعايير عالية |
| `diagnosing-superpowers` | تشخيص ما أخطأ في جلسة سابقة قادتها هذه المهارات (جمع الأدلة وتحليلها) |

**سير العمل النموذجي:** brainstorming ← writing-plans ← subagent-driven-development أو executing-plans (مع test-driven-development) ← verification-before-completion ← requesting-code-review ← finishing-a-development-branch

---

## المجموعة 2: مهارات ماينكرافت — `minecraft/` (13 مهارة)

تدعم Minecraft 26.x مع أمثلة 1.21.x و Forge 1.20.1. اذكر دائماً نسخة اللعبة والمحمل (loader) في طلبك.

| المهارة | وظيفتها |
|---|---|
| `minecraft-modding` | تطوير مودات Java لمحملات NeoForge وFabric وForge 1.20.1 |
| `minecraft-plugin-dev` | برمجة إضافات الخوادم: Paper وBukkit وSpigot |
| `minecraft-datapack` | إنشاء وتحرير حزم البيانات الفانيلا: دوال ووصفات وغنائم وإنجازات وpack.mcmeta |
| `minecraft-commands-scripting` | أوامر اللعبة ولوحات النتائج وNBT وسكربتات RCON وملفات .mcfunction |
| `minecraft-multiloader` | مشاريع Architectury التي تستهدف NeoForge وFabric من قاعدة كود واحدة |
| `minecraft-testing` | اختبارات JUnit وMockBukkit وGameTests لمشاريع ماينكرافت |
| `minecraft-ci-release` | أتمتة GitHub Actions والنشر على Modrinth وCurseForge |
| `minecraft-world-generation` | توليد العوالم المخصص: أحياء (biomes) وأبعاد وهياكل وميزات |
| `minecraft-resource-pack` | حزم الموارد: خامات وموديلات وأصوات وخطوط وشيدرات |
| `minecraft-imagegen` | توليد فن الحزم والمفاهيم والصور المصغرة وواجهات وهمية (يحتاج أداة توليد صور) |
| `minecraft-server-admin` | إدارة الخوادم: استضافة وضبط ونسخ احتياطي وبروكسيات وتشغيل |
| `minecraft-worldedit-ops` | عمليات WorldEdit الآمنة: تحديدات وschematics وفُرَش |
| `minecraft-essentials-ops` | إعداد EssentialsX: صلاحيات وإشراف واقتصاد داخل اللعبة |

كل مهارة تحوي مدققات (validators) تفحص بنية الملفات والأخطاء الشائعة ضمن مجلد `scripts/`.

---

## المجموعة 3: قياس أداء ++C — `google-benchmark/` (مهارة واحدة)

| المهارة | وظيفتها |
|---|---|
| `google-benchmark` | كتابة وتشغيل وتحليل microbenchmarks لـC++ بمكتبة Google Benchmark: تسجيل المقاييس، fixtures، الوسائط، تعدد الخيوط، منع تحسين المترجم، مقارنة النتائج إحصائياً |

مرجعها الكامل في `google-benchmark/references/user_guide.md` (1800 سطر من التوثيق الرسمي) مع مراجع تقليل التباين وأدوات المقارنة وربط Python.

**متى تستخدم:** عندما تكون المهمة قياس أو مقارنة سرعة كود C++. المكتبة تُستخدم مع C++11 وتحتاج C++17 للبناء.

---

## المسار الأهم: تطوير مودات ماينكرافت 1.21.1 وأحدث (NeoForge / Fabric — Java)

عندما تكون المهمة تطوير مود ماينكرافت بإصدار 1.21.1 أو أحدث على محمل NeoForge أو Fabric واللغة الأساسية Java، هذا هو ترتيب المهارات حسب الأولوية:

### 1. المهارة الأساسية (ابدأ بها دائماً)

| المهارة | لماذا |
|---|---|
| `minecraft/minecraft-modding` | المهارة الأم لأي كود Java في المود: تسجيلات (registries)، أحداث (events)، شبكة (networking)، datagen، وواجهات المحملات. تدعم 1.21.x بـJava 21 عبر Gradle + ModDevGradle (NeoForge) أو Fabric Loom (Fabric)، و26.x بـJava 25 |

**قبل كتابة أي سطر كود:** تؤكد المهارة نفسها على قراءة `gradle.properties` و`build.gradle` لتحديد المحمل والنسخة الفعلية للمشروع — لا تفترض النسخة من كلام المستخدم وحده.

### 2. مهارات المرافقة حسب طبيعة المهمة

| إذا كانت المهمة تتضمن... | استخدم |
|---|---|
| قاعدة كود واحدة تُبنى لـNeoForge وFabric معاً (Architectury) | `minecraft-multiloader` |
| اختبارات للـمود (JUnit أو GameTests لـNeoForge/Fabric) | `minecraft-testing` |
| نشر المود على Modrinth/CurseForge أو إعداد GitHub Actions | `minecraft-ci-release` |
| محتوى data-driven: وصفات، غنائم، إنجازات، tags | `minecraft-datapack` |
| أوامر مخصصة، scoreboard، NBT، ملفات `.mcfunction` | `minecraft-commands-scripting` |
| خامات (textures)، موديلات، أصوات، شيدرات للمود | `minecraft-resource-pack` |
| أبعاد أو biomes أو هياكل عوالم مخصصة | `minecraft-world-generation` |
| صور المود (شعار، صور Modrinth/CurseForge) | `minecraft-imagegen` (يحتاج أداة توليد صور) |

### 3. المهارات المنهجية المرافقة (من `superpowers/`)

المود مشروع برمجي كامل، فاقرن مهارة المحتوى بهذه المنهجية:

**سير العمل الموصى به لمهمة مود:**
1. `brainstorming` — استخراج المتطلبات: أي محمل؟ أي نسخة؟ ماذا يفعل المود بالضبط؟
2. `writing-plans` — خطة تنفيذ مفصلة (ملفات، تسجيلات، أحداث، اختبارات)
3. `minecraft-modding` + `test-driven-development` — الكود نفسه باختبار أولاً
4. `minecraft-testing` — اختبارات JUnit/GameTests عند الحاجة للتحقق داخل اللعبة
5. `verification-before-completion` — التحقق بالأدلة (بناء ناجح، اختبارات خضراء، مدقق المجلد `scripts/`)
6. `requesting-code-review` ثم `finishing-a-development-branch` — مراجعة ثم إنهاء صحيح للفرع
7. `minecraft-ci-release` — عند النشر

**عند ظهور خطأ في المود** (crash أو سلوك غريب): `systematic-debugging` أولاً قبل أي محاولة إصلاح، ومهارة `minecraft-modding` توفر أوامر البناء والتشغيل والاختبار وأنماط الكود الصحيحة لكل محمل تفيد في تحديد مصدر المشكلة.

---

## المسار الأهم: تطوير تطبيقات APK (أندرويد)

لا توجد في هذا المستودع مهارة مخصصة لأندرويد (Gradle/Android SDK/Kotlin) — القيمة هنا من **المهارات المنهجية العامة** التي تضبط جودة تطوير التطبيق من الفكرة حتى الإصدار:

### سير العمل الموصى به لمهمة تطبيق APK

| المرحلة | المهارة | الفائدة لتطبيق أندرويد |
|---|---|---|
| تحليل الفكرة | `brainstorming` | استخراج الشاشات، تدفق المستخدم (user flow)، والصلاحيات المطلوبة قبل البدء |
| التخطيط | `writing-plans` | خطة مفصلة: الشاشات، طبقة البيانات (Room)، الشبكة (Retrofit)، والواجهة (Compose/XML) |
| التنفيذ | `executing-plans` أو `subagent-driven-development` | تنفيذ مهمة مهمة مع اختبار ومراجعة لكل مهمة |
| الكود | `test-driven-development` | اختبارات JUnit للـViewModel والـrepository قبل التنفيذ |
| الأخطاء | `systematic-debugging` | تتبع جذور الأعطال (crash أو ANR) بدل التخمين |
| قبل التسليم | `verification-before-completion` | التحقق: هل يُبنى الـAPK فعلاً؟ هل الاختبارات تمر؟ |
| المراجعة | `requesting-code-review` ← `receiving-code-review` | مراجعة الكود قبل دمج الفرع |
| إنهاء الفرع | `finishing-a-development-branch` | دمج أو حفظ الفرع بشكل صحيح |

### مهارات مساندة حسب الحالة

| الحالة | المهارة |
|---|---|
| تعديلات خطرة أو تجربة مكتبة جديدة (refactor كبير) | `using-git-worktrees` — عزل العمل بعيداً عن الفرع الأساسي |
| وحدات مستقلة تعمل بالتوازي (واجهة + بيانات + شبكة) | `dispatching-parallel-agents` |
| التطبيق يحوي كود native بـC++ (NDK/JNI) وتريد قياس أدائه | `google-benchmark` |

**القاعدة العامة:** مهام تطوير المود ← ابدأ بـ`minecraft-modding` + مهارة محتوى ماينكرافت حسب الحاجة؛ مهام تطوير التطبيق ← ابدأ بسلسلة `superpowers` المنهجية أعلاه. وفي الحالتين: `using-superpowers` هي البوابة التي تحدد أي مهارة تنطبق قبل أي رد.

---

## ملاحظات

- كل مجموعة تحتفظ بملف `LICENSE` خاص بها (MIT للمجموعتين الأوليين والثانية، Apache 2.0 للثالثة) — احترم شروطها عند إعادة النشر.
- هذا المستودع نسخ مخففة مهيأة لـ z.ai: حذف منها الاختبارات وقوالب تثبيت المنصات الأخرى وسكربتات النشر، وبقيت ملفات المحتوى الوظيفية كاملة.
