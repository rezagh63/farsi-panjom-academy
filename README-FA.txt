آکادمی بازی و یادگیری فارسی پنجم - نسخه اندروید

این پروژه یک پوسته اندرویدی WebView است که فایل آموزشی HTML و پوستر را به صورت محلی اجرا می‌کند.
برنامه برای نمایش درس‌ها و بازی‌ها به اینترنت نیاز ندارد و پیشرفت تمرین‌ها در حافظه داخلی برنامه ذخیره می‌شود.

ساخت APK با Android Studio:
1) پوشه پروژه را از حالت فشرده خارج کنید.
2) پروژه را در Android Studio باز کنید.
3) اجازه دهید Gradle Sync و دریافت اجزای Android SDK انجام شود.
4) از منوی Build گزینه Build Bundle(s) / APK(s) و سپس Build APK(s) را انتخاب کنید.
5) فایل خروجی debug در مسیر app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

ساخت خودکار:
فایل .github/workflows/build-apk.yml برای ساخت APK در GitHub Actions آماده شده است. پس از قراردادن پروژه در یک مخزن GitHub، از بخش Actions گردش کار Build Android APK را اجرا کنید و فایل APK را از Artifact دریافت کنید.

شناسه برنامه: ir.kelokan.farsipanjom
حداقل اندروید: Android 6.0 (API 23)
