# Color Harmony — مشروع Android

تطبيق Android أصلي مبني باستخدام Kotlin وJetpack Compose.

## المزايا
- اختيار مجال الاستخدام: الأزياء، التصميم والرسم، الديكور.
- اختيار اللون الأساسي عبر أكواد HEX أو الألوان السريعة.
- إنشاء اقتراحات يدوية/تلقائية بحسب أسلوب التناسق.
- أنماط: كلاسيكي، فاخر، هادئ، جريء، متعاكس، متجاور، ثلاثي.
- نسخ كود أي لون أو نسخ اللوحة كاملة.
- حساب نسبة التباين مع الأبيض كمؤشر أولي.

## فتح المشروع
1. ثبّت Android Studio على الكمبيوتر.
2. فك ضغط `ColorHarmony-Android.zip`.
3. من Android Studio اختر **Open** وحدد مجلد `ColorHarmony`.
4. انتظر Gradle Sync، وثبّت Android SDK Platform 35 إذا طُلب.
5. وصّل هاتف Android مع تفعيل USB debugging أو استخدم محاكيًا.
6. اضغط Run.

## إنشاء APK
من Android Studio:
**Build → Build Bundle(s) / APK(s) → Build APK(s)**

ملف APK التجريبي سيظهر عادة في:
`app/build/outputs/apk/debug/app-debug.apk`

## المتطلبات
- Android Studio حديث.
- JDK 17.
- Android SDK 35.
- اتصال إنترنت أول مرة لتنزيل Gradle dependencies.

ملاحظة: هذا مشروع المصدر الكامل وليس ملف APK مبنيًا. يجب بناء APK من Android Studio.
