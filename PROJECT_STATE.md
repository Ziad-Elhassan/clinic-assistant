# حالة المشروع

آخر تحديث: 2026-12-21

## المعلومات الأساسية
- المادة: AI (مشروع جامعة)، مسار الفولدر: `E:\AI training`
- الـ repo بتاع زياد (public): https://github.com/Ziad-Elhassan/clinic-assistant
- فورم التسليم: https://forms.gle/SGj5zU3s728waphK9 (لسه ماتسلّمش)
- ملخص الطلب في `REQUIREMENTS.md`
- Notion المعيد: https://app.notion.com/p/Applied-AI-Engineering-with-Python-80dcc6d53dc883ac9e6f01ec51528e52
- نسخة مرجعية من كود المعيد على الجهاز (برّا الـ repo): `E:\_ref-clinic-assistant` (فيها branch لكل session)

## الوضع الحالي
- الكورس خلص (آخر Session كانت Session 10)، فالمطلوب المشروع كله: مساعد العيادة بالكامل.
- مفيش كود مشروع لسه في الـ repo، غير ملفات الإعداد.
- حجم المشروع المرجعي: حوالي 100 ملف (`app` و `labs` و `ui` و `data`).

## اللي على الجهاز
- موجود: `git` و `gh` (مسجّل دخول) و `python` 3.11.9 و `uv`.
- مش موجود: `docker` و `ollama` و `psql`.
- المشروع محتاج `PostgreSQL` مع `pgvector` (من Session 7)، وده عن طريق `docker compose` في المشروع المرجعي.
- محتاج مفتاح `LLM` (مثلًا `Gemini` من aistudio.google.com)، يتحط في `.env` ومايتعملوش commit.

## خطة الشغل
- نبني Session بـ Session حسب صفحات Notion، ونعمل commit بعد كل Session.
- نخصّص المشروع (اسم عيادة ومستندات خاصة بيك) عشان يبقى بتاعك.
- نحضّر Capstone 1: ثلاث سيناريوهات، فشل واحد متشخّص، وقرارين.

## اللي فاضل
- زياد يثبّت `Docker Desktop` ويجيب مفتاح `Gemini`.
- نبدأ من Session 1 و 2 (من غير قاعدة بيانات)، وبعدها الباقي.
- نسلّم لينك الـ repo في الفورم.

## أول خطوة للشات الجاي
- اقرا صفحة Session 1 من Notion وابدأ التنفيذ جوه `E:\AI training`.
