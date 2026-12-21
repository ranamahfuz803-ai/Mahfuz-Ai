# MAHFUZ AI — Android Starter

Kotlin + CameraX ভিত্তিক প্রথম Android সংস্করণ। অ্যাপ চালু হলে Camera permission চায় এবং অনুমতি পেলে ব্যাক ক্যামেরার লাইভ প্রিভিউ দেখায়।

## Build with GitHub Actions

Repository root-এ `.github/workflows/build-apk.yml` রাখুন। Workflow ZIP থেকে `MAHFUZ-AI/` project extract করে `assembleDebug` চালায়। Build সফল হলে Actions run-এর Artifacts থেকে APK নামানো যাবে।

## Current scope
- Kotlin Android application
- CameraX live preview
- Runtime camera permission
- GitHub Actions debug APK build

## Not included yet
- AI visual understanding / continuous scene analysis
- Bengali speech recognition and speech output
- Online AI API integration
- Offline on-device AI

এই ফিচারগুলো পরের ধাপে যোগ হবে। বর্তমান সংস্করণে ক্যামেরার ভিডিও বা অডিও কোনো সার্ভারে পাঠানো হয় না।
