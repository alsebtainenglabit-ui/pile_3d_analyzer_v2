# محلل الركائز ثلاثي الأبعاد · 3D Pile Integrity Analyzer

أداة ويب تعمل بالكامل داخل المتصفح لقراءة تقارير فحص سلامة الركائز بالانفعال المنخفض (PIT)، وتحليل المعطيات حسابياً، وعرض الركيزة والعيوب في مجسم ثلاثي الأبعاد.
Browser-only tool that reads low-strain PIT reports, computes the engineering values and renders the pile and its defects in 3D.

شركة السبطين الهندسية الإنشائية · https://alsebtain-eng.iq/

## الاستخدام / Usage
- GitHub Pages: فعّل Settings → Pages → Deploy from branch → `main` / root، ثم افتح الرابط.
- محلياً: افتح `index.html` في المتصفح (يلزم اتصال بالإنترنت لتحميل Three.js و PDF.js من CDN).
- لا تُرفع الملفات إلى أي خادم؛ تُقرأ تقارير PDF داخل المتصفح فقط.

## الحسابات / Calculations
`t_b = 2L/c` · `t_d = 2x_d/c` · `c_eff = 2L/t_b,m` · `β = Z₂/Z₁ = (1+R)/(1−R)` · `D_def = D·√β`

## تنبيه / Disclaimer
أبعاد الشق وقطر الفجوة واتجاه التخصر لا يحددها فحص PIT؛ القيم الموسومة بـ † افتراضية للعرض فقط. الأداة للتوضيح ولا تغني عن مراجعة المهندس المسؤول.
Values flagged † are defaults for visualisation only. Not a substitute for engineering review.
