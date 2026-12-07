# حسابات أصالة نجد — Asalat Najd Accounting

نظام محاسبي عربي/إنجليزي لمحل تفصيل المجالس (فواتير ضريبية ZATCA، عملاء، مخزون، تقارير، مصروفات).

## التطبيق المباشر (ويب / PWA)
- الرابط: https://accounting.asalh-najd.workers.dev
- على الآيفون: افتحه في Safari ← مشاركة ← **إضافة إلى الشاشة الرئيسية** (يعمل كتطبيق مستقل).
- على أندرويد: Chrome ← القائمة ← **تثبيت التطبيق**، أو ثبّت ملف APK من صفحة Releases.

## ملف APK (أندرويد)
يُبنى تلقائياً عند رفع **وسم إصدار** ويُنشر في صفحة **Releases**.
تطبيق أندرويد هنا غلاف WebView يفتح الموقع المباشر (في `android/`).

## إطلاق تحديث جديد
1. عدّل `versionName` و`versionCode` في `android/app/build.gradle`، و`APP_VERSION` في `web/app_template.html`.
2. أنشئ وسماً وادفعه:
   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```
3. يبني GitHub Actions الـAPK وينشره في Releases باسم الوسم.

## البنية
- `web/` مصدر تطبيق الويب (يُنشر على Cloudflare Worker).
- `android/` مشروع أندرويد (غلاف WebView).
- `.github/workflows/apk.yml` بناء ونشر APK عند كل وسم إصدار.

## المطوّر
فواز الشريف — alshareefawaz@gmail.com
