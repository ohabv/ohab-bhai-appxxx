# ওহাব ভাই — Android Studio Project

এটি একটি নতুন, নিরাপদ Android starter project।

## কী আছে
- অ্যাপের নাম: ওহাব ভাই
- কোনো login key স্ক্রিন নেই
- স্থানীয় Dashboard
- Developer Tools-এর প্রাথমিক প্যানেল
- Security Center ও Settings
- কোনো তৃতীয় পক্ষের license server-এ সংযোগ করে না

## কী নেই
এটি DOLPHIN NEXO-এর হুবহু কপি নয়। মূল APK-এর proprietary/native engine, online backend, game-control বা অন্য মালিকানাধীন ফিচার এখানে অন্তর্ভুক্ত করা হয়নি। সেগুলো বৈধ সোর্স কোড/ডকুমেন্টেশন ও অনুমোদিত API ছাড়া পুনর্গঠন করা যায় না।

## APK বানানো
1. Android Studio-তে এই ফোল্ডারটি Open করুন।
2. Gradle sync শেষ হতে দিন।
3. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
4. Debug APK পাবেন `app/build/outputs/apk/debug/app-debug.apk`-এ।

প্রয়োজন: Android Studio, JDK 17 এবং Android SDK Platform 35।
