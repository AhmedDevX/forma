# فورما — Forma

تطبيق أندرويد أوفلاين بالكامل: مصاريف (بصوت)، چيم وتمارين، مياه، أكل وسعرات، نوم وخطوات ووزن، وتقدّم.

## الملفات

| المسار | إيه ده |
| --- | --- |
| `app/src/main/assets/index.html` | **التطبيق كله**: الشاشات والمنطق (HTML + CSS + JS في ملف واحد) |
| `app/src/main/assets/media/` | صور التمارين (وضع البداية والنهاية لكل تمرين) |
| `app/src/main/java/com/ahmedx/masareef/MainActivity.java` | غلاف أندرويد: WebView + إذن المايك + تفريغ الكلام + اختيار الملفات |
| `app/src/main/res/values/strings.xml` | اسم التطبيق على الموبايل |
| `app/build.gradle` | الإصدار و minSdk (23) |

## تعديل التطبيق

1. عدّل `app/src/main/assets/index.html` مباشرة — كل الشاشات والمنطق هناك.
2. التزم بالتعديل وارفع (push) على `main`.
3. الـ workflow بيبني الـ APK: تاب **Actions** → آخر تشغيل → `forma-apk` في الـ Artifacts.

## بناء محلي

```sh
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk   # platforms;android-34 + build-tools;34.0.0
gradle assembleRelease -x lintVitalAnalyzeRelease
# الناتج: app/build/outputs/apk/release/app-release.apk
```

## ملاحظات

- **البيانات**: localStorage + IndexedDB على الجهاز. مفيش سيرفر ومفيش حساب.
- **الإنترنت**: إذن الإنترنت موجود لحاجة واحدة بس — تفريغ الكلام العربي (SpeechRecognizer). باقي الميزات أوفلاين.
- **التوقيع**: الـ APK المرفوع في الـ Releases موقّع بمفتاح تطوير. لو بنيت نسخة بنفسك، لازم تعمل إزالة للنسخة القديمة قبل التثبيت (اختلاف التوقيع).
- **صور التمارين**: من [free-exercise-db](https://github.com/yuhonas/free-exercise-db) بترخيص Unlicense (ملك عام).
