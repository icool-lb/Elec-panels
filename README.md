# iCOOL Panel Studio — النشر كتطبيق

## بنية الملفات

```
index.html          التطبيق كاملاً
manifest.json       تعريف التطبيق (الاسم، الأيقونة، وضع standalone)
sw.js               عامل الخدمة — يشغّل التطبيق بلا إنترنت
vercel.json         منع تخزين sw.js حتى تصل التحديثات فوراً
icons/icon-192.png
icons/icon-512.png
api/ai.js           اختياري — وسيط يخفي مفتاح Anthropic
```

## الطريقة الأولى: GitHub ← Vercel (الموصى بها)

1. من متصفح الآيفون افتح `github.com` وأنشئ مستودعاً جديداً باسم `icool-panel-studio`، اجعله **Public**.
2. `Add file ← Upload files` وارفع الملفات. ارفع `index.html` و`manifest.json` و`sw.js` و`vercel.json` أولاً.
3. لمجلد الأيقونات: `Add file ← Create new file` واكتب في اسم الملف `icons/icon-192.png` — كتابة الشرطة المائلة تنشئ المجلد. الأسهل من الآيفون: ارفع صورتي الأيقونة عبر `Upload files` بعد إنشاء المجلد بملف نصي فارغ.
4. افتح `vercel.com` ← `Add New Project` ← اختر المستودع ← `Deploy`. لا تختر أي Framework، اتركه **Other**.
5. بعد دقيقة يعطيك رابطاً مثل `icool-panel-studio.vercel.app`.

## التثبيت على شاشة الآيفون

افتح الرابط في **Safari** (وليس Chrome) ← زر المشاركة ← **إضافة إلى الشاشة الرئيسية**.
يفتح بعدها بملء الشاشة بلا شريط عنوان، ويعمل بلا إنترنت، ويظهر بأيقونته الخاصة.

## الذكاء الاصطناعي (اختياري)

تحويل الوصف يعمل محلياً بلا إنترنت ولا مفتاح. قراءة الصورة وزر «تحسين بالذكاء الاصطناعي» يحتاجان مزوّداً.
من داخل التطبيق: تبويب **المصدر ← مزوّد الذكاء الاصطناعي**.

### ChatGPT (OpenAI)
اشتراك ChatGPT Plus **لا يشمل** مفتاح API — الفوترة منفصلة.
افتح `platform.openai.com ← API keys`، أنشئ مفتاحاً، واشحن رصيداً من `Billing`.
ثم في التطبيق: المزوّد = ChatGPT، الموديل `gpt-4o`، والصق المفتاح.

### Claude (Anthropic)
مفتاح من `console.anthropic.com`، المزوّد = Claude، الموديل `claude-sonnet-4-6`.

المفتاح يُحفظ في `localStorage` داخل جهازك فقط.

### الخيار الأكثر أماناً: خادم المشروع
ارفع مجلد `api/` مع `ai.js`، وفي Vercel أضف متغيّر البيئة
`ANTHROPIC_API_KEY`، ثم `Redeploy`، واختر المزوّد = «خادم المشروع».
هكذا لا يخرج المفتاح من الخادم إطلاقاً — الأنسب لو شارك التطبيق أحد غيرك.

## تحديث التطبيق لاحقاً

عدّل `index.html` على GitHub ← Vercel ينشر تلقائياً.
مهم: غيّر رقم النسخة في أول سطر من `sw.js` (`icool-panel-v1` ← `v2`) عند كل تحديث،
وإلا بقي عامل الخدمة يعرض النسخة القديمة المخزّنة.

## تطبيق على App Store (لاحقاً)

من كمبيوتر بنظام macOS:

```bash
npm i -D @capacitor/cli @capacitor/core
npx cap init "Panel Studio" com.icool.panelstudio --web-dir=.
npx cap add ios
npx cap sync
npx cap open ios
```

ثم أرشِف من Xcode وارفع عبر App Store Connect (يلزم حساب مطوّر Apple بـ99$ سنوياً).
لأغلب حالات الاستخدام المهني، تثبيت PWA على الشاشة الرئيسية يكفي تماماً.

## البيانات

المشاريع تُحفظ في `localStorage` داخل الجهاز. لنقلها بين الأجهزة استعمل
**تصدير JSON** من تبويب الفحص، ثم أعد استيراد الملف على الجهاز الآخر.
