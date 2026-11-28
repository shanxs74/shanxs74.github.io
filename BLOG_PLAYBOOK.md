# BLOG_PLAYBOOK — دليل تشغيل مدونة 0xShanXs

> **الموقع:** https://shanxs74.github.io · **الريبو:** `shanxs74/shanxs74.github.io`
> **التقنية:** Astro 5 + قالب Fuwari + GitHub Pages (الـ Deploy تلقائي عن طريق GitHub Actions)
> **آخر مراجعة:** 2026-11-28

هذا الدليل موجّه لشخص مبتدئ في Astro و Git. الأوامر ورسائل الخطأ المذكورة هنا **جُرِّبت فعلياً** على نسخة من المشروع. هذا الدليل يصف الحالة الحالية للمشروع، بما فيها تغييرات Phase 2 المنفَّذة محلياً.

---

## 0. خريطة سريعة: أريد أن أفعل ...

| أريد أن ... | أين / ما الأمر |
| --- | --- |
| أكتب Writeup جديد | فولدر جديد داخل `src/content/posts/` (القسم 2) |
| أغيّر اسم المدونة أو الـ bio أو الروابط أو البانر | `src/config.ts` |
| أغيّر صورة البانر أو الأفاتار | ضع الصورة في `src/assets/images/` ثم عدّل المسار في `src/config.ts` |
| أعدّل صفحة About | `src/content/spec/about.md` |
| أعاين الموقع على جهازي | `pnpm dev` ثم افتح http://localhost:4321 |
| أتأكد أن الـ Build سيمر على GitHub | `pnpm build` |
| أنشر | `git add .` ثم `git commit -m "..."` ثم `git push` |
| أضيف قسماً جديداً | القسم 3.5 |
| أفهم خطأً ظهر | القسم 4 |

---

## 1. هيكلة المشروع (Project Structure Overview)

```text
shanxs74.github.io/
├── .github/workflows/deploy.yml   ← Build + Deploy تلقائي على GitHub Pages عند كل Push على main
├── public/                        ← ملفات ثابتة تُنسخ كما هي (favicon وغيرها)
├── scripts/new-post.js            ← السكريبت الذي يشغّله الأمر pnpm new-post
├── src/
│   ├── assets/images/             ← صور الموقع (البانر والأفاتار)
│   ├── components/                ← Components: قطع واجهة صغيرة قابلة لإعادة الاستخدام
│   │   └── misc/HakiEffect.astro  ← تأثير الشرارات والبرق الخفيف في الخلفية
│   ├── content/
│   │   ├── config.ts              ← Schema: قواعد الـ Frontmatter (الحقول المسموحة ونوع كل حقل)
│   │   ├── posts/                 ← هنا كل الـ Writeups
│   │   └── spec/about.md          ← صفحة About
│   ├── layouts/                   ← Layout: القالب الأساسي للصفحات (الشريط العلوي، الشبكة، الخلفية)
│   ├── pages/                     ← Routes: كل ملف هنا يتحول إلى صفحة في الموقع
│   ├── styles/variables.styl      ← ألوان الثيم (Crimson / Obsidian / Gold)
│   ├── constants/constants.ts     ← الثيم الافتراضي (DARK_MODE)
│   ├── utils/                     ← دوال مساعدة (ترتيب المقالات، حساب الأقسام والـ Tags)
│   └── config.ts                  ← إعدادات الموقع: العنوان، البانر، الروابط الاجتماعية، لون الثيم
├── astro.config.mjs               ← إعدادات Astro، ومنها رابط الموقع site
├── package.json                   ← الأوامر (scripts) والمكتبات
├── pnpm-lock.yaml                 ← يثبّت إصدارات المكتبات (لا تعدّله يدوياً)
└── dist/ , node_modules/ , .astro/ ← تُولَّد تلقائياً ولا تُرفع إلى Git (مذكورة في .gitignore)
```

### أهم الملفات وما وظيفة كل منها

| الملف / الفولدر | الوظيفة | متى تعدّله؟ |
| --- | --- | --- |
| `src/content/posts/` | كل المقالات بصيغة Markdown (لغة كتابة بعلامات بسيطة مثل `##` للعناوين) | كل مرة تنشر |
| `src/content/config.ts` | Schema بـ `z.enum` يتحقق من قيم `category` المعتمدة أثناء الـ Build | عند إضافة أو تعديل قسم |
| `src/config.ts` | عنوان الموقع، الوصف، البانر، بيانات البروفايل، روابط الـ Navbar | عند تغيير الهوية |
| `src/pages/` | مسارات الموقع: الرئيسية، About، Archive، صفحة المقال، RSS | نادراً |
| `.github/workflows/deploy.yml` | الـ Workflow الذي يبني الموقع ويرفعه على GitHub Pages | نادراً جداً |
| `astro.config.mjs` | رابط الموقع `site` وإعدادات Markdown والإضافات | نادراً |

### ملفات موروثة من قالب Fuwari

الفولدر `docs/` (ترجمات README) و`CONTRIBUTING.md` و`vercel.json` و`.github/ISSUE_TEMPLATE/` و`.github/pull_request_template.md` موروثة من القالب الأصلي ولا تؤثر على موقعك. هذه ملفات موروثة؛ راجع استخدامها قبل حذف أي منها.

---

## 2. دليل نشر Writeup جديد خطوة بخطوة (Publishing Workflow)

### 2.1 التجهيز لمرة واحدة فقط

المتطلبات: Node.js 22 أو أحدث، و pnpm 9، و Git.

```bash
npm i -g pnpm                      # تثبيت pnpm مرة واحدة
git clone https://github.com/shanxs74/shanxs74.github.io.git
cd shanxs74.github.io
pnpm install                       # تنزيل المكتبات
```

> **لماذا pnpm وليس npm؟** المشروع مضبوط على pnpm. لو كتبت `npm install` ستظهر رسالة تقول: `Use "pnpm install" for installation in this project.`

### 2.2 قبل كل جلسة كتابة

```bash
git pull
```

**Pull** يجلب آخر نسخة من GitHub. هذا مهم لأنك قد تعدّل ملفات من موقع GitHub نفسه (حدث هذا فعلاً في هذا الريبو)، وإن لم تعمل `git pull` سيرفض GitHub الـ Push لاحقاً.

### 2.3 أين أضع الملفات والصور (Assets / Images)؟

أنشئ **فولدراً لكل Writeup** يحتوي ملف `index.md` وصوره بجانبه:

```text
src/content/posts/
└── soc/                          ← فولدر لتنظيم الملفات فقط (ليس هو الـ category)
    └── alert-triage-lab/         ← فولدر الـ Writeup، واسمه هو الـ Slug
        ├── index.md              ← المقال
        ├── cover.png             ← صورة الغلاف (اختياري)
        └── 01-failed-logons.png  ← صور الشرح
```

- **Slug** هو الجزء الأخير من رابط المقال. الفولدر أعلاه يعطي الرابط `/posts/soc/alert-triage-lab/`.
- أسماء الفولدرات والملفات: حروف إنجليزية صغيرة وشرطات `-` بدون مسافات. جُرِّب: الملف `My Lab 01.md` يتحول إلى الرابط `my-lab-01`، والاسم `Lab_02-Final.md` يتحول إلى `lab_02-final`.
- الصور تُكتب في المقال بمسار نسبي: `![وصف الصورة](./01-failed-logons.png)`.
- **انتبه لحالة الحروف:** Linux (وهو ما تعمل عليه GitHub Actions) يفرّق بين `Images` و `images` و `Shot.png` و `shot.png`، بينما Windows لا يفرّق. قد ينجح الـ Build على جهازك ويفشل على GitHub إن اختلفت حالة الحروف. اكتب أسماء الصور بحروف صغيرة دائماً.
- يمكنك إنشاء ملف سريع بالأمر `pnpm new-post soc/my-lab`، لكنه ينشئ ملف `.md` واحداً (بدون فولدر) ويضع `title: soc/my-lab`، أي اسم الملف بمساره، فعدّل العنوان يدوياً. للمقالات التي فيها صور استخدم أسلوب الفولدر.

### 2.4 قالب الـ Frontmatter الجاهز للنسخ

**Frontmatter** هو البيانات التعريفية في أول المقال بين سطري `---` (العنوان والتاريخ والقسم والـ Tags). انسخ هذا القالب في أول كل `index.md`:

````md
---
title: "SOC Lab: Alert Triage with Splunk"   # لو في العنوان نقطتان : فلا بد من علامات الاقتباس
published: 2026-11-28                         # بصيغة YYYY-MM-DD
updated: 2026-12-02                           # اختياري: احذف السطر لو لا تحتاجه
description: "One or two sentences shown on the post card and in link previews."
image: ""                                     # اختياري: "./cover.png" (الصورة بجانب index.md) أو "" لو لا توجد
tags: [SOC, SIEM, Splunk]
category: "SOC & Blue Team Labs"              # انسخه بالحرف من جدول الأقسام (القسم 3)
draft: false                                  # true = مسودة، لا تظهر على الموقع
lang: ""                                      # اتركه فارغاً (لغة الموقع en)
---
````

| الحقل | إلزامي؟ | الصيغة | ملاحظات |
| --- | :---: | --- | --- |
| `title` | نعم | نص | ضعه بين `"..."` لو فيه `:` |
| `published` | نعم | `YYYY-MM-DD` | لا تكتب `20/11/2026` (سيفشل الـ Build) |
| `updated` | لا | `YYYY-MM-DD` | تاريخ آخر تعديل |
| `description` | لا (يُفضَّل) | نص | يظهر في كارت المقال وفي معاينة الرابط عند مشاركته |
| `image` | لا | `"./cover.png"` أو `""` | مسار نسبي لفولدر المقال |
| `tags` | لا | `[A, B, C]` | بين أقواس مربعة دائماً |
| `category` | لا (يُفضَّل) | نص | قسم واحد فقط للمقال، وبنفس الإملاء حرفياً |
| `draft` | لا | `true` أو `false` | الافتراضي `false` |
| `lang` | لا | نص | اتركه `""` |

> **Tags:** كل Tag يُقارَن بالحرف كما كُتب، فـ `SOC` و `soc` يُعدّان Tagين مختلفين. اتفق مع نفسك على صيغة ثابتة (مثلاً `SOC` و `SIEM` و `Splunk`).

### 2.5 هيكل جاهز لـ Writeup (انسخه وعدّله)

ضعه في `index.md` بعد الـ Frontmatter. لاحظ أن `draft: true` هنا لحمايتك من نشر مسودة بالخطأ.

````md
---
title: "Lab Name Here"
published: 2026-11-28
description: "Short summary shown on the post card and in link previews."
image: ""
tags: [SOC, SIEM]
category: "SOC & Blue Team Labs"
draft: true                                   # غيّرها إلى false عند الانتهاء
lang: ""
---

## Scenario

What the lab is, where it comes from (platform or my own lab), and the question I want to answer.

## Tooling

- Environment:
- Data sources / logs:
- Tools:

## Investigation

### Step 1: Initial triage

Explain what you looked at and why.

```bash title="Command used"
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head
```

<!-- Add a screenshot next to index.md first, then uncomment the line below:
![Failed logons grouped by source](./01-failed-logons.png)
-->

## Findings

| # | Type | Value | Notes |
| :---: | :---: | :--- | :--- |
| 1 | Domain | `evil[.]example[.]com` | Defanged |
| 2 | SHA-256 | `<hash here>` | |

:::note
Add context, confidence level, or the MITRE ATT&CK mapping here.
:::

## Detection ideas

How I would catch this earlier next time: rule logic, log sources, thresholds.

## Lessons learned

- What worked
- What I would do differently
````

**عناصر Markdown الخاصة بالموقع:**

- **Admonitions** (صناديق ملاحظات ملونة): `:::note` و `:::tip` و `:::important` و `:::caution` و `:::warning`، وتنتهي بسطر `:::`.
- **Code blocks:** اكتب اسم اللغة بعد الثلاث backticks، ويمكن إضافة عنوان: ` ```powershell title="Get-WinEvent" `.
- **جداول الـ IOCs:** استخدم جداول Markdown كما في الهيكل أعلاه.
- **عناوين المقال:** استخدم `##` للأقسام الرئيسية و `###` للفرعية، لأن العنوان الرئيسي (H1) يأتي من `title`. جدول المحتويات (TOC) يُبنى تلقائياً من العناوين.

### 2.6 قائمة أمان قبل النشر (مهمة لمدونة Blue Team)

الريبو **عام (Public)**، فكل ما تدفعه إليه يراه الجميع ويبقى في تاريخ Git حتى لو حذفته لاحقاً.

- **عطّل الـ IOCs في النص (Defang):** اكتب `hxxps://evil[.]example[.]com` بدل الرابط الحقيقي. الـ Hashes تُكتب كاملة بلا مشكلة.
- **لا ترفع عينات Malware** ولا ملفات تنفيذية ولا أرشيفات فيها عينات، لا إلى `src/` ولا إلى `public/`.
- **أخفِ البيانات الحساسة** في النص والصور: عناوين IP وأسماء أجهزة ومستخدمين داخلية، وتوكنات ومفاتيح API، وأرقام حسابات AWS وأسماء الـ ARNs، وأي بريد شخصي. راجع شريط المتصفح والـ Tabs في لقطات الشاشة.
- **اكتب فقط عن Labs وبيئات تملكها أو مصرّح لك بها.** راجع قواعد المنصة (HackTheBox و TryHackMe وغيرها) بشأن نشر حلول التحديات النشطة.

### 2.7 المعاينة المحلية

```bash
pnpm dev
```

افتح http://localhost:4321 وستتحدّث الصفحة تلقائياً مع كل حفظ لملف.

- **البحث لا يعمل حقيقياً في وضع `dev`:** يعرض نتائج تجريبية ثابتة. البحث الحقيقي (Pagefind) يُبنى مع الـ Build فقط.
- **المسودات (`draft: true`)** تظهر في `pnpm dev` لكنها لا تظهر في الموقع المنشور.
- للتجربة الأقرب لما سيُنشر، وهي نفس أمر GitHub Actions:

```bash
pnpm build        # Build: يحوّل الملفات إلى موقع HTML جاهز في dist/ ويبني فهرس البحث
pnpm preview      # يفتح الموقع المبني محلياً (فيه البحث الحقيقي)
```

> لو نجح `pnpm build` على جهازك فالغالب أن GitHub سينجح أيضاً. الاستثناءان: اختلاف حالة الحروف في أسماء الصور، والخطأ العشوائي المذكور في القسم 4.

### 2.8 الرفع إلى GitHub (Commit و Push)

```bash
git status                                  # شاهد ما تغيّر
git add .                                   # أضِف كل التغييرات للـ Commit القادم
git commit -m "Add writeup: Alert Triage Lab"
git push                                    # ارفع إلى GitHub (فرع main)
```

- **Commit** هو حفظ نسخة من التغييرات مع رسالة تصف ما فعلته.
- **Push** يرفع الـ Commits إلى GitHub.
- لو ظهرت رسالة `! [rejected] main -> main (fetch first)` فهذا يعني أن GitHub فيه تعديلات ليست عندك. نفّذ `git pull --rebase` ثم `git push` مرة أخرى.

### 2.9 متابعة الـ Deploy

1. على GitHub افتح تبويب **Actions** في الريبو.
2. ستجد Workflow باسم **Deploy to GitHub Pages**. علامة ✓ خضراء تعني النجاح، و ✗ حمراء تعني فشل الـ Build (انتقل للقسم 4).
3. بعد النجاح افتح https://shanxs74.github.io واضغط `Ctrl+F5` لتجاوز الـ Cache.

إعداد لمرة واحدة: **Settings ← Pages ← Source: GitHub Actions**.

### 2.10 تعديل أو إخفاء أو حذف مقال

| الهدف | الطريقة |
| --- | --- |
| تعديل مقال | عدّل `index.md` وأضف `updated: YYYY-MM-DD` ثم Commit و Push |
| إخفاؤه مؤقتاً | ضع `draft: true` ثم Push (يختفي من الموقع بعد الـ Deploy) |
| حذفه نهائياً | احذف فولدر المقال ثم Push (يصبح رابطه 404) |

---

## 3. نظام تقسيم الأقسام (Category Architecture)

### 3.1 ثلاث أدوات مختلفة، لكل منها دور

| الأداة | الدور | كم قيمة للمقال؟ |
| --- | --- | :---: |
| `category` | تحدد **القسم** الذي يظهر فيه المقال (SOC أو CTF ...) | **واحدة فقط** |
| `tags` | المواضيع والأدوات (SIEM, Splunk, IDA ...) وتعبر الأقسام | عدة |
| الفولدرات | ترتيب الملفات عندك وشكل الرابط فقط | لا تؤثر على القسم |

الفولدر `soc/` **لا** يجعل المقال في قسم SOC. القسم يُحدَّد بالحقل `category` فقط.

### 3.2 الأقسام المعتمدة (انسخ القيمة بالحرف)

| القسم | قيمة `category` | الفولدر المقترح | أمثلة Tags |
| --- | --- | --- | --- |
| SOC & Blue Team Labs | `SOC & Blue Team Labs` | `soc/` | `SIEM`, `Alert Triage`, `Log Analysis`, `Incident Response`, `Splunk`, `ELK` |
| CTF Writeups | `CTF Writeups` | `ctf/` | `HackTheBox`, `TryHackMe`, `Forensics`, `Web`, `Crypto` |
| Malware Analysis & Reverse Engineering | `Malware Analysis & Reverse Engineering` | `malware/` | `PMA`, `Static Analysis`, `Dynamic Analysis`, `Unpacking`, `Ghidra`, `IDA` |
| Cloud Security (AWS) | `Cloud Security (AWS)` | `cloud/` | `AWS`, `IAM`, `CloudTrail`, `GuardDuty` |
| General (مقالات تعريفية) | `General` | `general/` أو مباشرة في `posts/` | `Cybersecurity` |

### 3.3 كيف يظهر كل قسم في الموقع؟

- صفحات الأقسام الرئيسية لها روابط نظيفة ووصف خاص: `/soc/`، `/ctf/`، `/malware/`، `/cloud/`.
- كل صفحة تعرض المقالات المنشورة التابعة لقسمها فقط. المقالات ذات `draft: true` لا تظهر على Production.
- تظهر روابط SOC وCTF وMalware وCloud في Navbar على الشاشات الكبيرة، وفي قائمة الهاتف عبر زر Menu.
- ودجت **Categories** في Sidebar يفتح صفحة الفلترة المناسبة، ويعرض الأقسام بالترتيب المخصص: SOC، CTF، Malware، Cloud، General.
- صفحة `/archive/` ما زالت متاحة للبحث والفلترة الشاملة.

### 3.4 قواعد منع التداخل والتكرار

1. **قسم واحد لكل مقال.** إن كان الموضوع يخص قسمين (مثلاً لاب Malware عن AWS) فاختر القسم الأقرب، وضع الباقي في `tags`.
2. اكتب قيمة `category` كما هي في جدول 3.2. الـ Schema في `src/content/config.ts` يستخدم `z.enum([...])`؛ أي قيمة غير معتمدة، بما فيها اختلاف حالة الحروف أو خطأ إملائي، تفشل التحقق عند Build برسالة واضحة.
3. **كل مقال له قسم معتمد.** عند غياب `category` يستخدم Schema قيمة `General` تلقائياً.
4. **الأفضل وضع القيمة بين علامتي اقتباس** في الـ Frontmatter: `category: "Cloud Security (AWS)"`.

### 3.5 إضافة قسم جديد مستقبلاً

إضافة قسم تتطلب تحديث القائمة الثابتة والكود، حتى لا تظهر أقسام مكتوبة بأخطاء إملائية:

1. أضف الاسم إلى `z.enum` في `src/content/config.ts`، وإلى ترتيب الأقسام في `src/utils/content-utils.ts`.
2. أنشئ route نظيفاً في `src/pages/` إذا كان للقسم صفحة مخصصة، وأضف رابطها إلى `navBarConfig` في `src/config.ts`.
3. حدّث جدول 3.2 بهذا الدليل، ثم شغّل `pnpm check` و`pnpm build`.

### 3.6 ترحيل PMA_Labs إلى المدونة

المختبرات المنقولة إلى `src/content/posts/malware/`:

| المختبر | المسار | الحالة |
| --- | --- | --- |
| Lab01_01 | `malware/pma-lab01-01/` | Published (`draft: false`) |
| Lab01_02 | `malware/pma-lab01-02/` | Published (`draft: false`) |
| Lab01_04 | `malware/pma-lab01-04/` | Draft (`draft: true`) لوجود placeholders غير مكتملة |

صور كل مختبر بجانب `index.md`، ومسارات الصور نسبية وتطابق حالة أحرف الملفات. أُزيلت عناوين H1 الزائدة، وأُضيفت أوصاف للصور، وعُطّفت الروابط وعناوين IP داخل المقالات.

---

## 4. أخطاء شائعة وحلولها (Troubleshooting & Quick Fixes)

### 4.1 كيف أعرف سبب فشل الـ Build؟

- **على GitHub:** تبويب **Actions** ← افتح الـ Run الأحمر ← Job اسمه `build` ← الخطوة `Build site` ← اقرأ أول سطر فيه `[ERROR]`.
- **على جهازك:** نفّذ `pnpm build` وسترى نفس الرسالة، لأنه نفس الأمر الذي تنفذه GitHub Actions.

### 4.2 جدول الأخطاء (كلها جُرِّبت)

| الرسالة التي تظهر | السبب | الحل السريع |
| --- | --- | --- |
| `[InvalidContentEntryDataError] posts → ... data does not match collection schema.` مع السطر `title: Required` | حقل إلزامي ناقص (`title` أو `published`) | أضف الحقل الناقص (اسم المقال المذكور في الرسالة يدلّك على الملف) |
| `published: Expected type "date", received "string"` | التاريخ بصيغة خاطئة مثل `20/11/2026` | اكتبه `2026-11-20` |
| **لا تظهر رسالة**، لكن تاريخ المقال غريب | تاريخ غير منطقي يُعدَّل بصمت: `2026-13-45` يتحول إلى `2027-02-14` | تأكد أن الشهر 01 إلى 12 واليوم صحيح، وراجع التاريخ المعروض على الموقع |
| `bad indentation of a mapping entry` | خطأ YAML: عادةً `:` داخل عنوان بدون علامات اقتباس | `title: "SOC Lab: Alert Triage"` |
| `tags: Expected type "array", received "string"` | كتبت `tags: SOC` | اكتبها `tags: [SOC]` |
| `[ERROR] Image file not found: src/content/posts/...` | الحقل `image:` يشير لصورة غير موجودة | تأكد أن الصورة بجانب `index.md` وأن الاسم مطابق لحالة الحروف |
| `[ImageNotFound] ... Could not find requested image ./x.png. Does it exist?` | صورة داخل نص المقال غير موجودة | ضع الصورة بجانب `index.md` أو صحّح المسار |
| `[ERROR] Image file not found: src/assets/images/...` | حذفت صورة (بانر أو أفاتار) ما زال `src/config.ts` يشير إليها. **هذا أكثر سبب فشل حدث فعلاً في هذا الريبو:** 6 من أصل 7 Runs فاشلة في 2026-11-17. السبب أن واجهة GitHub تنشئ **Commit مستقلاً (وبالتالي Deploy مستقلاً) لكل خطوة** (رفع، تعديل، حذف) | اتبع هذا الترتيب دائماً: **(1)** ارفع الصورة الجديدة، **(2)** عدّل المسار في `src/config.ts`، **(3)** احذف الصورة القديمة. أو نفّذ الثلاثة في Commit واحد من جهازك بـ `git`. الموقع المنشور لا يتأثر (يبقى على آخر Deploy ناجح) لكن ستظهر ✗ حمراء |
| ``[vite:css] ... The `link` class does not exist`` في `src/styles/markdown.css` | كان Tailwind يتلقى اسم utility غير معرّف `link` ضمن `@apply` | أزيلت `link` من `@apply`، مع إبقاء تنسيق الروابط عبر utilities وقواعد CSS الموجودة. شغّل `pnpm build` للتحقق |
| ينجح على Windows ويفشل على GitHub | اختلاف حالة الحروف (مثل `Images/` مقابل `images/`) | وحّد أسماء الفولدرات والصور بحروف صغيرة |
| `! [rejected] main -> main (fetch first)` | GitHub فيه Commits ليست عندك | `git pull --rebase` ثم `git push` |
| `Use "pnpm install" for installation in this project.` | استخدمت `npm` | استخدم `pnpm` |
| المقال لا يظهر على الموقع | `draft: true`، أو الفولدر خارج `src/content/posts/`، أو Run الـ Deploy فشل، أو الـ Cache | راجع هذه الأربعة بالترتيب، ثم `Ctrl+F5` |
| قسمان متشابهان في الـ Sidebar (`SOC` و `soc`) | اختلاف حالة الحروف في `category` | وحّد الإملاء في كل المقالات |
| الموقع كله 404 أو لا يتحدّث بعد Push ناجح | **Settings ← Pages ← Source** ليس **GitHub Actions** | غيّره ثم أعد تشغيل الـ Workflow (**Run workflow**) |
| `pnpm check` يعرض أخطاء في `Navbar.astro` أو `archive.astro` | تحقق من تعريف props ومكوّنات Svelte؛ هذان الموضعان جرى إصلاح typing لهما | شغّل `pnpm check` وتأكد أن النتيجة `0 errors` |

### 4.3 قواعد YAML في الـ Frontmatter (تمنع 90% من الأخطاء)

1. اترك **مسافة بعد النقطتين**: `title: Hello` وليس `title:Hello`.
2. ضع أي نص فيه `:` أو `#` بين `"..."`.
3. استخدم **مسافات** وليس Tab.
4. القوائم بين أقواس مربعة: `tags: [A, B]`.
5. القيم المنطقية بحروف صغيرة: `true` و `false`.
6. الفاصلان `---` في أول الملف وآخر الـ Frontmatter بدون أي حرف قبلهما.

### 4.4 قائمة فحص قبل كل Push

- [ ] `pnpm build` ينجح بلا `[ERROR]`.
- [ ] `published` بصيغة صحيحة ومنطقية.
- [ ] `category` منسوخ من جدول 3.2 حرفياً.
- [ ] كل الصور موجودة بجانب `index.md` وبحروف صغيرة.
- [ ] لا توجد بيانات حساسة أو عينات Malware (القسم 2.6).
- [ ] `draft: false` للمقال المراد نشره.
- [ ] نفّذت `git pull` قبل البدء.

---

## 5. ملحق أ: نقل Writeup قديم إلى المدونة (مثال: Lab01_01 من PMA_Labs)

الـ Writeups القديمة في الريبو `shanxs74/PMA_Labs` ملفات `README.md` بدون Frontmatter، وصورها في فولدر `Images/` أو `images/` بجانبها. خطوات النقل اليدوي لـ Lab واحد:

1. أنشئ `src/content/posts/malware/pma-lab01-01/`.
2. انسخ `Lab01_01/README.md` وسمّه `index.md`.
3. انسخ كل صور `Lab01_01/Images/` **إلى نفس فولدر المقال** (بدون فولدر فرعي).
4. أضف الـ Frontmatter في أول الملف (القالب 2.4) بـ `category: "Malware Analysis & Reverse Engineering"` و `tags: [PMA, Static Analysis]`.
5. احذف سطر العنوان `# Lab01_01 Analysis` (العنوان يأتي من `title`).
6. غيّر مسارات الصور من `Images/01_st_vt.png` إلى `./01_st_vt.png`، **وطابق حالة الحروف مع اسم الملف الحقيقي** (مثلاً الملف `01_ST_STRINGS.png` بحروف كبيرة).
7. استبدل النص `alt text` بوصف حقيقي للصورة.
8. لو الـ Lab غير مكتمل (مثل `Lab01_04` الذي فيه `.......`) فاجعل `draft: true` حتى تكمله.
9. نفّذ `pnpm build` ثم Commit و Push.

---

## 6. ملحق ب: أوامر سريعة

| الأمر | وظيفته |
| --- | --- |
| `pnpm install` | تنزيل المكتبات (مرة واحدة) |
| `pnpm dev` | معاينة محلية على http://localhost:4321 |
| `pnpm build` | Build كامل مع فهرس البحث (نفس أمر GitHub) |
| `pnpm preview` | تشغيل نتيجة الـ Build محلياً |
| `pnpm new-post soc/my-lab` | إنشاء ملف مقال جديد بـ Frontmatter فارغ |
| `git pull` | جلب آخر التعديلات من GitHub |
| `git status` | عرض الملفات المتغيرة |
| `git add .` | تجهيز كل التغييرات للـ Commit |
| `git commit -m "message"` | حفظ نسخة بالتغييرات |
| `git push` | رفع إلى GitHub (يبدأ الـ Deploy تلقائياً) |

## 7. ملحق ج: مصطلحات

| المصطلح | معناه |
| --- | --- |
| **Frontmatter** | بيانات المقال في أوله بين `---` و `---` |
| **Markdown** | لغة كتابة نصوص بعلامات بسيطة |
| **Content Collections** | نظام Astro لتنظيم المحتوى في `src/content/` والتحقق منه بالـ Schema |
| **Schema** | قواعد تحدد الحقول المسموحة ونوع كل حقل |
| **Slug** | الجزء الأخير من رابط المقال |
| **Route** | عنوان صفحة في الموقع |
| **Layout** | القالب الأساسي للصفحة |
| **Component** | قطعة واجهة قابلة لإعادة الاستخدام |
| **Build** | تحويل المشروع إلى موقع HTML جاهز في `dist/` |
| **Deploy** | رفع الموقع الجاهز إلى GitHub Pages |
| **Workflow / GitHub Actions** | سكريبت أوتوماتيكي على GitHub يبني ويرفع الموقع |
| **Commit / Push / Pull** | حفظ نسخة / رفعها إلى GitHub / جلب آخر نسخة منه |
| **Draft** | مسودة لا تظهر في الموقع المنشور |
| **Defang** | تعطيل الروابط والعناوين الخطرة نصياً (`hxxp://` و `[.]`) |
