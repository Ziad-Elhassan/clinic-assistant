# حالة المشروع

آخر تحديث: 2026-12-23

## المعلومات الأساسية
- المادة: AI (مشروع جامعة)، مسار الفولدر: `E:\AI training`
- الـ repo بتاع زياد (public): https://github.com/Ziad-Elhassan/clinic-assistant
- فورم التسليم: https://forms.gle/SGj5zU3s728waphK9 (لسه ماتسلّمش)
- ملخص الطلب: `REQUIREMENTS.md`، وسجل الخطوات: `PROGRESS_LOG.md`
- الخطة ونسب الإنجاز لكل Session: `PLAN.md` (الإنجاز الحالي 0% من الكود). تصحيح: `Docker` مطلوب من Session 5.
- Notion المعيد: https://app.notion.com/p/Applied-AI-Engineering-with-Python-80dcc6d53dc883ac9e6f01ec51528e52
- نسخة مرجعية من كود المعيد (برّا الـ repo): `E:\_ref-clinic-assistant`

## الوضع الحالي
- الكورس خلص (آخر Session كانت Session 10)، فالمطلوب المشروع كله: مساعد العيادة بالكامل.
- مفيش كود مشروع لسه في الـ repo، غير ملفات الإعداد والتوثيق.
- قاعدة التوثيق جاهزة في `CLAUDE.md`: كل خطوة تتسجّل في `PROGRESS_LOG.md` قبل ما تتقفل.

## اللي على الجهاز
- موجود: `git` و `gh` (مسجّل دخول) و `python` 3.11.9 و `uv`.
- مش موجود: `docker` و `ollama` و `psql`.
- المشروع محتاج `PostgreSQL` مع `pgvector` (من Session 7)، ومفتاح `LLM` (مثلًا `Gemini`) في `.env`.

## اللي فاضل
- زياد يثبّت `Docker Desktop` ويجيب مفتاح `Gemini`.
- نبدأ من Session 1 و 2 (من غير قاعدة بيانات)، وبعدها الباقي، وكل Session تتوثّق وتتعمل لها commit.
- نسلّم لينك الـ repo في الفورم.

## أول خطوة للشات الجاي
- زياد يحط مفتاح `Gemini` في `.env` ويشغّل `uv run ask.py` (Session 1 كودها جاهز، انظر `PROGRESS_LOG.md` مدخل [4]).
- بعدها نقفل Session 1 ونبدأ Session 2 (صفحة Notion: https://app.notion.com/p/587cc6d53dc882c29feb0106dc3605bc).
