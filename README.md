# ahmedsamyofficial.github.io

الواجهة التقنية لأحمد سامي: صفحة رئيسية، صفحة لكل مشروع، وصفحة لكل إصدار مع رابط تحميل مباشر وبصمة SHA-256.

Technical site for Ahmed Samy: a home page, one page per project, and one page per release with a direct download link and a SHA-256 digest.

## كيف يعمل / How it works

- `build.py` — مولّد الموقع. يقرأ بيانات الإصدارات من GitHub API (بدون مكتبات خارجية) ويكتب `index.html`، `projects/`، `releases/`، `assets/style.css`، و`data/releases.json`.
- `.github/workflows/build-site.yml` — يشغّل المولّد كل ساعة، وعند أي push على `build.py`، ويدويًا من تبويب Actions، ثم يعمل commit للصفحات الناتجة. لا كتابة يدوية لأي صفحة إصدار.

## إضافة مشروع أو تعديل نص

كل المشاريع ونصوصها (عربي/إنجليزي) داخل قاموس `PROJECTS` في `build.py`. أضف مدخلًا جديدًا أو عدّل النصوص، ثم شغّل:

```sh
python3 build.py
```

## الإصدارات

صفحة الإصدار تُولَّد تلقائيًا من GitHub Releases: رقم الإصدار، التاريخ، ملاحظات الإصدار، رابط تحميل مباشر لكل ملف (`/releases/download/...`)، وبصمة SHA-256 من بيانات GitHub. كل إصدار جديد يحصل على صفحة جديدة ولا يُعدَّل إصدار قديم.

المستودعات الخاصة لا تُقرأ من داخل Actions (الصلاحية لا تشملها)، فصفحات مشاريعها تُولَّد من البيانات المكتوبة في `build.py` فقط، بدون روابط تحميل.

## إمكانية الوصول / Accessibility

- HTML دلالي: `header`، `nav`، `main`، `footer`، وعناوين متسلسلة بدون قفز.
- لا يعتمد على JavaScript: الصفحات تعمل كاملة بدونه، والتصنيف روابط داخل الصفحة.
- `lang="ar" dir="rtl"` للعربية و`lang="en" dir="ltr"` للإنجليزية.
- نص واضح لكل رابط وزر (بدون «اضغط هنا» أو أيقونات بلا اسم)، وفوكس مرئي، وتباين AA، وجداول قابلة للتمرير أفقيًا على الموبايل.
- رابط «تخطَّ إلى المحتوى الرئيسي» أول عنصر في كل صفحة.

## النشر

GitHub Pages من الفرع `main` في الجذر `/`.
