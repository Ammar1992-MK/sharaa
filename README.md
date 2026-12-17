# متتبّع احتمال بقاء الشرع في 2027

يعمل كل ساعة على GitHub Actions: يجلب الأخبار، ويصنّفها Gemini، ويحدّث `data.json`، وتعرضه `index.html` على GitHub Pages.

## خطوات النشر
1. أنشئ مستودعاً **علنياً** جديداً على GitHub وارفع كل هذه الملفات (بما فيها مجلد `.github`).
2. من aistudio.google.com أنشئ مفتاح Gemini.
3. في المستودع: Settings ← Secrets and variables ← Actions ← New repository secret. الاسم `GEMINI_API_KEY` والقيمة مفتاحك.
4. (اختياري) في تبويب Variables أضف `GEMINI_MODEL` باسم النموذج الحالي من AI Studio. الافتراضي `gemini-2.5-flash`.
5. Settings ← Actions ← General ← Workflow permissions ← **Read and write**.
6. Settings ← Pages ← Deploy from a branch ← `main` / root.
7. تبويب Actions ← update ← Run workflow لتجربة أول تشغيل، وراقب السجل.

## تعديل المنهج (`config.json`)
- `baseline`: نقطة الانطلاق (88). `max_step`: أقصى تغيير في الساعة. `gain`: حساسية الأخبار.
- `feeds` و`allowed_domains`: المصادر المسموحة. راجعهما، فبعض الروابط لم أستطع اختبارها من بيئتي.
- `keywords`: كلمات الفلترة الأولية.

## اختبار محلي
```
pip install -r requirements.txt
GEMINI_API_KEY=... python update.py --dry
```

## ملاحظات
- GitHub قد يوقف الجدولة في المستودعات غير النشطة لفترة طويلة، فتفقّد تبويب Actions من حين لآخر.
- جدولة GitHub قد تتأخر بضع دقائق، وهذا طبيعي.
- لا تضع المفتاح في أي ملف داخل المستودع.
