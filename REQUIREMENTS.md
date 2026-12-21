# طلب المشروع (ملخص)

المصدر: صفحة Notion عند المعيد، `Applied AI Engineering with Python`
كود المعيد المرجعي: https://github.com/OmarAmir2001/clinic-assistant
المواد: https://drive.google.com/drive/folders/19lZRjaIs329LVAOoql7pXqtjBw_BMkMj

## التسليم (من رسايل المعيد)
- كل متدرب يعمل `GitHub repo` عام (public) للمشروع بتاعه.
- يبعت لينك الـ repo في فورم التسليم: https://forms.gle/SGj5zU3s728waphK9

## فكرة المشروع
مساعد حجز لعيادة (`clinic booking assistant`) من فولدر فاضي:
- بيجاوب على أسئلة المرضى من مستندات العيادة (`RAG`) مع ذكر المصدر.
- بيحجز ويلغي ويعدّل المواعيد، بعد ما المريض يقول "نعم" بس.
- عربي وإنجليزي.
- التقنيات: `Python` و `FastAPI` و `PostgreSQL` و `Streamlit`.

## السيشنز (Program 1)
1. المشكلة، وليه الـ `AI` الساذج بيفشل
2. تصميم بسيط ومعمارية نظيفة، و `RFC`
3. عقود الـ `API` والتحقق من المدخلات
4. رفع المستندات وتقطيعها (`chunking`)
5. نمذجة البيانات و `containers`
6. خطوط معالجة موثوقة وحجز آمن
7. بحث هجين (`hybrid search`) و `reranking`
8. إجابات مبنية على المصادر ومخرجات منظمة
9. الـ `agent`
10. واجهة `streaming` و `Capstone 1`

## Capstone 1 (عرض آخر Session)
1. ثلاث سيناريوهات لايف: سؤال من مستند مع المصدر، سؤال عن المواعيد، وحجز بأكتر من أداة. وتكلفة واحد منهم.
2. فشل واحد متشخّص: العَرَض، الـ `trace`، الطبقة، الإصلاح.
3. قرارين هندسيين مدافَع عنهم (`AD-1` لحد `AD-6` في الـ `RFC`).
التفاصيل في repo المعيد: `docs/capstone-1.md`.

## ملاحظات
- كل Session ليها `branch` (`session-1` لحد `session-10`) و `tag` (`v0.1` لحد `v0.10`).
- المعيد بعت ملخصات PDF: `Sessions-1-4-Story-A4.pdf` و `Program-1-Story-A4.pdf`.
