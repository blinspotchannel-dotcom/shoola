# الشعلة: الاستضافة المجانية على Cloudflare (من المتصفح)

## 1) GitHub
1. أنشئ حساباً في github.com ثم مستودعاً جديداً (New repository) باسم shoola.
2. فك ضغط الملف، ثم Add file > Upload files، واسحب **محتويات** مجلد shoola
   (wrangler.toml و README.md ومجلدي src و public)، ثم Commit.

## 2) Cloudflare
1. أنشئ حساباً مجانياً في dash.cloudflare.com
2. Workers & Pages > Create > استيراد مستودع GitHub، واختر shoola.
3. اسم المشروع shoola، واترك أمر النشر الافتراضي (npx wrangler deploy)، ثم Deploy.
4. يظهر لك الرابط: https://shoola.<اسم-حسابك>.workers.dev

## 3) المفاتيح السرية (ضروري)
في المشروع: Settings > Variables and Secrets، وأضفها كلها من نوع Secret:
- IP_SALT : نص عشوائي طويل (32 حرفاً أو أكثر). بدونه لا يقبل الموقع أي نفخة.
- ADMIN_TOKEN : نص عشوائي آخر (24 حرفاً على الأقل) لحذف الأسماء المسيئة.

## 4) الحماية من الروبوتات (موصى به بشدة)
1. من لوحة Cloudflare: Turnstile > Add widget، وضع عنوان موقعك.
2. أضف سرّين: TURNSTILE_SITE_KEY و TURNSTILE_SECRET.

## انتبه
- العدّاد يبدأ مع **أول نفخة**. لا تنفخ قبل يوم الإطلاق.
- لا يوجد زر لإعادة إشعال الشعلة، وهذه هي الفكرة.
- الخطة المجانية لها حدود يومية، وإذا تجاوزتها يتوقف الموقع حتى 00:00 UTC.
  إذا توقف أكثر من اللازم قد ينتهي العدّاد، فراقب الزيارات إن اشتهر.

## حذف اسم مسيء
(رقم id تجده في https://رابطك/api/state)
curl -X POST https://رابطك/api/admin/hide -H "Origin: https://رابطك" \
  -H "Authorization: Bearer ADMIN_TOKEN" -H "Content-Type: application/json" -d '{"id":1}'
