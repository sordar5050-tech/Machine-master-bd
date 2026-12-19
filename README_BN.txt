Machine Master BD — Android Studio Project

এই প্রজেক্টটি আপনার HTML বোর্ড রেজিস্টারকে Android WebView অ্যাপ হিসেবে চালায়।
মূল কাজগুলো ইন্টারনেট ছাড়াই চলবে। তথ্য ফোনের অ্যাপ স্টোরেজে থাকবে (WebView localStorage)।
Google Sheets ব্যাকআপের জন্য ইন্টারনেট লাগবে; এটি ঐচ্ছিক।

APK বানানোর নিয়ম:
1) কম্পিউটারে Android Studio ইনস্টল করুন।
2) এই MachineMasterBD ফোল্ডারটি Android Studio-তে Open করুন।
3) Gradle sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
4) Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
5) APK পাওয়া যাবে: app/build/outputs/apk/debug/app-debug.apk
6) APK ফোনে পাঠিয়ে ইনস্টল করুন। প্রথমবার Android-এ অজানা অ্যাপ ইনস্টল করার অনুমতি দিতে হতে পারে।

সতর্কতা:
- অ্যাপ আনইনস্টল করলে বা App data মুছলে ফোনে থাকা রেকর্ড মুছে যেতে পারে।
- নিয়মিত অ্যাপের Backup Download অপশন দিয়ে JSON ব্যাকআপ রাখুন।
- Google Sheets sync ব্যবহার করতে চাইলে আগের মতো Apps Script URL লাগবে।
