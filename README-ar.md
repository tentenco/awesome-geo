# Awesome GEO وAEO والبحث بالذكاء الاصطناعي

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CC0 1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

> دليل مجتمعي قائم على الأدلة لتحسين محركات التوليد (GEO)، وتحسين محركات الإجابة (AEO)، والظهور في بحث الذكاء الاصطناعي، والويب المفتوح.

[English](README.md) · [繁體中文](README-zh-TW.md) · [简体中文](README-zh-CN.md) · [日本語](README-ja.md) · [한국어](README-ko.md)

<p align="center"><img src="assets/hero.jpg" alt="Awesome GEO" width="880"></p>

آخر مراجعة: **2026-12-30** · [ما الذي تغير في 2026](docs/2026-landscape.md)

The 2026-12-30 cuts are in the English [tools.md](docs/tools.md) and [timeline](docs/2026-landscape.md). The rest of this translation is the previous text.

## ابدأ من هنا

- **جديد في هذا المجال؟** اقرأ [دليل الممارسة](docs/playbook.md).
- **تحتاج إلى مصادر أولية؟** استخدم [الإرشادات الرسمية](docs/official-guidance.md).
- **تختار برنامجاً؟** قارن [الأدوات والمنظومة](docs/tools.md).
- **تصمم تقارير؟** استخدم [إطار القياس](docs/measurement.md).
- **تتابع الأدلة البحثية؟** تصفح [الأبحاث ومجموعات البيانات](docs/research.md).
- **تتابع نقاشات الممارسين؟** راجع [أبرز نقاشات Reddit لعام 2026](docs/reddit-2026.md).

## ماذا تعني هذه المصطلحات؟

لا يستخدم القطاع تصنيفاً واحداً مستقراً. يعتمد هذا المشروع التعريفات العملية التالية:

| المصطلح | التعريف العملي | النتيجة الأساسية |
| --- | --- | --- |
| **GEO** | تحسين احتمال استرجاع مصدر أو كيان أو استخدامه أو تمثيله أو الاستشهاد به داخل إجابة مولدة. | الاستشهادات، الإشارات، التمثيل الدقيق |
| **AEO** | جعل المحتوى مؤهلاً ومفيداً للأنظمة التي تقدم إجابة مباشرة، بما فيها مربعات الإجابة والمساعدات والبحث التوليدي. | الظهور في الإجابة وجودتها |
| **الظهور في بحث AI** | مجال القياس الشامل عبر AI Overviews وAI Mode وChatGPT وCopilot وPerplexity وClaude وGemini وغيرها. | الظهور، حصة الصوت، الانطباع، الزيارات المحالة |
| **SEO** | تحسين الاكتشاف والفهرسة والعرض والأداء في محركات البحث. | الظهور في البحث والزيارات المؤهلة |

تتداخل هذه الممارسات. توضح Google أن أساسيات SEO الحالية ما زالت صالحة لـ AI Overviews وAI Mode، وأنه لا توجد متطلبات تقنية خاصة إضافية. تستخدم محركات الإجابة الأخرى برامج زحف وفهارس وواجهات وتقارير مختلفة، لذلك يجب تقييم تفاصيل كل منصة بصورة مستقلة.

## 2026: الإشارات المهمة لا الضجيج

هذه أهم التغييرات التي ظهرت لأول مرة في 2026:

- **نشرت Google إرشادات مخصصة للبحث التوليدي في 2026-05-15.** تغطي query fan-out، والمحتوى غير النمطي، والمعلومات المحلية ومتعددة الوسائط، وAI agents، والخرافات المتعلقة بـ GEO/AEO. [الدليل الرسمي](https://developers.google.com/search/docs/appearance/ai-features) · [الإعلان](https://developers.google.com/search/blog/2026/05/a-new-resource-for-optimizing)
- **قدمت Google Search Console تقارير Generative AI performance في 2026-06-03.** بدأ طرحها لمجموعة محدودة من المواقع، وتعرض مرات الظهور والصفحات والبلدان والأجهزة والاتجاهات الزمنية ضمن ميزات الذكاء الاصطناعي التوليدي. [الإعلان](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports)
- **أطلقت Bing Webmaster Tools المعاينة العامة لـ AI Performance في 2026-02-10.** تشمل إجمالي الاستشهادات والصفحات المستشهد بها وgrounding queries والاتجاهات عبر تجارب Microsoft AI. [الإعلان](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)
- **أصبح القياس مشكلة بحثية بحد ذاته.** تشير أبحاث جديدة إلى أن الإجابات الاحتمالية تتطلب تشغيلات متكررة وقياس التوزيع، لا لقطة واحدة لسؤال واحد. [Don't Measure Once](https://arxiv.org/abs/2604.07585) · [المراجعة النقدية 2023–2026](https://arxiv.org/abs/2607.14035)
- **انتقلت فئة المنتجات من المراقبة إلى سير العمل والوكلاء.** من الأمثلة توسيع Amplitude لأداة AI Visibility، وOnclusive GEO Analytics، وJasper GEO Agent. هذه ادعاءات مورّدين وليست دليلاً مستقلاً على الفاعلية. [تفاصيل المنظومة](docs/tools.md#verified-2026-launches-and-major-updates)

راجع [مشهد 2026 وسجل التغييرات](docs/2026-landscape.md) للاطلاع على التسلسل الزمني الكامل وملاحظات المصادر.

## موارد المنصات الرسمية

### بحث Google

- [ميزات الذكاء الاصطناعي وموقعك](https://developers.google.com/search/docs/appearance/ai-features) — الأهلية وquery fan-out وأدوات التحكم والقياس وتصحيح الخرافات.
- [تحديثات وثائق البحث](https://developers.google.com/search/updates) — سجل رسمي مؤرخ مع موجز RSS.
- [أساسيات بحث Google](https://developers.google.com/search/docs/essentials) — المتطلبات التقنية وسياسات المحتوى غير المرغوب فيه وأهم الممارسات.
- [إنشاء محتوى مفيد وموثوق وموجه للناس](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) — إرشادات Google لجودة المحتوى.
- [مقدمة إلى البيانات المنظمة](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) — استخدم ترميزاً مدعوماً يطابق المحتوى المرئي؛ البيانات المنظمة ليست اختصاراً مضموناً لـ GEO.
- [برامج زحف Google وأدوات الجلب](https://developers.google.com/search/docs/crawling-indexing/overview-google-crawlers) — وكلاء المستخدم وأدوات التحكم، بما فيها روابط توثيق `Google-Extended`.

### Microsoft وBing

- [AI Performance في Bing Webmaster Tools](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview) — تقارير استشهادات من الطرف الأول قُدمت في 2026.
- [الدور المتطور للفهرس](https://blogs.bing.com/search/May-2026/Evolving-role-of-the-index-From-ranking-pages-to-supporting-answers) — تمييز Microsoft بين ترتيب الصفحات وتأصيل الإجابات.
- [IndexNow](https://www.indexnow.org/) — بروتوكول مفتوح لإبلاغ المحركات المشاركة بتغييرات عناوين URL.
- [إرشادات Bing لمشرفي المواقع](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) — إرشادات الزحف والفهرسة والجودة.

### OpenAI ومحركات الإجابة الأخرى

- [الأسئلة الشائعة للناشرين من OpenAI](https://help.openai.com/en/articles/12627856) — `OAI-SearchBot` و`noindex` والإدراج والاستشهادات وتتبع الإحالات.
- [توثيق برامج زحف OpenAI](https://platform.openai.com/docs/bots) — يميز بين وكلاء البحث والطلبات التي يبدأها المستخدم والتدريب.
- [برامج زحف Anthropic](https://support.anthropic.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) — أدوات التحكم الرسمية في الزحف.
- [توثيق برامج زحف Perplexity](https://docs.perplexity.ai/guides/bots) — وكلاء المستخدم وإرشادات robots الرسمية.

راجع [الإرشادات الرسمية](docs/official-guidance.md) لمصفوفة التحكم في برامج الزحف والادعاءات التي لا ينبغي تعميمها بين المنصات.

## الأبحاث الأساسية

- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) — البحث التأسيسي المنشور في KDD 2024؛ قدم GEO-Bench وتجارب التدخل في الظهور.
- [مشروع GEO والمعيار](https://generative-engines.com/GEO/) — موقع المشروع والبيانات والشفرة وسياق المعيار.
- [Don't Measure Once](https://arxiv.org/abs/2604.07585) — مسودة 2026 عن القياس المتكرر في ظل المخرجات العشوائية.
- [مراجعة نقدية للظهور في المحركات التوليدية 2023–2026](https://arxiv.org/abs/2607.14035) — مسودة 2026 تراجع المصطلحات والمقاييس والأدلة والمخاطر وقابلية التكرار.
- [AgenticGEO](https://arxiv.org/abs/2603.20213) — مسودة 2026 تقترح نظام تحسين قائماً على الوكلاء.
- [إطار GEO لنمو الاستحواذ عبر Pinterest](https://arxiv.org/abs/2602.02961) — إطار تطبيقي لـ VLM والوكلاء في 2026؛ ينبغي التعامل بحذر مع نتائجه الخاصة بالمجال.

تُعرّف المسودات بوضوح ولا ينبغي اعتبارها ضمانات من المنصات. للمزيد راجع [الأبحاث ومجموعات البيانات](docs/research.md).

## خريطة الأدوات

| الحاجة | نقطة البداية | ملاحظات |
| --- | --- | --- |
| ظهور ميزات Google AI | [Google Search Console](https://search.google.com/search-console/about) | بيانات طرف أول؛ تقرير الذكاء الاصطناعي التوليدي محدود الطرح حتى تاريخ المراجعة. |
| استشهادات Microsoft AI | [Bing Webmaster Tools](https://www.bing.com/webmasters/about) | المعاينة العامة لـ AI Performance من الطرف الأول. |
| مراقبة مفتوحة المصدر ومستضافة ذاتياً | [GetCito](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) | راجع الترخيص وتكاليف المزود والمنهجية والأمان قبل النشر. |
| مراقبة مؤسسية متعددة المحركات | Profound وSemrush وAhrefs وBrightEdge وseoClarity | قارن منهج الأسئلة والتغطية الجغرافية والأدلة الخام والتصدير والاحتفاظ. |
| مراقبة الفرق المتوسطة | Peec AI وOtterly.AI وScrunch AI وLLMrefs وRankscale | تحقق من المحركات وحدود الأسئلة وفق سوقك الفعلي. |
| الاكتشاف التقني | Search Console وBing Webmaster Tools وIndexNow وسجلات الزحف | أثبت أهلية الزحف والفهرسة قبل شراء برامج الظهور. |

لا يرتب هذا المشروع المورّدين ولا يقبل الإدراج المدفوع. راجع [دليل الأدوات وقائمة التقييم](docs/tools.md).

## خط الأساس العملي

1. اجعل الصفحات المهمة قابلة للزحف والفهرسة ومرتبطة داخلياً، مع canonical صحيح وتجربة استخدام مناسبة ومحتوى أساسي متاح كنص.
2. انشر معلومات أصلية: خبرة مباشرة وبيانات أولية ومنهجية واضحة ومؤلفين معروفين وتواريخ تحديث.
3. اجعل الادعاءات سهلة التحقق عبر روابط المصادر والتعريفات والجداول والأمثلة والسياق الضروري.
4. وحّد حقائق الكيانات عبر الموقع والملفات التعريفية وproduct feeds وقواعد المعرفة والجهات الخارجية الموثوقة.
5. يجب أن يطابق Schema المحتوى المرئي، ولا تستخدم البيانات المنظمة لاختلاق حقائق.
6. قِس كل محرك على حدة باستخدام مجموعة أسئلة ثابتة وتشغيلات متكررة وحفظ الإجابات الخام وربطها بنتائج العمل.
7. الإشارات المصطنعة والمراجعات الزائفة والترويج غير المعلن وإغراق المجتمعات إساءة استخدام وليست GEO.

يحول [دليل الممارسة](docs/playbook.md) هذا الأساس إلى برنامج لمدة 30 و60 و90 يوماً.

## سياسة الأدلة

يجب أن يحدد كل اقتراح فئة دليله:

- **رسمي** — منصة أو هيئة معايير أو جهة تنظيمية أو مالك المنتج.
- **محكّم علمياً** — بحث أكاديمي منشور مع جهة النشر والتاريخ.
- **مسودة بحثية** — بحث لم يثبت بعد من خلال التحكيم العلمي.
- **دراسة مستقلة** — منهج قابل للتكرار وعينة معلنة.
- **تقرير مورّد** — قد يكون مفيداً لكنه ذو مصلحة تجارية.
- **نقاش مجتمعي** — خبرة ممارس أو فرضية أو نقاش.

الشعبية ليست دليلاً. قد يكون المورد رائجاً ومضللاً، وقد يقتصر التصريح الرسمي على منصة واحدة. نحافظ على المصدر ونطاق انطباقه معاً.

## المجتمع

- اقرأ [دليل المساهمة](CONTRIBUTING.md) قبل اقتراح أي مورد.
- استخدم نموذج Issue الخاص باقتراح الموارد للإضافات والتصحيحات.
- راجع [الحوكمة](GOVERNANCE.md) لمسؤوليات المشرفين وقواعد القرار الشفافة.
- التزم [بمدونة السلوك](CODE_OF_CONDUCT.md)، وأبلغ عن مشكلات الأمان وفق [سياسة الأمان](SECURITY.md).
- نرحب بالأدوات التجارية ذات الصلة عند الإفصاح عن العلاقة ووصفها بحياد. لا نقبل الإدراج المدفوع.

## الترخيص

لإتاحة أوسع إعادة استخدام، يُقدم هذا الدليل إلى الملكية العامة بموجب [CC0 1.0 Universal](LICENSE). تحتفظ الموارد المرتبطة بحقوق النشر والتراخيص الأصلية الخاصة بها.
