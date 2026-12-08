# The Madman – Smart Eco System PRO

نسخة Flutter أولية لتطبيق Android بواجهة عربية RTL.

## ما الذي يتضمنه المشروع؟
- لوحة تحكم لمؤشرات الحوض والنباتات.
- صفحات الأنظمة والتحكم التجريبي.
- صفحة كاميرا وصفحة تنبيهات وسجل.
- تصميم داكن مناسب لمشروع مختبر ذكي.

## تنبيه مهم
هذه نسخة واجهة أولية. القيم `--` ليست قراءات حساسات فعلية، ومفاتيح التحكم محلية داخل التطبيق ولا تشغّل مضخات أو إضاءة حقيقية. يلزم تطوير اتصال آمن مع ESP32 وخادم/وسيط موثوق قبل التشغيل الفعلي أو التحكم عن بُعد.

## بناء APK عبر GitHub
1. ارفع محتويات هذا المجلد إلى جذر مستودع GitHub.
2. افتح تبويب **Actions**.
3. شغّل workflow باسم **Build The Madman APK** أو انتظر تشغيله تلقائياً بعد الرفع.
4. افتح آخر عملية ناجحة، ثم نزّل artifact باسم `The-madman-debug-apk`.
5. فك ضغط الملف لتحصل على `app-debug.apk`.

## البناء محلياً
بعد تثبيت Flutter SDK:
```bash
flutter create --platforms=android --project-name the_madman --org com.themadman .
flutter pub get
flutter build apk --debug
```
الناتج: `build/app/outputs/flutter-apk/app-debug.apk`
