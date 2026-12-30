# منطقة القتال - مشروع أندرويد

## الطريقة 1: بناء APK على GitHub (مجاناً ودون برامج)
1. أنشئ حساباً على github.com ثم مستودعاً جديداً (New repository).
2. فك ضغط الملف على الحاسوب، وارفع محتويات مجلد BattleZone (Add file > Upload files).
3. إذا لم يُرفع المجلد المخفي .github: اختر Add file > Create new file،
   واكتب الاسم .github/workflows/build.yml والصق محتوى الملف.
4. افتح تبويب Actions وانتظر انتهاء "Build APK".
5. من صفحة التشغيل نزّل BattleZone-apk، وفك ضغطه، وانقل app-debug.apk إلى هاتفك.
6. ثبّته (سيطلب الهاتف السماح بالتثبيت من هذا المصدر).

## الطريقة 2: Android Studio
افتح مجلد BattleZone، انتظر المزامنة، ثم Build > Build APK.
للعب دون إنترنت: ضع three.min.js (الإصدار r128) في app/src/main/assets.

ملاحظة: هذه نسخة تجريبية (debug) وليست جاهزة للنشر على Google Play.
